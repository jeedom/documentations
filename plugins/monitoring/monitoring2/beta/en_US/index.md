# Plugin monitoring

This plugin allows you to monitor systems; it features several engines: CLI (bash), SNMP, ping, and URL

> **IMPORTANT**
>
> This plugin is quite complex, so you'll need to read the documentation carefully and have some prior knowledge. IT IS NOT PLUG-AND-PLAY

# Setup

After downloading the plugin, simply activate it.

# Equipment

You can access the Monitoring settings from the Plugins menu, then Monitoring

- Device Name
- Parent object
- Category
- Enable
- Visible
- Update frequency: using cron (e.g., \*/15 \* \* \* \*)
- Motor: the motor to be activated for the specific device.
- Bash/Shell Settings
		- Mode: local or remote (if local, nothing else needs to be filled in)
		- IP
		- Username
		- Password
- SNMP Settings
		- IP
		- Protocol
		- Username
		- Password
		- Authentication mode
		- Security
		- Priv protocol
		- Passphrase
- Ping settings
		- IP

# Motor

SNMP
----

The SNMP engine allows you to connect to SNMP-enabled devices and retrieve values. Below are examples of SNMP OIDs.

### General OIDs

#### Load

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.10.1.3.1 | 1-minute load |
| .1.3.6.1.4.1.2021.10.1.3.2 | 5-minute Load |
| .1.3.6.1.4.1.2021.10.1.3.3 | 15-minute Load |

#### CPU

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.11.9.0 | Percentage of user CPU time |
| .1.3.6.1.4.1.2021.11.50.0 | Raw user CPU time |
| .1.3.6.1.4.1.2021.11.10.0 | Percentages of system CPU time |
| .1.3.6.1.4.1.2021.11.52.0 | Raw system CPU time |
| .1.3.6.1.4.1.2021.11.11.0 | Percentages of idle CPU time |
| .1.3.6.1.4.1.2021.11.53.0 | Raw idle CPU time |
| .1.3.6.1.4.1.2021.11.51.0 | Raw nice CPU time |

#### Memory Statistics

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.4.3.0 | Total Swap Size |
| .1.3.6.1.4.1.2021.4.4.0 | Available Swap Space |
| .1.3.6.1.4.1.2021.4.5.0 | Total RAM in the machine |
| .1.3.6.1.4.1.2021.4.6.0 | Total free RAM |
| .1.3.6.1.4.1.2021.4.11.0 | Total RAM used |
| .1.3.6.1.4.1.2021.4.13.0 | Total Shared RAM |
| .1.3.6.1.4.1.2021.4.14.0 | Total Buffered RAM |
| .1.3.6.1.4.1.2021.4.15.0 | Total Cached Memory |

#### Disk

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.9.1.2.X | Path where the disk is mounted |
| .1.3.6.1.4.1.2021.9.1.3.X | Device path for the partition |
| .1.3.6.1.4.1.2021.9.1.6.X | Total size of the disk/partition (kBytes) |
| .1.3.6.1.4.1.2021.9.1.7.X | Available disk space |
| .1.3.6.1.4.1.2021.9.1.8.X | Disk space used |
| .1.3.6.1.4.1.2021.9.1.9.X | Percentage of disk space used     |
| .1.3.6.1.4.1.2021.9.1.10.X | Percentage of inodes used on disk    |

#### System

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.1.3.0 | System Uptime |

### VMware OIDs

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.25.2.3.1.6.6 | Memory usage |
| .1.3.6.1.4.1.6876.1.2.0 | VMware Version |

### Synology OIDs

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.1.5.1.0 | Model |
| .1.3.6.1.4.1.6574.1.5.3.0 | DSM Version |
| .1.3.6.1.4.1.6574.1.1.0 | System Status |
| .1.3.6.1.4.1.6574.3.1.1.2.0 | Displays the RAID status |
| .1.3.6.1.4.1.6574.1.4.2.0 | CPU fan |
| .1.3.6.1.4.1.6574.1.4.1.0 | System Fan |
| .1.3.6.1.4.1.2021.11.9.0 | CPU Load |
| .1.3.6.1.4.1.6574.1.2.0 | System Temp |
| .1.3.6.1.4.1.6574.2.1.1.5.X | Status of disk X (starting at 0)    |
| .1.3.6.1.4.1.6574.2.1.1.6.X | Temperature of disk X (starts at 0) |
| .1.3.6.1.4.1.6574.3.1.1.2.X | RAID X status (starts at 0) |
| .1.3.6.1.4.1.6574.6.1.1.3.1 | Number of users logged in via CIFS |
| .1.3.6.1.4.1.6574.6.1.1.3.2 | Number of users logged in via AFP |
| .1.3.6.1.4.1.6574.6.1.1.3.3 | Number of users logged in via NFS |
| .1.3.6.1.4.1.6574.6.1.1.3.4 | Number of users logged in via FTP |
| .1.3.6.1.4.1.6574.6.1.1.3.5 | Number of users logged in via SFTP |
| .1.3.6.1.4.1.6574.6.1.1.3.6 | Number of users connected via HTTP/HTTPS |
| .1.3.6.1.4.1.6574.6.1.1.3.7 | Number of users logged in via TELNET |
| .1.3.6.1.4.1.6574.6.1.1.3.8 | Number of users logged in via SSH |
| .1.3.6.1.4.1.6574.6.1.1.3.9 | Number of users logged in as OTHER |

### Synology UPS OIDs

| OID | Data |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.4.1.1.0 | Model |
| .1.3.6.1.4.1.6574.4.2.1.0 | Status |
| .1.3.6.1.4.1.6574.4.2.12.1.0 | Load |
| .1.3.6.1.4.1.6574.4.3.1.1.0 | Battery status |
| .1.3.6.1.4.1.6574.4.3.6.1.0 | Battery life |

### OIDs calculated by the plugin

| OID | Data |
|--------------------------------------|--------------------------------------|
| sysuptime | Formatted system uptime |
| memoryused | Actual memory usage |
| cpuused | Average CPU usage in VMware |
| vmwarerunvm | Number of VMs running on VMware     |
| diskused::X | Disk X usage |
| networkin::X | Average output throughput of interface X |
| networkout::X | Average input throughput of interface X |
| runprocess::X | Returns the number of X processes currently running |

Ping
----

For the ping command, there are two possible commands:

| Command | Data |
|--------------------------------------|--------------------------------------|
| ping | Ping result |
| latency | latency test |

CLI
---

Here you can use any Bash commands or commands provided by the plugin:

| Command | Data |
|--------------------------------------|--------------------------------------|
| cpufreq | CPU frequency |
| cputemp | CPU Temperature |
| cpuusage | CPU usage (%) |
| memuse | % of memory used |
| swap | % of swap used |
| loadavg15 | 15-minute load |
| uptime | Machine uptime |
| hdduse::\#mount\# | % usage of mount point *mount* |

URL
---

| Command | Data |
|--------------------------------------|--------------------------------------|
| access::\#url\#::\#username\#::\#password\# | Test access to a URL with *url*: URL to test (e.g. <http://www.google.fr>), *username*: username (if required), *password*: user password (may be left blank) |
