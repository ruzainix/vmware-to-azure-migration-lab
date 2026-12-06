# Migration Validation Results

## Test Results

| Test | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- |
| **Ubuntu SSH** | SSH service active | `ssh.service` active and listening on `ubuntu-cloud-lab`; SCP pull succeeded | Passed |
| **Local Nginx** | HTTP 200 | `nginx.service` active (running); `curl -I http://localhost` returned `HTTP/1.1 200 OK` and rendered locally | Passed |
| **Azure VM** | VM running | `vm-web-migration` (`Standard B2ats v2`, Ubuntu 24.04) deployed and `Running` in East Asia | Passed |
| **Azure SSH** | Successful connection | Authenticated via `ssh -i` using `vm-web-migration_key.pem` as `azureuser` | Passed |
| **Website migration** | Website accessible | `http://<AZURE_PUBLIC_IP>` loaded the *Northstar Demo Company* page in browser | Passed |
| **NSG** | Required ports restricted | Inbound TCP 22 restricted to admin public IP (`175.x.x.x`); TCP 80 open for HTTP demo | Passed |

---

## Issues Encountered

1. **Missing Destination Argument in `scp` Command**
   - **Problem:** Running `scp cloudadmin@<LOCAL_VM_IP>:/var/www/html/index.html` without a target path failed because no local destination directory was specified.
   - **Resolution:** Added the trailing `.` (`scp cloudadmin@<LOCAL_VM_IP>:/var/www/html/index.html .`) to download `index.html` directly into the active Windows PowerShell directory.

2. **SSH Executed from Inside the Local Linux VM Instead of Windows**
   - **Problem:** Running `ssh -i "C:\Users\mdruz\Downloads\vm-web-migration_key.pem" ...` inside the VMware Ubuntu terminal resulted in `No such file or directory` and `Permission denied (publickey)` because the Linux guest could not access the Windows `C:\` filesystem.
   - **Resolution:** Switched to the Windows PowerShell terminal where the `.pem` private key was stored and executed `scp` and `ssh` from there.

3. **Duplicate Arguments in SSH Command**
   - **Problem:** Accidentally pasting `ssh -i` and `azureuser@<AZURE_PUBLIC_IP>` twice in a single line caused SSH to connect and attempt to execute `azureuser@<AZURE_PUBLIC_IP>` as a remote bash command (`command not found`).
   - **Resolution:** Re-ran the clean single-instance `ssh -i "<path-to-key>" azureuser@<AZURE_PUBLIC_IP>` command to open an interactive shell cleanly.

4. **Default Nginx Welcome Page Displayed Initially**
   - **Problem:** After installing Nginx on the Azure VM, browsing to the public IP initially showed the default *Welcome to nginx!* page.
   - **Resolution:** Copied the migrated `index.html` into `/var/www/html/index.html`, set ownership to `www-data:www-data`, ran `sudo systemctl reload nginx`, and refreshed the browser (`Ctrl + F5`) to confirm the *Northstar Demo Company* page rendered.

---

## Conclusion

The manual workload migration from a local VMware Workstation Ubuntu Server (`ubuntu-cloud-lab`) to a Microsoft Azure Linux VM (`vm-web-migration`) was completed and validated. Both local and cloud web endpoints returned HTTP 200 responses serving the migrated *Northstar Demo Company* application, while Azure Network Security Group rules restricted administrative SSH access to a single trusted IP address. Following evidence capture and GitHub documentation, the `rg-cloud-migration-lab` resource group was scheduled for deletion to prevent ongoing cloud charges.