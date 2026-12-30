# Paket 21 — Kaygı başlığı, Konya / Meram adlandırması ve tipografi kontrolü

## İçerik düzeltmeleri
- Çalışma Alanları dizinindeki `Kaygı` kart başlığı büyük harfle başladı.
- Kaygı çalışma alanı sayfasının `<title>`, sosyal paylaşım başlıkları, yapılandırılmış veri adı ve breadcrumb etiketi `Kaygı` biçiminde eşitlendi.
- Kaygı sayfasındaki küçük harfle başlayan alt başlık `Kaygı, kaçınma ve güvence arama döngüsü` olarak düzeltildi.
- Ayrı çalışma alanı sayfalarındaki ilgili bağlantı etiketleri de `Kaygı` biçiminde eşitlendi.

## Konum adlandırması
- Yüz yüze hizmet sayfasının adı `Konya / Meram’da Yüz Yüze Psikolojik Danışmanlık` olarak düzenlendi.
- Başlık; sayfa başlığı, meta açıklama, Open Graph/Twitter başlıkları, yapılandırılmış veri, breadcrumb ve görünür H1 alanlarında eşitlendi.
- Sitedeki ilgili hizmet yönlendirmeleri ve yer açıklamalarında `Konya Meram` bitişik kullanımı `Konya / Meram` biçiminde tutarlılaştırıldı.
- URL ve canonical adresleri değiştirilmedi.

## Tipografi kontrolü
- Ortak `assets/typography.css` dosyası tüm sayfalarda kullanıldığı şekilde korundu.
- Çalışma alanı kartlarındaki doğrudan H2 başlıkları 22 px kart başlığı ölçeğine bağlandı; böylece bölüm başlıklarıyla aynı boyutta görünmeleri önlendi.
- Blog içeriğindeki H4 başlıklarının önceki 22 px istisnası kaldırıldı; genel H4 standardı olan 18 px ile eşitlendi.
- Başlık ve gövde metinlerinin renkleri, font aileleri, sayfa yerleşimi ve bağlantıları değiştirilmedi.

## Kontrol sonuçları
- Bu paket, Paket 20 ZIP dosyasından türetilmiştir.
- Tipografi CSS bağlantısı: 42/42 HTML sayfasında mevcut.
- CSS sözdizimi: hata bulunmadı.
- Başlık taraması: küçük harfle başlayan H1–H6 başlığı bulunmadı.
- Konum adı taraması: eski `Konya Meram` bitişik biçimi bulunmadı.
- Kaygı sayfası title, Open Graph, Twitter, H1, breadcrumb ve kart metinleri kontrol edildi.
- Yüz yüze hizmet sayfasında title, meta, Open Graph, Twitter, yapılandırılmış veri, breadcrumb ve H1 eşitlendi.
- Canonical URL ve sayfa URL'leri değiştirilmedi.
- Yerel bağlantı taramasında `index.html` içindeki `profil.jpg` referansının dosyası bulunamadı. Bu referans Paket 20'de de bulunuyordu; görsel dosyası pakette olmadığı için tahmini bir fotoğrafla değiştirilmedi.
- Bu çalışma ortamında Chromium görsel testi başlatılamadığı için gerçek tarayıcıda masaüstü/mobil ekran görüntüsü testi tamamlanmış sayılmaz. Bu pakette tipografi kontrolü ortak CSS ve sayfa kaynakları üzerinden statik olarak doğrulanmıştır.
