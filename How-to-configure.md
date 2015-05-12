To configure JarvisPHP, simply edit `config/Jarvis.php` file:
```php
//Set locale
define('_LANGUAGE','en');
```
this is the setting for translations. Remember that this setting must be the suffix of the translation's files. The core translation's file are placed in `language` folder. The translation's file of the plugins are placed in `plugins/name_of_plugin/language` folder. If `_LANGUAGE` is 'en', the system load `language/JarvisPHP_en.php` and so on.
```php
//Select TTS class
define('_JARVIS_TTS', 'Espeak_tts');
```
this is the setting for choosing the TTS plugin. Must be the name of the php class (and of course, the file's name) placed in `speakers` folder. The TTS plugin's name must be `name_tts.php`, for example `espeak_tts.php` or `google_tts.php`
```php
//Define system's name
define('_SYSTEM_NAME','JarvisPhp');
```
This constant is used by plugins, for example `Info_plugin` answer to the first command with 'My name is `_SYSTEM_NAME`'.