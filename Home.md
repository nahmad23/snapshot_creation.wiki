root@uxus1sitaans011:/data/ansible/patching/Linux# cat linux_servers_patch.yml
# ---------------------------------------------------------------------------
# STEP 1 — Snashot_Creation ( Vmware )
# ---------------------------------------------------------------------------
- import_playbook: /data/ansible/snapshot/snapshot_vmware/create_snapshots.yml
  tags: [snapshot_vmware]

# ---------------------------------------------------------------------------
# STEP 2 — Snashot_Creation ( Azure )
# ---------------------------------------------------------------------------
- import_playbook: /data/ansible/snapshot/snapshot_azure/create_snapshots.yml
  tags: [snapshot_azure]


# ---------------------------------------------------------------------------
# STEP 3 — Full patch linux servers with Reboot
# ---------------------------------------------------------------------------
- import_playbook: /data/ansible/patching/Linux/patch-ubuntu.yml
  tags: [Full-upgrade]
