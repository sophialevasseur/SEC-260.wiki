# Changing the Port: 
1. On your Rocky linux VM navigate to the following file and scroll to where is says "Listen 80". This is your port and you are going to change it to 8008. Make sure you are a priveledged user.
* `sudo su`
* `vi /etc/httpd/conf/httpd.conf`

> To type, press the "i" key

***

<img width="288" height="124" alt="{02EB15BA-576D-4CD4-9F08-CCA6BD112687}" src="https://github.com/user-attachments/assets/9567cceb-159c-4f4f-8f8b-839ec8aa798a" />

***
### Restart HTTPD: 
* `systemctl start httpd`
* `systemctl restart httpd`

2. If you attempt to open your webpage from here it will still fail because you have to update the firewall to listen on port 8008: 
* `firewall-cmd --add-port=8008/tcp --permanent`
* `firewall-cmd --reload`

***

<img width="606" height="118" alt="{97B1D7F4-AB96-4704-9015-9D2D0287BF41}" src="https://github.com/user-attachments/assets/3f772e36-8e32-44a8-87f7-29c428adb9f5" />

***
3. On your Kali Linux VM pull up your webpage: 
* http://(your ip):8008
<img width="495" height="371" alt="{E6E30855-AD9F-47BE-BFA5-3F1057BFD81F}" src="https://github.com/user-attachments/assets/307934ae-9584-4a2d-a4cd-57498ac3eb46" />
