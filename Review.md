# Role review process

## Overview

## Process

- Gather all audit entries for selected users
- Look up resource action mappings for each audit entry
- Check condition for each permission set within the user's current roles
  - $ResourceIsSelf: Check if the resource being accessed is the user's own account and then if the mapped resource action is defined in this permission set.
  - $SubjectIsOwner: Check if the subject (user) is the owner of the resource being accessed and if the mapped resource action is defined in this permission set.
  - _empty_: Tenant-wide permissions (more privileged) - Check if the mapped resource action is defined in this permission set.
- Return all current roles that match for each audit entry
- If same audit entry has multiple matching roles, and some have a tenant-wide condition - assume one or more activities needed a tenant-wide permission. If only $ResourceIsSelf or $SubjectIsOwner are present, then it is likely that the activity was performed on the user's own resources and no special role was needed.
