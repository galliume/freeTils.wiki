# How to setup and use

## Install
* You have to fill your freebox develop id per category and per stb (all given by Free on demand) in the manifest.json :
* * `"net_wan": "required",`
* * `"net_gw": "required",`
* * `"net_lan": "required",`
* * `"fbxbus": "required,FREEBOXBUSID1,FREEBOXBUSID2",`
* * `"net_exttv": "required,FREEBOXEXTTVID1,FREEBOXEXTTVID2",`
* * `"net_localhost": "required,FREEBOXNETLOCALHOSTID1,FREEBOXNETLOCALHOSTID2"`
* install php 7/8 (I use the internal web server of php for now)
* To be able to use the QML launcher, the freebox library libfbxqml must be installed in "<rootAppFolder>/vendor/libfbxqml"
* dwl freeTils-linux
* `chmod +x freeTils`
* `./freeTils`

## Configure your stb and your computer
* Your stb **MUST** have the "developer option" activated on your stb. (in system settings)
* Your computer **MUST** be on the same network of your stb. (I am using a second usb network card)

## Usage
* First, select the folder where your QML app is by clicking on the orange area of "Selected folder"
* Then select the targeted stb in the freebox list IP
* Finally click "Deploy". Your app should be loaded on the stb and logs should start to appear in the blank area.
* You can launch your application on your computer (without stb) with the Launch button

## Android Mini4K

_* it's in the branch : mini4k, it's working but not very polished yet_

To be able to deploy on the mini 4k, many steps are mandatories :

* You need ADB (android debug bridge)
* You need to declare your service at Free and having your own preprod / prod server. You need your application to use android activity, like this :

```
adb connect YOUR_MINI_4K_IP
adb shell
pm clear fr.freebox.qmllauncher
am start -a "android.intent.action.VIEW" -d "vodservice://YOUR_APPLICATION_NAME"
```

* In your application you must add a WebSocketServer like this : 

```
property string url: ""


function handleUrl(action, url) {
    _self.url = url;
  }

WebSocketServer {
    id: _server
    port: 8282
    host: "0.0.0.0"
    listen: true
    accept: true
    onClientConnected: {
      webSocket.textMessageReceived.connect(function (message) {
        const json = JSON.parse(message);
        if (json["entry_point"]) {
          _self.url = json["deeplink"] || _self.url;
          loader.setSource(json["entry_point"]);
          instancePicker.visible = false;
        } else {
          _self.url = "";
          loader.setSource("");
          instancePicker.visible = true;
        }
      });
    }
  }
```

* Freetils will then try to connect to this websocket and then use your local main.qml to start your local app on the mini 4k without any apk or stb modifications.
* Fill your stb IP:PORT
* Start FreeTils, click "connect ADB", it connects ADB to your box if everything is fine.
* then "start on mini 4k" to launch your application on the prod / preprod side (we need the websocket server here)
* finally "deploy on mini 4k" to tell the server side websocket to load your local application.

![Screenshot from 2022-03-02 12-16-03](https://user-images.githubusercontent.com/37900220/156351633-7911562c-f40d-4eb9-9bad-66001092db72.png)

## Free Documentation
* You can find the free qml library documentation here : [Freebox Qml Library](https://dev.freebox.fr/sdk/libfbxqml/)
* You can find the free git repository here : [libfbxqml library for free's stb](https://github.com/fbx/libfbxqml)