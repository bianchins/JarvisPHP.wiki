#How to write a plugin#

* Create a folder called `Yourplugin_plugin` under `plugins` folder. 
* Under the `Yourplugin_plugin` folder, create a file called `Yourplugin_plugin.php` with the content
```php
//TODO
```
You can use [[JarvisPHP static functions|JarvisPHP-static-functions]] inside your plugins.
* Create the translation folder called `language` under `Yourplugin_plugin` folder
* Create one file for every languages called `Yourplugin_plugin_[language].php`, for example `Yourplugin_plugin_en.php` for english.
* Edit it as below:
```php
$_lang['translation_index_sentence'] = 'A sentence in english';
$_lang['another_translation_index_sentence'] = 'Another sentence in english';
//and so on...
```