---
- name: Configure logrotate for fluentd.log (zip, custom name, 10-day retention)
  hosts: all
  become: true

  vars:
    fluentd_log: /var/log/fluentd.log
    fluentd_pid: /run/fluentd.pid          # adjust per fleet (td-agent: /run/td-agent/td-agent.pid)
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
                      short="${d%????}${d#??????}"            # ddmm + yy  -> 150626
                      zip -jmq "fluentd-${short}.zip" "$f"
                  done
                  find "$(dirname {{ fluentd_log }})" -maxdepth 1 \
                       -name 'fluentd-*.zip' -mtime +{{ retention_days }} -delete
              endscript
          }