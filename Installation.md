# Installation

## Entra ID application registration

Navigate to Entra ID app registration and create new.

**Redirect URI (Web):** http://localhost:5099/signin-oidc or your FQDN:port  
**Redirect URI (Single Page Application):** http://localhost:5173/ or your FQDN:port  
**Expose an API:** api://<fqdn>/entra-role-reaper with scope access_as_user  
**Client secret:** create and store securely

Grant admin consent to API permissions required by the API to call Microsoft Graph on-behalf-of the user:

Microsoft Graph delegated scopes (admin consent):
- User.Read
- User.ReadBasic.All
- User.Read.All
- Group.Read.All
- Directory.Read.All
- AuditLog.Read.All
- RoleManagement.Read.Directory
- RoleEligibilitySchedule.Read.Directory (required to read PIM eligible roles)
- RoleAssignmentSchedule.Read.Directory (required to read PIM active assignments)

Note on PIM: To include Microsoft Entra PIM information in reviews (eligible and active PIM assignments), the API needs the schedule read scopes above. Without them, the app still works but won’t display PIM labels or eligibility.
