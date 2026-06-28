find / -path "*ansible_collections/azure/azcollection/requirements.txt" 2>/dev/null

/usr/bin/python3 -m pip install --break-system-packages -r <path-from-step-1>

