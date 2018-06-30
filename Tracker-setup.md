I use the tracker bought in Chinese online store with name tk102b, but really with GT06 protocol support (looks exactly as on the picture).

## To configure, use the following commands (send SMS):
### init & reset settings
```
#begin#123456#
```
->begin ok!

### set time zone +3
```
#timezone#123456#E#3#00#
```
--> set time zone OK!

### internet provider
* Beeline
```
#apn#123456#internet.beeline.ru#beeline#beeline#
```
* or MTS
```
#apn#123456#internet.mts.ru#mts#mts#
```
->apn ok!

### check internet
```
TCP
```
->IP+port+APN+GPRS:A

(A = valid, V = invalid)

### setup for send position via TCP

* for id.wialon.net
```
#IP#123456#193.193.165.167#20281#
```

* for gps-trace.com
```
#IP#123456#193.193.165.166#20281#
```

* for own server
```
#IP#123456#<server-ip-here>#20300#
```
->set ip address and port ok!

### send coordinate every 10 sec
```
#at#10#sum#0#
```
->auto track set ok!

### stop send coordinate
```
#noat#123456#
```

### ask coordinate once by SMS
```
#smslink#123456#
```

or call, the call will be cleared and SMS sended