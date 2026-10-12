# Discord Webhook

ROF_AntiVPN can send a rich embed to a Discord channel every time a VPN/Proxy is detected.

---

## Setup

### Step 1 — Open Server Settings
Go to your Discord server, click the server name at the top-left, then **Server Settings**.

### Step 2 — Open Integrations
Find the **Integrations** tab in the left sidebar.

### Step 3 — Create a Webhook
Click **Webhooks → New Webhook**. Give it a name and choose the channel you want alerts in.

### Step 4 — Copy the Webhook URL
Click **Copy Webhook URL**.

![Webhook setup screenshot](https://github.com/RageOfFire/ROF_AntiVPN/assets/87919450/9ca6cbbc-5ac3-410c-847b-0c9177d81775)

### Step 5 — Configure config.yml

```yml
discord-webhook:
  enable: true
  webhook-url: 'https://discord.com/api/webhooks/YOUR/URL'
  name: 'ROF_AntiVPN'
  avatar: 'https://i.imgur.com/FbdMyWF.png'
  title: 'VPN/Proxy Detected'
  description: '%player% joined the server using a VPN/Proxy'
  color: 15158332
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

Then run `/rofvpn reload`.

---

## Embed Color

The `color` value is a **decimal** integer. Use a color picker like [imagecolorpicker.com](https://imagecolorpicker.com/) to find a hex color, then convert it:

| Color | Hex | Decimal |
|-------|-----|---------|
| Red | `#E74C3C` | `15158332` |
| Orange | `#E67E22` | `15105570` |
| Yellow | `#F1C40F` | `15844111` |
| Green | `#2ECC71` | `3066993` |
| Blue | `#3498DB` | `3447003` |

---

## Available Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%player%` | Player's username |
| `%ip%` | Player's IP address |
| `%risk%` | Risk score (0–100) |
| `%country%` | ISO country code (e.g. `US`) |
| `%type%` | `VPN`, `Proxy`, `Tor`, etc. |
