# SRElab
I want to simulate real enterprise deployment of public facing app

My setup is
Dell Optiplex 7080 SFF - i7-10700/64GBs RAM/ 1TB SSD for VM storage/ 500 GB SSD storage split between OS and ISO/QCOW2 images
Mikrotik hEX S simulating Border ISP Router whish is connected to my main home router via OSPF
Intel Intel NUC5CPYH 120 GB SSD for OS / 2x 2.5 HDDs connected via USB 3.0 for backups

Software stack:
Proxmox VE 9.3.1 as hypervizor
Proxmox Backup Server
Opnsense
Gitea
Hashicorp Vault (Might change to openbao later)
Ansible
Terraform
Alma Linux 9.9
