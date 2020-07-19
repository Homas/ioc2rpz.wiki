# Overview
# Pulling RPZ feeds

A script to pull an RPZ-feed. You need to update the following fields: Server, Feed, TKey_Name, TKey.
```
#!/bin/sh
#  Extended TTL for an RPZ feed
#  (c) Vadim Pavlov

KeepDays="3"
Feed="rpz-feed" # update
TKey_Name="TSIG Key Name" # update 
TKey="TSIG Key" # update
Server="127.0.0.1" # update
Prefix="/opt/ioc2rpz/include"
Prefix_out="/opt/ioc2rpz/cfg/include"

NewSerial=`/usr/bin/dig @$Server -y$TKey_Name:$TKey $Feed SOA | grep "IN SOA ns" | awk '{print $7}'`
CurrSerial=`cat ${Prefix}/${Feed}_serial.txt`

[ -z "$CurrSerial" ] && CurrSerial=0

if [ "$NewSerial" != "$CurrSerial" ]; then
    echo -n $NewSerial > ${Prefix}/${Feed}_serial.txt
    #keep
    TODAY=`date "+%F_%H_%M"`
    /usr/bin/dig @$Server -y$TKey_Name:$TKey $Feed ixfr=$CurrSerial | grep -v "^*." | tail -n +10 | sed -e "s/\.$Feed.*//" -e '/^$/d'  > ${Prefix}/${Feed}_${TODAY}.txt
    #remove
    OLDREMOVE=`date +%F --date="-${KeepDays} days"`
    [ -f ${Prefix}/${Feed}_${OLDREMOVE}_*.txt ] && rm ${Prefix}/${Feed}_${OLDREMOVE}_*.txt
    cat ${Prefix}/${Feed}_*.txt | sort | uniq >${Prefix_out}/${Feed}.txt
fi

```

# Create Sources and modified RPZ feeds