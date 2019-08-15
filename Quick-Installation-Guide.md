## Download & Extract Files
Download the latest stable version from [LINK] and extract the content of the downloaded archive to a directory of your choice. Make sure that this output directory contains a file named ``settings.json`` (if not, create such a file) as well as the executable file ``skotstein.app.ledserver.exe`` (both files must be in the same directory).

## Customize Settings
``settings.json`` contains the individual settings like network parameters which are loaded and applied when the server application starts. Open the file ``settings.json`` to modify these individual settings. The following parameters marked with ``[square brackets]`` must be modified in order to run the sever application:

```
{
	"wifiSsid":"[SSID]",
	"wifiPwd":"[PASSWORD]",
	"targetUrl":"http://[IP]:[PORT]/backbone/v1/trunk",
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
### WiFi SSID & Password
First of all, we modify the WiFi network settings: Each LED controller (e.g. an ``ESP8266`` controlling multiple ``WS2812b LEDs``) communicates via WiFi with the server application. Therefore, the WiFi credentials must be embedded into the firmware file such that this controller could access the network. Instead of inserting the WiFi credentials directly into the firmware files, the credentials are globally stored within this ``settings.json`` file and will be automatically injected into the firmware along with other controller dependent values, if a firmware file for a specific controller is requested. This makes it easier to update the WiFi credentials centrally, instead of replacing the credentials in every single firmware file.

To specify WiFi credentials, the following fields have to be modified: Replace ``[SSID]`` with the
SSID of the WiFi network, e.g. ``"wifiSsid":"MyWiFiNetwork123"``. Furthermore, replace ``[PASSWORD]`` with the password of the specified WiFi network, e.g. ``"wifiPwd":"MySecretPassword"``.

### IP Address & Port
The communication between the LED controllers and the server application is handled via HTTP. ``"targetUrl"`` specifies the server-side HTTP endpoint the LED controllers can communicate to. Replace ``[IP]`` with the IP address or hostname of your system running the server application (i.e. this host system) and replace ``[PORT]`` with the TCP port the server application will listen on, e.g. ``"targetUrl":"http://192.168.0.10:4000/backbone/v1/trunk"``. Don't forget to modify ``"server_port"`` as well and specify **the same** port as in ``"targetUrl"``, e.g. ``"server_port":4000``.

**Note:** In the current implementation, the server application handles both, the communication interface of the REST API as well as the interface for communicating with LED controllers, over the same TCP port and HTTP interface respectively.




 
