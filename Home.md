#![logo](../web/public/) Entra Role Reaper

Full-stack app to perform access reviews of Entra ID users.

Backend: .NET 9 Minimal API, Microsoft Identity (OBO) + Microsoft Graph
Frontend: Vite + React + TypeScript + Tailwind + shadcn/ui components
What it does
Search and select users and groups from Entra ID
Choose a time period for review
Backend processing per user:
Aggregates directory audit logs within the selected window
Maps operation names (ActivityDisplayName) to required Graph permissions via server/Configuration/permissions-map.json
Determines which permissions are actually granted today via the user’s current directory roles and surfaces the granting role names
Flags privileged permissions and includes Entra PIM data: eligible roles and currently active PIM assignments (if API permissions allow)
Suggests least-privilege roles using a minimal set-cover of required permissions derived from the user’s operations, preferring roles with fewer privileged actions and smaller overall scope
UI highlights:
Permissions grouped by granting role with badges (PIM, Privileged) and an expandable Targets section
Suggested roles include a “Why suggested” note (covered required permissions, privileged count, total allowed)