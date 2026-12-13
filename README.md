# ToNote

## drand kriptografik zaman kilidi

Not tarayıcıda AES-256-GCM ile şifrelenir. Rastgele AES anahtarı `tlock-js`
kullanılarak gelecekteki bir drand Quicknet beacon turuna kilitlenir. `kapsul.txt`
şifreli notu ve tlock ile şifrelenmiş anahtar verisini içerir; açık anahtar
gösterilmez veya kullanıcıdan istenmez. Uygulama, hedef turun herkese açık beacon
imzası yayımlandıktan sonra anahtarı çözer.

Hedef tur yayımlandığında kapsül yedeğine erişen herkes notu açabilir. Bu,
kullanıcıya özel erişim kontrolü değildir. Normal kullanımda notun düz metni ve
açık AES anahtarı uygulama sunucusuna yüklenmez; güvenlik ayrıca cihaza sunulan
uygulama koduna ve drand eşik ağına bağlıdır.

Tlock tarayıcı paketini oluşturmak için:

```bash
npm ci
npm run build
```

Dağıtımda `tlock.bundle.js` dosyası `index.html` ile birlikte sunulmalıdır.
Kapsüller tarayıcıda saklanır; `kapsul.txt` yedeği tarayıcı verileri silinirse
veya başka cihazda kullanılacaksa gereklidir. Yedeği kaybedip yerel kayda da
erişemezsen kapsül kurtarılamaz.

Seçilen tarih, sonraki drand turuna eşlenir; ekranda gösterilen saat yaklaşık
zaman bilgisidir, kesin duvar saati garantisi değildir. Cihaz saatini değiştirmek
anahtarı açmaz. Açılma hedef drand turuna bağlıdır (Quicknet yaklaşık 3 saniyede
bir tur üretir); ağ veya beacon gecikmesi açılmayı erteleyebilir.

Önceki sürümlerin kayıtları drand kilidi içermez ve otomatik dönüştürülemez. Yeni
kilitli kapsül oluşturmak için özgün notu yeniden mühürleyin.
