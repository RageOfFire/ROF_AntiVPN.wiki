# Getting Started

## Requirements
- Java 17+
- Spigot / Paper 1.16.5 or newer  
  *(or BungeeCord / Velocity — see [Proxy Server Setup](https://github.com/RageOfFire/ROF_AntiVPN/wiki/Proxy-Server-Setup))*

---

## Installation

1. Download the plugin `.jar` from [SpigotMC](https://www.spigotmc.org/resources/rof_antivpn.111408/)
2. Stop your server
3. Place the `.jar` into `yourserver/plugins/`
4. Start the server — `config.yml` will be generated automatically in `plugins/ROF_AntiVPN/`

---

## API Key Setup

ROF_AntiVPN v3.0 uses **two APIs**:

| API | Free tier | Key required |
|-----|-----------|--------------|
| [proxycheck.io](https://proxycheck.io) (primary) | 1,000 queries/day | Optional (higher limits with key) |
| [ipquery.io](https://ipquery.io) (fallback) | Unlimited | ❌ None needed |

ipquery.io is used **automatically** if proxycheck.io fails or hits its rate limit — so the plugin works even without a proxycheck.io key.

### Setting up a proxycheck.io key (recommended)

**Option 1 — config.yml**

Open `plugins/ROF_AntiVPN/config.yml` and set:
```yml
api-key: 'your-api-key-here'
```
Then run `/rofvpn reload`.

**Option 2 — In-game command**
```
/rofvpn setapikey your-api-key-here
```

> ⚠️ Avoid running `setapikey` in public — the key will appear in console logs. Prefer editing `config.yml` directly.

---

## Verifying It Works

1. Join the server from a VPN-connected device (or ask a friend to)
2. You should see a kick message and an alert in console / Discord
3. Run `/rofvpn check <player>` to manually inspect any online player

---

## What Happens on Login

```
Player joins
    ↓
bypass permission? → skip
    ↓
IP in whitelist? → skip
    ↓
Cache hit? → use cached result
    ↓
proxycheck.io API call
    ↓ (if fails)
ipquery.io fallback API call
    ↓ (if all fail)
api-fail-action: allow / deny
    ↓
Country in whitelist? → skip
    ↓
risk_score >= min-risk? → kick / command
```
