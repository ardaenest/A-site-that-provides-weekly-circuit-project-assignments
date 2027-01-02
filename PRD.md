# PRD: Haftalık Elektronik Proje Rehberi

| | |
|---|---|
| **Durum** | İlk sürüm yayında |
| **Son güncelleme** | 2 Ocak 2027 |
| **Dil** | Türkçe |

> Bu proje, Claude Code'u öğrenmek ve test etmek amacıyla yapılmıştır.

## 1. Özet

Her hafta bir elektronik projesi öneren ve o projeyi KiCad'de çizmeyi adım adım anlatan tek sayfalık site. İlk sürümde kolaydan zora sıralanmış 12 proje var.

## 2. Problem

Elektronikte kendini geliştirmek isteyen biri sırada hangi projeyi yapacağını seçmekte zorlanır. Şema, KiCad kütüphane adları, malzeme listesi ve güvenlik bilgileri de çoğunlukla farklı yerlerdedir. Bu site hepsini tek sayfada toplar.

## 3. Hedef kullanıcı

KiCad ve devre tasarımını proje yaparak öğrenmek isteyenler. Malzeme listeleri, elinde hiçbir şey olmayan birine göre hazırlanır.

## 4. Hedefler

- Haftanın projesi, site açılınca ilk bakışta görünür.
- Kullanıcı çizim için gereken bilgileri sayfadan ayrılmadan bulur.
- Site telefonda ve bilgisayarda rahat okunur.
- Yeni proje eklemek için tasarımı değiştirmek gerekmez.

## 5. Kapsam dışı

- Üyelik, yorum ve kullanıcı profili
- Canlı fiyat ve stok takibi
- Hazır `.kicad_sch` ve Gerber dosyaları; çizimi kullanıcı yapar
- Projelerin tam yazılımı; kütüphaneler ve ana adımlar verilir

## 6. Özellikler

### Ana sayfa

| No | Gereksinim | Durum |
|---|---|---|
| A1 | Haftanın projesini özeti, süresi, beceri yüzdeleri ve şemasıyla gösterir | Tamam |
| A2 | Bütün projeleri listeler, seviyeye göre filtreler | Tamam |
| A3 | Haftanın projesi tamamlandıysa sıradaki tamamlanmamış projeyi önerir | Tamam |
| A4 | 12. haftadan sonra başa döner | Tamam |

### Proje sayfası

| No | Gereksinim | Durum |
|---|---|---|
| P1 | Beceri dağılımını toplamı %100 olan çubuklarla gösterir ve bunun tahmin olduğunu belirtir | Tamam |
| P2 | Blok diyagramını, devre şemasını veya anten çizimini gösterir | Tamam |
| P3 | KiCad sembol ve footprint adlarını, çizimde dikkat edilecek noktaları verir | Tamam |
| P4 | Uygun projelerde kopyalanabilir LTspice netlist'i ve beklenen sonucu verir (4 proje) | Tamam |
| P5 | Kod içeren projelerde kütüphaneleri ve kodun ana adımlarını verir (8 proje) | Tamam |
| P6 | Malzemeleri model numarası, adet, görev ve mağaza bağlantısıyla listeler | Tamam |
| P7 | Gereken projelerde 3D baskı bilgisini verir (5 proje) | Tamam |
| P8 | İlk enerjiden önce yapılacak ölçümleri, gereken projelerde güvenlik uyarısını gösterir | Tamam |
| P9 | Projeyi tamamlandı olarak işaretler; tarih değiştirilebilir, işaret geri alınabilir | Tamam |

## 7. Tasarım ve teknik gereksinimler

- Tek HTML dosyası; framework ve kurulum yok.
- Şemalar SVG olarak sayfa içinde çizilir.
- Açık ve koyu tema, cihazın ayarına uyar.
- Sayfa 360 px genişlikte yana taşmaz; dokunma hedefleri en az 44 px'tir.
- Bütün projeler aynı veri biçimini ve sayfa şablonunu kullanır.

| Sürüm | Hafta başlangıcı | Tamamlanan kayıtları |
|---|---|---|
| `index.html` | 28 Aralık 2026 | claude.ai veritabanı |
| `arkadas-surumu.html` | Dosyanın ilk açıldığı hafta | Kullanıcının tarayıcısı |

## 8. İçerik kuralları

- Pinler ve sınır değerler üretici belgelerinden alınır, belgenin bağlantısı verilir.
- KiCad adları resmî kütüphanelerden kontrol edilir.
- Mağaza bağlantısı eklenmeden önce açılıp ürün adı kontrol edilir.
- Fiyat yazılmaz.

## 9. Bilinen sınırlar ve riskler

| Risk | Önlem |
|---|---|
| Devreler fiziksel olarak kurulup denenmedi | Sitede belirtilir; kullanıcı ilk enerjiden önce ölçüm yapar |
| Li-ion pil, motor ve yüksek akım tehlikeli olabilir | İlgili sayfalarda güvenlik uyarısı bulunur |
| Mağaza bağlantıları ve stoklar zamanla değişir | Malzemeler model numarasıyla da yazılır |
| Tarayıcı verisi silinirse arkadaş sürümündeki kayıtlar kaybolur | İlk sürümde kabul edildi |

## 10. Yol haritası

1. **İlk sürüm (tamam):** 12 projelik hazır arşiv.
2. **İkinci aşama (planlanıyor):** her hafta otomatik hazırlanan yeni proje. 12 projelik ilk tur 21 Mart 2027'de biter; hedef, geçişi bundan önce hazırlamak.

## 11. Açık sorular

- Otomatik hazırlanan projeler yayınlanmadan önce nasıl kontrol edilecek?
- Yeni projeler eklenince kolaydan zora sıralama nasıl korunacak?
