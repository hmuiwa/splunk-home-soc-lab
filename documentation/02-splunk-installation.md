# 02 – Splunk Enterprise Installation

## 1. Introduction

This chapter documents the installation of Splunk Enterprise on an Ubuntu Server virtual machine. Splunk Enterprise will serve as the central SIEM platform for collecting, searching, monitoring and analysing security logs in the home SOC lab.

## 2. Objectives

The objectives of this stage are to:

- Download the Splunk Enterprise installation package.
- Install Splunk Enterprise on Ubuntu Server.
- Complete the initial Splunk setup.
- Start the Splunk service.
- Enable Splunk to start automatically when the server boots.
- Access the Splunk Web interface from a browser.
- Verify that the installation was successful.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating system | Ubuntu Server |
| SIEM platform | Splunk Enterprise |
| Installation package | Linux `.deb` package |
| Splunk Web port | 8000 |
| Installation directory | `/opt/splunk` |

## 4. Download Splunk Enterprise

Visit the official Splunk Enterprise download page:

https://www.splunk.com/en_us/download/splunk-enterprise.html

Select the Linux `.deb` package for the appropriate system architecture.

After downloading the package, transfer it to the Ubuntu Server VM if you downloaded it on another computer.

Alternatively, copy the direct download URL provided by Splunk and download it using:

```bash
wget -O splunk.deb "PASTE_THE_SPLUNK_DOWNLOAD_URL_HERE"
```

Verify that the package exists:

```bash
ls -lh splunk.deb
```

## 5. Install Splunk Enterprise

Install the downloaded Debian package using:

```bash
sudo dpkg -i splunk.deb
```

If the installation reports missing dependencies, run:

```bash
sudo apt --fix-broken install
```

Then check that the Splunk installation directory exists:

```bash
ls -l /opt/splunk
```

## 6. Start Splunk for the First Time

Run the following command to start Splunk and accept the licence agreement:

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

During the initial setup, follow the prompts to create the Splunk administrator account.

**Important:** Use a strong password and keep it private. Do not include your password in screenshots, documentation or GitHub commits.

## 7. Enable Automatic Startup

Configure Splunk to start automatically when Ubuntu boots:

```bash
sudo /opt/splunk/bin/splunk enable boot-start
```

This helps ensure that the SIEM service becomes available again after a server restart.

## 8. Verify the Splunk Service

Check the service status:

```bash
sudo /opt/splunk/bin/splunk status
```

You can also check whether Splunk is listening on port 8000:

```bash
sudo ss -tulnp | grep 8000
```

A successful installation should show the Splunk service running and listening on its web interface port.

## 9. Access Splunk Web

Find the Ubuntu Server IP address:

```bash
hostname -I
```

From a browser on your host computer, open:

```text
http://UBUNTU_SERVER_IP:8000
```

Replace `UBUNTU_SERVER_IP` with the actual IP address of your Ubuntu Server.

Log in using the administrator credentials created during the initial setup.

If the page does not load, check:

- Whether Splunk is running.
- Whether you are using the correct server IP address.
- Whether the VM network mode allows your host computer to reach the server.
- Whether a firewall is blocking TCP port 8000.

## 10. Installation Verification

The installation is considered successful when:

- Splunk Enterprise is installed in `/opt/splunk`.
- The Splunk service starts without errors.
- The service status reports that Splunk is running.
- Splunk Web is accessible through a browser.
- The administrator can log in successfully.
- Automatic startup has been configured.


## 11. Conclusion

Splunk Enterprise was installed on the Ubuntu Server virtual machine and configured to start automatically during system boot. The Splunk Web interface provides access to the SIEM platform.

This completes the installation stage. The next stage will focus on configuring Splunk for the home SOC lab, including the initial settings required for log collection and analysis.