# Paket 18 – Anasayfa ve Blog Düzenlemeleri

## Anasayfa kapsamı

Aşağıdaki bölümler, ayrı sayfaları bulunduğu için yalnızca anasayfadan kaldırılmıştır; ilgili sayfalar ve ana menü bağlantıları korunmuştur:

- Hakkımda → `/hakkimda/`
- Psikolojik Danışmanlık Hizmetleri ve Süreçte Ele Alınan Temalar → `/psikolojik-danismanlik/` ve ilgili çalışma alanları
- Farkındalık & Psikoloji / Yazılarım & Paylaşımlar → `/blog/`
- Bilgi Rehberi / Sıkça Sorulan Sorular → ilgili sayfalar ve `/iletisim/`

Yaklaşımlar bölümü, Değerler ve Yaşam Dengesi İbresi, randevu/iletişim alanı, menü, logo ve diğer mevcut işlevler korunmuştur. Alt bilgi bağlantıları kaldırılan anasayfa bölümleri yerine ilgili özel sayfalara yönlendirilmiştir.

## Blog konu taksonomisi

| Dizin filtresi | Yazı | Görünür etiket(ler) |
|---|---|---|
| Kaygı ve duygusal zorlanmalar | Kaygı Nedir? | Kaygı |
| Kaygı ve duygusal zorlanmalar | Gelecek Kaygısı | Kaygı |
| Stres ve farkındalık | Stres Nedir? | Stres |
| Stres ve farkındalık | Stres Anında Otomatik Pilottan Farkındalıklı Yanıta Geçiş | MBSR |
| Ergenlik ve eğitim | Ergenlik Döneminde Duygusal Değişimler | Ergenlik |
| Ergenlik ve eğitim | Sınav Kaygısı | Eğitim, Akademik |
| ACT ve psikolojik esneklik | Bilişsel Ayrışma | ACT |
| ACT ve psikolojik esneklik | Hedefler mi, Değerler mi? | Değerler Odaklı |
| Psikolojik danışmanlık | Psikolojik Danışmanlık Nedir? | Rehber |

Kural: Dizin filtresi ana konu grubunu, etiket ise yazının daha dar konusunu gösterir. Aynı yazının dizin kartı, sayfa başlığı/etiketi ve kırıntı yolu bu eşleştirmeyle tutarlı kalmalıdır. Sınav Kaygısı için `Eğitim` üst alan, `Akademik` özgül etiket olarak birlikte kullanılır.

## Blog içerik düzeltmeleri

- İlgili içerik alanlarının hatalı paragraf/section iç içe geçişi düzeltildi; etiket `İlgili içerik:` biçiminde, ilgili başlığın önüne alındı.
- Türkçe imla, sözcük tekrarı, ek uyumu ve cümle başı büyük harfleri düzeltildi.
- Kaynak adlarında WHO ve NICE kurum adları ile özgün kaynak başlıkları tutarlılaştırıldı.
- ACT meta-analizine verilen açıklama iki yazıda aynı biçime getirildi.
- MBSR yazısındaki kısa uygulama, yaklaşık 30 saniyelik mikro duraklama olarak tanımlandı; 3 dakikalık nefes alanı ile aynı yapılandırılmış uygulama olmadığı belirtildi. Adımlar numaralı listeye dönüştürüldü.
- Ergenlik yazısındaki benzer destek başlıkları tek bölümde birleştirildi.
- Psikolojik danışmanlık yazısındaki tavsiye verme tekrarlarından biri kaldırıldı; daha açıklayıcı soru-cevap bölümü korundu.

## Paket notu

Bu dosya mevcut ZIP arşivinden türetilmiştir. Ayrı sayfalar silinmemiş, URL'ler değiştirilmemiş, görsel kimlik ve ana işlevlere müdahale edilmemiştir.

## Paket 19 — Ortak tipografi standardı (30 Aralık 2026)

- Tüm 42 HTML sayfasına ortak `/assets/typography.css` dosyası bağlandı.
- H1, H2, H3 ve H4 başlıklarının ölçüleri tek bir responsive tipografi ölçeğinde birleştirildi.
- Blog kartı başlıkları sayfa bölüm başlıklarından bir kademe küçük olacak şekilde sabitlendi.
- Blog yazılarının ana gövde metni ve çalışma alanı açıklamaları mobil ve masaüstünde 16 px temel ölçüye getirildi; satır aralıkları okunabilirlik için düzenlendi.
- Kart açıklamaları 14 px; etiket, tarih ve breadcrumb gibi yardımcı metinler 12 px sınıfında bırakıldı.
- Renk paleti, font aileleri, bileşen yerleşimi, sayfa URL'leri ve mevcut etkileşimler değiştirilmedi.
- Kontroller: 42/42 HTML sayfasında ortak CSS bağlantısı, CSS sözdiziminde dengeli bloklar, yerel mutlak bağlantı kontrolünde kırık yol bulunmaması. Chromium ile masaüstü ve mobil viewport'larda H1/H2/gövde font ölçüleri doğrulandı. Harici CDN kaynakları test ortamında engellendiğinden tam görsel düzen doğrulaması yapılmış sayılmaz.
