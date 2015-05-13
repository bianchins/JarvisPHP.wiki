#How to write a TTS plugin#
It's very simple. Create a file named `Yourplugin_tts.php` inside the `speakers` folder with the content:
```php
class Yourplugin_tts {
    
    public static function speak($sentence) {
        //Everything you want: exec a TTS application
    }
    
}
```
