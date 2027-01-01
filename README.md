# Controlling Inbound Traffic to a Windows Virtual Machine with a Network Security Group

## Objective

Configure network security group inbound rules for RDP and HTTP traffic to a Windows Server virtual machine in West Europe, install Internet Information Services, and validate external web access.

## Resources Created

- Virtual machine `VM1`, Standard B2s, Windows Server 2025 Datacenter, West Europe
- Network interface `vm1322`, private IP address `172.16.0.4`
- Public IP address `VM1-ip`, static Standard IPv4, `20.224.131.17`
- Virtual network `vnet-westeurope-1`, `172.16.0.0/16`
- Subnet `snet-westeurope-1`, `172.16.0.0/24`
- Network security group `VM1-nsg` attached to `vm1322`
- ARM template `template.json` at the repository root

## Implementation

### 1. Inspect the virtual machine

Reviewed `VM1` in the Azure Portal to confirm it was running Windows Server 2025 Datacenter with private IP address `172.16.0.4` and public IP address `20.224.131.17`.

![Virtual machine overview](images/01-virtual-machine-overview.png)

### 2. Allow inbound RDP traffic

Configured inbound rule `myport_3389` on `VM1-nsg` with priority 100 to allow TCP traffic to port 3389 from the Internet.

![Allow RDP inbound rule](images/02-allow-rdp-inbound-rule.png)

### 3. Install Internet Information Services

Connected to `VM1` over Remote Desktop and installed the Web Server (IIS) role with Server Manager.

![Install IIS role](images/03-install-iis-role.png)

### 4. Test IIS locally

Opened `http://localhost` in Microsoft Edge on `VM1` and confirmed the default Internet Information Services page loaded.

![Test IIS locally](images/04-test-iis-locally.png)

### 5. Allow inbound HTTP traffic

Added inbound rule `myport_80` on `VM1-nsg` with priority 110 to allow TCP traffic to port 80 from the Internet.

![Allow HTTP inbound rule](images/05-allow-http-inbound-rule.png)

### 6. Review the deployed resources

Reviewed the resource group to confirm `VM1`, `VM1-ip`, `VM1-nsg`, `vm1322`, the disk, and `vnet-westeurope-1` in West Europe.

![Resource group resources](images/06-resource-group-resources.png)

## Validation

Opened `http://20.224.131.17` from an external browser and confirmed the Internet Information Services page loaded through the HTTP inbound rule.

![Validate HTTP access](images/07-validate-http-access.png)

## Key Learnings

- Network security group inbound rule priorities
- Allowing RDP and HTTP traffic to a virtual machine
- Installing the Web Server (IIS) role with Server Manager
- Testing a web server locally before external access
- Validating inbound traffic from an external browser
