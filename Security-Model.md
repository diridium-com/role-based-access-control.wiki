# Security Model

RBAC replaces the engine's default always-allow authorization controller with a server-side controller that checks every REST operation against the caller's role. This page describes where the enforcement boundary actually is, what users see when they are denied, and the operational hazards you should plan for.

## Enforcement Is Server-Side

The client plugin hides task buttons and menu items the user cannot use. That is a convenience, not the security boundary. Every operation is checked on the server when the REST call arrives, so a request sent directly with curl or a script is subject to exactly the same permission check as one sent from the Administrator. If the client fails to load the user's permissions at login, it fails closed and hides every task until a retry succeeds; the server keeps enforcing regardless.

## Deny by Default

A user with no role assigned is denied everything beyond the infrastructure operations listed below. They can log in and change their own password, but channel lists come back empty and any permission-gated operation is refused. Access starts at zero and is granted, never assumed.

One deliberate exception: an operation that declares no permission is allowed for any authenticated user with a role, and the server logs a warning naming the operation. That covers plugin endpoints declared without a permission, and dozens of engine operations in OIE 4.7.0, mostly helpers behind screens that are already gated, such as the database connectors' table lookup (`getTables`). Denying unknowns would break plugins the controller has never seen, which is a worse failure mode. Gating the engine's undeclared operations belongs in the engine: RBAC reads the engine's permission declarations at startup, so once the engine declares one, RBAC enforces it with no plugin change. Since 1.4.0 RBAC also reads the permissions extensions declare on the servlet operations they register, and enforces any such permission a role can be granted. On OIE 4.7.0 the built-in connectors' test and lookup calls declare none, so they still fall through until the engine declares them, which [OpenIntegrationEngine/engine PR #588](https://github.com/OpenIntegrationEngine/engine/pull/588) does. Watch the server log for `allowing unknown operation` lines if you want to audit what falls through.

## What a Denial Looks Like

A denied operation returns HTTP 403 with a reason phrase naming the missing permission, for example `Missing permission: viewMessages`. The Administrator surfaces that text in its error dialog, so a user (or the admin helping them) can see exactly which grant is missing instead of a generic "forbidden". Denied attempts are also recorded as failure events in the server event log.

## Graceful Degradation

A handful of core engine reads (`getChannels`, `getAllUsers`, `getUser`, `getChannelIdsAndNames`, and similar) are designed by the engine to degrade rather than error: when the caller is not authorized, the servlet returns an empty list, or only the caller's own record, instead of failing. For these operations RBAC reports "not authorized" quietly instead of throwing a 403, so the engine's degradation works as designed. The practical effect: a limited user still logs in cleanly, sees an empty channel list rather than an error storm, and sees only their own entry in the user list.

## Always-Allowed Operations

A small whitelist is open to every authenticated user because the client needs it to start up at all:

- **`getStatus` and `getServerId`** - basic server status and identity checks.
- **RBAC's own `getMyPermissions` and `getExtensionTaskPermissions`** - the client fetches these after login to know which tasks to show.

Separately, any user can update their own user record and password, regardless of role. Without this, the forced password change on first login would lock out anyone whose role lacks user management. The same goes for a user's own Administrator preferences. Since 1.4.0 another user's preferences need Manage Users; before, any role could read and change them.

## Plugin Settings

Since 1.3.0 the engine's plugin-settings calls (`GET` and `PUT /api/extensions/{name}/properties`) are allowed only under the exact name of an installed plugin or connector, and rbac's own settings only to users holding the admin role. The engine looks settings up by name, and MySQL and SQL Server compare names ignoring case by default, so before 1.3.0 a user whose role lacked a plugin's settings permission could read and change that plugin's settings on those databases by changing the case of its name (measured on OIE 4.7.0 with MySQL 8.4 against Data Pruner). Refusals are recorded as failures in the event log.

## Admin Role and Lockout Guards

Users assigned to the role flagged `is_admin` bypass all permission checks. The bypass is by role flag, not user ID, so multiple admin users are supported. User 1 is only special to the startup seeder: a fresh install assigns it to the admin role, and any later restart re-assigns it if it somehow ended up with no role. Enforcement itself never looks at the user id.

Several server-side guards make it hard to lock yourself out:

- **The admin role cannot be deleted.** Its name and description can change; the flag cannot.
- **The admin role must keep the full core permission set** and cannot be given channel restrictions.
- **The last admin user cannot be unassigned or moved to a non-admin role.** Assign a second admin first.
- **The last admin user cannot be deleted from the Users panel**, even by an admin. The guard runs ahead of the admin bypass, so an admin cannot delete themselves out of the system.
- **Exporting and importing roles needs the admin role** (since 1.3.0). An import can create and overwrite roles wholesale, and the admin role sees every channel, so an export can name each one.
- **Listing and removing orphaned permissions needs the admin role** (since 1.4.0).

Since 1.4.0, role changes on one engine run one at a time, including those other plugins make through `UserRoles`, so two changes at the same moment can't both remove one of the last two admins. [Plugin Authors](Plugin-Authors#role-changes-run-one-at-a-time) has the details and what the rule doesn't cover.

The "last admin" count only includes live users. Assignments left behind by users deleted from the engine do not count toward the floor, so an orphaned row cannot mask a real lockout. Since 1.3.0 such a row is removed on the next request after the engine deletes the user, and at startup for users deleted while the plugin was not loaded.

## Names in the Log

Since 1.4.0 RBAC escapes the role, permission, channel, user and plugin names in its log lines: a line break shows as `\n`, a right-to-left override as `\u202E`. A name can't add a fake line to mirth.log or make one read reversed in a browser or the Administrator's Server Log.

## If the RBAC Tab Can't List Roles

Before 1.4.0, RBAC didn't check role names, descriptions and permissions for characters XML can't carry, such as a bell (U+0007). A role holding one stops both the desktop and the web Administrator from listing roles, and blocks role export. Since 1.4.0, new and changed names and descriptions and newly added permissions can't hold them. At startup RBAC logs a warning for each existing role that holds one, with the role's id, saying it "has a character that stops the Administrators from listing roles and blocks role export."

Delete the role through the REST API, then recreate it in the role editor:

```bash
curl -k -u admin -H 'X-Requested-With: OpenAPI' -X DELETE https://<engine>:8443/api/extensions/rbac/roles/<id>
```

Deleting a role also removes it from its users, so assign them the new role.

## manageExtensions Is a Privileged Grant

Treat `manageExtensions` as admin-equivalent. A user holding it can disable the RBAC extension, and on the next restart the engine reverts to its default always-allow controller, making every user an effective admin. This mirrors stock OIE, where `manageExtensions` already means "install and run arbitrary plugin code". The role editor flags the permission with a warning tooltip. Grant it only to people you would trust with the admin role itself.

## Manage Roles Is Not a Security Boundary

`Manage Roles` is for delegating user management. On its own it gives no access to channels or server settings, but a holder can give their own account any role, the admin role included (measured on OIE 4.7.0 with rbac 1.2.0). Both role editors flag it with a warning tooltip, like `manageExtensions`.

## Operational Hazards

These are documented behaviors to plan around, not bugs.

**RBAC can silently revert to allow-all in two ways.** First, an engine upgrade: the plugin declares `mirthVersion` 4.7.0 and the engine matches it by exact equality, so after any engine version bump an un-rebuilt RBAC plugin is unloaded and the engine falls back to the default always-allow controller, with only a log line to tell you. After every engine upgrade, verify the RBAC settings tab is present and permission gating is active before letting users back in. Second, a `manageExtensions` holder disabling the extension, as described above. There is no in-UI recovery during the disable-to-restart window; re-enable the extension and restart.

**Some in-panel edit controls are cosmetic-only on the client.** The client hook governs task-pane items (Refresh, Save, Import, Export), not every button the engine builds into a settings panel body. Example: a user with `viewConfigurationMap` but not `editConfigurationMap` has Save and Import hidden on the Configuration Map tab, but the panel's own Add/Remove buttons and editable cells stay live. They can type into a row they can never persist. This is cosmetic, not a hole: the Save task stays hidden and the save operation is gated server-side regardless. The engine exposes no per-widget authorization hook, so these panel-body controls cannot be suppressed from a plugin. This is not specific to RBAC or to this panel: every plugin's Swing settings panel has the same exposure, because the hook simply does not exist in the Swing client. The [Web Administrator](Web-Administrator) does better here; its panels consult the authorization controller directly, so in-panel controls the role does not grant are hidden, not just task-pane items.

---
[Home](Home)
