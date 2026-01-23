# 🌐 Azure Hub-and-Spoke Virtual Network Lab

This repository documents my step-by-step process for designing and configuring a Hub-and-Spoke network architecture in Microsoft Azure. The lab simulates a real-world cloud migration scenario for a web-based application using Azure Virtual Networks, subnets, and VNet peering.

# 📌 Project Overview

The goal of this lab was to build a secure and scalable network foundation in Azure that supports:

- 🖥️ Application hosting using a spoke virtual network  
- 🛡 Centralized security via a hub virtual network  
- 🔐 Private and secure communication using VNet peering  
- 🌐 Proper IP address planning and subnet segmentation  

This environment mirrors enterprise Azure networking patterns commonly used in production environments.

# 🛠️ Lab Setup

| Component        | Details                                            |
|------------------|----------------------------------------------------|
| Cloud Platform   | Microsoft Azure                                    |
| Region           | East US                                            |
| Architecture     | Hub-and-Spoke                                      |
| Virtual Networks | app-vnet (spoke), hub-vnet (hub)                   |
| Address Spaces   | 10.0.0.0/16 (app-vnet), 10.1.0.0/16 (hub-vnet)     |
| Subnets          | Frontend, Backend, AzureFirewallSubnet             |
| Security         | Network Security Groups, Private Subnets          |
| Connectivity     | Virtual Network Peering                            |
| Outbound Access  | NAT Gateway                                        |

# 🧾 Implementation Steps

### 1️⃣ Access Azure Portal  
Logged into the Microsoft Azure Portal and verified subscription and available credits.

### 2️⃣ Locate Virtual Networks  
Navigated to Virtual Networks from the Azure portal menu to begin network creation.

### 3️⃣ Create Application Virtual Network (app-vnet)  
Created app-vnet with an address space of 10.0.0.0/16 in the East US region.

### 4️⃣ Create Frontend Subnet  
Configured a Frontend subnet (10.0.1.0/24) to host web servers.

### 5️⃣ Configure NAT Gateway  
Attached a NAT Gateway to the frontend subnet to enable secure outbound internet access.

### 6️⃣ Create Network Security Group  
Created and associated nsg-frontend to control inbound and outbound traffic.

### 7️⃣ Review and Deploy app-vnet  
Validated settings and successfully deployed the application virtual network.

### 8️⃣ Create Hub Virtual Network (hub-vnet)  
Created hub-vnet to act as the central network for security and shared services.

### 9️⃣ Create Azure Firewall Subnet  
Added a required AzureFirewallSubnet with a /26 address range.

### 🔟 Enable Private Subnet  
Enabled private subnet settings to remove default outbound internet access.

### 1️⃣1️⃣ Review and Deploy hub-vnet  
Validated configuration and deployed the hub virtual network.

### 1️⃣2️⃣ Initiate Virtual Network Peering  
Navigated to the Peering section of app-vnet.

### 1️⃣3️⃣ Configure Bidirectional Peering  
Configured peering links between app-vnet and hub-vnet allowing private communication.

### 1️⃣4️⃣ Verify Peering Connection  
Confirmed both VNets were fully synchronized and connected.

# 🛠️ Troubleshooting & Issue Resolution

During peering configuration, an IP address overlap error was encountered:

🚫 **Issue:** Both VNets were initially configured with `10.0.0.0/16`, which prevented peering.

### ✅ Resolution Steps:

- Identified the overlapping address space error  
- Deleted conflicting subnets in hub-vnet  
- Updated the hub address space to `10.1.0.0/16`  
- Recreated the AzureFirewallSubnet  
- Successfully re-attempted VNet peering  

All troubleshooting steps are documented with screenshots in this repository.

# 📚 Lessons Learned

✅ Virtual networks must use non-overlapping IP address spaces to enable peering  
✅ Proper IP planning is critical before subnet creation  
✅ Azure Firewall requires a dedicated subnet with a specific name and size  
✅ NAT Gateways are recommended for private subnets requiring outbound access  
✅ Hub-and-spoke architecture improves security and scalability  

# ✅ Conclusion

This lab resulted in a fully functional Azure Hub-and-Spoke network architecture with secure, private communication between virtual networks. The environment is now suitable for:

- 🛡 Azure Firewall deployment  
- 🖥 Virtual machine workloads  
- 🔐 Secure application networking  
- 🌐 Enterprise-scale Azure network designs  

# 📄 Full Report

📥 **Azure Hub-and-Spoke Virtual Network Lab.pdf**  
_(Downloadable PDF including screenshots, configuration details, and troubleshooting steps.)_

[Azure Hub-and-Spoke Virtual Network Lab.docx](https://github.com/user-attachments/files/24810389/Azure.Hub-and-Spoke.Virtual.Network.Lab.docx)
