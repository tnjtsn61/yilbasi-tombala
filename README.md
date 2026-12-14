# Yılbaşı Tombalası

Hesap, internet ya da kurulum gerektirmeyen bir Android tombala uygulaması.
Bir kişi sunucu olup torbadan sayı çeker; sayılar Türkçe sesli okunur.
Herkes kendi telefonunda numaralı bir kart açar. Sunucu oyun başında isimleri ve
kart numaralarını girer; çinko ve tombala her çekilişte kendiliğinden bulunur.

## Telefona kurma

1. Bu deponun **Releases** bölümünden en son `YilbasiTombalasi.apk` dosyasını indirin.
2. Dosyayı açın. Android "bilinmeyen uygulamalar" uyarısı verirse, dosyayı açtığınız
   uygulamaya (Chrome, Dosyalar, WhatsApp…) izin verin.
3. Kurulumdan sonra uygulama simgesinden açın.

APK dosyasını WhatsApp ile aileye de gönderebilirsiniz.

## Nasıl oynanır

- **Sunucu:** "Sunucuyum"u seçer. Oyun başlamadan "Oyuncular" bölümüne herkesin adını ve
  kart numarasını ekler, sonra "Torbadan çek"e basar. Ekranı TV'ye yansıtılabilir.
- **Oyuncu:** "Oyuncuyum"u seçer, kartının üstündeki 4 haneli numarayı sunucuya söyler
  ve okunan sayıları işaretler.
- Bir satır dolarsa 1. çinko, iki satır 2. çinko, kartın tamamı tombala.

## Geliştirme

Her `main` dalına gönderimde GitHub Actions APK'yı derleyip yeni bir sürüm olarak yayınlar.
Sayfanın kendisi `app/src/main/assets/index.html` dosyasındadır.
