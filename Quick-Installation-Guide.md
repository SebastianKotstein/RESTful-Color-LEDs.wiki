**Step 1:** Download the latest stable version from [LINK] and extract the content of the downloaded archive to a directory of your choice. Make sure that this output directory contains a file named ``settings.json`` (if not, create such a file) as well as the executable file ``skotstein.app.ledserver.exe``. Both files must be in the same directory.

**Step 2:** 
Open the file ``settings.json``

The downloaded archive contains a template file named ``settings.json``. Make sure that this file has been extracted and is in the same directory as ``skotstein.app.ledserver.exe`` (if not, create such a file). 


```
{
	"wifiSsid":"[SSID]",
	"wifiPwd":"[PASSWORD]",
	"targetUrl":"http://[IP]/backbone/v1/trunk",
	"client_timeout":1000,
	"server_port":[PORT],
	"multithreaded":false,
	"path_firmware":"C:\\temp\\LEDs\\firmware\\",
	"path_controller":"C:\\temp\\LEDs\\controllers\\",
	"path_group":"C:\\temp\\LEDs\\groups\\",

	"oauth":true,
	"client_path":"C:\\temp\\LEDs\\clients\\",
	"refresh_token_path":"C:\\temp\\LEDs\\refresh_tokens\\",
	"user_path":"C:\\temp\\LEDs\\users\\"	
}
```
