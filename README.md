# ansible.playbooks_for_sap - Downstream Automation

This branch contains **no playbook code**. It holds only the automation that creates the downstream releases of the
[ansible.playbooks_for_sap](https://github.com/sap-linuxlab/ansible.playbooks_for_sap) Ansible Playbooks.

## Where the code is

| What | Where |
| :--- | :--- |
| Upstream playbooks (original code, issues, contributions) | [sap-linuxlab/ansible.playbooks_for_sap](https://github.com/sap-linuxlab/ansible.playbooks_for_sap) |
| Downstream playbooks (transformed code) | Branches `suse-<version>` in this repository, for example `suse-1.4.1` |
| Downstream releases | Tags `<version>-suse` in this repository, for example `1.4.1-suse` |
| Automation (this branch) | `.github/workflows/downstream_sync.yml` and `scripts/` |

To get the code, use one of the `suse-<version>` branches, or the upstream repository. Every `suse-<version>` branch
starts from the upstream tag `<version>`. The first commit on top of it applies the downstream transformation. Later
commits on the branch are downstream hotfixes, which are made without waiting for upstream.

Report problems with the playbooks themselves in the upstream repository. Report problems with the downstream
transformation or the automation in this repository.

## Maintainers

How the branches are created, how to compare them with upstream and how to maintain this automation is described in
[DEV_NOTES.md](./DEV_NOTES.md).

## License

[Apache 2.0](./LICENSE)
