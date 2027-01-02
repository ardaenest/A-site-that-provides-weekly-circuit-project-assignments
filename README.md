# Haftalık Elektronik Proje Rehberi

> **In English:** A Turkish-language guide that suggests one electronics project per week. It covers 12 projects, from an LM317 bench supply to a brushless ESC and a 2.4 GHz patch antenna. Each one comes with a block diagram, a drawing with dimensions or pin numbers, KiCad steps and a parts list; analog projects also include an LTspice netlist. To try it, download [`arkadas-surumu.html`](arkadas-surumu.html) and open it in a browser.

Her hafta bir elektronik projesi öneren ve o projeyi KiCad'de çizmeyi adım adım anlatan rehber. Kurulum istemez, tek bir HTML dosyasıdır.

> **Not:** Bu proje, Claude Code'u öğrenmek ve test etmek amacıyla yapılmıştır.

![Ana sayfa: haftanın projesi, beceri yüzdeleri ve devre şeması](docs/gorseller/ana-sayfa.png)

## Her projede neler var?

- **Beceri çubukları:** projenin seni hangi alanlarda geliştireceğinin tahmini dağılımı
- **Blok diyagramı ve şema:** pin numaraları ve eleman değerleriyle
- **KiCad rehberi:** sembol ve footprint adları, dikkat edilecek noktalar
- **LTspice simülasyonu:** uygun projelerde kopyalanabilir netlist ve beklenen sonuç
- **Malzeme listesi:** model numaraları ve mağaza bağlantıları
- **İlk enerjiden önce:** devreye güç vermeden yapılacak ölçümler ve güvenlik notları

## Görüntüler

**Devre şeması**

![LM2596 buck dönüştürücünün pin numaralı devre şeması](docs/gorseller/devre-semasi.png)

**KiCad çizim rehberi**

![Sembol ve footprint tablosu ile çizim adımları](docs/gorseller/kicad-rehberi.png)

**Koyu tema ve telefon görünümü**

<p>
  <img src="docs/gorseller/koyu-tema.png" alt="Koyu temada proje sayfası ve blok diyagramı" width="68%">
  <img src="docs/gorseller/telefon.png" alt="Telefonda proje sayfası" width="21%">
</p>

## 12 proje

| # | Proje | Seviye | Tahmini süre |
|---|---|---|---|
| 1 | LM317 ayarlı güç kaynağı | Başlangıç | 1 hafta sonu |
| 2 | NTC ile kodsuz fan kontrolü | Başlangıç | 1 hafta sonu |
| 3 | INA219 + OLED güç ölçer | Başlangıç | 1 hafta sonu |
| 4 | USB-C Li-ion şarj ve 5 V çıkış | Başlangıç | 2 hafta sonu |
| 5 | LM2596 buck dönüştürücü kartı | Orta | 2 hafta |
| 6 | Kendi ESP32-C3 kartın | Orta | 3–4 hafta |
| 7 | Encoder'lı DC motor PID kontrolü | Orta | 3 hafta |
| 8 | LoRa hava istasyonu | Orta | 3–4 hafta |
| 9 | ESP32 mikro drone | Usta | 6–8 hafta |
| 10 | Eldivenle kontrol edilen robot el | Usta | 5–7 hafta |
| 11 | Fırçasız motor sürücü (ESC) | Usta | 6–8 hafta |
| 12 | 2,4 GHz PCB patch anten | Usta | 4 hafta |

## Nasıl açılır?

1. [`arkadas-surumu.html`](arkadas-surumu.html) dosyasının sayfasını aç ve sağ üstteki indirme düğmesine bas.
2. İndirdiğin dosyaya çift tıkla; tarayıcında açılır.

İlk açtığın hafta 1. hafta sayılır. "Projeyi tamamladım" kayıtları yalnızca senin tarayıcında durur.

| Dosya | Ne işe yarar? |
|---|---|
| `arkadas-surumu.html` | Herkesin kullanabileceği sürüm |
| `index.html` | claude.ai üzerinde çalışan asıl sürüm; tamamlanan projeleri orada saklar |
| [`PRD.md`](PRD.md) | Ürün gereksinimleri: amaç, kapsam, özellikler ve yol haritası |

## Nasıl yapıldı?

Site, [Claude Code](https://claude.com/claude-code) ile birlikte geliştirildi. HTML, CSS ve JavaScript'ten oluşur, framework kullanmaz. Şemalar hazır resim değildir; sayfadaki kod tarafından SVG olarak çizilir.

## Uyarı

Devreler fiziksel olarak kurulup denenmedi. Devreyi kurmadan önce pinleri ve değerleri üreticinin datasheet'iyle karşılaştır. Li-ion pil, motor ve yüksek akım içeren projelerde sayfadaki güvenlik notlarını oku. Mağaza bağlantıları ve stoklar zamanla değişebilir.
