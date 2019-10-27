We get given a link to a website, that shows us a login portal.

image

Looking at the hint we see a message left by Tom - "Woops! I haven't properly implemented password security yet, but you should be able to login with that secret cookie".

If we inspect our cookies using the Chrome (other browsers are available), we can see that there is a cookie called `data` with the value `aXNzaWduZWRpbj1ubztpc2FkbWluPW5v`. The characters used are the same characters used in Base64 encoding, so we run that through a [translator](https://gchq.github.io/CyberChef/) to get `issignedin=no;isadmin=no`.

Cool! Let's try changing both of those `no` values to `yes`, and then re-encoding that result in Base64 to get `aXNzaWduZWRpbj15ZXM7aXNhZG1pbj15ZXM=`.

Once we set the `data` cookie to that value, we get this back:

image

Calling this number leaves us with a recording - listening to it all the way through leaves us with a number of words.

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