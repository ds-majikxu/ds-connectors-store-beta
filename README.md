# Partner plugins store

A store of plugins of partners for **DS Connectors**: the file [`index.json`](index.json) lists the plugins and the connectors that each provides. **It does not list versions or packages**: the versions of a plugin are the releases of its release repository (`release.github` in the index), and the page of a plugin is the README of that repository.

This is a proof of concept with a fake connector.

| Plugin | Connectors | Releases |
| - | - | - |
| `ds-fake-partner` | Sidexis Uploader (fake) | [ds-fake-connector-release](https://github.com/ds-majikxu/ds-fake-connector-release) (tags `ds-fake-partner-v<version>`) |

## Add this store

In DS Connectors: **Plugins > Discover > Add store**, with the address

```
https://raw.githubusercontent.com/ds-majikxu/ds-connectors-store-partner/main/index.json
```

A plugin is installed only if it is signed with a key that the service trusts (`--trusted-keys`). The public key of this store:

```
ObTBzbPLznL3JyQWdvVL7rVai1kyZGPmsjcrEUTQDWI=
```

See also the [DS Official store](https://github.com/ds-majikxu/ds-connectors-store-official).
