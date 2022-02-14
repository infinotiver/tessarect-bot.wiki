# Setting up
You need to create a bot and get some api keys for Proper functioning
### Register a Discord bot application

1. Go to Discord's [Developer Portal](https://discord.com/developers/applications).
2. Create a new application.

   > Take note of the `APPLICATION ID` on the General Information tab page. You will need it to invite the bot to your server in step 5.
3. Go to the Bot tab and add a bot user to your application.

   > Take note of the `TOKEN` on the Bot tab page. You will need it in step 3 of the next section.
   > Keep your token and any file containing it **private**. If it ever leaks or you suspect it may have leaked, simply `regenerate` a new token to invalidate your compromised token.
4. While in the Bot tab, scroll down to the Privileged Gateway Intents section and enable the toggles for both `Presence Intent` and `Server Members Intent`. More information on Gateway Intents can be found here:

   - [Gateway Update FAQ](https://support-dev.discord.com/hc/en-us/articles/360056426994)
   - [Privileged Intents](https://discord.com/developers/docs/topics/gateway#privileged-intents)

5. Lastly, invite the bot to your server using the following link template: [https://discord.com/oauth2/authorize?scope=bot&client_id=APPLICATION_ID_HERE](https://discord.com/oauth2/authorize?scope=bot&client_id=APPLICATION_ID_HERE)

## Cloning
###### Firstly clone the repo , you can download zip or use git(preferred)
- Replit [ Recommended ]
  - You actually dont need to do anything
