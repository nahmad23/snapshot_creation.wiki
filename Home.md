---
# fluentd-log-rotation.yml
#
# Keeps today's fluentd log plain, zips rotated logs from the last 1-10 days,
# and deletes anything older than 10 days.
#
# Requires the community.general collection (for the archive/zip module):
#   ansible-galaxy collection install community.general

- name: Rotate and clean up fluentd logs
  hosts: fluentd_servers          # <-- change to your inventory group/host
  become: true

  vars:
    log_dir: /var/log/fluentd
    active_log: fluentd.log        # today's live log - left untouched, never zipped
    retention_days: 10             # delete anything older than this

  tasks:
    - name: Check the log directory exists
      ansible.builtin.stat:
        path: "{{ log_dir }}"
      register: log_dir_stat

    - name: Stop if the log directory is missing
      ansible.builtin.fail:
        msg: "{{ log_dir }} does not exist on this host."
      when: not log_dir_stat.stat.exists

    # ----------------------------------------------------------------------
    # 1. DELETE rotated logs / old zips older than retention_days
    # ----------------------------------------------------------------------
    - name: Find logs older than {{ retention_days }} days
      ansible.builtin.find:
        paths: "{{ log_dir }}"
        patterns: "fluentd.log.*"   # matches rotated files AND existing .zip files
        age: "{{ retention_days }}d"
        age_stamp: mtime
      register: expired_logs

    - name: Delete logs older than {{ retention_days }} days
      ansible.builtin.file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ expired_logs.files }}"
      loop_control:
        label: "{{ item.path }}"

    # ----------------------------------------------------------------------
    # 2. ZIP rotated logs from yesterday back to retention_days
    #    (today's logs and the active fluentd.log are left plain)
    # ----------------------------------------------------------------------
    - name: Find rotated logs to compress (1 to {{ retention_days }} days old)
      ansible.builtin.find:
        paths: "{{ log_dir }}"
        patterns: "fluentd.log.*"   # the active 'fluentd.log' has no suffix, so it's never matched
        excludes: "*.zip"           # skip anything already zipped
        age: 1d                     # older than 1 day -> leaves today's logs plain
        age_stamp: mtime
      register: logs_to_zip

    - name: Compress each rotated log into its own .zip (and remove the original)
      community.general.archive:
        path: "{{ item.path }}"
        dest: "{{ item.path }}.zip"
        format: zip
        remove: true
      loop: "{{ logs_to_zip.files }}"
      loop_control:
        label: "{{ item.path }}"

    - name: Preserve the original date on each new .zip
      ansible.builtin.file:
        path: "{{ item.path }}.zip"
        modification_time: "{{ '%Y%m%d%H%M.%S' | strftime(item.mtime) }}"
      loop: "{{ logs_to_zip.files }}"
      loop_control:
        label: "{{ item.path }}.zip"