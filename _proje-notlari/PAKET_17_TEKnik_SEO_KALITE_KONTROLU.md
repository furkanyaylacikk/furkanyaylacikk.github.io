# PAKET 17 — Teknik SEO ve Web Sitesi Kalite Kontrolü

## Bu pakette yapılanlar
- Paket 16 kaynak alınarak sayfaların mevcut URL yapısı, başlıkları, açıklamaları ve içerikleri korunmuştur.
- Arama motorları dışındaki sosyal paylaşım önizlemeleri için sayfalara Twitter Card başlık/açıklama/özet kartı metaverileri eklenmiştir.
- Tarayıcı arayüzü için eksik olan tema rengi metaverisi eklenmiştir.
- 404 sayfası `noindex,follow` olarak bırakılmıştır; site haritasına eklenmemiştir.
- Sitemap ve robots.txt mevcut adresleri korunmuştur.

## Kaynak paket üzerinde yapılan statik kontroller
- 39 HTML dosyası bulundu (38 içerik sayfası + 404).
- 38 içerik sayfasında birer H1 başlığı bulunuyor.
- 38 içerik sayfasında title, meta description ve canonical alanları bulunuyor.
- Sitemap içinde 38 içerik URL'si yer alıyor; 404 sayfası hariç tutulmuş.
- İncelenen yerel HTML bağlantılarında çözümlenemeyen göreli bağlantı bulunmadı.
- Görsellerde alt niteliği eksik img etiketi tespit edilmedi.
- Robots.txt içinde sitemap adresi tanımlı.

## Önemli sınır
Bu kontroller ZIP içindeki kaynak kod üzerinde yapılmıştır. Canlı sitenin Google tarafından taranma/indexlenme durumu, gerçek mobil performans, Core Web Vitals, erişilebilirlik, sunucu yanıtları ve Search Console hataları bu ZIP kontrolüyle doğrulanamaz. Yayına aldıktan sonra Search Console ve PageSpeed Insights üzerinden ayrıca kontrol edilmelidir.

## Yayına alma
`editable` klasörünün içeriği mevcut yayınlama yönteminizle site kök dizinine aktarılmalıdır. ZIP'in kendisini web sunucusunda açmak yerine, önceki paketlerdeki klasör düzeni korunmalıdır.
