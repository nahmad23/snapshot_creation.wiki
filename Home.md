Found the real blocker — and it's not a missing package, it's a broken pip transaction. Look at the last line:

```
ERROR: Cannot uninstall packaging 24.0, RECORD file not found. Hint: The package was installed by debian.
```

pip resolved and downloaded everything correctly (you can see `azure-mgmt-dns` in the "Installing collected packages" list), but the whole transaction **aborted** when it tried to upgrade `packaging`, because that package was installed by Debian's `apt`, not by pip — pip has no metadata for it and refuses to touch it. Since pip aborts the entire batch on that failure, **nothing in the list actually got installed**, which is why `azure-mgmt-dns` is still missing. This will keep happening with `--break-system-packages` on this OS no matter how many times you retry.

## Permanent fix: isolate Azure's dependencies in a venv (stops touching system/Debian packages entirely)

```bash
python3 -m venv /opt/ansible-azure-venv
/opt/ansible-azure-venv/bin/pip install --upgrade pip
/opt/ansible-azure-venv/bin/pip install -r /root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt
```

A venv has its own isolated site-packages, so there's no Debian-managed `packaging` to collide with — this installs clean, every time, regardless of what's on the system Python.

Then point Ansible at that venv's Python **only for the Azure project's `localhost`**, in `/data/ansible/snapshot/snapshot_azure/inventory.ini`:
```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/opt/ansible-azure-venv/bin/python3
```

That's it — re-run the Azure snapshot play. This also makes the earlier playbook fix (correct `requirements.txt` filename, fail-loudly instead of partial fallback) actually reliable going forward, since the install step will run inside a venv that never hits this Debian conflict.

This doesn't touch your VMware project's `inventory.ini` (it already pins its own `python3.12` interpreter) or your Linux patching project — fully isolated, no side effects.