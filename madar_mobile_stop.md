# Skrypt zatrzymujący mobilkę
#!/bin/bash

whoami

pid=`ps ax | awk '($5 ~ /madarmobile/) {print $1}'`

echo $pid

kill -9 $pid

sleep 5 