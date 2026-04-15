# Project Management Site Template

## Overview
A reusable SharePoint Online project site template with lists for tasks, risks, issues, decisions, and a pre-built dashboard home page. Designed to be provisioned fresh for each new project.

## Features
- Tasks list with priority, owner, due date, % complete
- Risk register with RAG status and mitigation actions
- Issue log with escalation and resolution tracking
- Decision log with rationale and sign-off
- Document library with project phase metadata
- Dashboard home page with summary web parts
- Project status report template

## Lists Included
| List | Purpose |
|------|---------|
| Project Tasks | Work breakdown with owners and dates |
| Risk Register | Probability × Impact matrix, mitigation |
| Issue Log | Active issues with escalation tracking |
| Decision Log | Key decisions, rationale, approvers |
| Stakeholders | Contact register with comms preferences |
| Change Log | Scope change requests and approvals |

## Project Structure
```
07-project-management-site-template/
├── scripts/
│   ├── Provision-ProjectSite.ps1      # Full site provisioning
│   └── New-ProjectFromTemplate.ps1   # Spin up site per project
├── templates/
│   └── project-site-template.xml      # PnP provisioning XML
├── config/
│   └── project-template-config.json
└── docs/
    └── dashboard-setup.md            # Setting up the home page
```

## Quick Start
```powershell
# Create a new project site
.\scripts\New-ProjectFromTemplate.ps1 -ProjectName "CRM Upgrade" -ProjectCode "PROJ-2024-001" -PM "pm@company.com"
```

## License
MIT
