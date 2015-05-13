#How to use JarvisPHP static functions#

If you want to write your own plugin, you can use a set of prebuilt functions that helps you to develop the plugin and to interact with JarvisPHP system.

###Session functions###
```php
JarvisSession::set($name, $value)
```
This function sets a variable (called `$name`) with the value `$value` in Jarvis session.
```php
JarvisSession::get($name)
```
This function gets the value of a variable (called `$name`) stored in Jarvis session.
###Text to speech functions###
```php
JarvisTTS::speak($sentence);
```
This function simply use the TTS plugin you choosen in configuration file, making the system speaking the string `$sentence`.