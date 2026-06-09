cat > group_vars/all/vault.yml << 'EOF'
---
vault_vcenter_username: "administrator@vsphere.local"
vault_vcenter_password: "your_real_password_here"

vault_azure_subscription_id: ""
vault_azure_tenant_id:       ""
vault_azure_client_id:       ""
vault_azure_secret:          ""
EOF