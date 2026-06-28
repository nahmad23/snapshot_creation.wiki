ansible -i /data/ansible/snapshot/snapshot_azure/inventory.ini localhost -m command -a "which python3" -c local
ansible -i /data/ansible/snapshot/snapshot_azure/inventory.ini localhost -m setup -a "filter=ansible_python_interpreter" -c local
/usr/bin/python3 -c "import azure.mgmt.resource.subscriptions; print(azure.mgmt.resource.subscriptions.__file__)"


/usr/bin/python3 -m pip show azure-mgmt-resource
which -a python3 python3.8 python3.9 python3.10 python3.11 python3.12


step2 
find / -path "*ansible_collections/azure/azcollection/requirements-azure.txt" 2>/dev/null

/usr/bin/python3 -m pip install --break-system-packages --upgrade "azure-mgmt-resource>=23.0.0"


step 3 

/usr/bin/python3 -m pip install --break-system-packages --upgrade "azure-mgmt-resource>=23.0.0"