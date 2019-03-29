# Disclaimer
The author assumes no responsibility or liability for any errors or omissions in the content of these RPZ feeds. The feeds are provided on an “as is” basis with no guarantees of completeness, accuracy, usefulness or timelines to demonstrate ioc2rpz technology only. The RPZ feeds service distirbution may be interrupted or stopped w/o any advance notice. The author is not lialable for any direct or inderect damages caused by using this service.

# RPZ Feeds
You may test ioc2rpz technology for free with the following RPZ feeds:  
- RPZ: ``dns-bh.ioc2rpz``
  - Server: ``94.130.30.123``
  - TSIG key name: ``ioc2rpz-public``
  - Key algorithm: ``hmac-sha256``    
  - TSIG key: ``CM1HB7f6JC5lwRa5SruT2A==``
- RPZ: ``notracking.ioc2rpz``
  - Server: ``94.130.30.123``
  - TSIG key name: ``ioc2rpz-public``
  - Key algorithm: ``hmac-sha256``
  - TSIG key: ``CM1HB7f6JC5lwRa5SruT2A==``
- RPZ: ``phishtank.ioc2rpz``
  - Server: ``94.130.30.123``
  - TSIG key name: ``ioc2rpz-public``
  - Key algorithm: ``hmac-sha256``
  - TSIG key: ``CM1HB7f6JC5lwRa5SruT2A==``

The feeds are based on [DNS-BH](http://www.malwaredomains.com/), [notracking](https://github.com/notracking/hosts-blocklists) and [Phishtank](https://www.phishtank.com) lists.

# Sample bind configuration
```
options {
  #This is just options for RPZs. Add other options as required
  recursion yes;
  response-policy {
    ####FQDN only zones 
    ####Mixed zones 
    zone "dns-bh.ioc2rpz" policy nxdomain;
    zone "notracking.ioc2rpz" policy nxdomain;
    zone "phishtank.ioc2rpz" policy nxdomain;
    ####IP only zones 
  } qname-wait-recurse no break-dnssec yes;
};
          
key "ioc2rpz-public"{
  algorithm hmac-sha256; secret "CM1HB7f6JC5lwRa5SruT2A==";
};

            
zone "dns-bh.ioc2rpz" {
  type slave;
  file "/var/cache/bind/dns-bh.ioc2rpz";
  masters {94.130.30.123  key "ioc2rpz-public";};
}; 

          
zone "notracking.ioc2rpz" {
  type slave;
  file "/var/cache/bind/notracking.ioc2rpz";
  masters {94.130.30.123  key "ioc2rpz-public";};
}; 

zone "phishtank.ioc2rpz" {
  type slave;
  file "/var/cache/bind/phishtank.ioc2rpz";
  masters {94.130.30.123  key "ioc2rpz-public";};
}; 
```
# Sample PowerDNS configuration
```
rpzMaster("94.130.30.123", "dns-bh.ioc2rpz", {defpol=Policy.NXDOMAIN, tsigname="ioc2rpz-public", tsigalgo="hmac-sha256", tsigsecret="CM1HB7f6JC5lwRa5SruT2A=="})
rpzMaster("94.130.30.123", "notracking.ioc2rpz", {defpol=Policy.NXDOMAIN, tsigname="ioc2rpz-public", tsigalgo="hmac-sha256", tsigsecret="CM1HB7f6JC5lwRa5SruT2A=="})
rpzMaster("94.130.30.123", "phishtank.ioc2rpz", {defpol=Policy.NXDOMAIN, tsigname="ioc2rpz-public", tsigalgo="hmac-sha256", tsigsecret="CM1HB7f6JC5lwRa5SruT2A=="})
```
# Sample Infoblox configuration (import file)
```
header-responsepolicyzone,fqdn*,zone_format*,rpz_policy,substitute_name,view,zone_type,external_primaries,grid_secondaries,priority
responsepolicyzone,dns-bh.ioc2rpz,FORWARD,Nxdomain,,default,responsepolicy,srv_1/94.130.30.123/FALSE/FALSE/TRUE/ioc2rpz-public/CM1HB7f6JC5lwRa5SruT2A==/HMAC-SHA256,infoblox.localdomain/False/False/False,0
responsepolicyzone,notracking.ioc2rpz,FORWARD,Nxdomain,,default,responsepolicy,srv_1/94.130.30.123/FALSE/FALSE/TRUE/ioc2rpz-public/CM1HB7f6JC5lwRa5SruT2A==/HMAC-SHA256,infoblox.localdomain/False/False/False,1
responsepolicyzone,phishtank.ioc2rpz,FORWARD,Nxdomain,,default,responsepolicy,srv_1/94.130.30.123/FALSE/FALSE/TRUE/ioc2rpz-public/CM1HB7f6JC5lwRa5SruT2A==/HMAC-SHA256,infoblox.localdomain/False/False/False,1
```

# Sample DIG (to get SOA)
```
dig @94.130.30.123 -y hmac-sha256:ioc2rpz-public:CM1HB7f6JC5lwRa5SruT2A== dns-bh.ioc2rpz SOA
dig @94.130.30.123 -y hmac-sha256:ioc2rpz-public:CM1HB7f6JC5lwRa5SruT2A== notracking.ioc2rpz SOA
dig @94.130.30.123 -y hmac-sha256:ioc2rpz-public:CM1HB7f6JC5lwRa5SruT2A== phishtank.ioc2rpz SOA
```  
