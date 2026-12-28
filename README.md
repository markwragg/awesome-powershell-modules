# Awesome PowerShell Modules [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="powershell-modules.png" align="right" width="100">](https://www.powershellgallery.com/)

[![Lint Check](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/awesome-lint.yml/badge.svg)](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/awesome-lint.yml)
[![Repo Check](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/archived-check.yml/badge.svg)](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/archived-check.yml)
[![Link Check](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/link-check.yml/badge.svg)](https://github.com/markwragg/awesome-powershell-modules/actions/workflows/link-check.yml)

> A curated list of awesome PowerShell modules for package management, testing, automation, security, cloud administration, and more.

PowerShell modules package up cmdlets, functions, and resources so they can be installed, versioned, and reused across scripts. This list focuses on modules that are actively maintained and worth reaching for first.

Install any module below with `Install-Module <Name>` (PowerShellGet) or `Install-PSResource <Name>` (PSResourceGet). Add `-Scope CurrentUser` to either command to install just for your user account, without requiring administrator rights.

## Contents

- [Package & Dependency Management](#package--dependency-management)
- [Testing & Code Quality](#testing--code-quality)
- [Build & Automation](#build--automation)
- [Documentation](#documentation)
- [Development Tools](#development-tools)
- [Secrets & Security](#secrets--security)
- [Logging & Diagnostics](#logging--diagnostics)
- [Shell Experience](#shell-experience)
- [Databases](#databases)
- [Cloud & Virtualization](#cloud--virtualization)
- [Windows Administration](#windows-administration)
- [Networking](#networking)
- [Web Servers & APIs](#web-servers--apis)
- [AI & LLM Tools](#ai--llm-tools)
- [SaaS Integrations](#saas-integrations)
- [Reporting & Data Conversion](#reporting--data-conversion)
- [Parallelization](#parallelization)
- [Packaging & Deployment](#packaging--deployment)
- [Desktop & Personal Utilities](#desktop--personal-utilities)
- [Learning](#learning)
- [Fun & Novelty](#fun--novelty)

## Package & Dependency Management

- [Microsoft.PowerShell.PSResourceGet](https://github.com/PowerShell/PSResourceGet#readme) - Next-generation package manager for PowerShell modules, scripts, and DSC resources.
- [Microsoft.WinGet.Client](https://www.powershellgallery.com/packages/Microsoft.WinGet.Client) - Official module for finding, installing, updating, and managing packages through the Windows Package Manager (winget).
- [ModuleFast](https://github.com/JustinGrote/ModuleFast#readme) - Rapid, parallelized module installer for PowerShell. Prioritises speed of installation, at the expense of backwards compatibility.
- [ModuleManager](https://github.com/markwragg/PowerShell-ModuleManager#readme) - Lists installed module versions and locations, checks for updates in parallel, and updates, uninstalls, or cleans up modules in a dependency-aware way from the command line or a terminal UI.
- [PSDepend](https://github.com/PowerShellOrg/PSDepend#readme) - Declarative dependency handler for PowerShell projects, similar to Python's `pip install -r requirements.txt`.
- [WinGetExportToDsc](https://github.com/mimachniak/WinGetExportToDscv3#readme) - Converts WinGet JSON exports to DSC v3 or WinGet DSC YAML configurations.

## Testing & Code Quality

- [AzPolicyTest](https://github.com/TaoYang-Cloud/AzPolicyTest#readme) - Validates Azure Policy and Initiative definition JSON files against pre-defined Pester tests.
- [M365DeprecationScanner](https://github.com/matejpaunovski/M365DeprecationScanner#readme) - Finds deprecated and retired Microsoft 365, Entra ID, and Azure PowerShell commands in scripts and suggests replacements, as a command, PSScriptAnalyzer rule, or GitHub Action.
- [Pester](https://github.com/pester/Pester#readme) - BDD (Behaviour-Driven Development)-style test and mocking framework. Pester is the most widely used testing framework for PowerShell.
- [PSRule](https://github.com/microsoft/PSRule#readme) - Validates infrastructure as code and objects against PowerShell-defined rules.
- [PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer#readme) - Static analysis tool that checks PowerShell code against a set of best-practice rules.
- [Selenium](https://github.com/adamdriscoll/selenium-powershell#readme) - Automates web browser interaction using the Selenium WebDriver.

## Build & Automation

- [BuildHelpers](https://github.com/PowerShellOrg/BuildHelpers#readme) - Normalizes CI/CD environment variables across build systems, and provides helpers for project detection, manifest updates, and version bumping.
- [Catesta](https://github.com/techthoughts2/Catesta#readme) - Scaffolds PowerShell module projects with CI/CD pipelines for multiple platforms.
- [InvokeBuild](https://github.com/nightroman/Invoke-Build#readme) - Build and test automation tool with a task-based scripting model.
- [ModuleBuilder](https://github.com/PoshCode/ModuleBuilder#readme) - Compiles multiple source files into a single PowerShell module for distribution.
- [NovaModuleTools](https://github.com/stiwicourage/NovaModuleTools#readme) - Scaffolds, builds, tests, versions, and publishes PowerShell modules using a shared project configuration.
- [Plaster](https://github.com/PowerShellOrg/Plaster#readme) - Scaffolds new PowerShell modules, scripts, and files from templates.
- [PowerShellBuild](https://github.com/psake/PowerShellBuild#readme) - Common build, test, and packaging tasks for PowerShell module projects.
- [PS-TaskFile](https://github.com/rabitarochan/PS-TaskFile#readme) - Runs Taskfile-format task definitions natively in PowerShell, including dynamic variables and conditions.
- [psake](https://github.com/psake/psake#readme) - Build automation tool for defining and running build tasks in PowerShell.
- [PSDeploy](https://github.com/RamblingCookieMonster/PSDeploy#readme) - Defines and runs simple, declarative PowerShell-based deployments.
- [PSModuleDevelopment](https://github.com/PowershellFrameworkCollective/PSModuleDevelopment/tree/master#readme) - Templating engine for scaffolding new PowerShell projects, plus tools for organizing script files and fixing encodings and parameter blocks.

## Documentation

- [AsBuiltReport.Core](https://github.com/AsBuiltReport/AsBuiltReport.Core#readme) - Provides the core framework for generating as-built documentation of IT infrastructure in Word, HTML, and text formats, using separate per-product report modules.
- [KeepAChangelog](https://github.com/stiwicourage/KeepAChangelog#readme) - Creates, validates, and releases changelogs following the Keep a Changelog format.
- [platyPS](https://github.com/PowerShell/platyPS#readme) - Generates external help files and Markdown documentation from comment-based help.
- [PSDocs.Azure](https://github.com/Azure/PSDocs.Azure#readme) - Generates documentation from Azure infrastructure as code (IaC) artifacts.

## Development Tools

- [ClassExplorer](https://github.com/SeeminglyScience/ClassExplorer#readme) - Searches loaded .NET assemblies for types and members matching a query.
- [ConsoleMonster](https://github.com/EvotecIT/ConsoleMonster#readme) - Renders tables, trees, and panels in the console with no external dependencies.
- [EZOut](https://github.com/StartAutomating/EZOut#readme) - Generates PowerShell format and types XML files from PowerShell, instead of hand-writing them, and can build them via a GitHub Action.
- [Graphical](https://github.com/PrateekKumarSingh/graphical#readme) - Plots scatter, bar, and line graphs directly in the console.
- [Irregular](https://github.com/StartAutomating/Irregular#readme) - Provides a library of named, documented regular expression patterns, and helpers for building your own.
- [PoshColor](https://github.com/JustABearOz/PoshColor#readme) - Colorizes the output of common commands with support for custom themes.
- [PSDates](https://github.com/mdowst/PSDates#readme) - Converts, formats, and calculates dates and times, including time zones, Unix and WMI time, cron schedules, and Patch Tuesday.
- [PsdUtil](https://github.com/nikita-edel/PsdUtil#readme) - Reads, writes, merges, and validates PowerShell data files (.psd1) with references, includes, conditions, and schemas, without running code from the file.
- [psedit](https://github.com/ironmansoftware/psedit#readme) - Terminal-based text editor for PowerShell, including syntax highlighting for PowerShell, JSON, YAML, XML and Markdown.
- [PSGalleryExplorer](https://github.com/techthoughts2/PSGalleryExplorer#readme) - Searches, explores, and discovers modules on the PowerShell Gallery.
- [ps-menu](https://github.com/chrisseroka/ps-menu#readme) - Renders simple interactive menus in the console.
- [PSparklines](https://github.com/endowdly/PSparklines#readme) - Renders sparkline charts directly in the console.
- [PSQR](https://github.com/jakehildreth/psqr#readme) - Generates QR codes directly in the terminal, by wrapping the [qrencode](https://github.com/fukuchi/libqrencode) utility.
- [PSRetryAfter](https://github.com/gvijaikumar9/PSRetryAfter#readme) - Retries any script block using the delay the server asked for (Retry-After and similar headers), with exponential backoff and jitter as a fallback and a total time budget.
- [PSTuiTools](https://github.com/jdhitsolutions/PSTuiTools#readme) - Collection of terminal UI tools built with Terminal.Gui, primarily intended as examples and reference material.
- [PsUi](https://github.com/jlabon2/PsUi#readme) - Builds multi-threaded WPF GUIs for PowerShell scripts without manual runspace or dispatcher management.
- [PSWriteColor](https://github.com/EvotecIT/PSWriteColor#readme) - Writes multi-color text to the console on a single line.
- [PwshSpectreConsole](https://github.com/ShaunLawrie/PwshSpectreConsole/tree/main#readme) - Wraps the Spectre.Console library to build rich tables, prompts, and progress bars in the terminal.
- [ugit](https://github.com/StartAutomating/ugit#readme) - (Updated Git) extends and automates Git by converting Git output to PowerShell objects.

## Secrets & Security

- [ADSec](https://github.com/PSSecTools/ADSec#readme) - Manages Active Directory delegation and privilege revocation, and monitors AD objects for security-relevant configuration changes.
- [AuthScope](https://github.com/marcosblg/authscope#readme) - Audits NTLM usage and Kerberos RC4 failures across Active Directory domain controllers, read-only, with a single-file HTML report.
- [AzureADAssessment](https://github.com/AzureAD/AzureADAssessment#readme) - Assesses the configuration and security posture of an Azure AD tenant.
- [Deetz](https://github.com/pspete/Deetz#readme) - Enumerates Tier Zero accounts and groups in Active Directory, by group membership and ACL analysis, to check privileged access management coverage.
- [EDCA](https://github.com/michelderooij/EDCA#readme) - Assesses Exchange Server deployment configuration and compliance.
- [EntraAccessAudit](https://github.com/riffmillar-itadmin/entra-access-audit#readme) - Read-only audit of Microsoft Entra ID tenant access covering privileged roles, stale and guest accounts, MFA coverage, app credentials, and Conditional Access gaps, with HTML, CSV, and JSON reports.
- [ESCalator](https://github.com/jakehildreth/ESCalator#readme) - Identifies and abuses AD CS ESC issue combinations that may not be readily obvious.
- [HAWK](https://github.com/T0pCyber/hawk#readme) - Gathers forensic data for investigating Microsoft 365 account compromises.
- [JEAnalyzer](https://github.com/PSSecTools/JEAnalyzer#readme) - Converts scripts and script blocks into Just Enough Administration role capability files.
- [Locksmith](https://github.com/jakehildreth/Locksmith#readme) - Finds and fixes common misconfigurations in Active Directory Certificate Services.
- [Maester](https://github.com/maester365/maester#readme) - Test automation framework for monitoring Microsoft 365 tenant security configuration.
- [Microsoft.PowerShell.SecretManagement](https://github.com/PowerShell/SecretManagement#readme) - Provides a consistent interface for storing and retrieving secrets across different vaults.
- [Microsoft.PowerShell.SecretStore](https://github.com/PowerShell/SecretStore#readme) - Local, encrypted secret vault extension for SecretManagement.
- [Obol](https://github.com/jborean93/PowerShell-Obol#readme) - Runs an in-process Kerberos KDC, based on Kerberos.NET, for testing Kerberos clients and services without a domain controller.
- [OpenAuthenticode](https://github.com/jborean93/PowerShell-OpenAuthenticode#readme) - Cross-platform implementation of Authenticode for code signing and verification.
- [Posh-MSAL](https://github.com/MS-LUF/Posh-MSAL#readme) - Wraps MSAL.NET to acquire Microsoft Entra ID tokens in public and sovereign clouds.
- [PowerSTIG](https://github.com/microsoft/PowerStig#readme) - Applies and audits DISA Security Technical Implementation Guide (STIG) settings using Desired State Configuration.
- [PSAuthClient](https://github.com/alflokken/PSAuthClient#readme) - Performs OAuth2.0 and OpenID Connect (OIDC) authentication flows, including JWT decoding and signature validation.
- [psPAS](https://github.com/pspete/psPAS#readme) - Manages accounts, safes, users, and sessions through the Idira (CyberArk) Privileged Access Security REST API.
- [PSPGP](https://github.com/EvotecIT/PSPGP#readme) - Encrypts, decrypts, signs, and verifies files and strings using [PGP (Pretty Good Privacy)](https://en.wikipedia.org/wiki/Pretty_Good_Privacy).
- [PSSecretScanner](https://github.com/bjompen/PSSecretScanner#readme) - Scans repositories for accidentally exposed secrets.
- [SecretManagement.DpapiNG](https://github.com/jborean93/SecretManagement.DpapiNG#readme) - SecretManagement vault extension that protects secrets using Windows DPAPI-NG.
- [SecretManagement.KeePass](https://github.com/JustinGrote/SecretManagement.KeePass#readme) - SecretManagement vault extension for KeePass databases.
- [SecretManagement.LinuxKeyring](https://github.com/Skatterbrainz/SecretManagement.LinuxKeyring#readme) - SecretManagement vault extension that stores secrets in the Linux keyring (libsecret).
- [SectigoCertificateManager](https://github.com/EvotecIT/SectigoCertificateManager#readme) - Manages Sectigo SSL/TLS certificate lifecycle operations including issuance, renewal, and revocation.
- [SecurityPolicy](https://github.com/EvotecIT/SecurityPolicy#readme) - Configures local security policy user rights assignments without using secedit.exe.

## Logging & Diagnostics

- [PoShLog](https://github.com/PoShLog/PoShLog#readme) - Cross-platform logging module built on Serilog.
- [PSEtw](https://github.com/jborean93/PSEtw#readme) - Consumes and processes Event Tracing for Windows (ETW) events.
- [PSEventViewer](https://github.com/EvotecIT/EventViewerX#readme) - Queries, monitors, and reports on Windows Event Log data for security and Active Directory investigations.
- [PSFramework](https://github.com/PowershellFrameworkCollective/PSFramework/tree/master#readme) - Configuration, logging, and runtime framework for building robust PowerShell tooling.
- [PSLogAnalyticsReader](https://github.com/mgajda83/PSLogAnalyticsReader#readme) - Runs queries against an Azure Log Analytics workspace and returns the results as PowerShell objects.
- [PSProfiler](https://github.com/IISResetMe/PSProfiler#readme) - Measures the execution time of individual statements within a script.
- [RemoteWrench](https://github.com/jborean93/PowerShell-RemoteWrench#readme) - Parses and displays PowerShell Remoting Protocol (PSRP) packets from session logs as timelines or grouped detail.

## Shell Experience

- [oh-my-posh](https://github.com/JanDeDobbeleer/oh-my-posh#readme) - Installs and manages the oh-my-posh cross-shell prompt theme engine, which renders prompts using its own compiled binary rather than PowerShell code.
- [posh-git](https://github.com/dahlbyk/posh-git#readme) - Integrates Git status and tab completion into the PowerShell prompt.
- [PowerShellRun](https://github.com/mdgrs-mei/PowerShellRun#readme) - Terminal-based launcher and fuzzy finder for PowerShell.
- [PSforMuscleMemory](https://github.com/shanselman/PSforMuscleMemory#readme) - Translates familiar cmd.exe commands into PowerShell equivalents through an opt-in PSReadLine Enter handler, with preview-only removal, copy, and move translations.
- [PSFzf](https://github.com/kelleyma49/PSFzf#readme) - Integrates the [fzf](https://github.com/junegunn/fzf) fuzzy finder with command history and tab completion.
- [PSPreworkout](https://github.com/samerde/PSPreWorkout#readme) - Collection of tools for warming up and customizing a PowerShell session.
- [PSReadLine](https://github.com/PowerShell/PSReadLine#readme) - Provides syntax highlighting, history search, and improved command-line editing.
- [PSScriptTools](https://github.com/jdhitsolutions/PSScriptTools#readme) - Provides utility functions for benchmarking code, visualizing process trees, and querying CIM/WMI classes, among other everyday scripting and console tasks.
- [PSTask](https://github.com/stjiub/pstask#readme) - Runs script blocks as named tasks with a live console spinner, nested task display, and automatic logging.
- [PSTui](https://github.com/tui-cs/PSTui#readme) - Adds console-based grid view and list selection cmdlets such as `Out-ConsoleGridView`.
- [PSUtil](https://github.com/PowershellFrameworkCollective/PSUtil#readme) - Provides short aliases, keybindings, and pipeline helper functions that cut down typing in everyday console use.
- [PSZoxide](https://github.com/InfiniteRoomLabs/PSZoxide#readme) - Pure PowerShell clone of zoxide that learns your most-used directories and provides `z` and `zi` navigation without the zoxide binary.
- [TerminalGlyphs](https://github.com/marr-cloud/TerminalGlyphs#readme) - Displays Nerd Font icons and colors for files and folders in directory listings, as a maintained reimplementation of Terminal-Icons that never writes to disk on import.
- [TerminalStyles](https://github.com/fcreme/TerminalStyles#readme) - Previews terminal colour themes live in the current tab, with matching prompts for PowerShell, bash and zsh, and background images on Windows Terminal and WezTerm.
- [Watch](https://github.com/markwragg/Powershell-Watch#readme) - Repeatedly runs a command or script block and returns output only when it changes.

## Databases

- [DbaClientX](https://github.com/EvotecIT/DbaClientX#readme) - Provides a unified client for querying, bulk-loading, and moving data across SQL Server, PostgreSQL, MySQL, SQLite, and Oracle.
- [dbatools](https://github.com/dataplat/dbatools/tree/master#readme) - Automates [Microsoft SQL Server](https://www.microsoft.com/en-gb/sql-server) instance migration, administration, and best-practice checks.
- [Influx](https://github.com/markwragg/PowerShell-Influx#readme) - Writes and queries data in the [InfluxDB](https://www.influxdata.com/) time-series database.
- [Mdbc](https://github.com/nightroman/Mdbc#readme) - Provides cmdlets for working with [MongoDB](https://www.mongodb.com/).
- [SimplySql](https://github.com/mithrandyr/SimplySql#readme) - Provides a vendor-agnostic set of cmdlets for connecting to and querying databases.
- [SqlChangeAutomation](https://www.red-gate.com/products/sql-change-automation/support/) - Automates production-quality database schema deployments using Red Gate's SQL Change Automation engine.
- [SqlServer](https://www.powershellgallery.com/packages/SqlServer) - Official module for querying and managing [Microsoft SQL Server](https://www.microsoft.com/en-gb/sql-server) instances and databases.

## Cloud & Virtualization

- [AWS Tools for PowerShell](https://github.com/aws/aws-tools-for-powershell#readme) - Manages [AWS](https://aws.amazon.com/) services and resources directly from PowerShell.
- [Az](https://github.com/Azure/azure-powershell#readme) - Manages [Azure](https://azure.microsoft.com/) resources, from virtual machines to storage accounts, via cmdlets.
- [AzAuth](https://github.com/PalmEmanuel/AzAuth#readme) - Handles Azure authentication and token acquisition for PowerShell scripts and modules.
- [AzCostTools](https://github.com/markwragg/PowerShell-AzCostTools#readme) - Provides cmdlets for analyzing and reporting on Azure cost data.
- [azswap](https://github.com/JoePittsy/azswap#readme) - Isolates Azure CLI profiles per tenant identity, so each shell keeps its own subscription context instead of sharing one globally.
- [Azure.Admin.Console](https://github.com/ChendrayanV/Azure.Admin.Console#readme) - Assesses and reports on Azure, Microsoft 365 and Azure DevOps over plain REST, without the Az or Microsoft.Graph modules.
- [AzureCAF](https://github.com/markwragg/PowerShell-AzureCAF#readme) - Generates Azure resource names following the Cloud Adoption Framework naming recommendations.
- [AzViz](https://github.com/PrateekKumarSingh/AzViz#readme) - Generates visual topology diagrams of Azure resource groups.
- [Bicep](https://github.com/PSBicep/PSBicep#readme) - Compiles, decompiles, and manages Bicep Azure infrastructure-as-code files.
- [Bylaw](https://github.com/markwragg/PowerShell-Bylaw#readme) - Pester-style DSL that compiles desired-state policy descriptions to Azure Policy definition JSON, compatible with EPAC.
- [Corsinvest.ProxmoxVE.Api](https://github.com/Corsinvest/cv4pve-api-powershell#readme) - Manages Proxmox VE virtualization hosts, VMs, and containers via the Proxmox REST API.
- [MIAU](https://github.com/HCRitter/MIAU#readme) - Inventories Azure Managed Identities and manages their Microsoft Graph permissions and Azure RBAC role assignments.
- [Microsoft.Entra](https://github.com/microsoftgraph/entra-powershell#readme) - Official module for managing Microsoft Entra ID resources such as users, groups, and applications.
- [Microsoft.Graph](https://github.com/microsoftgraph/msgraph-sdk-powershell#readme) - Official Microsoft Graph SDK for PowerShell, covering Entra ID, Teams, SharePoint, and more.
- [Microsoft365DSC](https://github.com/Microsoft365DSC/Microsoft365DSC#readme) - Manages, configures, extracts, and monitors Microsoft 365 tenant configurations.
- [PnP.PowerShell](https://github.com/pnp/powershell/tree/main#readme) - Manages SharePoint Online and Microsoft 365 through PnP cmdlets.
- [PVEPS](https://github.com/knightmare2600/PVEPS#readme) - Manages Proxmox VE through its REST API, in the style of VMware PowerCLI.
- [VCF.PowerCLI](https://www.powershellgallery.com/packages/VCF.PowerCLI) - Automates vSphere, vSAN, and NSX administration tasks.

## Windows Administration

- [ADEssentials](https://github.com/EvotecIT/ADEssentials#readme) - Diagnoses everyday Active Directory issues such as duplicate DNS records, LDAPS certificate problems, and trust health.
- [ADMF](https://github.com/ActiveDirectoryManagementFramework/ADMF#readme) - Manages Active Directory configuration as declarative, version-controlled contexts.
- [AuditPolicy](https://github.com/EvotecIT/AuditPolicy#readme) - Gets, sets, and restores Windows audit policies as a native alternative to auditpol.exe.
- [AutomatedLab](https://github.com/AutomatedLab/AutomatedLab/tree/master#readme) - Provisions complex Active Directory, Exchange, and PKI test labs on Hyper-V and Azure.
- [BlueTuxedo](https://github.com/jakehildreth/BlueTuxedo#readme) - Finds and fixes common misconfigurations in Active Directory-integrated DNS.
- [Carbon](https://github.com/webmd-health-services/Carbon#readme) - Automates Windows configuration tasks such as IIS, firewalls, scheduled tasks, services, shares, and the registry.
- [Carbon.Accounts](https://github.com/webmd-health-services/Carbon.Accounts#readme) - Manages local groups, resolves principals and SIDs, and checks elevated privileges across Windows, Linux, and macOS.
- [CleanupMonster](https://github.com/EvotecIT/CleanupMonster#readme) - Finds and remediates stale Active Directory objects such as inactive computers, users, and service accounts.
- [DSInternals](https://github.com/michaelgrafnetter/DSInternals#readme) - Audits password hashes, manipulates offline ntds.dit files, and recovers domain controllers from IFM backups.
- [Evergreen](https://github.com/EUCPilots/evergreen-module#readme) - Returns the latest version numbers and download URLs for common third-party applications.
- [Export-IntuneApps](https://github.com/ThomasHoins/Export-IntuneApps#readme) - Exports Microsoft Intune application inventory, assignments, and Win32 app relationships to CSV.
- [FindOpenFile](https://github.com/ironmansoftware/findopenfiles#readme) - Finds processes that are holding files open.
- [GPOTools](https://github.com/FriedrichWeinmann/GPOTools/tree/master#readme) - Migrates Group Policy Objects between domains, preserving WMI filters, links, and permissions that built-in backup/restore tools drop.
- [GPOZaurr](https://github.com/EvotecIT/GPOZaurr#readme) - GPO Policy Eater finds and fixes common Group Policy misconfigurations.
- [kbupdate](https://github.com/potatoqualitee/kbupdate#readme) - Views, saves, installs, and uninstalls Windows update packages.
- [OrphanedSid](https://github.com/fadwen/OrphanedSid#readme) - Finds orphaned SIDs in Active Directory ACLs, removes them with a backup of each ACL touched, and restores ACLs from that backup.
- [PasswordSolution](https://github.com/EvotecIT/PasswordSolution#readme) - Sends customizable password-expiry notifications and reports on password quality across an Active Directory environment.
- [PSOpenAD](https://github.com/jborean93/PSOpenAD#readme) - Cross-platform alternative to the Microsoft Active Directory module.
- [PSPKI](https://github.com/Crypt32/PSPKI#readme) - Manages Active Directory Certificate Services and X.509 certificates.
- [PSWindowsUpdate](https://github.com/mgajda83/PSWindowsUpdate#readme) - Manages and installs Windows Update packages from the command line.
- [TheCleaners](https://github.com/SamErde/TheCleaners#readme) - Removes Windows temporary files and discovers stale user profiles and IIS/Exchange logs for cleanup.
- [WindowsAccessControl](https://github.com/raandree/WindowsAccessControl#readme) - Manages owner, DACL, SACL, inheritance, and effective access across NTFS files, registry keys, services, SMB shares, and Active Directory objects.

## Networking

- [DnsClientX](https://github.com/EvotecIT/DnsClientX#readme) - Resolves DNS queries over UDP, TLS, and HTTPS against multiple public DNS providers.
- [F5-LTM](https://github.com/joel74/POSH-LTM-Rest#readme) - Queries and configures F5 BIG-IP LTM devices via the F5 REST API.
- [GetNetTcpProcess](https://github.com/joeb1kenobe/GetNetTcpProcess#readme) - Returns PowerShell objects showing which process owns each TCP connection, like netstat -ano, with optional parent process and command line.
- [GSAClientDiagnosticsToolkit](https://github.com/michaelmsonne/GSAClientDiagnosticsToolkit#readme) - Diagnoses the Microsoft Entra Global Secure Access Windows client, checking services, forwarding profile, DNS, TLS connectivity, proxy, and device and certificate status.
- [Posh-SSH](https://github.com/darkoperator/Posh-SSH#readme) - Creates SSH and SCP sessions to run commands and transfer files on remote hosts.
- [PSDiscoveryProtocol](https://github.com/lahell/PSDiscoveryProtocol#readme) - Captures and parses CDP and LLDP packets to discover neighbouring network devices.
- [PSZebraSGD](https://github.com/MadCrabCyder/PSZebraSGD#readme) - Queries and configures Zebra printers using SGD (Set-Get-Do) commands over TCP port 9100.
- [Subnet](https://github.com/markwragg/PowerShell-Subnet#readme) - Performs subnet calculations such as CIDR conversion, host ranges, and address overlap checks.
- [SwisPowerShell](https://github.com/solarwinds/OrionSDK#readme) - Manages SolarWinds Orion Platform nodes, alerts, and custom properties via the Orion SDK.
- [Transferetto](https://github.com/EvotecIT/Transferetto#readme) - Transfers files and objects across FTP, SFTP, SCP, S3-compatible storage, and Azure Blob Storage through a unified interface.
- [WinCLAT](https://github.com/richardhicks/WinCLAT#readme) - Manages and reports on Windows 11 CLAT (464XLAT IPv6 translation) clients, locally or remotely across many computers.

## Web Servers & APIs

- [Pode](https://github.com/Badgerati/Pode/tree/master#readme) - Cross-platform framework for building web servers, REST APIs, and SMTP/TCP servers.
- [Pode.Web](https://github.com/Badgerati/Pode.Web/tree/master#readme) - Web template framework for building front-ends on top of Pode.
- [PSLite](https://github.com/suhailasrulsani-git/pslite#readme) - Single-file web API server for Windows PowerShell 5.1 built on HttpListener, with routes, JSON, optional API key, and a built-in docs page.

## AI & LLM Tools

- [ClaudeUsage](https://github.com/backmind/ClaudeUsage#readme) - Queries Claude Code usage limits, including the 5-hour, 7-day, and Opus windows, from the terminal.
- [PSAI](https://github.com/dfinke/PSAI#readme) - Framework for building and orchestrating multi-agent AI systems in PowerShell.
- [PSAISuite](https://github.com/dfinke/psaisuite#readme) - Standardized abstraction layer for calling 15+ GenAI providers from PowerShell.
- [PSClaudeCode](https://github.com/dfinke/PSClaudeCode#readme) - PowerShell implementation of the Claude Code agent loop, including tools and permissions.
- [PSOpenAI](https://github.com/mkht/PSOpenAI#readme) - Wraps the OpenAI API for use in PowerShell scripts.
- [PwshAzureFoundry](https://github.com/omiossec/pwsh-azurefoundry#readme) - Calls, lists, deploys, and locates models on an Azure AI Foundry resource, including streaming responses.

## SaaS Integrations

- [ADOPS](https://github.com/AZDOPS/AZDOPS#readme) - Manages Azure DevOps projects, pipelines, and work items using OAuth instead of personal access tokens.
- [ConfluencePS](https://github.com/AtlassianPS/ConfluencePS#readme) - Manages Confluence pages and spaces via the Confluence REST API.
- [CurrencyConverter](https://github.com/markwragg/PowerShell-CurrencyConverter#readme) - Converts and reports on currency exchange rates.
- [JiraPS](https://github.com/AtlassianPS/JiraPS#readme) - Manages Jira issues, projects, and workflows via the Jira REST API.
- [Mailozaurr](https://github.com/EvotecIT/Mailozaurr#readme) - Sends and receives email over SMTP, IMAP, and POP3.
- [OnetimeSecretV2](https://gitlab.com/onetimesecret/onetimesecret-powershell) - Creates, shares, reveals, and burns self-destructing secrets through the Onetime Secret API v2.
- [PoshBot](https://github.com/poshbotio/PoshBot#readme) - ChatOps bot framework for building chat bots in Slack, Microsoft Teams, and Discord.
- [PowerTrello](https://github.com/adbertram/PowerTrello#readme) - Manages Trello boards, lists, and cards via the Trello API.
- [psfdx](https://github.com/tonygward/psfdx#readme) - Wraps the Salesforce CLI (sf) in PowerShell commands that return objects, covering orgs, users, data, metadata, logs, scratch orgs, packages, and tests.
- [PSLinear](https://github.com/stian3555/PSLinear#readme) - Unofficial client for the Linear GraphQL API covering issues, projects, initiatives, documents, and cycles, with browser OAuth sign-in and automatic paging.
- [PSPushover](https://github.com/joshooaj/PSPushover#readme) - Sends push notifications through the [Pushover](https://pushover.net/) service.
- [PSTeams](https://github.com/EvotecIT/PSTeams#readme) - Sends formatted adaptive card messages to Microsoft Teams channels.
- [ServiceNow](https://github.com/Snow-Shell/servicenow-powershell#readme) - Creates, queries, and updates ServiceNow records such as incidents, change requests, and CMDB items, with support for attachments and the Service Catalog.
- [TOPdeskPS](https://github.com/AndrewPla/TOPdeskPS/tree/master#readme) - Creates and updates TOPdesk incidents and persons, and queries operators and branches, via the TOPdesk REST API.
- [WizCloud](https://github.com/EvotecIT/WizCloud#readme) - Queries cloud security data such as users, projects, and cloud accounts from the Wiz.io API.
- [VSTeam](https://github.com/MethodsAndPractices/vsteam#readme) - Wraps the Azure DevOps API for use in PowerShell scripts.

## Reporting & Data Conversion

- [ImagePlayground](https://github.com/EvotecIT/ImagePlayground#readme) - Processes images and generates charts, diagrams, QR codes, and barcodes.
- [ImportExcel](https://github.com/dfinke/ImportExcel#readme) - Reads and writes Excel files without requiring Excel to be installed.
- [powershell-yaml](https://github.com/cloudbase/powershell-yaml#readme) - Converts between YAML and PowerShell objects.
- [PSHTML](https://github.com/stephanevg/PSHTML#readme) - Generates HTML markup using a PowerShell-based DSL.
- [PSMarkdown](https://github.com/ishu3101/PSMarkdown#readme) - Converts PowerShell objects to and from Markdown tables.
- [PSParseHTML](https://github.com/EvotecIT/PSParseHTML#readme) - Parses, extracts, and optimizes HTML, CSS, and JavaScript content, including table extraction and browser automation.
- [PSSVG](https://github.com/StartAutomating/PSSVG#readme) - Generates and animates SVG graphics using a PowerShell-based DSL.
- [PSWriteHTML](https://github.com/EvotecIT/PSWriteHTML#readme) - Builds interactive HTML reports, dashboards, and charts.
- [PSWriteOffice](https://github.com/EvotecIT/OfficeIMO/tree/master/PowerShell/PSWriteOffice#readme) - Creates and edits Word, Excel, PowerPoint, and PDF documents without requiring Microsoft Office.
- [RoughDraft](https://github.com/StartAutomating/RoughDraft#readme) - Provides pipeline-aware commands to create, convert, query, edit, and join multimedia files, built atop FFmpeg.

## Parallelization

- [PoshRSJob](https://github.com/proxb/PoshRSJob#readme) - Runs script blocks in parallel using runspaces instead of background jobs.
- [ThreadJob](https://github.com/PowerShell/ThreadJob#readme) - Runs background jobs in lightweight threads within the same process.

## Packaging & Deployment

- [IntuneHydrationKit](https://github.com/jorgeasaurus/IntuneHydrationKit#readme) - Imports a set of starter configuration baselines into Microsoft Intune.
- [Invoke-CommandAs](https://github.com/mkellerman/Invoke-CommandAs#readme) - Runs commands as System, a GMSA, or another user on local or remote machines.
- [PS2EXE](https://github.com/MScholtes/PS2EXE#readme) - Compiles PowerShell scripts into standalone Windows executables.
- [PSAppDeployToolkit](https://github.com/psappdeploytoolkit/PSAppDeployToolkit#readme) - Standardizes application deployment, detection, and uninstallation for Windows.
- [PSMSI](https://github.com/ironmansoftware/psmsi#readme) - Creates MSI installers using PowerShell.
- [RunAsUser](https://github.com/KelvinTegelaar/RunAsUser#readme) - Runs scripts as the logged-on user while executing under the SYSTEM account.

## Desktop & Personal Utilities

- [DesktopManager](https://github.com/EvotecIT/DesktopManager#readme) - Automates Windows desktop tasks including monitor layout, window placement, audio endpoints, and wallpapers.
- [HashCopy](https://github.com/markwragg/Powershell-HashCopy#readme) - Copies and compares files between two paths based on computed hash values rather than modified dates.
- [Lumos](https://github.com/markwragg/powershell-lumos#readme) - Switches Windows, macOS, and Linux between light and dark themes depending on the time of day.
- [obs-powershell](https://github.com/StartAutomating/obs-powershell#readme) - Scripts Open Broadcaster Software (OBS) Studio via its WebSocket API.
- [PowerBGInfo](https://github.com/EvotecIT/PowerBGInfo#readme) - Generates desktop wallpapers and lock screens displaying system information and status metrics.
- [PSBluesky](https://github.com/jdhitsolutions/PSBluesky#readme) - Posts, views, and manages your feed and timeline on Bluesky.
- [PSCalendar](https://github.com/jdhitsolutions/PSCalendar#readme) - Displays month, quarter, or ncal-style calendars in the console or a WPF GUI, with support for highlighting specific dates.
- [PSCommander](https://github.com/ironmansoftware/pscommander#readme) - Wires up desktop integrations such as hotkeys, tray icons, and scheduled tasks to PowerShell script blocks.
- [PSLedger](https://github.com/hansEricG/PSLedger#readme) - Command-line double-entry bookkeeping system backed by plain text files.
- [PSTimers](https://github.com/jdhitsolutions/pstimers#readme) - Provides timer, countdown, and stopwatch functions for PowerShell scripts and console use.
- [PSWorkItem](https://github.com/jdhitsolutions/PSWorkItem#readme) - Manages personal tasks and to-do items backed by a local SQLite database.
- [trash](https://github.com/aisk/trash.ps1#readme) - Moves files to the Windows Recycle Bin and lists, restores, purges, or empties its contents.
- [ZoomMeetingIntro](https://github.com/steviecoaster/ZoomMeetingIntro#readme) - Adds an intro and meeting date to Zoom recordings using ffmpeg.

## Learning

- [PSKoans](https://github.com/PowerShellOrg/PSKoans#readme) - Teaches the PowerShell language through a series of Pester-based coding exercises.
- [rePS](https://github.com/jorgeasaurus/rePS#readme) - Serves random PowerShell practice exercises that you solve in your editor and check with Pester.
- [Tiny-PowerShell-Projects](https://github.com/dfinke/Tiny-PowerShell-Projects#readme) - Teaches PowerShell through test-driven development of small games and puzzles.
- [tiPS](https://github.com/deadlydog/PowerShell.tiPS#readme) - Delivers PowerShell tips and tricks directly to your terminal on a schedule.

## Fun & Novelty

- [Minecraft](https://github.com/markwragg/Powershell-Minecraft#readme) - Converts Minecraft coordinates, experience, and game ticks, and detects slime chunks.
- [PSPodcast](https://github.com/jdhitsolutions/PSPodcast#readme) - Gets and displays episode information for The PowerShell Podcast.
- [pwshPlaces](https://github.com/techthoughts2/PwshPlaces#readme) - Searches for places and points of interest around the globe.
- [Turtle](https://github.com/PoshWeb/Turtle#readme) - Draws turtle graphics, fractals, and patterns as SVG images.
- [Wave](https://github.com/PoshWeb/Wave#readme) - Generates, manipulates, and plays music and sound as WAV audio.
- [XKCD](https://github.com/markwragg/Powershell-XKCD#readme) - Fetches, searches, and displays comics from the XKCD webcomic.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

## Footnotes

Candidate modules for this list were researched and fact-checked (maintenance status, archival state, actual PowerShell Gallery package names) with AI assistance. Every addition, rejection, and categorization decision was made by a human maintainer.

### Awesome mentioned badge

If you are the maintainer of a module on this list, and would like to showcase your inclusion, you can do so by adding the following badge:

[![Mentioned in Awesome PowerShell Modules](https://awesome.re/mentioned-badge.svg)](https://github.com/markwragg/awesome-powershell-modules#readme)

```markdown
[![Mentioned in Awesome PowerShell Modules](https://awesome.re/mentioned-badge.svg)](https://github.com/markwragg/awesome-powershell-modules#readme)
```

