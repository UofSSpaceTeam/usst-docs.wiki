This page should cover all of the configuration of the varous computers involved in the rover system, and provide enough information to set up any of them from scratch.

## Network
The network uses addresses in the range 10.0.0.0/24.  
First Raspberry pi - 10.0.0.6  
Second Raspberry pi - 10.0.0.5  
DHCP Range - 10.0.0.100-199  
Default Gateway - First Raspberry pi - 10.0.0.6  

# First Raspberry pi setup
This pi acts as an internet router, granting devices on the network access to the university WiFi. It also provides DHCP, and the front camera feed. Currently running newest version of Raspbian Lite (Stretch, 4.14, April 2019)
### Network setup
Add this to `/etc/dhcpcd.conf`
```
interface eth0
static ip_address=10.0.0.6/24
static routers=10.0.0.6
static domain_name_servers=8.8.8.8
nogateway
```
### Wifi connection to internet
List wifi conections with `sudo iwlist wlan0 scan | less`  
Add the connection profile in this file - `/etc/wpa_supplicant/wpa_supplicant.conf`
```
network={
    ssid="YOUR_SSID"
    psk="YOUR_PASSWORD"
}
```
For uofs-secure or other wpa-enterprise networks, use this
```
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
```
Generate the hash with `echo -n YOUR_PASSWORD | iconv -t utf16le | openssl md4` This means that your password isn't stored in plaintext, but md4 isn't a very good hash, so it's not that secure.

### Router Setup
This allows the the raspberry pi to connect to an external wifi network, and run as a router, supplying internet and dhcp addresses to the network connected to the ethernet port. It does not host a wifi network, that is handled by the second pi.

Enable ip forwarding - In `/etc/sysctl.conf`, uncoment the line containing `net.ipv4.ip_forward=1`  Force the setting to take effect immediately with `sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"`

Run these commands to set up NAT, allowing multiple devices on the network to connect to the internet as a single device.
```
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE  
sudo iptables -A FORWARD -i wlan0 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT  
sudo iptables -A FORWARD -i eth0 -o wlan0 -j ACCEPT
```
Use this command to save the current iptables rules - `sudo sh -c "iptables-save > /etc/iptables.rules"` and add this line to `/etc/rc.local` to load them on startup - `iptables-restore < /etc/iptables.rules`

### DHCP Server
Install required package with `sudo apt install isc-dhcp-server`  
Add section to `/etc/dhcp/dhcpd.conf`
```
subnet 10.0.0.0 netmask 255.255.255.0 {
   range 10.0.0.100 10.0.0.199;
   option routers 10.0.0.6;
   option broadcast-address 10.0.0.255;
   option domain-name-servers 8.8.8.8;
}
```
In `/etc/default/isc-dhcp-server`, replace `INTERFACESv4=""` with `INTERFACESv4="eth0"`  
DHCP leases can be viewed in this file - `/var/lib/dhcp/dhcpd.leases`

### Camera Feed
...
# Second Raspberry Pi Setup
This hosts a WiFi hotspot, as well as the rear camera feed.  Currently running newest version of Raspbian Lite (Stretch, 4.14, April 2019)

### Wifi access point
Install the required packages - `sudo apt-get install hostapd bridge-utils`

Enable ip forwarding - In `/etc/sysctl.conf`, uncoment the line containing `net.ipv4.ip_forward=1`  Force the setting to take effect immediately with `sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"`

Create a file named `/etc/hostapd/hostapd.conf` with the following contents
```
interface=wlan0
bridge=br0
hw_mode=g
channel=7
wmm_enabled=0
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
ssid=YOUR_SSID
wpa_passphrase=YOUR_PASSWORD
```
Currently using SSID of `RoverLAN` with password `roverpassword`

Now edit `/etc/default/hostapd`. Replace `#DAEMON_CONF=””` with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`
Run the following commands to launch hostapd
```
sudo update-rc.d hostapd enable
sudo systemctl unmask hostapd.service
sudo service hostapd start
```
Configure the network bridge. In `/etc/dhcpcd.conf` add a section containing the following:
```
denyinterfaces eth0 wlan0
interface br0
    static ip_address=10.0.0.5/24
    static routers=10.0.0.6
    static domain_name_servers=8.8.8.8
```
And in `/etc/network/interfaces`, add
```
iface eth0 inet manual
iface eth0 inet6 manual
iface wlan0 inet manual
iface wlan0 inet6 manual
auto br0
iface br0 inet manual
    bridge_ports eth0 wlan0
```
And reboot the board
### Camera Feed
Setup is same as front camera.