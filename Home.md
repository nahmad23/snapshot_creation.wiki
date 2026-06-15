---
- name: Configure Fluentd log rotation
  hosts: all
  become: true

  tasks:
    - name: Create logrotate configuration for Fluentd
      ansible.builtin.copy:
        dest: /etc/logrotate.d/fluentd
        owner: root
        group: root
        mode: '0644'
        content: |
          /var/log/fluentd/fluentd.log {
              daily
              rotate 10
              missingok
              notifempty
              compress
              delaycompress
              dateext
              dateformat -%Y%m%d
              copytruncate
              create 0644 root root
          }

    - name: Force logrotate configuration check
      ansible.builtin.command: logrotate -d /etc/logrotate.d/fluentd
      changed_when: false