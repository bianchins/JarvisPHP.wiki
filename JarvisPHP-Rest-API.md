JarvisPHP has currently only one REST Api.

### POST /answer/
```
http://[jarvisphp_server_name]/[jarvisphp_folder]/index.php/answer
```
This api requires only one parameter, `command`, set as the sentence the user pronounces.

The second parameter (optional) is `tts`, used to force the tts (JarvisPhp will ignore the tts in the config file and will use the specified tts). For example, `"None_tts"`. 
I developed a Telegram Bot that "wrap" JarvisPhp and i use this parameter to force Jarvis to not use a tts (with None_tts) during a Telegram Bot session (i don't want JarvisPhp speaks something that should be written in a chat).

If there are no errors, the API return always a `200` http code and a json response object like:
```
{
 "answer":"Good morning, Sir. How may i help you?",
 "success":true,
 "choosen_plugin":"Hello_plugin"
}
```