# 🔍 Adli Bilişim (Kali ile)

> Kali Linux üzerindeki adli bilişim araçları: disk imajlama, bellek analizi, artefakt inceleme ve delil toplama.

---

## 📖 Adli Bilişim Araçları (Kali)

```bash
# Kali adli bilişim meta paketi
sudo apt install kali-tools-forensics -y

# İçerdiği araçlar:
# Autopsy, bulk-extractor, chkrootkit, dc3dd, dcfldd
# extundelete, foremost, scalpel, sleuthkit
# volatility3, binwalk, exiftool, steghide
```

---

## 💿 Disk İmajlama

```bash
# dc3dd (dd'nin adli versiyonu)
sudo dc3dd if=/dev/sdb of=/media/imaj/delil.img hash=sha256 hlog=hash.txt

# dcfldd (hash + log)
sudo dcfldd if=/dev/sdb of=/media/imaj/delil.img \
  hash=sha256 hashlog=hash.log \
  errlog=hata.log status=on bs=4M

# ewfacquire (E01 format)
sudo ewfacquire /dev/sdb

# İmajı salt okunur bağla
sudo mount -o ro,loop delil.img /mnt/delil
```

---

## 🔍 The Sleuth Kit (TSK)

```bash
# Bölüm tablosu
mmls delil.img

# Dosya sistemi bilgisi
fsstat -o 2048 delil.img

# Dosya listesi (silinmiş dahil)
fls -r -o 2048 delil.img
fls -r -d -o 2048 delil.img     # Sadece silinmiş

# Dosya içeriği
icat -o 2048 delil.img 45 > kurtarilan_dosya

# Zaman çizelgesi
fls -r -m / -o 2048 delil.img > body.txt
mactime -b body.txt > timeline.txt
```

---

## 🧠 Bellek Analizi (Volatility 3)

```bash
# Volatility 3 kurulum
sudo apt install python3-volatility3 -y
# veya
pip3 install volatility3

# Temel analiz
python3 vol.py -f ram.raw windows.pslist
python3 vol.py -f ram.raw windows.netscan
python3 vol.py -f ram.raw windows.malfind
python3 vol.py -f ram.raw windows.hashdump

# Linux bellek
python3 vol.py -f ram.lime linux.pslist
python3 vol.py -f ram.lime linux.bash
python3 vol.py -f ram.lime linux.netstat
```

---

## 📦 Autopsy (GUI)

```bash
# Autopsy başlat
sudo autopsy &
# Tarayıcı: http://localhost:9999/autopsy

# Veya Autopsy 4+
autopsy
```

---

## 🗑️ Dosya Kurtarma

```bash
# Photorec
photorec delil.img

# Foremost
foremost -t all -i delil.img -o /kurtarilan/

# Scalpel
scalpel -o /kurtarilan/ delil.img

# extundelete (ext4)
extundelete /dev/sdb1 --restore-all
```

---

## 🔒 Hash Doğrulama

```bash
# İmaj bütünlüğü
md5sum delil.img
sha256sum delil.img

# Karşılaştır
echo "hash1 delil.img" | sha256sum -c

# md5deep (özyinelemeli)
md5deep -r /delil/dizin/ > hash_raporu.txt
```

---

## 🎯 Özet

```diff
+ dc3dd / dcfldd adli imajlama için dd'nin güçlendirilmiş versiyonları
+ TSK (The Sleuth Kit) komut satırında disk analizi için temel
+ Volatility 3 RAM analizinde endüstri standardı
+ Autopsy GUI tabanlı kapsamlı adli analiz platformu
+ foremost / scalpel silinen dosya kurtarmada etkili
+ Adli bilişimde orijinale dokunma — imaj üzerinde çalış
+ Her işlemde hash değeri al ve belgele
```
