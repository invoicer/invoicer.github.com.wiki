Skrypt uruchamiający wiele instancji

```bash
#!/bin/bash

UUU="nazwa"
umask 027

cd /opt/$UUU
echo $(date) >> mob.log
echo $(date) >> /bat/mob.log

./madarmobile -name_$UUU -ssl -d PORT 8301  >> mob.log && echo start $UUU PORT 8301 $(date)

cd firma1
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8302  >> mob.log && echo start $UUU PORT 8302 $(date)

cd ../firma2
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8303  >> mob.log && echo start $UUU PORT 8303 $(date)

cd ../firma3
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8304  >> mob.log && echo start $UUU PORT 8304 $(date)

cd ../firma3
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8305  >> mob.log && echo start $UUU PORT 8305 $(date)

cd ../firma4
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8306  >> mob.log && echo start $UUU PORT 8306 $(date)

cd ../firma5
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8307  >> mob.log && echo start $UUU PORT 8307 $(date)

cd ../firma6
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8308  >> mob.log && echo start $UUU PORT 8308 $(date)

cd ../firma7
echo $(date) >> mob.log
./madarmobile -name_$UUU -ssl -d PORT 8309  >> mob.log && echo start $UUU PORT 8309 $(date)
.
.
.
.

sleep 2
tail mob.log
```