# PlaceholderAPI

ROF_AntiVPN v3.0 integrates with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to expose VPN check results as placeholders you can use in scoreboards, tab lists, chat formats, and more.

PlaceholderAPI is a **soft dependency** — it is detected and registered automatically if present. No extra configuration needed.

---

## Available Placeholders

All placeholders use the `rofvpn` identifier.

| Placeholder | Returns | Example |
|-------------|---------|---------|
| `%rofvpn_detected%` | `true` / `false` / `unknown` | `true` |
| `%rofvpn_risk%` | Risk score 0–100, or `N/A` | `75` |
| `%rofvpn_country%` | ISO country code, or `N/A` | `US` |
| `%rofvpn_type%` | Detection type | `VPN` / `Proxy` / `Tor` / `Clean` |
| `%rofvpn_provider%` | Which API returned the result | `proxycheck.io` |
| `%rofvpn_cached%` | `true` if result is from cache | `true` |

---

## Notes

- Placeholders return data from the **in-memory cache**. If a player's IP hasn't been checked yet (e.g. they just joined and the async check is still running), `%rofvpn_detected%` will return `unknown` and others will return `N/A`.
- Results are cached for the duration set in `cache.ttl` (default 24 hours), so placeholders remain accurate between sessions as long as the server hasn't restarted.
- Use `/rofvpn cache` to clear the cache if you need fresh results immediately.

---

## Example Uses

**Scoreboard line** (using CMI or FeatherBoard):
```
VPN: %rofvpn_detected% | Risk: %rofvpn_risk%%
```

**Conditional display** (using plugins that support conditions):
```
{condition: %rofvpn_detected%=true} &c⚠ VPN Detected
```
