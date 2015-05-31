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
V-21965 - Specify Search Order for device driver source locations - Enabled: Do not search Windows Update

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
