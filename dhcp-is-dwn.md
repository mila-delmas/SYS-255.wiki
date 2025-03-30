# Configuring Windows DHCP in Active Directory (AD) on FS  

## **Step 1: Install and Configure DHCP on the File Server (FS01)**  
1. **Open Server Manager on the AD Server**  
   - Go to **Manage > Add Roles and Features**  
   - Select **Role-based or feature-based installation**  
2. **Install the DHCP Server Role on FS01**  
   - Choose FS01 as the target server  
   - Check **DHCP Server** and install the role  
3. **Authorize DHCP in Active Directory**  
   - When prompted, authorize it using **domain admin** credentials  
4. **Install RSAT: DHCP Tools on AD**  
   - This allows remote DHCP management from AD  
5. **Verify DHCP Configuration Access**  
   - Open **DHCP Manager** on AD to ensure you can manage FS01’s DHCP settings  

## **Step 2: Create and Configure a DHCP Scope**  
1. **Open DHCP Manager on FS01**  
   - Expand **FS01 > IPv4** and right-click **New Scope**  
2. **Enter a Scope Name**  
   - Use a clear, descriptive name  
3. **Set the IP Address Range**  
   - Example: `10.0.5.150 - 10.0.5.175`  
4. **Set Lease Duration**  
   - Example: `12 hours`  
5. **Configure DHCP Options**  
   - **Default Gateway:** Enter your **firewall’s IP**  
   - **DNS Server:** Add the **AD server’s IP**  
6. **Activate the Scope**  
   - Complete setup and confirm the scope is active  

## **Step 3: Test DHCP on a Windows 10 Workstation**  
1. **Set Network Adapter to Use DHCP**  
   - Open **Network and Sharing Center**  
   - Right-click **Ethernet/Wi-Fi** > **Properties**  
   - Select **TCP/IPv4** > **Obtain an IP address automatically**  
2. **Release and Renew IP Address**  
   ipconfig /release
   ipconfig /renew
   ipconfig /all
3. Confirm info matches and Verify in DHCP Manager
   - Open DHCP Server Tools on AD
   - Check Address Leases to confirm the workstation has an IP