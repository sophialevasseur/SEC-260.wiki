# Set up your Proxmox VM:
[[text](url)](https://docs.google.com/document/d/1kWeTnnMsL2s3oLyhlpp1oiwxrCXuLYU_fmal2azQSi8/edit?tab=t.0#heading=h.2ca5cw7a7ska)

***

# Login to Rocky Linux and set up VM:
## Enter Default Username and Password
* Username: **champuser**
* Password: Ch@mpl@1n!25
## Adding a new user:
* Add a new user
> `sudo useradd -m sophia`
* Create a password for the new user
> `sudo passwd sophia`
* Add new user to the listed root users
> `sudo usermod -aG wheel`
