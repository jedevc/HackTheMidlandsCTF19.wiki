We get given a link to a website, that shows us a login portal.

![Login Screen](https://github.com/jedevc/HackTheMidlandsCTF19/raw/master/challenges/1-login-portal/solve/login.png)

Looking at the hint we see a message left by Tom - "Woops! I haven't properly implemented password security yet, but you should be able to login with that secret cookie".

If we inspect our cookies using the Chrome (other browsers are available), we can see that there is a cookie called `data` with the value `aXNzaWduZWRpbj1ubztpc2FkbWluPW5v`. The characters used are the same characters used in Base64 encoding, so we run that through a [translator](https://gchq.github.io/CyberChef/) to get `issignedin=no;isadmin=no`.

Cool! Let's try changing both of those `no` values to `yes`, and then re-encoding that result in Base64 to get `aXNzaWduZWRpbj15ZXM7aXNhZG1pbj15ZXM=`.

Once we set the `data` cookie to that value, we get this back:

![Call Screen](https://github.com/jedevc/HackTheMidlandsCTF19/raw/master/challenges/1-login-portal/solve/call.png)

Calling this number leaves us with a recording (listen [here](https://github.com/jedevc/HackTheMidlandsCTF19/raw/master/challenges/1-login-portal/static/voice-service.mp3)). When we listen to it all the way through we get a number of words.

- Hotel
- Tango
- Mike
- Sierra
- Phone
- Echo
- Echo
- Karat
- Thallium
- Osteoporosis
- Mnemonic
- Eurovision

Taking the first letter of each word, gives us the flag, `HTM{SPEEKTOME}`.

*Note*: during the CTF, for some reason the above flag wasn't accepted and only took `HTMSPEEKTOME`... my bad.