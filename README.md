# Case study: modernising sales without replacing the existing system

> Project carried out for a company, as part of my studies in **Digital Infrastructure, Systems and Networks track**. Source code and internal details are confidential.

## The problem
Sales went through an old desktop application that could only be used from a PC. Sales staff needed to take payments from a phone.

Replacing the software would have meant migrating data, retraining users and risking business interruption. I therefore chose to **build alongside the existing system**.

## Value delivered
| Need | How the solution answers it |
|---|---|
| Sell away from the PC | Checkout on an Android phone |
| Protect the existing investment | The current application stays in place, unchanged |
| Avoid double entry | Mobile sales go into the same data |
| Cope with unstable Wi-Fi | Sales are queued, then synchronised automatically |
| Know who sold what | Each seller has their own account |
| Keep operations simple | Scripted installation and automatic startup |

## Architecture
```mermaid
flowchart LR
  subgraph Store
    T[Phones] -- Local network --> S[Service on Windows PC]
    A[Desktop application] --> D[(Existing data)]
    S --> D
  end
  R[Remote access] -. VPN .-> S
```

## Technical decisions
| Decision | Reason | Trade-off |
|---|---|---|
| Local server rather than cloud | Data stays on site and selling does not depend on the internet | The PC must stay on |
| Prices recalculated by the server | The phone is not treated as a trusted source | An offline sale may need confirmation |
| Unique reference per sale | A network retry does not create a duplicate | Extra tracking on the server side |
| VPN for remote access | Avoids exposing the service to the internet | A VPN client must be installed |

## Challenges
- **Understanding a system without changing it:** working out its business rules before writing any data.
- **Consistency:** making two applications coexist on the same data.
- **Imperfect network:** handling outages without losing or duplicating sales.
- **Non-technical users:** reducing installation to a few steps.

## How this project relates to my studies
My programme, **Digital Infrastructure (Systems and Networks)**, is about installing, connecting, securing and maintaining IT systems. Here is where each area appears in the project.

| Area of study | What the project required | Why it matters |
|---|---|---|
| Network fundamentals and IP addressing | Phones and PC on the same LAN, stable address through DHCP reservation | Without a stable address the phones lose the server |
| Network services and protocols | Client/server exchange over HTTP, remote access through a VPN | Understanding how a request travels from phone to data |
| Network security | Firewall filtering, no direct exposure to the internet | Only the intended devices should reach the service |
| Windows system administration | Service started at boot, recovery after a stop, power settings, logs | The service must run with nobody logged in |
| Access management | Accounts, admin and seller roles, login limits, audit trail | Each action is controlled and traceable |
| Backup and business continuity | Backup before installation, offline queue on the phone | Protects data and keeps sales going |
| Scripting and automation | PowerShell, Batch, Bash and Python scripts | Repeatable installation with fewer manual errors |
| Troubleshooting and support | Driver checks, verification scripts, installation guide | Faults can be located and fixed on site |

## Reliability approach
Automated tests on a test copy, offline and multi-phone scenarios, a prior backup, and a validation procedure on a copy before going live.

## Working with AI
AI assisted me with analysis, code, scripts, tests and documentation. Its suggestions still need to be checked: a test on a replica does not replace validation in real conditions.

## Technologies
Python (Flask) · ODBC · Android (WebView) · PowerShell · Batch · Bash · GitHub Actions
