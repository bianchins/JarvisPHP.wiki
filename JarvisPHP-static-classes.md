#How to use JarvisPHP static classes#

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