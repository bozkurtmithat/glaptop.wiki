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
---
## RHEL "locale" Ayarları

1. Kurulu yerel ayarları (locales) görüntüleme
```bash
locale -a

#tr_TR
#tr_TR.iso8859-9
#tr_TR.utf8

# tr_TR eski stildir ya tr_TR.ISO-8859-1 ya da tr_TR.ISO-8859-9 (Latin-5) tekabül eder.
# hangisine tekabül ettiğini bulmak için

locale charmap
#ISO-8859-9
```

2. Mevcut sistem locale ayarını görüntüleme
```bash
localectl
#System Locale: LANG=tr_TR.UTF-8
#VC Keymap: trq
#X11 Layout: tr

echo $LANG
#tr_TR

locale
#LANG=tr_TR.ISO-8859-9
#LC_CTYPE="tr_TR.ISO-8859-9"
#LC_NUMERIC="tr_TR.ISO-8859-9"
#LC_TIME="tr_TR.ISO-8859-9"
#LC_COLLATE="tr_TR.ISO-8859-9"
#LC_MONETARY="tr_TR.ISO-8859-9"
#LC_MESSAGES="tr_TR.ISO-8859-9"
#LC_PAPER="tr_TR.ISO-8859-9"
#LC_NAME="tr_TR.ISO-8859-9"
#LC_ADDRESS="tr_TR.ISO-8859-9"
#LC_TELEPHONE="tr_TR.ISO-8859-9"
#LC_MEASUREMENT="tr_TR.ISO-8859-9"
#LC_IDENTIFICATION="tr_TR.ISO-8859-9"
#LC_ALL=
```

|Değişken|Açıklama|
|---|---|
|**LANG**| Tüm locale kategorileri için varsayılan ayar. Diğerleri özel olarak set edilmemişse bunu kullanır.|
|**LC_CTYPE**| Karakter sınıflandırması ve büyük/küçük harf dönüşümleri. Örn: ç, ı, ş gibi karakterlerin tanınması.|
|**LC_NUMERIC**| Ondalık ve binlik sayı ayırıcıları. Örn: 1.000,50 mi 1,000.50 mi?|
|**LC_TIME**| Tarih ve saat biçimleri. Gün adları, ay adları, sıralama.|
|**LC_COLLATE**| Karşılaştırma ve sıralama düzeni. Örn: ç harfi c’den sonra mı gelir?|
|**LC_MONETARY**| Para biçimi. Para birimi simgeleri, ayırıcılar vs.|
|**LC_MESSAGES**| Sistem mesajlarının dili. Hatalar, menüler, uyarılar vs.|
|**LC_PAPER**| Kağıt boyutu. Örn: A4 mü Letter mı?|
|**LC_NAME**| Kişi adlarının gösterimi (sıralama, yazım şekli).|
|**LC_ADDRESS**| Adres yazım biçimi.|
|**LC_TELEPHONE**| Telefon numarası biçimi.|
|**LC_MEASUREMENT**| Ölçü birimi sistemi. Örn: Metrik mi, imperial mi?|
|**LC_IDENTIFICATION**| Locale tanımı ile ilgili meta bilgiler. Genellikle kullanılmaz.|


3. Dil paketlerinin kurulu olup olmadığını kontrol etme
```bash
rpm -qa | grep langpack

#glibc-langpack-en-2.28-127.el8_3.2.x86_64
#glibc-langpack-tr-2.28-127.el8_3.2.x86_64
#langpacks-tr-1.0-12.el8.noarch
#langpacks-en-1.0-12.el8.noarch
```

4. Eksik dil paketini kurma
```bash
sudo dnf install glibc-langpack-tr
```

5. Dili sistem seviyesi kalıcı değiştirme
```bash
/etc/locale.conf
```

6. Kullanıcı bazlı değiştirme

`~/.bashrc` ya da `~/.profile` (kullanıcı özelinde)

***

AAAaaa