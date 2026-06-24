root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# ansible -m setup localhost -a 'filter=ansible_python_interpreter' 2>/dev/null | grep interpreter
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# ansible localhost -m debug -a 'var=ansible_python_interpreter'
localhost | SUCCESS => {
    "ansible_python_interpreter": "/usr/bin/python3"
}
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# ansible_python_interpreter: /data/ansible/snapshot/snapshot_azure/.venv/bin/python
ansible_python_interpreter:: command not found
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# source /data/ansible/snapshot/snapshot_azure/.venv/bin/activate
-bash: /data/ansible/snapshot/snapshot_azure/.venv/bin/activate: No such file or directory
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.

    If you wish to install a non-Debian-packaged Python package,
    create a virtual environment using python3 -m venv path/to/venv.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
    sure you have python3-full installed.

    If you wish to install a non-Debian packaged Python application,
    it may be easiest to use pipx install xyz, which will manage a
    virtual environment for you. Make sure you have pipx installed.

    See /usr/share/doc/python3.12/README.venv for more information.

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure# /data/ansible/snapshot/snapshot_azure/.venv/bin/python -c "import azure.mgmt.managementgroups; print('ok')"
-bash: /data/ansible/snapshot/snapshot_azure/.venv/bin/python: No such file or directory
root@uxus1sitaans011:/data/ansible/snapshot/snapshot_azure#
