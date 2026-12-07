# Assign a Primary User to Microsoft Endpoint Configuriation Manager (System Center Configuration Manager) with PowerShell and the au2mator Self-Service Portal

A ready-to-use PowerShell service for the **au2mator Self-Service Portal**: assign a Primary User to Microsoft Endpoint Configuriation Manager (System Center Configuration Manager). Users or help desk staff request it in a portal form, au2mator starts the script in your Microsoft automation environment, and the result is reported back in the portal.

## What it does

- Takes the following input from the portal form: `c_Client`, `c_User`, `c_Replace`.
- Writes a log file for every request, including the request ID and the service name.
- Can send a result mail to the requester and to the target user (SMTP settings in the script).

## How it works

1. A user opens the service in the au2mator Self-Service Portal and fills in the form (Client, User, Replace). An approval step is optional.
2. au2mator runs the PowerShell script and passes the form values as `c_*` parameters, together with `InitiatedBy`, `RequestId`, `Service`, and `TargetUserId`.
3. The script runs the actual task (see *Under the hood*) and writes the outcome to the log.
4. The portal shows the result of the request; optional notifications go out by mail.

## Requirements

- au2mator 5.0.8 or later for the au2mator Hook (default, `$a2m_useau2matorHook = $true`). With older versions set `$a2m_useau2matorHook = $false`; the script then reads the request data from the au2mator database.
- au2mator Self-Service Portal with the PowerShell runner configured (see *Getting Started*).
- PowerShell modules: `ActiveDirectory`, `ConfigurationManager (SCCM console)`.
- Stored credentials in the au2mator credential store (`Import-CliXml`), see the au2mator documentation on stored credentials.
- An account or app with only the permissions this task needs. Follow least privilege.

## Input parameters of the portal service

| Parameter | Required | Meaning |
|---|---|---|
| `c_Client` | yes | Client |
| `c_User` | yes | User |
| `c_Replace` | yes | Replace |

## Under the hood

Main PowerShell commands in the custom code region: `Get-ADDomain`.

## Version history

- v 1.0 Initial Release
- Initial release: 06.04.2021, last update: 06.04.2021
- v 2.0 Migrated to Code Template V 2.0 (au2mator Hook, `a2m_` variables, KeyVault/Stored/Other authentication, multi-language mails), 07.12.2026
- v 2.1 Bugfixes, 07.12.2026

## FAQ

**Do I need au2mator to use this script?** The script is built for the au2mator Self-Service Portal. It expects the `c_*` form parameters and the au2mator initialization parameters. You can reuse the core commands listed under *Under the hood* in your own PowerShell scripts.

**How do I adapt it to my environment?** Edit the variables region at the top of the script (log path, portal URL, database, SMTP, Teams settings). Do not commit real credentials. Use the au2mator credential store instead.

**Where do I find more solutions like this?** In the [au2mator Showcase Gallery](https://au2mator.com/microsoft-endpoint-configuration-manager/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme) and in the [au2mator GitHub organization](https://github.com/au2mator).

## Getting Started

1. [Install and download au2mator Self-Service Portal](https://click.au2mator.com/au2matorInstall/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme)
2. [Configure au2mator to run PowerShell scripts](https://click.au2mator.com/StartWithPowerShell/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme)
3. Download this PowerShell script and save it to your au2mator PowerShell script path.

The au2mator Self-Service Portal starts processes in your Microsoft automation engines: [System Center Orchestrator](https://au2mator.com/scorch-automation/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme), [Azure Automation](https://au2mator.com/azure-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme) and [PowerShell](https://au2mator.com/powershell-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme).

## Premier Services

au2mator is happy to support you with automation. More information: [au2mator.com/premier-services](https://au2mator.com/premier-services/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme)

## Contribute

Feel free to add features and find or fix bugs. [www.au2mator.com](https://au2mator.com/?utm_source=github&utm_medium=social&utm_campaign=MEMCM_AssignPrimaryUserToComputer&utm_content=Readme)
