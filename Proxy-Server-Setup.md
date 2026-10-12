# Proxy Server Setup

ROF_AntiVPN v3.0 supports **BungeeCord** and **Velocity** natively. Running it at the proxy level means VPN checks happen before the player ever reaches a backend server — more efficient and harder to bypass.

---

## Which mode should I use?

| Setup | Use when |
|-------|----------|
| **Spigot/Paper only** | You have a single standalone server |
| **BungeeCord or Velocity** | You have a network with multiple backend servers |

> ⚠️ If you run a proxy network, install ROF_AntiVPN on the **proxy only**. You don't need it on backend servers.

---

## BungeeCord

### Installation
1. Drop the **same jar** into your BungeeCord's `plugins/` folder
2. Start BungeeCord — `plugins/ROF_AntiVPN/config.yml` is created automatically
3. Configure it the same way as the Spigot edition (same `config.yml` format)
4. Restart BungeeCord

The plugin reads `bungee.yml` as its descriptor (main class: `me.rageoffire.rofantivpn.bungee.ROFAntiVPNBungee`).

### How it works
- Listens on `PostLoginEvent` at the proxy level
- Checks happen asynchronously via BungeeCord's scheduler
- Disconnects detected players before they reach any backend server
- Uses the same dual-API chain (proxycheck.io → ipquery.io) and cache

---

## Velocity

### Installation
1. Drop the **same jar** into your Velocity `plugins/` folder
2. Start Velocity — `plugins/rof-antivpn/config.yml` is created automatically
3. Configure as normal and restart

> **Note:** The Velocity API dependency (`velocity-api`) must be present at compile time. If you are building from source, add it to `pom.xml` as documented in `ROFAntiVPNVelocity.java`. Pre-built releases on SpigotMC already include it.

### How it works
- Listens on `PostLoginEvent` via the Velocity event system
- Async checks via `ProxyServer.getScheduler()`
- Disconnects players using Velocity's `Player#disconnect(Component)`
- Kick message supports `&` color codes via Adventure's legacy serializer

---

## Config on Proxy

The proxy edition reads the **same `config.yml`** as the Spigot edition. All options work identically:

- `api-key`, `fallback-api`, `api-fail-action`
- `cache.ttl`
- `detection.min-risk`
- `whitelist.ips`, `whitelist.countries`
- `punishment.action` → on proxy, `kick` disconnects at proxy level; `command` is not available (use `kick`)
- `logs.console`, `logs.file`
- `discord-webhook`

---

## Permissions on BungeeCord / Velocity

Permissions (`rofvpn.bypass`, `rofvpn.alert`) are read from your permission plugin (LuckPerms, etc.) at the proxy level. Make sure LuckPerms or your permission plugin is also installed on the proxy.
