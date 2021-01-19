##### NTP - Permissions		(Ubuntu)

### File Locations and Permissions
- Init Locations
	/etc/init.d/ntp			root:root	755

- Configuration Files
	/etc/ntp.conf			root:root	644
	
- Drift file
	/var/lib/ntp/ntp.drift	ntp:ntp		644
	
- Library Directory
	/var/lib/ntp			ntp:ntp		755

### Logging
	/var/log/ntpstatus		ntp:ntp		755
	
### Service Port
	123		UDP
	
### /etc/passwd Entry
	ntp:x:107:116::/home/ntp:/bin/false