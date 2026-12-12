# Zammad milestone 02 — Docker and dedicated data storage

Date: 12 December 2026. Target: zammad01.labcorp.internal, VM 116, 10.50.20.52.

Status: **Docker foundation deployed; unchanged repeat and basic runtime checks passed.** Reboot/startup failure testing and the additional checks listed below remain pending. No Zammad application containers have been deployed in this milestone.

## Purpose

Prepare Docker Engine and Compose on the existing Zammad VM using the shared labcorp_docker_engine Ansible role. Keep installed software and normal configuration on the 40 GiB operating-system disk. Store Docker/containerd persistent data on the separate 100 GiB disk mounted at /srv/zammad. Refuse deployment against the wrong mounted filesystem and require the mount before either service starts.

This extends the accepted VM/DNS/storage foundation; it does not create or format another disk. The previous milestone is [Foundation and storage](01-foundation-and-storage.md).

## Ansible structure

- Entry playbook: ansible/playbooks/zammad/docker_engine.yml. It targets only zammad01, gathers facts, becomes root, processes one host at a time and stops the rollout on a fatal error.
- Shared role: ansible/roles/labcorp_docker_engine. The earlier intranet01 entry playbook is retained.
- Role default: labcorp_docker_manage_storage is false. zammad01 enables it through its existing host-variable file. Custom storage tasks are skipped for hosts that do not opt in.
- Both base services, containerd and Docker, are managed as running/enabled for hosts targeted with this Docker role. Their ordinary availability does not depend on custom storage being enabled.

Host-specific settings:

```yaml
labcorp_storage_device: /dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1
labcorp_docker_manage_storage: true
labcorp_docker_storage_mount: /srv/zammad
labcorp_docker_data_root: /srv/zammad/docker
labcorp_docker_containerd_root: /srv/zammad/containerd
labcorp_docker_storage_uuid: "b777c2c6-44b3-4d12-9822-351814f8bee0"
```

## Configuration and execution order

1. Read the exact mount's UUID with findmnt, and assert it matches the host's expected UUID. This always-tagged validation precedes host changes. The read-only command uses changed_when: false and check_mode: false so it also reads actual state during a check-mode run.
2. Ensure GnuPG, import Docker's public signing key after checking the expected fingerprint, and configure the Docker stable repository. The gpgkey URL is a key-acquisition source; RPM uses imported keys for package signature verification.
3. Install docker-ce, docker-ce-cli, containerd.io and docker-compose-plugin. The role uses state: present; this is not an unattended-upgrade policy.
4. Ensure SELinux management dependencies. Record persistent path-label equivalences from each custom data root to its standard /var/lib counterpart.
5. Prepare root-owned Docker and containerd directories with modes 0710 and 0700, respectively, and policy-default SELinux labels.
6. Install each service's local systemd mount override and both native application configuration files.
7. Flush notified handlers after the configuration is ready. Handler definition order is systemd unit reread, containerd restart, then Docker restart. Unchanged configuration does not request restarts.
8. Ensure both services are running and enabled.

Stable task IDs were retained; their numbers do not determine execution order. The role's task listing contains 22 tasks.

## Docker versus containerd storage

docker.service launches the dockerd executable. containerd.service is a separate supporting service. They read different configuration files. Changing Docker's data-root does not relocate persistent data owned by containerd when using the containerd image store.

The deployed Docker configuration is /etc/docker/daemon.json:

```json
{
  "data-root": "/srv/zammad/docker"
}
```

The deployed containerd configuration is /etc/containerd/config.toml:

```toml
version = 4
root = "/srv/zammad/containerd"
disabled_plugins = ["io.containerd.grpc.v1.cri"]
```

The initial format-2 documentation example was revised after inspecting the existing intranet01 installation. Its read-only config dump migrated the package-supplied unversioned input in memory and emitted format 4. The version field identifies configuration structure, not the containerd software version. The disabled legacy plugin entry was preserved; it does not establish that every Kubernetes-related component is disabled.

Both templates use to_json to quote directory values. Extra literal quotes around that expression would produce invalid doubled quotes. Docker's template is validated with dockerd --validate; containerd's template is checked by loading it through containerd --config ... config dump. These checks do not start the daemons. The containerd template task retains a backup when replacing an existing changed file.

Configuration files stay under /etc on the OS disk. The paths inside them select the data directories on the other disk. There is no daemon.json under /srv/zammad/docker; an attempted read there failed because it was the wrong location, not because deployment failed.

## SELinux and mount protection

Both custom directory roots were observed with root:root ownership and context system_u:object_r:container_var_lib_t:s0. Docker had mode 0710 and containerd 0700.

sefcontext substitute rules persist the path-label equivalences. They do not copy files or immediately relabel an existing directory. The subsequent file tasks explicitly request policy-default labeling. This permits a path rule to be defined before creating the directory it describes.

Each service has a local override at:

```text
/etc/systemd/system/docker.service.d/storage.conf
/etc/systemd/system/containerd.service.d/storage.conf
```

Both contain:

```ini
[Unit]
RequiresMountsFor=/srv/zammad
AssertPathIsMountPoint=/srv/zammad
```

Systemd reads these overrides alongside the package units under /usr/lib/systemd/system. It interprets the combined instructions itself; Docker/containerd do not read the override files. RequiresMountsFor establishes mount dependencies and ordering. The assertion rejects startup when the path is only an ordinary directory. It checks mount-point status, not filesystem UUID; fstab selects the UUID and the deployment guard verifies that identity independently.

## Validation evidence

Pre-deployment:

- Playbook syntax check passed.
- Host/task preview selected only zammad01 and confirmed mount validation first.
- Validation-only Ansible run: ok=3 changed=0 unreachable=0 failed=0. It returned the expected UUID.

Deployment command, run from ops-control01:

```bash
ansible-playbook ansible/playbooks/zammad/docker_engine.yml --limit zammad01 --diff
```

First apply:

```text
zammad01 : ok=25 changed=17 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

The output showed both persistent SELinux mappings, the intended root labels/modes, both rendered native configurations, both mount overrides, and the three handlers in the intended order.

The same command was run again:

```text
zammad01 : ok=22 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

No restart handlers ran on the repeat. This is observed convergence, rather than a claim based only on source inspection.

Post-deployment, systemctl cat showed both package service definitions and their local storage overrides. lsblk showed the expected XFS UUID mounted at /srv/zammad, currently on /dev/sdb1. The service definitions showed Docker using /usr/bin/dockerd with the system containerd socket, and containerd using /usr/bin/containerd.

Basic runtime checks on zammad01:

```text
systemctl is-active docker containerd
active
active

sudo docker info --format '{{.DockerRootDir}}'
/srv/zammad/docker

docker compose version
Docker Compose version v5.8.1
```

## Remaining checks and boundaries

- Record the installed Docker Engine and containerd package versions on zammad01. The earlier intranet01 reference versions are not target-version evidence. Compose v5.8.1 was directly observed on zammad01.
- Reboot/startup acceptance for the newly installed services and overrides remains pending. Earlier disk-mount reboot success predates this Docker deployment.
- An actual missing-mount service-start failure test has not been performed; plan it separately with a safe recovery path before execution.
- No images, application containers, Compose workload, database or ticketing application were deployed here.
- Persistent application mappings, backup/restore, monitoring and the later Zammad rollout remain subsequent stages.
- Git closeout is recorded through the feature branch and PR history; it was still pending when this milestone file was prepared.

## Recovery boundary

This was initial setup on a new host with Docker/containerd previously absent. Repointing a future populated installation requires an explicit data-migration plan; changing roots and restarting is not a migration. Do not wipe data roots, regenerate the filesystem UUID or reformat the disk to troubleshoot a failed service. Inspect configuration validation, unit dependencies, service logs and SELinux evidence first. Restore reviewed configuration or retained backups under controlled scope; retain the data filesystem.

## Official references used

- [Docker RHEL installation](https://docs.docker.com/engine/install/rhel/)
- [Docker daemon configuration and separate containerd storage](https://docs.docker.com/engine/daemon/)
- [Containerd configuration manual](https://github.com/containerd/containerd/blob/main/docs/man/containerd-config.toml.5.md)
- [Ansible SELinux path mappings](https://docs.ansible.com/projects/ansible/latest/collections/community/general/sefcontext_module.html)
- [Ansible handlers](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html)
- [systemd unit files and mount requirements](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
