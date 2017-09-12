-p the main Appium port

-U the device id

-bp the Appium bootstrap port

start a session as :

C:\Users\abcdefg>appium -a 127.0.0.1 -p 8888 -cp 3456 -bp 4567

[Appium] Welcome to Appium v1.6.3

[Appium] Non-default server args:

[Appium]   address: '127.0.0.1'

[Appium]   port: 8888

[Appium]   callbackPort: 3456

[Appium]   bootstrapPort: 4567

[Appium] Appium REST http interface listener started on 127.0.0.1:8888


use appium url as 127.0.0.1:8888/wd/hub

Start another server session as : appium -a 127.0.0.1 -p 8090 -cp 4567 -bp 5678

use appium url as 127.0.0.1:8090/wd/hub