TASK [Generate snapshot name with timestamp] **********************************************************************************
date: extra operand ‘%H:%M:%S’
Try 'date --help' for more information.
fatal: [localhost]: FAILED! => {"msg": "An unhandled exception occurred while running the lookup plugin 'pipe'. Error was a <class 'ansible.errors.AnsibleError'>, original message: lookup_plugin.pipe(date +%Y-%m-%d %H:%M:%S) returned 1. lookup_plugin.pipe(date +%Y-%m-%d %H:%M:%S) returned 1"}

PLAY RECAP ********************************************************************************************************************
localhost                  : ok=8    changed=1    unreachable=0    failed=1    skipped=8    rescued=0    ignored=0

