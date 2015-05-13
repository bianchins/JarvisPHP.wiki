#Welcome to the JarvisPHP wiki!

JarvisPhp is a REST API system written in Php that permit a direct interact with user through commands. The commands may be spoken by voice and recognized by a Speech-to-text system, for example an Android application (via [Android STT](http://developer.android.com/reference/android/speech/tts/package-summary.html)) and sent to [[JarvisPHP API|JarvisPHP-Rest-API]]. 

The scenario is simple: the owner (user) speak through a bluetooth headset connected with the smartphone, pressing the button on the headset itself. The result of the voice recognization is sent to JarvisPHP, that try to understand the command and do something. JarvisPHP was tested on a Raspberry PI, but it can be used over every *nix system.
![JarvisPHP architecture](https://cloud.githubusercontent.com/assets/4076011/7567407/248adedc-f7fd-11e4-9152-ce285c909697.png)


##Contents
- [[How to configure JarvisPHP|How-to-configure]]
- [[JarvisPHP's REST API|JarvisPHP-Rest-API]]
- [[How to write a plugin|How-to-write-a-plugin]]
  - [[How to use JarvisPHP static functions|JarvisPHP-static-functions]]
- [[How to write a TTS plugin|How-to-write-a-TTS-plugin]]
