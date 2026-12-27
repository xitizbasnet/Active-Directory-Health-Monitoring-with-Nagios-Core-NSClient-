# Active Directory Health Monitoring with Nagios Core & NSClient++

![Nagios](https://img.shields.io/badge/Monitoring-Nagios_Core-blue)
![Windows Server](https://img.shields.io/badge/Platform-Windows_Server-0078D4)
![Active Directory](https://img.shields.io/badge/Directory-Active_Directory-red)
![NSClient++](https://img.shields.io/badge/Agent-NSClient++-green)
![Level](https://img.shields.io/badge/Level-Beginner--Intermediate-brightgreen)

## 1. Introduction

Active Directory Domain Services (AD DS) is a critical component of a Windows-based enterprise network. It provides centralized authentication, authorization, user management, computer management, and directory services.

If an Active Directory server experiences high CPU usage, insufficient memory, stopped services, or authentication-related problems, users may experience login failures and other business disruptions.

**Nagios Core** is an open-source monitoring system that helps administrators identify infrastructure problems before they become major incidents.

In this project, we use:

- **Nagios Core:** Central monitoring platform.
- **NSClient++:** Windows monitoring agent installed on Active Directory servers.
- **NRPE:** Communication protocol that allows Nagios to execute monitoring checks remotely.
- **Windows Event Logs:** Source of security and system events.

### Project objectives

By completing this project, you will learn how to:

- Monitor the availability of Active Directory servers.
- Monitor CPU, memory, and disk utilization.
- Check important Active Directory Windows services.
- Monitor Windows Security Event Logs.
- Identify failed logon attempts and account lockouts.
- Configure Nagios service alerts and email notifications.
- View infrastructure health through the Nagios web interface.

---

## 2. Architecture Overview

The architecture uses a central Nagios server to monitor one or more Windows Active Directory servers.

```text
                 IT Administrator
                        |
                        |
                Nagios Web Interface
                        |
                        |
               +-------------------+
               |   Nagios Core     |
               | Monitoring Server |
               |                   |
               | NRPE Check Plugin |
               +-------------------+
                        |
                        | NRPE / TCP 5666
                        |
              -----------------------
              |                     |
              v                     v
       +---------------+     +---------------+
       | AD DS Server 1|     | AD DS Server 2|
       |               |     |               |
       | NSClient++    |     | NSClient++    |
       |               |     |               |
       | CPU / Memory  |     | CPU / Memory  |
       | Disk Usage    |     | Disk Usage    |
       | AD Services   |     | AD Services   |
       | Event Logs    |     | Event Logs    |
       +---------------+     +---------------+
              |                     |
              +----------+----------+
                         |
                         v
                 Monitoring Results
                         |
                         v
                Nagios Alerts & Reports
```

### How it works

1. NSClient++ runs as an agent on each Windows server.
2. Nagios sends monitoring requests through NRPE.
3. NSClient++ executes the requested checks locally.
4. The agent returns the check result to Nagios.
5. Nagios displays the result as OK, WARNING, CRITICAL, or UNKNOWN.
6. If a configured condition is met, Nagios can notify administrators.

---

## 3. Lab Environment

The following is an example lab environment. Replace the IP addresses and hostnames with your actual lab values.

| Component | Example Configuration |
|---|---|
| Monitoring Server | Ubuntu Server 24.04 |
| Monitoring Platform | Nagios Core |
| Active Directory Server | Windows Server 2022 |
| Directory Service | Active Directory Domain Services |
| Windows Monitoring Agent | NSClient++ |
| Remote Monitoring Protocol | NRPE |
| Nagios Server IP | 192.168.1.20 |
| AD DS Server 1 | 192.168.1.10 |
| AD DS Server 2 | 192.168.1.11 |

### Network requirements

| Source | Destination | Port | Purpose |
|---|---|---:|---|
| Nagios Server | AD DS Servers | TCP 5666 | NRPE monitoring |
| Administrator | Nagios Server | TCP 80/443 | Web interface |
| Nagios Server | Mail Relay | Depends on relay | Email notifications |

Restrict network access to the required monitoring hosts and ports.

---

## 4. Prerequisites

Before starting, make sure you have:

- A working Ubuntu monitoring server.
- Administrator access to the Windows Server machines.
- Active Directory Domain Services installed and configured.
- Network connectivity between Nagios and the Windows servers.
- A supported NSClient++ release.
- Nagios Core and Nagios Plugins installed.
- Firewall rules allowing the required monitoring traffic.

**Important:** This project uses an Ubuntu-based Nagios installation as its example. Installation paths and service names may differ depending on the operating system and installation method.

---

## 5. Install and Configure Nagios Core

### Step 1: Update Ubuntu

Connect to the monitoring server and update the package list.

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Nagios Core

Follow the official Nagios installation instructions for your Ubuntu version.

The source-based installation places the default Nagios files under:

```text
/usr/local/nagios/
```

The main configuration file is:

```text
/usr/local/nagios/etc/nagios.cfg
```

### Step 3: Start and enable Nagios

```bash
sudo systemctl start nagios.service
sudo systemctl enable nagios.service
```

Check the service status:

```bash
sudo systemctl status nagios.service
```

### Step 4: Access the Nagios web interface

Open a browser and visit:

```text
http://192.168.1.20/nagios
```

Log in using the Nagios web account created during installation.

The username is commonly:

```text
nagiosadmin
```

The password is the one configured during installation. It is not a universal default password.

---

## 6. Install and Configure NSClient++ on Windows

NSClient++ is the monitoring agent that allows Nagios to retrieve information from Windows servers.

Install NSClient++ on every Windows Active Directory server that you want to monitor.

### Step 1: Download NSClient++

Download the installer from the official website:

https://nsclient.org/

Run the installer as an administrator and follow the installation wizard.

### Step 2: Configure NSClient++

The configuration file is commonly located at:

```text
C:\Program Files\NSClient++\nsclient.ini
```

Open it using an elevated text editor.

### Step 3: Enable required modules

Add or update the following configuration:

```ini
[/modules]
CheckSystem = enabled
CheckEventLog = enabled
CheckExternalScripts = enabled
NRPEServer = enabled
```

These modules provide:

| Module | Purpose |
|---|---|
| CheckSystem | CPU, memory, disk, and system checks |
| CheckEventLog | Windows Event Log checks |
| CheckExternalScripts | Optional custom monitoring scripts |
| NRPEServer | Accepts remote NRPE requests |

### Step 4: Configure the NRPE server

Add the following settings:

```ini
[/settings/NRPE/server]
port = 5666
allowed hosts = 192.168.1.20
allow arguments = true
insecure = false
use ssl = true
```

Replace `192.168.1.20` with your actual Nagios server IP.

**Security note:** Enabling argument passing allows the monitoring server to provide arguments to remote checks. Only enable it when required, restrict the permitted source hosts, and use tightly controlled checks. Do not enable `allow nasty characters`.

For a production environment, use certificate-based NRPE authentication and encryption where supported. Do not use insecure NRPE mode as a production security design.

### Step 5: Restart NSClient++

Open PowerShell as Administrator:

```powershell
Restart-Service nscp
```

Verify that the service is running:

```powershell
Get-Service nscp
```

### Step 6: Configure the Windows Firewall

Allow NRPE traffic only from the Nagios monitoring server.

Example PowerShell command:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow NRPE from Nagios" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 5666 `
  -RemoteAddress 192.168.1.20 `
  -Action Allow
```

---

## 7. Configure Nagios to Monitor Active Directory Servers

### Exercise 1: Add Active Directory Servers to Nagios

Nagios uses configuration files to define the hosts and services that it monitors.

### Step 1: Create a server configuration directory

```bash
sudo mkdir -p /usr/local/nagios/etc/servers
```

### Step 2: Update nagios.cfg

Open the main configuration file:

```bash
sudo nano /usr/local/nagios/etc/nagios.cfg
```

Add this line if it does not already exist:

```cfg
cfg_dir=/usr/local/nagios/etc/servers
```

This tells Nagios to load configuration files from the `servers` directory.

### Step 3: Configure the NRPE command

Open the commands configuration file:

```bash
sudo nano /usr/local/nagios/etc/objects/commands.cfg
```

Add:

```cfg
define command {
    command_name    check_nrpe
    command_line    $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
}
```

This command connects to the remote Windows server and requests the named NSClient++ check.

### Step 4: Create the AD DS host configuration

Create a new file:

```bash
sudo nano /usr/local/nagios/etc/servers/adds.cfg
```

Add the following example configuration:

```cfg
define host {
    use                     generic-host
    host_name               adds-server
    alias                   Active Directory Domain Controller
    address                 192.168.1.10
    check_period            24x7
    check_interval          5
    retry_interval          1
    max_check_attempts      3
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     CPU Usage
    check_command           check_nrpe!check_cpu
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     Memory Usage
    check_command           check_nrpe!check_memory
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     Disk Usage
    check_command           check_nrpe!check_drivesize
}
```

The `generic-host` and `generic-service` templates must exist in your Nagios configuration. They are commonly included in the sample object configuration files.

### Step 5: Test the NRPE connection

From the Nagios monitoring server, run:

```bash
/usr/local/nagios/libexec/check_nrpe -H 192.168.1.10
```

A successful connection should return an NSClient++ response.

If the connection fails, check the firewall, NSClient++ service, NRPE settings, and TLS compatibility.

### Step 6: Validate and restart Nagios

Always validate the configuration before restarting:

```bash
sudo /usr/local/nagios/bin/nagios \
  -v /usr/local/nagios/etc/nagios.cfg
```

If validation succeeds:

```bash
sudo systemctl restart nagios.service
```

**Expected result:**

The AD DS server should appear in the Nagios web interface, with CPU, memory, and disk monitoring services.

---

## 8. Monitor Active Directory Services

### Exercise 2: Monitor Critical AD DS Services

Monitoring server resources alone is not enough. Active Directory depends on several Windows services.

Examples include:

| Service Name | Purpose |
|---|---|
| NTDS | Active Directory Domain Services |
| Netlogon | Domain authentication and secure channel operations |
| KDC | Kerberos authentication |
| DNS | Name resolution |
| DFSR | SYSVOL replication where configured |
| ADWS | Active Directory Web Services |

Add a service check for the Windows services.

For example, add the following to `adds.cfg`:

```cfg
define service {
    use                     generic-service
    host_name               adds-server
    service_description     Active Directory NTDS
    check_command           check_nrpe!check_service!service=NTDS
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     Netlogon Service
    check_command           check_nrpe!check_service!service=Netlogon
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     Kerberos KDC Service
    check_command           check_nrpe!check_service!service=KDC
}

define service {
    use                     generic-service
    host_name               adds-server
    service_description     DNS Service
    check_command           check_nrpe!check_service!service=DNS
}
```

The exact service-check arguments depend on the installed NSClient++ version and command syntax. Verify the command locally before adding it to Nagios.

For example, test a service check through the NSClient++ command interface or its documented command-line tools.

**Expected result:**

Nagios should report whether the selected Active Directory services are running.

A stopped critical service should cause the corresponding monitoring check to report a problem.

---

## 9. Monitor Windows Security Event Logs

### Exercise 3: Monitor Failed Logon Attempts and Account Lockouts

Windows Security Event Logs contain valuable information about authentication and account activity.

Some useful Windows Security Event IDs are:

| Event ID | Description | Monitoring Purpose |
|---:|---|---|
| 4624 | Successful logon | Authentication auditing |
| 4625 | Failed logon | Detect repeated login failures |
| 4634 | Account logoff | Session auditing |
| 4648 | Logon using explicit credentials | Credential-use auditing |
| 4720 | User account created | Account management |
| 4722 | User account enabled | Account management |
| 4724 | Password reset attempt | Password administration |
| 4740 | User account locked out | Account lockout investigation |
| 4767 | User account unlocked | Account management |
| 4771 | Kerberos pre-authentication failed | Kerberos authentication investigation |
| 4776 | Credential validation | NTLM authentication auditing |

### Step 1: Ensure the CheckEventLog module is enabled

On the Windows server, verify that `nsclient.ini` contains:

```ini
[/modules]
CheckEventLog = enabled
NRPEServer = enabled
```

### Step 2: Configure Security log access

The Security log has stricter access requirements than Application and System logs.

The NSClient++ service account must have sufficient rights to read the Security log. Security log access may require an elevated account with the appropriate privilege.

Limit event log access to the channels and checks that the monitoring server actually needs.

### Step 3: Test the event log check locally

Use the NSClient++ command interface to test a failed-logon check:

```text
check_eventlog file=Security scan-range=-1h "filter=id = 4625" "warning=count > 5" "crit=count > 20"
```

This example checks the Security log for failed logon events within the selected time window.

- WARNING: More than 5 matching events.
- CRITICAL: More than 20 matching events.
- OK: No warning or critical threshold has been reached.

For account lockouts, test:

```text
check_eventlog file=Security scan-range=-1h "filter=id = 4740" "warning=count > 0"
```

The thresholds are examples only. Tune them based on normal activity in your environment.

### Step 4: Create a dedicated Nagios command

In `commands.cfg`, add:

```cfg
define command {
    command_name    check_nrpe_eventlog
    command_line    $USER1$/check_nrpe -H $HOSTADDRESS$ -c check_eventlog -a "$ARG1$"
}
```

### Step 5: Add failed-logon monitoring

Add the following service to `adds.cfg`:

```cfg
define service {
    use                     generic-service
    host_name               adds-server
    service_description     Failed Logon Attempts
    check_command           check_nrpe_eventlog!file=Security scan-range=-1h "filter=id = 4625" "warning=count > 5" "crit=count > 20"
}
```

### Step 6: Add account-lockout monitoring

```cfg
define service {
    use                     generic-service
    host_name               adds-server
    service_description     Account Lockout Events
    check_command           check_nrpe_eventlog!file=Security scan-range=-1h "filter=id = 4740" "warning=count > 0"
}
```

The command arguments above are passed through NRPE. Test the quoting and argument handling with your installed NSClient++ and Nagios plugin versions before deploying.

**Important:** A one-hour scan window can report the same events on repeated checks. NSClient++ supports event-log bookmarks, which can help monitor newly observed events without repeatedly counting the same records. Configure and test bookmark behavior before using event counts for incident response.

Also note that successful logon events (4624) are informational audit events and are not included in the default warning/error event-log filter. Monitor them with an explicit event-ID filter and a sensible count threshold if required.

**Expected result:**

Nagios should display separate services for failed logons and account lockouts. When the configured thresholds are exceeded, the relevant service should report WARNING or CRITICAL.

---

## 10. Configure Email Notifications

### Exercise 4: Set Up Alerts for AD Performance Issues

Nagios can notify administrators when a host or service enters a problem state.

Notifications require a working notification command, contact definition, contact group, and mail delivery configuration.

### Step 1: Configure the Nagios contact

Open the contacts configuration file:

```bash
sudo nano /usr/local/nagios/etc/objects/contacts.cfg
```

Review the existing `nagiosadmin` contact.

A contact definition typically includes:

```cfg
define contact {
    contact_name                    nagiosadmin
    use                             generic-contact
    alias                           Nagios Administrator
    email                           admin@example.com
}
```

Replace `admin@example.com` with the actual administrator email address.

Make sure the `generic-contact` template and required notification commands exist in your Nagios configuration.

### Step 2: Assign the contact to the service

Example:

```cfg
define service {
    use                     generic-service
    host_name               adds-server
    service_description     CPU Usage
    check_command           check_nrpe!check_cpu
    notifications_enabled   1
    contact_groups          admins
}
```

The `admins` contact group must exist and contain the intended contact.

### Step 3: Configure email delivery

Nagios relies on external mail delivery tools and notification commands. Configure your Linux mail transfer agent or approved SMTP relay.

Test email delivery from the monitoring server before relying on Nagios notifications.

### Step 4: Validate and restart Nagios

```bash
sudo /usr/local/nagios/bin/nagios \
  -v /usr/local/nagios/etc/nagios.cfg

sudo systemctl restart nagios.service
```

**Expected result:**

When a monitored service enters a problem state and notification conditions are met, Nagios should send an email to the configured administrator.

---

## 11. View Active Directory Health in Nagios

### Exercise 5: Use the Nagios Web Interface

Once the hosts and services are configured, use the Nagios web interface to review monitoring results.

Useful interface sections include:

| Nagios Section | Purpose |
|---|---|
| Tactical Overview | Overall monitoring health |
| Host Details | Availability of monitored servers |
| Service Details | Status of individual checks |
| Host Groups | Group servers by role or location |
| Service Groups | Group related monitoring checks |
| Alerts | Review detected problems |
| Notifications | Review notification activity |

### Recommended Active Directory monitoring view

Include the following checks:

- Domain Controller availability.
- CPU utilization.
- Memory utilization.
- Disk utilization.
- NTDS service status.
- Netlogon service status.
- Kerberos KDC service status.
- DNS service status.
- Failed logon events.
- Account lockout events.

Nagios Core provides monitoring views and status summaries. It is not automatically a full analytics dashboard or long-term event-log reporting platform. For deeper historical analysis and visualization, consider integrating it with a dedicated metrics or log analytics solution.

**Expected result:**

Administrators can view the current health of monitored Active Directory servers and identify services that need attention.

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Nagios web page unavailable | Web server or Nagios not running | Check Apache and Nagios services |
| NRPE connection timeout | Firewall blocking TCP 5666 | Verify network connectivity and firewall rules |
| NSClient++ not responding | Agent service stopped | Restart the `nscp` service |
| Unknown command | Required NSClient++ module disabled | Enable the relevant module |
| CPU or memory check fails | Incorrect command or plugin configuration | Test the command directly |
| Security log check denied | Insufficient Windows privileges | Review the NSClient++ service account permissions |
| No failed logon events found | Audit policy or filter is incorrect | Verify Advanced Audit Policy and event IDs |
| Email notifications not received | SMTP or mail relay configuration issue | Test mail delivery independently |
| Nagios configuration fails | Invalid object definitions or missing templates | Run the Nagios configuration validator |

### Useful troubleshooting commands

Check Nagios:

```bash
sudo systemctl status nagios.service
```

Check Apache:

```bash
sudo systemctl status apache2.service
```

Validate Nagios configuration:

```bash
sudo /usr/local/nagios/bin/nagios \
  -v /usr/local/nagios/etc/nagios.cfg
```

Check NSClient++ on Windows:

```powershell
Get-Service nscp
```

Test the NRPE connection:

```bash
/usr/local/nagios/libexec/check_nrpe -H 192.168.1.10
```

---

## 13. Security Best Practices

Monitoring infrastructure should not introduce additional security risks.

Follow these recommendations:

1. **Restrict NRPE access:** Allow connections only from approved Nagios monitoring servers.
2. **Use TLS certificates:** Prefer certificate-based NRPE authentication and encryption.
3. **Limit remote arguments:** Avoid unnecessary argument passing and never enable dangerous argument characters.
4. **Protect Security Event Logs:** Grant only the permissions required for monitoring.
5. **Use least privilege:** Avoid running monitoring agents with excessive privileges unless a specific check requires them.
6. **Protect credentials:** Never commit passwords, API keys, or private certificates to GitHub.
7. **Secure the web interface:** Use HTTPS and restrict access to authorized administrators.
8. **Keep software updated:** Apply supported Nagios, NSClient++, and Windows security updates.
9. **Tune alert thresholds:** Avoid excessive alerts caused by normal authentication activity.
10. **Test notifications:** Verify that administrators receive alerts before relying on the monitoring system.

---

## 14. Suggested GitHub Repository Structure

Organize the project so that another administrator can reproduce the lab easily.

```text
Active-Directory-Nagios-Monitoring/
│
├── README.md
│
├── configs/
│   ├── nagios/
│   │   ├── adds.cfg
│   │   └── commands.cfg.example
│   │
│   └── nsclient/
│       └── nsclient.ini.example
│
├── docs/
│   ├── installation.md
│   ├── nrpe-configuration.md
│   ├── event-log-monitoring.md
│   ├── alert-configuration.md
│   └── troubleshooting.md
│
├── screenshots/
│   ├── nagios-dashboard.png
│   ├── ad-server-status.png
│   ├── service-monitoring.png
│   └── security-event-alerts.png
│
├── LICENSE
│
└── .gitignore
```

### Repository publishing recommendations

- Use `.example` files for configuration templates.
- Replace real IP addresses with documentation-only example addresses.
- Remove passwords, certificates, and sensitive internal details.
- Add screenshots showing successful host and service monitoring.
- Include installation notes for the exact Nagios and NSClient++ versions used in your lab.

---

## 15. Learning Outcomes

After completing this project, you should understand:

- How Nagios Core works as a centralized monitoring platform.
- How NSClient++ communicates with Nagios through NRPE.
- How to monitor Windows Server resources remotely.
- How to monitor essential Active Directory services.
- How to query Windows Security Event Logs.
- How to identify failed logons and account lockouts.
- How Nagios service states and notifications work.
- How to troubleshoot monitoring connectivity and configuration problems.
- How to apply basic security controls to a monitoring environment.

---

## 16. Official Documentation and Learning Resources

Use the official documentation when installing or troubleshooting the components.

| Resource | Documentation |
|---|---|
| Nagios Core | https://www.nagios.org/ |
| Nagios Core Installation | https://library.nagios.com/docs/nagios-core/getting-started/Nagios-Core-Installing-Nagios-Core-From-Source |
| Nagios Object Definitions | https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configobject.html |
| Nagios Notifications | https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/notifications.html |
| NSClient++ | https://nsclient.org/ |
| NSClient++ NRPE Configuration | https://nsclient.org/docs/reference/client/NRPEServer/ |
| NSClient++ Event Log Monitoring | https://nsclient.org/docs/reference/windows/CheckEventLog/ |
| NSClient++ Event Log Scenarios | https://nsclient.org/docs/scenarios/event-log/ |
| NSClient++ Security | https://nsclient.org/docs/setup/securing/ |

---

## 17. Conclusion

This project demonstrates how Nagios Core and NSClient++ can be used to monitor the health of Windows Active Directory servers.

By combining infrastructure checks, Windows service monitoring, and Security Event Log checks, administrators gain better visibility into the availability and operational condition of their domain controllers.

The project also provides practical experience with remote monitoring, alert configuration, event-log analysis, and infrastructure troubleshooting.

**The ultimate goal is to identify infrastructure problems early, reduce service interruptions, and improve the reliability of enterprise Active Directory environments.**

---

**Project 04 | Active Directory Monitoring Series**

*Built for IT administrators, Windows Server engineers, infrastructure engineers, and learners building practical enterprise monitoring skills.*
