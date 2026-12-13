# x1x

## Kriptografik zaman kilidi

Kapsüller tarayıcıda AES-GCM ile şifrelenir. AES anahtarı drand tlock ile seçilen
gelecek beacon turuna kilitlenir; sunucu, notun düz metnini veya AES anahtarını
almaz. Turu geldiğinde anahtar drand'ın herkese açık beacon imzasıyla çözülebilir.

Tlock tarayıcı paketini oluşturmak için:

```bash
npm ci
npm run build
```

Dağıtımda `tlock.bundle.js` dosyası `index.html` ile birlikte sunulmalıdır.
Kapsül yedekleri yerel `kapsul.txt` dosyasında tutulur; kaybolursa geri alınamaz.
Eski sürüm kayıtları drand kilidi içermez ve otomatik olarak dönüştürülemez; yeni
kilit için orijinal nottan yeni kapsül oluşturulmalıdır.

Bu, saat dilimi veya bilgisayar saatine bağlı bir kilit değildir. Açılma drand
ağının hedef turuna bağlıdır (Quicknet yaklaşık 3 saniyede bir tur üretir).
Beacon gecikmesi açılmayı geciktirebilir. Tur yayımlandığında kapsül yedeğine
erişen herkes anahtarı çözebilir; bu sistem erişim kontrolü veya mutlak olarak
aşılamaz donanım tabanlı bir zaman kilidi değildir.
