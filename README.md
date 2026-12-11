# netmon-lite
Minimalistic version of netmon that sends email alerts on new network devices in the ARP table.  
Simple way of keeping track of new devices being connected to your network.

Workaround for access interfaces where Dot1x is not possible.

# Supported
- OPNSense API
- Cisco SNMP

# Getting started
### Prerequisites:
- [OPNSense API documentation](https://docs.opnsense.org/development/how-tos/api.html)
- [Configure Cisco SNMP](https://www.cisco.com/c/en/us/support/docs/ip/simple-network-management-protocol-snmp/7282-12.html)
### Configuration:
Create a new file named 'config.yaml', example can be found below. Configure your alert and the arp integration needed for your infrastructure. If needed you can configure multiple alerts and arp integrations to fetch from different devices or systems.
````
alert:
  gmail:
    smtp: smtp.gmail.com
    port: 587
    from:
      usr: "yoursender@gmail.com"
      pwd: "password"
    to: ["receiver@domain.com"]
arp:
  opnsense:
    ip: 192.168.1.1
    api: ""
    secret: ""
  cisco:
    ip: 192.168.1.1
    port: 161
    snmp: public
    oid: ".1.3.6.1.2.1.3.1.1.2"
    stop_oid: ".1.3.6.1.2.1.3.1.1.3"
````

# Features in other ver.
- Path lookup from ARP to access interface (New device x at Gi1/0/10, sw-hq01, Headquarter - Floor 1)
- Port-scan for identification and exposed services
- Information from asset management
- MAC OUI lookup, local DB and API only when necessary first time
- Ability to shutdown access interface on new devices
- Adding device as preparation to avoid alerts on trusted devices
- Custom messages to email, SMS, API, MQTT, MS Teams, etc.
- Other integrations...
