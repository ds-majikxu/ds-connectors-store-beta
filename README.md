# Beta plugins store

A store of beta plugins for **DS Connectors**: the file [`index.json`](index.json) lists the plugins and the connectors that each provides. **It does not list versions or packages**: the versions of a plugin are the releases of its release repository (`release.github` in the index), and the page of a plugin is the README of that repository.

This is a proof of concept with a fake connector. A plugin of this store has `beta` in its id and title.

| Plugin | Connector | Releases |
| - | - | - |
| `ds-fake-sidexis-beta` | Sidexis Uploader (fake) | [ds-fake-connector-release](https://github.com/ds-majikxu/ds-fake-connector-release) (tags `ds-fake-sidexis-beta-v<version>`) |

## Add this store

In DS Connectors: **Plugins > Discover > Add store**, with the address

```
https://raw.githubusercontent.com/ds-majikxu/ds-connectors-store-beta/main/index.json
```

A plugin is installed only if it is signed with a key that the service trusts (`--trusted-keys`). The public key of this store:

```
ObTBzbPLznL3JyQWdvVL7rVai1kyZGPmsjcrEUTQDWI=
```

See also the [DS Official store](https://github.com/ds-majikxu/ds-connectors-store-official).
