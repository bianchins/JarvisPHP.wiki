JarvisPHP comes with a good feature: a **Telegram Bot**. 
It means that you can interact with **YOUR** JarvisPHP throught a Telegram chat session.

###How to use JarvisPHP TelegramBot###
You should:
- set the right jarvisPhp Url in `TelegramBot/JarvisPHPTelegramBot.php`, in line:
```php
define('_JARVISPHP_URL','http://localhost:8000/answer');
```
- Create a Bot in Telegram, please refer to [the official guide](https://core.telegram.org/bots)
- Obtain a Bot Token from the @BotFather
- Set the Bot Token in a file called `api-key.json` with this structure:
```JSON
{"bot_token" : "<Your-Bot-Token>"}
```
- Add your ID in `allowedClientIdList.json` (yes, your bot will be private, only allowed from these ID!)
And finally, from the root of JarvisPHP project folder, execute:
```Shell
php JarvisPHPBot.php
```
###How to collect Telegram Ids###
Ok, we just saw that you must add one or more ids to `allowedClientIdList.json`.  
But, How can you collect Telegram Ids? The answer is simple: when you chat with JarvisPHP Telegram Bot, you can initially only execute `/register` command. This command registers your chat id and stores it in `TelegramBot/registerIdLog.log`.