# Default Configuration

This is the full default `config.yml` with explanations for every option.

```yml
##############################################################
#                    ROF_AntiVPN v3.0                        #
#                      by RageOfFire                         #
##############################################################

# ─── API CONFIGURATION ────────────────────────────────────
# Primary API: proxycheck.io
# Get a free API key at https://proxycheck.io (1000 queries/day free)
# Leave empty ('') to use proxycheck.io without a key (lower limits)
api-key: ''

# Fallback API: ipquery.io
# Completely FREE, no key required, no registration.
# Used automatically when proxycheck.io fails or is rate-limited.
fallback-api: 'ipquery'   # options: ipquery, none

# What to do when ALL APIs fail
# allow = let the player in, deny = kick them
api-fail-action: allow

# ─── CACHE ────────────────────────────────────────────────
cache:
  # How long (in minutes) to remember an IP result before re-checking
  ttl: 1440   # 24 hours — set to 0 to disable caching

# ─── DETECTION SETTINGS ───────────────────────────────────
detection:
  # Minimum risk score (0–100) to trigger punishment.
  # Requires a proxycheck.io API key to get risk scores.
  # Set to 0 to act on ANY detection regardless of risk.
  min-risk: 50

  # Toggle which threat types trigger punishment
  check-vpn: true
  check-proxy: true
  check-tor: true

# ─── WHITELIST ────────────────────────────────────────────
whitelist:
  # IPs that are always allowed regardless of VPN status
  ips:
    - '127.0.0.1'
    - '0:0:0:0:0:0:0:1'

  # 2-letter country codes that are always allowed (ISO 3166-1 alpha-2)
  # Example: ['US', 'GB', 'AU']
  countries: []

# ─── PUNISHMENT ───────────────────────────────────────────
punishment:
  action: kick   # options: kick, command
  # Used when action is 'command' — runs as console. Use %player%
  command: 'ban %player% Using VPN/Proxy'

# ─── LOGGING ──────────────────────────────────────────────
logs:
  console: true   # Print detections to server console
  player: true    # Send alert to online players with rofvpn.alert
  file: true      # Write to plugins/ROF_AntiVPN/logs/YYYY-MM-DD.log

# ─── MESSAGES ─────────────────────────────────────────────
# Supports & color codes
# Placeholders: %player%, %ip%, %risk%, %country%, %type%
messages:
  kick-message: '&cSorry, VPNs are not allowed on this server!'
  command-reload: '&aROF_AntiVPN reloaded successfully!'
  command-cache-cleared: '&aIP cache cleared. &e%count% &aentries removed.'
  no-permission: '&cYou do not have permission to do that.'
  usage-main: '&cUsage: /rofvpn <reload|setapikey|check|cache>'
  usage-key: '&cUsage: /rofvpn setapikey <api-key>'
  usage-check: '&cUsage: /rofvpn check <player>'
  apikey-success: '&aAPI key updated successfully!'
  setup-key: '&cNo API key set. Use /rofvpn setapikey or edit config.yml.'
  alert-message: '&e[AntiVPN] &f%player% &7(%ip%) &e— Risk: &f%risk%% &e| Country: &f%country% &e| Type: &f%type%'
  check-result-vpn: '&e[AntiVPN] &f%player% &cIS &fusing a VPN/Proxy. Risk: &f%risk%% &f| Country: &f%country%'
  check-result-clean: '&e[AntiVPN] &f%player% &ais &fclean. Risk: &f%risk%% &f| Country: &f%country%'
  check-player-offline: '&cPlayer %player% is not online.'
  bypassed: '&7[AntiVPN] &f%player% &7has bypass permission, skipping check.'

# ─── DISCORD WEBHOOK ──────────────────────────────────────
discord-webhook:
  enable: false
  webhook-url: 'your-webhook-url'
  name: 'ROF_AntiVPN'
  avatar: 'https://i.imgur.com/FbdMyWF.png'
  title: 'VPN/Proxy Detected'
  description: '%player% joined the server using a VPN/Proxy'
  color: 15158332   # Red. Use https://imagecolorpicker.com/ (decimal)
  fields:
    1:
      name: 'Player'
      value: '%player%'
      inline: true
    2:
      name: 'IP'
      value: '%ip%'
      inline: true
    3:
      name: 'Risk'
      value: '%risk%%'
      inline: true
    4:
      name: 'Country'
      value: '%country%'
      inline: true
    5:
      name: 'Type'
      value: '%type%'
      inline: true
  thumbnail: 'https://mc-heads.net/avatar/%player%/'
```

---

## Available Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%player%` | Player's username |
| `%ip%` | Player's IP address |
| `%risk%` | Risk score (0–100), or `N/A` if not provided by API |
| `%country%` | ISO country code (e.g. `US`) |
| `%type%` | Detection type: `VPN`, `Proxy`, `Tor`, `Clean`, etc. |
