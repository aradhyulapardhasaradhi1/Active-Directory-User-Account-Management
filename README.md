# Active-Directory-User-Account-Management

# Active Directory User Account Management

Hands-on practice managing Active Directory user accounts in a home lab: unlocking accounts, resetting passwords, creating users, disabling and enabling accounts, and managing group membership. Each request is logged and worked as a ticket in Spiceworks Help Desk.

All screenshots are in one PDF: [AD-Helpdesk-Tickets-Screenshots.pdf](AD-Helpdesk-Tickets-Screenshots.pdf)

## Lab Environment

| Item | Details |
|------|---------|
| Hypervisor | VMware Workstation Pro |
| Server | Windows Server 2025 (domain controller `DC01`) |
| Client | Windows 11 Enterprise (domain joined) |
| Domain | `Pardhu.com` |
| OU structure | `DC01-Practice` > `Computers`, `Users` > `Finance`, `HR`, `IT` |
| Security groups | `IT`, `Finance`, `Disabled-Users` |
| Ticketing | Spiceworks Help Desk |
| Tools | Active Directory Users and Computers (ADUC) |

## Tickets Covered

| Ticket | Request | Requested by | Priority | Result |
|--------|---------|--------------|----------|--------|
| 11 | Account locked out, unlock only (no password reset) | Ben Stokes | Medium | Account unlocked |
| 12 | Forgot password, password reset | Martin Guptil | Medium | Password reset, must change at next logon |
| 13 | Disable user and move to disabled group | Virat Kohli (HR) | High | Account disabled, added to `Disabled-Users` |
| 14 | New user account, add to IT group | Virat Kohli (HR) | Medium | Account created in IT OU, added to `IT` |
| 15 | Account disabled, enable request | Kagiso Rabada | Medium | Account enabled after HR approval |

## Ticket 11: Account Unlock (Ben Stokes)

**Issue:** The user saw "The referenced account is currently locked out and may not be logged on to." He knew his password, so no reset was needed.

**Resolution:** Unlocked the account in ADUC from the Account tab of his user properties (`Pardhu.com > DC01-Practice > Users > IT`). The password was not changed.

## Ticket 12: Password Reset (Martin Guptil)

**Issue:** The user saw "The password is incorrect. Try again." and had forgotten his password.

**Resolution:** Verified the user, then reset his password in ADUC (`Finance` OU) with a temporary password and "User must change password at next logon" selected. The temporary password was shared securely.

## Ticket 13: Disable User and Move to Disabled Group (David Warner)

**Issue:** HR (Virat Kohli) requested that the account be disabled as part of offboarding.

**Resolution:** Disabled the account in ADUC, confirmed with the "Object david warner has been disabled" message, and added the user to the `Disabled-Users` security group.

## Ticket 14: New User Creation (Mark Wood)

**Issue:** HR (Virat Kohli) requested a new account for a joiner in the IT department.

**Resolution:** Created the user `mark wood` (`mwood@Pardhu.com`) in the `IT` OU with a temporary password and "User must change password at next logon" selected, then added the user to the `IT` security group.

## Ticket 15: Enable Disabled Account (Kagiso Rabada)

**Issue:** The user saw "Your account has been disabled. Please see your system administrator." and requested that the account be enabled.

**Resolution:** After HR approval, enabled the account in ADUC and confirmed with the "Object kagiso rabada has been enabled" message.

## Skills Practised

- Active Directory Users and Computers: unlock, reset password, enable, disable, create users
- Group membership management with security groups
- OU-based user organisation
- Ticket handling in Spiceworks: priority, assignment, resolution notes
- Verifying identity and getting approval before sensitive account changes

## Repository Contents

| File | Description |
|------|-------------|
| `README.md` | Lab overview and ticket walkthroughs |
| `AD-Helpdesk-Tickets-Screenshots.pdf` | All 12 screenshots in ticket order, images only |

