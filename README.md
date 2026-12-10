# ServiceNow Service Desk Triage Workspace

A custom workspace built in UI Builder (Workspace App Shell) for service desk agents to triage incidents.

## What it does
- The Home page lists active P1 and P2 incidents with no one assigned (fixed filter on the Incident table).
- Clicking an incident opens it on a Record page inside the workspace.
- The **Assign to me** button assigns the open incident to the logged-in user with one click, so it leaves the unassigned queue.

## Built with
UI Builder, Workspace App Shell, Record List, an Update Record data resource and an event handler script.

## Update sets
Import in this order:
1. `01-workspace.xml`: the app, the experience, and the Home and Record pages
2. `02-assign-to-me.xml`: the Assign to me button

## Notes
- Open the workspace through its direct URL, `/x/<instance-prefix>/service-desk-triage-workspace/home`. It may not appear in the Workspaces menu.
- Users need the `itil` role.
- Built and tested on a personal developer instance (Brazil release) with demo data only.

## Screenshots
<img width="956" height="292" alt="image" src="https://github.com/user-attachments/assets/b89f3d03-c3c2-4dc5-af0d-01d20ed8f2a6" />

<img width="951" height="475" alt="image" src="https://github.com/user-attachments/assets/87f32634-3096-476e-b50c-98a617fc32ad" />


