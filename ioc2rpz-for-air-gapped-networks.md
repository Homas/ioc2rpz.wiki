# ioc2rpz for air-gapped networks
## Overview
ioc2rpz supports local files as sources and doesn't require an Internet connection so it perfectly suits a deployment mode in air-gapped environments.
<p align="center">
<img src=https://github.com/Homas/ioc2rpz/blob/master/wiki_images/Air-gapped.png>
</p>
The files with indicators should be manually moved from an Internet connected network using any storage device e.g. USB-stick. Once local files were updated there are 2 options:
- force zones reload via GUI or API call;
- wait for automatic zone update. The sources are checked on updates by a checksum so the zones regenerated only when source-files were changed.
After a zone update ioc2rpz can notify secondary DNS servers using DNS Notify messages.

## Internet connected server/workstation 
On an Internet connected server/workstation is recommended to run a scheduled task to fetch indicators of compromise. The indicators can be saved into a single file but it is recommended to separate domain/fqdn and IP based sources even where is no (or almost no) risk to exfiltrate data in air-gapped environments via DNS. If an environment allows it is recommended to do filtering and required source modifications on the internet connected system.

### How to get RPZ feeds
Using standard network tools is it possible to download RPZ feeds and save them into files which can be later consumed by ioc2rpz in an air-gapped environment.

File domain_feeds.txt
```
base.rpz.infoblox.local
antimalware.rpz.infoblox.local
ransomware.rpz.infoblox.local
multi-domain.surbl.rpz.infoblox.local
fresh-domain.surbl.rpz.infoblox.local
```

Crontab for domain/fqdn-based feeds:
```
42 * * * * cd /opt/cache; cat domain_feeds.txt | while read line; do (dig -y TSIGKEYNAME:TSIGKEY @SERVER $line axfr | grep -v "^*." | tail -n +10 | sed "s/\.$line.*//" > $line);done
```

File ip_feeds.txt
```
dhs-ais-ip.rpz.infoblox.local
nccic-ip.rpz.infoblox.local
antimalware-ip.rpz.infoblox.local
bot-ip.rpz.infoblox.local
exploitkit-ip.rpz.infoblox.local
```

Crontab for IP-based feeds:
```
42 * * * * cd /opt/cache; cat ip_feeds.txt | while read line; do (dig -y TSIGKEYNAME:TSIGKEY @SERVER $line axfr | grep -v "^*." | tail -n +10 | sed "s/\.$line.*//" > $line);done
```

## ioc2rpz in air-gapped an network
There is no specific configuration related to air-gapped environments but it may be easy just use downloaded files on an internet connected system. 