# Rile — Tasarım Dokümanı

**Tarih:** 2026-12-09  
**Durum:** Taslak (Onay Bekliyor)  
**Lisans:** MIT OR Apache-2.0

---

## 1. Amaç ve Neden

**Rile**, Windows Gezgini'ne (Windows Explorer) açık kaynaklı, Rust ile yazılmış, düşük bellek kullanımlı ve yüksek performanslı bir alternatif dosya yöneticisidir.

Mevcut durumda en büyük acı noktası Windows Gezgini'nin dosya aramasıdır: Gezgin, ağır ve sık sık takılan veya hiç sonuç döndürmeyen Windows Search servisine bağımlıdır. Rile'ın birincil önceliği anlık, güvenilir ve düşük kaynak tüketen bir arama sunmaktır. Ancak bunu yaparken klasör açma, gezinme, dosya kopyalama gibi temel işlerde de yerel Windows Gezgini'nden asla daha yavaş olmaması şarttır.

Rile, tek başına bir uygulama olarak kalmayacak; uzun vadede Rust ile geliştirilen, ortak altyapıyı ve görsel dili paylaşan bir Windows masaüstü uygulama ekosisteminin ilk parçası olacaktır (sıradaki planlanan araç: hızlı bir resim/fotoğraf görüntüleyici).

**Hedef kitle:** Hız, sadelik ve sekmeler/çift panel gibi üretkenlik özellikleri arayan herkes. Proje GitHub üzerinde açık kaynak olarak geliştirilecek, ileride Microsoft Store ve `winget` üzerinden de kolayca kurulabilir hale getirilecektir.

---

## 2. Ölçülebilir Hedefler

- **Soğuk açılış süresi:** `< 300 ms`
- **Boşta bellek kullanımı (UI süreci):** `< 40 MB` RAM
- **Arama yanıt süresi:** 1 milyon dosyalık indekste `< 50 ms`, kullanıcı yazdıkça anlık sonuç
- **İndeks bellek kullanımı:** 1 milyon dosya için yaklaşık `50–100 MB` RAM
- **Büyük klasörler:** 100.000 dosyalık bir klasör arayüzü kilitlemeden açılır; ilk görünen satırlar anında çizilir, kalan girdiler arka planda yüklenip sıralanır.

---

## 3. v1 Kapsamı

### Dahil Olan Özellikler
- **Sekmeler** ve açılıp kapanabilen **çift panel** görünümü
- Adres çubuğu, geri/ileri gezinme geçmişi ve hızlı erişim kenar çubuğu
- Liste ve detay (sütunlu) görünümleri
- Temel dosya işlemleri: kopyalama, taşıma, Geri Dönüşüm Kutusu'na silme (ve kalıcı silme), yeniden adlandırma, yeni klasör oluşturma
- Arka planda çalışan, ilerleme durumunu gösteren dosya işlem kuyruğu
- Windows'un yerel sağ tık bağlam menüsü ve OLE sürükle-bırak desteği (diğer uygulamalarla tam uyumluluk)
- Anında arama: arka planda çalışan hafif indeksleyici ve isteğe bağlı yüksek hızlı admin servisi
- Tam klavye kontrolü ve kısayollar
- Açık ve koyu tema (sistem temasına uyum)
- Türkçe ve İngilizce arayüz desteği

### Ana Pencere Taslağı

```text
┌──────────────────────────────────────────────────────────────┐
│ [Sekme 1] [Sekme 2] [+]                      🔍 Ara (Ctrl+F) │
├───────────┬──────────────────────┬───────────────────────────┤
│ Hızlı     │ C:\Projeler     ◀ ▶  │ D:\Yedek          ◀ ▶     │
│ erişim    │ Ad      Boyut  Tarih │ Ad        Boyut  Tarih    │
│ ★ Masaüstü│ src       —   bugün  │ eski.zip  2 GB  dün       │
│ ★ İndirme │ main.rs 4 KB  bugün  │ ...                       │
│ 💾 C:  D: │ ...                  │                           │
├───────────┴──────────────────────┴───────────────────────────┤
│ 1.204 öğe · 3 seçili · 12 MB                 Sağ panel: F3   │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. Kapsam Dışı (Sonraki Sürümlere Bırakılanlar)

- Küçük resim (thumbnail) önizlemeleri (ekosistemdeki fotoğraf görüntüleyici ile birlikte ortak kütüphane üzerinden geliştirilecek)
- Toplu yeniden adlandırma aracı
- Eklenti / uzantı sistemi
- FTP, SFTP ve bulut depolama entegrasyonları
- Windows'ta varsayılan dosya yöneticisi olarak Gezgin'in yerini alma (sistem entegrasyonu kancaları)

---

## 5. Anti-Hedefler

- Yerel Windows Gezgini'nden daha yavaş açılan veya klasörlerde takılan bir uygulama
- Web teknolojileri tabanlı (Electron, Tauri vb.) şişkin bir arayüz (boşta 100 MB+ RAM tüketen yapılar)
- Kurulum veya günlük kullanım için yönetici (Administrator) iznini zorunlu kılan bir tasarım

---

## 6. Kısıtlar

- **İşletim Sistemi:** Windows 10 (21H2 ve üzeri) ile Windows 11
- **Lisans:** `MIT OR Apache-2.0` çift lisansı
- **Dağıtım:** Microsoft Store yönergelerine ve MSIX paketleme kurallarına uyumluluk

---

## 7. Mimari Yaklaşımlar ve Seçimler

### 7.1. Dosya Arama ve İndeksleme Yaklaşımı

Değerlendirilen üç seçenek:
1. **Admin izinsiz kendi indeksimiz (paralel dizin tarama + `ReadDirectoryChangesW`):** Her disk türünde (NTFS, exFAT, FAT32, ağ paylaşımları) ve Store sandbox'ı içinde sorunsuz çalışır. İlk tarama büyük disklerde dakikalar sürebilir.
2. **Everything yöntemi (NTFS MFT + USN Journal):** Milyonlarca dosyayı saniyeler içinde indeksler, ancak mutlaka yönetici (admin) izni gerektirir ve yalnızca NTFS dosya sisteminde çalışır.
3. **Karma yaklaşım (SEÇİLDİ):**
   - Arama motoru, UI sürecini şişirmemek için ayrı ve hafif bir arka plan sürecinde çalışır.
   - **Varsayılan mod:** Admin izinsiz yöntem (1) ile gelir; ilk açılışta hiçbir engel çıkarmaz, Microsoft Store'a uyumludur.
   - **Opsiyonel hızlı mod:** Kullanıcı isterse tek tıkla "Hızlı Arama Servisi"ni kurup yetkilendirir; NTFS diskler için MFT + USN Journal yöntemi (2) devreye girer. NTFS olmayan diskler (ör. USB bellekler) her zaman yöntem (1) ile taranmaya devam eder.

### 7.2. Kullanıcı Arayüzü (UI) Teknolojisi

Değerlendirilen seçenekler:
- **Tauri / Electron:** Web motoru nedeniyle boşta bile 100 MB'ın üzerinde bellek tükettiği için doğrudan elendi.
- **egui / iced:** Hızlı prototip çıkarır, ancak Windows'a özgü doğal görünüm vermez. `egui` sürekli yeniden çizim modeliyle CPU/pil tüketebilir; `iced` GPU katmanı nedeniyle bellek kullanımını hedeflenen sınırın üzerine çıkarabilir.
- **Saf Win32 / WinUI:** En düşük bellek ve en yerli görünümü sağlar, ancak Rust tarafından WinUI kullanımı hâlâ zahmetlidir. Ham Win32 ile geliştirme 2–3 kat yavaşlar ve ekosistemin diğer uygulamalarıyla arayüz bileşeni paylaşmak zorlaşır.
- **Slint + `windows-rs` (SEÇİLDİ):**
  - Hafif (boş pencere ~15–30 MB), büyük listelerde sanallaştırma (yalnızca ekrandaki satırları çizme) sunar.
  - Yerleşik Fluent (Windows 11) stiline ve erişilebilirlik (ekran okuyucu) desteğine sahiptir.
  - `rile-ui-kit` üzerinden gelecekteki fotoğraf görüntüleyici ve diğer araçlarla tema ve bileşen paylaşımı sağlar.
  - Kabuk entegrasyonu (ikonlar, sağ tık menüsü, OLE sürükle-bırak) doğrudan `windows-rs` üzerinden Win32/COM API'leriyle yapılır.
  - **Lisans notu:** Slint açık kaynak uygulamalar için ücretsiz "royalty-free" lisans seçeneğini sunar (uygulama içinde, örneğin Hakkında ekranında `AboutSlint` bileşeni ile atıf gereklidir).

---

## 8. Sistem Mimarisi

Proje bir **Cargo workspace** olarak yapılandırılacaktır. Ekosistemdeki diğer uygulamaların da kullanabileceği parçalar ayrı crate'ler olarak tasarlanmıştır:

- **`rile-core` *(ekosistem ortak)*:**
  - Hızlı dizin listeleme (`FindFirstFileExW` + `FindExInfoBasic` + `FIND_FIRST_EX_LARGE_FETCH`)
  - Yol (path) yardımcıları ve biçimlendirme
  - Arka plan thread'lerinde sıralama ve anlık filtreleme
  - İlerleme geri çağrısı (`CopyFileExW`) destekli dosya işlem kuyruğu
- **`rile-shell` *(ekosistem ortak)*:**
  - `windows-rs` üzerinde güvenli Win32/COM sarmalayıcıları
  - Sağ tık bağlam menüsü (`IContextMenu`)
  - Önbellekli dosya/klasör ikonları (`SHGetFileInfoW` / `IShellItemImageFactory`)
  - OLE sürükle-bırak ve Geri Dönüşüm Kutusu / `IFileOperation` işlemleri
- **`rile-index`:**
  - Bellek dostu kompakt indeks veri yapısı: tüm dosya/klasör adları için tek bitişik tampon + küçük harfe katlanmış arama tamponu, ebeveyn dizin indeksi (`u32`), boyut ve son değiştirilme zamanı (`mtime`)
  - Paralel lineer alt dize araması
  - Hızlı soğuk başlangıç için diske kalıcılık (`%LOCALAPPDATA%\Rile\index.bin`)
  - Arka uçlar: paralel tarama + `ReadDirectoryChangesW` ve MFT + USN Journal
- **`rile-indexer` *(binary)*:**
  - Düşük öncelikli arka plan indeksleme süreci
  - İsteğe bağlı Windows Servisi modu (yönetici izni ile MFT/USN için)
  - UI ile Windows Named Pipe üzerinden kompakt ikili protokol (ör. `postcard`) kullanarak IPC haberleşmesi
- **`rile-ui-kit` *(ekosistem ortak)*:**
  - Slint tabanlı ortak tema, renk paletleri (açık/koyu), tipografi ve yeniden kullanılabilir UI bileşenleri
- **`rile` *(binary)*:**
  - Ana dosya yöneticisi masaüstü uygulaması

```mermaid
flowchart LR
    UI["rile (UI Süreci)"] -->|"Named Pipe (İkili IPC)"| IDX["rile-indexer (Arka Plan / Servis)"]
    IDX -->|"Varsayılan Mod"| SCAN["Paralel Tarama + ReadDirectoryChangesW"]
    IDX -->|"Opsiyonel Admin Modu"| MFT["NTFS MFT + USN Journal"]

    UI --> CORE["rile-core (Ortak)"]
    UI --> SHELL["rile-shell (Ortak)"]
    UI --> UIKIT["rile-ui-kit (Ortak)"]
    IDX --> IDXC["rile-index"]

    VIEWER["Gelecek: Fotoğraf Görüntüleyici"] -.-> CORE
    VIEWER -.-> SHELL
    VIEWER -.-> UIKIT
```

---

## 9. Dağıtım ve Yerelleştirme

- **Dağıtım kanalları:** Taşınabilir (portable) `.zip` arşivi, `winget` paketi ve Microsoft Store (MSIX). Kod imzalama süreci ileriki aşamada eklenecektir.
- **Yerelleştirme (i18n):** Slint'in yerleşik `@tr` makrosu ve `gettext` altyapısı ile Türkçe ve İngilizce dilleriyle başlanacaktır.

---

## 10. Kilometre Taşları

- **M0 — İskelet ve Performans Spike'ı:** Cargo workspace kurulumu, GitHub Actions (`windows-latest`) CI hattı; Slint üzerinde 100.000 satırlık liste çizim hızı ve boşta bellek kullanımının doğrulanması.
- **M1 — Temel Gezinme:** Liste ve detay görünümü, adres çubuğu, geri/ileri geçmişi, hızlı erişim kenar çubuğu, `rile-core` ile hızlı klasör okuma.
- **M2 — Üretkenlik ve Klavye:** Sekmeler, açılıp kapanabilen çift panel, tam klavye navigasyonu, tema ve dil desteği.
- **M3 — Dosya İşlemleri ve Kabuk Entegrasyonu:** Kopyalama/taşıma kuyruğu, Geri Dönüşüm Kutusu, `IContextMenu` sağ tık menüsü, önbellekli ikonlar, OLE sürükle-bırak.
- **M4 — İndeksleyici ve Anında Arama UI:** `rile-index` + `rile-indexer` (admin'siz mod), Named Pipe IPC, UI'da yazdıkça sonuç gösteren arama arayüzü.
- **M5 — Opsiyonel Hızlı Arama Servisi:** `rile-indexer` için Windows Servisi modu, NTFS MFT + USN Journal okuyucusu ve tek tıkla servis kurulum akışı.
- **M6 — Paketleme ve v1 Sürümü:** Portable zip, winget manifestosu, MSIX paketleme testleri ve ilk genel sürüm.

---

## 11. Bilinen Riskler ve Azaltma Planları

1. **Slint `ListView` 100k satır performansı:** M0 aşamasındaki spike ile erken doğrulanacaktır. Standart bileşen hedeflenen akıcılığı sağlamazsa özel sanallaştırılmış tablo/liste bileşeni yazılacaktır.
2. **MSIX (Store) içinde Windows Servisi kısıtları:** Store paketleri yükseltilmiş servis kurulumunu kısıtlayabilir. Opsiyonel admin servisi Store dışı ayrı bir yardımcı yükleyici veya taşınabilir/winget sürümü üzerinden sunulabilir.
3. **NTFS MFT / USN Journal ayrıştırma karmaşıklığı:** Sıfırdan yazmak yerine mevcut açık kaynak Rust MFT/USN crate'leri değerlendirilecek, güvenlik ve sınır durumları (hardlink'ler, yeniden ayrıştırma noktaları) testlerle güvence altına alınacaktır.
4. **Slint lisans koşulları:** Royalty-free açık kaynak lisans koşullarının (atıf / `AboutSlint`) Store ve GitHub dağıtım şartlarıyla çelişmediği M0–M6 arasında doğrulanacaktır.

---

## 12. Uygulayıcıya Bırakılanlar

Aşağıdaki teknik ayrıntılar uygulama planı ve geliştirme aşamalarında kararlaştırılacaktır:

- Named Pipe IPC mesaj şeması ve hata yönetimi detayları
- MFT / USN Journal ayrıştırma için kullanılacak Rust crate seçimi
- `index.bin` kalıcılık dosya formatının ikili yerleşimi ve sürümleme başlığı
- Doğal sıralama (natural sort) ve çoklu sütun sıralama algoritması detayları
- Ayar dosyası formatı ve konumu *(öneri: `%APPDATA%\Rile\config.toml` üzerinde TOML)*
- Varsayılan klavye kısayol haritası *(öneri: Total Commander ve Windows Gezgini karışımı — `F5` kopyala, `F6` taşı, `F3` sağ paneli aç/kapat, `Ctrl+T` yeni sekme, `Tab` panel değiştir, `Ctrl+F` arama)*
