## Notes
* Items contained within DMZ
> * Web Server
> * Exchange Server
> * Firewall
> > * Palo Alto
* Why two firewalls?
> * First allows connections through to only web server and exchange server
> * Second Firewall filters anything coming into network further
* Router will be configured as firewall
* Need to explicitly define traffic allowed on network
* HTTP on Port 80
* HTTPS on Port 443

## During Assignment Notes
### rw01
* On ubuntu can use network settings to configure IP
* passwd to change password
* sudo adduser [name] for new user
* sudo usermod -aG sudo [name] to add user to sudo group
* sudo hostnamectl set-hostname rw01-[name] to set hostname
* ip a to see ip
* used gui to add route to dmz, allowing test server to be shown

### web01
* "sudo adduser" to add user
* "sudo passwd" to give them a password
* "sudo usermod -aG wheel" to give admin privileges
* "sudo yum install httpd" to install apache httpd web server
* "sudo firewall-cmd --permanent --add-port=(port#)/tcp" to add port to firewall
* "sudo firewall-cmd --reload" to reload firewall
* log01 is similar config, with nmtui, systemctl, named user etc.

### Vyos (fw01)
![{A2D82EA4-39C1-409F-94EC-50D3DB5AA31C}](https://github.com/user-attachments/assets/508b7ea2-0872-47a4-bb4a-12efe7412fbf)
* how to set hostname on vyos

![{03EED25E-EEFB-4886-9190-FA7964AF35A9}](https://github.com/user-attachments/assets/00cd3b27-14e9-475d-bd3b-43777a3bf7bc)
* how to add ethernet port descriptions on vyos
* "show interfaces" to see ethernet interfaces

![{3DE1A39F-42DE-4BB9-BB4E-6A0741B0B278}](https://github.com/user-attachments/assets/779af2be-b5cb-45cf-986b-339628f2ceaa)
* setting next hop and DNS in vyos
* can use tab completion in vyos
* "set interfaces ethernet ethX address IPADDRESS/MASK" to set ip address on eth interfaces

![{256C358E-2686-4F29-9501-A5C8086C26E8}](https://github.com/user-attachments/assets/f1245264-c6b1-4fcc-8107-caff0a93e67b)

![{1C8391C3-53CE-4FEE-BE5C-291BD8E49515}](https://github.com/user-attachments/assets/943a95d5-c69e-47dc-879d-63fee7f6f7b8)

### Syslog
1. Allow UDP/TCP traffic on port 514.
2. Modify rsyslog.conf and uncomment lines denoting this
3. Add .conf file on computer sending to server to have line "user.note @[ip address of syslog server]"
4. Can test using tail command


