# Frequently Asked Questions (FAQ)

---

**Q: Can I disable the VPN check entirely?**

> Set `api-key: ''` and `fallback-api: none` in `config.yml`, or give players the `rofvpn.bypass` permission to skip the check individually.

---

**Q: Why doesn't the plugin work on my local test server?**

> When you join your own local server on the same machine/network, your IP is detected as `127.0.0.1` or a LAN address (`192.168.x.x`). These are automatically skipped — the plugin cannot and should not check loopback addresses.

---

**Q: What is the fallback API and do I need to configure it?**

> The fallback is [ipquery.io](https://ipquery.io) — completely free with no API key or registration required. It is used automatically whenever proxycheck.io fails or hits its rate limit. You don't need to configure anything; just leave `fallback-api: 'ipquery'` in the config.

---

**Q: What happens if both APIs fail?**

> The `api-fail-action` setting decides: `allow` lets the player in (default, safer), `deny` kicks them. Check your internet connectivity and API key if both fail regularly.

---

**Q: How does caching work?**

> After an IP is checked, the result is stored in memory for `cache.ttl` minutes (default 1440 = 24 hours). Repeat connections from the same IP skip the API call entirely — faster login and no wasted quota. Use `/rofvpn cache` to clear it manually, or set `ttl: 0` to disable caching.

---

**Q: A legitimate player is getting kicked. How do I allow them?**

> You have three options:
> 1. Give them the `rofvpn.bypass` permission via LuckPerms or your permission plugin
> 2. Add their IP to `whitelist.ips` in `config.yml`
> 3. Add their country to `whitelist.countries` (e.g. `['VN', 'TH']`)

---

**Q: How do I set a minimum risk score?**

> Set `detection.min-risk` in `config.yml` (0–100). For example, `min-risk: 75` only kicks players with a risk score of 75 or higher. Risk scores require a proxycheck.io API key — without one, any detected VPN/proxy will trigger punishment regardless of score.

---

**Q: Does this work on BungeeCord or Velocity?**

> Yes! Drop the same jar into your proxy's `plugins/` folder. See the [Proxy Server Setup](https://github.com/RageOfFire/ROF_AntiVPN/wiki/Proxy-Server-Setup) page for full details.

---

**Q: Can I use a custom punishment instead of kicking?**

> Yes. Set `punishment.action: command` and define `punishment.command` in `config.yml`. The command runs as console and supports the `%player%` placeholder. For example: `ban %player% VPN detected`.

---

**Q: Where are the log files stored?**

> In `plugins/ROF_AntiVPN/logs/`. A new file is created each day named `YYYY-MM-DD.log`. Each line includes a full timestamp, player name, IP, risk score, country, type, and which API provided the result.

---

**Q: Does this support PlaceholderAPI?**

> Yes. See the [PlaceholderAPI](https://github.com/RageOfFire/ROF_AntiVPN/wiki/PlaceholderAPI) page for all available `%rofvpn_*%` placeholders.
