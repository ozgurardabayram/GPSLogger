# GPS Logger TR Kullanma Kılavuzu

BasicAirData GPS Logger’ın resmi olmayan Türkçe sürümü (3.3.0-tr2) için kullanıcı kılavuzu

## 1. Bu uygulama ne işe yarar?

GPS Logger TR, telefonunuzun GPS sensörünü kullanarak konumunuzu ve gittiğiniz yolu kaydeden hafif bir iz kayıt uygulamasıdır. Yürüyüş, bisiklet, koşu, tekne, araç ya da uçuş gibi her türlü yolculuğu kaydedebilir, kaydettiğiniz izleri GPX, KML ve TXT biçiminde dışa aktarabilir ve başka uygulamalarla paylaşabilirsiniz.

Bilmeniz gereken temel özellikler:

- **Çevrimdışı çalışır.** Uygulamanın içinde harita yoktur. İzlerinizi harita üzerinde görmek için yüklü bir GPX/KML görüntüleyiciyi kullanırsınız.
- **Arka planda kayıt yapar.** Ekran kapalıyken de iz kaydını sürdürebilir (pil ayarlarının uygun olması gerekir, bkz. Bölüm 2).
- **Not ekleyebilirsiniz.** Kayıt sırasında bir noktaya kısa açıklama ekleyebilirsiniz.
- **Konum verileri cihazınızda kalır.** Uygulama konumunuzu ağ üzerinden göndermez.

> Bu sürüm, BasicAirData GPS Logger’ın resmi olmayan bir Türkçeleştirmesidir. BasicAirData ile bağlantılı değildir ve onlar tarafından onaylanmamıştır. Orijinal uygulama ile aynı telefonda yan yana kurulabilir.

## 2. Kurulum ve ilk açılış

### 2.1 APK’yı kurma

1. Telefonunuzun tarayıcısında şu adresi açın: `https://github.com/ozgurardabayram/GPSLogger/releases`
2. En son sürümün altındaki `GPSLogger-TR.apk` dosyasına dokunup indirin.
3. İndirilen dosyaya dokunun. Android “bilinmeyen kaynaklardan kurulum” izni isterse, tarayıcınız ya da dosya yöneticiniz için izin verin.
4. **Kur**’a dokunun. Kurulum bitince ana ekranda **GPS Logger TR** simgesi görünür.

Orijinal GPS Logger yüklüyse sorun olmaz, iki uygulama ayrı ayrı çalışır. Ancak ikisini aynı anda kayıtta tutmak pil tüketimini artırır ve izlerin karışmasına yol açabilir. Aynı anda yalnızca birini kullanmanız önerilir.

### 2.2 Konum izni

Uygulamayı ilk açtığınızda konum izni isteyecektir. **Uygulamayı kullanırken** ya da **Her zaman izin ver** seçeneğini seçin. İzin verilmezse ana ekranda şu uyarıyı görürsünüz: “Uygulama konuma erişemiyor”. İzni sonradan vermek için Android Ayarları’ndan uygulamanın izinlerine girip konumu açın.

### 2.3 Arka planda çalışması için pil ayarı

Ekran kapalıyken iz kaydı kesiliyorsa, Android pil tasarrufu uygulamayı durduruyordur. Şunları kontrol edin:

1. Android **Ayarlar > Uygulamalar > GPS Logger TR > Pil** bölümüne girin.
2. **Arka plan etkinliğine** izin verin.
3. Pil kullanımını **Optimize edilmemiş** (kısıtlanmamış) olarak seçin.

Uygulama bu konuda uyarı verirse (“Uygulama arka planda çalışamıyor”), uyarıya dokunarak doğrudan sistem ayarlarına gidebilirsiniz. Kayıt sırasında uygulama sistem tarafından kapatılırsa, yeniden açtığınızda “Uygulama, arka planda kayıt sırasında sonlandırıldı” iletisi gösterilir ve **Ayarları Aç** düğmesi sizi ilgili ekrana götürür.

### 2.4 GPS sensörünün açık olması

“GPS devre dışı” uyarısı görürseniz telefonunuzun konum hizmeti kapalı ya da yalnızca ağ tabanlı konum yöntemine ayarlı olabilir. Uyarıya dokunun, sistem ayarlarında konum hizmetini açın ve konum yöntemini GPS sensörünü kullanan bir seçeneğe (“Yüksek doğruluk” ya da “Yalnızca cihaz”) getirin.

## 3. Ekranın genel yapısı

Uygulamada üç sekme vardır:

| Sekme | Ne gösterir |
| --- | --- |
| **GPS Konumu** | Anlık konum bilgisi: enlem, boylam, yükseklik, hız, yön, doğruluk, zaman ve uydular |
| **İz** | Kaydedilmekte olan geçerli izin istatistikleri |
| **İz Listesi** | Daha önce kaydedilmiş izler |

Ekranın altında kayıt düğmeleri bulunur (bkz. Bölüm 5). Sağ üstteki menüden **Ayarlar**, **Hakkında**, **Çevrimiçi yardım** ve **Kapat** seçeneklerine ulaşırsınız.

## 4. GPS Konumu sekmesi

Bu sekme, o anda GPS’ten alınan verileri gösterir.

| Alan | Anlamı |
| --- | --- |
| **Enlem / Boylam** | Konumunuzun koordinatları |
| **Yükseklik** | Deniz seviyesinden yükseklik (bkz. Bölüm 9.3, EGM96 düzeltmesi) |
| **Hız** | Anlık hızınız |
| **Yön** | Gittiğiniz yön; derece olarak ya da ana yönlerle (K, KD, D, GD, G, GB, B, KB ve ara yönler) gösterilir |
| **Doğruluk** | Konumun tahmini hata payı. Küçük sayı daha iyi doğruluk demektir |
| **Zaman** | GPS saati |
| **Uydular** | Bağlanılan uydu sayısı |

Koordinatlara dokunmak, koordinatları panoya kopyalar (“Koordinatlar panoya kopyalandı” iletisi görünür). Başka bir uygulamaya yapıştırarak paylaşabilirsiniz.

### Durum iletileri

- **GPS aranıyor:** Uydu sinyali henüz bulunamadı. Açık bir alana çıkın ve bekleyin.
- **Sinyal sabitleniyor:** Sinyal bulundu, doğruluk iyileşiyor.
- **GPS erişilemiyor / devre dışı / hizmet dışı:** Konum hizmeti kapalı ya da kullanılamıyor (bkz. Bölüm 2.4).

İlk GPS bağlantısı, özellikle telefonu uzun süre kapalı tuttuysanız ya da bina içindeyseniz, bir dakika veya daha fazla sürebilir. Binaların içinde ve yüksek yapıların arasında sinyal zayıflar.

## 5. İz kaydetme

Ana ekranın altındaki düğmelerle kaydı yönetirsiniz.

| Düğme | İşlevi |
| --- | --- |
| **Kaydet** | İz noktalarını kaydetmeye başlar |
| **Duraklat** | Kaydı geçici olarak duraklatır |
| **Not Ekle** | Bulunduğunuz noktaya bir açıklama ekler |
| **Durdur** | Kaydı durdurur |
| **Kilitle / Kilidi Aç** | Alt çubuğu kilitler; cebinizde yanlışlıkla dokunmayı önler |

Alt çubuk kilitliyken düğmelere dokunursanız “Alt çubuk kilitli” iletisi görürsünüz.

### Adım adım ilk iz kaydınız

1. **GPS Konumu** sekmesinde GPS sinyalinin bulunduğundan emin olun (uydu sayısı görünür, doğruluk makul bir değerde olur).
2. **Kaydet**’e basın.
3. Yolculuğunuz boyunca telefonu cebinizde ya da araçta taşıyabilirsiniz. Ekranı kapatabilirsiniz (pil ayarı için bkz. Bölüm 2.3).
4. Bitirince **Durdur**’a basın.
5. İz kaydını sonlandırmak istediğinizde **İzi Sonlandır** seçeneğini kullanın. İz, **İz Listesi**’ne kaydedilir (“İz, iz listesine kaydedildi” iletisi görünür).

GPS sinyali bulunmadan **Kaydet**’e basarsanız kayıt, sinyal bulunduğunda başlar (“GPS sinyali bulunduğunda kayıt başlayacak” iletisi).

Uygulamayı kayıt sürerken kapatmaya çalışırsanız, geçerli izi şimdi sonlandırmak isteyip istemediğiniz sorulur.

## 6. İz sekmesi

**İz** sekmesi, kaydedilmekte olan izin canlı istatistiklerini gösterir:

| Alan | Anlamı |
| --- | --- |
| **İz** | İzin numarası |
| **Süre** | Toplam kayıt süresi |
| **Maks. Hız / Ort. Hız** | En yüksek ve ortalama hız |
| **Mesafe** | Katedilen toplam mesafe |
| **Genel Yön** | Başlangıç ve bitiş arasındaki genel yön |
| **Yükseklik Farkı** | Toplam yükseklik değişimi |

İz boşken “Yeni İz” yazar ve kayda başlamak ya da not eklemek için alt düğmeleri kullanmanız önerilir. Ortalama hız, ayarlardaki **İz İstatistikleri** seçeneğine göre hesaplanır (Bölüm 9.2).

Sekmede **Not** ve **İz Noktaları** sayıları da görünür.

## 7. Not ekleme

Bir yer ya da olay işaretlemek istediğinizde:

1. **Not Ekle** düğmesine basın.
2. Açılan pencerede açıklamayı yazın (“Açıklamayı girin”).
3. **Ekle**’ye basın.

Not, o andaki konumunuzla birlikte iz dosyasına eklenir. Hızlı not için **Not Ekle** düğmesine uzun basmak, açıklama sormadan hızlıca bir not ekler (bu özellik uygulamanın 3.1.4 sürümünde eklenmiştir).

## 8. İz Listesi

Kaydettiğiniz izler **İz Listesi** sekmesinde kartlar olarak listelenir. Her kartta uzunluk, süre, yükseklik farkı, maksimum ve ortalama hız, nokta sayısı ve not sayısı gösterilir.

### 8.1 Bir iz üzerinde işlemler

Bir ize dokunduğunuzda üstte işlem simgeleri belirir:

| İşlem | Açıklaması |
| --- | --- |
| **Dışa Aktar** | İzi seçili biçimlerde cihazdaki dışa aktarma klasörüne yazar |
| **Görüntüle** | İzi yüklü bir GPX/KML görüntüleyicide açar. Görüntüleyici yoksa bu simge görünmez |
| **Paylaş** | İzi e-posta, bulut depolama gibi uygulamalarla paylaşır |
| **Sil** | Seçili izi siler. Silmeden önce onay sorulur |
| **Ayrıntıları düzenle** | İzin adını, açıklamasını ve etkinlik türünü düzenler |

### 8.2 Birden fazla iz seçme

- Tek bir ize dokunarak seçin.
- Bir aralığı seçmek için aralığın ilk izine dokunun, sonra son ize uzun basın. Aradaki tüm izler seçilir.

Görüntüle işlemi yalnızca tek bir iz seçiliyken kullanılabilir.

### 8.3 Etkinlik türleri

İzin ayrıntılarını düzenlerken bir etkinlik türü atayabilirsiniz: **Spor**, **Su ve Kar**, **Hava**, **Tekerlekli** ve **Diğer** kategorileri altında çeşitli simgeler bulunur.

## 9. Ayarlar

**Menü > Ayarlar** ekranı beş bölümden oluşur.

### 9.1 Arayüz

| Ayar | Açıklaması |
| --- | --- |
| **Ekranı Açık Tut** | Ekran kapanmaz. Pil daha hızlı tükenir |
| **Renk Teması** | Koyu ya da açık tema |
| **Ondalık Koordinatları Göster** | Koordinat kesirli kısmını ondalık gösterimle sunar |
| **GPS Zamanını Yerel Saat Diliminde Göster** | Küresel GPS zamanı yerine yerel saat |
| **Yönleri şu şekilde göster** | Kuzeyden doğuya derece ya da ana yönler |
| **Ölçü Sistemi** | Metrik, İngiliz (Imperial) ya da Havacılık/Denizcilik |
| **Hızları şu birimde göster** | Seçili sisteme uygun hız birimi |
| **Yerel Dışa Aktarma Klasörü** | Dışa aktarılan dosyaların kaydedileceği klasör |
| **İz Görüntüleyici** | Hangi uygulamanın izleri açacağı. “Her Seferinde Sor” seçeneği vardır |

İz görüntüleyici olarak kullanılacak bir GPX/KML uygulaması yüklü değilse “Yüklü GPX/KML görüntüleyici yok” uyarısı görünür. Play Store’dan bir GPX görüntüleyici yükleyebilirsiniz.

### 9.2 İz kaydı

| Ayar | Açıklaması |
| --- | --- |
| **Mesafe Filtresi** | Belirli bir mesafe katedilmeden yeni nokta kaydetmez. Devre dışı bırakılabilir |
| **Aralık Filtresi** | Belirli bir süre geçmeden yeni nokta kaydetmez. Devre dışı bırakılabilir |
| **GPS Güncelleme Aralığı** | Mümkün olan en kısa, 1 saniye (en iyi doğruluk), 2 saniye ya da 3 saniye (daha az doğru) |
| **İz İstatistikleri şuna göre** | İstatistikler toplam süreye ya da hareket süresine göre hesaplanır |

Filtreler, uzun kayıtlarda dosya boyutunu ve pil kullanımını azaltmaya yarar. Hızlı hareket eden araçlarda 1 saniyelik güncelleme daha ayrıntılı iz verir.

### 9.3 Yükseklik düzeltmeleri

- **EGM96 Düzeltmesi:** NGA Dünya Geoid Modeli’ne dayalı otomatik yükseklik düzeltmesidir. GPS’in verdiği elipsoidal yüksekliği deniz seviyesine göre yüksekliğe çevirir. İlk kez açtığınızda yaklaşık 2028 kB’lık geoid yükseklik dosyası internetten indirilir. Bu dosya konum bilginizi göndermez. İnternet erişimi yoksa orijinal projenin sitesinde dosyayı elle kurma kılavuzu bulunur.
- **Manuel Düzeltme:** Yüksekliğe sabit bir sapma (offset) eklemenizi sağlar. Tanımlı bir sapma yoksa “Sapma tanımlanmadı” yazar.

### 9.4 Dışa aktarma

| Ayar | Açıklaması |
| --- | --- |
| **İzleri TXT olarak dışa aktar** | Düz metin, virgülle ayrılmış değerler |
| **İzleri KML olarak dışa aktar** | Keyhole Markup Language (v.2.2). Google Earth gibi uygulamalarda kullanılır |
| **İzleri GPX olarak dışa aktar** | Standart GPS Değişim Biçimi. Çoğu harita ve spor uygulaması destekler |
| **GPX Standardı Sürümü** | GPX 1.0 ya da GPX 1.1 |
| **KML Yükseklik Modu** | Mutlak ya da Zemine İzdüşümlü |

İpucu: Google Earth’te iziniz kırık ya da yer altında görünüyorsa, KML Yükseklik Modu’nu **Zemine İzdüşümlü** yapın.

### 9.5 Yedekleme ve geri yükleme

- **İz Listesini Yedekle:** Tüm izlerinizi tek bir ZIP dosyası olarak kaydeder.
- **İz Listesini Geri Yükle:** ZIP dosyasından iz listesini yükler. Dikkat: Bu işlem mevcut iz listenizin üzerine yazar ve mevcut tüm izler kaybolur. Uygulama devam etmeden önce onay ister.

Yedeği yerel bir klasöre ya da bulut hizmetinize kaydedebilirsiniz. Yedekleme ve geri yükleme, bir iz kaydedilirken yapılamaz.

Telefon değiştirirken ya da uygulamayı silmeden önce yedek almanızı öneririz.

## 10. İzleri dışa aktarma ve paylaşma

İki yol vardır:

- **Dışa Aktar:** Dosyaları cihazınızdaki dışa aktarma klasörüne yazar. “İzler ‘…’ klasörüne aktarıldı” iletisi klasörün adını gösterir. Hangi biçimlerin (GPX, KML, TXT) yazılacağını Ayarlar’daki dışa aktarma bölümü belirler.
- **Paylaş:** Seçili izi, Ayarlar’da etkin olan biçimlerde başka bir uygulamaya gönderir.

Dosya yazılamazsa “Dosya yazılamadı” iletisi çıkar. Bu durumda dışa aktarma klasörünün seçili ve yazılabilir olduğundan emin olun.

## 11. Sık karşılaşılan sorunlar

**GPS sinyali bulamıyor.** Telefonu yeniden başlatın, açık bir alana çıkın ve tekrar deneyin. Çoğu durumda yeniden başlatma sorunu çözer.

**“GPS devre dışı” yazıyor ama konum açık.** Konum yöntemi “Pil tasarrufu” modunda olabilir, bu mod Wi-Fi ve mobil ağla konum tahmin eder ve GPS’i açmaz. Konum yöntemini “Yalnızca cihaz” ya da “Yüksek doğruluk” yapın.

**Ekran kapanınca kayıt duruyor.** Pil optimizasyonu ve arka plan kısıtlamasını kapatın (Bölüm 2.3).

**İzimi göremiyorum.** İz Listesi sekmesinden ize dokunun. Üstte bir göz simgesi ya da yüklü görüntüleyici simgesi çıkar. Hiç simge yoksa telefonunuza bir GPX/KML görüntüleyici yükleyin.

**Google Earth’te iz kırık görünüyor.** KML Yükseklik Modu’nu “Zemine İzdüşümlü” yapın.

**İndirme hatası.** EGM96 dosyası indirilemezse “İndirme başarısız. Daha sonra tekrar deneyin” iletisi görünür. İnternet bağlantınızı kontrol edip yeniden deneyin.

**Uygulama orijinalle çakışıyor.** Bu sürümün uygulama kimliği orijinalden farklıdır, birlikte kurulabilirler. İkisini birden kayıtta tutmayın.

**Çeviri hatası ya da yanlış yazım buldum.** Uygulamanın GitHub sayfasında (`github.com/ozgurardabayram/GPSLogger`) bir sorun (issue) açabilirsiniz.

## 12. Gizlilik, lisans ve kaynak kodu

- **Gizlilik:** Uygulama konum verilerinizi ağ üzerinden göndermez, izleriniz cihazınızda kalır. Yalnızca EGM96 düzeltmesini açarsanız yükseklik modeli dosyası internetten indirilir. Paylaş özelliğini kullandığınızda dosyayı sizin seçtiğiniz uygulamaya siz göndermiş olursunuz.
- **Lisans:** GNU Genel Kamu Lisansı sürüm 3 (GPL v3). Programı özgürce kullanabilir, inceleyebilir, değiştirebilir ve dağıtabilirsiniz.
- **Orijinal proje:** BasicAirData GPS Logger, `https://github.com/BasicAirData/GPSLogger` ve `https://www.basicairdata.eu` adreslerinde yer alır. Resmi sürüm için orijinal projeyi ya da Google Play’deki uygulamayı kullanın.
- **Bu sürümün kaynak kodu:** `https://github.com/ozgurardabayram/GPSLogger`

---

Bu kılavuz, uygulamanın arayüz metinlerine ve BasicAirData’nın yayımladığı bilgilere dayanarak hazırlanmıştır. Ekranlardaki küçük farklar sürüme ve Android’in kendi arayüzüne göre değişebilir.
