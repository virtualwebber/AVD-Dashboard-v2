# AVD Live Dashboard 2612.14.02

**Release Date** 14 December 2026

---

**Overview**

A live dashboard for Azure Virtual Desktop. One window shows your host pools, session hosts, user sessions,
workspaces and app groups, scaling plans, images, costs and more, and lets you act on them (drain, start,
restart, add hosts, create host pools and so on). 

**Design principles**

A standalone Windows app for running AVD without a management server, a subscription of its own or a third-party licence. You open it, sign in, and manage.

**What it does**

| Area | Monitor | Manage |
| --- | --- | --- |
| **Host pools** | Available, unavailable and drained VMs, sessions, image version, scaling plan, deployment progress, Start VM on Connect history, private endpoints | Create and delete host pools, edit settings and RDP Shortpath, add, update and remove session hosts, session host configuration, install Azure Monitor Agent, configure diagnostics |
| **Session hosts** | Status, power and health, CPU / memory / disk / input delay heat map, performance history, CPU credits, running costs | Drain mode, start, deallocate, restart, Run Command, RDP, open C$ and Event Viewer, assign or unassign users, delete |
| **User sessions** | Who is signed in and where, session history, logon (Winlogon) stages, unique users, a user's timeline | Send messages, log off, shadow |
| **Workspaces and app groups** | Which groups are in which workspace, who has access, published apps, architecture diagram | Create workspaces and app groups, duplicate a group, assign users and groups, add, edit and duplicate apps, rename desktops |
| **Scaling plans** | Plans, schedules, attached host pools, scaling history | Create and edit plans, turn them on or off per host pool |
| **Azure Files and FSLogix** | Share usage against quota, profile sizes and what is using the space, locked profiles, FSLogix and event logs | Create storage accounts and shares, resize, domain join and permissions, unlock, delete and clean up profiles |
| **Images** | Azure Compute Galleries, image versions and replication, image job progress | Create an image from a gold VM (optional Appx removal, WDOT, DelProf2, clear event logs), resume a job, clean up old snapshots and versions |
| **Infrastructure servers** | Power state, size, IP address and costs of supporting VMs | Start, deallocate, restart, RDP |
| **Alerts** | Firing and past alerts, alert rules | Deploy the standard AVD alerts, turn rules on or off, set e-mail recipients, acknowledge and close |
| **Monitoring** | Top users, client types, round trip time by gateway region, KQL queries, HTML export | Create the Log Analytics workspace and AVD Insights data collection rule |
| **Administration** | Audit log of every change made from the dashboard, check your Azure permissions | Scheduled clean-up tasks, config editor, create the dashboard's custom role and resource groups |

Changes are confirmed before they are made and need the matching Azure permissions.

**Screenshots**

Sample data (Contoso); light and dark themes.

| Light | Dark |
| --- | --- |
| ![Per Host Pool](screenshots/dashboard.png) | ![Per Host Pool, dark theme](screenshots/dashboard-dark.png) |
| *Per Host Pool: summary strip, host pools and the selected pool's details and actions* | |
| ![Session Hosts](screenshots/session-hosts.png) | ![Session Hosts, dark theme](screenshots/session-hosts-dark.png) |
| *Session Hosts: status, sessions and users, CPU / memory / disk / input delay heat map* | |

**Several subscriptions at once**

Pick more than one in Switch subscription: each gets a card (with a switch to hide it) and a Subscription column.

![Per Host Pool, three subscriptions](screenshots/dashboard-3subs.png)

![Session Hosts, three subscriptions](screenshots/session-hosts-3subs.png)

**Requirements**

- Windows 10 or 11 (64-bit), or Windows Server 2016 or later. Nothing to install - the .NET runtime is inside the exe.
- An Azure account (Microsoft Entra ID sign-in, MFA supported) with access to the subscription. Viewing needs read access; changes need the matching permissions.
- Internet access to Azure (Azure Resource Manager and Microsoft Entra sign-in). Updates are checked on GitHub.
- A config file (`*.psd1`) in a `config` folder next to the exe, or in `%APPDATA%\AVDDashboard\config`.

**Getting started**

1. Download `AVD-Dashboard.exe` and put it in a folder of its own, for example `C:\Tools\AVD-Dashboard`.
2. Run it and sign in with your Azure account. MFA works as usual.
3. With no config file, it opens on your account's first subscription, which is enough to look around. Use **Switch subscription** to pick another, or tick several to see them together.

**Config file and Settings: what's the difference?**

| | Config file | Settings |
| --- | --- | --- |
| What | Your environment: tenant, subscriptions, workspace, resource groups to include or exclude, image and storage options | Your own preferences: refresh intervals, hidden tabs and columns, theme, thresholds |
| Where | A `*.psd1` file in a `config` folder next to the exe, or in `%APPDATA%\AVDDashboard\config` | The **Settings** button in the dashboard, saved for your Windows user (separately for each config) |
| Who | Usually one file shared by the team | Each person |
| Changes apply | After **Reload config** in Settings | Straight away |

A minimal config file:

```powershell
@{
    Name  = 'Contoso Production'
    Azure = @{
        TenantId       = '00000000-0000-0000-0000-000000000000'
        SubscriptionId = '11111111-1111-1111-1111-111111111111'
    }
}
```

- **Log Analytics workspace:** if you don't set one, the dashboard finds it from your host pools' diagnostic settings.
- **Several environments:** put one config file per environment in the `config` folder. The dashboard asks which to use at start-up and can remember your choice.
- **Editing:** use **Tools → Config Editor** instead of editing the file by hand.

---

**Executable**

AVD-Dashboard.exe (60.8 MB, standalone - nothing to install)

Download: https://github.com/virtualwebber/AVD-Dashboard-v2/releases/latest

**Digital signature**

Digitally signed using DigiCert.

**Checksums**

SHA256 - FA558C5222F4FEEFE3577CE0864B25980812DE375AEB825087C763D0688B57FF

**VirusTotal Result**

This build was not scanned.

To check a download: `Get-FileHash .\AVD-Dashboard.exe -Algorithm SHA256`