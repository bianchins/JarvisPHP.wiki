It's very simple. Create a file named `Yourplugin_tts.php` inside the `Speakers` folder with the content:
```php
namespace JarvisPHP\Speakers;

class Yourplugin_tts {
    
    public static function speak($sentence) {
        //Everything you want: exec a TTS application
    }
    
}
```
