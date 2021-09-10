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