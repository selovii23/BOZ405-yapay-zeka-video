# PROTOTİP PLANI HAZIRLAMA
## Yapay Zekâ Destekli Mikro Öğrenme Videoları

**Ankara Üniversitesi – Bilgisayar ve Öğretim Teknolojileri Eğitimi (BÖTE)**  
**Ders:** Proje Geliştirme  
**Danışman:** Prof. Dr. Mehmet Tekerek  
**Hazırlayanlar:** Selcan Kaykıl – Ebru Şipka  
**Ödev:** BOZ405 – ÖDEV01001  
**Prototip adı:** 60 Saniyede Öğren  
**Ankara – 2026**

---

## 1. Kısa Özet

Bu projenin amacı, yapay zekâ araçlarıyla hazırlanan en fazla bir dakika uzunluğundaki mikro öğrenme videolarının izleyici etkileşimi ve öğrenme üzerindeki etkisini incelemektir. Hedef kitle, kısa ve anlaşılır içeriklerle yeni bilgiler edinmek isteyen lise ve üniversite öğrencileri ile genel internet kullanıcılarıdır.

Prototip; beyin, hafıza, dikkat ve öğrenme konularında kısa videoları bir araya getiren, her videonun sonunda bir bilgi sorusu ve kısa geri bildirim sunan dijital bir içerik deneyimidir. Çözülmek istenen problem, uzun içeriklere zaman ayıramayan kullanıcıların güvenilir bilgiyi hızlıca öğrenmekte zorlanabilmesidir. Çözüm olarak tek öğrenme hedefine odaklanan, görsel ve işitsel anlatımla desteklenen kısa videolar hazırlanacaktır.

Yapay zekâ metin, görsel ve ses üretiminde yardımcı olacak; bilimsel doğruluk ekip tarafından akademik kaynaklardan kontrol edilecektir. İlk prototip YouTube üzerinde yayımlanacak videolar ve bağlantılı kısa anket/bilgi sorularından oluşacaktır. Uygulama, mevcut telefon ve bilgisayarlarla yürütülebileceği için düşük maliyetlidir. Yenilik yönü, yapay zekâ ile hızlı içerik üretimini video sonrası bilgi kontrolü ve izleyici verileriyle birlikte değerlendirmesidir. İzlenme sayısı tek başına öğrenme kanıtı sayılmayacak; izleyici tutma, anket yanıtları ve bilgi testi sonuçları birlikte incelenecektir.

## 2. Prototip Tipinin Tanımlanması

**Seçilen prototip türü: Medium Fidelity (orta sadakatli dijital mockup).**

Projenin ilk aşamasında çalışan bir mobil uygulama veya özel yazılım geliştirmek yerine YouTube video sayfası, video akışı ve video sonu mini test ekranını temsil eden dijital taslak hazırlanacaktır. Bu seçim, ekibin yazılım geliştirme süresini ve maliyetini artırmadan kullanıcı akışını test etmesine olanak verir. Low Fidelity kâğıt çizimine göre daha anlaşılır bir kullanıcı deneyimi sunar; High Fidelity işlevsel sistem geliştirmeye göre daha kısa sürede tamamlanabilir. Kaynak ve zaman kısıtları dikkate alındığında orta sadakatli prototip en uygun seçenektir. İlk testlerden sonra gerekli düzenlemeler yapılırsa işlevsel prototipe geçilebilir.

### Prototip ekranlarının taslağı

**Ekran 1 – Video seçimi**
- “Beynimiz neden unutur?”, “Dikkat neden dağılır?” ve “Uyku ve öğrenme” gibi konu başlıkları listelenir.
- Kullanıcı izlemek istediği videoyu seçerek başlatır.

**Ekran 2 – Mikro öğrenme videosu**
- Video süresi en fazla 60 saniyedir.
- Duraklatma ve tekrar izleme seçenekleri bulunur.
- Altyazı açılıp kapatılabilir.

**Ekran 3 – Öğrenme kontrolü**
- Videonun konusuyla ilgili kısa çoktan seçmeli soru gösterilir.
- Kullanıcı yanıt verdikten sonra doğru yanıt ve kısa açıklama sunulur.
- Ardından memnuniyet anketine yönlendirme yapılır.

## 3. BOM – Malzeme İhtiyaç Listesi

Maliyetler 2026 yılı için yaklaşık planlama tahminidir; ücretsiz planların koşulları ve güncel fiyatlar satın alma öncesinde kontrol edilmelidir. Ekipte mevcut telefon ve bilgisayar bulunduğu varsayılmış, bu nedenle yeni cihaz satın alımı bütçeye eklenmemiştir.

| Parça / hizmet | Adet | Birim fiyat (₺) | Toplam (₺) |
|---|---:|---:|---:|
| Canva / tasarım aracı (1 aylık tahmini) | 1 | 300 | 300 |
| AI metin üretim aracı (1 aylık tahmini) | 1 | 600 | 600 |
| AI seslendirme aracı (1 aylık tahmini) | 1 | 400 | 400 |
| Video düzenleme yazılımı (ücretsiz) | 1 | 0 | 0 |
| YouTube kanal ve yayınlama | 1 | 0 | 0 |
| Google Forms anketi | 1 | 0 | 0 |
| İnternet / veri kullanımı payı | 1 | 250 | 250 |
| Kulaklık / mikrofon (mevcut ekipman) | 1 | 0 | 0 |
| Yedekleme / bulut depolama (ücretsiz kota) | 1 | 0 | 0 |
| **TOPLAM** | | | **1.550** |

Alternatif maliyet yaklaşımı: Ücretli AI hizmetleri yerine ücretsiz kullanım kotaları ve açık kaynaklı video düzenleme araçları seçilirse nakit maliyet düşürülebilir. Bunun karşılığında üretim süresi uzayabilir veya bazı özellikler sınırlanabilir. Bu nedenle ilk prototipte yalnızca gerekli araçlara bütçe ayrılması planlanmıştır.

## 4. Teknik Plan

Montaj ve entegrasyon adımları sırasıyla şöyledir:

1. Beyin, hafıza, dikkat ve öğrenme başlıkları belirlenir.
2. Her video için tek bir öğrenme hedefi ve 45–60 saniyelik metin hazırlanır.
3. Metindeki bilimsel iddialar akademik kaynaklardan kontrol edilir.
4. Yapay zekâ ile görsel ve ses taslağı oluşturulur.
5. Video düzenleme aracında ses, altyazı, görsel ve kaynak notları birleştirilir.
6. Ekip içi kalite kontrolünden sonra video YouTube'a yüklenir.
7. Video sonu anketi ve bilgi testi bağlantısı açıklamaya veya sabit yoruma eklenir.
8. YouTube Analytics ve anket verileri kaydedilip değerlendirilir.

**Kritik bağımlılıklar:** Video metni onaylanmadan ses ve görsel üretimine geçilmemelidir; aksi durumda yeniden üretim gerekir. Seslendirme ve görseller tamamlanmadan kurgu yapılamaz. Video kalite kontrolünden geçmeden yayımlanmamalıdır. Anket bağlantısı ve gizlilik bilgilendirmesi hazır olmadan katılımcı verisi toplanmamalıdır.

**Teknik zorluklar ve çözümler:**
- Yapay zekânın yanlış bilgi üretmesi akademik kaynak kontrolüyle,
- Sesin doğal olmaması alternatif seslendirme veya ekip içi kayıtla,
- Görsel ve sesin senkron tutmaması zaman çizelgesi düzenlemesiyle,
- Telif riski lisansı açık materyal kullanımıyla,
- Düşük izlenme ise başlık, kapak ve paylaşım biçiminin test edilmesiyle azaltılacaktır.

**Gerekli araçlar:** Yapay zekâ metin/görsel/ses araçları, Canva veya benzeri tasarım aracı, CapCut veya benzeri video düzenleyici, YouTube Studio/Analytics, Google Forms ve Google Sheets.

### Sistemin temel iş akışı

1. İçerik hazırlama: akademik kaynaklardan yararlanılarak yapay zekâ ile metin taslağı oluşturma.
2. Editör kontrolü: bilimsel doğruluk, anlatım ve süre kontrolü.
3. YouTube: videonun yayımlanması ve Analytics verilerinin izlenmesi.
4. Katılımcı: videoyu izleme, mini test ve anketi yanıtlama.
5. Veri değerlendirme: izlenme, izleyici tutma, test ve anket sonuçlarını birlikte inceleme.

## 5. Test Planı

Testler, prototipin anlaşılabilirliğini, teknik kalitesini ve öğrenme kontrolünü değerlendirmek üzere küçük bir pilot grupla yürütülecektir. İlk pilot için 10–15 gönüllü kullanıcı hedeflenmektedir; bu sayı bilimsel genelleme için değil, ilk kullanılabilirlik sorunlarını görmek içindir.

| Test senaryosu | Uygulama ve ölçütler | Başarı ölçütü |
|---|---|---|
| 1. Kullanılabilirlik ve anlaşılabilirlik | 5 kullanıcı videoyu açar, izler ve mini teste ulaşır. Görev tamamlama, bağlantı hatası ve anlaşılabilirlik (1–5) ölçülür. | Kullanıcıların en az %80'i yardımsız tamamlar; ortalama anlaşılabilirlik ≥4/5. |
| 2. Video teknik kalite testi | 3 farklı cihazda ses, altyazı, görüntü, yüklenme ve toplam süre kontrol edilir. | Tüm cihazlarda oynatma; kritik ses/görüntü hatası olmaması; video ≤60 sn. |
| 3. Öğrenme ve memnuniyet testi | 10–15 gönüllü video öncesi ve sonrası kısa bilgi sorularını yanıtlar; memnuniyet anketi doldurur. | Son test ortalaması ön testten yüksek; memnuniyet ortalaması ≥4/5. Sonuçlar pilot bulgusu olarak raporlanır. |

## 6. Zaman Çizelgesi

Çalışma altı haftada tamamlanacak şekilde planlanmıştır. Aşamalar birbirine bağlıdır; özellikle tasarım ve prototipleme aşamaları keşif ve içerik hedeflerinin netleşmesine bağlıdır.

| Aşama | 1. hf | 2. hf | 3. hf | 4. hf | 5. hf | 6. hf |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Keşif ve hedef kitle | ● | | | | | |
| Tasarım ve senaryo | ● | ● | | | | |
| Prototipleme | | ● | ● | | | |
| Test | | | | ● | | |
| İterasyon / iyileştirme | | | | | ● | |
| Sonuçlandırma ve rapor | | | | | | ● |

**Faz süreleri:** Keşif 1 hafta; tasarım 2 hafta; prototipleme 2 hafta; test 1 hafta; iterasyon ve sonuçlandırma testle eş zamanlı başlayıp son iki haftada tamamlanacaktır. Gantt tablosunda her fazın ana çalışma haftası gösterilmiştir.

## 7. İterasyon Planı

İlk testlerden sonra aşağıdaki üç iyileştirme önceliklendirilecektir. Bunlar henüz gerçekleşmiş test sonucu değil, test verilerine göre doğrulanacak iyileştirme kararlarıdır.

**1. Bilgi yoğunluğunu azaltma:** Testte kullanıcılar videoyu takip etmekte zorlanır veya anlaşılabilirlik puanı düşük çıkarsa, video başına bilgi sayısı azaltılacak ve tek ana mesaj korunacaktır. Beklenen fayda, izleyicinin temel bilgiyi daha kolay anlamasıdır.

**2. Altyazı ve ses kalitesini geliştirme:** Kullanıcılar sesi anlamakta zorlanır veya farklı cihazlarda ses seviyesi değişirse, altyazı boyutu, konuşma hızı ve ses dengesi düzenlenecektir. Beklenen fayda, erişilebilirlik ve izleme deneyiminin artmasıdır.

**3. Video sonu testini sadeleştirme:** Katılımcılar test bağlantısını bulamaz veya soruları uzun bulursa, tek/iki kısa soruluk sade bir ekran kullanılacak ve bağlantı video sonunda görünür hâle getirilecektir. Beklenen fayda, test tamamlama oranının artması ve öğrenme verisinin daha eksiksiz toplanmasıdır.

Bu yaklaşım Tasarım Tabanlı Araştırma (DBR) döngüsünü izler: problemi ve kullanıcı ihtiyacını belirleme, çözümü tasarlama, prototipi geliştirme, gerçek kullanıcılarla test etme, veriye göre iyileştirme ve yeni sürümü yeniden değerlendirme. Her döngüde alınan kararlar ve değişiklik gerekçeleri kayıt altına alınacaktır.

## 8. Kaynaklar ve İpuçları

1. Interaction Design Foundation. (t.y.). *Prototyping*. https://www.interaction-design.org/literature/topics/prototyping
2. Interaction Design Foundation. (t.y.). *Paper prototyping*. https://www.interaction-design.org/literature/topics/paper-prototyping
3. Interaction Design Foundation. (t.y.). *Rapid prototyping*. https://www.interaction-design.org/literature/topics/rapid-prototyping

Bu prototip, kaynak ve zaman kısıtları nedeniyle dijital mockup ve YouTube tabanlı deneyim olarak sınırlandırılmıştır. Testlerden elde edilecek gerçek verilerle yeni sürüm geliştirilecektir.
