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
### `%spaces-action %add`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "spaces-action",
        "json": {
            "add": {
                "slug": "test-3",
                "payload": {
                    "name": "Test 3",
                    "type": "group",
                    "access": "public",
                    "picture": "",
                    "color": "#000000",
                    "archetype": "community"
                },
                "members": {
                    "~fes": {
                        "roles": ["member"],
                        "alias": "",
                        "status": "invited"
                    }
                    
                }
            }

        }
    }
]
```

### `%spaces-action %update`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "spaces-action",
        "json": {
            "update": {
                "path": {"ship": "~dev", "space": "test-3"},
                "payload": {
                    "name": "Updated name"
                }
            }
        }
    }
]
```

### `%spaces-action %remove`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "spaces-action",
        "json": {
            "remove": {
                "path": {"ship": "~dev", "space": "test-3"}
            }
        }
    }
]
```

### `%spaces-action %leave`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "fes",
        "app": "spaces",
        "mark": "spaces-action",
        "json": {
            "leave": {
                "path": {"ship": "~dev", "space": "test-3"}
            }
        }
    }
]
```

### `%visa-action %send-invite`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "visa-action",
        "json": {
            "send-invite": {
                "path": {"ship": "~dev", "space": "test-3"},
                "ship": "~fes",
                "role": "member",
                "message": "You should join!"
            }
        }
    }
]
```


### `%visa-action %accept-invite`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "bud",
        "app": "spaces",
        "mark": "visa-action",
        "json": {
            "accept-invite": {
                "path": {"ship": "~dev", "space": "test-3"}
            }
        }
    }
]
```
### `%visa-action %decline-invite`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "visa-action",
        "json": {
            "decline-invite": {
                "path": {"ship": "~dev", "space": "test-3"},
            }
        }
    }
]
```

### `%visa-action %kick-member`

```json
[
    {
        "id": 1,
        "action": "poke",
        "ship": "dev",
        "app": "spaces",
        "mark": "visa-action",
        "json": {
            "kick-member": {
                "path": {"ship": "~dev", "space": "test-3"},
                "ship": "~fes"
            }
        }
    }
]
```

## Updates / reactions
- `%spaces-reaction %initial`
- `%spaces-reaction %add`
- `%spaces-reaction %replace`
- `%spaces-reaction %remove`
- `%spaces-reaction %remote-space` - update when you subscribe to a remote space
- `%visa-reaction %invite-sent` - when a new member is added with `role=invited`
- `%visa-reaction %invite-received`
- `%visa-reaction %invite-removed`
- `%visa-reaction %invite-accepted` - when a new member is added with a role
- `%visa-reaction %kicked` - when a member is kicked

## Subscription paths
- `/updates` - for UI and other agents that need all updates
- `/spaces/<path>` - space updates from a remote space

