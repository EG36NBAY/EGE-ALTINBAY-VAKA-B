# İşKöprüsü · Vaka B Ege Altınbay 261401601 

MTH106 Dönem Projesi · **Vaka B: İşe Alımda Akıllı Ön Eleme** · Sürüm 0.8.3 · Hazırlayan: Ege Altınbay

Büyük işverenler bir ilana binlerce başvuru alıyor ve hepsini okuyamıyor. İşKöprüsü bunun için "Akıllı Ön Eleme" adlı bir özellik istiyor. Biz onu eleyen değil, bakma sırası öneren bir ürüne çevirdik. Bu uygulama, Yönetişim Dosyası'ndaki kararların çalışan hâlidir: her kararın sahibi kendi ekranında, kendi düğmesiyle görünür.

> **Teslim edilecek belge** Yönetişim Dosyası'nın PDF'idir (0.8.0). Metni değişmedi; uygulamada Yönetişim Dosyası → Tam metin sayfasında da okunur.

## Açmak

`index.html` dosyasına çift tıklayın. Kurulum ve internet gerekmez. Tek dosya isterseniz: `surumler/VakaB_v0.8.3_uygulama.html`.

## On dakikanız varsa

| Nereye? | Ne göreceksiniz? |
| --- | --- |
| **Hikâyeyi oynat** (üstte) | Elif'in başvurusu 18 adımda, her adım o işi yapan kişinin ekranında |
| İşveren → Panel | Bekleyen işler, 4.008 başvurunun dağılımı, son kararlar |
| Model → Deneme odası | "Sınırı 70 yap" deyin: uyarı susar, liste bozulur |
| Risk → Olay merkezi | Bir tatbikat başlatın: sıralama gerçekten durur, beş adımda açılır |
| Kayıt → Denetim günü | Rastgele bir karar çekin; sonra bir satırı bozup zincirin bulmasını izleyin |
| Teknik ekip → Canlı testler | 18 kuralı çalıştırın, sonra gizlemeyi bozup yeniden deneyin |
| Dosya → RACI | Tabloyu bozun, beş kontrolden hangisi yakalıyor? |
| Dosya → Hocanın 80 maddesi | Her madde, karşılandığı ekranın bağlantısıyla |
| **Yönetişim notları** anahtarı | Her öğenin yanında kararı, nedeni, hesap vereni ve slaytı |

`Ctrl + K` ile her şey aranır.

## Kenar çubuğunda kim var?

| Alan | Kim? | Ne yapar? |
| --- | --- | --- |
| Aday | Elif K. | Başvurur, nedenini okur, itiraz eder, verisini yönetir |
| İşveren | Selin A. | İlanı düzeltir, başvurulara bakar, karar verir |
| İtiraz masası | Murat D. | İtiraza insan gözüyle bakar, sözlük düzeltmesi önerir |
| Veri | Deniz K. | Verinin ne için kullanılacağına ve sözlüğe karar verir |
| Model | Ayça T. | Önerinin hesabını verir, kural sürümünü canlıya alır, sistemi durdurur |
| Risk ve uyum | Zehra P. | Uyarı sınırını koyar, yeniden açmayı onaylar |
| Kayıt ve hukuk | Denetçi, Hukuk ve KVKK | Eski kararı yeniden kurar, KVKK başvurusunu yanıtlar |
| Teknik ekip | Veri Platformu Ekibi | Hattı, gizlemeyi, erişim kuralını ve testleri çalıştırır |

## Sentetik veri nasıl üretildi?

`js/veri-uret.js`, 43 numaralı tohumla 4.000 başvuru üretir. Aynı tohum her zaman aynı veriyi verir. Bunlara elle yazılmış sekiz kişi eklenir (`js/veri.js`). Üretilen her kayıtta `uretilmis` işareti vardır. Gerçek bir kişiye ait hiçbir bilgi yoktur.

| Ne? | Belirlediğimiz dağılım |
| --- | --- |
| Yaş | 18–24 %22, 25–34 %34, 35–44 %22, 45 ve üstü %22 |
| Cinsiyet | kadın %49, erkek %51 |
| Bölge | Marmara %36, Ege ve Akdeniz %25, İç Anadolu %17, Doğu ve Güneydoğu %13, Karadeniz %9 |
| Bu üç bilgiyi kendi isteğiyle paylaşan | %70 |
| Dosya türü | PDF %36, site formu %33, taranmış %18, Word %13 |
| Niteliğe gerçekten sahip olan | telefon %62, bilgisayar %72, yazı %66, İngilizce %45, ev aletleri %28 |
| Okunamayan | taranmış dosyaların %32'sinde bir bölüm, %9'unda tamamı |
| Üniversite yazan | %55; beş okulun 21 ayrı yazımı |

**Bilerek koyduğumuz sorun:** Nitelikler yaşa, cinsiyete ve bölgeye bağlı değil. Yalnız eski iş adını ("santral", "sekreter") yazma olasılığı yaşla artıyor: %3, %5, %12, %30. Sistem bu sözcükleri tanımadığı için 45 yaş üstündekiler daha az öne çıkıyor. Yani fark adaylardan değil, sistemden geliyor.

Yaş, cinsiyet, bölge ve uzman yanıtı ayrı tutulur; sıralama bunları hiç görmez. Veriyi incelemek için: `veri/` klasörü.

## Sınırlar

- **Özetler gerçek değil.** Dil modeline bağlanmadık; özetleri elle yazdık. Özetin denetimi ise gerçekten çalışıyor.
- **Sunucu yok.** Rol değiştirmek giriş yapmak değildir ve veri tarayıcıda durur. Gerçek üründe erişim kuralı ve kayıt mührü sunucuda olmalı (H6 s.7).
- **Kayıtlar yalnız sizin tarayıcınızda saklanır.** Başka bilgisayarda görünmez.
- **21 günlük geçmiş kurgudur.** Satırlar gerçek işlemlerle kuruldu ama o günler yaşanmadı.
- **Kurallar cümleyi anlamaz, sözcük arar.** "Çağrı merkezi yazılımı sattım" cümlesini de telefon deneyimi sayar.
- **Gizleme dolaylı sözleri kaçırabilir.** Listede olmayan ve küçük harfle yazılmış okul adı gizlenmez.
- **Denemeleri Claude yaptı.** Tarayıcıda düğmelere basılarak denendi; bu bir kullanıcı testi değildir.

## Klasörler

| Yer | Ne işe yarar? |
| --- | --- |
| `index.html`, `css/`, `js/` | Uygulama. Açıklaması: `docs/kod-rehberi.md` |
| `docs/yonetisim-dosyasi.md` | Yönetişim Dosyası'nın tam metni |
| `docs/hoca-kurallari.md` | Hocanın 80 maddesi: karşılandı mı, nerede? |
| `docs/yz-gunlugu.md` | Yapay Zeka Kullanım Günlüğü ve girilen promptlar |
| `docs/kararlar.md` | On iki karar, elenen seçenekler, varsayımlar |
| `docs/vaka-kontrol.md` | Vakadaki 16 bilgi ve 23 soru |
| `docs/ekranlar.md` | Her ekran vakadaki hangi soruna yanıt veriyor? |
| `docs/kod-rehberi.md` | Hangi dosya ne yapıyor, hoca ne sorabilir? |
| `docs/kanit/` | Testlerin ve denemelerin çıktıları |
| `testler/` | Birim testleri |
| `araclar/` | Tek dosyayı, belgeleri ve CSV'yi üreten betikler |
| `veri/` | Sentetik verinin CSV hâli |
| `lisanslar/` | Yazı tiplerinin ve simgelerin lisansları |

## Komutlar

Yalnız geliştirmek isteyenler için; Node 22 ister, başka paket istemez.

| Ne? | Komut |
| --- | --- |
| Testleri çalıştır | `node --test testler/*.test.js` |
| Tek dosya yap | `node araclar/tek-dosya.js surumler/VakaB_uygulama.html` |
| Belgelerdeki listeleri yeniden yaz | `node araclar/belge-uret.js` |
| Sentetik veriyi CSV olarak yaz | `node araclar/veri-yaz.js` |

## Kaynaklar ve lisanslar

- Vaka ve kurallar: Dönem Projesi Yönergesi ve H1–H13 ders slaytları, Ümit Erdem Saltan.
- Kod, metin ve sentetik veri: Claude (Opus 5.6) ile üretildi. Girilen promptlar ve yapay zekanın yanıldığı yerler günlükte.
- Yazı tipleri: Atkinson Hyperlegible Next ve Mono, Kalam; SIL Open Font License 1.1.
- Küçük simgeler: Lucide, ISC lisansı. Rol logoları, köprü ve Yakamoz işareti bu proje için çizildi.
