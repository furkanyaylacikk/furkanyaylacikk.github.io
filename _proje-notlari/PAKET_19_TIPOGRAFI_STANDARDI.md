# Paket 19 — Ortak Tipografi Standardı

**Tarih:** 30 Aralık 2026  
**Temel dosya:** `assets/typography.css`

## Amaç

Web sitesindeki başlık ve gövde metinlerinin farklı sayfalarda birbirinden kopuk ölçülerde görünmesini önlemek; okunabilir ve sürdürülebilir ortak bir yazı ölçeği oluşturmak.

## Uygulanan ölçü sistemi

| Öğe | Ölçü | Kullanım |
|---|---:|---|
| H1 | 36–52 px (responsive) | Sayfanın ana başlığı |
| H2 | 24–31 px (responsive) | Ana bölüm başlıkları |
| H3 | 20–24 px (responsive) | Alt bölüm başlıkları |
| H4 | 18 px | Daha alt düzey başlıklar |
| Blog metni | 16 px | Uzun biçimli ana içerik |
| Çalışma alanı metni | 16 px | Uzun biçimli açıklamalar |
| Kart açıklaması | 14 px | Blog ve içerik kartları |
| Etiket / tarih / breadcrumb | 12 px | Yardımcı arayüz metinleri |

Blog yazılarının gövde metinleri mobilde de 16 px tutuldu. Satır aralığı 1.8 olarak ayarlandı. Kart başlıkları, sayfa bölümü başlıklarıyla yarışmaması için 22 px olarak belirlendi.

## Uygulama kapsamı

- Ortak CSS dosyası 42 HTML sayfasına bağlandı.
- Tasarım renkleri, font aileleri, sayfa yerleşimleri, URL'ler, menü ve mevcut etkileşimler değiştirilmedi.
- Stil kuralları yalnızca tipografi ölçülerini ve satır aralıklarını düzenler.

## Kontroller

- Ortak CSS bağlantısı: 42/42 HTML sayfası.
- CSS süslü parantez dengesi: geçerli.
- Yerel mutlak dosya yolları: kırık yol bulunmadı.
- Chromium masaüstü ve mobil viewport ölçümünde başlık ve gövde font değerleri kontrol edildi.
- Harici CDN kaynakları test ortamında engellendiği için tam sayfa görsel kontrolü tamamlanmış sayılmaz.
