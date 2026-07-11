# 🔎 Zafiyet Tarama

> Nessus, OpenVAS, Nikto ve diğer araçlarla zafiyet tarama, CVE analizi ve exploit araştırma.

---

## 📖 Zafiyet Tarama Nedir?

```text
Tespit edilen servislerde bilinen güvenlik açıklarını (CVE) araştırma.

Akış:
  Port Tarama → Servis/Versiyon Tespiti → Zafiyet Tarama → Exploit Arama
```

---

## 🔍 Nmap Zafiyet Scriptleri

```bash
# Zafiyet kategorisi
sudo nmap --script=vuln hedef.com
sudo nmap --script=vuln -p 80,443,445 hedef.com

# Belirli açıklar
sudo nmap --script=smb-vuln-ms17-010 -p 445 hedef.com       # EternalBlue
sudo nmap --script=smb-vuln-ms08-067 -p 445 hedef.com       # Conficker
sudo nmap --script=ssl-heartbleed -p 443 hedef.com           # Heartbleed
sudo nmap --script=http-shellshock hedef.com                 # ShellShock
sudo nmap --script=rdp-vuln-ms12-020 -p 3389 hedef.com     # RDP DOS

# HTTP başlık kontrol
sudo nmap --script=http-security-headers hedef.com
sudo nmap --script=http-cors hedef.com
sudo nmap --script=http-methods hedef.com
```

---

## 🟢 OpenVAS (Ücretsiz)

```bash
# Kali'de kurulum
sudo apt install openvas -y
sudo gvm-setup
sudo gvm-start

# Web arayüzü
# https://localhost:9392
# Kullanıcı: admin, Şifre: kurulumda gösterilen

# CLI ile tarama
sudo gvm-cli socket --gmp-username admin --gmp-password PAROLA \
  --xml "<create_task><name>Hedef Tarama</name>...</create_task>"
```

---

## 🌐 Nikto — Web Sunucu Tarama

```bash
# Temel tarama
nikto -h http://hedef.com

# SSL
nikto -h https://hedef.com -ssl

# Port belirt
nikto -h hedef.com -p 8080

# Çıktı kaydet
nikto -h http://hedef.com -o nikto_sonuc.html -Format html
nikto -h http://hedef.com -o nikto_sonuc.txt

# Proxy üzerinden
nikto -h http://hedef.com -useproxy http://127.0.0.1:8080

# Nikto kontrol eder:
# Tehlikeli dosyalar / CGI
# Eski yazılım versiyonları
# Versiyon bilgisi açığa vurma
# HTTP güvenlik başlıkları
# Güvensiz metodlar (PUT, DELETE)
```

---

## 🔎 Searchsploit — Exploit Veritabanı

```bash
# Exploit arama
searchsploit apache 2.4
searchsploit "wordpress 5.8"
searchsploit -t openssh              # Sadece başlıkta ara

# Ayrıntılı göster
searchsploit -v apache 2.4

# Exploit'i kopyala
searchsploit -m 44428               # ID ile kopyala
searchsploit -m exploits/linux/remote/44428.py

# Online veritabanı: https://www.exploit-db.com

# Güncelle
sudo searchsploit -u
```

---

## 🔐 SSL/TLS Zafiyet Analizi

```bash
# testssl.sh — kapsamlı TLS analizi
sudo apt install testssl.sh
testssl.sh hedef.com
testssl.sh --full hedef.com

# Belirli zafiyet kontrolleri
testssl.sh --heartbleed hedef.com    # Heartbleed
testssl.sh --poodle hedef.com        # POODLE
testssl.sh --beast hedef.com         # BEAST
testssl.sh --breach hedef.com        # BREACH

# sslscan
sslscan hedef.com
sslscan --no-failed hedef.com

# Zayıf cipher kontrol
openssl s_client -connect hedef.com:443
```

---

## 💉 Web Uygulama Açıkları (Hızlı Kontrol)

```bash
# SQLMap — SQL Injection
sqlmap -u "http://hedef.com/sayfa.php?id=1"
sqlmap -u "http://hedef.com/?id=1" --dbs        # Veritabanlarını listele
sqlmap -u "http://hedef.com/?id=1" --level=5 --risk=3

# Gobuster — Dizin ve dosya bulma
gobuster dir -u http://hedef.com -w /usr/share/seclists/Discovery/Web-Content/common.txt
gobuster dir -u http://hedef.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt

# ffuf — Web fuzzing
ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://hedef.com/FUZZ
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://hedef.com -H "Host: FUZZ.hedef.com"
```

---

## 📊 CVE ve CVSS

```text
CVE (Common Vulnerabilities and Exposures):
  Standart zafiyet numaralandırma sistemi
  CVE-2021-44228 → Log4Shell
  CVE-2017-0144  → EternalBlue (MS17-010)
  CVE-2014-0160  → Heartbleed

CVSS (Common Vulnerability Scoring System):
  0.0-3.9  → Düşük
  4.0-6.9  → Orta
  7.0-8.9  → Yüksek
  9.0-10.0 → Kritik

Kaynaklar:
  https://nvd.nist.gov/           → NVD (NIST)
  https://cve.mitre.org/          → CVE resmi
  https://www.exploit-db.com/     → Exploit DB
  https://packetstormsecurity.com → Exploit arşivi
```

---

## 🎯 Zafiyet Tarama Akışı

```bash
# 1. Nmap ile versiyon tespiti
sudo nmap -sV -sC -p- hedef.com -oA nmap_detayli

# 2. Servisleri not al
# Apache 2.4.29, OpenSSH 7.9, PHP 7.2.24

# 3. Her servis için searchsploit
searchsploit apache 2.4.29
searchsploit openssh 7.9
searchsploit php 7.2

# 4. Web sunucu için Nikto
nikto -h http://hedef.com

# 5. Nmap vuln scriptleri
sudo nmap --script=vuln hedef.com

# 6. Bulguları raporla ve önceliklendir
```

---

## 🎯 Özet

```diff
+ nmap --script=vuln hızlı zafiyet kontrolü sağlar
+ searchsploit CVE/açık için exploit araması yapar
+ Nikto web sunucularda yaygın açıkları tarar
+ testssl.sh TLS/SSL zafiyetlerini kapsamlı analiz eder
+ CVSS 9.0+ kritik açıkları önceliklendir
+ Exploit bulmak yeterli değil — çalışıp çalışmadığını test et
+ OpenVAS tam ağ için kapsamlı zafiyet tarama sağlar
```
