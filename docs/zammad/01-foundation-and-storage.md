# Zammad milestone 01: VM, Linux foundation, DNS and storage

Evidence date: 8 December 2026. Guided LabCorp homelab work by Faisal. This document accompanies the feat/zammad-vm-foundation source changes; commit/PR references should be added after publication rather than invented beforehand.

## Purpose and acceptance

Prepare a dedicated Linux guest for the future Zammad ticketing application using the existing Terraform fleet, shared Ansible baseline, DNS service and a new storage role. The application is not deployed by this milestone. The learning goal is to explain and operate the infrastructure, not simply install an application.

Accepted evidence: intended VM created, shared baseline applied and converged, host A/PTR deployed, dedicated data disk partitioned/formatted/mounted by Ansible, full storage repeat unchanged and the correct data filesystem mounted automatically after a real reboot.

Application-specific ownership, permissions, SELinux configuration, data placement and prevention of workload writes when the mount is absent remain pending before workload use. Backup/restore, monitoring, CI and application operation are not demonstrated here.

## Observed VM

| Property | Value |
|---|---|
| Guest | zammad01.labcorp.internal, VM 116 |
| Placement | pve-node01, labcorp-services pool |
| Network | 10.50.20.52/24, VLAN 20, gateway/resolver 10.50.20.1 |
| Compute | 4 cores, 12288 MiB RAM |
| Storage | 40 GiB boot disk at scsi0; 100 GiB data disk at scsi1 |
| Operating system | Guest reports Rocky Linux 10.3; source cloud-image filename contained 10.2. The cause of this version difference was not investigated. |

Initial observations called the boot disk sda and data disk sdb. After reboot those names exchanged. Disk names in this document are dated observations, not permanent identities.

## Build sequence and configuration flow

### 1. Extend the existing Terraform fleet

Reused the fleet root and labcorp-rocky-vm child module rather than creating another isolated Terraform project. Added an optional data_disk object containing datastore_id and size_gb. The reusable module input defaults to null; the fleet's optional object also defaults to null. The module call passes the whole object from each.value.data_disk.

The dynamic disk block uses var.data_disk == null ? [] : [var.data_disk]. An empty list generates no extra disk block for existing VMs; one object wrapped in a list generates one block for Zammad. Its disk.value fields supply the datastore and size. An object containing null attributes is not the same as a null object.

The Zammad fleet entry requests 4 cores, 12288 MiB, a 40 GiB imported boot disk and a separate empty 100 GiB data disk on local-lvm. The boot disk uses scsi0; the new data disk uses scsi1. Cloud-init configuration is supplied separately through the initialization drive.

Source: [module variables](../../terraform/proxmox/modules/labcorp-rocky-vm/variables.tf), [module resource](../../terraform/proxmox/modules/labcorp-rocky-vm/main.tf), [fleet variables](../../terraform/proxmox/services/fleet/variables.tf), [fleet module call](../../terraform/proxmox/services/fleet/main.tf), [fleet values](../../terraform/proxmox/services/fleet/terraform.tfvars).

Evidence: fmt and validate passed; fleet plan showed one new VM, zero changes/deletions; the separate DNS caller plan was unchanged. VM creation and the subsequent unchanged fleet plan were reported; qm config 116 and guest observations independently confirmed the intended VM and two disks. No new Terraform user/token or unrelated service rebuild was needed.

### 2. Reuse inventory and shared Linux foundation

Added zammad01 to app_servers in [inventory](../../ansible/inventory/hosts.ini). Through existing child-group relationships it inherits rocky_servers management/search/netmask settings and zone_servers gateway/resolver expectations. ansible_host specifies the connection address.

The existing [server foundation playbook](../../ansible/playbooks/server_foundation.yml), limited to zammad01, runs connectivity, fleet validation, Rocky baseline, then connectivity and fleet validation again. Target preview selected only Zammad; syntax passed. Apply recap: ok=103 changed=11 failed=0 unreachable=0. Repeat: ok=100 changed=0 failed=0 unreachable=0. These are bounded foundation results, not application acceptance.

### 3. Extend existing authoritative DNS

Reviewed the BIND configuration/include/zone/template/task/handler flow before changing it. Added zammad01 IN A 10.50.20.52 to the [forward zone](../../ansible/roles/labcorp_dns/templates/labcorp.internal.zone.j2) and 52 IN PTR zammad01.labcorp.internal. to the [SERVERS reverse zone](../../ansible/roles/labcorp_dns/templates/20.50.10.in-addr.arpa.zone.j2). Both changed SOA serials became 2026120701; the MGMT reverse zone was unchanged.

Applied the existing [DNS playbook](../../ansible/playbooks/dns_service.yml). First dns01 recap: ok=10 changed=3 failed=0; dns02: ok=6 changed=0 skipped=3 failed=0. The repeat reported zero changes. Both changed zones loaded on the primary and transferred to the secondary at the intended serial. An incremental-to-full-transfer fallback completed successfully.

System forward resolution and SSH by hostname worked. dig @10.50.20.1 -x 10.50.20.52 returned NOERROR and the intended PTR with TTL 300. This verifies the ordinary OPNsense resolver path; a complete independent direct-authoritative query matrix was not captured.

### 4. Configure guest data storage with Ansible

Generated labcorp_storage with ansible-galaxy role init. Kept related tasks in descriptive blocks with shared tags. Created a dedicated [Zammad storage playbook](../../ansible/playbooks/zammad/storage.yml), targeting only zammad01 with gather_facts, become and any_errors_fatal enabled. The central reusable role remains separate from its application-specific playbook.

[Host variables](../../ansible/inventory/host_vars/zammad01.yml) select /dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1. The role's [default input](../../ansible/roles/labcorp_storage/defaults/main.yml) leaves the device unselected until a host overrides it. The by-id link identifies the guest attachment; it is not a globally unique identity that proves disk contents.

The [storage tasks](../../ansible/roles/labcorp_storage/tasks/main.yml) perform:

| Tasks | Work |
|---|---|
| STORAGE-001 to 003 | Reject missing/non-string/empty input; stat follows the link; assert destination exists and is a block device. |
| STORAGE-004 | Ensure parted and xfsprogs packages exist. |
| STORAGE-005 to 007 | Read actual layout; accept unknown or GPT table; create GPT partition 1 named zammad-data from 1MiB to 100%. |
| STORAGE-008 | Create XFS on the verified -part1 path using state present and force false. |
| STORAGE-009 | Read the existing UUID with blkid -s UUID -o value; register its stdout. |
| STORAGE-010 | Use the captured UUID with ansible.posix.mount, path /srv/zammad, fstype xfs, opts defaults, state mounted. |

Installed collections community.general 11.4.9 and ansible.posix 2.2.2 supported the selected modules. No new collection installation was necessary; target tools were already present per the package check.

The initial unused-disk observations included no displayed partition/filesystem and no recognized signatures from wipefs --no-act. The learner explicitly approved the dedicated empty disk's GPT initialization before applying. This is not proof every byte was zero. The role guards reject basic bad inputs and an unsupported table format; they are not a comprehensive arbitrary-disk/boot-device/layout safety framework.

## Check mode and idempotency

Check mode predicts changes without applying them where the module supports it. Partition preview returned the current unknown table/empty partitions while predicting creation; it did not create imaginary future disk state. Actual partition creation then returned GPT and partition 1. Repeat partition execution changed zero tasks.

The UUID-reading command has check_mode: false: run that task in normal mode even when the overall playbook uses --check. The command module otherwise skips this command during check mode; it cannot infer arbitrary command safety. blkid is read-only. changed_when: false controls reporting, not whether the command executes or can modify anything. The returned UUID was observed during check mode before being supplied to the mount preview.

Filesystem creation changed once; lsblk independently showed XFS and its UUID. Mount preview predicted one change; actual mount apply changed one and repeat changed zero. The complete normal storage playbook then returned ok=11 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0, including filesystem preservation.

## Persistent mount and actual reboot result

The observed /etc/fstab entry is:

```text
UUID=b777c2c6-44b3-4d12-9822-351814f8bee0 /srv/zammad xfs defaults 0 0
```

state mounted manages both the active mount and saved fstab instruction, creating the mount directory if needed. The final fields control legacy dump selection and boot fsck behavior; neither zero disables automatic mounting. Normal XFS journal recovery occurs at mount time; the ordinary fsck.xfs helper does not perform a full scan.

The learner executed ansible zammad01 --become -m ansible.builtin.reboot. Result: rebooted=true, elapsed=14 seconds. Before any storage playbook reapply, findmnt returned:

| Source | Target | Type | UUID |
|---|---|---|---|
| /dev/sda1 | /srv/zammad | xfs | b777c2c6-44b3-4d12-9822-351814f8bee0 |

The mount options included rw. lsblk showed roughly 98 GiB available, 2% filesystem usage, and the original root UUID 01582c00-2b49-4e9b-86ee-75f418a4b720 now on /dev/sdb4. Data had been /dev/sdb1 before reboot. The correct UUID-based mount therefore survived an actual device-name change without corrective formatting or reapplication.

## Expected failures, corrections and learning

Runtime-only extra-vars tests rejected null at STORAGE-001, a missing path at exists, and /etc/hostname at isblk, all with zero changes. These were expected guard results, not unresolved incidents. An initial -check typo was parsed as connection plugin heck and failed before role tasks; the corrected --check run passed. A duplicate YAML document marker and incorrect assertion variable/field names were corrected before execution.

Earlier concepts revisited: inventory inheritance, variable precedence, roles, blocks/tags, assertions, registered results, packages, Terraform maps/modules, preview/apply and unchanged repeats. New behavior: GPT versus filesystem metadata, stable paths, UUID discovery, per-task check-mode overrides, persistent mounts and reboot-based evidence. The learner challenged confusing explanations and confirmed understanding before applying each step.

## Operation, recovery and remaining work

Do not select a disk using a stale sda/sdb name from this record. Use the intended attachment, current observations and known filesystem UUID/layout. Reformatting generates new filesystem metadata and is not undone by deleting code. During disposable initialization, recreation must remain scoped to the dedicated empty disk; once useful data exists, preserve it or restore protected copies. No destructive recovery exercise or backup restore is claimed here.

Before containers use this storage, define deliberate data paths, ownership/permissions, SELinux treatment and startup dependencies so an absent data mount cannot silently redirect writes onto the boot filesystem. The role's device input is reusable, but its current partition name and mount path are Zammad-specific. Independent backup, recovery, monitoring, workload operation and broader job-readiness outcomes remain future milestones.

Documentation is part of the project. Record coherent milestones spanning related tasks/sessions, review them for understanding and retain useful failed attempts/corrections. Routine teaching does not require document edits after every small task. Source and documentation publication are complete only after the corresponding Git evidence exists.

## Official references reviewed

- [Partition module, collection 11.4.9](https://github.com/ansible-collections/community.general/blob/11.4.9/plugins/modules/parted.py)
- [Filesystem module, collection 11.4.9](https://github.com/ansible-collections/community.general/blob/11.4.9/plugins/modules/filesystem.py)
- [Mount module, collection 2.2.2](https://github.com/ansible-collections/ansible.posix/blob/2.2.2/plugins/modules/mount.py)
- [Task-level check mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
- [fstab](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [fsck.xfs](https://man7.org/linux/man-pages/man8/fsck.xfs.8.html)
