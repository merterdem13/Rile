# Rile M0 — İskelet ve Performans Spike'ı Uygulama Planı

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Cargo workspace + CI, `rile-core` içinde hızlı dizin listeleme/sıralama/biçimlendirme ve 100.000 satır gösteren bir Slint spike uygulaması kurmak. Açılış süresi ve bellek ölçülecek; sonuca göre Slint `ListView` ve render motoru seçimi kesinleşecek.

**Architecture:** İki crate var. `rile-core` Windows API'ye `windows-sys` ile erişen, UI'dan bağımsız bir kütüphane: listeleme, sıralama, biçimlendirme işlerini yapar. `rile` ise Slint tabanlı binary. Veriyi arka plan thread'inde yükler, satırları yalnızca görünür olduklarında biçimlendiren tembel bir `slint::Model` ile gösterir. Ölçüm modu (`--bench`) süre ve bellek değerlerini dosyaya yazıp çıkar.

**Architecture Diagram:**

```mermaid
graph TD
    subgraph "rile (binary)"
        ARGS[args.rs] --> MAIN[main.rs]
        SYN[synthetic.rs] --> MAIN
        MODEL[model.rs FileListModel] --> UI[ui/main.slint]
        MEM[mem.rs] --> MAIN
        MAIN --> MODEL
    end
    subgraph "rile-core (lib)"
        LIST[list.rs list_dir] --> ENTRY[entry.rs DirEntry]
        SORT[sort.rs] --> ENTRY
        FMT[format.rs]
    end
    MAIN -->|"arka plan thread"| LIST
    MAIN --> SORT
    MODEL --> FMT
    LIST -->|"FindFirstFileExW"| WIN[(Windows API)]
```

**Tech Stack:** Rust 1.100 (edition 2024), Slint 1.x (`cargo add` ile güncel sürüm, `slint-build`), `windows-sys` (güncel sürüm), `tempfile` (dev).

**Spec:** [2026-12-09-rile-file-manager-design.md](../specs/2026-12-09-rile-file-manager-design.md)

## Global Constraints
- Platform Windows 10 21H2+ ve Windows 11.
- Her `Cargo.toml` lisansı `workspace.package` üzerinden `MIT OR Apache-2.0` olarak alır.
- Workspace ayarları `edition = "2024"`, `resolver = "3"`, `rust-version = "1.100"`.
- Hedefler: soğuk açılış < 300 ms, boşta UI RAM < 40 MB, 100.000 dosyalık klasör arayüzü kilitlemeden açılır.
- Web tabanlı UI bağımlılığı yok.
- Windows API erişimi `rile-core`'da `windows-sys` ile yapılır. `windows` crate'i COM işleri için `rile-shell`'e (M3) ayrılmıştır.
- Her commit'te `cargo fmt --all --check` ve `cargo clippy --workspace --all-targets -- -D warnings` temiz olmalı.
- Commit mesajları Conventional Commits biçiminde.

## Review Focus
1. Türkçe/Unicode adlar (`çğıİöşü.txt`, `日本.txt`, `😀.md`) bozulmadan listelenir. Test Task 2'de.
2. 260 karakterden uzun yollar listelenir. Test Task 2'de.
3. Olmayan ya da erişimi engelli klasör panik değil `Err` döner, uygulama durum çubuğunda `Hata: …` gösterir. Test Task 2'de, davranış Task 5'te.
4. Boş klasör 0 satır ve `0 öğe · N ms` durumunu gösterir. Testler Task 2 ve Task 5'te.
5. u64'e sığmayan rakam dizileri (`a99999999999999999999999`) sıralamada taşma/panik yaratmaz. Test Task 3'te.

---

### Task 1: Workspace iskeleti ve CI

**Files:**
- Create: `Cargo.toml`
- Create: `crates/rile-core/Cargo.toml`
- Create: `crates/rile-core/src/lib.rs`
- Create: `crates/rile/Cargo.toml`
- Create: `crates/rile/src/main.rs`
- Create: `.github/workflows/ci.yml`

**Interfaces:**
- Produces: `rile-core` lib crate'i, `rile` bin crate'i (`rile-core`'a path bağımlılığı var).

Kök `Cargo.toml`:
```toml
[workspace]
resolver = "3"
members = ["crates/*"]

[workspace.package]
version = "0.0.1"
edition = "2024"
license = "MIT OR Apache-2.0"
repository = "https://github.com/merterdem13/Rile"
rust-version = "1.100"

[profile.release]
lto = "thin"
codegen-units = 1
strip = true
panic = "abort"
```

Alt crate'lerin `Cargo.toml` dosyalarında ortak alanlar `version.workspace = true`, `edition.workspace = true`, `license.workspace = true`, `repository.workspace = true`, `rust-version.workspace = true` ile alınır.

- [ ] **Step 1: Workspace ve crate dosyalarını oluştur**

  Kök `Cargo.toml`, `crates/rile-core/Cargo.toml`, boş `crates/rile-core/src/lib.rs`, `crates/rile/Cargo.toml` (`rile-core = { path = "../rile-core" }`) ve `crates/rile/src/main.rs` (`fn main() {}`) dosyalarını oluştur.

- [ ] **Step 2: Derleme ve testleri çalıştır**

  Run: `cargo build --workspace`  
  Expected: başarılı (exit code 0).

  Run: `cargo test --workspace`  
  Expected: başarılı (0 test).

- [ ] **Step 3: CI iş akışını oluştur**

  `.github/workflows/ci.yml` dosyasını yaz. `push` ve `pull_request` olaylarında, `windows-latest` üzerinde çalışır. Adımlar: `actions/checkout@v4`, `dtolnay/rust-toolchain@stable` (`components: clippy, rustfmt`), `Swatinem/rust-cache@v2`, ardından sırasıyla:
  - `cargo fmt --all --check`
  - `cargo clippy --workspace --all-targets -- -D warnings`
  - `cargo test --workspace`
  - `cargo build --release --workspace`

- [ ] **Step 4: Commit, push ve CI doğrulaması**

  ```bash
  git add Cargo.toml crates .github
  git commit -m "chore: set up cargo workspace and CI"
  git push
  gh run watch
  ```
  Expected: CI iş akışı yeşil (success).

---

### Task 2: `rile-core` dizin listeleme

**Files:**
- Create: `crates/rile-core/src/entry.rs`
- Create: `crates/rile-core/src/list.rs`
- Modify: `crates/rile-core/src/lib.rs`
- Modify: `crates/rile-core/Cargo.toml`
- Test: `crates/rile-core/tests/list_dir.rs`

**Interfaces:**
- Consumes: `windows-sys` (`Win32_Foundation`, `Win32_Storage_FileSystem` özellikleri), `tempfile` (dev-dependency).
- Produces:
```rust
pub struct DirEntry {
    pub name: Box<str>,
    pub size: u64,
    pub modified: u64,
    pub attributes: u32,
}

impl DirEntry {
    pub fn is_dir(&self) -> bool;
    pub fn is_hidden(&self) -> bool;
}

pub fn list_dir(path: &std::path::Path) -> std::io::Result<Vec<DirEntry>>;
```

`modified` ham FILETIME değeridir (1601-01-01 UTC'den itibaren 100 ns birimleri). `is_dir` `FILE_ATTRIBUTE_DIRECTORY` (`0x10`) bitine, `is_hidden` `FILE_ATTRIBUTE_HIDDEN` (`0x2`) bitine bakar.

- [ ] **Step 1: Başarısız testleri yaz (`crates/rile-core/tests/list_dir.rs`)**

  `tempfile` dev-dependency olarak eklenir. Aşağıdaki 6 testi yaz:
  - `lists_files_and_dirs_without_dot_entries`: `a.txt` dosyası (`"hello"`, 5 bayt) ve `sub` klasörü oluşturulur. Sonuç ada göre sıralandığında uzunluk 2 olmalı: `e[0]` için `name == "a.txt"`, `size == 5`, `!is_dir()`; `e[1]` için `name == "sub"`, `is_dir()`.
  - `unicode_names_roundtrip`: `["çğıİöşü.txt", "日本.txt", "😀.md"]` adlarının üçü de birebir listelenir.
  - `long_path_over_260_chars`: tempdir altında `"d".repeat(50)` adlı 6 iç içe klasör `fs::create_dir_all` ile oluşturulur, içine `x.txt` yazılır. Yol uzunluğunun 260'tan büyük olduğu assert edilir, `list_dir(deep)` sonucunda `"x.txt"` bulunur.
  - `missing_dir_is_not_found`: `list_dir(t.path().join("yok"))` hatasının `kind()` değeri `ErrorKind::NotFound` olmalı.
  - `empty_dir_returns_empty_vec`: boş klasörde sonuç `is_empty()` döner.
  - `modified_is_recent_filetime`: yeni yazılmış dosyada `modified > 134_000_000_000_000_000`.

- [ ] **Step 2: Testlerin başarısız olduğunu doğrula**

  Run: `cargo test -p rile-core`  
  Expected: FAIL (derleme hatası — `DirEntry` ve `list_dir` henüz tanımlı değil).

- [ ] **Step 3: `entry.rs`, `list.rs` ve `lib.rs` re-export'larını uygula**

  - `crates/rile-core/Cargo.toml` içine `windows-sys` (`Win32_Foundation`, `Win32_Storage_FileSystem`) ekle.
  - `entry.rs` içinde `DirEntry` yapısını ve `is_dir`, `is_hidden` metotlarını yaz.
  - `list.rs` içinde `list_dir(path: &Path) -> io::Result<Vec<DirEntry>>` fonksiyonunu yaz:
    - Yol `std::path::absolute` ile mutlak yapılır. Sonra `\\?\` öneki eklenir; UNC yollarda `\\?\UNC\server\share`.
    - Desen `<yol>\*` olarak kurulur, UTF-16'ya çevrilip NUL ile sonlandırılır.
    - Çağrı `FindFirstFileExW(..., FindExInfoBasic, ..., FindExSearchNameMatch, null, FIND_FIRST_EX_LARGE_FETCH)` ile yapılır. `FindClose` bir `Drop` guard ile çağrılır.
    - `.` ve `..` atlanır. `ERROR_FILE_NOT_FOUND` boş `Vec` demektir; diğer hatalar `io::Error::from_raw_os_error` ile döner.
    - Ad `String::from_utf16_lossy` ile alınır. *(Not: eşleşmemiş surrogate içeren adlar M0'da kabul edilen bir sınırlamadır; dosya işlemleri gelince M3'te `OsString` saklanacaktır.)*
  - `lib.rs` içinde `entry` ve `list` modüllerini tanımlayıp `DirEntry` ve `list_dir`'i re-export et.

- [ ] **Step 4: Testlerin geçtiğini doğrula**

  Run: `cargo test -p rile-core`  
  Expected: PASS (6/6 test).

- [ ] **Step 5: Format, lint ve commit**

  ```bash
  cargo fmt --all --check
  cargo clippy --workspace --all-targets -- -D warnings
  git add crates/rile-core
  git commit -m "feat(core): list directory entries with FindFirstFileExW"
  ```

---

### Task 3: Doğal sıralama

**Files:**
- Create: `crates/rile-core/src/sort.rs` (birim testleri modül içinde)
- Modify: `crates/rile-core/src/lib.rs`

**Interfaces:**
- Consumes: `DirEntry`.
- Produces:
```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SortKey {
    Name,
    Size,
    Modified,
}

pub fn natural_cmp(a: &str, b: &str) -> std::cmp::Ordering;
pub fn sort_entries(entries: &mut [DirEntry], key: SortKey, ascending: bool);
```

Kurallar:
- Klasörler her zaman önce gelir; `ascending` bunu değiştirmez.
- Anahtar eşitse `natural_cmp(name)` belirler.
- `natural_cmp` metni rakam ve rakam-dışı parçalara böler. Rakam parçaları sayıya çevrilmeden karşılaştırılır: baştaki sıfırlar atılır, önce uzunluk, sonra sözlük sırası; eşitse daha az baştaki sıfırı olan önce gelir. Rakam-dışı parçalar `char::to_lowercase` ile karakter karakter karşılaştırılır. Son eşitlik bozucu bayt karşılaştırmasıdır.
- Sıralama `sort_unstable_by` ile yapılır (karşılaştırıcı tam sıralama verdiği için deterministiktir).

- [ ] **Step 1: Testleri `sort.rs` içinde `#[cfg(test)]` modülüne yaz**

  - `natural_sort_basic`: `["file10.txt", "file2.txt", "File1.txt"]` sırası `["File1.txt", "file2.txt", "file10.txt"]` olur.
  - `natural_cmp_huge_numbers_no_overflow`: `natural_cmp("a99999999999999999999999", "a100000000000000000000000") == Ordering::Less`.
  - `natural_cmp_leading_zeros`: `natural_cmp("x1", "x01") == Ordering::Less`.
  - `dirs_always_first`: dosya `a.txt` ile klasör `z`, `SortKey::Name` artan sırada `["z", "a.txt"]`, azalan sırada da `["z", "a.txt"]` verir.
  - `sort_by_size`: boyutları `30, 10, 20` olan dosyalar `SortKey::Size` artan sırada `10, 20, 30` verir.
  - `#[ignore] sorts_100k_under_100ms`: 100.000 sentetik giriş 100 ms altında sıralanır.

- [ ] **Step 2: Testlerin başarısız olduğunu doğrula**

  Run: `cargo test -p rile-core`  
  Expected: FAIL.

- [ ] **Step 3: `sort.rs` dosyasını uygula ve `lib.rs` üzerinden re-export et**

  `SortKey`, `natural_cmp` ve `sort_entries` işlevlerini kurallara göre yaz, `lib.rs`'te re-export et.

- [ ] **Step 4: Testlerin geçtiğini doğrula**

  Run: `cargo test -p rile-core`  
  Expected: PASS.

  Run: `cargo test -p rile-core --release -- --ignored`  
  Expected: PASS (`sorts_100k_under_100ms` < 100 ms).

- [ ] **Step 5: Format, lint ve commit**

  ```bash
  cargo fmt --all --check
  cargo clippy --workspace --all-targets -- -D warnings
  git add crates/rile-core
  git commit -m "feat(core): natural sorting of entries"
  ```

---

### Task 4: Boyut ve tarih biçimlendirme

**Files:**
- Create: `crates/rile-core/src/format.rs` (birim testleri modül içinde)
- Modify: `crates/rile-core/Cargo.toml` (`windows-sys` içine `Win32_System_Time` eklenir)
- Modify: `crates/rile-core/src/lib.rs`

**Interfaces:**
- Consumes: `windows-sys` (`Win32_Foundation`, `Win32_System_Time`).
- Produces:
```rust
pub fn format_size(bytes: u64) -> String;
pub fn format_filetime_utc(ft: u64) -> String;   // "YYYY-MM-DD HH:MM"
pub fn format_filetime_local(ft: u64) -> String; // aynı biçim, yerel saat dilimi
```

- `format_size`: 1024'ün altı `"N B"` olarak yazılır. Üstünde `KB`/`MB`/`GB`/`TB` birimleri, 1024 tabanıyla tek ondalık ve nokta ayırıcıyla kullanılır. Yerel ondalık ayırıcı M2'deki i18n'e bırakılmıştır.
- Tarih: `FileTimeToSystemTime` kullanılır; yerel tarih için ek olarak `SystemTimeToTzSpecificLocalTime(null, ...)` çağrılır.

- [ ] **Step 1: Testleri `format.rs` içinde `#[cfg(test)]` modülüne yaz**

  - `format_size_units`: `0 -> "0 B"`, `1023 -> "1023 B"`, `1024 -> "1.0 KB"`, `1536 -> "1.5 KB"`, `5 * 1024_u64.pow(3) -> "5.0 GB"`.
  - `format_filetime_utc_known_values`: `format_filetime_utc(134_412_934_800_000_000) == "2026-12-09 12:38"` ve `format_filetime_utc(0) == "1601-01-01 00:00"`.
  - `format_filetime_local_length`: `format_filetime_local(134_412_934_800_000_000).len() == 16`.

- [ ] **Step 2: Testlerin başarısız olduğunu doğrula**

  Run: `cargo test -p rile-core`  
  Expected: FAIL.

- [ ] **Step 3: `format.rs` dosyasını uygula ve `lib.rs` üzerinden re-export et**

- [ ] **Step 4: Testlerin geçtiğini doğrula**

  Run: `cargo test -p rile-core`  
  Expected: PASS.

- [ ] **Step 5: Format, lint ve commit**

  ```bash
  cargo fmt --all --check
  cargo clippy --workspace --all-targets -- -D warnings
  git add crates/rile-core
  git commit -m "feat(core): size and date formatting"
  ```

---

### Task 5: Slint spike uygulaması

**Files:**
- Create: `crates/rile/build.rs`
- Create: `crates/rile/ui/main.slint`
- Create: `crates/rile/src/args.rs`
- Create: `crates/rile/src/synthetic.rs`
- Create: `crates/rile/src/model.rs`
- Create: `crates/rile/src/mem.rs`
- Modify: `crates/rile/Cargo.toml`
- Modify: `crates/rile/src/main.rs`

**Interfaces:**
- Consumes: `rile_core::{DirEntry, SortKey, format_filetime_local, format_size, list_dir, sort_entries}`, `slint`, `windows-sys` (`Win32_Foundation`, `Win32_System_ProcessStatus`, `Win32_System_Threading`).
- Produces:
```rust
// args.rs — CLI: rile [PATH] [--synthetic N] [--bench OUT_FILE]
pub struct Args {
    pub path: Option<PathBuf>,
    pub synthetic: Option<usize>,
    pub bench_out: Option<PathBuf>,
}
pub fn parse_args<I: IntoIterator<Item = String>>(it: I) -> Result<Args, String>; // argv[0] hariç

// synthetic.rs
pub fn synthetic_entries(n: usize) -> Vec<DirEntry>; // her 10. giriş klasör "folder{i}", diğerleri "file{i}.txt"

// model.rs
pub struct FileListModel { /* RefCell<Vec<DirEntry>>, slint::ModelNotify */ }
impl FileListModel {
    pub fn new() -> Self;
    pub fn set_entries(&self, entries: Vec<DirEntry>);
    pub fn len(&self) -> usize;
}
impl slint::Model for FileListModel {
    type Data = FileRow; // row_count, row_data (tembel biçimlendirme), model_tracker, as_any -> self
}
pub fn status_text(count: usize, elapsed_ms: u128) -> String; // "{count} öğe · {elapsed_ms} ms"

// mem.rs
pub fn process_memory() -> (u64 /* working set bayt */, u64 /* private bayt */); // K32GetProcessMemoryInfo + PROCESS_MEMORY_COUNTERS_EX
```

Bağımlılıklar `cargo add slint -p rile` ve `cargo add slint-build --build -p rile` ile eklenir. Hem `renderer-software` hem `renderer-femtovg` özelliklerinin açık olduğu doğrulanmalıdır (özellik adları kurulan Slint sürümünün belgelerinden kontrol edilir). Seçim çalışma zamanında `SLINT_BACKEND` ortam değişkeniyle yapılır (`winit-software` / `winit-femtovg`). `windows-sys` özellikleri: `Win32_Foundation`, `Win32_System_ProcessStatus`, `Win32_System_Threading`.

`crates/rile/ui/main.slint`:
```slint
import { ListView } from "std-widgets.slint";
export struct FileRow { name: string, size: string, modified: string, is-dir: bool }
export component MainWindow inherits Window {
    title: "Rile";
    preferred-width: 900px; preferred-height: 600px;
    in property <[FileRow]> rows;
    in property <string> status;
    VerticalLayout {
        ListView {
            for row in rows: HorizontalLayout {
                height: 24px; spacing: 8px; padding-left: 8px;
                Text { text: row.name; font-weight: row.is-dir ? 700 : 400; horizontal-stretch: 1; vertical-alignment: center; overflow: elide; }
                Text { text: row.size; width: 100px; horizontal-alignment: right; vertical-alignment: center; }
                Text { text: row.modified; width: 140px; vertical-alignment: center; }
            }
        }
        Text { text: status; height: 24px; }
    }
}
```

`main.rs` akışı:
- Release'te `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]`.
- `Instant::now()` ile başlangıç zamanı alınır. `parse_args` hatasında `eprintln` + `std::process::exit(2)`.
- `rows` özelliğine `ModelRc::new(FileListModel::new())` atanır.
- Arka plan thread'i: sentetik veri (`synthetic_entries`) ya da `list_dir(path veya current_dir)` üretilir, ardından `sort_entries(Name, true)` çağrılır.
- Sonuç `weak.upgrade_in_event_loop` ile UI'a aktarılır: `ui.get_rows().as_any().downcast_ref::<FileListModel>()` üzerinden `set_entries`, ardından `set_status(status_text(..))`. Hata durumunda `set_status(format!("Hata: {e}"))`.
- Bench modu (`--bench`): `set_entries`'ten sonra `Timer::single_shot(Duration::ZERO)` ile `ready_ms` ölçülür (bir çizim turu sonrasına yaklaşık denk gelir). 2 saniye sonra yine `single_shot` ile `process_memory` okunur, `--bench` dosyasına tek satır `ready_ms=<n> working_set_mb=<x.x> private_mb=<x.x> rows=<n>` yazılır ve `slint::quit_event_loop()` çağrılır.

- [ ] **Step 1: Birim testlerini yaz**

  - `args.rs`:
    - `parse_args` için `[]` hepsini `None` verir.
    - `["C:\\x"]` `path` alanını doldurur.
    - `["--synthetic", "100000"]` `synthetic == Some(100_000)` verir.
    - `["--synthetic", "abc"]` `Err` döner.
    - `["--bench", "o.txt", "--synthetic", "5"]` hem `bench_out` hem `synthetic` alanlarını doldurur.
    - `["a", "--synthetic", "5"]` `Err` döner (`path` ve `--synthetic` birbirini dışlar).
    - `["--foo"]` `Err` döner.
  - `synthetic.rs`: `synthetic_entries(100)` uzunluk 100 ve klasör sayısı 10 verir.
  - `model.rs`:
    - `FileListModel::new()` için `row_count() == 0`.
    - Klasör `src` ve 4096 baytlık `a.txt` ile `set_entries` sonrası `row_data(0)` için `name == "src"`, `size == ""`; `row_data(1).size == "4.0 KB"`; `row_data(2) == None`.
    - `status_text(0, 3) == "0 öğe · 3 ms"`.

- [ ] **Step 2: Testlerin başarısız olduğunu doğrula**

  Run: `cargo test --workspace`  
  Expected: FAIL.

- [ ] **Step 3: Bağımlılıkları ekle ve `build.rs`, `main.slint`, modüller ve `main.rs` dosyalarını uygula**

- [ ] **Step 4: Test, format ve clippy kontrollerini doğrula**

  ```bash
  cargo test --workspace
  cargo fmt --all --check
  cargo clippy --workspace --all-targets -- -D warnings
  ```
  Expected: hepsi PASS ve sıfır uyarı.

- [ ] **Step 5: Elle doğrulama**

  - `cargo run --release -p rile -- --synthetic 100000`: pencere açılır, durum `100000 öğe · N ms` gösterir. Sürükleme ve `End`/`PageDown` ile sona kadar kaydırılır; takılma olmamalıdır.
  - `cargo run --release -p rile -- C:\Windows\System32`: gerçek klasör listelenir.
  - `cargo run --release -p rile -- C:\yok`: durum çubuğunda `Hata: …` görünür.

- [ ] **Step 6: Commit**

  ```bash
  git add crates/rile Cargo.lock
  git commit -m "feat(app): slint spike with virtualized file list"
  ```

---

### Task 6: Ölçüm ve karar

**Files:**
- Create: `scripts/measure-m0.ps1`
- Create: `docs/perf/m0-spike-results.md`

- [ ] **Step 1: Ölçüm betiğini yaz (`scripts/measure-m0.ps1`)**

  - `param([int]$Runs = 5)`. Önce `cargo build --release -p rile`.
  - Backend olarak `winit-software` ve `winit-femtovg` (`$env:SLINT_BACKEND`), senaryo olarak `--synthetic 0` (boş pencere), `--synthetic 100000` ve `C:\Windows\System32` denenir.
  - Her kombinasyon `$Runs` kez `Start-Process target\release\rile.exe -ArgumentList (... + '--bench', $out) -Wait` ile çalıştırılır. Çıktı satırı ayrıştırılır; `ready_ms`, `working_set_mb` ve `private_mb` için medyan alınır.
  - Sonuç markdown tablo olarak yazdırılır. Backend açılamazsa `N/A` yazılır.

- [ ] **Step 2: Ölçüm betiğini çalıştır**

  Run: `powershell -File scripts/measure-m0.ps1`  
  Çıktı tablosunu `docs/perf/m0-spike-results.md` içine kaydet.

- [ ] **Step 3: Gözlemleri ve kararı dokümante et**

  `docs/perf/m0-spike-results.md` içine şunları ekle:
  - 100.000 satırda kaydırma akıcılığı (her iki backend için elle gözlem)
  - Windows Gezgini'nin `C:\Windows\System32`'yi açma süresi (elle, yaklaşık karşılaştırma)
  - **PASS kriteri:** En az bir backend'de boş pencerede `ready_ms < 300` ve `private_mb < 40` sağlanır, 100k kaydırma akıcıdır. Seçilen backend bu koşulları sağlayanlar arasında `private_mb` değeri en düşük olandır.
  - **FAIL:** Kaydırma iki backend'de de takılıyorsa M1 özel sanallaştırılmış liste bileşeniyle başlar. Bu karar dokümana açıkça yazılır.

- [ ] **Step 4: Commit, push ve CI doğrulaması**

  ```bash
  git add scripts/measure-m0.ps1 docs/perf/m0-spike-results.md
  git commit -m "docs(perf): record M0 spike measurements"
  git push
  gh run watch
  ```
  Expected: CI yeşil.

---

### M0 dışında bırakılanlar
`rile-shell`, `rile-index`, `rile-indexer` ve `rile-ui-kit` crate'leri onlara ihtiyaç duyan kilometre taşında oluşturulacak. İkonlar, i18n, sekmeler/çift panel ve tema M1–M2'ye kaldı.
