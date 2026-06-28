find / -path "*ansible_collections/azure/azcollection/requirements.txt" 2>/dev/null

/usr/bin/python3 -m pip install --break-system-packages -r <path-from-step-1>


root@uxus1sitaans011:/data/ansible# find / -path "*ansible_collections/azure/azcollection/requirements.txt" 2>/dev/null
/root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt
/usr/lib/python3/dist-packages/ansible_collections/azure/azcollection/requirements.txt
root@uxus1sitaans011:/data/ansible#


