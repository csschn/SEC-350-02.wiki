# Rocky Linux
* "timedatectl" to see time info
* "timedatectl list-timezones" to see timezone list
* "sudo timedatectl set-timezone Antarctica/South_Pole" to set time zone
* can sync time with NTP server through "timesyncd" service
* comment out ActionFileDefaultTemplate line or similar in rsyslog

# Ubuntu
* Ubuntu uses same "timedatectl" commands
* same rsyslog config file comment out to enable high precision timestamps 