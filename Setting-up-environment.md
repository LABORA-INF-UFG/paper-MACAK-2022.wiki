### Y1 Interface - Conection between UE and AP

On your host, install the necessary packages:

```bash
sudo apt-get update && sudo apt-get install dnsmasq hostapd wget -y
```

To create wlan0 and wlan1 wireless cards with mac80211_hwsim:

```bash
sudo modprobe mac80211_hwsim radios=2
```
The argument radios=2 defines how many virtual interfaces will be created and 
defaults to two devices. After successfully loading the kernel module, wlan0 and wlan1 
are showing up, as shown in figure below (execute iwconfig). 
The third interface that pops up is hwsim0 that is a virtual interface for 
debugging purposes, where you could listen to all radio frames on all channels. 
We won’t need it for this guide.

![iwconfig](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/iwconfig.png)

We are going to create network namespaces: i) **APns** for interface wlan0 and ii) **UEns** for  interface wlan1.

To create a network namespace for UEns and APns:

```bash
sudo ip netns add APns
sudo ip netns add UEns
``` 

In other terminal, type:
```bash
# Run this in a separate shell.
sudo ip netns exec APns bash
echo $BASHPID
```
The resulted expected is like below. 
In this tutorial, the bash pid is 3065 (in your case, it will be another number)

![bash pid](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/bashpid.png)

In this scenario, phy0 corresponds a wlan0 and phy1 to wlan1. At the first terminal, type:

```bash
# Run this command with your bash pid instead of 3065
sudo iw phy phy0 set netns 3065 # you must have to change the bash pid (APns)
```


In other terminal, type:
```bash
# Run this in a separate shell.
sudo ip netns exec UEns bash
echo $BASHPID
```

At the first terminal, type:

```bash
# Run this command with your bash pid instead of 3065
sudo iw phy phy1 set netns 3065 # you must have to change the bash pid (UEns)
```

At this point, wlan0 interface is in APns namespace and wlan1 at UEns namespace. Note in the figure that wlan0 is isolated.

![second terminal](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/second-terminal.png)

Apply the settings for wlan0:

```bash
sudo ip netns exec APns ip addr add 192.168.1.10/24 dev wlan0
```

To create the dnsmasq.conf file:
```bash
sudo killall dnsmasq
sudo touch ~/dnsmasq.conf && sudo chmod 666 ~/dnsmasq.conf
echo -e "interface=wlan0\ndhcp-range=192.168.1.2,192.168.1.254,255.255.255.0,12h\nserver=8.8.8.8\nlog-queries\nlog-dhcp\nlisten-address=127.0.0.1\ndhcp-host=02:00:00:00:01:00,192.168.1.1" > ~/dnsmasq.conf

```
<br>

Initializing dnsmasq.conf:

```bash
sudo ip netns exec APns dnsmasq -C ~/dnsmasq.conf -D
```

To create the hostapd.conf file:

```bash
sudo touch ~/hostapd.conf && sudo chmod 666 ~/hostapd.conf
echo -e "interface=wlan0\ndriver=nl80211\nssid=my5gcore\nchannel=0\nhw_mode=b\nwpa=3\nwpa_key_mgmt=WPA-PSK\nwpa_pairwise=TKIP CCMP\nwpa_passphrase=my5gcore\nauth_algs=3\nbeacon_int=100" > ~/hostapd.conf
```
<br>

Initializing hostapd.conf to wlan0. At the end of this process, wlan0 will become an access point:

```bash
sudo ip netns exec APns hostapd ~/hostapd.conf -B
```
The expected result is like below:

![hostapd background](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/hostapd-background.png)

To create the wpa_supplicant.conf file:

```bash
  sudo touch ~/wpa_supplicant.conf && sudo chmod 666 ~/wpa_supplicant.conf
  echo -e 'network={\nssid="my5gcore"\nkey_mgmt=WPA-PSK\npsk="my5gcore"\n}' > ~/wpa_supplicant.conf
```
<br>

Apply the settings for wlan1:

```bash
sudo killall wpa_supplicant
sudo ip netns exec UEns wpa_supplicant -i wlan1 -c ~/wpa_supplicant.conf -B 
sudo ip netns exec UEns dhclient wlan1
```

To remove the default route from UE:

```bash
sudo ip netns exec UEns route del -net 0.0.0.0 gw 192.168.1.10 netmask 0.0.0.0 dev wlan1
```
#### Check connection between UE and AP

At this point, the virtual interface wlan1 (ip address 192.168.1.1/24) is connected to wlan0 (ip address 192.168.1.10/24) which acts as a Wi-Fi access point. 

```bash
sudo ip netns exec UEns iwconfig
```

If success, the output of the command above will be like
below:

![success y1 interface](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/success-interface-y1.png)

You can also check the IP address configuration of wlan1 interface.

```bash
sudo ip netns exec UEns ip addr show wlan1
```

The ip add address of the wlan1 interface must be 192.168.1.1/24.

![ip address wlan1](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/ip-address-wlan1.png)

### Y2 Interface - Conection between AP and N3IWF

Virtual ethernet is the connection between AP and N3IWF. The ip addressing for the logical interface Y2 and the virtual interfaces are shown in the figure below:

![y2 interface](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/interface-y2.png)

#### Setting-up environment

```bash
# Enable forwarding, stop ufw, install module gtp5g and add rule on iptables 
cd ~/my5G-core/src/ue/
sudo ./sample/my5g_wifi_config/utils/fix_core.sh
 
# Backup of the config folder
cd ~/my5G-core
mv -f config config.orig

# Using my5g_wifi_config folder for configuration
cp -R src/ue/sample/my5g_wifi_config/ config

# Backup of upf config
mv -f src/upf/build/config/upfcfg.yaml src/upf/build/config/upfcfg.yaml.orig

# New configuration for upf
cp src/upf/config/upfcfg.sample1.yaml src/upf/build/config/upfcfg.yaml

# set UE http bind address 
sudo sed -i 's/HttpIPv4Address: .*/HttpIPv4Address: 192.168.1.1/' config/uecfg.conf

# Remove database due to previews tests
mongo free5gc --eval "db.dropDatabase()"

# Run webconsole
go build -o bin/webconsole -x webconsole/server.go
./bin/webconsole &

# Add the UE that will be used in the test
~/my5G-core/src/ue/sample/my5g_wifi_config/utils/add_test_ue.sh
```

#### Setting namespaces, bridges, interfaces and routes 
```bash

# Setup network interfaces and namespaces
cd ~/my5G-core/src/ue/sample/my5g_wifi_config/utils/
./env_manager.sh up $(ip route | grep default | cut -d' ' -f5)
```

#### Starting monitoring tools

```bash
# Wireshark for global namespace
wireshark -kni any --display-filter "isakmp or nas-5gs or ngap or pfcp or gtp or esp or gre" &
```

#### Starting UPF
```bash
# Use a new terminal so we can easily see the logs
cd ~/my5G-core/sample/sample1/utils
./run_upf.sh 
```
#### Running the other NFs in my5G-core network
Run the components of core in this order: **NFR**->**AMF**->**SMF**->**UDR**->**PCF**->**UDM**->**NSSF**->**AUSF**->**N3IWF**.

For example, to run NRF:
```bash
cd ~/my5G-core
./bin/nrf &
```
Repeat the process to AMF, SMF, UDR, PCF, UDM, NSSF and AUSF. 

Finally, to run N3IWF:
```bash
cd ~/my5G-core
sudo ./bin/n3iwf 
```

#### Starting UE
```bash
# Use a new terminal or split
cd ~/my5G-core/

# Starting UE
sudo ip netns exec UEns ./bin/ue
```

#### Triggering initial registration procedure
```bash
# New ike_bind_addr 
sed -i 's/ike_bind_addr=.*/ike_bind_addr=${ike_bind_addr:-"192.168.1.1"}/' ~/my5G-core/src/ue/trigger_initial_registration.sh 

# Starting the initial registration procedure
sudo ip netns exec UEns ~/my5G-core/src/ue/trigger_initial_registration.sh --ue_addr 192.168.1.1 --ue_port 10000 --scheme http
```