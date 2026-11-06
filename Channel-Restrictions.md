# Channel Restrictions

Every role sees either all channels or only the channels on its list, and since 1.3.0 that list can be empty, which means no channels. A restricted user sees and touches only the channels on their role's list. Everything else is filtered out server-side before the response leaves the engine.

## All Channels vs Specific Channels

The Channel Restrictions tab of the role editor offers two modes:

- **All Channels** - the role places no channel limits. Users see every channel their permissions allow.
- **Specific Channels** - the role carries a whitelist. Pick channels from a checkbox list, each labeled with its name and id. With nothing ticked the role sees no channels, and the editor says so: "This role sees no channels until some are ticked."

Restrictions narrow scope, they never grant anything. A user still needs the relevant permissions (view channels, view messages, start/stop channels, and so on). The whitelist decides which channels those permissions apply to.

Two cases sit outside the whitelist model. Users on the admin role are never channel-restricted, and the editor disables the admin role's channel controls to match. A user with no role at all is denied every channel.

## What Restriction Means in Practice

The plugin hands the engine a per-request channel filter through the engine's `ChannelAuthorizer` hook. The engine's REST layer then redacts channel-scoped data before returning or acting on it:

- **Channel list** - the Channels view lists only whitelisted channels, and channel summaries, enable/disable, and initial-state changes are trimmed the same way
- **Dashboard** - status listings show only whitelisted channels; start, stop, pause, resume, and halt requests are reduced to the whitelist before they run
- **Messages** - message browsing, content, counts, and reprocessing are checked against the channel id on every call; a request for a channel outside the whitelist is rejected with a 403
- **Deploy and undeploy** - deploy operations are scoped to the whitelist as well

The filter runs inside the engine's REST layer, so it applies no matter which client makes the call.

## Deleted Channels

Since 1.3.0 the plugin removes a restriction the moment its channel is deleted: every role restricted to that channel loses the reference, with a log line per role. Channels deleted while the plugin was not loaded (disabled, or a release before 1.3.0) are cleaned up at the next startup. A role whose channels are all gone stays restricted, to no channels, so nothing widens; an administrator then picks new channels for it. Before 1.3.0 the editor listed such references under "Deleted channels" with a Purge box; that list is gone, because the references are.

## No Channels

Since 1.3.0 a role is stored with an explicit restricted flag. Specific Channels with nothing ticked is a state of its own: the role sees no channels until some are ticked, and the editor says so instead of warning. Before 1.3.0 an empty list meant every channel, and the editor warned before saving it. The upgrade to 1.3.0 marks every role that had channels as restricted, so existing roles keep their meaning.

The editor only lists the channels the signed-in user may see. A role's restrictions to channels outside that view are kept on save, not dropped, so a Manage Roles holder who is themselves channel-restricted can edit a role's description or permissions without widening it.

## Limitations

Channel scoping is only as complete as the engine's redaction coverage. The plugin's permission checks have no channel dimension of their own; the whitelist is enforced entirely through the engine's `ChannelAuthorizer` machinery. A few engine endpoints do not pass through that machinery, so a restricted user who also holds the matching permission can still reach data across the channel boundary:

- `updateChannel` authorizes the channel id in the URL path but persists the channel in the request body
- `getAllStatistics` returns statistics for all channels
- `getChannelGroups` returns group-to-member references
- `getServerConfiguration` returns full channel and alert definitions (requires the backup permission)
- Alert create, read, update, and delete have no channel dimension

These are engine limitations, and the plugin cannot patch them. In practice the exposure is bounded by permissions: each of these endpoints still requires its own grant. Keep restricted roles lean, and avoid pairing a channel whitelist with broad grants like channel management or configuration backup where the boundary matters.

---
[Home](Home)
