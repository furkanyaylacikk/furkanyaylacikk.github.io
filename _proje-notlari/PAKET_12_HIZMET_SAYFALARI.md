# Paket 12 – Psikolojik Danışmanlık Hizmet Sayfaları

## Kapsam
Paket 11 temel alınarak aşağıdaki beş hizmet sayfası kapsamlı biçimde yeniden düzenlenmiştir:
- `/psikolojik-danismanlik/online/`
- `/psikolojik-danismanlik/konya-yuz-yuze/`
- `/psikolojik-danismanlik/yetiskinlerle/`
- `/psikolojik-danismanlik/ergenlerle/`
- `/psikolojik-danismanlik/ciftlerle/`

## Yapılanlar
- Her sayfanın içerik akışı özgünleştirildi ve kapsamı genişletildi.
- Kullanıcının hizmet biçimini ve başvuru sürecini anlayabilmesi için süreç, uygunluk, hazırlık ve başvuru bilgileri eklendi.
- Her sayfaya beş görünür SSS eklendi ve içerikle eşleşen tek FAQPage JSON-LD üretildi.
- Her sayfada WebPage ve BreadcrumbList yapılandırılmış verileri düzenlendi.
- SEO title, meta description, canonical, Open Graph ve X/Twitter summary card etiketleri düzenlendi.
- Çalışma alanları, yaklaşımlar ve diğer hizmet sayfalarına bağlamsal iç bağlantılar eklendi.
- Ön görüşme/randevu CTA'sı iletişim sayfasına yönlendirildi.
- Bilimsel/mesleki kaynaklar görünür bağlantılar halinde eklendi.
- Online hizmet, Türkiye geneli ve yurt dışında yaşayan Türkçe konuşanlara erişim odağıyla öne çıkarıldı.
- Ergenlerle çalışma sayfasında gelişimsel uygunluk, ebeveyn katılımı, gizlilik sınırları ve güvenlik konusu; çiftlerle çalışma sayfasında ise ortak katılım, gizlilik ve şiddet/tehdit durumlarında güvenlik önceliği açıklandı.

## Korunanlar
- Mevcut renk paleti, tipografi, sayfa kabuğu, navigasyon, logo, footer ve responsive sınıflar.
- Sayfalardaki mevcut JavaScript blokları ve menü etkileşimi.
- Mevcut iletişim/randevu yönlendirmesi; yeni bir form veya backend eklenmedi.
- Var olan URL yapıları.

## Kontrol sonuçları
- Beş sayfanın her birinde tek H1 bulunuyor.
- Her sayfada bir FAQPage JSON-LD ve beş görünür SSS var.
- Üç JSON-LD bloğu (WebPage, FAQPage, BreadcrumbList) JSON olarak ayrıştırılabiliyor.
- Yeni iç bağlantıların hedefleri mevcut.
- Beş sayfanın mevcut JavaScript blokları ve menü onclick davranışları kaynak ZIP ile aynı.
- Mevcut sayfa kabuğu korunmuştur.

## Bilinen, bu pakette kapsam dışı bırakılan önceki sorunlar
Tam site taramasında Paket 11'den devralınan iki bağlantı sorunu görüldü:
- Ana sayfa `profil.jpg` dosyasına referans veriyor; dosya ZIP içinde bulunmuyor.
- İletişim sayfasındaki `/#randevu` bağlantısının ana sayfada karşılık gelen hedefi bulunmuyor.
Bunlar hizmet sayfası kapsamı dışında olduğu için bu pakette değiştirilmedi; sonraki teknik/son denetim listesine aktarılmalıdır.

## Bilimsel ve mesleki kaynaklar
- American Psychological Association – Telehealth and telepsychology: https://www.apa.org/practice/telehealth-telepsychology
- WHO – Psychological interventions implementation manual: https://iris.who.int/bitstream/handle/10665/376208/9789240087149-eng.pdf
- WHO – mhGAP guideline: https://www.who.int/publications/i/item/9789240084278
- WHO – Adolescent mental health: https://www.who.int/news-room/fact-sheets/detail/adolescent-mental-health
- NICE – Depression in adults (NG222): https://www.nice.org.uk/guidance/ng222
- NICE – Self-harm (NG225): https://www.nice.org.uk/guidance/ng225
- Roddy et al. (2020), Meta-analysis of couple therapy: https://pubmed.ncbi.nlm.nih.gov/32551734/
- NICE – Domestic violence and abuse (PH50): https://www.nice.org.uk/guidance/ph50

Not: Bu ZIP için tarayıcı tabanlı görsel regresyon veya gerçek cihazlarda canlı randevu testi yapılmadı. Kod düzeyindeki koruma ve yapısal kontroller yapıldı; kapsamlı son denetim proje planındaki son aşamada gerçekleştirilecektir.
