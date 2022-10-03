Below is the API docs for `%spaces`

## Scries
- `/spaces/all.json`
- `/spaces/groups.json`
- `/spaces/invitations.json`
- `/spaces/<path>.json`
- `/spaces/<path>/members.json`
- `/spaces/<path>/members/<patp>.json`
- `/spaces/<path>/is-member/<patp>.json`

## Pokes / actions
- `%spaces-action %add`
- `%spaces-action %update`
- `%spaces-action %remove`
- `%spaces-action %leave`
- `%visa-action %send-invite`
- `%visa-action %invited`
- `%visa-action %accept-invite`
- `%visa-action %decline-invite`
- `%visa-action %stamped`
- `%visa-action %kick-member`

## Updates / reactions
- `%spaces-reaction %initial`
- `%spaces-reaction %add`
- `%spaces-reaction %replace`
- `%spaces-reaction %remove`
- `%spaces-reaction %remote-space` - update when you subscribe to a remote space
- `%visa-reaction %invite-sent`
- `%visa-reaction %invite-received`
- `%visa-reaction %invite-removed`
- `%visa-reaction %invite-accepted`
- `%visa-reaction %kicked`

## Subscription paths
- `/updates` - for UI and other agents that need all updates
- `/spaces/<path>` - space updates from a remote space

