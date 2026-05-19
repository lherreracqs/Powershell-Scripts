# System Administration Scripts
This branch serves as a centralized repository for automated system administration and infrastructure management scripts. 

## Included Tools

### 🛠️ PostPatch-Check
An automated post-patch validation utility designed to run immediately following Windows Update deployment. 
* **Purpose:** Streamlines enterprise patch verification by assessing system health, verifying critical service states, checking event logs, and ensuring successful host remediation before returning servers to production.

### 💾 VM-Backups
A robust VMware vSphere backup solution that leverages PowerCLI to programmatically interact with vCenter/ESXi environments.
* **Purpose:** Sequentially exports targeted virtual machines into standard, platform-agnostic `OVF/OVA` formats. 
* **Target Storage:** Engineered to support highly flexible backup destinations, seamlessly writing data directly to local attached storage (HDD/SSD) or mapped network file shares (SMB/NFS).
