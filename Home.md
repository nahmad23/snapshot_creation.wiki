root@uxus1sitaans011:/data/ansible# cat chef-disable.yml
---
- name: Disable Chef Client
  hosts: postfix
  become: yes
  gather_facts: no
  serial: 20

  tasks:
    - name: Kill running chef-client process
      shell: pkill -x chef-client || true
      changed_when: false

    - name: Disable chef cron job
      command: mv /etc/cron.d/chef-client /etc/cron.d/chef-client.disabled
      args:
        creates: /etc/cron.d/chef-client.disabled
        removes: /etc/cron.d/chef-client

    - name: Verify chef cron disabled
      shell: ls -l /etc/cron.d/chef-client 2>/dev/null || echo "Chef Disabled"
      register: verify_result
      changed_when: false

    - name: Display status
      debug:
        msg: "{{ verify_result.stdout }}"
