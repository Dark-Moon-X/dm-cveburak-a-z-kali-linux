# 🌐 Ağ Temelleri

> Penetrasyon testçisinin bilmesi gereken ağ protokolleri, IP adresleme, port yapısı ve paket analizi.

---

## 📡 TCP/IP Modeli

```text
Katman 4 — Uygulama    : HTTP, FTP, SSH, DNS, SMTP
Katman 3 — Taşıma      : TCP, UDP
Katman 2 — İnternet    : IP, ICMP, ARP
Katman 1 — Ağ Erişimi  : Ethernet, Wi-Fi
```

---

## 🔌 TCP vs UDP

```text
TCP (Transmission Control Protocol):
  → Bağlantı yönelimli, güvenilir
  → 3-way handshake: SYN → SYN-ACK → ACK
  → HTTP, SSH, FTP, SMTP

UDP (User Datagram Protocol):
  → Bağlantısız, hızlı
  → DNS, DHCP, SNMP, VoIP

3-Way Handshake:
  Client ──── SYN ────────► Server
  Client ◄─── SYN-ACK ──── Server
  Client ──── ACK ────────► Server
  ════════ Veri transferi ════════
```

---

## 🔢 IP Adresleme

```text
IPv4: 32 bit, 4 oktet
  Özel: 10.x.x.x / 172.16-31.x.x / 192.168.x.x
  Loopback: 127.0.0.1

Subnet Mask:
  /24 → 255.255.255.0   → 254 host
  /25 → 255.255.255.128 → 126 host
  /30 → 255.255.255.252 → 2 host (P2P link)

CIDR Hesabı:
  192.168.1.0/24
  Network : 192.168.1.0
  Broadcast: 192.168.1.255
  Host Min : 192.168.1.1
  Host Max : 192.168.1.254
```

---

## 🚪 Önemli Port Numaraları

```text
21   → FTP       (Dosya transferi — cleartext)
22   → SSH       (Güvenli uzak erişim)
23   → Telnet    (Uzak erişim — cleartext, tehlikeli)
25   → SMTP      (Email gönderme)
53   → DNS       (TCP+UDP)
80   → HTTP      (Web)
110  → POP3      (Email alma)
135  → RPC       (Windows)
139  → NetBIOS   (Windows dosya paylaşımı)
143  → IMAP      (Email alma)
443  → HTTPS     (Şifreli web)
445  → SMB       (Windows dosya paylaşımı — EternalBlue!)
1433 → MSSQL     (Microsoft SQL)
3306 → MySQL
3389 → RDP       (Windows uzak masaüstü)
5432 → PostgreSQL
5900 → VNC       (Uzak masaüstü)
6379 → Redis
8080 → HTTP alt (web proxy, yönetim)
8443 → HTTPS alt
27017→ MongoDB
```

---

## 📦 Paket Yapısı

### Ethernet Frame

```text
┌──────────┬────────┬────────┬──────┬───────────┐
│ Dst MAC  │ Src MAC│  Type  │ Data │    FCS    │
│  6 byte  │ 6 byte │ 2 byte │46-1500│  4 byte  │
└──────────┴────────┴────────┴──────┴───────────┘
```

### IP Paketi (Pentest için kritik alanlar)

```text
TTL      : Her router'da 1 azalır (OS fingerprint için!)
           Windows: 128 | Linux: 64 | Cisco: 255
Protocol : 6=TCP, 17=UDP, 1=ICMP
```

---

## 🔍 Wireshark ile Paket Analizi

```bash
# Yakalama başlat
sudo wireshark &
sudo tcpdump -i eth0 -w yakalama.pcap

# Belirli filtreler
sudo tcpdump -i eth0 port 80
sudo tcpdump -i eth0 host 192.168.1.100
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'  # SYN paketleri

# tshark (Wireshark CLI)
tshark -r yakalama.pcap -Y "http"
tshark -r yakalama.pcap -Y "http.request.method == POST"
tshark -r yakalama.pcap -T fields -e ip.src -e http.host
```

### Wireshark Display Filtreleri

```text
http                          → HTTP trafiği
http.request.method == "POST" → POST istekleri
ip.addr == 192.168.1.100      → Belirli IP
tcp.port == 443               → Port 443
dns                           → DNS sorguları
ftp                           → FTP trafiği
tcp.flags.syn == 1            → SYN paketleri (port tarama tespiti)
http contains "password"      → İçerik arama
```

---

## 🔄 ARP (Address Resolution Protocol)

```text
IP → MAC çözümlemesi

ARP Request  (Broadcast): "192.168.1.1 kim?"
ARP Reply    (Unicast):   "Benim MAC'im: AA:BB:CC:DD:EE:FF"

ARP Tablosu:
arp -n
ip neigh show

ARP Spoofing:  # MITM saldırısı için
arpspoof -i eth0 -t 192.168.1.100 192.168.1.1
```

---

## 🌍 DNS (Domain Name System)

```bash
# DNS sorgulama
dig google.com
dig google.com A              # IPv4 adresi
dig google.com MX             # Mail sunucuları
dig google.com ANY            # Tüm kayıtlar
dig -x 8.8.8.8                # Reverse DNS

# Zone transfer denemesi (zafiyet!)
dig axfr @ns1.hedef.com hedef.com
host -t axfr hedef.com ns1.hedef.com
```

---

## 🎯 Özet

```diff
+ TCP = Güvenilir (3-way handshake), UDP = Hızlı (bağlantısız)
+ Port 445 (SMB) → EternalBlue gibi kritik açıklar
+ Port 3389 (RDP) → Brute-force ve credential spray hedefi
+ TTL değeri işletim sistemi tespitinde kullanılır
+ ARP Spoofing MITM saldırısının temel tekniğidir
+ DNS Zone Transfer başarılıysa tüm alt domainler açığa çıkar
+ tcpdump / Wireshark ağ trafiğini yakalar ve analiz eder
```
