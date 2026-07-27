#Kubernetes Notes 

## oto ssh
```sh
ssh-keygen -t rsa -b 4096
ssh-copy-id hedef_makine_ip

#Hedef makinede, ~/.ssh dizininin izinleri 700, authorized_keys dosyasının izinleri ise 600 olmalıdır:
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

#Hedef makinede SSH servisinin anahtar tabanlı kimlik doğrulamayı desteklediğinden emin olun.
# /etc/ssh/sshd_config dosyasında aşağıdaki özellikler ayarlı olmalıdır.
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys

#değilse ayarlayın ve sshd servisini restart edin.
#sudo systemctl restart sshd

#Hedef makinede SELinux etkinse, authorized_keys dosyasının bağlamını düzeltmek gerekebilir:
restorecon -R -v ~/.ssh

#hala şifre soruyorsa authorized_keys dosyasındaki birden fazla kayıt olabilir. Silip adımları tekrar yapın. 
```


## export config
```sh
alias k-cloud='export KUBECONFIG=/mylinuz/kubernetes-works/kubernetes-rke-configs/cloud/kube_config_cluster.yml'
```
```sh
#profili aktifle
k-cloud

#ilk komutu çalıştır.
kubectl get pods -A
```

## tail pod logs

```sh
kubectl get pods -A | grep POD_NAME | grep Running| awk '{print "kubectl logs --tail=200 -f "$2" -n "$1" &"}'
```

## ssh to pod

```sh
kubectl get pods -A | grep POD_NAME | grep Running| awk '{print "kubectl exec --stdin --tty  -n "$1" "$2"   -- /bin/sh"}'
```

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
            STATE_HEX=$(echo $LINE | awk '{print $4}')
 
            # Script içinde STATE satırının yerine bunu koy
            case $STATE_HEX in
               01) STATE_NAME="ESTABLISHED" ;;
               02) STATE_NAME="SYN_SENT" ;;
               03) STATE_NAME="SYN_RECV" ;;
               04) STATE_NAME="FIN_WAIT1" ;;
               05) STATE_NAME="FIN_WAIT2" ;;
               06) STATE_NAME="TIME_WAIT" ;;
               07) STATE_NAME="CLOSE" ;;
               08) STATE_NAME="CLOSE_WAIT" ;;
               09) STATE_NAME="LAST_ACK" ;;
               0A|0a) STATE_NAME="LISTEN" ;;
               0B|0b) STATE_NAME="CLOSING" ;;
               0C|0c) STATE_NAME="NEW_SYN_RECV" ;;
               *) STATE_NAME="UNKNOWN($STATE_HEX)" ;;
            esac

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

            echo "Local : $LIP:$LPORT <--> Remote: $RIP:$RPORT   State: $STATE_HEX ($STATE_NAME)"
        done
    done
    echo ""
done
EOF

chmod 777 nc.sh
```

## restart pod

**Eğer Pod bir Deployment tarafından yönetiliyorsa önerilen yöntem:**

```sh
kubectl rollout restart deployment <deployment-adı> -n <namespace>
```
**Eğer Pod bir Deployment, StatefulSet veya DaemonSet altında çalışıyorsa:**

```sh
kubectl delete pod <pod-adı> -n <namespace>
```

**Label / Annotation Patch ile Trigger Et**

```sh
kubectl patch deployment <deployment-adı> -n <namespace> -p \
  "{\"spec\":{\"template\":{\"metadata\":{\"annotations\":{\"restarted-at\":\"$(date +%s)\"}}}}}"
```

## Bir dosyayı verilen dizinde ve dizindeki Jar içinde arama

```sh
#!/bin/sh
# ─────────────────────────────────────────────────────────────
# Kullanım: ./search_in_dir_and_jars.sh <aranacak_dosya> <dizin>
# Örnek   : ./search_in_dir_and_jars.sh MyClass.class /opt/app
# ─────────────────────────────────────────────────────────────

TARGET="$1"
SEARCH_DIR="$2"

# ── Argüman kontrolü ─────────────────────────────────────────
if [ -z "$TARGET" ] || [ -z "$SEARCH_DIR" ]; then
    echo "Kullanim: $0 <aranacak_dosya_adi> <dizin>"
    echo "Ornek   : $0 MyClass.class /opt/app"
    exit 1
fi

if [ ! -d "$SEARCH_DIR" ]; then
    echo "HATA: '$SEARCH_DIR' dizini bulunamadi."
    exit 1
fi

FOUND=0

echo ""
echo "══════════════════════════════════════════════════════"
echo "  Aranan  : $TARGET"
echo "  Dizin   : $SEARCH_DIR"
echo "══════════════════════════════════════════════════════"

# ── 1) Dizin içinde doğrudan dosya ara (find — tüm imajlarda mevcut) ──
echo ""
echo "[ Dosya Sistemi Taraması ]"
find "$SEARCH_DIR" -name "$TARGET" 2>/dev/null | while IFS= read -r match; do
    echo "  [BULUNDU] $match"
    FOUND=1
done

# find bir alt-shell'de çalıştığından FOUND değişkeni etkilenmiyor;
# ayrı bir bayrak dosyası kullanıyoruz.
TMPFLAG=$(mktemp 2>/dev/null || echo "/tmp/_search_flag_$$")
: > "$TMPFLAG"   # sıfırla

find "$SEARCH_DIR" -name "$TARGET" 2>/dev/null | while IFS= read -r match; do
    echo "  [BULUNDU] $match"
    echo "1" >> "$TMPFLAG"
done

# ── 2) JAR dosyalarının içini tara ───────────────────────────
echo ""
echo "[ JAR İçi Tarama ]"

# unzip -l  →  çoğu base imajda (debian/alpine/ubi) bulunur
# jar tf    →  JDK varsa kullanılabilir (fallback)
find "$SEARCH_DIR" -name "*.jar" 2>/dev/null | while IFS= read -r jar; do
    # önce unzip dene, yoksa jar komutunu dene
    if command -v unzip > /dev/null 2>&1; then
        result=$(unzip -l "$jar" 2>/dev/null | awk '{print $NF}' | grep -F "$TARGET")
    elif command -v jar > /dev/null 2>&1; then
        result=$(jar tf "$jar" 2>/dev/null | grep -F "$TARGET")
    else
        echo "  [UYARI] unzip ve jar komutu bulunamadi, JAR taraması atlanıyor: $jar"
        continue
    fi

    if [ -n "$result" ]; then
        echo "  [BULUNDU] JAR: $jar"
        echo "$result" | while IFS= read -r entry; do
            echo "            └─ $entry"
        done
        echo "1" >> "$TMPFLAG"
    fi
done

# ── Sonuç özeti ───────────────────────────────────────────────
echo ""
echo "══════════════════════════════════════════════════════"
if [ -s "$TMPFLAG" ]; then
    echo "  SONUÇ : '$TARGET' bulundu."
else
    echo "  SONUÇ : '$TARGET' hiçbir yerde bulunamadi."
fi
echo "══════════════════════════════════════════════════════"
echo ""

rm -f "$TMPFLAG"
```
---
## dig/nslookup

```sh
cat << 'EOF' > dig.sh
#!/bin/sh

# Kullanım: ./dns-check.sh www.google.com
TARGET="${1:-kubernetes.default.svc.cluster.local}"

echo "=========================================="
echo " DNS & Hosts Kontrolü: $TARGET"
echo "=========================================="

# 1. /etc/hosts Dosyası Kontrolü
HOSTS_MATCH=$(grep -w "$TARGET" /etc/hosts | grep -v '^#')

FOUND_IN_HOSTS=0

if [ -n "$HOSTS_MATCH" ]; then
    echo "[+] /etc/hosts dosyasında kayıt BULUNDU:"
    echo "$HOSTS_MATCH" | while read -r ip names; do
        case "$ip" in
            *:*) echo " -> [etc] [IPv6] : $ip" ;;
            *)   echo " -> [etc] [IPv4] : $ip" ;;
        esac
    done
    FOUND_IN_HOSTS=1
else
    echo "[-] /etc/hosts dosyasında kayıt bulunamadı."
fi

echo ""

# 2. DNS (getent ahosts) Kontrolü
echo "[+] Sistem/DNS Çözümleme Sonucu:"
ALL_IPS=$(getent ahosts "$TARGET" | awk '{print $1}' | sort -u)

if [ -z "$ALL_IPS" ]; then
    if [ "$FOUND_IN_HOSTS" -eq 0 ]; then
        echo " [!] HATA: '$TARGET' ne /etc/hosts ne de DNS üzerinde çözümlenemedi!"
        exit 1
    fi
else
    echo "$ALL_IPS" | while read -r ip; do
        # Eğer IP zaten hosts dosyasında tanımlıysa etiketle, değilse [dns] yaz
        if echo "$HOSTS_MATCH" | grep -q "$ip"; then
            TAG="[etc]"
        else
            TAG="[dns]"
        fi

        case "$ip" in
            *:*) echo " -> $TAG [IPv6] : $ip" ;;
            *)   echo " -> $TAG [IPv4] : $ip" ;;
        esac
    done
fi
EOF
```