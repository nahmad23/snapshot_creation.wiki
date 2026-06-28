root@uxus1sitaans011:/data/ansible# ansible -i /data/ansible/snapshot/snapshot_azure/inventory.ini localhost -m command -a "which python3" -c local
[WARNING]: Host 'localhost' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.21/reference_appendices/interpreter_discovery.html for more information.
localhost | CHANGED | rc=0 >>
/usr/bin/python3
root@uxus1sitaans011:/data/ansible#
root@uxus1sitaans011:/data/ansible# ansible -i /data/ansible/snapshot/snapshot_azure/inventory.ini localhost -m setup -a "filter=ansible_python_interpreter" -c local
[WARNING]: Host 'localhost' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.21/reference_appendices/interpreter_discovery.html for more information.
localhost | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false
}
root@uxus1sitaans011:/data/ansible# /usr/bin/python3 -c "import azure.mgmt.resource.subscriptions; print(azure.mgmt.resource.subscriptions.__file__)"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'azure.mgmt.resource.subscriptions'
root@uxus1sitaans011:/data/ansible# /usr/bin/python3 -c "import azure.mgmt.resource.subscriptions; print(azure.mgmt.resource.subscriptions.__file__)"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'azure.mgmt.resource.subscriptions'
root@uxus1sitaans011:/data/ansible# /usr/bin/python3 -m pip show azure-mgmt-resource
Name: azure-mgmt-resource
Version: 26.0.0
Summary: Microsoft Azure Resource Management Client Library for Python
Home-page:
Author:
Author-email: Microsoft Corporation <azpysdkhelp@microsoft.com>
License:
Location: /usr/local/lib/python3.12/dist-packages
Requires: azure-mgmt-core, isodate, typing-extensions
Required-by:
root@uxus1sitaans011:/data/ansible# which -a python3 python3.8 python3.9 python3.10 python3.11 python3.12
/usr/bin/python3
/bin/python3
/usr/bin/python3.12
/bin/python3.12
root@uxus1sitaans011:/data/ansible# find / -path "*ansible_collections/azure/azcollection/requirements-azure.txt" 2>/dev/null
root@uxus1sitaans011:/data/ansible# /usr/bin/python3 -m pip install --break-system-packages --upgrade "azure-mgmt-resource>=23.0.0"
Requirement already satisfied: azure-mgmt-resource>=23.0.0 in /usr/local/lib/python3.12/dist-packages (26.0.0)
Requirement already satisfied: isodate>=0.6.1 in /usr/local/lib/python3.12/dist-packages (from azure-mgmt-resource>=23.0.0) (0.7.2)
Requirement already satisfied: azure-mgmt-core>=1.6.0 in /usr/local/lib/python3.12/dist-packages (from azure-mgmt-resource>=23.0.0) (1.6.0)
Requirement already satisfied: typing-extensions>=4.6.0 in /usr/local/lib/python3.12/dist-packages (from azure-mgmt-resource>=23.0.0) (4.15.0)
Requirement already satisfied: azure-core>=1.32.0 in /usr/local/lib/python3.12/dist-packages (from azure-mgmt-core>=1.6.0->azure-mgmt-resource>=23.0.0) (1.41.0)
Requirement already satisfied: requests>=2.21.0 in /usr/lib/python3/dist-packages (from azure-core>=1.32.0->azure-mgmt-core>=1.6.0->azure-mgmt-resource>=23.0.0) (2.31.0)
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv
root@uxus1sitaans011:/data/ansible# ^C
root@uxus1sitaans011:/data/ansible# ansible -i /data/ansible/snapshot/snapshot_azure/inventory.ini localhost -m command -a "which python3" -c local
[WARNING]: Host 'localhost' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.21/reference_appendices/interpreter_discovery.html for more information.
localhost | CHANGED | rc=0 >>
/usr/bin/python3
root@uxus1sitaans011:/data/ansible#
