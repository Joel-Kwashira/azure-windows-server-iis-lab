# Azure Windows Server IIS Web Hosting Lab

## Overview

This project demonstrates the deployment and configuration of a Windows Server virtual machine in Microsoft Azure and the hosting of a custom website using Internet Information Services (IIS).

The project was completed as a hands on cloud administration lab to develop practical experience with Azure virtual machines, networking, Windows Server administration, IIS, and basic web hosting.

## Architecture

```text
Internet
    |
    v
Azure Public IP
    |
    v
Network Security Group
    |
    v
Azure Virtual Network
    |
    v
Windows Server 2025 VM
    |
    v
IIS
    |
    v
Custom HTML/CSS Website
```

## Azure Resources

The following Azure resources were configured:

* Resource Group: `rg-portfolio-lab`
* Virtual Machine: `vm-win01`
* Region: South Africa North
* Operating System: Windows Server 2025 Datacenter Azure Edition
* VM Size: Standard B2ats v2
* Virtual Network: `vm-win01-vnet`
* Subnet: `default`
* Public IP: `vm-win01-ip`
* Network Security Group
* Managed OS Disk
* IIS Web Server

## Configuration

### Virtual Machine

The virtual machine was deployed using a Gen2 Windows Server 2025 image with Trusted Launch enabled.

Security features configured included:

* Secure Boot
* vTPM
* Standard SSD managed disk
* Automatic OS patching
* Automatic shutdown

The VM was configured with a system administrator account for Windows Server administration.

### Networking

A virtual network and subnet were created for the virtual machine.

The VM was assigned a public IP address and configured with network security rules allowing the required web traffic and RDP access for administration.

HTTP traffic was allowed through port 80.

RDP access was configured through port 3389 for remote administration.

### Windows Server and IIS

After connecting to the VM through Remote Desktop Protocol, Windows Server Manager was used to install the IIS Web Server role.

The default IIS website was initially verified before replacing it with a custom website.

The website files were created using:

* HTML
* CSS

The custom website was placed in:

```text
C:\inetpub\wwwroot
```

The IIS Default Document configuration was then modified so that `index.html` was loaded automatically when visitors accessed the website.

## Website

The website consists of:

```text
website/
├── index.html
└── style.css
```

The website was successfully accessed through the Azure VM's public IP address, demonstrating that the application was reachable externally through HTTP.

## Security Considerations

This project was designed as a learning environment rather than a production deployment.

Security considerations included:

* Using a Network Security Group to control inbound traffic
* Using RDP for administrative access
* Enabling Windows Defender Firewall
* Using Windows Server security features including Secure Boot and vTPM
* Enabling automatic shutdown to reduce unnecessary resource consumption
* Avoiding the exposure of passwords, credentials, tokens, and other secrets
* Removing sensitive information from screenshots before publishing them publicly

For a production environment, RDP access should be restricted to trusted source IP addresses or replaced with a more secure management approach.

## Monitoring and Management

Boot diagnostics were enabled to assist with troubleshooting VM startup issues.

Automatic shutdown was configured to help control cloud costs while using the VM as a learning environment.

Microsoft Defender for Cloud's basic free plan was enabled during deployment.

## Screenshots

### Azure VM Configuration

![Azure VM Configuration](screenshots/01-azure-vm-configuration.png)

### VM Deployment

![VM Deployment Complete](screenshots/02-vm-deployment-complete.png)

### VM Overview

![VM Overview](screenshots/03-vm-overview.png)

### Windows Server Manager

![Server Manager](screenshots/04-server-manager.png)

### IIS Installation

![IIS Installed](screenshots/05-iis-installed.png)

### Default IIS Website

![Default IIS Page](screenshots/06-default-iis-page.png)

### Custom Website

![Custom Website](screenshots/07-custom-website-live.png)

## Skills Demonstrated

* Microsoft Azure
* Azure Virtual Machines
* Azure Virtual Networks
* Azure Network Security Groups
* Azure Public IP
* Windows Server administration
* Remote Desktop Protocol
* IIS
* Web server configuration
* HTML
* CSS
* Basic cloud security
* Cloud resource management
* Cost management through automatic shutdown
* Technical documentation

## What I Learned

This project provided practical experience deploying and managing a Windows Server workload in Microsoft Azure.

I learned how to create and configure an Azure virtual machine, establish network connectivity, manage inbound traffic, connect to Windows Server using RDP, install IIS, configure a web server, deploy a custom website, and make the website accessible through a public IP address.

The project also reinforced the importance of cloud security, resource management, documentation, and controlling unnecessary cloud costs.

## Future Improvements

Potential improvements for a future version of this project include:

* Restricting RDP access to a specific trusted IP address
* Adding HTTPS using an SSL/TLS certificate
* Configuring a custom domain
* Implementing Azure Monitor alerts
* Using Infrastructure as Code with Terraform
* Deploying the website automatically through a CI/CD pipeline
* Moving the website to Azure App Service or another managed hosting platform
