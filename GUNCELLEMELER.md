# InstaEmo güncellemeleri

En yeni sürüm en üsttedir. Her sürümün kurulum dosyası [Releases](../../releases) sayfasındadır; yeni sürüme
verilerini kaybetmeden nasıl geçeceğin [README.md](README.md) dosyasının "Güncelleme" bölümünde yazar.

## 12.0.0 (Aralık 2026)

**Kısaca:** daha sakin bildirimler (üç yeni anahtar, üçü de kapalı gelir), hikaye sayfasında daha dürüst
cümleler ve iki küçük kolaylık.

**Bildirimler**

- **Kilit ekranında isim gösterme:** Ayarlar → Bildirimler'de yeni bir anahtar. Açıkken telefona gelen
  bildirimlerde kimsenin adı yazmaz, yalnızca "Ayrıntı için dokun." görünür; adlar uygulamayı açınca gelir.
  Bilgisayardaki bildirimler değişmez. Kapalı gelir.
- **Hikaye bitince özet:** Hikayenin süresi dolunca tek bir bildirim: kaç kişi izledi, hikayelerini genelde
  izleyenlerden kimler bu kez izlemedi, kaç izleyen takipçin değil. İsimler yalnızca liste hikaye bittikten sonra
  eksiksiz okunduysa yazılır; InstaEmo emin değilse yalnızca sayıyı söyler. Aynı özet, biten hikayenin sayfasında
  "Hikayen bitti" başlığıyla durur. Kapalı gelir.
- **Düzenli izleyenim izlemezse haber ver:** Yıldızladığın biri hikayelerini genelde izliyorsa ve bu kez saatler
  geçtiği hâlde izlemediyse "henüz izlemedi" diye haber verilir. InstaEmo listeyi eksiksiz okuyamadıysa ya da
  bilgisayar o sırada kapalı kaldıysa bildirim gelmez. Neden izlemediği söylenmez, çünkü bilinemez. Kapalı gelir.

**Hikaye sayfaları**

- **Adı görünmeyen izleyiciler için dürüst açıklama:** Instagram bir izleyicinin adını göstermediğinde bunun
  birkaç nedeni olabilir: kapanan hesaplar, seni engelleyenler ya da Instagram'ın ücretli "görünmeden izleme"
  özelliğini kullananlar. Görünmeden izleyen birini hiçbir araç göremez, InstaEmo da göremez; bu artık hikaye
  sayfasında, Kaybolanlar'da ve Gizli kalanlar'da açıkça yazıyor.
- **"İlk saatte genelde":** Hikaye sayfasında "İlk saatte 41 kişi izledi; son hikayelerinde ilk saatte genelde
  60-75 kişiydi." gibi bir satır. Yalnızca karşılaştırılabilecek yeterince hikaye varsa (aynı kitle, benzer saat,
  en az 8 hikaye) yazılır; yorum katmaz.

**Kullanım kolaylığı**

- **Şu an sayfasında ekran açık kalır:** Hikayen yayındayken İzleyenler → Şu an sayfası açıksa telefonun ekranı
  kararmaz. Sayfada küçük bir "ekran açık" yazısı çıkar; dokununca kapanır. Başka sayfaya geçince, uygulamayı
  arka plana alınca ve en geç 10 dakika sonra kendiliğinden bırakılır. Tarayıcın izin vermezse hiçbir şey
  değişmez. Telefonda yalnızca şifreli internet adresinden ("İnternetten (uygulama gerekmez)") eklenen simgede
  çalışır; ev Wi-Fi adresinde çalışmaz.
- **Kayıt al (2 dakika):** Ayarlar → Gelişmiş'te, yalnızca bilgisayarda. Bir şey bozulduğunda sen başlatırsın;
  InstaEmo iki dakika boyunca Instagram sayfasının gönderdiği isteklerin yalnızca adresini not eder. İsim, numara,
  şifre ve yazı kaydetmez; kayıt bilgisayarında kalır ve 7 gün sonra silinir. Çoğu kişinin buna ihtiyacı olmaz.
  Bunun için Chrome eklentiye yeni bir izin tanır (isteklerin adresini görme); InstaEmo onu yalnızca kayıt
  sürerken kullanır.

**Bu sürümde kapalı olanlar** (kullanamazsın; açıldığında burada yazacak)

- **Seni etiketleyenler:** okuma kilitli. Instagram'ın gerçek yanıtı bir kez görülüp doğrulanmadan InstaEmo bu
  okumayı yapmaz ve panelde bununla ilgili hiçbir şey göstermez.
- **Instagram'ın kendi "birden fazla kez izledi" sayısı:** Instagram bu sayıyı gönderirse hikayenin
  ayrıntılarında tek satır olarak görünür; göndermediği sürece hiçbir şey çıkmaz. İsim hiçbir zaman gelmez.
- **Uzun süre açılmayan telefonda bildirim:** Sunucu, bildirimleri iPhone'un yeni bildirim biçimiyle de
  gönderebiliyor. Gerçek bir telefonda denenene kadar bunun bir iyileşme getirdiği söylenemez.

**Değişmeyenler**

- "Hikayemi kim tekrar izledi?" sorusuna kimse isim veremez; Instagram yalnızca sayı gösterir.
- InstaEmo profilini kimin ziyaret ettiğini söyleyemez ve kimsenin neden izlemediğini bilemez.

## 11.0.0 (Aralık 2026)

**Kısaca:** tahminler daha dikkatli (emin olmadan "engelledi" ya da "takipten çıktı" denmez), Instagram dosyandan
okunan yeni sayfalar (mesaj sayıları, giriş yapılan cihazlar) ve elle başlatılan iki işlem: "Takibi bırak" ile
"Görünmeden izle". İkisi de kapalı gelir.

**Daha dikkatli tahminler**

- **Hesabı duruyor, seni engellememiş:** Hikayeni izlemeyi bırakan biri hâlâ takipçi listende ya da takip
  ettiklerinde görünüyorsa, artık "seni engellemiş olabilir" denmez. Kaybolanlar sayfasında "Hesabı duranlar"
  başlığı altında durur; sayılara, kırmızı sayıya ve bildirimlere girmez.
- **Sen engelledin, dosya yüklemeden de:** InstaEmo, Instagram'daki engellediklerin listesini günde bir kez
  okur. Senin engellediğin kişiler "Senin yaptıkların" altında "Sen engelledin" yazısıyla görünür.
- **Emin olmadan "takipten çıktı" denmez:** Biri takipçi listende görünmediğinde InstaEmo önce bir kez daha
  bakar. Emin olana kadar bu kişi sayılmaz, bildirimi de gelmez.
- **Instagram liste yerine boş sayfa gönderirse:** InstaEmo bekler, sonra daha küçük adımlarla yeniden dener.
  Yarım okunan bir listeden kimse için sonuç çıkarılmaz.

**Bildirimler**

- **Takipçin olmayan biri:** Takipçin olmayan biri hikayeni izlediğinde, gönderini beğendiğinde ya da yorum
  yazdığında haber verilir. Üçü de Ayarlar → Bildirimler'de ayrı ayrı açılıp kapanır. Önceki sürümde
  kapattıysan kapalı kalır.
- **Art arda gelenler tek bildirimde:** Kısa sürede birkaç kişi birden gelirse hepsi tek bildirimde toplanır.

**Instagram dosyan**

- **Yeni bölümler okunuyor:** Mesajlarında kiminle ne kadar yazıştığın (yalnızca sayılar, mesajların kendisi
  değil), adı artık "Instagram Kullanıcısı" görünen sohbetler, giriş yapılan cihazlar ve senin izlediklerin
  dosyadan okunur. Hepsi bilgisayarında kalır; mesajlarla ilgili ayrıntı telefona gönderilmez.
- **Günlük dosya:** Instagram dosyan her gün kendiliğinden gelebilir. Ayarlar → Verilerin → Günlük dosya'da kısa
  bir kurulum rehberi, klasörü yazacağın kutu ve durumu söyleyen satır var ("en son bugün 14:20 geldi"). Günlük
  dosyalar listelere yalnızca yeni gelenleri ekler; InstaEmo bu dosyalardan "biri takipten çıktı" sonucu çıkarmaz.
- **Dosyanın sayfaları:** Gizli kalanlar'da yeni "Mesajların" grubu (Mesajların, Sessiz sohbetler, Yanıtsız
  kalan paylaşımlar, Mesajlarında adı görünmeyenler) ve yeni satırlar: Kim önce takip etti?, Bakman gereken
  girişler, Öneriler ve favoriler, Instagram senin hakkında ne biliyor, Sen kimi izliyorsun, İzlediklerinde ara.
- **Dosyan neyi kapsıyor?:** Dosyanın hangi tarihleri kapsadığı, içinde neyin bulunduğu ve neyin eksik olduğu
  tek kutuda.

**Yeni sayfalar**

- **Şimdiye kadar:** Özet'ten ve Bu hafta'dan açılır. InstaEmo'nun çalıştığı günden beri olanların özeti, her
  ayın en çok izleyen üç kişisi ve hiç kaçırmayanlar.
- **Engellediklerin:** Gizli kalanlar → Hesabın altında; senin engellediklerin ve Instagram'ın senin yerine
  engelledikleri ayrı ayrı.
- **Hikaye günlüğü, "Sen onu, o seni", ankete oy verenler, izleme listesi:** Hikayeler, İzleyenler ve Hikaye
  sayfalarında.
- **Hikayelerine görünmeden bak:** Takip ettiğin birinin hikayelerini, InstaEmo "görüldü" göndermeden açar.
  Kapalı gelir, yalnızca bilgisayarda çalışır. Instagram'ın bunu nasıl saydığı kesin bilinemez; InstaEmo sonradan
  kontrol eder ve görünmüş olabileceğini anlarsa kendini kapatır.
- **Takibi bırak:** Takip → Takip etmiyor listesinden seçtiğin kişileri bırakabilirsin. Kapalı gelir (Ayarlar →
  İşlemler); başlatmadan önce ne olacağı ve günlük sınır gösterilir, her sonuç işlem kaydına yazılır. Bu,
  Instagram'da senin adına gerçek bir işlemdir; hesabının kısıtlanma tehlikesini artırır.

**Bilmen gerekenler**

- InstaEmo kendiliğinden kimseyi takipten çıkarmaz, kimseyi takipçilerinden silmez. "Takibi bırak" kapalı
  gelir ve yalnızca senin bilgisayardan başlatmanla, seçtiğin kişiler için çalışır; telefondan hiç
  başlatılamaz. "Takipçiden çıkar" ve "görüldü yap" bu sürümde kilitlidir.
- Mesajlarla ilgili sayfalar yalnızca bilgisayarda ayrıntı gösterir; telefona sadece sayılar gider.
- InstaEmo profilini kimin ziyaret ettiğini söyleyemez; Instagram bu bilgiyi vermez.

## 10.0.0

**Kısaca:** panel sadeleşti. Dört ana sayfa var (Özet, Kaybolanlar, Takip, İzleyenler); her sayfa önce cevabı
söyler, sonra listeyi gösterir.

**Daha sade, daha anlaşılır panel**

- **Yeni menü:** Özet, Kaybolanlar, Takip, İzleyenler. Geri kalan her şey "Diğer"in altında. Her şeyin tek bir
  adı var; eski bağlantılar yine doğru sayfayı açar.
- **Özet sayfası:** En üstte asıl soru: hikayeni izleyip kaybolan var mı? Altında şu an izleyenler, bugün
  izleyenler, yeni ve giden takipçiler, seni geri takip etmeyenler. Sonra grafikler: günlük izleyen, en çok
  izleyenler, takipçi değişimi, en iyi paylaşım saati.
- **Her sayfa önce cevabı söyler:** Sayfanın başında tek cümle ve küçük bir grafik, altında liste.
- **Aynı sayı her yerde aynı:** Menüdeki kırmızı sayı, sayfadaki sayı ve bildirimdeki sayı birbirini tutar.
- **Telefonda rahat kullanım:** Yana kaydırma yok, düğmeler parmağa göre, yazılar kesilmiyor.

**Yeni özellikler**

- **Sen engelledin:** Instagram dosyanı yüklediysen, senin engellediğin, kısıtladığın ya da hikayeni gizlediğin
  kişiler artık "seni engellemiş olabilir" diye gösterilmez. Kaybolanlar sayfasında "Senin yaptıkların" başlığı
  altında, "Sen engelledin" yazısıyla durur; sayılara ve bildirimlere girmez.
- **Bu yanlış:** Bir "kayboldu" ya da "takipten çıktı" tahmini yanlışsa tek dokunuşla listeden çıkarırsın
  (hemen "Geri al" diyebilirsin). Aynı kişi sonra yeniden kaybolursa yine haber verilir. Yanlış dediklerini
  Ayarlar → Kişiler ve listeler'de görür, geri getirirsin.
- **Etiketlediğin kişi izledi mi?** Hikayende birini etiketlediysen, hikaye sayfasında adının yanında "izledi"
  ya da "henüz izlemedi" yazar.
- **Telefon simgesinde sayı:** Ana Ekrandaki InstaEmo simgesinde, henüz bakmadığın yeni kaybolanların ve
  takipten çıkanların sayısı görünür. Listeleri açınca sayı gider.
- **Takip listesi daha az istekle okunuyor:** Takip ettiklerinin listesi artık bir seferde yaklaşık 200 kişi
  gelecek şekilde okunuyor; bu liste için Instagram'a eskisinin dörtte biri kadar istek gidiyor.

## 9.0.0

**Herkes için hazır**

- **Kurulum sayfası:** InstaEmo ilk yüklendiğinde dört kısa adımla açılır: Instagram'a giriş, bilgisayarın açık
  kalması, telefon (isteğe bağlı), hazır.
- **Bilgisayarı uyanık tut:** Anlık mod açıkken bilgisayar kendiliğinden uyumaz. Ekran yine kapanabilir; kapağı
  kapatırsan bilgisayar yine uyur.
- **Birden çok hesap:** Aynı Chrome'da başka bir Instagram hesabına geçersen veriler karışmaz. Her hesabın
  verileri, yıldızları ve notları ayrı tutulur.
- **Ana bilgisayar:** Bir arkadaşın, senin bilgisayarında kendi Chrome profiliyle InstaEmo kullanabilir. Bir
  sunucuda en fazla 4 hesap olur; her telefon sadece kendi hesabını görür.
  Kaldırılan bir hesap kendiliğinden geri gelmez; yeniden bağlamak için o profilde "Telefona gönder" kapatılıp
  yeniden açılır.
- **Bu bilgisayarda bildirim göster:** Ayarlar → Bildirimler'deki bu düğmeyi kapatırsan bildirimler bilgisayar
  ekranında çıkmaz, telefona gitmeye devam eder.
- **Windows açılınca başlasın:** `InstaEmo Başlangıçta Aç.bat` telefon sunucusunu Windows açılışına ekler,
  `InstaEmo Başlangıçtan Kaldır.bat` kaldırır.
- **Hakkında:** Ayarlar'da hangi sürümü kullandığın yazar.

**Hikayeler**

- **Tam izleme saati:** Instagram'ın izleyici listesinde verdiği izleme saati artık okunuyor: "14:32'de izledi".
  Başında ≈ olan saatler hâlâ tahmindir.
- **Tekrar izleyenler:** Birinin izleme saati sonradan değişirse "büyük olasılıkla tekrar izledi" yazar. Kesin
  değildir.
- **Daha hızlı yakalama:** Turbo, hikayene genelde 10–13 saniyede bir bakıyor.
- **Hikayeni izleyen ama artık takip etmeyen** kişiler, takip taraması beklenmeden haber veriliyor.

**Gönderiler**

- **Gönderi detayı:** Her gönderi için sayılar, kimlerin beğendiği, kimin beğenisini geri aldığı ve yorumlar.

**Takip**

- **Takip taraması kaldığı yerden sürüyor:** Hikayen hareketlenince tarama bekler, sonra baştan başlamadan devam
  eder.

**Telefon**

- Telefona daha az veri gidiyor: takipçi listesi her seferinde değil, sadece değişince gönderiliyor.
- **Çıkış yap:** Telefonda Ayarlar → Bu telefon → Çıkış yap sadece o telefonu çıkarır. Telefonu başka bir hesaba
  bağlamak için önce buradan çıkılır, sonra o hesabın QR kodu okutulur.

## 8

- InstaEmo, Instagram'ın ne kadar sık bakılmasına izin verdiğini kendisi öğreniyor. Instagram bekletirse kısa bir
  süre bekler, sonra daha yavaş devam eder; sorun çıkmazsa yeniden hızlanır.
- Önce hikayeler: hikaye kontrolleri her zaman diğer işlerden önce gelir.

## 7

- Uzun molalar kalktı: Instagram "çok fazla istek" derse InstaEmo saatlerce değil, birkaç dakika bekler.
- Yeni kartlar: profilini değiştirenler, uzun aradan sonra geri dönenler, hikayeni her gün izleyenler.
- İsteğe bağlı günlük özet bildirimi.

## 6

- Turbo yakalama: yayında hikayen olduğu sürece daha sık bakar; izleyip hemen engelleyenleri daha çok yakalar.
- Engelleme testi: InstaEmo'nun ne kadar hızlı yakaladığını kendin deneyebilirsin.
- "Gizli bilgiler" sayfası: Instagram'dan istediğin kendi bilgi dosyanı yükleyince uygulamanın göstermediği
  bilgiler; izleyicilerinin hesabının bulunduğu ülke ve açılış tarihi.

## 5

- Telefona bildirim gelmeme sorunu düzeldi.
- Gönderiler: öne çıkanlar, gönderinin ilk günü, en çok yorum yapanlar.
- İzleyenler: 30 gündür izlemeyen takipçiler, hikayeni hemen açanlar, ilgisi azalanlar ve artanlar.
- Hikayelerdeki anket ve soru sonuçları.

## 4

- Telefona bildirim.
- Gönderiler sayfası.
- Haftalık özet ve en iyi paylaşım saati.
- Takipçi sayısı grafiği, yeni takipçiler, ad değiştirenler, takipten çıkıp geri dönenler.
- Sessiz saatler: seçtiğin saatlerde bildirim gelmez.

## 3

- Anlık mod: hikayen yayındayken sık sık bakma ve "Hızlı kaybolanlar" kartı.

## 2

- Telefon uygulaması: paneli telefonda açma, evde ve mobil veride.
