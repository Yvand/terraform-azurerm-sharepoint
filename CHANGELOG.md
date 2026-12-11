# Changelog for terraform-azurerm-sharepoint

## Unreleased

## [9.10.0] - 2026-12-11

- Updated `Subscription-Latest` to the December 2026 SharePoint Subscription update (KB5002953).
- Added task-focused tool allowlists for both update agents, excluding delegation, skills, and unrelated MCP tools.
- Simplified `sharepoint-update-syncer` to open or reuse a validated update PR using available tools, without requiring a specific publication workflow or changing draft status.

## [9.9.0] - 2026-11-16

- Updated `sharepoint-update-syncer` to synchronize the README `Subscription-Latest` release and changelog, and automatically create or reuse a ready-for-review PR for validated SharePoint updates.
- Updated `Subscription-Latest` to the November 2026 SharePoint Subscription update (KB5002945).

## [9.8.0] - 2026-10-28

- Added SharePoint Subscription 26H1 and 26H2 updates
- Updated DSC configurations to [v3.2.1](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv3.2.1) over v3.1.1 ([changelog](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md))

## [9.7.0] - 2026-09-17

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the October 2026 PU for SharePoint Subscription (KB5002927)
- Updated `terraform-dependency-updater` validation to plan non-interactively with `configuration.tfvars` and environment-provided deployment inputs, map uppercase cloud Agents variables to Terraform input names in the same shell invocation, and report blocked planning when inputs or Azure authentication are unavailable
- Added custom agent `sharepoint-update-syncer` (`.github/agents/sharepoint-update-syncer.agent.md`), which keeps the `DownloadUrl` of the `SPLatest` entry in the `sharepoint_subscription_bits` local variable (`main.tf`) in sync with the latest SharePoint Server Subscription Edition update, by resolving the real download link through the Microsoft Learn updates page → KB article → Download Center chain
- Added custom agent `terraform-dependency-updater` (`.github/agents/terraform-dependency-updater.agent.md`), which bumps pinned Terraform module versions in `main.tf` and provider version constraints in `versions.tf` to their latest stable Terraform Registry releases; kept separate from `sharepoint-update-syncer` since the two concerns have different data sources, update cadences, and risk profiles
- Added repository-specific Copilot instructions and a registry-only Terraform MCP server configuration

## [9.6.0] - 2026-09-17

- Fixed deployment failed due to VMs unable to connect to internet, when parameter `outbound_access_method` is set to `AzureFirewallProxy`

## [9.5.0] - 2026-09-10

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the September 2026 PU for SharePoint Subscription
- Setting `outbound_access_method` to `AzureFirewallProxy` is no longer working correctly, and was deactivated until it is fixed
- Update Terraform modules to their latest version

## [9.4.0] - 2026-08-12

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the August 2026 PU for SharePoint Subscription

## [9.3.0] - 2026-07-15

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the July 2026 PU for SharePoint Subscription

## [9.2.0] - 2026-06-10

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the June 2026 PU for SharePoint Subscription
- Updated DSC configurations to [v3.1.1](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv3.1.1) over v3.1.0 ([changelog](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md))
- Updated documentation

## [9.1.0] - 2026-05-13

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the May 2026 PU for SharePoint Subscription
- Updated DSC configurations to [v3.1.0](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv3.1.0) over v3.0.0 ([changelog](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md))
- Updated documentation

## [9.0.0] - 2026-05-04

- Added input variable `add_keyvault`, to create a key vault and store the account passwords as secrets
- **BREAKING CHANGE**: Renamed and removed input variable `enable_azure_bastion` to `add_bastion`
- Updated DSC configurations to [v3.0.0](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv3.0.0), which contains [multiple improvements](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md#300---2026-04-30)

## [8.2.0] - 2026-04-15

- Value `Subscription-Latest` for parameter `sharePointVersion` now installs the April 2026 PU for SharePoint Subscription
- Updated DSC configurations to [v2.3.0](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv2.3.0), which contains [reliability improvements on the DC and SQL](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md#230---2026-04-15)
- Minor update to the documentation

## [8.1.0] - 2026-04-02

- Updated DSC configurations to [v2.1.0](https://github.com/Yvand/SharePointInfraDsc/releases/tag/releases%2Fv2.1.0), which contains [significant improvements](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md#210---2026-04-02)
- Updated documentation

## [8.0.0] - 2026-04-01

- This module now uses the DSC configurations published in repository https://github.com/Yvand/SharePointInfraDsc, specifically the [v2.0.0](https://github.com/Yvand/SharePointInfraDsc/blob/main/CHANGELOG.md#200---2026-04-01), which includes significant improvements
- Added input variable `default_zone_must_be_https` and `sharepoint_configuration_level`
- Added output variable `sharepoint_configuration_level` and `sharepoint_version`
- Updated provider `hashicorp/azurerm` to v4.66.0
- Updated provider `hashicorp/random` to v3.8.1
- Updated documentation

## [7.11.0] - 2026-03-12

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the March 2026 PU for SharePoint Subscription
  - bump avm modules version

- DSC Configuration for SharePoint SE
  - Added optional parameter `DefaultZoneIsHttps`, to decide if the default zone should use HTTP (default) or HTTPS
  - Renamed main web application to "SharePoint - main"

- DSC Configuration for DC
  - Renamed favourites

## [7.10.0] - 2026-02-11

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the February 2026 PU for SharePoint Subscription

- DSC Configuration for all SharePoint SE
  - Renamed main web application to "SharePoint - main"

## [7.9.0] - 2026-01-14

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the January 2026 PU for SharePoint Subscription

## [7.8.0] - 2025-12-10

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the December 2025 PU for SharePoint Subscription

## [7.7.0] - 2025-11-19

### Changed

- Module
  - Switched to SQL Server 2025 on Windows Server 2025

## [7.6.0] - 2025-11-17

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the November 2025 PU for SharePoint Subscription
  - Bumped AVM modules

- All DSC configurations
  - Updated DSC module **DnsServerDsc** from 3.0.0 to 3.0.1

- DSC Configuration for all SharePoint VMs
  - Removed Azure Data Studio (deprecated)
  - Updated DSC module **SharePointDsc** from 5.6.0 to 5.7.0

- DSC Configuration for SharePoint SE
  - Re-enabled setting property IsPeoplePickerSearchable on selected profile properties, for use by UPA claims provider
  - Remove the explicit TLS settings, not required with Windows Server 2025
  - Added parameter DatabaseConnectionEncryption for resource SPFarm, required with  **SharePointDsc** 5.7.0 + 2025-08 PU+

### Fixed

- DSC Configuration for SharePoint SE
  - Move script that runs GrantOwnerAccessToDatabaseAccount after all databases were created, and before any WFE server may connect to the farm, to fix SQL permission errors thrown at step 10/10 in SPS config wizard, when installing a CU post-provisionning

- DSC Configuration for DC
  - Explicitly install the Windows feature "Group Policy Management Console (GPMC)", to ensure cmdlets *-GPO are installed
  - Allow a reboot before running ADDomain, as it became necessary after installing the Windows feature "Group Policy Management Console (GPMC)"

## [7.5.0] - 2025-10-15

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the October 2025 CU for SharePoint Subscription
  - Update providers to their latest version
  - Use a fixed version number for AVM modules, to avoid the template validation to fail due to an unexpected breaking change

## [7.4.1] - 2025-09-17

### Fixed

- Module
  - Remove deprecated parameter `availability_zones_filter` in module avm-utl-regions

## [7.4.0] - 2025-09-17

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the September 2025 CU for SharePoint Subscription
  - Add value `Subscription-25H2` to parameter `sharePointVersion`, to install SharePoint Subscription version 25H2 (September 2025 CU)

- All DSC configurations
  - Updated DSC module **DnsServerDsc** from 3.0.0 to 3.0.1

### Fixed

- DSC Configuration for SharePoint SE
  - Move script that runs GrantOwnerAccessToDatabaseAccount after all databases were created, and before any WFE server may connect to the farm, to fix SQL permission errors thrown at step 10/10 in SPS config wizard, when installing a CU post-provisionning
  - Remove the explicit TLS settings, not required with Windows Server 2025

### Added

- Module
  - Add optional variable `vm_availability_zone`, to specify the Availability Zone which the Virtual Machines should be allocated in. Its default value is null: VMs are not deployed in an Availability Zone

## [7.3.0] - 2025-08-13

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the August 2025 CU for SharePoint Subscription

## [7.2.0] - 2025-07-24

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the July 2025 CU for SharePoint Subscription WITH the [security update for the vulnerability CVE-2025-53770](https://msrc.microsoft.com/blog/2025/07/customer-guidance-for-sharepoint-vulnerability-cve-2025-53770/) ([KB5002768](https://support.microsoft.com/help/5002768))


## [7.1.0] - 2025-07-09

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the July 2025 CU for SharePoint Subscription

### Fixed

- Module
  - Ensure variable `tags` optional

## [7.0.0] - 2025-06-16

### Changed

- Module
  - [Major change]: Create all the resources using [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/), instead of creating them manually
  - The provider `hashicorp/azurerm` must now be at least version 4.32

### Added

- Module
  - Add variable `tags`, to specify tags to apply to all the resources
  - Add variable `add_default_tags`, to specify if default tags will be added to the resources. Default tags are: 'source', 'createdOn', and 'sharePointVersion'

## [6.6.0] - 25-06-12

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the June 2025 CU for SharePoint Subscription

## [6.5.0] - 25-06-03

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the May 2025 CU for SharePoint Subscription

## [6.4.0] - 25-04-23

### Changed

- Module
  - Value `add_bastion` now deploys Azure Bastion Developer, which is available at no extra cost
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the April 2025 CU for SharePoint Subscription
- DSC Configuration for all VMs
  - Updated DSC module ActiveDirectoryDsc to 6.6.2 and remove all customizations on this module
- DSC Configuration for SharePoint SE
  - Move script that runs GrantOwnerAccessToDatabaseAccount, to run it just after the farm is created

## [6.3.0] - 25-03-14

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the March 2025 CU for SharePoint Subscription
  - Added value `Subscription-25H1` to parameter `sharePointVersion`, to install SharePoint Subscription version 25H1
  - Enabled accelerated networking on all the virtual machines
- DSC Configuration for all VMs
  - Replace Write-Host with Write-Verbose, to print the log nessage in both the log file and the console
  - Updated DSC module ComputerManagementDsc to 10.0.0
- DSC Configuration for SharePoint
  - Updated DSC module SharePointDsc to 5.6.1
- DSC Configuration for SQL
  - Configured the encryption of the SQL traffic, which is used autonmatically by SharePoint Subscription 25H1 and onward

### Fixed

- DSC Configuration for SharePoint 2016
  - Add a temporary fix to workaround a regression on resource ADObjectPermissionEntry, introduced with module ActiveDirectoryDsc v6.6.0 (https://github.com/dsccommunity/ActiveDirectoryDsc/issues/724)

## [6.2.0] - 25-02-25

### Fixed

- Module
  - Fixed connecting to VMs through Azure Bastion

## [6.1.0] - 25-02-24

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the February 2025 CU for SharePoint Subscription

### Fixed

- DSC Configuration for DC
  - Removed NetConnectionProfile (to set the network interface as private) as it randomly causes errors
- DSC Configuration for SPSE
  - Install the LDAPCP solution as domain admin instead of setup account to improve the reliability
  - Do not generate an error if creating LDAPCP configuration fails

## [6.0.0] - 25-01-17

### Changed

- Module
  - Enabled [Trusted launch](https://learn.microsoft.com/azure/virtual-machines/trusted-launch-existing-vm), with secure boot and Virtual Trusted Platform Module, on all virtual machines except SharePoint 2016
  - Added variable `add_name_to_public_ip_addresses`, to set which virtual machines have a public name associated to their public IP address.
  - [BREAKING CHANGE] With the default value of new variable `add_name_to_public_ip_addresses` set to `SharePointVMsOnly`, now, only SharePoint VMs have a public name by default. Other VMs only have a public IP.
  - Upgraded the virtual machines DC and SharePoint Subscription to Windows Server 2025.
  - Changed the network configuration to use a single subnet for all the virtual machines. This avoids potential network issues due to Defender network access policies, which may block some traffic between subnets due to a JIT access configuration.
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the January 2025 CU for SharePoint Subscription

- All DSC configurations
  - Bumped DSC modules

- DSC Configuration for SPSE
  - Renamed the root site to "root site"

- DSC Configuration for DC
  - Set the network interface as a private connection

## [5.3.0] - 24-12-11

### Changed

- Module
  - Update the default size of the virtual machines to use the [Basv2 series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/basv2-series?tabs=sizebasic). It is newer, cheaper and more performant than the [Bv1 series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/bv1-series?tabs=sizebasic) used until now.
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the December 2024 CU for SharePoint Subscription

## [5.2.0] - 24-11-18

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the November 2024 CU for SharePoint Subscription

### Fixed

- Module
  - Stopped using the Windows Server's [small disk](https://azure.microsoft.com/en-us/blog/new-smaller-windows-server-iaas-image/) image for SharePoint Subscription VMs, as SharePoint updates no longer have enough free disk space to be installed.

## [5.1.0] - 24-10-23

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the October 2024 CU for SharePoint Subscription

## [5.0.0] - 24-09-11

### Added

- Module
  - [BREAKING CHANGE] Add variable `subscription_id`, required after upgrading provider `azurerm` to version 4.1
  - [BREAKING CHANGE] Add variable `outbound_access_method`, to choose how the virtual machines connect to internet. Now, they can connect through either a public IP, or using Azure Firewall as an HTTP proxy
  - Add value `Subscription-24H2` to parameter `sharepoint_version`, to install SharePoint Subscription with 24H2 update

### Changed

- Module
  - [BREAKING CHANGE] Upgrade provider `azurerm` to version 4.1
  - [BREAKING CHANGE] Minimim version required for terraform core is now 1.9.5
  - [BREAKING CHANGE] Rename most of the variables
  - Change the SKU of the public IP resources from Basic to Standard, due to Basic SKU being deprecated - https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance
  - Update the display name of most of the resources to be more consistent and reflect their relationship with each other
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the September 2024 CU for SharePoint Subscription
- All DSC configurations
  - Add a firewall rule to all virtual machines to allow remote event viewer connections

## [4.6.0] - 24-08-20

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the August 2024 CU for SharePoint Subscription

## [4.5.0] - 24-07-11

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the July 2024 CU for SharePoint Subscription

## [4.4.0] - 24-06-18

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the June 2024 CU for SharePoint Subscription

## [4.3.0] - 24-06-04

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the May 2024 CU for SharePoint Subscription
- DSC configurations
  - Updated DSC module `ActiveDirectoryDsc` to 6.4.0
  - Updated DSC module `ComputerManagementDsc` to 9.1.0
  - Updated DSC module `SharePointDSC` to 5.5.0

## [4.2.0] - 24-04-10

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the April 2024 CU for SharePoint Subscription

## [4.1.0] - 24-03-15

- Module
  - Added value `Subscription-24H1` to parameter `sharePointVersion`, which installs the March 2024 CU (24H1) for SharePoint Subscription

## [4.0.1] - 24-02-26

- Module
  - Set the minimum version required for provider `azurerm` to 3.88, which is the one that introduced resource `azurerm_virtual_machine_run_command`

## [4.0.0] - 24-02-26

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the February 2024 CU for SharePoint Subscription
  - Remove provider `azure/azapi`, and use new `resource azurerm_virtual_machine_run_command` added recently to provider `azurerm`
  - Remove SharePoint 2013
- All SharePoint configurations
  - Add network share `SPLOGS` on folder `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\16\LOGS`
- Configuration for SPSE
  - Update the registry keys required to allow OneDrive on OIDC authentication
  - Update claims provider to LDAPCPSE
  - It is no longer needed to restart the VM to be able to create the SPTrustedIdentityTokenIssuer, which saves a few minutes
- Configuration for SPLE
  - Update claims provider to LDAPCPSE
  - It is no longer needed to restart the VM to be able to create the SPTrustedIdentityTokenIssuer, which saves a few minutes

## [3.14.0] - 24-01-11

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the January 2024 CU for SharePoint Subscription

## [3.13.0] - 23-12-18

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the December 2023 CU for SharePoint Subscription
  - Add a resource `azapi_resource` from provider `azapi` to run a script that increases MaxEnvelopeSizeKb on SPSE, so that service WS-Management in SPSE can process the bigger DSC script
- Configuration for SPSE
  - Add claim type groupsid to make the switch to SPTrustedBackedByUPAClaimProvider easier. There are remaining steps needed to finalize its configuration
  - Set registry keys to configure OneDrive NGSC for OIDC authentication
- Configuration for DC
  - Bump DSC module AdfsDsc

## [3.12.1] - 23-11-21

### Changed

- Module
  - Upgrade provider azurerm to fix ExpiredAuthenticationToken - https://github.com/hashicorp/terraform-provider-azurerm/issues/20867

## [3.12.0] - 23-11-15

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the November 2023 CU for SharePoint Subscription
- Configuration for SPSE
  - Configure the SPTrustedBackedByUPAClaimProvider (as much as possible). There are remaining steps needed to finalize its configuration
  - Update creation of user profiles to set their PreferredName
  - Format the document
- Configuration for most VMs
  - Bump DSC modules ActiveDirectoryDsc and SqlServerDsc

## [3.11.0] - 23-10-12

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the October 2023 CU for SharePoint Subscription

### Fixed
- All SharePoint configurations
  - Fixed regression with installation of Chocolatey

## [3.10.0] - 23-09-13

### Changed

- Module
  - Added value `Subscription-23H2` to parameter `sharepoint_version`, to install SharePoint Subscription with 23H2 update
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the September 2023 CU for SharePoint Subscription (23H2 update)

## [3.9.0] - 23-08-17

### Fixed

- Configuration for SPSE
  - When doing a slipstream install of SharePoint using 2022-10 CU or newer: Fixed the SharePoint configuration wizard hanging at 10% of step 10/10, when executed after installing a CU

### Changed

- Module
  - Changed the prefix of the built-in administrator from `local-` to `l-` so it does not exceed 15 characters, because the reset password feature in Azure requires that it has 15 characters maximum.
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the August 2023 CU for SharePoint Subscription

## [3.8.0] - 23-07-12

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the July 2023 CU for SharePoint Subscription

## [3.7.1] - 23-06-30

### Fixed

- Configuration for SP Legacy and FE Legacy (SharePoint 2019 / 2016 / 2013 VMs)
  - Fixed the deployment error caused by DSC resource cChocoInstaller

## [3.7.0] - 23-06-19

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the June 2023 CU for SharePoint Subscription
  - Updated SQL image to use SQL Server 2022 on Windows Server 2022.
- Configuration for all virtual machines
  - Update DSC module `ComputerManagementDsc`
- Configuration for all VMs except DC
  - Update DSC module `SqlServerDsc`
- Configuration for SPSE and FESE
  - Update DSC module `StorageDsc`
- Configuration for DC
  - Update DSC module `AdfsDsc`

## [3.6.0] - 23-06-01

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the May 2023 CU for SharePoint Subscription

## [3.5.0] - 23-04-12

### Changed

- Module
  - Value `Subscription-Latest` for parameter `sharePointVersion` now installs the April 2023 CU for SharePoint Subscription

## [3.4.0] - 23-04-06

### Added

- Module
  - Added value `Subscription-23H1` to parameter `sharepoint_version`, to install SharePoint Subscription with 23H1 update

### Changed

- Configuration for SQL
  - Update SQL module `SqlServer` and DSC module `SqlServerDsc`
- Configuration for DC
  - Update DSC module `AdfsDsc`
- Configuration for all SharePoint versions
  - Update DSC module `SharePointDsc`
- Configuration for SharePoint Subscription
  - Add domain administrator as a SharePoint shell admin (done by cmdlet `Add-SPShellAdmin`)
  - For OIDC: Change the nonce secret key to a more unique value and rename the certificate used to sign the nonce

## [3.3.0] - 23-03-10

### Changed

- Module
  - Removed the no-longer necessary dependency on provider `null`
  - Updated value `Subscription-latest` of variable `sharepoint_version`, to install the February 2023 CU on SharePoint Subscription

## [3.2.0] - 23-02-06

### Added

- Module
  - Added value `Subscription-latest` to variable `sharepoint_version`, to install the January 2023 CU on SharePoint Subscription
- Configuration for DC
  - Create additional users in AD, in a dedicated OU `AdditionalUsers`
- Configuration for SQL
  - Install SQL module `SqlServer` (version 21.1.18256) as it is the preferred option of `SqlServerDsc`
- Configuration for all SharePoint versions
  - Create various desktop shortcuts
  - Configure Windows explorer to always show file extensions and expand the ribbon
  - Enqueue the creation of the personal sites of the admin and all users in OU `AdditionalUsers`, for both Windows and trusted authentication modes
  - Add the OU `AdditionalUsers` to the User Profile synchronization connection
  - Grant the domain administrator `Full Control` to the User Profile service application
- Configuration for SharePoint Subscription and 2019
  - Set OneDrive NGSC registry keys to be able to sync sites located under MySites path

### Changed

- Module
  - Revert SQL image to SQL Server 2019, due to reliability issues with SQL Server 2022 (SQL PowerShell modules not ready yet)
  - If user chooses SharePoint 2013, template deploys SQL Server 2014 SP3 (latest version it supports)
- Configuration for DC
  - Review the logic to allow the VM to restart after the AD FS farm was configured (as required), and before the other VMs attempt to join the domain
- Configuration for all VMs except DC
  - Review the logic to join the AD domain only after it is guaranteed that the DC is ready. This fixes the most common cause of random deployment errors

## [3.1.0] - 23-01-11

- Use a small disk (32 GB) on SharePoint Subscription and SharePoint 2019 VMs.
- Updated SQL image to use SQL Server 2022 on Windows Server 2022.
- The resource group's name is used in the virtual network and the public IP resources, but now it is formatted to handle the restrictions on the characters allowed.
- Apply browser policies for Edge and Chrome to get rid of noisy wizards / homepages / new tab content.
- Reorganize the local variables in the module to be more consistent.

## [3.0.0] - 22-11-29

### Changed

- BREAKING CHANGE: Renamed variable `add_public_ip_to_each_vm` to `add_public_ip_address` and changed its type to `string` to provide more granularity. Its default value is now `"SharePointVMsOnly"`, to assign a public IP address only to SharePoint VMs
- Moved the definition of SharePoint Subscription packages list from DSC to the module itself
- Changed SKU of Public IP address resources to use Basic instead of Standard (except for Bastion which requires Standard)
- Changed allocation method of Public IP address resources to use Dynamic instead of Static (except for Bastion which requires Static)
- Updated the test for the value of variable `auto_shutdown_time`
- Moved variable `_artifactsLocationSasToken` to locals

### Fixed

- Fixed the random error `NetworkSecurityGroupNotCompliantForAzureBastionSubnet` when deploying Azure Bastion by updating the rules in the network security group attached to Bastion's subnet
- For variables `admin_password` and `other_accounts_password`, fixed the auto-generated password that may not be valid ([issue terraform-provider-random #337](https://github.com/hashicorp/terraform-provider-random/issues/337))

## [2.1.0] - 22-10-18

### Added

- Added variable `add_public_ip_address`
- Added examples

## [2.0.0] - 22-10-04

### Fixed

- Link to DSC extension of FE VM was not correct

### Added

- Added 6 variables to allow custom values on the size and storage account type of the virtual machines
- Added variable `enable_hybrid_benefit_server_licenses`

### Changed

- Now, only variable `resource_group_name` requires to be explicitly set
- Password variables `admin_password` and `other_accounts_password` can now be auto-generated, if they are left empty
- Added a condition in variable `admin_username` to prevent values 'admin' or 'administrator', which are not allowed by Azure
- Added a condition in variable `front_end_servers_count` as value can only be between 0 and 4 included
- Default storage account type of all virtual machines is now standard SSD disks instead of standard HDD (deployment time goes down from 1h30 to 1h)
- Increase timeout of resource azurerm_virtual_machine_extension for SharePoint VM to 120 minutes (necessary when using HDD disks instead of SSD)

## [1.3.0] -  2022-09-30

### Added

- Added variable auto_shutdown_time to configure the auto shutdown of virtual machines

### Fixed

- Make changes to work with the new version of the ARM template / DSC extensions used as reference

### Changed

- Updated variable sharepoint_version to include "Subscription-22H2" and "Subscription-RTM"
- Changed SKU of Public IP addresses to Standard, since Basic SKU will be retired
- Updated internal logic the to accomodate the changes made to the DSC extensions of the ARM template

## [1.2.1] - 2022-08-29

### Fixed

- Added rules that were missing on the network security group for Bastion
- Fixed a typo in the name of Bastion's subnet

## [1.2.0] - 2022-08-26

### Added

- Added possibility to configure Azure Bastion

### Changed

- Moved variables that were used to store configuration to locals
- Increased timeout for DSC extensions of DC and SQL to 45 minutes

## [1.1.0] - 2022-08-25

### Changed

- Added validation on variable sharepoint_version
- Removed variable dns_label_prefix and replaced it variable resource_group_name

## [1.0.0] - 2022-08-25

Initial release
