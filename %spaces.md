Below is the API docs for `%spaces`

A space path is similar to a group or resource path: `<patp>/<cord>` or `~lomder-librun/holium-workspace`

## Scries

- `/spaces/all.json`
- `/spaces/groups.json`
- `/spaces/invitations.json`
- `/spaces/<space-path>.json`
- `/spaces/<space-path>/members.json`
- `/spaces/<space-path>/members/<patp>.json`
- `/spaces/<space-path>/is-member/<patp>.json`

### `/spaces/all.json`

#### Response
```json
{
    "spaces": {
        "/~dev/our": {
            "name": "~dev",
            "theme": {
                "windowColor": "#fff",
                "accentColor": "#4E9EFD",
                "inputColor": "#fff",
                "backgroundColor": "#C4C3BF",
                "dockColor": "#fff",
                "mode": "light",
                "iconColor": "rgba(95,94,88,0.3)",
                "wallpaper": "https://images.unsplash.com/photo-1622547748225-3fc4abd2cca0?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=2832&q=100",
                "textColor": "#333333"
            },
            "picture": "",
            "path": "/~dev/our",
            "type": "our",
            "updatedAt": 1664811378253,
            "color": "#000000"
        }
    }
}
```
### `/spaces/groups.json`

#### Response
```json
{
    "groups": {
        "/~dev/~2022.9.02..18.03.19": {
            "name": "",
            "memberCount": 2,
            "creator": "~dev",
            "picture": "",
            "path": "/~dev/~2022.9.02..18.03.19",
            "color": "0x0"
        },
        "/~dev/test-group": {
            "name": "Test group",
            "memberCount": 1,
            "creator": "~dev",
            "picture": "",
            "path": "/~dev/test-group",
            "color": "0x0"
        }
    }
}
```

### `/spaces/invitations.json`

#### Response
```json
{
    "invitations": {
        "/~dev/test-3": {
            "role": "member",
            "name": "Test 3",
            "picture": "",
            "path": "/~dev/test-3",
            "message": "",
            "type": "group",
            "inviter": "~dev",
            "invitedAt": 1664817038257,
            "color": "#000000"
        }
    }
}
```

### `/spaces/<path>.json`

#### Response
```json
{
    "space": {
        "name": "~dev",
        "theme": {
            "windowColor": "#fff",
            "accentColor": "#4E9EFD",
            "inputColor": "#fff",
            "backgroundColor": "#C4C3BF",
            "dockColor": "#fff",
            "mode": "light",
            "iconColor": "rgba(95,94,88,0.3)",
            "wallpaper": "https://images.unsplash.com/photo-1622547748225-3fc4abd2cca0?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=2832&q=100",
            "textColor": "#333333"
        },
        "picture": "",
        "path": "/~dev/our",
        "type": "our",
        "updatedAt": 1664811378253,
        "color": "#000000"
    }
}
```

### `/spaces/<path>/members.json`

#### Response
```json
{
    "members": {
        "~fes": {
            "status": "invited",
            "roles": [
                "member"
            ],
            "alias": ""
        },
        "~dev": {
            "status": "host",
            "roles": [
                "admin",
                "owner"
            ],
            "alias": ""
        }
    }
}
```

### `/spaces/<path>/members/<patp>.json`

#### Response
```json
{
    "member": {
        "status": "invited",
        "roles": [
            "member"
        ],
        "alias": ""
    }
}
```

### `/spaces/<path>/is-member/<patp>.json`

#### Response
```json
{
    "is-member": true
}
```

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

