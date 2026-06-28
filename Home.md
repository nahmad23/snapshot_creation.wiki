/usr/bin/python3 -m pip show azure-mgmt-dns
/usr/bin/python3 -c "import azure.mgmt.dns; print(azure.mgmt.dns.__file__)"
/usr/bin/python3 -m pip install --break-system-packages -r /root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt 2>&1 | tail -60