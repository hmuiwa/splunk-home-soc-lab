# 01 - Ubuntu Server Setup

## 1. Introduction

This document covers the preparation and deployment of Ubuntu Server as the foundation of a personal Security Operations Centre (SOC) lab.

Ubuntu Server will host Splunk Enterprise, which will be used to collect, index, search and analyse security logs from connected systems.

The server is deployed as a virtual machine using Oracle VirtualBox, allowing the environment to operate independently of the host operating system.

## 2. Lab Architecture

The lab consists of the following components:

| Component | Purpose |
|---|---|
| Windows 11 | Host operating system and monitoring endpoint |
| Oracle VirtualBox | Virtualisation platform |
| Ubuntu Server 24.04 LTS | SIEM server operating system |
| Splunk Enterprise | Log collection and analysis platform |

## 3. System Requirements

The following virtual machine resources are recommended:

| Resource | Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Architecture | 64-bit AMD64 |
| RAM | 4 GB |
| CPU | 2 virtual processors |
| Storage | 40 GB |
| Network Adapter | Bridged Adapter or Host-only |

## 4. Ubuntu Server Installation

### 4.1 Downloading Ubuntu Server

Ubuntu Server was obtained from the official Ubuntu website.

Download page:

https://ubuntu.com/download/server

The Ubuntu Server 24.04 LTS AMD64 ISO image was selected.

### 4.2 Creating the Virtual Machine

A new virtual machine was created in Oracle VirtualBox.

The following configuration was applied:

1. Created a new virtual machine named `Splunk-SOC-Server`.
2. Selected Linux as the operating system.
3. Selected Ubuntu (64-bit).
4. Allocated 4 GB of RAM.
5. Assigned two virtual processors.
6. Created a 40 GB virtual hard disk.
7. Attached the Ubuntu Server ISO image.

### 4.3 Installing Ubuntu Server

The virtual machine was started using the attached ISO image.

The installation process involved:

1. Selecting the installation language.
2. Configuring keyboard settings.
3. Selecting the Ubuntu Server installation option.
4. Configuring network settings.
5. Configuring storage allocation.
6. Creating an administrator user account.
7. Installing the Ubuntu Server system.
8. Restarting the virtual machine after installation.

After installation, the ISO image was detached where necessary to allow the system to boot from its virtual hard disk.

## 5. Initial System Configuration

After logging into Ubuntu Server, the system was updated to ensure that the latest available package information and updates were installed.

### 5.1 Updating Package Repositories

```bash
sudo apt update
```

### 5.2 Upgrading Installed Packages

```bash
sudo apt upgrade -y
```

### 5.3 Installing Essential Utilities

```bash
sudo apt install wget curl net-tools -y
```

These utilities provide additional functionality for downloading software, testing network connectivity and inspecting network configurations.

## 6. Network Configuration

Network connectivity is essential because the Ubuntu Server will need to download Splunk Enterprise and communicate with other lab machines.

### 6.1 Identifying the Server IP Address

The following command was used to inspect network interfaces:

```bash
ip addr
```

Alternatively:

```bash
hostname -I
```

The assigned IP address was identified for subsequent access to Splunk Web.

### 6.2 Testing Internet Connectivity

Connectivity was tested using:

```bash
ping -c 4 google.com
```

Successful responses indicate that the server can resolve the domain and communicate with the external network.

## 7. Verification

The Ubuntu Server installation and preparation were verified using the following commands.

Check the operating system:

```bash
lsb_release -a
```

Check the kernel version:

```bash
uname -r
```

Check available disk space:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check network configuration:

```bash
ip addr
```

## 8. Expected Outcome

Upon completing this stage, the environment should have:

- A functioning Ubuntu Server 24.04 LTS virtual machine.
- Adequate CPU, memory and storage resources.
- Updated system packages.
- Essential network utilities installed.
- Working network connectivity.
- An assigned IP address for future SIEM access.

## 9. Evidence Collection

The following screenshots should be captured and included in the repository:

| Evidence | Description |
|---|---|
| Screenshot 01 | VirtualBox virtual machine configuration |
| Screenshot 02 | Ubuntu Server login terminal |
| Screenshot 03 | Ubuntu operating system version |

## 10. Conclusion

The Ubuntu Server environment has been prepared as the foundation for the Splunk SOC lab.

The system is now ready for the next stage, which involves downloading and installing Splunk Enterprise to provide centralised log collection and security analysis capabilities.

## 11. References

- Ubuntu Server: https://ubuntu.com/server
- Ubuntu Server Documentation: https://documentation.ubuntu.com/server/
- Oracle VirtualBox: https://www.virtualbox.org/