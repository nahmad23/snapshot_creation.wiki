pip install ansible
ansible-galaxy collection install -r requirements.yml
# Azure SDK (the playbook also auto-installs this, but doing it up front is cleaner):
pip install msrestazure azure-mgmt-compute azure-mgmt-resource azure-identity azure-core azure-common
