|tstats earliest(_time) as etime, latest(_time) as ltime where index="...." | convert ctime(etime), ctime(ltime)

|timechart span=1d sum(b) as bytes
| eval GB=round(bytes/1024/1024/1024,2)

|stats values(source) by host
|stats values(source) count by host

splunk apply cluster-bundle
splunk validate cluster-bundle
splunk validate cluster-bundle --check-restart
splunk validate cluster-bundle-status
splunk show cluster-status--verbous
splunk rolling-restart cluster-peers
splunk reload deploy-server -class"..name.."

splunk show cluster-status
splunk apply shcluster-bundle
splunk rolling-restart cluster-peers
splunk reload deploy-server

splunk show kvstore-status

splunk resync shcluster-replicated-config

splunk show license
splunk list licenser-peers
splunk list licenser-localpeers
splunk list licenser-messages
splunk list licenses



