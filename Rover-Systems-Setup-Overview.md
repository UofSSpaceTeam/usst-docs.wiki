# Network setup
## Testing Raspberry pi - 10.0.0.1

### Wifi connection to internet
List wifi conections with sudo iwlist wlan0 scan | less
Set connection profile in this file - /etc/wpa_supplicant/wpa_supplicant.conf
Add this to the file to connect to wifi
network={
   ssid="YOUR_SSID"
   psk="YOUR_PASSWORD"
}
For uofs-secure or other wpa-enterprise networks, use this
network={
  ssid="YOUR_SSID"
  scan_ssid=1
  key_mgmt=WPA-EAP
  identity="YOUR_USERNAME"
  password=hash:YOUR_HASH
  eap=PEAP
  phase1="peaplabel=0"
  phase2="auth=MSCHAPV2"
}
Generate the hash with echo -n YOUR_PASSWORD | iconv -t utf16le | openssl md4
At this point, assuming a ethernet connection is also present, the second default route will prevent you from accessing the internet

