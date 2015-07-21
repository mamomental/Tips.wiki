sudo apt-get install samba
---
sudo vi /etc/samba/smb.conf
---
[SAMBA]   
comment = SAMBA   
path = /SAMBA   
writable = yes   
guest ok = no   
browseable = yes   
create mask = 0644   
directory mask = 0755   

sudo smbpasswd -a smbuser
---
sudo /etc/init.d/smbd restart