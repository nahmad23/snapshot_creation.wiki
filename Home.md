---
- name: Deploy logrotate for fluentd.log (zip, fluentd-ddmmyy, 10-day retention)
  hosts: all
  become: true
  serial: 10
  max_fail_percentage: 20

  vars:
    fluentd_log: /var/log/fluentd.log
    fluentd_pid: /run/fluentd.pid          # adjust per host (td-agent: /run/td-agent/td-agent.pid)
    fluentd_service: fluentd               # adjust if td-agent / fluent-package
    retention_days: 10

  tasks:
    - name: Ensure zip is installed (logrotate ships gzip only)
      ansible.builtin.package:
        name: zip
        state: present

    - name: Deploy logrotate config for fluentd
      ansible.builtin.copy:
        dest: /etc/logrotate.d/fluentd
        owner: root
        group: root
        mode: "0644"
        backup: true                       # timestamped backup of any existing config
        content: |
          {{ fluentd_log }} {
              daily
              rotate {{ retention_days }}
              missingok
              notifempty
              dateext
              dateformat -%d%m%Y
              create 0644 root root
              sharedscripts
              postrotate
                  [ -f {{ fluentd_pid }} ] && kill -USR1 "$(cat {{ fluentd_pid }})" 2>/dev/null || true
              endscript
              lastaction
                  cd "$(dirname {{ fluentd_log }})" || exit 0
                  base="$(basename {{ fluentd_log }})"
                  for f in "${base}"-[0-9]*; do
                      [ -e "$f" ] || continue
                      case "$f" in *.zip) continue ;; esac
                      d="${f#${base}-}"                       # ddmmYYYY  e.g. 15062026
                      short="${d%????}${d#??????}"            # ddmm + yy -> 150626
                      zip -jmq "fluentd-${short}.zip" "$f"
                  done
                  find "$(dirname {{ fluentd_log }})" -maxdepth 1 \
                       -name 'fluentd-*.zip' -mtime +{{ retention_days }} -delete
              endscript
          }
      notify: Restart fluentd

    - name: Validate logrotate config parses cleanly
      ansible.builtin.command: logrotate -d /etc/logrotate.d/fluentd
      register: lr_check
      changed_when: false
      check_mode: false
      failed_when: lr_check.rc != 0

    - name: Apply the restart now (before verification)
      ansible.builtin.meta: flush_handlers

    - name: Confirm fluentd is running after restart
      ansible.builtin.service_facts:

    - name: Assert fluentd service is active
      ansible.builtin.assert:
        that:
          - ansible_facts.services[fluentd_service ~ '.service'].state == 'running'
        fail_msg: "fluentd did not come back up after restart — check the unit on this host"
        success_msg: "fluentd is running"

  handlers:
    - name: Restart fluentd
      ansible.builtin.service:
        name: "{{ fluentd_service }}"
        state: restarted