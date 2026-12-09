# Rile

Fast, low-memory, open-source file manager for Windows — written in Rust.

> **Status:** Early design stage. Architecture and v1 scope are documented in the design spec; implementation has not started yet.

## Goals

- **Instant file search** without relying on Windows Search
- **Never slower than Windows Explorer** in startup, folder browsing, or file operations
- **Low memory footprint** (`< 40 MB` idle UI RAM, `< 300 ms` cold start)
- **Productivity-first UI**: tabs, toggleable dual-pane view, keyboard-driven navigation, native Windows context menus and drag-and-drop
- **Foundation of an ecosystem**: shared core, shell, and UI crates for future Rust desktop tools (such as an image viewer)

## Documentation

- [Design Document (Turkish)](docs/superpowers/specs/2026-12-09-rile-file-manager-design.md)

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

---

# Rile (Türkçe)

Windows için Rust ile yazılmış, hızlı, düşük bellek kullanımlı ve açık kaynaklı dosya yöneticisi.

> **Durum:** Erken tasarım aşaması. Mimari ve v1 kapsamı tasarım dokümanında belirlenmiştir; kodlama henüz başlamamıştır.

## Hedefler

- Windows Search'e bağımlı olmayan **anında dosya arama**
- Açılışta, klasör gezinmede ve dosya işlemlerinde **Windows Gezgini'nden asla yavaş olmamak**
- **Düşük bellek tüketimi** (boşta `< 40 MB` UI RAM, `< 300 ms` soğuk açılış)
- **Üretkenlik odaklı arayüz:** sekmeler, açılıp kapanabilen çift panel, klavye öncelikli kullanım, yerel Windows sağ tık menüleri ve sürükle-bırak
- **Ortak ekosistem temeli:** gelecekteki Rust masaüstü araçlarıyla (ör. fotoğraf görüntüleyici) paylaşılan çekirdek, kabuk ve arayüz kütüphaneleri

## Dokümantasyon

- [Tasarım Dokümanı](docs/superpowers/specs/2026-12-09-rile-file-manager-design.md)

## Lisans

İsteğinize bağlı olarak [MIT](LICENSE-MIT) veya [Apache-2.0](LICENSE-APACHE) lisansı altındadır.
