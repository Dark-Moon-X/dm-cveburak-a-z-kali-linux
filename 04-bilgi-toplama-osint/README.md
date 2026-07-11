# 🕵️ Bilgi Toplama & OSINT

> Pasif ve aktif bilgi toplama teknikleri, OSINT araçları, DNS keşfi, subdomain bulma ve hedef profilleme.

---

## 📖 Bilgi Toplama Nedir?

```text
Pentest'in ilk ve en önemli aşaması.
Ne kadar fazla bilgi → O kadar etkili saldırı

Pasif Bilgi Toplama:
  → Hedefe dokunmadan, kamuya açık kaynaklardan
  → OSINT, Google dorking, WHOIS, Shodan
  → Yasal, hedef fark etmez

Aktif Bilgi Toplama:
  → Hedefe paket göndererek
  → Port tarama, DNS sorgulama, web crawling
  → Hedefe görünürsün, log düşer
```

---

## 🌐 Pasif Bilgi Toplama

### WHOIS

```bash
# Domain kayıt bilgisi
whois hedef.com
whois 93.184.216.34           # IP için

# Öğrenilebilecekler:
# Kayıt sahibi adı/email
# Name server'lar
# Kayıt/bitiş tarihi
# Registrar bilgisi
```

### Google Dorking

```text
site:hedef.com                → Sadece bu site
site:hedef.com filetype:pdf   → PDF dosyaları
site:hedef.com inurl:admin    → Admin sayfaları
site:hedef.com intitle:"index of" → Açık dizinler
inurl:".php?id="              → SQLi adayları
intitle:"login" site:hedef.com
"@hedef.com" filetype:xls     → Email listesi
site:hedef.com ext:conf OR ext:env OR ext:bak
```

### Shodan

```bash
# Shodan CLI
shodan init API_KEY
shodan host 93.184.216.34
shodan search "org:Hedef Şirket"
shodan search "hostname:hedef.com"

# Web arayüzü: https://www.shodan.io
# Filtreler:
# org:"Hedef Şirket"
# hostname:hedef.com
# port:22 country:TR
# product:"Apache httpd"
# vuln:CVE-2021-44228      # Log4j olan sistemler
```

---

## 🔍 DNS Keşfi

```bash
# Temel DNS sorguları
host hedef.com
dig hedef.com ANY
nslookup hedef.com

# Name Server'ları bul
dig hedef.com NS
host -t NS hedef.com

# Mail sunucuları
dig hedef.com MX

# SPF kaydı
dig hedef.com TXT

# Zone transfer (kritik zafiyet!)
dig axfr @ns1.hedef.com hedef.com
host -l hedef.com ns1.hedef.com
fierce --domain hedef.com
```

### Subdomain Keşfi

```bash
# dnsenum
dnsenum hedef.com
dnsenum --dnsserver 8.8.8.8 --enum hedef.com

# dnsrecon
dnsrecon -d hedef.com
dnsrecon -d hedef.com -t axfr        # Zone transfer
dnsrecon -d hedef.com -t brt -D /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Sublist3r
python3 sublist3r.py -d hedef.com
python3 sublist3r.py -d hedef.com -b  # Brute-force modu
python3 sublist3r.py -d hedef.com -o subdomains.txt

# Amass (en kapsamlı)
amass enum -d hedef.com
amass enum -d hedef.com -passive      # Pasif mod
amass enum -d hedef.com -brute        # Brute-force

# Subfinder
subfinder -d hedef.com
subfinder -d hedef.com -o subdomains.txt

# crt.sh (sertifika şeffaflığı)
curl -s "https://crt.sh/?q=%.hedef.com&output=json" | \
  python3 -c "import sys,json; [print(x['name_value']) for x in json.load(sys.stdin)]" | \
  sort -u
```

---

## 📧 Email ve Kişi Bilgisi Toplama

```bash
# theHarvester — Email, subdomain, IP toplama
theHarvester -d hedef.com -b google
theHarvester -d hedef.com -b bing,google,yahoo,linkedin
theHarvester -d hedef.com -b all -l 500 -f sonuc

# Öğrenilebilecekler:
# Kurumsal email adresleri → Kimlik doğrulama saldırısı
# Çalışan isimleri → Spear phishing
# Altyapı bilgisi
```

---

## 🖼️ Metadata Analizi

```bash
# exiftool — Dosya metadata
exiftool resim.jpg            # GPS, kamera, yazılım
exiftool -r /hedef/           # Özyinelemeli
exiftool *.docx | grep Author # Word dosyası yazarı

# Web sitesinden resim indir ve analiz et
wget -r -l 1 -A "*.jpg,*.png,*.pdf" http://hedef.com/
exiftool *.jpg | grep GPS
```

---

## 🕸️ Web Keşfi

```bash
# Web teknoloji tespiti
whatweb http://hedef.com
whatweb -a 3 http://hedef.com    # Agresif mod

# Wafw00f — WAF tespiti
wafw00f http://hedef.com

# Nikto — Web sunucu tarama
nikto -h http://hedef.com

# Web sitesi arşivi
# https://web.archive.org/web/*/hedef.com/*
# Eski, kaldırılmış sayfalar, eski teknoloji
```

---

## 🔗 Recon-ng

```bash
# Framework başlat
recon-ng

# Workspace oluştur
workspaces create hedef_pentest

# Modüller
modules search whois
modules load recon/domains-hosts/hackertarget
options set SOURCE hedef.com
run

# Sonuçlar
show hosts
show contacts
show credentials
```

---

## 🎯 OSINT Çerçevesi

```text
Hedef: hedef.com

1. Domain Bilgisi
   WHOIS → Kayıt sahibi, NS, tarihler
   dig → IP adresleri, MX, TXT

2. Altyapı Keşfi
   Subdomain → dev, staging, admin, api, mail
   Shodan → Açık portlar, servisler, versiyon
   Censys → Sertifikalar, banner'lar

3. Kişi ve Organizasyon
   LinkedIn → Çalışanlar, unvanlar, teknoloji
   theHarvester → Email adresleri
   Hunter.io → Email format (ali.yilmaz@hedef.com?)

4. Sızdırılmış Veri
   HaveIBeenPwned → Email ihlali
   Dehashed → Sızdırılmış kimlik bilgileri
   Pastebin araması

5. Kod Deposu
   GitHub → Sızdırılmış token, API key, şifre
   github.com/search?q=hedef.com+password

6. Sosyal Medya
   Twitter / X → Teknik paylaşımlar, teknoloji ipuçları
   Instagram → Ofis fotoğrafları (ekipman, yazı tahtası)
```

---

## 🎯 Özet

```diff
+ Pasif keşif hedefe paket göndermez — tamamen gizli
+ Google Dorking site: filetype: inurl: ile hassas dosyalar bulunur
+ Subdomain keşfi → dev/staging ortamları genellikle daha az güvenli
+ Zone transfer başarılıysa tüm alt alan adları listelenir
+ theHarvester email + subdomain + IP için tek durak
+ Shodan internete açık tüm servisleri indeksler
+ GitHub'da sızdırılmış API key / şifre araması ihmal edilmemeli
+ exiftool metadata'dan GPS konumu, yazılım, kullanıcı adı çıkarır
```
