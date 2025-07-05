### Key-based Authentication (otoSSh.sh)
```sh
#!/bin/bash

# ssh-keygen komutu gizli(private) ve acik(public) anahtar uretir.
# mevcutta uretilmis varsa uzerine yazayim mi diye sorar.
# ssh-keygen -t rsa ile anahtarin rsa oldugunu bildiriyoruz. -t ed25519 ile farkli algoritmalarda verebilirsiniz
# Varsayilan ayarda private anahtar id_rsa ve public anahtar id_rsa.pub dosyalarina yazili.
# yeni bir dosyada anahtarlari olusturmak icin ssh-keygen -f ~/.ssh/yeni_anahtar
# Uzak sunucu yaparken bu yeni_anahtar kullanmak icin  ~/.ssh/config dosyasina asagidaki satirlar basinda diyez
# isareti olmadan eklenir.
#Host uzak_sunucu
#    HostName uzak_sunucu_ip
#    User user
#    IdentityFile ~/.ssh/yeni_anahtar
#
# Neyseki biz bu fantaziye girmiyoruz. ssh-keygen komutunu ver. Dosya yoksa olustur varsa dokunma
# Sira public anahtarin uzak_sunucu ya kopyalanmasi
# ssh-copy-id komutu  uzak sunucuda ~/.ssh/ dizininin ve authorized_keys dosyasının izinlerini güvenli bsekilde ayarl
# ~/.ssh/ dizini: 700 (sadece sahibi okuyabilir/yazabilir/erisebilir).
# ~/.ssh/authorized_keys dosyası: 600 (sadece sahibi okuyabilir/yazabilir).
# ssh-copy-id [kullanici@]uzak_sunucu

KEY_PRIVATE="$HOME/.ssh/id_rsa"
KEY_PUBLIC="${KEY_PRIVATE}.pub"

if [ "$1" == "" ]; then
    echo "Kullanim: $0 < [kullanici@]sunucu>"
    exit
fi

if [ ! -f "${KEY_PRIVATE}" ]; then
    echo Genel ve Ozel anahtarlar olusturuldu...
    ssh-keygen -t rsa -f "${KEY_PRIVATE}" -N ''
fi

#Sayet ssh-copy-id komutu yoksa asagidaki blogu kullanin.
#if [ -f "${KEY_PUBLIC}" ]; then
#    cat "${KEY_PUBLIC}" |
#    ssh "${1}" "mkdir -p ~/.ssh; cat >> .ssh/authorized_keys; chmod -R go-rwx ~/.ssh"
#else
#    echo "${KEY_PUBLIC}" dosyasina erisimeledi veya bulunamadi...
#fi
echo "Ozel anahtar uzak sunucuya kopyalaniyor..."
ssh-copy-id "${1}"
```