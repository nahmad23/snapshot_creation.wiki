apt update && apt install -y python3-venv python3-full

python3 -m venv --system-site-packages /data/ansible/snapshot/snapshot_azure/.venv
source /data/ansible/snapshot/snapshot_azure/.venv/bin/activate
pip install --upgrade pip
pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt

/data/ansible/snapshot/snapshot_azure/.venv/bin/python -c "import azure.mgmt.managementgroups; print('ok')"