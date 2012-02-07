*start-mobile
 [start mobile](https://github.com/invoicer/watchdog/blob/master/mobile_start)
```bash
cd /opt/madar
echo $(date) >> mob.log
./madarmobile -name_firm -ssl -d PORT 8006 >>mob.log && echo start madar $(date)
```