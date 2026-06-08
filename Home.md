terraform-provider-scvmm


Mechanically it doesn't talk to SCVMM via a real API SDK — it works by running PowerShell scripts on a remote machine, passing the VMM server, VM name, cloud name, and template name as parameters. So it's essentially a wrapper around remote PowerShell execution against your VMM server


provider "scvmm" {
  server_ip     = var.scvmm_server_ip
  port          = var.scvmm_server_port
  user_name     = var.scvmm_server_user
  user_password = var.scvmm_server_password
}

resource "scvmm_virtual_machine" "vm" {
  vmm_server    = "WIN-XXXX"
  vm_name       = "Test_VM_demo01"
  template_name = "TestVMTemplate"
  cloud_name    = "GSL Cloud"
}

https://github.com/nahmad23/snapshot_creation.wiki.git
