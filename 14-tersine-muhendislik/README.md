# 🔬 Tersine Mühendislik

> Binary analiz, disassembly, debugging, Ghidra/Radare2 kullanımı ve CTF pwn/reversing teknikleri.

---

## 📖 Tersine Mühendislik Nedir?

```text
Derlenmiş bir programı kaynak koda çevirmeden
çalışma mantığını anlamak.

Amaçlar:
  Malware analizi      → Zararlı yazılım davranışı
  Lisans bypass        → (Yasal değil, bilgi amaçlı)
  CTF reversing        → Flag bul
  Zafiyet araştırması  → Buffer overflow, format string
  Protokol analizi     → Gizli protokolü anlamak
```

---

## 🔧 Temel Araçlar

```bash
# Dosya analizi
file program                     # Dosya türü
strings program                  # Yazdırılabilir stringler
objdump -d program               # Disassembly
readelf -a program               # ELF başlık bilgisi
ldd program                      # Bağlı kütüphaneler
strace ./program                 # Sistem çağrıları
ltrace ./program                 # Kütüphane çağrıları

# nm — Semboller
nm program
nm program | grep -i flag
nm program | grep " T "          # Fonksiyonlar
```

---

## 🔍 Ghidra (NSA, Ücretsiz)

```bash
# Ghidra başlat
ghidra &

# Temel akış:
# File → New Project → Shared/Non-Shared
# File → Import File → program
# Analysis → Auto Analyze → Tümünü seç → Analyze

# Pencereler:
# Program Trees  → Bölümler (.text, .data, .bss)
# Symbol Tree    → Fonksiyonlar, değişkenler
# Listing        → Disassembly görünümü
# Decompiler     → Pseudo-C kodu (çok değerli!)

# İpuçları:
# L     → Sembolü yeniden adlandır
# ;     → Yorum ekle
# Ctrl+F → İçerik ara
# X     → Cross-reference (kim çağırıyor)
# G     → Adrese git
```

---

## 🛠️ Radare2

```bash
# Başlat
r2 program
r2 -d program                    # Debug modunda

# Temel komutlar
[0x00400000]> aaa                # Analiz et (auto)
[0x00400000]> afl                # Fonksiyon listesi
[0x00400000]> s main             # main'e git
[0x00400000]> pdf                # Disassembly göster
[0x00400000]> VV                 # Görsel mod (CFG)
[0x00400000]> iz                 # String'leri listele
[0x00400000]> iE                 # Export'lar
[0x00400000]> /r flag            # "flag" string ara
[0x00400000]> db 0x400620        # Breakpoint koy
[0x00400000]> dc                 # Çalıştır (continue)
[0x00400000]> dr                 # Register'ları göster
[0x00400000]> px 64 @ rsp        # Stack'i göster
```

---

## 🐛 GDB + pwndbg

```bash
# Kurulum
sudo apt install gdb pwndbg -y

# Debug başlat
gdb ./program
gdb --args ./program arg1 arg2

# Temel komutlar
(gdb) run                        # Çalıştır
(gdb) break main                 # main'de dur
(gdb) break *0x400620            # Adrese breakpoint
(gdb) continue                   # Devam
(gdb) next                       # Sonraki satır (step over)
(gdb) step                       # İçine gir (step into)
(gdb) info registers             # Register'lar
(gdb) x/20x $rsp                 # Stack'i göster
(gdb) x/s 0x601040              # String göster
(gdb) disassemble main           # Disassemble
(gdb) set args "AAAA"            # Argüman ayarla

# pwndbg ek komutları
pwndbg> checksec                 # Güvenlik özellikleri
pwndbg> cyclic 200               # Pattern üret
pwndbg> cyclic -l 0x6161616c    # Offset bul
pwndbg> vmmap                   # Bellek haritası
```

---

## 💥 Buffer Overflow Temelleri

```bash
# Güvenlik özellikleri kontrol
checksec --file=./program
# RELRO / Stack Canary / NX / PIE / RPATH

# Crash tespiti
python3 -c "print('A'*100)" | ./program
python3 -c "print('A'*200)" | ./program

# Offset bulma
cyclic 200 > girdi.txt
gdb ./program
(gdb) run < girdi.txt
# Crash → EIP/RIP değerine bak
cyclic -l 0x61616168           # Offset = X

# Return address üzerine yaz
python3 -c "import sys; sys.stdout.buffer.write(b'A'*72 + b'\xca\xfe\xba\xbe')" | ./program
```

---

## 🐍 pwntools — CTF Exploit Yazma

```python
from pwn import *

# Bağlantı
p = process('./program')         # Lokal
p = remote('ctf.hedef.com', 1337) # Uzak

# Veri gönder / al
p.sendline(b'merhaba')
p.recvline()
p.recv(1024)
p.recvuntil(b'> ')

# Binary işlemleri
exe = ELF('./program')
print(hex(exe.symbols['win']))    # win() fonksiyon adresi

# ROP Chains
rop = ROP(exe)
rop.win()

# Shell al
p.interactive()
```

---

## 🏁 CTF Reversing Stratejisi

```bash
# 1. Dosya türü tespit
file program
strings program | grep -iE "flag|ctf|{|}"

# 2. Dinamik analiz (çalıştır ve gözlemle)
ltrace ./program
strace ./program
./program "test_input"

# 3. Statik analiz (Ghidra/Radare2)
# main fonksiyonunu bul
# String karşılaştırmaları ara (strcmp, memcmp)
# Şifreleme/decode rutinleri

# 4. Patch (gerekirse)
# Ghidra'da koşul atla
# Doğrudan doğru karşılaştırmayı yaz

# 5. Yaygın CTF teknikleri
strings program | grep "CTF{"
xxd program | grep -a "CTF"
python3 -c "
data = open('program','rb').read()
import re
flags = re.findall(b'CTF{[^}]+}', data)
print(flags)
"
```

---

## 🎯 Özet

```diff
+ strings program → Hızlı flag ve ipucu araması
+ Ghidra decompiler → Assembly'yi C'ye çevirir (çok değerli)
+ r2 + pdf → Fonksiyon disassembly
+ GDB + pwndbg → Dinamik debug ve exploit geliştirme
+ checksec → NX/Canary/PIE güvenlik bilgisi
+ cyclic → Buffer overflow offset tespiti
+ pwntools → Python ile CTF exploit scripti
+ ltrace/strace → Çalışırken sistem/kütüphane çağrılarını gözlemle
```
