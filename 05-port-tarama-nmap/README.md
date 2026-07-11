# 🔭 Port Tarama & Nmap

> Nmap ile ağ keşfi, port tarama teknikleri, servis/versiyon tespiti, OS fingerprinting ve NSE scriptleri.

---

## 📖 Nmap Nedir?

```text
Network Mapper — En güçlü ağ tarama aracı
Gordon Lyon (Fyodor) tarafından 1997'de geliştirildi
Açık kaynak, 600+ NSE script
```

---

## 🚀 Temel Tarama Türleri

```bash
# TCP SYN Scan (Yarı açık, varsayılan ve en yaygın)
sudo nmap -sS hedef.com
# SYN → SYN-ACK (açık) / RST (kapalı)
# Root gerektirir, hızlı ve görece gizli

# TCP Connect Scan (root gerekmez)
nmap -sT hedef.com
# Tam 3-way handshake, daha fazla log bırakır

# UDP Scan (yavaş ama önemli)
sudo nmap -sU hedef.com
sudo nmap -sU --top-ports 20 hedef.com

# Kombinasyon
sudo nmap -sSU hedef.com      # TCP SYN + UDP

# Ping olmadan tara (güvenlik duvarı bypass)
sudo nmap -Pn hedef.com
sudo nmap -Pn -p 80,443 hedef.com
```

---

## 🎯 Port Seçimi

```bash
# Tek port
nmap -p 80 hedef.com

# Port aralığı
nmap -p 1-1000 hedef.com

# Belirli portlar
nmap -p 22,80,443,3389 hedef.com

# En yaygın 100 port (hızlı keşif)
nmap --top-ports 100 hedef.com

# En yaygın 1000 port (varsayılan)
nmap hedef.com

# Tüm 65535 port (yavaş ama eksiksiz)
nmap -p- hedef.com
nmap -p 0-65535 hedef.com

# Hızlı tarama (en yaygın 100 port)
nmap -F hedef.com
```

---

## 🔍 Servis ve Versiyon Tespiti

```bash
# Servis versiyonu
nmap -sV hedef.com
nmap -sV --version-intensity 9 hedef.com   # Agresif

# İşletim sistemi tespiti
sudo nmap -O hedef.com
sudo nmap -O --osscan-guess hedef.com      # Tahmin

# Her şeyi birlikte (Agresif mod)
sudo nmap -A hedef.com
# -A = -sV -O -sC --traceroute

# En kapsamlı tarama
sudo nmap -sS -sV -sC -O -p- --min-rate 5000 hedef.com
```

---

## 📜 NSE (Nmap Scripting Engine)

```bash
# Varsayılan scriptler
nmap -sC hedef.com

# Kategoriler
nmap --script=vuln hedef.com            # Zafiyet tarama
nmap --script=safe hedef.com            # Güvenli scriptler
nmap --script=discovery hedef.com       # Keşif
nmap --script=auth hedef.com            # Kimlik doğrulama

# Belirli scriptler
nmap --script=http-title hedef.com
nmap --script=http-headers hedef.com
nmap --script=smb-vuln-ms17-010 hedef.com    # EternalBlue kontrolü
nmap --script=ssl-heartbleed hedef.com        # Heartbleed
nmap --script=ftp-anon hedef.com              # Anonim FTP
nmap --script=ssh-brute hedef.com             # SSH brute-force
nmap --script=mysql-empty-password hedef.com  # MySQL boş şifre
nmap --script=rdp-vuln-ms12-020 hedef.com    # RDP açığı

# Script argümanı
nmap --script=http-brute --script-args userdb=users.txt,passdb=pass.txt hedef.com

# Script arama
nmap --script-help smb*
ls /usr/share/nmap/scripts/ | grep http
```

---

## 📊 Çıktı Formatları

```bash
# Normal çıktı (terminal)
nmap hedef.com

# Dosyaya kaydet
nmap -oN sonuc.txt hedef.com          # Normal metin
nmap -oX sonuc.xml hedef.com          # XML
nmap -oG sonuc.gnmap hedef.com        # Grepable
nmap -oA sonuc hedef.com              # Tüm formatlar (.nmap .xml .gnmap)

# Grepable çıktıyı filtrele
grep "open" sonuc.gnmap
grep "22/open" sonuc.gnmap
awk '/Up$/{print $2}' sonuc.gnmap     # Aktif hostlar
```

---

## ⚡ Hız Optimizasyonu

```bash
# Timing template (-T0 en yavaş, -T5 en hızlı)
nmap -T0 hedef.com    # Paranoid (IDS bypass)
nmap -T1 hedef.com    # Sneaky
nmap -T2 hedef.com    # Polite
nmap -T3 hedef.com    # Normal (varsayılan)
nmap -T4 hedef.com    # Aggressive (önerilir, hızlı ağlarda)
nmap -T5 hedef.com    # Insane (çok hızlı, hata riski)

# Manuel hız ayarı
nmap --min-rate 5000 hedef.com         # Min 5000 paket/sn
nmap --max-retries 1 hedef.com         # Az tekrar
nmap --host-timeout 30s hedef.com      # Host başına süre
```

---

## 🌐 Ağ Taraması

```bash
# Canlı host keşfi
nmap -sn 192.168.1.0/24               # Ping sweep (port tarama yok)
nmap -sn 192.168.1.1-254
nmap -sn 10.0.0.0/8                   # Büyük ağ

# ARP ping (yerel ağ, çok hızlı)
sudo nmap -sn -PR 192.168.1.0/24

# Hedef listesinden oku
nmap -iL hedefler.txt
nmap -iL hedefler.txt -oA sonuclar

# Hariç tut
nmap 192.168.1.0/24 --exclude 192.168.1.1
nmap 192.168.1.0/24 --excludefile hariç.txt
```

---

## 🔒 Güvenlik Duvarı ve IDS Bypass

```bash
# Fragment paketler (eski firewall bypass)
sudo nmap -f hedef.com
sudo nmap -ff hedef.com               # 16 byte fragment

# Sahte kaynak IP (decoy)
sudo nmap -D RND:10 hedef.com         # 10 rastgele sahte IP
sudo nmap -D 192.168.1.50,192.168.1.60,ME hedef.com

# Yavaş tarama (IDS bypass)
nmap -T0 --scan-delay 10s hedef.com

# Farklı kaynak port
sudo nmap --source-port 53 hedef.com  # DNS portu gibi görün
sudo nmap --source-port 80 hedef.com

# MAC sahteciliği
sudo nmap --spoof-mac Apple hedef.com
sudo nmap --spoof-mac 00:11:22:33:44:55 hedef.com
```

---

## 🎯 Tam Pentest Tarama Akışı

```bash
# 1. Hızlı canlı host keşfi
sudo nmap -sn 192.168.1.0/24 -oG canli_hostlar.gnmap
grep Up canli_hostlar.gnmap | awk '{print $2}' > hedefler.txt

# 2. Hızlı port tarama (top 1000)
sudo nmap -sS -T4 --open -iL hedefler.txt -oA hizli_tarama

# 3. Tüm portları tara (açık bulunanları tam tara)
sudo nmap -sS -p- --min-rate 10000 -iL hedefler.txt -oA tam_tarama

# 4. Açık portlarda versiyon + script
sudo nmap -sV -sC -p 22,80,443,3389,445 -iL hedefler.txt -oA detayli

# 5. Zafiyet tarama
sudo nmap --script=vuln -p 22,80,443 hedef.com -oA zafiyet
```

---

## 🎯 Özet

```diff
+ sudo nmap -sS → SYN scan (en yaygın, root gerekli)
+ nmap -p- → Tüm 65535 portu tara
+ nmap -sV -sC → Versiyon + varsayılan scriptler
+ sudo nmap -A → Agresif: versiyon + OS + script + traceroute
+ nmap --script=vuln → Zafiyet tarama
+ -T4 → Hızlı tarama (güvenilir ağlarda)
+ -oA → Tüm formatlarda çıktı kaydet
+ --script=smb-vuln-ms17-010 → EternalBlue (MS17-010) kontrolü
```
