Source: http://iase.disa.mil/stigs/app-security/browser-guidance/Pages/index.aspx

# Administrative Templates

## Windows Components

### Internet Explorer
- V-3427 - Security Zones: Use only machine settings - ENABLED
- V-3428 - Security Zones: Do not allow users to change policies - ENABLED
- V-3429 - Security Zones: Do not allow users to add/delete sites - ENABLED
- V-3430 - Make proxy settings per-machine (rather than per user) - DISABLED
- V-14245 - Do Not Allow Users to enable or Disable Add-Ons - DISABLED
- V-15490 - Disable changing Automatic Configuration settings - ENABLED
- V-15492 - Prevent participation in the Customer Experience Improvement Program - ENABLED
- V-15494 - Turn off the Security Settings Check feature - DISABLED
- V-15574 - Disable AutoComplete for forms - ENABLED
- V-15579 - Turn off Crash Detection - ENABLED
- V-15581 - Turn on the auto-complete feature for user names and passwords on forms - DISABLED
- V-17296 - Prevent running First Run Wizard - ENABLED, Go directly to home page
- V-22108 - Prevent Managing SmartScreen Filter - ENABLED, Off
- V-30774 - Turn off add-on performance notifications - ENABLED
- V-30775 - Turn off Browser Geolocation - ENABLED
- V-30776 - Turn on Suggested Sites - DISABLED
- V-30778 - Turn off ActiveX opt-in prompt - ENABLED
- V-34425 - Install new versions of Internet Explorer automatically - DISABLED

#### Accelerators
- V-34474 - Turn off Accelerators - ENABLED

#### Compatibility View
- V-22147 - Include updated Web site lists from Microsoft - DISABLED

#### Delete Browsing History
- V-21887 - Disable Configuring History - ENABLED, 40
- V-22148 - Allow deleting browsing history on exit - DISABLED
- V-22149 - Prevent Deleting Web sites that the User has Visited - ENABLED

#### Internet Control Panel

##### Advanced Page
- V-15497 - Allow active content from CDs to run on user machines - DISABLED
- V-6238 - Turn off Encryption Support - ENABLED + Use SSL 3.0 and TLS 1.0
- V-15499 - Allow software to run or install even if the signature is invalid - DISABLED
- V-15500 - Allow third-party browser extensions - DISABLED
- V-15502 - Check for server certificate revocation - ENABLED
- V-15503 - Check for signatures on downloaded programs - ENABLED
- V-30777 - Automatically check for Internet Explorer updates - DISABLED
- V-34414 - Always send Do Not Track header - ENABLED
- V-34461 - Turn on Enhanced Protected Mode - ENABLED
- V-34610 - Do not allow ActiveX controls to run in Protected Mode when Enhanced Protected Mode is enabled - ENABLED

##### Security Page
- V-6239 - Turn on certificate address mismatch warning - ENABLED
- V-15504 - Intranet Sites: Include all network paths (UNCs) - DISABLED

###### Internet Zone
- V-6243 - Download signed ActiveX controls - ENABLED, DISABLED for dropdown
- V-6244 - Download unsigned ActiveX controls - ENABLED, DISABLED for dropdown
- V-6245 - Initialize and script ActiveX controls not marked as safe - ENABLED, DISABLED for dropdown
- V-6248 - Allow font downloads - ENABLED, DISABLED for dropdown
- V-6249 - Java permissions - ENABLED, Disable Java
- V-6250 - Access data sources across domains - ENABLED, DISABLED for dropdown
- V-6243 - Allow drag and drop or copy and paste files - ENABLED, DISABLED for dropdown
- V-6255 - Launching applications and files in an IFRAME - ENABLED, DISABLED for dropdown
- V-6256 - Navigate windows and frames across different domains - ENABLED, DISABLED for dropdown
- V-6259 - Userdata persistence - ENABLED, DISABLED for dropdown
- V-6260 - Allow cut, copy or paste operations from the clipboard via script - ENABLED, DISABLED for dropdown
- V-6262 - Logon options - ENABLED, Prompt for user name and password
- V-15507 - Allow script-initiated windows without size or position constraints - ENABLED, Disabled
- V-15509 - Allow Scriptlets - ENABLED, Disabled
- V-15513 - Automatic prompting for file downloads - ENABLED, Disabled
- V-15521 - Loose XAML files - ENABLED, Disabled
- V-15523 - Enable MIME Sniffing - ENABLED, Disabled
- V-15525 - Turn Off First-Run Opt-In - ENABLED, Disable
- V-15527 - Turn on Protected Mode - ENABLED, Enable
- V-15529 - Use Pop-up Blocker - ENABLED, Enable
- V-15533 - Web sites in less privileged Web content zones can navigate into this zone - ENABLED, Disabled
- V-22152 - Allow scripting of Internet Explorer WebBrowser controls - ENABLED, Disable
- V-22153 - Include local path when user is uploading files to a server - ENABLED, Disable
- V-22154 - Show security warning for potentially unsafe files - ENABLED, Prompt
- V-22155 - Allow only approved domains to use ActiveX controls without prompt - ENABLED, Enable
- V-22156 - Turn on Cross-Site Scripting (XSS) Filter - ENABLED, Enable
- V-22634 - Allow updates to status bar via script - ENABLED, Disable
- V-22635 - Run .NET Framework-reliant components not signed with Authenticode - ENABLED, Disable
- V-22636 - Run .NET Framework-reliant components signed with Authenticode - ENABLED, Disable
- V-34458 - Enable dragging of content from different domains across windows - ENABLED, Disabled
- V-34459 - Enable dragging of content from different domains within a window - ENABLED, Disabled
- V-34489 - Render Legacy Filters - ENABLED, Disable

###### Intranet Zone
- V-6267 - Java Permissions - ENABLED + High Safety

###### Local Machine Zone
- V-15515 - Java Permissions - ENABLED, Disable Java

###### Locked-Down Internet Zone
- V-15519 - Java Permissions - ENABLED, Disable Java

###### Locked-Down Intranet Zone
- V-15517 - Java Permissions - ENABLED, Disable Java

###### Locked-Down Local Machine Zone
- V-15516 - Java Permissions - ENABLED, Disable Java

###### Locked-Down Restricted Sites Zone
- V-15520 - Java Permissions - ENABLED, Disable Java

###### Locked-Down Trusted Sites Zone
- V-15518 - Java Permissions - ENABLED, Disable Java

###### Restricted Sites Zone
- V-6289 - Download signed ActiveX controls - ENABLED, Disabled
- V-6290 - Download unsigned ActiveX controls - ENABLED, Disabled
- V-6291 - Initialize and script ActiveX controls not marked as safe - ENABLED, Disabled
- V-6292 - Run ActiveX controls and plugins - ENABLED, Disabled
- V-6293 - Script ActiveX controls marked safe for scripting - ENABLED, Disabled
- V-6294 - Allow file downloads, ENABLED, Disabled
- V-6295 - Allow font downloads - ENABLED, Disabled
- V-6297 - Access data sources across domains - ENABLED, Disabled
- V-6298 - Allow META REFRESH - ENABLED, Disabled
- V-6301 - Allow drag and drop or copy and paste files - ENABLED, Disabled
- V-6302 - Allow installation of desktop items, ENABLED, Disabled
- V-6303 - Launching applications and files in an IFRAME - ENABLED, Disabled
- V-6304 - Navigate windows and frames across different domains - ENABLED, Disabled
- V-6307 - Userdata persistence - ENABLED, Disabled
- V-6308 - Allow active scripting - ENABLED, Disabled
- V-6309 - Allow cut, copy or paste operations from the clipboard via script - ENABLED, Disabled
- V-6311 - Logon options - ENABLED, Anonymous logon
- V-7007 - Java permissions - ENABLED, Disable Java
- V-15508 - Allow script-initiated windows without size or position constraints - ENABLED, Disabled
- V-15522 - Loose XAML files - ENABLED, Disable
- V-15524 - Enable MIME Sniffing - ENABLED, Disable
- V-15526 - Turn Off First-Run Opt-In - ENABLED, Disable
- V-15528 - Turn on Protected Mode - ENABLED, Enable
- V-15530 - Use Pop-up Blocker - ENABLED, Enable
- V-15534 - Web sites in less privileged Web content zones can navigate into this zone - ENABLED, Disable
- V-15545 - Allow binary and script behaviors - ENABLED, Disable
- V-15546 - Automatic prompting for file downloads - ENABLED, Disable
- V-15560 - Run .NET Framework-reliant components not signed with Authenticode - ENABLED, Disable
- V-15561 - Run .NET Framework-reliant components signed with Authenticode - ENABLED, Disable
- V-15562 - Scripting of Java applets - ENABLED, Disabled
- V-22157 - Allow scripting of Internet Explorer WebBrowser controls - ENABLED, Disable
- V-22158 - Include local path when user is uploading files to a server - ENABLED, Disable
- V-22159 - Show security warning for potentially unsafe files - ENABLED, Disable
- V-22160 - Allow only approved domains to use ActiveX controls without prompt - ENABLED, Enable
- V-22161 - Turn on Cross-Site Scripting (XSS) Filter - ENABLED, Enable
- V-22637 - Allow Scriptlets - ENABLED, Disable
- V-22638 - Allow updates to status bar via script - ENABLED, Disable
- V-34458 - Enable dragging of content from different domains across windows - ENABLED, Disabled
- V-34460 - Enable dragging of content from different domains within a window - ENABLED, Disabled
- V-34490 - Render Legacy Filters - ENABLED, Disabled

###### Trusted Sites Zone
- V-6281 - Java Permissions - ENABLED + High Safety

#### Internet Settings

##### AutoComplete
- V-34590 - Turn off URL Suggestions - ENABLED

##### Component Updates

###### Periodic check for updates to Internet Explorer and Internet Tools
- V-15563 - Turn off changing the URL to be displayed for checking updates to Internet Explorer and Internet Tools - ENABLED
- V-15564 - Prevent specifying the update check interval (in days) - ENABLED, 30

#### Privacy
- V-22150 - Turn off InPrivate Browsing - ENABLED

#### Security Features
- V-34456 - Do not display the reveal password button - ENABLED

##### Consistent Mime Handling
- V-15548 - Internet Explorer Processes - ENABLED
- V-15565 - Internet Explorer Processes - ENABLED
- V-15566 - Internet Explorer Processes - ENABLED

##### Mime Sniffing Safety Feature
- V-15549 - Internet Explorer Processes - ENABLED
- V-15603 - Internet Explorer Processes - ENABLED
- V-15604 - Internet Explorer Processes - ENABLED

##### MK Protocol Security Restriction
- V-15550 - Internet Explorer Processes - ENABLED
- V-15551 - Internet Explorer Processes - ENABLED
- V-15568 - Internet Explorer Processes - ENABLED

##### Notification Bar
- V-30779 - Internet Explorer Processes - ENABLED
- V-30780 - Internet Explorer Processes - ENABLED
- V-30781 - Internet Explorer Processes - ENABLED

##### Protected From Zone Elevation
- V-15552 - Internet Explorer Processes - ENABLED
- V-15569 - Internet Explorer Processes - ENABLED
- V-15570 - Internet Explorer Processes - ENABLED

##### Restrict ActiveX Install
- V-22171 - Internet Explorer Processes - ENABLED
- V-22687 - Internet Explorer Processes - ENABLED
- V-22688 - Internet Explorer Processes - ENABLED

##### Restricted File Download
- V-15556 - Internet Explorer Processes - ENABLED
- V-15557 - Internet Explorer Processes - ENABLED
- V-15558 - Internet Explorer Processes - ENABLED

##### Scripted Windows Security Restrictions
- V-15559 - Internet Explorer Processes - ENABLED
- V-15571 - Internet Explorer Processes - ENABLED
- V-15572 - Internet Explorer Processes - ENABLED

# Registry
- V-6238
    - HKLM\Software\Policies\Microsoft\Windows\CurrentVersion\Internet Settings
    - Criteria: If the value SecureProtocols is REG_DWORD = a0 (hex), this is not a finding. If the value SecureProtocols is REG_DWORD = a8 (hex), this is a finding.
- V-32808
    - HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\WinTrust\Trust Providers\Software Publishing
    - REG_DWORD = 65536

# Internet Explorer

## Options

### Advanced
- V-6238 - SSL3 and TLS 1.0 - ENABLED
- V-6238 - SSL2.0 - DISABLED

#### Security
- V-32808 - Check for publisher's certificate revocation - ENABLED
