# To start using Discord Webhook first you need to do some setup first
### Step 1: Go you your Discord **Server settings**
### Step 2: Follow and find tab name **Integrations**
### Step 3: Select **Webhooks**
### Step 4: Press a button **New Webhook** to create new webhook
### Step 5: Copy your Webhook URL
![image](https://github.com/RageOfFire/ROF_AntiVPN/assets/87919450/9ca6cbbc-5ac3-410c-847b-0c9177d81775)
### Step 6: Set it in config.yml
```yml
discord-webhook:
  enable: false
  webhook-url: "your-webhook-url"
```
> Now you need to paste your url copied from **Step 5** to `webhook-url` and set `enable: true`
## And you have finish setup Discord Webhook for this plugin !
Every message you need to edit also available in `config.yml`