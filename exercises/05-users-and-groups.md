# Exercises 5: Users and Groups

[Summary](../summary/05-users-and-groups.md) · [Solutions](../solutions/05-users-and-groups.md)

All exercises run on lab1.

## 5.1 Users and groups (easy)

[Read first](../summary/05-users-and-groups.md#1-local-users-and-groups) · [Solution](../solutions/05-users-and-groups.md#51-users-and-groups)

1. Create the group `dev` with GID 3000.
2. Create `clara` with UID 3001, primary group `dev`, a home directory and Bash.
3. Create the system account `appsvc` without the ability to log in.
4. Add `clara` to the additional group `adm` without changing other memberships.

## 5.2 Password rules (easy)

[Read first](../summary/05-users-and-groups.md#1-local-users-and-groups) · [Solution](../solutions/05-users-and-groups.md#52-password-rules)

1. `clara` must change the password every 60 days and is warned 10 days in advance.
2. `clara` must set a new password at the next login. (After checking, set a new password as root, otherwise the following exercises fail.)
3. The account expires on 30 June 2027.
4. Newly created users should have a maximum password age of 90 days by default.

## 5.3 sudo (medium)

[Read first](../summary/05-users-and-groups.md#1-local-users-and-groups) · [Solution](../solutions/05-users-and-groups.md#53-sudo)

Members of `dev` may restart the `cron` service and show its status without a password, and nothing else. Use a separate file.

## 5.4 Profiles (medium)

[Read first](../summary/05-users-and-groups.md#2-environment-profiles) · [Solution](../solutions/05-users-and-groups.md#54-profiles)

1. The variable `LAB_ENV=training` should be set in login shells for all users.
2. New users should automatically get a file `WELCOME.txt` in their home directory and the alias `ll='ls -la'`.
3. For `clara` only, `~/bin` should be at the beginning of `PATH`.

## 5.5 Limits (medium)

[Read first](../summary/05-users-and-groups.md#3-resource-limits) · [Solution](../solutions/05-users-and-groups.md#55-limits)

1. `clara` may open at most 2048 files (soft) and 4096 files (hard).
2. Members of `dev` may start at most 150 processes.
3. Prove both limits.

## 5.6 ACLs (medium)

[Read first](../summary/05-users-and-groups.md#4-acls) · [Solution](../solutions/05-users-and-groups.md#56-acls)

The folder `/srv/project` belongs to `root:dev` with permissions `770`.

1. The user `auditor`, who is not in `dev`, should be able to read everything but change nothing. This also applies to future files.
2. Members of `dev` should be able to write to new files as well.
3. Afterwards someone runs `chmod g-w /srv/project/a.txt`. What changes, and for whom?

## 5.7 Locking an account (easy)

[Read first](../summary/05-users-and-groups.md#1-local-users-and-groups) · [Solution](../solutions/05-users-and-groups.md#57-locking-an-account)

`clara` is on vacation. Lock the account so that logging in with an SSH key is not possible either, then unlock it again.

## 5.8 LDAP (hard)

[Read first](../summary/05-users-and-groups.md#5-ldap) · [Solution](../solutions/05-users-and-groups.md#58-ldap)

An LDAP server is running at `ldap://ldap.lab.local` with the base `dc=lab,dc=local` and StartTLS. The CA certificate is located at `/etc/ssl/certs/lab-ca.pem`. Configure lab1 so that LDAP users are resolved, can log in and get a home directory at first login.

Without your own LDAP server, you can check the configuration with `sssctl config-check`. For a real test, `slapd` on another VM is suitable.
