# Paket 15 – Blog ve İçerik Merkezi

## Kapsam
Paket 14 temel alınarak `/blog/` ana sayfası ve mevcut dokuz blog yazısının içerik keşfi ve SEO sunumu geliştirildi. Mevcut yazıların ana metinleri korunmuştur; bilimsel içerik veya yeni iddia eklenmemiştir.

## Yapılanlar
- Blog ana sayfası, açıklayıcı giriş ve bilgilendirme notuyla yeniden düzenlendi.
- Dokuz mevcut yazı beş konu kümesinde sınıflandırıldı: Kaygı ve duygusal zorlanmalar; Stres ve farkındalık; Ergenlik ve eğitim; ACT ve psikolojik esneklik; Psikolojik danışmanlık.
- Blog ana sayfasına istemci tarafında çalışan konu filtresi ve arama alanı eklendi. JavaScript devre dışı olsa da tüm yazı kartları görünür kalır.
- Yazı kartlarında başlık, kısa açıklama, konu etiketi, okuma süresi ve yazı bağlantısı korundu.
- Blog ana sayfasına CollectionPage, ItemList ve BreadcrumbList yapılandırılmış verileri eklendi.
- Dokuz yazının meta açıklamaları, her yazının mevcut içeriğiyle uyumlu olacak biçimde özgünleştirildi.
- Yazı sayfalarındaki ana Article JSON-LD korundu; yinelenen ve blog ana sayfasına ait yanlış Open Graph etiketleri kaldırıldı.
- Yazı sayfalarına Twitter kartı meta alanları ve konu anahtar kelimeleri eklendi.
- Blogdan çalışma alanları, yaklaşımlar ve psikolojik danışmanlık sayfalarına yönlendirme alanı eklendi.
- Yayın tarihi, güncellenme tarihi, yeni uzmanlık/sertifika veya doğrulanmamış kaynak bilgisi üretilmedi.

## İçerik envanteri
1. Kaygı Nedir? Zihnin Sürekli Bir Sonraki İhtimali Düşünmesi
2. Gelecek Kaygısı: Henüz Yaşanmamış Bir Hayatın Yükünü Bugünden Taşımak
3. Stres Nedir? Bazen Sorun Stres Değil, Durmadan Devam Etmektir
4. Stres Anında Otomatik Pilottan Farkındalıklı Yanıta Geçiş
5. Ergenlik Döneminde Duygusal Değişimler: “Beni Kimse Anlamıyor” Dediğinde
6. Sınav Kaygısı: Bazen Sınavdan Çok, Sınavın Anlamından Korkarız
7. Zihnimizle Savaşmayı Bırakmak: Bilişsel Ayrışma Nedir?
8. Hedefler mi, Değerler mi? Hayatın Pusulası
9. Psikolojik Danışmanlık Nedir? İnsan Neden Psikolojik Danışmanlığa Başvurur?

## Editoryal öneriler – henüz yayınlanmış içerik değildir
- İlişki ve çift ilişkileri, depresyon ve duygusal zorlanmalar, travmatik yaşantılar, öfke ve duygu düzenleme, özgüven ve kendilik algısı, kayıp ve yas konularında yeni yazılar planlanabilir.
- Yeni yazılar önce mevcut konu kümelerindeki içerik boşluklarına göre seçilmeli; aynı arama niyetini hedefleyen benzer yazılar çoğaltılmamalıdır.
- Her yeni yazı için arama niyeti, hedef okuyucu, özgün katkı, güvenilir kaynaklar ve ilgili hizmet/çalışma alanı bağlantıları yayın öncesinde belirlenmelidir.
- Klinik/mesleki iddialar güncel ve birincil ya da güçlü derleme kaynaklarla doğrulanmalı; kişisel deneyim veya genel öneri bilimsel kesinlik gibi sunulmamalıdır.

## Kontroller
- Blog ana sayfasında tek H1 ve dokuz yazı kartı kontrol edildi.
- Filtre kategorilerinin kartlardaki data-category değerleriyle eşleşmesi kontrol edildi.
- Her yazı sayfasında canonical ve Article JSON-LD varlığı kontrol edildi.
- Blog iç bağlantılarının ZIP içindeki hedefleri kontrol edildi.
- Yapılandırılmış veriler JSON olarak ayrıştırıldı.
- ZIP bütünlüğü doğrulandı.

## Sınırlar
- Gerçek tarayıcıda görsel/mobil test, Lighthouse ve canlı Google Search Console performans incelemesi yapılmadı.
- Arama filtresi yalnızca blog sayfasında yüklenmiş dokuz yazıyı tarar; sunucu taraflı arama veya sayfalama değildir.
- Structured data, meta açıklamaları ve konu kümeleri sıralama ya da zengin sonuç garantisi vermez.
- Blog yazılarının bilimsel kaynak listeleri bu pakette baştan sona bağımsız akademik denetime tabi tutulmadı; yeni içerik yayınlanmadan önce kaynak kontrolü yapılmalıdır.
