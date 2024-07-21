## Abstract

This article describes steps to setup vmxethproxy on Raspberry Pi that connects to M-200i.

What you can get
- Control M-200i from mobile devices such as Android and iPhone.
  - Currently the channel faders, the send faders, and mute for each channel can be controlled.

```mermaid
graph LR;
	mixer[M-200i]
	vmxethproxy["`vmxethproxy
	(this program)`"]
	iPhone
	Android
	other["and other devices..."]
	mixer <-->|MIDI| vmxethproxy
	vmxethproxy <-->|"http+ws"| iPhone
	vmxethproxy <-->|"http+ws"| Android
	vmxethproxy <-->|"http+ws"| other
```

## Requirements

- You have a Raspberry Pi device connected to M-200i through MIDI (or USB-MIDI).
- You need to have a secure LAN. Anyone on the network can control all the features of M-200i.
- The mobile devices are connected on the same network.

## Steps
### Installing dependencies

```sh
sudo apt install cmake libboost-dev libportmidi-dev libportmidi0
```

### Check-out the source code

```sh
git clone https://github.com/norihiro/vmxethproxy.git
cd vmxethproxy
git submodule init libwebsockets
git submodule update
```

### Building

```sh
cmake -S . -B build -D LWS_WITH_SSL=OFF
cmake --build build
```

### HTTP Origin

```sh
mkdir mount-origin
cd mount-origin
git clone https://github.com/norihiro/vmxethproxy-mobile-client.git mobile
cd -
```

### Configuration

Check the MIDI device name.
```sh
amidi -l
```

```sh
cat > config-rpi.json << EOF
{
	"instances": [
		{
			"id": "host-midi",
			"settings": {
				"name": "the name found above"
			}
		},
		{
			"id": "ws",
			"settings": {
				"port": 7681,
				"http_origin": "mount-origin/"
			}
		}
	]
}
EOF
```

### Run

```sh
./build/vmxethproxy -c config-rpi.json
```

### Open the page with a browser

Open a URL `http://192.0.2.4:7681/mobile/`.
(You need to adjust your IP address.)

Note: It might be better to set static IP address.

## Appendix

### Per-bus control page

If you want to have per-bus page, run these commands.
```sh
cd mount-origin/mobile
for ((i=1; i<=8; i++)); do
	awk '!/option id=.bus_select_/ || /Aux '"$i"'/' < index.html > aux$i.html
done
for ((i=1; i<=4; i++)); do
	awk '!/option id=.bus_select_/ || /Mtx '"$i"'/' < index.html > mtx$i.html
done
awk '!/option id=.bus_select_/ || /Main/' < index.html > main.html
```

Then, you can access a URL such as `http://192.0.2.4:7681/mobile/aux1.html` for the per-bus control page.

### Read-only root filesystem

Once all the configuration was done,
to avoid data corruption by an unclean shutdown while saving a file,
I recommend to set the root filesystem as read-only.

```sh
sudo raspi-config nonint enable_overlayfs
sudo shutdown -r now
```
