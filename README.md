# SPLUNK ENTERPRISE INSTALLATION AND CONFIGURATION ON UBUNTU SERVER

**Project:** Home Security Operations Centre (SOC) Lab  
**Technology:** Splunk Enterprise  
**Operating System:** Ubuntu Server 24.04 LTS  
**Virtualisation Platform:** Oracle VirtualBox  
**Installation Type:** Standalone SIEM Deployment  
**License:** Splunk Enterprise Free License (500 MB/day)

---

## 1. Introduction

This project documents the installation and initial configuration of Splunk Enterprise on an Ubuntu Server virtual machine running in Oracle VirtualBox.

Splunk Enterprise is a Security Information and Event Management (SIEM) platform used to collect, index, monitor, search and analyse machine-generated data. It enables security analysts to investigate system activities, identify suspicious behaviour and detect potential security incidents.

The objective of this project is to establish a functional SIEM environment for practical cybersecurity training, particularly Windows Event Log monitoring and security incident investigation.

## 2. Project Objectives

The main objectives are to:

1. Deploy Splunk Enterprise on Ubuntu Server.
2. Configure the server for SIEM operations.
3. Access and manage Splunk through its web interface.
4. Configure the appropriate Splunk license.
5. Prepare the environment to receive Windows Event Logs.
6. Practise security monitoring, threat detection and log analysis.

## 3. Lab Environment and Requirements

The following resources are used for the deployment.

| Component | Configuration |
|---|---|
| Host operating system | Windows 11 |
| Virtualisation | Oracle VirtualBox |
| SIEM server | Ubuntu Server 24.04 LTS |
| SIEM platform | Splunk Enterprise |
| RAM | 4 GB minimum |
| CPU | 2 virtual processors |
| Storage | 40 GB |
| Network | Bridged Adapter or Host-only |
| Web interface port | TCP 8000 |
| Data receiving port | TCP 9997 (future configuration) |

## 4. Installation and Configuration Procedure

### 4.1 Preparing Ubuntu Server

After installing Ubuntu Server in VirtualBox, the first step was to update the operating system and install the necessary utilities.

The package repositories were updated using:

```bash
sudo apt update
```

Available system upgrades were installed using:

```bash
sudo apt upgrade -y
```

Additional utilities were installed:

```bash
sudo apt install wget curl net-tools -y
```

These utilities provide functionality for downloading installation packages, testing connectivity and inspecting network configurations.

### 4.2 Verifying Network Connectivity

Network connectivity was checked to ensure that the Ubuntu Server could access the internet and download Splunk.

The following command was executed:

```bash
ping -c 4 google.com
```

The server's network configuration was inspected using:

```bash
ip addr
```

The assigned IP address was identified for subsequent access to the Splunk web interface.

### 4.3 Downloading Splunk Enterprise

Splunk Enterprise was obtained from the official Splunk website.

Official download page:

https://www.splunk.com/en_us/download/splunk-enterprise.html

The Linux Debian package (.deb) was selected for installation on Ubuntu Server.

The package was downloaded using:

```bash
wget -O splunk.deb "DOWNLOAD_URL_FROM_OFFICIAL_SPLUNK_PAGE"
```

The downloaded package was checked using:

```bash
ls -lh splunk.deb
```

### 4.4 Installing Splunk Enterprise

The downloaded Debian package was installed using the Debian package manager:

```bash
sudo dpkg -i splunk.deb
```

The installation placed Splunk Enterprise in its default directory:

```text
/opt/splunk
```

The installation status can be verified using:

```bash
dpkg --status splunk
```

### 4.5 Initial Splunk Configuration

After installation, Splunk Enterprise was started using:

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

During the initial startup process, the license agreement was accepted and an administrator username and password were configured.

These credentials are required to access the Splunk management interface.

### 4.6 Configuring Automatic Startup

To ensure that Splunk starts automatically when the Ubuntu Server boots, the following command was executed:

```bash
sudo /opt/splunk/bin/splunk enable boot-start
```

This configures Splunk to start during subsequent system startups.

### 4.7 Verifying Splunk Service Status

The Splunk service status was checked using:

```bash
sudo /opt/splunk/bin/splunk status
```

A successful installation should indicate that the Splunk daemon (splunkd) is running.

### 4.8 Accessing Splunk Web Interface

Splunk Enterprise provides a web-based management interface accessible through a browser.

The Ubuntu Server IP address was obtained using:

```bash
hostname -I
```

The web interface can be accessed using:

```text
http://UBUNTU_SERVER_IP:8000
```

The administrator credentials configured during the initial startup are used to sign in.

## 5. License Configuration

Splunk Enterprise initially provides a 60-day Enterprise Trial license.

For continued home lab practice, the intention is to use the perpetual Splunk Free license.

The Free license provides:

- Up to 500 MB of indexed data per day.
- Continued use without a trial expiry.
- Search and analysis functionality.
- Basic log monitoring and investigation capabilities.

Some Enterprise features, including alerts and role-based user management, are unavailable under the Free license.

License management is available through:

**Settings → Licensing**

The license can be changed to Free when the trial period expires.

## 6. Planned SIEM Configuration

After completing the initial deployment, the next phase involves integrating a Windows endpoint with Splunk.

The Windows machine will generate security events, while Splunk will collect and analyse the logs.

The planned activities include:

1. Installing Splunk Universal Forwarder on Windows 11.
2. Configuring Windows Event Log collection.
3. Configuring Splunk to receive forwarded data.
4. Creating an index for Windows security events.
5. Monitoring successful and failed authentication attempts.
6. Investigating suspicious account activity.
7. Developing dashboards for security monitoring.

### Windows Event IDs for Investigation

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 1102 | Audit log cleared |

## 7. Expected Outcomes

Upon successful completion, the environment should provide:

- A functioning Splunk Enterprise installation.
- An accessible Splunk web interface.
- A configured administrator account.
- A working SIEM server on Ubuntu.
- A foundation for Windows Security Event Log collection.
- An environment for practising security monitoring and incident investigation.

## 8. Conclusion

This project establishes the foundation of a personal Security Operations Centre lab using Splunk Enterprise and Ubuntu Server.

The deployment provides an opportunity to develop practical SIEM administration, log analysis, security monitoring and incident investigation skills.

The next phase will focus on integrating Windows 11 with Splunk Universal Forwarder to collect real security events and investigate suspicious activities using Splunk Search Processing Language (SPL).

## 9. References

- Splunk Enterprise Downloads: https://www.splunk.com/en_us/download/splunk-enterprise.html
- Splunk Linux Installation Documentation: https://help.splunk.com/en/splunk-enterprise/get-started/install-and-upgrade/10.6/install-splunk-enterprise-on-linux-or-macos/install-on-linux
- Splunk Licensing Documentation: https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.6/start-splunk-enterprise-and-perform-initial-tasks/install-your-license
- Ubuntu Server Documentation: https://ubuntu.com/server/docs
