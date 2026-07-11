# 📝 Raporlama & CTI

> Pentest raporu yazımı, CVSS skorlama, tehdit istihbaratı (CTI), MITRE ATT&CK haritalama ve profesyonel bulgu sunumu.

---

## 📖 Pentest Raporu Neden Önemli?

```text
Teknik bulgular ne kadar iyi olursa olsun,
anlaşılır raporlanmazsa değeri yoktur.

Rapor iki hedef kitleye hitap etmeli:
  Teknik Ekip  → Nasıl kırıldı, nasıl düzeltilir
  Yönetim      → İş riski nedir, ne kadar pahalı
```

---

## 🏗️ Pentest Raporu Yapısı

```text
1. Kapak Sayfası
   - Proje adı, tarih, gizlilik derecesi
   - Müşteri ve test firması bilgisi

2. Yönetici Özeti (1-2 Sayfa)
   - Genel risk seviyesi
   - Kritik bulgular özeti
   - En önemli 3 öneri

3. Metodoloji
   - Test kapsamı ve sınırları
   - Kullanılan yaklaşım (black/grey/white box)
   - Kullanılan araçlar

4. Teknik Bulgular
   - Her zafiyet için ayrı madde
   - CVSS skoru
   - Kanıt (ekran görüntüsü, komut çıktısı)
   - Düzeltme önerisi

5. Sonuç ve Öneriler

6. Ekler
   - Tam araç çıktıları
   - Hash değerleri
```

---

## 📊 CVSS Skorlama (v3.1)

```text
Base Score Metrikleri:

Saldırı Vektörü (AV):
  Network (N)    = 0.85  → Uzaktan istismar
  Adjacent (A)   = 0.62  → Yerel ağ
  Local (L)      = 0.55  → Lokal erişim
  Physical (P)   = 0.20  → Fiziksel erişim

Saldırı Karmaşıklığı (AC):
  Low (L)        = 0.77  → Kolay
  High (H)       = 0.44  → Zor

Ayrıcalık Gereksinimi (PR):
  None (N)       = 0.85  → Gereksiz
  Low (L)        = 0.62  → Düşük yetki
  High (H)       = 0.27  → Admin yetkisi

Kullanıcı Etkileşimi (UI):
  None (N)       = 0.85  → Gerekmez
  Required (R)   = 0.62  → Gerekir

Kapsam (S):
  Unchanged (U)  → Etki aynı sistem
  Changed (C)    → Diğer sistemleri etkiler

CIA Etkisi:
  None (N) = 0.00
  Low (L)  = 0.22
  High (H) = 0.56

Skor aralıkları:
  0.0       → None
  0.1-3.9   → Low
  4.0-6.9   → Medium
  7.0-8.9   → High
  9.0-10.0  → Critical

Örnek: EternalBlue (MS17-010)
  AV:N / AC:L / PR:N / UI:N / S:U / C:H / I:H / A:H
  CVSS: 9.8 — Critical
```

---

## 📋 Bulgu Şablonu

```markdown
## Bulgu #001 — EternalBlue (MS17-010) ile Uzaktan Kod Çalıştırma

**Risk Seviyesi:** Kritik (CVSS 9.8)
**CVE:** CVE-2017-0144
**Etkilenen Sistem:** 192.168.1.10 (WIN-SERVER-01)

### Açıklama
Windows SMBv1 servisindeki bellek yönetimi hatası, uzaktan kimlik
doğrulaması gerektirmeksizin SYSTEM yetkisiyle kod çalıştırılmasına
olanak tanımaktadır.

### Kanıt
\```
msf6> use exploit/windows/smb/ms17_010_eternalblue
msf6> set RHOSTS 192.168.1.10
msf6> run

[*] Started reverse TCP handler
[+] 192.168.1.10:445 - =-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
[+] VULNERABLE
meterpreter> getuid
Server username: NT AUTHORITY\SYSTEM
\```

### Etki
Saldırgan SYSTEM yetkisi elde ederek tüm sistem verilerine
erişebilir, arka kapı kurabilir ve lateral movement gerçekleştirebilir.

### Düzeltme Önerisi
1. MS17-010 güvenlik yamasını uygulayın (KB4012212)
2. SMBv1 protokolünü devre dışı bırakın
3. İç ağda 445/TCP portunu gerekli sistemler arasıyla kısıtlayın

### Referanslar
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2017-0144
- https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010
```

---

## 🗺️ MITRE ATT&CK Haritalama

```text
Tespit edilen TTP'leri ATT&CK matrisine yerleştir:

Initial Access:
  T1566.001 → Spearphishing Attachment (phishing ile ilk erişim)

Execution:
  T1059.001 → PowerShell
  T1204.002 → Malicious File (kullanıcı çalıştırdı)

Persistence:
  T1053.005 → Scheduled Task
  T1547.001 → Registry Run Keys

Privilege Escalation:
  T1055     → Process Injection
  T1078     → Valid Accounts

Defense Evasion:
  T1070.001 → Clear Windows Event Logs
  T1027     → Obfuscated Files

Credential Access:
  T1003.001 → LSASS Memory (Mimikatz)
  T1558.003 → Kerberoasting

Lateral Movement:
  T1021.001 → Remote Desktop Protocol
  T1021.002 → SMB/Windows Admin Shares

Exfiltration:
  T1041     → Exfiltration Over C2 Channel
```

---

## 🔍 Tehdit İstihbaratı (CTI)

```bash
# IOC sorgulama
# VirusTotal API
curl "https://www.virustotal.com/api/v3/ip_addresses/185.220.101.55" \
  -H "x-apikey: API_KEY"

# AbuseIPDB
curl -G https://api.abuseipdb.com/api/v2/check \
  --data-urlencode "ipAddress=185.220.101.55" \
  -H "Key: API_KEY" -H "Accept: application/json"

# AlienVault OTX
curl "https://otx.alienvault.com/api/v1/indicators/IPv4/185.220.101.55/general" \
  -H "X-OTX-API-KEY: API_KEY"

# Shodan
shodan host 185.220.101.55

# OSINT Framework
# https://osintframework.com/

# Abuse.ch - Malware takip
# https://bazaar.abuse.ch/
# https://feodotracker.abuse.ch/
# https://urlhaus.abuse.ch/
```

---

## 🛠️ Raporlama Araçları

```bash
# Dradis Framework (pentest raporu yönetimi)
sudo apt install dradis -y
dradis
# http://localhost:3000

# Faraday (işbirlikçi pentest platformu)
sudo apt install faraday -y

# Serpico (rapor üretici)
git clone https://github.com/SerpicoProject/Serpico

# Basit markdown raporu
cat > rapor.md << 'EOF'
# Pentest Raporu - Hedef Şirket
**Tarih:** 2024-06-15
**Test Eden:** Güvenlik Ekibi

## Yönetici Özeti
...
EOF

# PDF'e çevir
pandoc rapor.md -o rapor.pdf --pdf-engine=xelatex
```

---

## 🎯 Özet

```diff
+ Pentest raporu hem teknik ekibe hem yönetime hitap etmeli
+ CVSS 9.0+ kritik bulgular hemen bildirilmeli
+ Her bulgu için: Açıklama + Kanıt + Etki + Düzeltme
+ MITRE ATT&CK haritalama saldırı tekniklerini standartlaştırır
+ CTI araçları (VT, OTX, AbuseIPDB) IOC doğrulama için kritik
+ Dradis / Faraday işbirlikli pentest yönetimi sağlar
+ Ekran görüntüleri ve komut çıktıları güvenilirliği artırır
+ Risk seviyesi: Critical > High > Medium > Low > Informational
```
