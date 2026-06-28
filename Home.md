---
# run_all.yml — single entry point for the full change window:
#   1. Snapshot the VMware VM(s)
#   2. Snapshot the Azure VM(s)
#   3. Patch + reboot the Linux fleet
#
# Run with:
#   ansible-playbook -i /data/ansible/inventory.d/ /data/ansible/run_all.yml --ask-vault-pass

- import_playbook: /data/ansible/snapshot/snapshot_vmware/create_snapshots.yml
  tags: [snapshot_vmware]

- import_playbook: /data/ansible/snapshot/snapshot_azure/create_snapshots.yml
  tags: [snapshot_azure]

- import_playbook: /data/ansible/patching/Linux/patch-ubuntu.yml
  tags: [patch_linux]