# Set up your Proxmox VM:
[[text](url)](https://docs.google.com/document/d/1kWeTnnMsL2s3oLyhlpp1oiwxrCXuLYU_fmal2azQSi8/edit?tab=t.0#heading=h.2ca5cw7a7ska)

***

# Login to Rocky Linux and set up VM:
## Enter Default Username and Password:
* Username: **champuser**
* Password: Ch@mpl@1n!25
## Adding a new user:
1. Add a new user
> `sudo useradd -m sophia`
2. Create a password for the new user
> `sudo passwd sophia`
3. Add new user to the listed root users
> `sudo usermod -aG wheel`
4. Change your root account's default password
> `sudo passwd root`
5. Change your system's hostname 
> `sudo hostnamectl set-hostname LevasseurVM`
6. Type the exit command and see if everything worked
> `exit`


<img width="534" height="152" alt="{4EBC7129-7935-48C9-8053-FC61D48F614D}" src="https://github.com/user-attachments/assets/04ce5037-4283-44be-95de-feca6db01f1b" />

***

# Set-up Apache/HTTPD:
1. Confirm IP address
> `ip addr`
2. Ping google to ensure 0 packet loss
> `ping -c1 google.com`
3. Install Apache
> `dnf install -y httpd`
4. Enable the HTTP Daemon to start on boot, start the Apache service, and check its status
> `sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i “active”`
5. Allow HTTP through the firewall
> `sudo firewall-cmd --permanent --add-port=80/tcp`
6. Reload firewall config
> `sudo firewall-cmd --reload`
7. Verify that firewall is open
> `sudo firewall-cmd --query-port=80/tcp`

***

Should you encounter issues, check Apache error logs for clues: 
> `sudo journalctl -u httpd`


***

# Testing your server: 
1. Writing in the curl command
> `curl -s http://Your_IP_Here | grep -i "powered by rocky linux"` 
> `curl -s http://10.0.17.19 | grep -i "powered by rocky linux"`
2. Prepare Rocky to use applications like a web browser by installing some needed packages:
> `Sudo dnf install -y dnf-plugins-core`

> `Sudo dnf install -y epel-release`

> `Sudo dnf config-manager --set-enabled crb`

> `Sudo dnf update -y`

> `Sudo dnf install -y`

3. Launch your Lynx web browser using your IPv4 address discovered earlier
> lynx http://10.0.17.19
4. You should see an Apache default test page, via Lynx 

# Deliverables: 
1. Submit Screen Capture of curl's command output

2. Submit screen capture of Apache’s Test Page

<img width="1269" height="875" alt="{AA22D170-264A-4359-974E-97FCEB0A41FF}" src="https://github.com/user-attachments/assets/fffff9e0-65c2-4571-a02b-4780b0329793" />



Troubleshooting: 
1. The last sudo dnf -y update did not work properly for a  couple people so we are switching to using vmware
* https://rockylinux.org/download 
* This is the Rocky Linux download, once downloaded follow the lab as you would before issues
* The vmware VM was able to complete this lab in 10 minutes as opposed to the download time on proxmox which took me over an hour to not get that far











