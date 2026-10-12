# Commands & Permissions

## Commands

The main command is `/rofvpn` (alias: `/vpn`).

| Command | Description | Permission |
|---------|-------------|------------|
| `/rofvpn reload` | Reload `config.yml` without restarting | `rofvpn.admin` |
| `/rofvpn setapikey <key>` | Update proxycheck.io API key and save to config | `rofvpn.admin` |
| `/rofvpn check <player>` | Manually check an online player's IP | `rofvpn.check` |
| `/rofvpn cache` | Clear the in-memory IP result cache | `rofvpn.admin` |

---

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `rofvpn.admin` | Access to `reload`, `setapikey`, and `cache` commands | `op` |
| `rofvpn.check` | Manually check a player's IP with `/rofvpn check` | `op` |
| `rofvpn.bypass` | Skip VPN check entirely on login | `false` |
| `rofvpn.alert` | Receive in-game alert messages when a VPN is detected | `op` |

---

## Notes

- `rofvpn.bypass` is the permission to give trusted staff or VIP players who use legitimate VPNs.
- `rofvpn.alert` players receive the `alert-message` from `config.yml` every time a detection occurs.
- `/rofvpn reload` also rebuilds the API provider chain and updates cache TTL — no restart needed after config changes.
