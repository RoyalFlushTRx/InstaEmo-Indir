# InstaEmo

**Hikayeni kim izledi, kim izleyip kayboldu, kim seni geri takip etmiyor? Hepsi tek sayfada, kendi bilgisayarında.**

![InstaEmo'nun Özet sayfası (örnek veriler)](docs/ekran/ozet.png)

InstaEmo, Instagram hikayelerini kimlerin izlediğini, ne zaman izlediğini, izleyici listenden sonradan
kaybolanları (seni engellemiş ya da hesabını kapatmış olabilirler) ve seni geri takip etmeyenleri gösteren bir
Chrome eklentisidir. Kendi bilgisayarında, kendi Chrome'unda çalışır; istersen paneli telefonundan bir uygulama
gibi de açarsın. Yukarıdaki görüntü demo modundandır: içindeki kişiler uydurmadır.

**[İndir: en yeni sürüm](../../releases/latest)** · [Sürüm notları](GUNCELLEMELER.md)

> [!WARNING]
> **Kurmadan önce oku**
>
> - InstaEmo **resmi bir Instagram ürünü değildir**; Instagram ya da Meta ile bir bağlantısı yoktur.
> - Bu tür otomatik araçlar Instagram'ın **kullanım koşullarına aykırı sayılabilir**.
> - Instagram, böyle bir araç kullanan **hesabını kısıtlayabilir**, bir süre bekletebilir ya da kapatabilir.
>   Kullanma kararı ve sorumluluğu sana aittir.
> - "Seni engellemiş olabilir" gibi sonuçlar **tahmindir**; kesin değildir.
> - Verilerin senin bilgisayarında kalır. Şifreni InstaEmo'ya yazmazsın; girişi Instagram'ın kendi sayfasında
>   yaparsın.

**İçindekiler**

- [Kurulum](#kurulum): indir, Chrome'a yükle, Instagram'a bağlan
- [Telefonuna bağla](#telefonuna-bağla)
- [Üç kullanım şekli](#üç-kullanım-şekli): kendi bilgisayarın, arkadaşının ana bilgisayarı, kendi ana bilgisayarın
- [Ev dışından kullanmak](#ev-dışından-kullanmak)
- [Ekran görüntüleri](#ekran-görüntüleri)
- [Ne işe yarar](#ne-işe-yarar)
- [Güncelleme](#güncelleme) · [Kaldırma](#kaldırma)
- [Gizlilik ve uyarılar](#gizlilik-ve-uyarılar)
- [Sık sorulanlar](#sık-sorulanlar)

## Kurulum

**İndir:** [Releases](../../releases/latest) sayfasını aç ve en yeni sürümün altındaki **`InstaEmo-12.0.0.zip`**
dosyasını indir (sürüm ilerledikçe dosyanın adındaki sayı değişir; her zaman en üstteki `InstaEmo-….zip`
dosyasını al).

**Gerekenler**

- **Windows** bilgisayar. Paketteki yardımcı dosyalar (`.bat`) Windows içindir.
- **Chrome 120** ya da daha yenisi (Chrome'da: Ayarlar → Chrome hakkında).
- Bir Instagram hesabı.
- Paneli telefonda da açmak istersen: **Python 3.8** ya da daha yenisi (<https://www.python.org/downloads/>;
  kurarken **"Add python.exe to PATH"** kutusunu işaretle). Yalnızca bilgisayarda kullanacaksan Python gerekmez.
  Python'a ek bir şey kurman gerekmez.

**Adım adım**

1. İndirdiğin `InstaEmo-….zip` dosyasına sağ tıkla → **Tümünü ayıkla**.
2. Çıkan klasörün içindeki **`InstaEmo`** klasörünü kalıcı bir yere taşı (örneğin `Belgeler\InstaEmo`).
   Bu klasörü sonra **taşıma ve silme**: Chrome eklentiyi buradan çalıştırır.
3. Chrome'da adres çubuğuna `chrome://extensions` yaz ve Enter'a bas.
4. Sağ üstteki **Geliştirici modu** anahtarını aç.
5. **Paketlenmemiş öğe yükle** düğmesine bas ve az önce taşıdığın `InstaEmo` klasörünü (içinde
   `manifest.json` olan klasör) seç.
6. "InstaEmo" listede görünür. Araç çubuğundaki yapboz simgesinden InstaEmo'yu **sabitle**.
7. **Kurulum sayfası** kendiliğinden açılır. Dört kısa adımı var:
   1. **Instagram'a giriş yap.** Düğme Instagram'ı açar; girişi orada, Instagram'ın kendi sayfasında yaparsın.
      Chrome'da Instagram zaten açıksa bir şey yapmana gerek yok. Sayfa önce "Giriş görüldü, Instagram'a
      bağlanılıyor…", sonra "@kullanıcı olarak bağlandı" yazar. Henüz hiç hikaye paylaşmadıysan adın yerine
      "Instagram'a bağlandı. Hesap adın, ilk hikayeni paylaştığında burada görünür." yazar; bu da giriş tamam
      demektir.
   2. **Bilgisayar açık kalsın.** InstaEmo sadece bu bilgisayar ve Chrome açıkken izler. "Bilgisayar uyumasın"
      anahtarı bilgisayarın kendiliğinden uyumasını engeller; kapağı kapatırsan bilgisayar yine uyur.
   3. **Telefon (isteğe bağlı).** İstemiyorsan **Atla**. İstiyorsan aşağıda: *Telefonuna bağla*.
   4. **Hazır.** Özet sayfası açılır.

![Kurulum sayfası: dört kısa adım (örnek)](docs/ekran/kurulum.png)

İlk okuma kendiliğinden başlar: önce yayındaki hikayelerin ve izleyicileri, ardından takip listelerin. Hesabının
büyüklüğüne göre birkaç dakika ile birkaç saat arası sürebilir. Bir şeye basmana gerek yok.

Chrome her açılışta "Geliştirici modundaki uzantıları devre dışı bırak" diye sorabilir; InstaEmo'nun çalışması
için eklenti açık kalmalı.

Paketin içindeki `README.md` dosyası her şeyin uzun anlatımıdır (sorun giderme dahil). Takıldığın yerde ona bak.

## Telefonuna bağla

Paneli telefonunda bir uygulama gibi açabilirsin. Telefona bir uygulama indirmen gerekmez. Veriler yine
bilgisayarında kalır; telefon onları bilgisayarında çalışan küçük InstaEmo sunucusundan okur.

**Gerekenler:** bilgisayar açık, Chrome açık, bilgisayarda Python kurulu; telefon ve bilgisayar **aynı Wi-Fi'da**
(misafir ağı olmaz).

1. InstaEmo klasöründeki **`InstaEmo Sunucu.bat`** dosyasına çift tıkla. Siyah bir pencere açılır ve "InstaEmo
   sunucusu çalışıyor." yazar. Pencere açık kaldığı sürece sunucu çalışır; küçültebilirsin, kapatma.
   Windows ilk seferde mavi bir **"Windows kişisel bilgisayarınızı korudu"** penceresi ya da "Yayımcı
   doğrulanamadı" uyarısı gösterebilir, çünkü dosya internetten indirildi: **Ek bilgi** → **Yine de çalıştır**'a
   (ya da **Çalıştır**'a) bas. Aynı uyarı paketteki öteki `.bat` dosyalarında da birer kez çıkabilir.
2. Windows güvenlik duvarı sorarsa **iki kutuyu da** (Özel ağlar ve Ortak ağlar) işaretle ve **Erişime izin
   ver**'e bas.
3. Bilgisayardaki panelde **Ayarlar → Telefon** bölümünü aç. Bir **QR kod** ve 6 haneli bir **PIN** görünür.
4. Telefonun kamerasını QR koda tut ve çıkan bağlantıya dokun. Panel tarayıcıda açılır.
5. **Ana Ekrana ekle.** iPhone'da Safari'de **Paylaş** düğmesi (bazı iPhone'larda önce **•••**) → **Ana Ekrana
   Ekle** → **Ekle**. Android'de Chrome menüsü → **Ana ekrana ekle**.
6. Bundan sonra paneli Ana Ekrandaki **InstaEmo** simgesiyle aç. PIN sorarsa Ayarlar'da gördüğün PIN'i yaz.

![Ayarlar → Telefon: QR kod, PIN ve adımlar (örnek; adres ve kod uydurmadır)](docs/ekran/telefon-ayari.png)

Bilmen gerekenler:

- Bu yolla eklenen simge **sadece ev Wi-Fi'ında** açılır. Dışarıda da kullanmak için aşağıda: *Ev dışından
  kullanmak*.
- Bu simge bilgisayarının o günkü ev adresine bağlıdır. **Modem yeniden başlarsa adres değişebilir ve simge
  açılmaz olur.** Bozulmadı: bilgisayarda Ayarlar → Telefon'daki QR kodu yeniden okut, eski simgeyi sil,
  yenisini ekle. (İnternet adresiyle eklenen simgede bu olmaz.)
- **Telefona bildirim** yalnızca şifreli internet adresinden (https) eklenen simgede açılabilir; ev Wi-Fi
  adresinde açılamaz. Yani önce *Ev dışından kullanmak* adımlarını yapman gerekir. Sonra telefonda **Ayarlar →
  Bu telefon → Bildirimleri aç**'a dokun. iPhone'da iOS 16.4 ya da daha yenisi gerekir.
- Bilgisayar kapalıyken ya da uyurken telefon, bilgisayarın gönderdiği son verileri gösterir; yeni izleyenleri
  göremez.
- Telefon ancak QR koddaki gizli anahtarla (evde PIN ile de) girebilir. Telefonunu kaybedersen bilgisayarda
  **Ayarlar → Telefon → Telefonları çıkış yaptır**'a bas; QR kod ve PIN değişir.
- Sunucu Windows açılınca kendiliğinden başlasın istersen `InstaEmo Başlangıçta Aç.bat` dosyasına bir kez çift
  tıkla. Vazgeçmek için `InstaEmo Başlangıçtan Kaldır.bat`. Chrome'u yine sen açarsın.
- Bakış aralıkları, Instagram bağlantısı, yedekten yükleme, verileri silme ve Instagram'da işlem yapan her şey
  sadece bilgisayardan yapılır.

## Üç kullanım şekli

**a) Kendi bilgisayarın (önerilen).** Yukarıdaki adımlarla InstaEmo'yu kendi bilgisayarına kurarsın. Instagram
oturumun başka kimsenin bilgisayarından geçmez, verilerin kendi diskinde durur.

- Sınırı: InstaEmo sadece **bilgisayar ve Chrome açıkken** izler. Bilgisayar kapalıyken olanları sonradan
  eksik görür ya da hiç göremez.

**b) Bir arkadaşının ana bilgisayarına bağlanmak.** Hep açık duran bir bilgisayarın yoksa, InstaEmo kurulu bir
arkadaşının bilgisayarını kullanabilirsin. O bilgisayara "ana bilgisayar" diyoruz. Senin bir şey indirmen
gerekmez.

1. Arkadaşının bilgisayarına gidersin. O sana Chrome'da **ayrı bir profil** açar ve InstaEmo'yu o profile yükler.
2. O profilde Instagram'a **kendin** girersin. Şifreni Instagram'ın kendi sayfasına yazarsın.
3. Açılan kurulum sayfasında 3. adımdaki **Telefonu bağla** düğmesine basarsın; QR kod o zaman görünür.
   **"İnternetten"** yazan QR kodu **kendi telefonunla** okutur, sayfayı Ana Ekrana eklersin. Telefonun sadece
   senin hesabını gösterir.

Bunun için arkadaşının bilgisayarında önceden şunlar hazır olmalı: "InstaEmo Sunucu" penceresi açık ve internet
adresi açılmış (aşağıda **c** şıkkının 1. ve 2. adımları). Yalnızca "Sadece ev Wi-Fi'ı" QR kodu görünüyorsa
internet adresi açık değildir; o kodla eklenen simge sen o evden çıkınca çalışmaz.

- Şifreni arkadaşının bilgisayarında yazarsın (Instagram'ın sayfasına). Bu, o kişiye güvenmeyi gerektirir.
- Instagram, yeni bir cihazdan girildiği için girişi onaylamanı isteyebilir.
- Verilerin arkadaşının diskinde durur. O bilgisayarı kullanan biri onlara ulaşabilir.
- InstaEmo sadece o bilgisayar ve oradaki Chrome profilin açıkken izler.

**c) Kendi bilgisayarını herkes için ana bilgisayar yapmak.** Bilgisayarın hep açıksa, kendin ve en fazla 3
arkadaşın için ana bilgisayar olabilir (bir ana bilgisayarda en fazla 4 hesap). Tek sunucu penceresi hepinize
yeter; **her telefon sadece eşlendiği hesabı görür**.

1. Önce kendi hesabın bağlı olsun: InstaEmo kendi Chrome profilinde kurulu, "InstaEmo Sunucu" penceresi açık.
   Sunucuya ilk bağlanan hesap ana hesap olur; pencere bunu "Ana hesap: @ad" diye yazar.
2. Arkadaşlarının telefonu senin evinin dışından bağlanacağı için internet adresini aç (aşağıda: *Ev dışından
   kullanmak*).
3. Chrome'da sağ üstteki profil resmine tıkla → **Ekle** ile arkadaşın için yeni bir profil aç.
4. O profilde `chrome://extensions` → **Geliştirici modu** → **Paketlenmemiş öğe yükle** → **aynı** `InstaEmo`
   klasörünü seç (klasörü kopyalama).
5. Açılan kurulum sayfasında arkadaşın Instagram'a kendisi girer. Sonra 3. adımdaki **Telefonu bağla** düğmesine
   basar ve çıkan **"İnternetten"** QR kodunu kendi telefonuyla okutur. Kartta "Bu QR sadece @ad hesabını açar."
   yazar; yanlış profildeki QR'ı okutmayın.

- **Bütün profillerin Chrome penceresi açık kalmalı.** Bir profilin penceresi kapanırsa o hesap izlenmez.
- Bütün hesaplar Instagram'ı **aynı internet bağlantısından** okur. Instagram o bağlantıyı bekletirse hepiniz
  yavaşlarsınız.
- Arkadaşlarının verileri senin diskinde durur. **Birbirinize güvenmeniz gerekir.**
- Sunucu penceresindeki PIN sadece ana hesabındır. Eklenen hesaplar sadece kendi QR kodlarıyla girer.
- Arkadaşının profilinde Ayarlar → Bildirimler'de "Bu bilgisayarda bildirim göster"i kapat; yoksa onun
  bildirimleri senin ekranında çıkar. Telefonuna gitmeye devam eder.
- Bir hesabı kaldırmak için: sunucu penceresini kapat ve `InstaEmo Hesap Kaldir.bat` dosyasına çift tıkla.
  Pencere hesapları numaralı bir liste olarak gösterir: hesabın **numarasını yaz**, Enter'a bas, sonra sorunca
  büyük harflerle **EVET** yaz. Başka bir şey yazarsan "Vazgeçildi" der ve hesap kaldırılmaz. Kaldırılan hesap
  kendiliğinden geri gelmez.
- Bu kullanım paketteki `LICENSE` dosyasında izinlidir: kendi hesabın ve en fazla üç tanıdığın için, para
  almadan.

En iyisi, mümkünse, herkesin InstaEmo'yu kendi bilgisayarına kurmasıdır.

## Ev dışından kullanmak

**İsteğe bağlıdır.** InstaEmo bu bölüm olmadan da çalışır. Paneli evin dışında (mobil veride ya da başka bir
Wi-Fi'da) açmak, telefona bildirim almak ya da ana bilgisayar olmak istersen gerekir.

Bunun için **sadece bilgisayarda** ücretsiz **Tailscale** programı kurulu, açık ve giriş yapılmış olmalı
(<https://tailscale.com/download>). Tailscale başka bir şirketin programıdır; InstaEmo'nun parçası değildir.
Telefona bir şey kurman gerekmez.

1. "InstaEmo Sunucu" penceresi açık olsun.
2. InstaEmo klasöründeki **`InstaEmo Internetten Ac.bat`** dosyasına çift tıkla. InstaEmo'ya şifreli bir
   internet adresi açılır ve pencere "Tamam" yazar. Bu ayar bilgisayar yeniden başlasa da kalır.
   **İlk seferde bir onay gerekir.** Yeni bir Tailscale hesabında internet adresi özelliği (adı: Funnel)
   kapalıdır. Pencerede İngilizce bir yazı ve `https://login.tailscale.com/` ile başlayan bir bağlantı çıkarsa o
   bağlantıyı tarayıcıda aç, Tailscale hesabınla gir ve özelliği aç (**Enable**). Aynısını şifreli bağlantı
   için de isteyebilir. Pencere bekliyorsa onaydan sonra kendiliğinden devam eder; devam etmezse dosyaya
   yeniden çift tıkla. Bu onay bir kez verilir.
3. Bilgisayardaki panelde **Ayarlar → Telefon** bölümünü aç (gerekirse **Tekrar dene**'ye bas). En üstte
   **İnternetten (uygulama gerekmez)** seçili olur.
4. Telefonla bu QR kodu okut ve sayfayı Ana Ekrana ekle. Daha önce ev Wi-Fi adresiyle eklediğin simge varsa onu
   sil.

- Adres internete açıktır, ama içeri **sadece bu QR koddaki gizli anahtarla** girilir; orada PIN ile giriş
  kapalıdır. Bağlantı şifrelidir.
- QR kodu kimseye gösterme. Gösterdiysen: **Ayarlar → Telefon → Telefonları çıkış yaptır**.
- Bilgisayar, Chrome ve sunucu penceresi açık kalmalıdır.
- Kapatmak için `InstaEmo Internetten Kapat.bat` dosyasına çift tıkla.
- Modeminden port yönlendirme yapma; gerekmez.

## Ekran görüntüleri

Bütün görüntüler **demo modundan** alındı: içlerindeki kişiler, adlar ve sayılar uydurmadır (adların sonundaki
".demo" bunu gösterir). Sayfalardaki "ÖRNEK" yazısı da aynı şeyi söyler. Özet sayfası bu sayfanın en üstündedir.

**Hikaye** — tek bir hikaye: kim izledi, kim beğendi, kim sonradan kayboldu, etiketlediğin kişi izledi mi.

![Hikaye sayfası](docs/ekran/hikaye.png)

**Şu an** — hikayen yayındayken izleyenler, InstaEmo onları gördüğü anda burada çıkar. Sarı "ekran açık"
yazısı: bu sayfa açıkken telefonun ekranı kararmaz (dokununca kapanır).

![Şu an sayfası](docs/ekran/su-an.png)

**Kaybolanlar** — izleyici listenden sessizce çıkanlar ve InstaEmo'nun onlar hakkındaki tahmini.

![Kaybolanlar sayfası](docs/ekran/kaybolanlar.png)

**Takip** — seni geri takip etmeyenler, takipten çıkanlar, yeni takipçiler ve takipçi sayının grafiği.

![Takip sayfası](docs/ekran/takip.png)

**Telefonda** — aynı panel, telefon ekranına göre.

| Özet | Hikayeler | Tek bir hikaye |
|---|---|---|
| ![Telefonda Özet](docs/ekran/telefon-ozet.png) | ![Telefonda Hikayeler](docs/ekran/telefon-hikayeler.png) | ![Telefonda Hikaye](docs/ekran/telefon-hikaye.png) |

| Şu an | Kaybolanlar | Takip |
|---|---|---|
| ![Telefonda Şu an](docs/ekran/telefon-su-an.png) | ![Telefonda Kaybolanlar](docs/ekran/telefon-kaybolanlar.png) | ![Telefonda Takip](docs/ekran/telefon-takip.png) |

<details>
<summary><b>Daha fazla ekran görüntüsü</b> (12 sayfa daha: hikayeler, izleyenler, gönderiler, bildirimler, işlemler)</summary>

<br>

**Hikayeler** — yayındaki hikayelerin: kaç kişi izledi, kaç saat kaldı, kimler en son izledi.

![Hikayeler sayfası](docs/ekran/hikayeler.png)

**Hikayen bitti** — süresi dolan hikayenin özeti: kaç kişi izledi, hikayelerini genelde izleyenlerden kimler bu
kez izlemedi. Aynı özet, istersen telefona tek bildirim olarak da gelir.

![Biten hikayenin sayfası](docs/ekran/hikaye-bitti.png)

**İzleyenler** — hikayelerini en çok kimler izliyor, hangi gün ve saatte izleniyorsun.

![İzleyenler sayfası](docs/ekran/izleyenler.png)

**Kişi sayfası** — bir kişiye tıklayınca açılır: kaç hikayeni izlediği, seninle ilgili neler olduğu.

![Kişi sayfası](docs/ekran/kisi-sayfasi.png)

**Gönderiler** — gönderilerinin kaç kez izlendiği, kaç beğeni ve yorum aldığı.

![Gönderiler sayfası](docs/ekran/gonderiler.png)

**Gönderi detayı** — tek bir gönderi: sayılar, zamanla nasıl büyüdüğü, kimlerin beğendiği, yorumlar.

![Gönderi detayı](docs/ekran/gonderi-detayi.png)

**Şimdiye kadar** — InstaEmo'nun gördüğü her şeyin özeti, ayın en çok izleyen üç kişisi, hiç kaçırmayanlar.

![Şimdiye kadar sayfası](docs/ekran/simdiye-kadar.png)

**Gizli kalanlar** — Instagram uygulamasının göstermedikleri; çoğu Instagram dosyanı yükleyince dolar.

![Gizli kalanlar sayfası](docs/ekran/gizli-kalanlar.png)

**Mesajların** — Instagram dosyandan: kiminle ne kadar yazıştığın. Yalnızca sayılar; mesajların yazısı okunmaz.

![Mesajların sayfası](docs/ekran/mesajlar.png)

**Bildirimler** — hangi durumda haber verileceğini tek tek seçersin. Solda görüldüğü gibi yeni kurulumda
"Takibi bırak" ve "Görünmeden izle" kapalıdır.

![Bildirim ayarları](docs/ekran/bildirimler.png)

**Takibi bırak** — başlatmadan önce ne olacağını, sınırları ve tehlikeyi gösteren pencere. Kapalı gelir; bu
görüntü için örnek veride açıldı. İlk kullanımda yalnızca 1 kişi seçilebilir; görüntüdeki "3 / 5", ilk işlem
tuttuktan sonraki hâldir.

![Takibi bırak penceresi](docs/ekran/takibi-birak.png)

**Görünmeden izle** — takip ettiğin birinin hikayelerine "görüldü" göndermeden bakma. Kapalı gelir; bu görüntü
için örnek veride açıldı. Penceredeki "InstaEmo görüldü göndermedi" yazısı yalnızca InstaEmo'nun kendi yaptığını
söyler; Instagram'ın seni izleyici saymadığının garantisi değildir.

![Görünmeden izle penceresi](docs/ekran/gorunmeden-izle.png)

</details>

## Ne işe yarar

**Hikayeler**

- **Kim izledi, ne zaman izledi?** Her hikayenin izleyicileri, izleme saatleri, beğenileri ve yanıtlarıyla.
- **Canlı.** Hikayen yayındayken InstaEmo sık sık bakar (genelde 20 saniyede bir); yeni izleyenler "Şu an"
  sayfasında bir sonraki bakışta görünür.
- **İzleyenlerini tanı.** En çok izleyenler, hikayeni ilk açanlar, hiç izlemeyen takipçiler, takip etmeden
  izleyenler, ilgi puanı, kişilere yıldız ve not.
- **Etiketlediğin kişi izledi mi?** Hikayende etiketlediğin kişilerin yanında "izledi" ya da "henüz izlemedi".
- **Hikayen bitti.** Biten hikayenin sayfasında özet: kaç kişi izledi, hikayelerini genelde izleyenlerden kimler
  bu kez izlemedi. İsimler yalnızca liste eksiksiz okunduysa yazılır.
- **İlk saatte genelde.** "İlk saatte 41 kişi izledi; son hikayelerinde ilk saatte genelde 60-75 kişiydi."
  Yalnızca karşılaştırılabilecek en az 8 hikaye varsa yazılır.
- **Bu hafta ve Şimdiye kadar.** Haftanın özeti, en iyi paylaşım saati, ayın en çok izleyen üç kişisi.
- **Şu an sayfasında ekran açık kalır.** Hikayen yayındayken bu sayfa açıksa telefonun ekranı kararmaz; en geç
  10 dakika sonra kendiliğinden bırakılır.
- **Takip ettiklerinin hikaye günlüğü.** Bugün kim hikaye paylaştı; kim seni izliyor ama sen onu izlemiyorsun.

**Kaybolanlar**

- **İzleyip kaybolanlar.** Biri seni engellediğinde ya da hesabını kapattığında Instagram onu izleyici listenden
  siler. InstaEmo bunu fark eder ve gösterir. İzleyip hemen engelleyenlerin çoğunu da yakalar; hepsini değil.
- **Tahmin, öyle de yazılır.** "Seni engellemiş olabilir", "hesabını kapatmış olabilir", "kontrol ediliyor".
- **Senin engellediklerin karışmaz.** Senin engellediğin kişiler "seni engellemiş olabilir" diye gösterilmez.
- **Hesabı duranlar.** İzlemeyi bırakan ama hâlâ takip listelerinde görünen biri için "engelledi" denmez.
- **Bu yanlış.** Yanlış bir tahmini tek dokunuşla listeden çıkarırsın.
- **Adı görünmeyenler.** Instagram bir izleyicinin adını göstermezse bunun birkaç nedeni olabilir: kapanan
  hesaplar, seni engelleyenler ya da Instagram'ın ücretli "görünmeden izleme" özelliğini kullananlar. Görünmeden
  izleyeni InstaEmo da göremez.

**Takip**

- **Takip listeleri.** Seni geri takip etmeyenler, senin takip etmediklerin, takipten çıkanlar, yeni takipçiler.
- **Takipçi grafiği.** Takipçi sayının zaman içindeki değişimi.
- **Emin olmadan söylemez.** Biri listede görünmediğinde InstaEmo önce bir kez daha bakar.
- **Seni takipçilerinden çıkarmış olabilir.** Senin bırakmadığın halde takip ettiklerinden eksilenler.

**Gönderiler**

- **Sayılar.** Gönderilerinin izlenme, beğeni ve yorum sayıları; izlenmenin zamanla nasıl arttığı.
- **Kişiler.** Kimler beğendi, kim beğenisini geri aldı, beğenip takip etmeyenler, en çok yorum yapanlar.

**Bildirimler**

- **Bilgisayarda.** Biri kaybolduğunda, takipten çıktığında ya da yıldız verdiğin biri izlediğinde haber gelir.
- **Takipçin olmayan biri.** Hikayeni izlediğinde, gönderini beğendiğinde ya da yorum yazdığında (ayrı ayrı
  açılıp kapanır).
- **Telefonda.** Şifreli internet adresinden eklediysen bildirimler telefona da gelir; Ana Ekrandaki simgede
  henüz bakmadığın yeni kaybolanların ve takipten çıkanların sayısı görünür.
- **Kilit ekranında isim gösterme** (kapalı gelir). Telefon bildirimlerinde ad yazmaz; "Ayrıntı için dokun."
- **Hikaye bitince özet gönder** (kapalı gelir). Hikayen bitince tek bildirim.
- **Düzenli izleyenim izlemezse haber ver** (kapalı gelir). Yıldızladığın biri hikayelerini genelde izliyorsa ve
  bu kez saatler geçtiği hâlde izlemediyse. InstaEmo emin değilse göndermez; nedenini hiç söylemez.
- **Gece rahatsız etme.** Seçtiğin saatlerde bildirim gelmez; sabah tek bildirimde toplanır.

**Instagram dosyan**

Instagram'dan kendi bilgi dosyanı isteyip InstaEmo'ya yüklersen (Ayarlar → Verilerin):

- **Mesajların (sayılarla).** Kiminle ne kadar yazıştığın, konuşmayı kim başlatıyor, kim kaç saatte yanıt veriyor.
  Mesajların yazısı okunmaz ve saklanmaz.
- **Sessiz sohbetler** ve **adı artık görünmeyen sohbetler** ("hesabını kapatmış ya da seni engellemiş olabilir";
  hangisi olduğu bilinemez).
- **Hesabın.** Giriş yapılan cihazlar, bakman gereken girişler, takip tarihleri, Instagram'ın senin hakkında
  tuttukları.
- **Sen kimi izliyorsun** ve **izlediklerinde ara.**
- **Günlük dosya.** Dosyan her gün kendiliğinden gelsin diye kısa bir kurulum rehberi vardır; her hesapta
  çıkmayabilir.

**İşlemler**

InstaEmo Instagram'da kendiliğinden hiçbir şey yapmaz: paylaşmaz, beğenmez, kimseyi takip etmez ya da takipten
çıkarmaz; yalnızca okur. Aşağıdaki iki şey **kapalı gelir**, yalnızca sen açıp elle başlatırsan çalışır ve
**yalnızca bilgisayardan** yapılır; telefondan başlatılamaz.

- **Takibi bırak.** Seni geri takip etmeyenlerden seçtiklerini bırakırsın. Önce ne olacağı ve sınırlar
  gösterilir (**ilk seferde yalnızca 1 kişi**; o tutarsa bir seferde en fazla 5 kişi; ayrıca günlük sınır), sen
  "Anladım" deyince tek tek ve yavaş yapılır.
  **Bu, Instagram'da senin adına gerçek bir işlemdir ve hesabının kısıtlanma tehlikesini artırır.**
- **Görünmeden izle.** Takip ettiğin birinin hikayelerine, InstaEmo "görüldü" göndermeden bakarsın. Instagram'ın
  bunu nasıl saydığı kesin bilinemez; InstaEmo sonradan kontrol eder ve "Görünmüş olabilirsin" derse kendini
  kapatır. **Görünmeme garantisi yoktur.**

**Bu iki işlem gerçek Instagram hesaplarında henüz yeterince denenmedi.** İlk kullanımda tutmayabilir; tutmazsa
InstaEmo bunu söyler ve işlemleri bir süre kendiliğinden kilitler. Emin değilsen kapalı bırak; InstaEmo'nun
geri kalanı bunlar olmadan da çalışır.

**Sorun olursa: Kayıt al (2 dakika)**

Ayarlar → Gelişmiş'te, yalnızca bilgisayarda. Bir şey bozulduğunda sen başlatırsın; InstaEmo iki dakika boyunca
Instagram sayfasının gönderdiği isteklerin yalnızca adresini not eder (isim, numara, şifre ve yazı kaydetmez).
Çoğu kişinin buna hiç ihtiyacı olmaz.

InstaEmo uydurmaz. Instagram'ın hiç vermediği bilgileri ("profilime kim baktı", "hikayemi kaç kez izledi")
göstermez.

## Güncelleme

1. [Releases](../../releases/latest) sayfasından yeni `InstaEmo-….zip` dosyasını indir ve ayıkla.
2. İçindeki `InstaEmo` klasörünün **içindekileri**, bilgisayarındaki **eski `InstaEmo` klasörünün üzerine**
   kopyala (Windows sorarsa "Hedefteki dosyaları değiştir"). Klasörün yeri ve adı değişmesin.
3. Chrome'da `chrome://extensions` sayfasını aç ve InstaEmo kutusundaki **Yeniden yükle** (dönen ok) düğmesine
   bas. Bilgisayarın ana bilgisayarsa (aynı klasörü birden fazla Chrome profili kullanıyorsa) bunu **her
   profilde** ayrı ayrı yap.
4. "InstaEmo Sunucu" penceresi açıksa kapat ve `InstaEmo Sunucu.bat` ile yeniden aç.

Hikayelerin, izleyicilerin ve ayarların **silinmez**.

**Önemli:** Yeni sürümü **başka bir klasörden** yüklersen Chrome onu yepyeni bir eklenti sayar: verilerin boş
görünür ve telefonu yeniden eşlemen gerekir. Hep aynı klasörü kullan. Klasörün içindeki `server\data` klasörü
telefon sunucusunun verisidir; ona dokunma. Hangi sürümde olduğunu **Ayarlar → Yardım → Hakkında** gösterir.

## Kaldırma

1. Verilerini saklamak istersen önce **Ayarlar → Verilerin**'den yedek al.
2. İnternet adresini açtıysan `InstaEmo Internetten Kapat.bat` dosyasına çift tıkla.
3. Sunucuyu Windows açılışına eklediysen `InstaEmo Başlangıçtan Kaldır.bat` dosyasına çift tıkla.
4. "InstaEmo Sunucu" penceresini kapat.
5. Chrome'da `chrome://extensions` sayfasında InstaEmo kutusundaki **Kaldır**'a bas. Bu, Chrome'daki bütün
   InstaEmo verilerini siler. Bilgisayarın ana bilgisayarsa bunu InstaEmo'nun yüklü olduğu **her Chrome
   profilinde** yap; bir sonraki adım hepsinin kullandığı klasörü siler.
6. `InstaEmo` klasörünü sil. Telefon sunucusunun kopyası (`server\data`) onunla birlikte gider.
7. Telefonda Ana Ekrandaki InstaEmo simgesini sil.
8. Tailscale kurduysan o ayrı bir programdır ve bilgisayarında kalır. Artık istemiyorsan Windows'ta **Ayarlar →
   Uygulamalar**'dan kaldır.

Sadece verileri silmek istersen eklentiyi kaldırmadan **Ayarlar → Verilerin**'den her şeyi silebilirsin.

## Gizlilik ve uyarılar

**Gizlilik**

- Bütün veriler **senin bilgisayarında** kalır. InstaEmo'nun kendi sunucusu yoktur: verilerin InstaEmo'yu yapana
  ya da başka birine gönderilmez.
- InstaEmo'nun bağlandığı yer Instagram'ın kendisidir. **İki istisna var; ikisi de yalnızca sen açarsan çalışır:**
  - **Telefon bildirimleri.** Açarsan her bildirim (başlığı ve yazısı; "Kilit ekranında isim gösterme" kapalıysa
    kişilerin adlarıyla birlikte) telefonuna, telefonun kendi bildirim hizmeti üzerinden gider: iPhone'da Apple,
    Android'de Google, Firefox'ta Mozilla. Bildirim şifreli gider; bu şirketler yazıyı okuyamaz, ama
    bilgisayarından telefonuna bir bildirim gittiğini görür.
  - **İnternet adresi** (*Ev dışından kullanmak*). Açarsan telefonunla bilgisayarın arasındaki bağlantı
    Tailscale şirketinin sunucularından geçer. Bağlantı şifrelidir ve şifre senin bilgisayarında çözülür;
    Tailscale bağlantının varlığını görür, içeriğini okuyamaz.
- Şifreni istemez, görmez, saklamaz. Chrome'da zaten açık olan Instagram oturumunu kullanır.
- Telefon kullanırsan veriler kendi bilgisayarındaki InstaEmo sunucusuna, oradan da kendi telefonuna gider
  (evde Wi-Fi'dan; dışarıda yukarıdaki internet adresinden).
- **Chrome izinleri.** InstaEmo yalnızca Instagram'ın sitelerine ve kendi bilgisayarındaki InstaEmo sunucusuna
  erişir. 12.0.0 sürümüyle bir izin daha eklendi:
  Instagram sayfasının gönderdiği isteklerin adresini görme. InstaEmo bu izni yalnızca sen **Kayıt al (2
  dakika)**'yı başlattığında kullanır; hiçbir isteği değiştirmez ya da durdurmaz, kayıt bilgisayarında kalır ve
  7 gün sonra silinir.
- Ana bilgisayar kullanılıyorsa herkesin verisi o bilgisayarın diskinde durur.
- Verilerini istediğin zaman dışa aktarabilir ya da tamamen silebilirsin.
- Instagram dosyandaki mesajların yazısı okunmaz ve saklanmaz; yalnızca sayılar ve zamanlar tutulur. Mesajlarla
  ilgili adlar telefona gönderilmez.

**Uyarılar**

- InstaEmo **resmi bir Instagram ürünü değildir**. Instagram ya da Meta ile bir bağlantısı yoktur; onlar
  tarafından onaylanmamıştır.
- Bu tür otomatik araçlar **Instagram'ın kullanım koşullarına aykırı sayılabilir**.
- Instagram, böyle bir araç kullanan **hesabını kısıtlayabilir**, bir süre bekletebilir ya da kapatabilir.
  InstaEmo Instagram'ı yormamak için kendini yavaşlatır, ama bu tehlikeyi sıfırlamaz.
- "Takibi bırak" Instagram'da senin adına işlem yapar; bu tehlikeyi artırır.
- Kullanma kararı ve sorumluluğu kullanana aittir. Yazılım "olduğu gibi" sunulur; hiçbir garanti verilmez.
- "Seni engelledi", "sessize almış olabilir" gibi sonuçlar **tahmindir**; kesin değildir.
- InstaEmo sadece bilgisayar ve Chrome açıkken izler.
- Instagram sitesini değiştirirse bazı özellikler bir süre çalışmayabilir.

## Sık sorulanlar

**Profilime kimin baktığını gösterir mi?**
Hayır. Instagram bunu hiçbir yerde vermez. Bunu gösterdiğini söyleyen uygulamalar tahmin eder ya da yanıltır.

**Biri hikayemi kaç kez izledi, görebilir miyim?**
Hayır, Instagram bunu da vermez. InstaEmo kaç hikayeni izlediğini ve ne zaman izlediğini gösterir.

**Engellendiğimi nasıl anlıyor?**
Hikayeni izlemiş biri sonradan izleyici listenden kaybolursa ve profili hâlâ duruyorsa seni engellemiş
olabilir. Bu bir tahmindir; kesin değildir.

**Şifremi vermem gerekiyor mu?**
Hayır. Instagram'a Instagram'ın kendi sayfasında girersin. InstaEmo şifreni hiç görmez.

**Bilgisayarım kapalıyken çalışır mı?**
Hayır. InstaEmo sadece bilgisayar ve Chrome açıkken izler. Bu yüzden bazı kişiler hep açık duran bir
bilgisayarı ana bilgisayar yapar.

**Telefonda çalışır mı?**
Evet, bilgisayardaki panelin telefon görünümü olarak. Tek başına bir telefon uygulaması değildir; bilgisayar
açık olmalıdır.

**Mac ya da Linux'ta çalışır mı?**
Paket Windows için hazırlandı. Yardımcı dosyalar (`.bat`) başka sistemlerde çalışmaz; orada telefon sunucusunu
başlatmanın hazır bir yolu yoktur.

**Chrome Web Mağazası'nda var mı?**
Hayır. Bu yüzden Chrome'da "Geliştirici modu" ile, klasörden yüklenir.

**Hesabıma zarar verir mi?**
Verebilir. InstaEmo Instagram'a senin hesabınla sık sık bakar. Instagram bunu fark ederse hesabını bir süre
bekletebilir ya da kısıtlayabilir. InstaEmo bekletildiğinde kendiliğinden yavaşlar, ama tehlike sıfır değildir.

**Güncellemede verilerim silinir mi?**
Hayır; yeni dosyaları aynı klasörün üzerine kopyalayıp **Yeniden yükle**'ye bastıysan veriler yerinde durur.

**Açık kaynak mı?**
Hayır. Kaynak deposu özeldir, tüm hakları saklıdır. Paketin içindeki dosyalar okunabilir dosyalardır; bu,
onları kopyalama, değiştirme ya da dağıtma izni vermez. Bu sayfadan indirip kendi bilgisayarına kurabilir,
kendin ve en fazla üç tanıdığın için ana bilgisayar yapabilirsin. Koşulların tamamı paketteki `LICENSE`
dosyasında yazar.

**Verilerim bir yere gönderiliyor mu?**
InstaEmo'yu yapana ya da bir InstaEmo sunucusuna hayır; öyle bir sunucu yoktur. Veriler kendi bilgisayarında
durur. Telefon bildirimlerini açarsan bildirimler şifreli olarak Apple ya da Google'ın bildirim hizmetinden,
internet adresini açarsan telefon bağlantın şifreli olarak Tailscale'den geçer. Ayrıntısı yukarıda: *Gizlilik*.
