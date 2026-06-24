TASK [Get Azure VM info (location and VM resource ID)] ************************************************************************
[ERROR]: Task failed: Module failed: Failed to import the required Python library (azure.mgmt.managementgroups). Please install them by running: pip install -r requirements.txt. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter.
Origin: /data/ansible/snapshot/snapshot_azure/tasks/snapshot_azure.yml:18:3

16 #   3. azure_rm_snapshot             → create snapshot from the OS disk
17
18 - name: Get Azure VM info (location and VM resource ID)
     ^ column 3

failed: [localhost] (item=ausscchf1con001) => {"ansible_loop_var": "item", "changed": false, "item": {"datacenter": "South Central US", "platform": "azure", "resource_group": "USSC-SHARED-INFRA-RG", "vcenter": "", "vm_name": "ausscchf1con001"}, "msg": "Failed to import the required Python library (azure.mgmt.managementgroups). Please install them by running: pip install -r requirements.txt. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter."}
...ignoring

TASK [Get managed disks for each unique resource group] ***********************************************************************
[ERROR]: Task failed: Module failed: Failed to import the required Python library (azure.mgmt.managementgroups). Please install them by running: pip install -r requirements.txt. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter.
Origin: /data/ansible/snapshot/snapshot_azure/tasks/snapshot_azure.yml:32:3

30   ignore_errors: true
31
32 - name: Get managed disks for each unique resource group
     ^ column 3

failed: [localhost] (item=USSC-SHARED-INFRA-RG) => {"ansible_loop_var": "item", "changed": false, "item": "USSC-SHARED-INFRA-RG", "msg": "Failed to import the required Python library (azure.mgmt.managementgroups). Please install them by running: pip install -r requirements.txt. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter."}
...ignoring

TASK [Build VM-ID-to-OS-disk-ID lookup map (lowercase keys to handle Azure mixed-case RG names)] ******************************
skipping: [localhost]

