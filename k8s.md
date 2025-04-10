#Kubernetes Notes 

## list network connections belonging to the process
```sh
cat << 'EOF' > nc.sh
#!/bin/bash

if [ -z "$1" ]; then
    echo "Kullanım: $0 <PID>"
    exit 1
fi

PID=$1

if [ ! -d /proc/$PID ]; then
    echo "PID $PID bulunamadı."
    exit 2
fi

echo "PID: $PID için açık bağlantılar listeleniyor..."
echo ""

for PROTO in tcp tcp6 udp udp6; do
    FILE="/proc/net/$PROTO"

    [ -f $FILE ] || continue

    echo "### $PROTO bağlantıları ###"

    for INODE in $(ls -l /proc/$PID/fd/ 2>/dev/null | grep socket: | awk -F'[' '{print $2}' | awk -F']' '{print $1}'); do
        MATCH=$(grep " $INODE" $FILE)

        [ -z "$MATCH" ] && continue

        echo "$MATCH" | while read -r LINE; do
            LADDR=$(echo $LINE | awk '{print $2}')
            RADDR=$(echo $LINE | awk '{print $3}')
            STATE=$(echo $LINE | awk '{print $4}')

            LIP_HEX=${LADDR%:*}
            LPORT_HEX=${LADDR#*:}
            RIP_HEX=${RADDR%:*}
            RPORT_HEX=${RADDR#*:}

            IP4() {
                printf "%d.%d.%d.%d" 0x${1:6:2} 0x${1:4:2} 0x${1:2:2} 0x${1:0:2}
            }

            LIP=$(IP4 $LIP_HEX)
            LPORT=$((16#$LPORT_HEX))
            RIP=$(IP4 $RIP_HEX)
            RPORT=$((16#$RPORT_HEX))

            echo "Local : $LIP:$LPORT <--> Remote: $RIP:$RPORT State: $STATE"
        done
    done
    echo ""
done
EOF

chmod 777 nc.sh
```