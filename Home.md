ansible -m setup localhost -a 'filter=ansible_python_interpreter' 2>/dev/null | grep interpreter
# or just
ansible localhost -m debug -a 'var=ansible_python_interpreter'

ansible_python_interpreter: /data/ansible/snapshot/snapshot_azure/.venv/bin/python

source /data/ansible/snapshot/snapshot_azure/.venv/bin/activate
pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt

/data/ansible/snapshot/snapshot_azure/.venv/bin/python -c "import azure.mgmt.managementgroups; print('ok')"