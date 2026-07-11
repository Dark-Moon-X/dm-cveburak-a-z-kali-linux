# 🐉 Kali Giriş & Kurulum

> Kali Linux nedir, nasıl kurulur, ilk yapılandırma adımları ve güvenli lab ortamı oluşturma.

---

## 📖 Kali Linux Nedir?

Kali Linux, Offensive Security tarafından geliştirilen ve Debian tabanlı olan bir Linux dağıtımıdır. Penetrasyon testi, adli bilişim ve güvenlik araştırmaları için tasarlanmıştır.

```text
Geliştirici  : Offensive Security
Taban        : Debian
İlk Sürüm    : 2013 (BackTrack'in devamı)
Güncel Sürüm : Kali Linux 2024.x (rolling release)
Mimari       : amd64, arm64, armhf
Araç Sayısı  : 600+
```

---

## 🏗️ Kurulum Seçenekleri

```text
1. Bare Metal (Fiziksel makine)
   → En yüksek performans
   → Kablosuz kart tam desteği
   → Dikkat: Ana işletim sistemi yerine kurmayın

2. Sanal Makine (VM) — Önerilir
   → VMware Workstation / VirtualBox
   → Host OS'tan izole
   → Snapshot ile geri alma
   → Lab ortamı için ideal

3. WSL2 (Windows Subsystem for Linux)
   → Hızlı başlangıç
   → Kablosuz saldırı araçları çalışmaz
   → Hafif kullanım için

4. Live USB (Kalıcısız)
   → Sistem değişikliği bırakmaz
   → Forensics modu

5. Raspberry Pi / ARM
   → Taşınabilir pentest cihazı
   → Kali NetHunter (mobil)
```

---

## 💿 VMware / VirtualBox Kurulumu

### Hazır VM İndirme (Önerilen Yol)

```bash
# Offensive Security resmi VM'leri:
# https://www.kali.org/get-kali/#kali-virtual-machines

# VMware için: kali-linux-2024.x-vmware-amd64.7z
# VirtualBox için: kali-linux-2024.x-virtualbox-amd64.7z

# SHA256 doğrulama (indirdikten sonra)
sha256sum kali-linux-2024.x-vmware-amd64.7z
# Resmi sitedeki hash ile karşılaştır
```

### Önerilen VM Ayarları

```text
RAM      : Minimum 4 GB → Önerilen 8 GB
CPU      : Minimum 2 core → Önerilen 4 core
Disk     : Minimum 50 GB (thin provisioned)
Ağ       : NAT (internet) + Host-Only (lab ağı)
USB      : USB 3.0 (kablosuz kart için)
3D Hızl. : Kapalı (stabil çalışma için)
```

---

## 🖥️ İlk Açılış ve Temel Yapılandırma

```bash
# Varsayılan kimlik bilgileri (2022 sonrası)
Kullanıcı: kali
Parola   : kali

# Root şifresini ayarla
sudo passwd root

# Sistemi güncelle (her zaman ilk adım)
sudo apt update && sudo apt upgrade -y
sudo apt full-upgrade -y
sudo apt autoremove -y

# Türkçe klavye ayarı
sudo dpkg-reconfigure keyboard-configuration
# → Generic 105-key → Turkish → Turkish → No compose key

# Zaman dilimi
sudo timedatectl set-timezone Europe/Istanbul
timedatectl status

# Hostname değiştir
sudo hostnamectl set-hostname kali-lab
```

---

## 🔧 Temel Araç Grupları Kurulumu

```bash
# Kali meta paketleri
sudo apt install kali-linux-default      # Temel araçlar
sudo apt install kali-linux-large        # Geniş araç seti
sudo apt install kali-linux-everything   # Tüm araçlar (çok büyük)

# Belirli kategori paketleri
sudo apt install kali-tools-web          # Web güvenliği
sudo apt install kali-tools-wireless     # Kablosuz saldırı
sudo apt install kali-tools-forensics    # Adli bilişim
sudo apt install kali-tools-exploitation # Exploitation
sudo apt install kali-tools-passwords    # Parola kırma
sudo apt install kali-tools-sniffing-spoofing  # Ağ saldırıları

# Araç listesi görüntüle
kali-tweaks
```

---

## 🌐 Ağ Yapılandırması

```bash
# IP adresi görüntüle
ip addr show
ip route show

# Ağ arayüzü yönetimi
sudo ip link set eth0 up
sudo ip addr add 192.168.1.100/24 dev eth0

# DHCP ile IP al
sudo dhclient eth0

# MAC adresi değiştirme (anonimlik için)
sudo ip link set eth0 down
sudo macchanger -r eth0          # Rastgele MAC
sudo ip link set eth0 up

# DNS ayarla
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

---

## 🔒 SSH Servisi Yapılandırması

```bash
# SSH başlat
sudo systemctl start ssh
sudo systemctl enable ssh

# SSH yapılandırması
sudo nano /etc/ssh/sshd_config
# PermitRootLogin yes  (lab ortamında)
# PasswordAuthentication yes

sudo systemctl restart ssh

# Bağlantı testi
ssh kali@192.168.1.x
```

---

## 📦 Faydalı Ek Araçlar

```bash
# Metin editörleri
sudo apt install vim neovim gedit -y

# Terminal multiplexer
sudo apt install tmux screen -y

# Ağ araçları
sudo apt install net-tools curl wget git -y

# Python paket yöneticisi
sudo apt install python3-pip pipx -y

# Wordlist'ler
sudo apt install wordlists -y
sudo gzip -d /usr/share/wordlists/rockyou.txt.gz

# SecLists (kapsamlı wordlist koleksiyonu)
sudo apt install seclists -y
ls /usr/share/seclists/
```

---

## 🗂️ Kali Dizin Yapısı

```text
/usr/share/
├── wordlists/        → Parola listeleri (rockyou.txt vb.)
├── nmap/             → Nmap scriptleri ve veritabanı
├── metasploit-framework/ → Metasploit modülleri
├── exploitdb/        → Exploit veritabanı
├── seclists/         → Kapsamlı wordlist koleksiyonu
└── doc/              → Araç dokümantasyonları

/etc/
├── hosts             → Statik DNS
└── resolv.conf       → DNS sunucu

~/.msf4/              → Metasploit yapılandırma
~/.bash_history       → Komut geçmişi
```

---

## 🧪 Lab Ortamı Oluşturma

```text
Güvenli Lab Topolojisi:

[Kali Linux VM]          [Hedef VM'ler]
   Saldırgan         Metasploitable2, DVWA,
                      VulnHub makineleri,
                      HackTheBox VPN

Host-Only Network: 192.168.56.0/24
→ İnternetten izole, sadece VM'ler arası iletişim
```

```bash
# Metasploitable2 indirme (klasik hedef makine)
# https://sourceforge.net/projects/metasploitable/

# DVWA (Damn Vulnerable Web App) — Docker ile
docker pull vulnerables/web-dvwa
docker run -d -p 80:80 vulnerables/web-dvwa

# VulnHub makineleri
# https://www.vulnhub.com/

# HackTheBox / TryHackMe → VPN ile bağlan
sudo openvpn lab.ovpn
```

---

## 🎯 Sınav / Mülakat Notları

```diff
+ Kali varsayılan kullanıcı: kali / kali (2022+)
+ Root olarak çalışmak önerilmez — sudo kullan
+ apt update && apt upgrade her oturumda çalıştır
+ MAC değiştirmek için macchanger kullan
+ Host-Only ağ lab makineleri için izole ortam sağlar
+ /usr/share/wordlists/rockyou.txt en temel parola listesi
+ kali-tweaks araç gruplarını kolayca yönetir
+ SSH varsayılan kapalı — sudo systemctl start ssh
```

---

## 🎯 Özet

```diff
+ Kali Linux Offensive Security'nin pentest dağıtımıdır
+ VM kurulumu güvenli lab ortamı için en iyi seçenektir
+ İlk adım: apt update && apt upgrade
+ kali-linux-default çoğu ihtiyaç için yeterlidir
+ Host-Only ağ lab makinelerini internetten izole eder
+ rockyou.txt ve SecLists temel wordlist kaynakları
+ Lab için Metasploitable2 ve DVWA klasik hedef makinelerdir
```
