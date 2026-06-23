---
# comment_chef_cron.yml
#
# Comments out the active chef-client cron entry in /etc/cron.d/chef-client
# across the Ubuntu fleet, then restarts cron only when a change is made.
#
# Idempotent: lines already commented (starting with optional space then '#')
# are skipped, so re-running the playbook is a no-op on already-disabled hosts.
#
# Run:  ansible-playbook -i inventory comment_chef_cron.yml
# Check: ansible-playbook -i inventory comment_chef_cron.yml --check --diff

- name: Disable chef-client cron entry on Ubuntu servers
  hosts: all
  become: true
  gather_facts: false
  serial: 20
  max_fail_percentage: 20

  vars:
    chef_cron_file: /etc/cron.d/chef-client

  tasks:
    - name: Check whether the chef-client cron file exists
      ansible.builtin.stat:
        path: "{{ chef_cron_file }}"
      register: chef_cron_stat

    - name: Comment out the active chef-client cron entry
      ansible.builtin.replace:
        path: "{{ chef_cron_file }}"
        # Match a non-commented line that references chef-client, capture it,
        # and prefix it with '#'. The negative lookahead keeps it idempotent.
        regexp: '^(?![ \t]*#)([ \t]*.*chef-client.*)$'
        replace: '#\1'
        backup: true
      when: chef_cron_stat.stat.exists
      register: chef_cron_result
      notify: Restart cron

    - name: Report result for this host
      ansible.builtin.debug:
        msg: >-
          {{ chef_cron_file }} on {{ inventory_hostname }}:
          {% if not chef_cron_stat.stat.exists %}file not present (skipped)
          {%- elif chef_cron_result.changed %}cron entry commented out
          {%- else %}already commented (no change){% endif %}

  handlers:
    - name: Restart cron
      ansible.builtin.service:
        name: cron
        state: restarted