SEDCMD-mask=..../g

find ./ -name props.conf | xargs grep -i ....

netstat -anp | grep port

chmod 600<filename>  -  todelete all othere permission rather than read/write    -  rw----

tail f | grep -l splunkd.log

mount | grep splunk  --  to see the permission

REMOVE PID FILE --
rm ./var/run/splunk/splunk.pid

BTOOL
splunk btool props list --debug | grep -w LINE_BREAKER
splunk btool props list --debug | grep -E 'props.conf:$|sourcetype = syslog'
