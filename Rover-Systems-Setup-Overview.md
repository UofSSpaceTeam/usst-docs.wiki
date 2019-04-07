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

At this point, assuming a ethernet connection is also present, the second default route will prevent you from accessing the internet. To fix this, add a line with 'nogateway' to the 'interface eth0' section of /etc/dhcpcd.conf

### Pi as a router Setup
This allows the the raspberry pi to connect to an external wifi network, and run as a router, supplying internet and dhcp addresses to the network connected to the ethernet port. A second pi can act as a wifi AP, allowing devices to connect to this router through it


sudo apt-get install dnsmasq


Enable ip forwarding - In /etc/sysctl.conf, uncoment the line containing 'net.ipv4.ip_forward=1'  Force the setting to take effect immediately with sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"

sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE  
sudo iptables -A FORWARD -i wlan0 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT  
sudo iptables -A FORWARD -i eth0 -o wlan0 -j ACCEPT