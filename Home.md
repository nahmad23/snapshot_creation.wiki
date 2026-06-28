---
# Playbook: create_snapshots.yml
# Supports both VMware vCenter VMs and Azure VMs from a single CSV.
# vCenter hostnames and Azure resource groups come from the CSV —
# no infrastructure prompts. The snapshot name is auto-generated
# (yyyymmdd-security-Updates) and the inventory CSV defaults to
# vm_inventory.csv — neither is prompted. Only vCenter credentials
# (when vCenter VMs are present) and the snapshot description are asked.
#
# CSV columns required:
#   vm_name        - VM display name (must match exactly in vCenter or Azure)
#   platform       - "vcenter" or "azure"
#   datacenter     - vCenter datacenter name  /  Azure region (e.g. eastus)
#   vcenter        - vCenter hostname or IP   /  leave blank for Azure
#   resource_group - leave blank for vCenter  /  Azure resource group name

- name: Load CSV inventory and gather credentials
  hosts: localhost
  gather_facts: false

  vars_files:
    - vars/azure_vault.yml

  vars:
    # Snapshot name is auto-generated — never prompted.
    # Format: yyyymmdd-security-Updates  (e.g. 20260624-security-Updates)
    snapshot_name: "{{ now(fmt='%Y%m%d') }}-security-Updates"

    # Default inventory CSV — auto-picked, never prompted.
    # Override at runtime only if needed: -e "csv_file=/path/to/other.csv"
    csv_file: "{{ playbook_dir }}/vm_inventory.csv"

  vars_prompt:
    - name: snapshot_description
      prompt: "Snapshot description"
      private: false
      default: "Automated snapshot before change"

  tasks:
    - name: Validate CSV file exists
      ansible.builtin.stat:
        path: "{{ csv_file }}"
      register: csv_stat

    - name: Abort if CSV file not found
      ansible.builtin.fail:
        msg: "CSV file '{{ csv_file }}' not found. Please check the path."
      when: not csv_stat.stat.exists

    - name: Load VM inventory from CSV
      community.general.read_csv:
        path: "{{ csv_file }}"
      register: vm_csv

    - name: Validate CSV has required columns
      ansible.builtin.fail:
        msg: >
          CSV is missing required columns.
          Required: vm_name, platform, datacenter, vcenter, resource_group.
          Found: {{ vm_csv.list[0].keys() | list }}
      when: >
        vm_csv.list | length == 0 or
        'vm_name'        not in vm_csv.list[0] or
        'platform'       not in vm_csv.list[0] or
        'datacenter'     not in vm_csv.list[0] or
        'vcenter'        not in vm_csv.list[0] or
        'resource_group' not in vm_csv.list[0]

    - name: Split VMs by platform
      ansible.builtin.set_fact:
        vcenter_vms_all: "{{ vm_csv.list | selectattr('platform', 'equalto', 'vcenter') | list }}"
        azure_vms:       "{{ vm_csv.list | selectattr('platform', 'equalto', 'azure')   | list }}"

    - name: Extract unique vCenter hostnames
      ansible.builtin.set_fact:
        vcenter_hosts: "{{ vcenter_vms_all | map(attribute='vcenter') | unique | list | sort }}"

    - name: Show platforms and counts detected in CSV
      ansible.builtin.debug:
        msg:
          - "CSV loaded: {{ vm_csv.list | length }} total VMs"
          - "  VMware vCenter VMs : {{ vcenter_vms_all | length }} across {{ vcenter_hosts | length }} vCenter(s)"
          - "  Azure VMs          : {{ azure_vms | length }}"

    # -------------------------------------------------------------------------
    # vCenter credentials — prompted only when vCenter VMs are present
    # -------------------------------------------------------------------------
    - name: "Prompt — vCenter username (shared for all vCenters)"
      ansible.builtin.pause:
        prompt: "vCenter username (e.g. administrator@vsphere.local)"
      register: vc_user_input
      when: vcenter_vms_all | length > 0

    - name: "Prompt — vCenter password"
      ansible.builtin.pause:
        prompt: "vCenter password (used for all vCenters)"
        echo: false
      register: vc_pass_input
      no_log: true
      when: vcenter_vms_all | length > 0

    # -------------------------------------------------------------------------
    # Build credential maps
    # -------------------------------------------------------------------------
    - name: Build vCenter credentials map (shared for all vCenters)
      ansible.builtin.set_fact:
        vcenter_creds: >-
          {{ vcenter_creds | default({}) | combine({
               item: {
                 'host':     item,
                 'user':     vc_user_input.user_input,
                 'password': vc_pass_input.user_input
               }
             }) }}
      loop: "{{ vcenter_hosts }}"
      loop_control:
        label: "{{ item }}"
      no_log: true
      when: vcenter_vms_all | length > 0

    - name: Build Azure credentials from vault
      ansible.builtin.set_fact:
        azure_creds:
          subscription_id: "{{ vault_azure_subscription_id }}"
          tenant:          "{{ vault_azure_tenant_id }}"
          client_id:       "{{ vault_azure_client_id }}"
          secret:          "{{ vault_azure_secret }}"
      no_log: true
      when: azure_vms | length > 0

    - name: Build VMs-by-vCenter map
      ansible.builtin.set_fact:
        vms_by_vcenter: >-
          {{ vms_by_vcenter | default({}) | combine({
               item: vcenter_vms_all | selectattr('vcenter', 'equalto', item) | list
             }) }}
      loop: "{{ vcenter_hosts }}"
      when: vcenter_vms_all | length > 0

    - name: Store snapshot metadata and initialise results list
      ansible.builtin.set_fact:
        snap_name: "{{ snapshot_name }}"
        snap_desc: "{{ snapshot_description }}"
        snapshot_results: []
        cacheable: false

    - name: Inventory summary
      ansible.builtin.debug:
        msg: >-
          Platforms detected:
          {% if vcenter_hosts | length > 0 %}
          VMware vCenter ({{ vcenter_hosts | length }} vCenter(s)):
          {% for vc in vcenter_hosts %}
            {{ vc }}: {{ vms_by_vcenter[vc] | length }} VMs
          {% endfor %}
          {% endif %}
          {% if azure_vms | length > 0 %}
          Azure: {{ azure_vms | length }} VMs across
          {{ azure_vms | map(attribute='resource_group') | unique | list | length }} resource group(s)
          {% endif %}

# ---------------------------------------------------------------------------
# VMware vCenter snapshots
# ---------------------------------------------------------------------------
- name: Create snapshots on all vCenters
  hosts: localhost
  gather_facts: false

  tasks:
    - name: Process snapshots for each vCenter
      ansible.builtin.include_tasks: tasks/snapshot_vcenter.yml
      loop: "{{ vcenter_hosts | default([]) }}"
      loop_control:
        loop_var: current_vc_host
        label: "{{ current_vc_host }}"
      when: vcenter_hosts | default([]) | length > 0

# ---------------------------------------------------------------------------
# Azure VM snapshots
# ---------------------------------------------------------------------------
- name: Create snapshots for Azure VMs
  hosts: localhost
  gather_facts: false

  vars:
    azure_venv: /opt/ansible-azure-venv

  tasks:
    # -------------------------------------------------------------------------
    # Provision an isolated virtualenv for the Azure Python SDK.
    # Never uses --break-system-packages / system pip — that path aborts on
    # Debian-managed packages (e.g. apt's `packaging`) and silently installs
    # nothing. The venv has its own site-packages, so it can't collide.
    # -------------------------------------------------------------------------
    - name: Locate azure.azcollection's requirements.txt
      ansible.builtin.find:
        paths:
          - "{{ lookup('env', 'HOME') }}/.ansible/collections/ansible_collections/azure/azcollection"
          - /usr/share/ansible/collections/ansible_collections/azure/azcollection
          - /usr/lib/python3/dist-packages/ansible_collections/azure/azcollection
        patterns: "requirements.txt"
        recurse: false
      register: az_req_file
      when: azure_vms | default([]) | length > 0

    - name: Fail loudly if azure.azcollection's requirements.txt can't be found
      ansible.builtin.fail:
        msg: >-
          Could not find azure.azcollection's requirements.txt under the searched paths.
          Run: find / -path "*ansible_collections/azure/azcollection/requirements.txt" 2>/dev/null
          and add the parent directory to the paths list in this task.
      when:
        - azure_vms | default([]) | length > 0
        - az_req_file.files | default([]) | length == 0

    - name: Install Azure Python SDK into a dedicated virtualenv
      ansible.builtin.pip:
        requirements: "{{ az_req_file.files[0].path }}"
        virtualenv: "{{ azure_venv }}"
        virtualenv_command: "python3 -m venv"
      when: azure_vms | default([]) | length > 0

    - name: Use the Azure virtualenv's Python for the rest of this play
      ansible.builtin.set_fact:
        ansible_python_interpreter: "{{ azure_venv }}/bin/python3"
      when: azure_vms | default([]) | length > 0

    - name: Process Azure VM snapshots
      ansible.builtin.include_tasks: tasks/snapshot_azure.yml
      when: azure_vms | default([]) | length > 0

# ---------------------------------------------------------------------------
# Combined final report
# ---------------------------------------------------------------------------
- name: Final combined report
  hosts: localhost
  gather_facts: false

  tasks:
    - name: Per-source snapshot results
      ansible.builtin.debug:
        msg:
          - "=== {{ item.source }} ==="
          - "  Total VMs : {{ item.total }}"
          - "  Succeeded : {{ item.succeeded | length }}"
          - "  Failed    : {{ item.failed | length }}"
          - "  Failed VMs: {{ item.failed if item.failed else 'none' }}"
      loop: "{{ snapshot_results }}"
      loop_control:
        label: "{{ item.source }}"

    - name: Overall snapshot report
      ansible.builtin.debug:
        msg:
          - "========================================="
          - " SNAPSHOT RUN COMPLETE"
          - "========================================="
          - " Snapshot name : {{ snap_name }}"
          - " CSV inventory : {{ vm_csv.list | length }} VMs total"
          - " VMware vCenters: {{ vcenter_hosts | default([]) | length }}"
          - " Azure VMs      : {{ azure_vms | default([]) | length }}"
          - "-----------------------------------------"
          - " Total succeeded : {{ snapshot_results | map(attribute='succeeded') | map('length') | sum }}"
          - " Total failed    : {{ snapshot_results | map(attribute='failed')    | map('length') | sum }}"
          - "========================================="

    - name: List all failed VMs across all sources
      ansible.builtin.debug:
        msg: "FAILED on {{ item.0.source }}: {{ item.1 }}"
      loop: >-
        {{ snapshot_results
           | selectattr('failed', 'ne', [])
           | subelements('failed') }}
      loop_control:
        label: "{{ item.1 }}"
      when: snapshot_results | map(attribute='failed') | map('length') | sum > 0

    - name: Fail playbook if any snapshot failed
      ansible.builtin.fail:
        msg: >-
          {{ snapshot_results | map(attribute='failed') | map('length') | sum }}
          VM(s) failed to snapshot. See list above.
      when: snapshot_results | map(attribute='failed') | map('length') | sum > 0