JarvisPHP comes with a good feature: a **Telegram Bot**. 
It means that you can interact with **YOUR** JarvisPHP throught a Telegram chat session.

###How to use JarvisPHP TelegramBot###

You should:
- set the right jarvisPhp Url in `TelegramBot/JarvisPHPTelegramBot.php`, in line:

     define('_JARVISPHP_URL','http://localhost:8000/answer');

- Create a Bot in Telegram, please refer to [the official guide](https://core.telegram.org/bots)
- Obtain a Bot Token from the @BotFather
- Set the Bot Token in a file called `api-key.json` with this structure:

     {"bot_token" : "<Your-Bot-Token>"}

- Add your ID in allowedClientIdList.json (yes, your bot will be private, only allowed from these ID!)

And finally, from the root of JarvisPHP project folder, execute:

     php JarvisPHPBot.php