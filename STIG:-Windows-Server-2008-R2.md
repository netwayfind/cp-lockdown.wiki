Source: http://iase.disa.mil/stigs/os/windows/Pages/2008r2.aspx

# Administrative Templates

## Control Panel

### Personalization
- V-1122
    - “Enable Screen Saver” will be set to “Enabled”.
    - “Password protect the screen saver” will be set to “Enabled”.
    - “Screen Saver timeout” will be set to “Enabled: 900 seconds” (or less).

## Network

### Link-Layer Topology Discovery
- V-15696 - Turn on Mapper I/O (LLTDIO) driver - DISABLED
- V-15697 - Turn on Responder (RSPNDR) driver - DISABLED

### Microsoft Peer-to-Peer Networking Services
- V-15666 - Turn Off Microsoft Peer-to-Peer Networking Services - ENABLED

### Network Connections
- V-15667 - Prohibit installation and configuration of Network Bridge on your DNS domain network - ENABLED
- V-21960 - Require domain users to elevate when setting a network's location - ENABLED
- V-21961 - Route all traffic through the internal network - Enabled: Enabled State

### TCPIP Settings

#### IPv6 Transition Technologies
- V-26575 - 6to4 State - Enabled: Disabled State
- V-26576 - IP-HTTPS State - Enabled: Disabled State
    - IPHTTPS URL: about:blank
- V-26577 - ISATAP State - Enabled: Disabled State
- V-26578 - Teredo State - Enabled: Disabled State

### Windows Connect Now
- V-15698 - Configuration of wireless settings using Windows Connect Now - DISABLED
- V-15699 - Prohibit Access of the Windows Connect Now wizards - ENABLED

## Printers
- V-21963 - Extend Point and Print connection to search Windows Update - DISABLED

## System

### Device Installation
- V-28504 - Prevent Windows from setting an error report when a device driver requests additional software during installation - ENABLED
- V-15700 - Allow remote access to the Plug and Play interface - DISABLED
- V-15701 - Prevent creation of a system restore point during device activity that would normally prompt creation of a restore point - DISABLED
- V-15702 - Do not send a Windows error report when a generic driver is installed on a device - ENABLED
- V-21964 - Prevent device metadata retrieval from internet - ENABLED
- V-21965 - Specify Search Order for device driver source locations - Enabled: Do not search Windows Update

### Driver Installation
- V-15703 - Turn off Windows Update device driver search prompt - ENABLED

### Group Policy
- V-3469 - Turn Off Background Refresh of Group Policy - DISABLED
- V-4448 - Registry Policy Processing - ENABLED + Process even if the Group Policy objects have not changed

### Internet Communication Management

#### Internet Communication Settings
- V-3471 - Turn off Windows Error Reporting - ENABLED
- V-14255 - Turn off the "Publish to Web" task for files and folders - ENABLED
- V-14256 - Turn off Internet download for Web publishing and online ordering wizards - ENABLED
- V-14257 - Turn off the Windows Messenger Customer Experience Improvement Program - ENABLED
- V-14258 - Turn off Search Companion content file updates - ENABLED
- V-14259 - Turn off printing over HTTP - ENABLED
- V-14260 - Turn off downloading of print drivers over HTTP - ENABLED
- V-14261 - Turn off Windows Update device driver searching - ENABLED
- V-15671 - Turn off Automatic Root Certificates Update - ENABLED
- V-15672 - Turn off Event Viewer “Events.asp” links - ENABLED
- V-15673 - Turn off Internet Connection Wizard if URL connection is referring to Microsoft.com - ENABLED
- V-15674 - Turn off Internet File Association service - ENABLED
- V-15675 - Turn off Registration if URL connection is referring to Microsoft.com - ENABLED
- V-15676 - Turn off the “Order Prints” picture task - ENABLED
- V-15704 - Turn off handwriting recognition error reporting - ENABLED
- V-16020 - Turn off Windows Customer Experience Improvement Program - ENABLED
- V-16021 - Turn off Help Experience Improvement Program - ENABLED
- V-16048 - Turn off Help Ratings - ENABLED

### Logon
- V-15680 - Always use classic logon - ENABLED

### Power Management

#### Sleep Settings
- V-15705 - Require a Password When a Computer Wakes (On Battery) - ENABLED
- V-15706 - Require a Password When a Computer Wakes (Plugged In) - ENABLED

### Remote Assistance
- V-3343 - Solicited Remote Assistance - DISABLED
- V-3470 - Offer Remote Assistance - DISABLED
- V-15707 - Turn on session logging - ENABLED

### Remote Procedure Call
- V-14253 - Restrictions for Unauthenticated RPC clients - ENABLED, Authenticated
- V-14254 - RPC Endpoint Mapper Client Authentication - ENABLED

### Troubleshooting and Diagnostics

#### Microsoft Support Diagnostic Tool
- V-21967 - Microsoft Support Diagnostic Tool: Turn on MSDT interactive communication with Support Provider - DISABLED

#### Scripted Diagnostics
- V-21969 - Troubleshooting: Allow users to access online troubleshooting content on Microsoft servers from the Troubleshooting Control Panel (via Windows Online Troubleshooting Service - WOTS) - DISABLED
Windows Performance Perftrack
- V-21970 - Enable/Disable PerfTrack - DISABLED

### Windows Time Service

#### Time Providers
- V-3472 - Configure Windows NTP Client - ENABLED
- V-3472 - NtpServer - [authorized time server]

## Windows Components

### Application Compatibility
- V-21971 - Turn off Program Inventory - ENABLED

### Attachment Manager
- V-14268 - Do not preserve zone information in file attachments - DISABLED
- V-14269 - Hide mechanisms to remove zone information - ENABLED
- V-14270 - Notify antivirus programs when opening attachments - ENABLED

### AutoPlay Policies
- V-2374 - Turn off AutoPlay - Enabled:All Drives
- V-21973 - Turn off Autoplay for non-volume devices - ENABLED
- V-22692 - Default behavior for AutoRun - Enabled:Do not execute any autorun commands

### Credential User Interface
- V-14243 - Enumerate administrator accounts on elevation - DISABLED

### EMET
- V-36701 - System ASLR - ENABLED, Application Opt In
- V-36702 - Default Protections for Internet Explorer - ENABLED
- V-36703 - Default Protections for Recommended Software - ENABLED
- V-36704 - Default Protections for Popular Software - ENABLED
- V-36705 - System DEP - ENABLED, Application Opt Out
- V-36706 - System SEHOP - ENABLED, Application Opt Out

### Event Log Service

#### Application
- V-26579 - Maximum Log Size (KB) - Enabled:32768

#### Security
- V-26580 - Maximum Log Size (KB) - Enabled:196608

#### Setup
- V-26581 - Maximum Log Size (KB) - Enabled:32768

#### System
- V-26582 - Maximum Log Size (KB) - Enabled:32768

### Game Explorer
- V-15709 - Turn off downloading of game information - ENABLED
- V-21974 - Turn off game updates - ENABLED

### HomeGroup
- V-21975 - Prevent the computer from joining a homegroup - ENABLED

### Network Sharing
- V-15727 - Prevent users from sharing files within their profile - ENABLED

### Remote Desktop Services

#### Remote Desktop Connection Client
- V-14247 - Do not allow passwords to be saved - ENABLED

#### Remote Desktop Session Host
##### Connections
- V-3449 - Restrict Remote Desktop Services users to a Single Remote Desktop Services Session - ENABLED

##### Device and Resource Redirection
- V-14249 - Do not allow drive redirection - ENABLED
- V-15996 - Do not allow clipboard redirection - ENABLED
- V-15997 - Do not allow COM port redirection - ENABLED
- V-15998 - Do not allow LPT port redirection - ENABLED
- V-15999 - Do not allow supported Plug and Play device redirection - ENABLED
- V-16000 - Do not allow smart card device redirection - DISABLED

##### Printer Redirection
- V-16001 - Redirect only the default client printer - ENABLED

##### Remote Session Environment
- V-16005 - Remove "Disconnect" option from Shut Down dialog - ENABLED

##### Security
- V-3453 - Always prompt for password upon connection - ENABLED
- V-3454 - Set client connection encryption level - ENABLED + High Level
- V-4447 - Require secure RPC communication - ENABLED

##### Session Time Limits
- V-3457 - Set time limit for disconnected sessions - ENABLED
- V-3457 - End a disconnected session - 1 minute
- V-3458 - Set time limit for active but idle Remote Desktop Services sessions - ENABLED
- V-3458 - Idle session limit - 0 < x <= 15

##### Temporary Folders
- V-3455 - Do not use temporary folders per session - DISABLED
- V-3456 - Do not delete temp folder upon exit - DISABLED

### RSS Feeds
- V-15682 - Turn off downloading of enclosures - ENABLED

### Windows Anytime Upgrade
- V-21978 - Prevent Windows Anytime Upgrade from running - ENABLED

### Windows Defender
- V-15713 - Configure Microsoft Spynet Reporting - DISABLED

### Windows Error Reporting
- V-15714 - Disable Logging - DISABLED
- V-15715 - Disable Windows Error Reporting - ENABLED
- V-15717 - Do not send additional data - ENABLED

### Windows Explorer
- V-15683 - Turn off shell protocol protected mode - DISABLED
- V-15718 - Turn off heap termination on corruption - DISABLED
- V-21980 - Turn off Data Execution Prevention for Explorer - DISABLED

### Windows Installer
- V-34974 - Always install with elevated privileges - DISABLED
- V-15684 - Disable IE security prompt for Windows Installer scripts - DISABLED
- V-15685 - Enable user control over installs - DISABLED
- V-15686 - Prohibit non-administrators from applying vendor signed updates - ENABLED

### Windows Logon Options
- V-15719 - Report when logon server was not available during user logon - ENABLED

### Windows Media Digital Rights Management
- V-15722 - Prevent Windows Media DRM Internet Access - ENABLED

### Windows Media Player
- V-3480 - Prevent Automatic Updates - ENABLED
- V-15687 - Do Not Show First Use Dialog Boxes - ENABLED

#### Playback
- V-3481 - Prevent Codec Download - ENABLED

### Windows Update
- V-14250 - Configure Automatic Updates - DISABLED

# Local Security Policy

## Account Policies

### Account Lockout Policy
- V-1097 - Account lockout threshold - 0 < x <= 3
- V-1098 - Reset account lockout counter after - 60 [20?]
- V-1099 - Account lockout duration - DoD requirements? [20?]

### Password Policy
- V-1104 - Maximum password age - 0 < x <= 60 [90?]
- V-1105 - Minimum password age - 1
- V-1107 - Enforce password history - 24
- V-1150 - Password must meet complexity requirements - ENABLED
- V-2372 - Store password using reversible encryption - DISABLED
- V-6836 - Minimum password length - 14

## Local Policies

### Security Options
- V-1089 - Interactive Logon: Message text for users attempting to log on - [msg]
- V-1090 - Interactive Logon: Number of previous logons to cache (in case Domain Controller is not available) - 2
- V-1093 - Network access: Do not allow anonymous enumeration of SAM accounts and shares - ENABLED
- V-1075 - Shutdown: Allow system to be shutdown without having to log on - DISABLED
- V-1113 - Accounts: Guest account status - DISABLED
- V-1114 - Accounts: Rename guest account - not Guest
- V-1115 - Accounts: Rename administrator account - not Administrator
- V-1130 - Network access: Let everyone permissions apply to anonymous users - DISABLED
- V-1136 - Microsoft Network Server: Disconnect Clients When Logon Hours Expire - ENABLED
- V-1141 - Microsoft Network Client: Send unencrypted password to connect to third-party SMB servers - DISABLED
- V-1145 - MSS: (AutoAdminLogon) Enable Automatic Logon (not recommended) - DISABLED
- V-1151 - Devices: Prevent users from installing printer drivers - ENABLED
- V-1153 - Network security: LAN Manager authentication level - Send NTLMv2 response only\refuse LM & NTLM
- V-1154 - Interactive Logon: Do not require CTRL ALT DEL - DISABLED
- V-1157 - Interactive logon: Smart card removal behavior - Lock workstation OR Force Logoff
- V-1158 - Recovery Console: Allow floppy copy and access to all drives and folders - DISABLED
- V-1159 - Recovery Console: Allow automatic administrative logon - DISABLED
- V-1162 - Microsoft Network Server: Digitally sign communications (if Client agrees) - ENABLED
- V-1163 - Domain Member: Digitally encrypt secure channel data (when possible) - ENABLED
- V-1164 - Domain Member: Digitally sign secure channel data (when possible) - ENABLED
- V-1165 - Domain Member: Disable Machine Account Password Changes - DISABLED
- V-1166 - Microsoft Network Client: Digitally sign communications (if server agrees) - ENABLED
- V-1171 - Devices: Allowed to Format and Eject Removable Media - Administrators
- V-1172 - Interactive Logon: Prompt user to change password before expiration - 14 days
- V-1173 - System Objects: Strengthen default permissions of internal system objects (e.g. Symbolic links) - ENABLED
- V-1174 - Microsoft Network Server: Amount of idle time required before suspending a session - 15 minutes
- V-3337 - Network access: Allow anonymous SID/Name translation - Disabled
- V-3338 - Network access: Named pipes that can be accessed anonymously - no entries
- V-3339 - Network access: Remotely accessible registry paths
    - System\CurrentControlSet\Control\ProductOptions
    - System\CurrentControlSet\Control\Server Applications
    - Software\Microsoft\Windows NT\CurrentVersion
- V-3340 - Network access: Shares that can be accessed anonymously - no entries
- V-3344 - Accounts: Limit local account use of blank passwords to console logon only - ENABLED
- V-3372 - Devices: Allow Undock Without Having to Log On - DISABLED
- V-3373 - Domain Member: Maximum Machine Account Password Age - 0 < x <=30
- V-3374 - Domain Member: Require Strong (Windows 2000 or Later) Session Key - ENABLED
- V-3376 - Network access: Do not allow storage of passwords and credentials for network authentication - ENABLED
- V-3377 - Network access: Let everyone permissions apply to anonymous users - DISABLED
- V-3378 - Network access: Sharing and security model for local accounts - Classic – local users authenticate as themselves
- V-3379 - Network security: Do not store LAN Manager hash value on next password change - ENABLED
- V-3380 - Network security: Force logoff when logon hours expire - ENABLED
- V-3381 - Network security: LDAP client signing requirements - Negotiate signing
- V-3382 - Network security: Minimum session security for NTLM SSP based (including secure RPC) clients - Require NTLMv2 session security, Require 128-bit encryption (all options selected)
- V-3383 - System cryptography: Use FIPS compliant algorithms for encryption, hashing, and signing - ENABLED
- V-3385 - System Object: Require Case Insensitivity for Non-Windows Subsystems - ENABLED
- V-3479 - MSS: (SafeDllSearchMode) Enable Safe DLL search mode (recommended) - ENABLED
- V-3666 - Network security: Minimum session security for NTLM SSP based (including secure RPC) servers - Require NTLMv2 session security, Require 128-bit encryption (all options selected)
- V-4108 - MSS: (WarningLevel) Percentage threshold for the security event log at which the system will generate a warning - 90
- V-4110 - MSS: (DisableIPSourceRouting) IP source routing protection level (protects against packet spoofing) - Highest protection, source routing is completely disabled
- V-4111 - MSS: (EnableICMPRedirect) Allow ICMP redirects to override OSPF generated routes - DISABLED
- V-4112 - MSS: (PerformRouterDiscovery) Allow IRDP to detect and configure Default Gateway addresses (could lead to DoS) - DISABLED
- V-4113 - MSS: (KeepAliveTime) How often keep-alive packets are sent in milliseconds - 300000
- V-4116 - MSS: (NoNameReleaseOnDemand) Allow computer to ignore NetBIOS name release requests except from WINS servers - ENABLED
- V-4438 - MSS: (TcpMaxDataRetransmissions) How many times unacknowledged data is retransmitted (3 recommended, 5 is the default) - 3
- V-4442 - MSS: (ScreenSaverGracePeriod) The time in seconds before the screen saver grace period expires (0 recommended) - 5
- V-4443 - Network access: Remotely accessible registry paths and sub-paths - only the following:
    - Software\Microsoft\OLAP Server
    - Software\Microsoft\Windows NT\CurrentVersion\Perflib
    - Software\Microsoft\Windows NT\CurrentVersion\Print
    - Software\Microsoft\Windows NT\CurrentVersion\Windows
    - System\CurrentControlSet\Control\ContentIndex
    - System\CurrentControlSet\Control\Print\Printers
    - System\CurrentControlSet\Control\Terminal Server
    - System\CurrentControlSet\Control\Terminal Server\UserConfig
    - System\CurrentControlSet\Control\Terminal Server\DefaultUserConfiguration
    - System\CurrentControlSet\Services\Eventlog
    - System\CurrentControlSet\Services\Sysmonlog
- V-4444 - System cryptography: Force strong key protection for user keys stored in the computer - User must enter a password each time they use a key
- V-4445 - System Settings: Optional Subsystems - no entries
- V-4446 - System Settings: Use Certificate Rules on Windows Executables for Software Restriction Policies - ENABLED
- V-6831 - Domain Member: Digitally encrypt or sign secure channel data (always) - ENABLED
- V-6832 - Microsoft Network Client: Digitally sign communications (always) - ENABLED
- V-6833 - Microsoft Network Server: Digitally sign communications (always) - ENABLED
- V-6834 - Network access: Restrict anonymous access to Named Pipes and Shares - ENABLED
- V-11806 - Interactive logon: Do not display last user name - ENABLED
- V-14228 - Audit: Audit the access of global system objects - DISABLED
- V-14229 - Audit: Audit the use of Backup and Restore privilege - DISABLED
- V-14230 - Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings - ENABLED
- V-14232 - MSS: (NoDefaultExempt) Configure IPSec exemptions for various types of network traffic - Only ISAKMP is exempt (recommended for Windows Server 2003)
- V-14234 - User Account Control: Admin Approval Mode for the Built-in Administrator account - ENABLED
- V-14235 - User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode - Prompt for consent
- V-14236 - User Account Control: Behavior of the elevation prompt for standard users - Automatically deny elevation requests
- V-14237 - User Account Control: Detect application installations and prompt for elevation - ENABLED
- V-14239 - User Account Control: Only elevate UIAccess applications that are installed in secure locations - ENABLED
- V-14241 - User Account Control: Switch to the secure desktop when prompting for elevation - ENABLED
- V-14242 - User Account Control: Virtualize file and registry write failures to per-user locations - ENABLED
- V-15991 - User Account Control: Allow UIAccess applications to prompt for elevation without using the secure desktop - DISABLED
- V-16008 - User Account Control: Only elevate executables that are signed and validated - DISABLED
- V-21950 - Microsoft Network Server: Server SPN target name validation level - OFF
- V-21951 - Network Security: Allow Local System to use computer identity for NTLM - ENABLED
- V-21952 - Network Security: Allow LocalSystem NULL session fallback - DISABLED
- V-21953 - Network Security: Allow PKU2U authentication requests to this computer to use online identities - DISABLED
- V-21554 - Network Security: Configure encryption types allowed for Kerberos - ENABLED
    - RC4_HMAC_MD5
    - AES128_HMAC_SHA1
    - AES256_HMAC_SHA1
    - Future encryption types
- V-21955 - MSS: (DisableIPSourceRouting IPv6) IP source routing protection level (protects against packet spoofing) - Highest protection, source routing is completely disabled
- V-21956 - MSS: (TcpMaxDataRetransmissions IPv6) How many times unacknowledged data is retransmitted (3 recommended, 5 is the default) - 3
- V-26283 - Network access: Do not allow anonymous enumeration of SAM accounts - ENABLED
- V-26359 - Interactive Logon: Message title for users attempting to log on - [organization]

### User Rights Assignment
- V-1102 - Act as part of the operating system
    - No users or groups
- V-1155 - Deny access to this computer from the network
    - Domain System
        - Enterprise Admins Group
        - Domain Admins Group
        - All Local Administrator Accounts, except built-in Administrators group
    - All
        - Guests Group
- V-18010 - Debug Programs
    - only Administrators
- V-26469 - Access Credential Manager as a trusted caller - no entries
- V-26470 - Access this computer from the network
    - Administrators
    - Authenticated Users
- V-26471 - Adjust memory quotas for a process
    - Administrators
    - Local Service
    - Network Service
- V-26472 - Allow log on locally
    - Administrators
- V-26473 - Allow log on through Remote Desktop Services
Administrators
- V-26474 - Back up files and directories
Administrators
- V-26475 - Bypass traverse checking
    - Administrators
    - Authenticated Users
    - Local Service
    - Network Service
- V-26476 - Change the system time
    - Administrators
    - Local Service
- V-26477 - Change the time zone
    - Administrators
    - Local Service
- V-26478 - Create a pagefile
    - Administrators
- V-26479 - Create a token object - no entries
- V-26480 - Create global objects
    - Administrators
    - Service
    - Local Service
    - Network Service
- V-26481 - Create permanent shared objects
    - No users or groups
- V-26482 - Create symbolic links
    - Administrators
- V-26483 - Deny log on as a batch job
    - Domain Systems Only
        - Enterprise Admins Group
        - Domain Admins Group
    - All Systems
        - Guests Group
- V-26484 - Deny log on as a service
    - Domain
        - Enterprise Admins Group
        - Domain Admins Group
    - Non-domain
        - blank
- V-26485 - Deny log on locally
    - Domain Systems
        - Enterprise Admins Group
        - Domain Admins Group
    - All Systems
        - Guests Group
- V-26486 - Deny log on through Remote Desktop/Terminal Services
    - Domain Systems
        - Enterprise Admins Group
        - Domain Admins Group
        - All Local Administrator Accounts, except built-in Administrators group
    - All Systems
        - Guests Group
- V-26487 - Enable computer and user accounts to be trusted for delegation
    - Administrators
- V-26488 - Force shutdown from a remote system
    - Administrators
- V-26489 - Generate security audits
    - Local Service
    - Network Service
- V-26490 - Impersonate a client after authentication
    - Administrators
    - Service
    - Local Service
    - Network Service
- V-26491 - Increase a process working set
    - Administrators
    - Local Service
- V-26492 - Increase scheduling priority
    - Administrators
- V-26493 - Load and unload device drivers
    - Administrators
- V-26494 - Lock pages in memory
    - No users or groups
- V-26495 - Log on as a batch job
    - Administrators
- V-26496 - Manage auditing and security log
    - “Auditors” group
- V-26497 - Modify an object label
    - No users or groups
- V-26498 - Modify firmware environment values
    - Administrators
- V-26499 - Perform volume maintenance tasks
    - Administrators
- V-26500 - Profile single process
    - Administrators
- V-26501 - Profile system performance
    - Administrators
    - NT Service\WdiServiceHost
- V-26502 - Remove computer from docking station
    - Administrators
- V-26503 - Replace a process level token
    - Local Service
    - Network Service
- V-26504 - Restore files and directories
    - Administrators
- V-26505 - Shut down the system
    - Administrators
- V-26506 - Take ownership of files or other objects
    - Administrators

# Windows Settings

## Security Settings

### Advanced Audit Policy Configuration

#### System Audit Policies

##### Account Logon
- V-26529 - Audit Credential Validation - SUCCESS
- V-26530 - Audit Credential Validation - FAILURE

##### Account Management
- V-26531 - Audit Computer Account Management - SUCCESS
- V-26532 - Audit Computer Account Management - FAILURE
- V-26533 - Audit Other Account Management Events - SUCCESS
- V-26534 - Audit Other Account Management Events - FAILURE
- V-26535 - Audit Security Group Management - SUCCESS
- V-26536 - Audit Security Group Management - FAILURE
- V-26537 - Audit User Account Management - SUCCESS
- V-26538 - Audit User Account Management - FAILURE

##### Detailed Tracking
- V-26539 - Audit Process Creation - SUCCESS

##### Global Object Access Auditing
- V-1080 - File system to audit the Everyone group for all Failed categories
- V-1088 - Registry
    - Principle: Everyone
    - Type: Fail
    - Permissions: all categories selected

##### Logon/Logoff
- V-26540 - Audit Logoff - SUCCESS
- V-26541 - Audit Logon - SUCCESS
- V-26542 - Audit Logon - FAILURE
- V-26543 - Audit Special Logon - SUCCESS

##### Object Access
- V-26544 - Audit File System - FAILURE
- V-26545 - Audit Registry - FAILURE
- V-36669 - Audit Handle Manipulation - FAILURE

##### Policy Change
- V-26546 - Audit Audit Policy Change - SUCCESS
- V-26547 - Audit Audit Policy Change - FAILURE
- V-26548 - Audit Authentication Policy Change - SUCCESS

##### Privilege Use
- V-26549 - Audit Sensitive Privilege Use - SUCCESS
- V-26550 - Audit Sensitive Privilege Use - FAILURE

##### System
- V-26551 - Audit IPSec Driver - SUCCESS
- V-26552 - Audit IPSec Driver - FAILURE
- V-26553 - Audit Security State Change - SUCCESS
- V-26554 - Audit Security State Change - FAILURE
- V-26555 - Audit Security System Extension - SUCCESS
- V-26556 - Audit Security System Extension - FAILURE
- V-26557 - Audit System Integrity - SUCCESS
- V-26558 - Audit System Integrity - FAILURE

# Registry
- V-36439
    - if system not a member of a domain, N/A
    - Registry Hive: HKEY_LOCAL_MACHINE
    - Subkey: SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    - Value Name: LocalAccountTokenFilterPolicy
    - Type: REG_DWORD
    - Value: 0
- V-1145
    - Registry Hive: HKEY_LOCAL_MACHINE
    - Subkey: \Software\Microsoft\Windows NT\CurrentVersion\Winlogon\
    - Value Name: DefaultPassword
    - no values
- V-1152
    - HKLM\System\CurrentControlSet\Control\SecurePipeServers\Winreg
    - Administrators - Full
    - Backup Operators - Read(QENR)
    - Local Service - Read
- V-14262
    - Registry Hive: HKEY_LOCAL_MACHINE
    - Subkey: System\CurrentControlSet\Services\Tcpip6\Parameters
    - Value Name: DisabledComponents
    - Type: REG_DWORD
    - Value: 0xffffffff
- V-32282
    - All Systems
        - HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Active Setup\Installed Components
    - 64-bit systems
        - HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\Active Setup\Installed Components
    - Only read permissions for standard user accounts and groups

# Services
See Group ID V-3487

Disable the following:
- V-26600 - Fax (fax)
- V-26602 - Microsoft FTP Service (msftpsvc)
- V-26604 - Peer Networking Identity Manager (p2pimsvc)
- V-26605 - Simple TCP/IP Services (simptcp)
- V-26606 - Telnet (tlntsvr)
