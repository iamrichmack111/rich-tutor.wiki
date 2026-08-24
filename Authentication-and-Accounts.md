# Authentication and Account Management

## Account Flow

![Authentication Flow](diagrams/auth-flow.svg)

Rich Tutor supports three roles:

| Role | Purpose |
|---|---|
| Admin | Manage the platform |
| Parent | Review linked students |
| Student | Use the learning environment |

## Password Storage

Passwords are not intended to be stored as plaintext.

Werkzeug password hashing is used to generate and verify password hashes.

## Temporary Passwords

An administrator can create a student or parent account with a temporary password.

The account receives:

    must_change_password = 1

After successful authentication, the application redirects the user to the password-change workflow.

The user cannot continue into the normal application until the password has been replaced.

After successful replacement:

    must_change_password = 0

## Invite Accounts

Invite-created users are different.

The user chooses a password while accepting the invitation, so the account does not need to begin in forced-password-change mode.

## Administrator Password Reset

An administrator can reset a parent or student password.

A reset:

1. generates a new password hash;
2. updates the account;
3. sets `must_change_password`;
4. requires the user to replace the temporary password at next login.

## Account State

Accounts can be enabled or disabled.

This gives the administrator a way to revoke application access without deleting educational history.
