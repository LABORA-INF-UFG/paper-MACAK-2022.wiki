### **Description**

Non-3GPP access Wi-Fi use case aims to demonstrate the untrusted non3GPP-access to the my5G-core using a Wi-Fi network as illustrated by the following image.

![General architecture](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/main/sample/my5g_wifi_config/figs/general-architecture.png)

### **Recommended environment**

Non-3GPP access Wi-Fi use case has been tested against the following environment:

- Software:
    - OS Ubuntu 18.04.
    - kernel version 5.0.0-23-generic.
    - [my5G-core v3.0.4](https://github.com/my5G/my5G-core).
    - [non3GPP-access v0.0.1](https://github.com/my5G/my5G-non3GPP-access).
    - [gtp5g v0.2.0](https://github.com/PrinzOwO/gtp5g).
    
The listed kernel version is required for the UPF element.

- Minimum Hardware:
    - CPU: Intel i5 processor.
    - RAM: 4GB.
    - Hard drive: 30GB.
    - NIC: Any 1Gpbs [nl80211](https://wireless.wiki.kernel.org/en/developers/Documentation/nl80211) compatible wireless device, which supports the AP operating mode.

- Recommended Hardware:
    - CPU: Intel i7 processor.
    - RAM: 8GB.
    - Hard drive: 160GB.
    - NIC: NIC: Any 10Gbps [nl80211](https://wireless.wiki.kernel.org/en/developers/Documentation/nl80211) compatible wireless device, which supports the AP operating mode

### **Convention**

[non-3GPP-access](https://github.com/my5G/my5G-non3GPP-access) uses User Equipment (UE) NAS signaling. Therefore, we'll use UE instead of non-3GPP-access. 

### **Prerequisite**

This guide assumes that you will run all 5GC elements on a single machine and that [my5G-core](https://github.com/my5G/my5G-core) and [UE](https://github.com/my5G/my5G-non3GPP-access) are already installed in **~/my5G-core** and **~/my5G-core/src/ue**, respectivaly. For installation procedure, please reference to [documentation](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/wiki/Installation-from-source).

### Architecture
This experiment aims to demonstrate a non-3GPP access based on N3IWF (Non-3GPP Interworking Function) with integrated a IEEE 802.11 network implemented by mac80211_hwsim and using dnsmasq, hostapd and wpa\_supplicant tools. We also use an open-source implementation of the SBA-based 5G core software and an open-source implementation to provide untrusted non-3GPP access to 5G core network. Y1 interface is the connection between User Equipment (non3GPP-access) and Access Point (AP), and Y2 establishes connection between AP and N3IWF. The network architecture is shown in figure below. 

![Proposal](https://github.com/LABORA-INF-UFG/paper-MCAK-2021/blob/6b6cee9887616a51fc8db286c95a3140573a0de4/sample/my5g_wifi_config/figs/architecture-use-case-non-3GPP-acces.png)


### Network addressing scheme

To facilitate the identification of the components, IP addressing, bridge or network interface used and the namespace, we summarized this information in the following table.

<table align=center>
    <thead>
        <tr>
            <th>Component</th>
            <th>IPv4/Netmask</th>
            <th>Bridge/Interface</th>
            <th>Namespace</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align=center rowspan=2>AMF</td>
            <td align=center rowspan=1>10.1.1.2/24</td>
            <td align=center>br-5gc</td>
            <td align=center rowspan=2>default</td>
        </tr>
        <tr>
            <td align=center>172.16.0.1/24</td>
            <td align=center>br-n2</td>   
        </tr>
           <tr>
            <td align=center rowspan=2>SMF</td>
            <td align=center rowspan=1>10.1.1.3/24</td>
            <td align=center>br-5gc</td>
            <td align=center rowspan=2>default</td>
        </tr>
        <tr>
            <td align=center>10.200.200.1/24</td>
            <td align=center>veth0</td>
        </tr>
        <tr>
            <td align=center rowspan=1>AUSF</td>
            <td align=center rowspan=1>10.1.1.4/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>NSSF</td>
            <td align=center rowspan=1>10.1.1.5/24</td>
            <td align=center rowspan=1>br-5gc</td>
           <td align=center >default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>PCF</td>
            <td align=center rowspan=1>10.1.1.6/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>UDM</td>
            <td align=center rowspan=1>10.1.1.7/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>UDR</td>
            <td align=center rowspan=1>10.1.1.8/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>UDSF</td>
            <td align=center rowspan=1>10.1.1.9/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=1>NFR</td>
            <td align=center rowspan=1>10.1.1.10/24</td>
            <td align=center rowspan=1>br-5gc</td>
            <td align=center>default</td>
        </tr>
        <tr>
            <td align=center rowspan=4>UPF</td>
            <td align=center rowspan=1>10.200.200.101/24</td>
            <td align=center>veth1</td>
            <td align=center rowspan=4>UPFns</td>
        </tr>
        <tr>
            <td align=center>10.200.200.102/24</td>
            <td align=center>veth1</td>
        </tr>
        <tr>
            <td align=center>60.60.0.101/24</td>
            <td align=center>lo</td>
        </tr>
        <tr>
            <td align=center>10.1.2.2/24</td>
            <td align=center>veth5</td>
        </tr>
        <tr>
            <td align=center rowspan=3>N3IWF</td>
            <td align=center rowspan=1>172.16.0.2/24</td>
            <td align=center>br-n2</td>
            <td align=center rowspan=3>default</td>
        </tr>
        <tr>
            <td align=center>192.168.127.1/24</td>
            <td align=center>veth2</td>
        </tr>
        <tr>
            <td align=center>10.200.200.2/24</td>
            <td align=center>veth0</td>
        </tr>
        <tr>
            <td align=center rowspan=2>Access Point</td>
            <td align=center rowspan=1>192.168.1.10/24</td>
            <td align=center>wlan0</td>
            <td align=center rowspan=2>APns</td>
        </tr>
        <tr>
            <td align=center>192.168.127.2/24</td>
            <td align=center>veth3</td>
        </tr>
        <tr>
            <td align=center rowspan=3>UE</td>
            <td align=center rowspan=1>60.60.0.1/24</td>
            <td align=center>lo</td>
            <td align=center rowspan=1>default</td>
        </tr>
        <tr>
            <td align=center>192.168.1.1/24</td>
            <td align=center>wlan1</td>
            <td align=center rowspan=2>UEns</td>
        </tr>
        <tr>
            <td align=center>10.0.0.X/24</td>
            <td align=center>ipsec0</td>
        </tr>
 	<tr>
            <td align=center rowspan=1>Data Network</td>
            <td align=center rowspan=1>10.1.2.1/24</td>
            <td align=center>veth4</td>
            <td align=center rowspan=1>default</td>
        </tr>
    </tbody>
</table>