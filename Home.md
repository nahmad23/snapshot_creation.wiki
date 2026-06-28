Let's verify directly rather than guess again — run these three and paste the output:

```bash
/usr/bin/python3 -m pip show azure-mgmt-dns
/usr/bin/python3 -c "import azure.mgmt.dns; print(azure.mgmt.dns.__file__)"
/usr/bin/python3 -m pip install --break-system-packages -r /root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt 2>&1 | tail -60
```

This tells us one of three things:
1. `pip show` finds nothing → the install silently failed for this package (version conflict, build error, or pip aborted partway through the 60-package resolve) — the `tail -60` of a fresh install run will show exactly why.
2. `pip show` finds it but the `import` still fails → genuine interpreter mismatch (a second `python3` somewhere shadowing the one we've been testing).
3. Both succeed → the playbook task itself is running under a **different** Python than `/usr/bin/python3` (e.g. `become_user` switching environment, or a `virtualenv`/`ansible_python_interpreter` set elsewhere that overrides the inventory).

Paste the output of all three and I'll give you the exact final fix — no more guessing rounds.