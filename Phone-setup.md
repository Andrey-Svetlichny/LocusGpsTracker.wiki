You can use any software that displays GPX track in real time.

Track address
```
http://<address of your server>:20300/gpx
```
Tracker status (open in browser)
```
http://<address of your server>:20300
```

I use [Locus Map Pro](https://play.google.com/store/apps/details?id=menion.android.locus.pro&hl=en) on android phone.
## Locus configuration

Menu -> "More functions" -> "Live tracking"

Touch "+"  (Add new)

"Custom live tracking"

Enter "FPV tracker" as name

Set
```
Update = 2
Base Url = http://<address of your server>:20300/gpx
```
Parameters (need at least 2, even not used)
```
key=key, value=f450
key=limit, value=100 (this will limit track on screen to 100 last points)
```
Touch "Start"
