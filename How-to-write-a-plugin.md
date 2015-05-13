#How to write a plugin#

1. Create a folder called `Yourplugin_plugin` under `plugins` folder. 
2. Under the `Yourplugin_plugin` folder, create a file called `Yourplugin_plugin.php` with the content
```php
//TODO
```
3. Create the translation folder called `language` under `Yourplugin_plugin` folder
4. Create one file for every languages called `Yourplugin_plugin_[language].php`, for example `Yourplugin_plugin_en.php` for english.
5. Edit it as below:
```php
$_lang['translation_index_sentence'] = 'A sentence in english';
$_lang['another_translation_index_sentence'] = 'Another sentence in english';
//and so on...
```