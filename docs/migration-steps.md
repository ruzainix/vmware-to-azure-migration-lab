# Migration Steps

## 1. Ubuntu Installation (Local Source Environment)
Provisioned a local virtual machine in **VMware Workstation** using **Ubuntu Server 26.04.1 LTS** (1 processor x 2 cores, 2 GB RAM, 25 GB virtual disk, NAT networking).
- Set hostname to `ubuntu-cloud-lab` and created administrative user `cloudadmin`.
- Selected **Install OpenSSH Server** during setup and skipped Featured Server Snaps.

After booting into the VM, updated the local package index and upgraded installed packages:
```bash
sudo apt update
sudo apt -y upgrade
```

---

## 2. SSH Configuration
Ensured OpenSSH Server was installed, enabled at boot, and actively listening on the local VMware guest so files could be transferred remotely:
```bash
sudo apt -y install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```
- **Explanation:** `enable --now` starts the SSH daemon immediately and configures it to start automatically on reboot.

---

## 3. Nginx Installation & Sample Website Creation
Installed the Nginx web server on `ubuntu-cloud-lab` and created the source HTML workload (`Northstar Demo Company`):
```bash
sudo apt -y install nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

Created the source webpage at `/var/www/html/index.html` and verified local delivery:
```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!doctype html>
<html lang="en">
<head> <meta charset="utf-8"><title>Cloud Migration Lab</title></head>
<body>
<h1>Northstar Demo Company</h1>
<p>Local VMware server source workload.</p>
<p>Project: VMware to Microsoft Azure migration.</p>
</body>
</html>
EOF

curl -I http://localhost
curl http://localhost
hostname -I
```
- **Explanation:** `curl -I` confirmed an `HTTP/1.1 200 OK` response header, while `hostname -I` retrieved the VMware NAT IP address needed for SCP transfer.

---

## 4. Azure VM Deployment
Provisioned the target cloud infrastructure in the **Microsoft Azure Portal**:
- **Resource Group:** `rg-cloud-migration-lab`
- **Region:** East Asia
- **Virtual Machine Name:** `vm-web-migration`
- **Operating System:** Linux (Ubuntu 24.04 LTS)
- **VM Size:** `Standard B2ats v2` (2 vCPUs, 1 GiB memory)
- **Networking:** `vnet-eastasia-1` / `snet-eastasia-1` with a public IP address
- **Authentication:** SSH public-key authentication (`azureuser`), downloading the private key (`vm-web-migration_key.pem`) locally to Windows.

---

## 5. NSG Configuration
Configured inbound firewall rules on Network Security Group `vm-web-migration-nsg` (attached to NIC `vm-web-migration80`):
- **Priority 300 (`HTTP`):** Allow `TCP` port `80` from `Any` source to allow public browser verification of the demo site.
- **Priority 320 (`SSH`):** Allow `TCP` port `22` strictly from my workstation's public IP (`175.x.x.x`).
- **Default Rules (`65000–65500`):** Retained default `DenyAllInBound` rule to block all other unsolicited external traffic.

---

## 6. SCP File Transfer
Transferred the website file from the local VMware guest to the Windows host, and then securely uploaded it to the Azure VM using `scp`:

1. **Pull `index.html` from VMware Ubuntu to Windows PowerShell:**
   ```powershell
   scp cloudadmin@<LOCAL_VM_IP>:/var/www/html/index.html .
   ```
   - **Explanation:** Copies the source HTML file from the local VMware guest into the current Windows working directory.

2. **Push `index.html` from Windows PowerShell to the Azure VM:**
   ```powershell
   scp -i "C:\Users\mdruz\Downloads\vm-web-migration_key.pem" .\index.html azureuser@<AZURE_PUBLIC_IP>:/home/azureuser/
   ```
   - **Explanation:** Authenticates with the downloaded `.pem` private key and uploads `index.html` into `azureuser`'s home directory on Azure.

---

## 7. Website Deployment on Azure
Connected to the Azure VM via SSH from Windows PowerShell:
```powershell
ssh -i "C:\Users\mdruz\Downloads\vm-web-migration_key.pem" azureuser@<AZURE_PUBLIC_IP>
```

Installed Nginx on the Azure VM, moved the uploaded file into the Nginx web root, set proper file ownership, and reloaded the web server:
```bash
sudo apt update
sudo apt -y install nginx
sudo systemctl enable --now nginx

sudo cp /home/azureuser/index.html /var/www/html/index.html
sudo chown www-data:www-data /var/www/html/index.html
sudo systemctl reload nginx

curl -I http://localhost
curl http://localhost
```
- **Explanation:** Replacing `/var/www/html/index.html`, assigning ownership to the `www-data` service account, and reloading Nginx switched the live server from the default Nginx welcome page to the migrated *Northstar Demo Company* site.