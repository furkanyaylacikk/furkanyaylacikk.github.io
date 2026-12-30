# Paket 13 – Hakkımda ve Yaklaşımlar

## Kapsam
Paket 12 temel alınarak aşağıdaki dört sayfa geliştirildi:
- `/hakkimda/`
- `/yaklasimlar/`
- `/yaklasimlar/act/`
- `/yaklasimlar/mbsr/`

## Yapılanlar
- Hakkımda sayfası; eğitim, mevcut sayfada yer alan mesleki deneyim, çalışma anlayışı, etik ilkeler ve ilgili sayfalara iç bağlantılarla genişletildi.
- ACT sayfası; psikolojik esneklik, altı temel süreç, danışmanlık sürecindeki kullanım, araştırma bulguları ve kanıt sınırlılıklarıyla özgünleştirildi.
- MBSR sayfası; programın tanımı, uygulama bileşenleri, danışmanlık görüşmelerinde mindfulness temelli uygulamalar, araştırma bulguları ve güvenlik/uygunluk sınırlarıyla genişletildi.
- Yaklaşımlar ana sayfası, ACT ve MBSR arasında ayrım yapan ve ayrıntılı sayfalara yönlendiren bir giriş sayfası haline getirildi.
- Sayfa başlıkları, meta açıklamaları, canonical, Open Graph ve X/Twitter kartı meta alanları düzenlendi.
- ACT ve MBSR sayfalarına görünür SSS alanları ile aynı soruları içeren tek FAQPage JSON-LD eklendi. Hakkımda ve yaklaşım ana sayfasına uygun Person/WebPage ve BreadcrumbList verileri eklendi.
- Hakkımda sayfasındaki eğitim/mesleki geçmiş bilgileri mevcut sayfada yer alan bilgilerle sınırlı tutuldu; yeni sertifika, unvan veya çalışma yılı iddiası eklenmedi.
- MBSR sayfasında standart sekiz haftalık grup programı sunulduğu iddia edilmedi; psikolojik danışmanlık sürecinde ihtiyaç doğrultusunda mindfulness temelli uygulamalardan yararlanılması olarak açıklandı.
- ACT ve MBSR için araştırma bulguları dengeli aktarıldı; kesin sonuç, herkese uygunluk veya diğer yöntemlerden üstünlük iddiası kullanılmadı.

## Korunanlar
- Mevcut site tasarım dili, renkler, tipografi, logo, header, footer ve URL yapısı.
- Navigasyon ve mobil menü yapısı; randevu/iletişim bağlantısı.
- Paket 12'de oluşturulan beş psikolojik danışmanlık hizmet sayfası ve diğer mevcut dosyalar.

## Kod düzeyinde kontroller
- Dört sayfanın her birinde tek H1 kontrol edildi.
- JSON-LD blokları JSON olarak ayrıştırıldı.
- ACT ve MBSR sayfalarında görünür SSS ile FAQPage schema soruları eşleştirildi.
- Yeni iç bağlantı hedefleri ZIP içindeki HTML dosyalarına göre kontrol edildi.
- Mevcut sayfa kabuğu ve header/footer yapıları korundu.
- ZIP bütünlüğü `testzip()` ile doğrulandı.

## Bilimsel ve mesleki kaynaklar
- Macri, J. A. & Rogge, R. D. (2024). ACT psikolojik esneklik süreçleri üzerine sistematik derleme ve meta-analiz: https://pubmed.ncbi.nlm.nih.gov/38615492/
- Zou ve ark. (2025). Depresyonda ACT üzerine meta-analiz: https://pmc.ncbi.nlm.nih.gov/articles/PMC12210942/
- Gower ve ark. (2026). ACT'nin diğer psikolojik müdahalelerle karşılaştırılması: https://pubmed.ncbi.nlm.nih.gov/42526063/
- Pan ve ark. (2024). Üniversite öğrencilerinde MBSR üzerine sistematik derleme: https://pubmed.ncbi.nlm.nih.gov/38414520/
- NCCIH. Meditation and Mindfulness: Effectiveness and Safety: https://www.nccih.nih.gov/health/meditation-and-mindfulness-effectiveness-and-safety
- WHO. MBSR değerlendirmesi: https://iris.who.int/bitstream/handle/10665/374726/9789240081789-eng.pdf?sequence=1#page=137

## Sınırlar / son denetime aktarılacaklar
- Tarayıcı tabanlı görsel regresyon, gerçek mobil cihaz testi, Lighthouse ölçümü ve canlı randevu/WhatsApp uçtan uca testi bu paket üretiminde yapılmadı.
- Paket 12 notunda belirtilen devralınmış `profil.jpg` eksikliği ve `/#randevu` hedefi sorunu bu pakette kapsam dışı bırakıldı; Paket 19 genel denetim listesinde tutulmalıdır.
- SEO meta alanlarının ve yapılandırılmış verinin varlığı arama sıralaması veya zengin sonuç gösterimi garantisi değildir.
