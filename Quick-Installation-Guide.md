## Step 1: Download & Extract Files
Download the latest stable version from [LINK] and extract the content of the downloaded archive to a directory of your choice. Make sure that this output directory contains a file named ``settings.json`` (if not, create such a file) as well as the executable file ``skotstein.app.ledserver.exe`` (both files must be in the same directory).

## Step 2: Customize Settings
``settings.json`` contains the individual settings like network parameters which are loaded and applied when the server application starts. Open the file ``settings.json`` to modify these individual settings. The following parameters marked with ``[square brackets]`` must be modified in order to run the sever application:

```
{
	"wifiSsid":"[SSID]",
	"wifiPwd":"[PASSWORD]",
	"targetUrl":"http://[IP]:[PORT]/backbone/v1/trunk",
	"client_timeout":1000,
	"server_port":[PORT],
	"multithreaded":false,
	"path_firmware":"[PATH_FIRMWARE]",
	"path_controller":"[PATH_CONTROLLER]",
	"path_group":"[PATH_GROUP]",

	"oauth":[AUTH],
	"client_path":"[PATH_CLIENT]",
	"refresh_token_path":"[PATH_REFRESH_TOKEN]",
	"user_path":"[PATH_USER]"	
}
```
### Step 2a: WiFi SSID & Password Settings
First of all, we modify the WiFi network settings: Each LED controller (e.g. an ``ESP8266`` controlling multiple ``WS2812b LEDs``) communicates via WiFi with the server application. Therefore, the WiFi credentials must be embedded into the firmware file such that this controller could access the network. Instead of inserting the WiFi credentials directly into the firmware files, the credentials are globally stored within this ``settings.json`` file and will be automatically injected into the firmware along with other controller dependent values, if a firmware file for a specific controller is requested. This makes it easier to update the WiFi credentials centrally, instead of replacing the credentials in every single firmware file.

To specify WiFi credentials, the following fields have to be modified: Replace ``[SSID]`` with the
SSID of the WiFi network, e.g. ``"wifiSsid":"MyWiFiNetwork123"``. Furthermore, replace ``[PASSWORD]`` with the password of the specified WiFi network, e.g. ``"wifiPwd":"MySecretPassword"``.

### Step 2b: IP Address & Port Settings
The communication between the LED controllers and the server application is handled via HTTP. ``"targetUrl"`` specifies the server-side HTTP endpoint the LED controllers can communicate to. Replace ``[IP]`` with the IP address or hostname of your system running the server application (i.e. this host system) and replace ``[PORT]`` with the TCP port the server application will listen on, e.g. ``"targetUrl":"http://192.168.0.10:4000/backbone/v1/trunk"``. Don't forget to modify ``"server_port"`` as well and specify **the same** port as in ``"targetUrl"``, e.g. ``"server_port":4000``.

**Note:** In the current implementation, the server application handles both, the communication interface of the REST API as well as the interface for communicating with LED controllers, over the same TCP port and HTTP interface respectively.

### Step 2c: Security Settings
The RESTful Color LED server application implements the OAuth 2.0 standard. This means that all REST API endpoints and the underlying resources can be protected such that access is only permitted to authorized clients. If you wish to enable OAuth 2.0 for all REST API endpoints provided by the server application, then replace ``[AUTH]`` with ``true``, else with ``false``. 

**Note:** Since the server application supports only HTTP instead of HTTPS so far, it is not recommended to use the application in a productive environment. The use of OAuth 2.0 in combination with HTTP is disputable and not recommended. The option to enable OAuth 2.0 merely serves as a proof of concept in order to show that the offered REST interface and, therefore, controlling LEDs can be limited to a privileged group of users/clients. 

### Step 2d: File Store Settings
The server application stores resources such as controller settings, LEDs groups, etc. as files on the disk of the hosting system. Therefore, different directories for storing firmware files, controller settings and LED groups must be provided. Replace ``[PATH_FIRMWARE]`` with the path pointing to the directory where the firmware files will be stored, e.g. ``"path_firmware":"C:\\data\\firmware\\"``. Do the same for ``[PATH_CONTROLLER]`` and ``[PATH_GROUP]``, but make sure to use different directories for each entity. If you have enabled OAuth 2.0 in **Step 2c**, directories for storing clients, user and refresh tokens must be specified (see ``[PATH_CLIENT]``, ``[PATH_REFRESH_TOKEN]`` and ``[PATH_USER]``).

## Step 3: Create Directories for Storing Resources (OPTIONAL)
Finally, the directories specified in **Step 2d** _can_ be created manually. Make sure that each created directory contains a file named ``ID.config`` having the content ``0`` (``ID.config`` serves as a persistent counter and contains the identifier of the next resource which will be created and stored within the directory, i.e. ``0`` is the identifier of the first resource. The identifier stored in ``ID.config`` is incremented automatically with every new resource). Except of ``ID.config`` the created directories must be empty. The server application will check at startup if the specified directories exists, otherwise it will create all missing directories and ID.config files automatically. Thus, Step 3 is optional.

## Step 4: Start Application
After you have completed all individual settings, you can start the application by executing ``skotstein.app.ledserver.exe``. Note that the application can only be started with Administrator privileges.


 
