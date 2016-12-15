ssh to STB 
sqlite3 /mnt/ffs/settings/active.db 
Use the  below command to change the user name and password. (it is all one line, change the jid/cdsn to suit your box and then copy and paste)
UPDATE active_table set value='description=server,user=62078457512.iq3,password=ultimate,ip=203.45.101.41,domain=xmpp.thomasholtdrive.com,resource=iq3,auth=digest' where key like 'tungsten.provisioning.xmpp1'; 
Below step to change trusted Jids, this is just a direct copy and paste.
UPDATE active_table set value='trustedJids=stuart@xmpp.thomasholtdrive.com, daniel@xmpp.thomasholtdrive.com ' where key like 'tungsten.provisioning.xmppConfiguration'; 

Then type .exit (that is DOT and then the word exit…no space)
Then type /sbin/reboot
Reboot the STB 
