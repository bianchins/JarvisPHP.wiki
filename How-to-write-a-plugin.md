#How to write a plugin#

* Create a folder called `Yourplugin_plugin` under `plugins` folder. 
* Under the `Yourplugin_plugin` folder, create a file called `Yourplugin_plugin.php` with the content
```php
class Echo_plugin implements JarvisPluginInterface{
    /**
     * Priority of plugin
     * @var int  
     */
    var $priority = 3;
    
    /**
     * the behaviour of plugin
     * @param string $command
     */
    function answer($command) {
        if(JarvisSession::get('echo_not_first_passage')) {
            JarvisTTS::speak($command);
        } else {
            JarvisSession::set('echo_not_first_passage',true);
            JarvisPHP::getLogger()->debug('Answering to command: "'.$command.'"');
            JarvisTTS::speak(JarvisLanguage::translate('let_s_play',get_called_class()));
        }
    }
    
    /**
     * Get plugin's priority
     * @return int
     */
    function getPriority() {
        return $this->priority;
    }
    
    /**
     * Is it the right plugin for the command?
     * @param string $command
     * @return boolean
     */
    function isLikely($command) {
        return preg_match('/pattern matching regular expression/', $command);
    }
    
    /**
     * Does the plugin need a session?
     * @return boolean
     */
    function hasSession() {
        return false; //or return true
    }
}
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