---
- name: One-time backfill — split existing fluentd.log into daily fluentd-ddmmyy.zip archives
  hosts: all
  become: true
  serial: 10
  max_fail_percentage: 20

  vars:
    fluentd_log: /var/log/fluentd.log
    fluentd_service: fluentd            # adjust: td-agent / fluent-package
    retention_days: 10
    backup_log: true                    # keep a timestamped copy of the pre-split log
    # fluentd's default timestamps are UTC (+0000). Override with -e log_tz=local
    # if your fluentd logs in local time, or the today/yesterday split will be wrong.
    log_tz: utc

  tasks:
    - name: Resolve "today" in the log's timezone
      ansible.builtin.command: "date {{ '-u' if log_tz == 'utc' else '' }} +%Y-%m-%d"
      register: today_cmd
      changed_when: false

    - name: Set working facts
      ansible.builtin.set_fact:
        today: "{{ today_cmd.stdout }}"
        log_dir: "{{ fluentd_log | dirname }}"

    - name: Stat the log file
      ansible.builtin.stat:
        path: "{{ fluentd_log }}"
      register: logstat

    - name: Fail early if the log file is missing
      ansible.builtin.fail:
        msg: "{{ fluentd_log }} not found on this host."
      when: not logstat.stat.exists

    - name: Ensure zip is installed (logrotate/awk path needs it)
      ansible.builtin.package:
        name: zip
        state: present

    - name: Verify lines start with YYYY-MM-DD (format sanity)
      ansible.builtin.command: "grep -qE '^[0-9]{4}-[0-9]{2}-[0-9]{2}' {{ fluentd_log }}"
      register: fmt_probe
      changed_when: false
      failed_when: false

    - name: Fail if the log format is unrecognized
      ansible.builtin.fail:
        msg: >
          No lines in {{ fluentd_log }} start with YYYY-MM-DD. This backfill keys off
          fluentd's default timestamp; adjust the awk match for a custom <log> format.
      when: fmt_probe.rc != 0

    - name: Detect backlog (any dated lines that are not today)
      ansible.builtin.shell:
        cmd: "grep -oE '^[0-9]{4}-[0-9]{2}-[0-9]{2}' {{ fluentd_log }} | grep -vx '{{ today }}' | head -1"
        executable: /bin/bash
      register: backlog
      changed_when: false
      failed_when: false

    - name: Backfill (runs only when there is older-than-today content)
      when: backlog.stdout | length > 0
      block:
        - name: Stop fluentd for a clean, race-free swap
          ansible.builtin.service:
            name: "{{ fluentd_service }}"
            state: stopped

        - name: Timestamped backup of the pre-split log
          ansible.builtin.copy:
            src: "{{ fluentd_log }}"
            dest: "{{ fluentd_log }}.backfill-bak-{{ today }}-{{ ansible_date_time.epoch }}"
            remote_src: true
            owner: root
            group: root
            mode: "0640"
          when: backup_log | bool

        - name: Split by day, zip each past day as fluentd-ddmmyy.zip, keep today in the live log
          ansible.builtin.shell:
            cmd: |
              set -euo pipefail
              DIR="{{ log_dir }}"; LOG="{{ fluentd_log }}"; TODAY="{{ today }}"
              awk -v dir="$DIR" -v today="$TODAY" '
                match($0, /^[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]/) { cur = substr($0, 1, 10) }
                { if (cur=="") next;
                  if (cur==today) print > (dir "/__today.tmp");
                  else            print > (dir "/__day_" cur ".tmp") }
              ' "$LOG"
              created=0
              for f in "$DIR"/__day_*.tmp; do
                [ -e "$f" ] || continue
                d=${f#"$DIR"/__day_}; d=${d%.tmp}
                IFS=- read -r y m dd <<<"$d"
                short="${dd}${m}${y:2:2}"
                mv "$f" "$DIR/fluentd-${short}"
                zip -jmq "$DIR/fluentd-${short}.zip" "$DIR/fluentd-${short}"
                touch -d "$d 00:00:00" "$DIR/fluentd-${short}.zip"
                created=$((created+1))
              done
              : > "$LOG"
              [ -f "$DIR/__today.tmp" ] && cat "$DIR/__today.tmp" >> "$LOG"
              rm -f "$DIR/__today.tmp"
              echo "ARCHIVES_CREATED=$created"
            executable: /bin/bash
          register: backfill_run
          changed_when: "'ARCHIVES_CREATED=0' not in backfill_run.stdout"

        - name: Enforce retention — delete archives older than {{ retention_days }} days
          ansible.builtin.shell:
            cmd: >
              find "{{ log_dir }}" -maxdepth 1 -name 'fluentd-*.zip'
              -mtime +{{ retention_days }} -delete -print
            executable: /bin/bash
          register: pruned
          changed_when: pruned.stdout | length > 0

      always:
        - name: Ensure fluentd is running again (even if the split failed)
          ansible.builtin.service:
            name: "{{ fluentd_service }}"
            state: started

    - name: Gather service state
      ansible.builtin.service_facts:

    - name: Assert fluentd is running
      ansible.builtin.assert:
        that:
          - "ansible_facts.services[fluentd_service ~ '.service'].state == 'running'"
        fail_msg: "fluentd is NOT running after backfill on this host."
        success_msg: "fluentd is running."

    - name: List archives now present
      ansible.builtin.find:
        paths: "{{ log_dir }}"
        patterns: "fluentd-*.zip"
      register: archives

    - name: Archive summary
      ansible.builtin.debug:
        msg: "{{ archives.files | map(attribute='path') | map('basename') | sort }}"