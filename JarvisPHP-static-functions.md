If you want to write your own plugin, you can use a set of prebuilt functions that helps you to develop the plugin and to interact with JarvisPHP system.
Remember: all core classes are in `JarvisPHP\Core` namespace.

###Session functions###
```php
JarvisSession::set($name, $value)
```
This function sets a variable (called `$name`) with the value `$value` in Jarvis session.
```php
JarvisSession::get($name)
```
This function gets the value of a variable (called `$name`) stored in Jarvis session.
```php
JarvisSession::terminate()
```
This function force a Jarvis session to be terminated.
###Text to speech functions###
```php
JarvisTTS::speak($sentence);
```
This function simply use the TTS plugin you choosen in configuration file, making the system speaking the string `$sentence`.
###Logging functions###
JarvisPHP uses [Apache log4php](https://logging.apache.org/log4php/) for logging events. You can use:
```php
JarvisPHP::getLogger()->debug('Debug message');
JarvisPHP::getLogger()->info('Information message');
JarvisPHP::getLogger()->warn('Warning message');
JarvisPHP::getLogger()->error('Error message');
```