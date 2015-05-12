JarvisPHP has currently only one REST Api.

### POST /answer/
```
http://[jarvisphp_server_name]/[jarvisphp_folder]/index.php/answer
```
This api requires only one parameter, `command`, set as the sentence the user pronounces.

If there are no errors, the API return always a `200` http code.