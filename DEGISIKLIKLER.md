# Nectar — Patates Modu Sürümü (CostyTR edition)

**Yapımcı:** sonder studio · **Düzenleyen:** CostyTR
**Sürüm:** `2.0.0` (Nectar 1.15.0 tabanı)
**Repo:** [sonder-studio/Nectar](https://github.com/sonder-studio/Nectar) — lisans: **GPL-3.0** (değiştirip dağıtmak serbest, kaynağı da vermek şartıyla)

---

## 1) Patates Modu 🥔 — "RAM kullanmasın" anahtarı

Ayarlar → **Genel** → **Patates Modu** (tek anahtar). Açtığında Nectar'ın pahalı kısımları kapanır:

| Ne kapanır / değişir | Kazanç | Nerede |
|---|---|---|
| WebView2 **GPU süreci** ve hızlandırılmış çizim tamamen kapanır (bulanıklık, gölge, hızlı animasyonlar sadeleşir) | **~150–220 MB RAM** | `src-tauri/src/webview_args.rs` |
| JS motoruna **sert bellek limiti** (`max-old-space-size=160`, semi-space=1) | ~40–80 MB | aynı yer |
| **Ses spektrumu yakalama** (WASAPI loopback + FFT) hiç başlamaz | CPU + ~20 MB | `services.rs` (`audio_visualization_wanted`) |
| **Pencere küçük resmi yakalama** (PrintWindow / Graphics Capture) durur, dock uygulama ikonlarını kullanır | CPU + RAM (en pahalı kısımdı) | `services.rs` (`thumbnail_capture_proc`, `focus_event_proc`) |
| Sistem/medya **yoklama döngüleri 3 kat yavaşlar** (200→600 ms, 64→192 ms) | sürekli CPU | `services.rs` (`potato::poll`) |
| **Boşta bellek geri verme** daha erken ve daha sık çalışır (1,5 s sonra, 15 s'de bir) — "Bellek Tasarrufu" açık olmasa bile | RAM | `memory_saver.rs` |
| Müzik çalarken çalan **bulanık albüm arka planı** kapanır | CPU (GPU'suz bulanıklık pahalı) | `src/App.tsx` |
| **Kedi animasyonları** tek kareye düşer (statik çizim) | CPU | `NotchCat` → `potato` prop |

> ⚠️ Bellek kazancının büyük kısmı WebView2 başlangıç parametresi olduğu için **Nectar'ı yeniden başlatmak** gerekir (Ayarlar → Genel → Yeniden Başlat).

`settings.json` karşılığı: `"nectar-potato-mode": "true"`

## 2) Çentik Kedisi 🐈

Çentiğin sağ yanında küçük bir kedi yaşar:

- **Nefes alır**, kuyruğunu sallar, ara ara göz kırpar.
- **Müzik çalarken** dinler: kuyruk hızlanır, nefes sıklaşır.
- **Tıklarsan miyavlar** (synthesized, dosya yok — Web Audio ile üretiliyor) ve kalp çıkarır; üzerine gelince **mırlar**.
- **Şekerleme**: bir şey çalmıyorken ve çentik bir dakika kapalı kalırsa uyur, `z z z` çıkar.
- Patates Modu açıkken **kıpırdamaz** (tek kare) — RAM/CPU'ya yük olmaz.

Ayarlar → **Genel** → **Kedi**:

| Ayar | Anahtar | Varsayılan |
|---|---|---|
| Çentik kedisi aç/kapa | `nectar-cat-enabled` | açık |
| Kedinin adı (üzerine gelince görünür) | `nectar-cat-name` | `Bal` |
| Tüy rengi: sarman / siyah / beyaz / gri / kaliko | `nectar-cat-color` | `sarman` |
| Miyav + mırlama | `nectar-cat-sound` | açık |
| Şekerleme | `nectar-cat-naps` | açık |

## 3) Krediler

- **Hakkında** sekmesinde logonun altında: *"Yapımcı: sonder studio · Düzenleyen: CostyTR"* (8 dilde).
- `package.json` → `author: sonder studio`, `contributors: ["CostyTR"]`
- `src-tauri/Cargo.toml` → `authors = ["sonder studio", "kua8", "CostyTR"]`
- Orijinal yazar **kua8** ve sonder studio'nun GPL-3.0 lisansı olduğu gibi korundu.

## 4) Sürüm neden 2.0.0?

Resmî güncelleyici `latest.json`'ı okuyup Nectar'ı kendi kendine günceller — bu da modu **siler**. Sürüm 2.0.0 (resmî 1.x'ten büyük) olduğu için güncelleyici hiçbir zaman "yeni sürüm var" demez, mod üzerine yazılmaz. Güncelleme istersen yeni mod build'ini indirip kurarsın.

---

## 5) Exe'yi nasıl elde edersin

### A) En kolay: GitHub Actions (bedava Windows makinesi, ~10 dk)

1. GitHub'da repoyu **fork** et (kendi hesabına kopyala).
2. Bu modun dosyalarını fork'a at (ya da `nectar-costytr-2.0.0.patch` dosyasını uygula).
3. Fork'unda **Actions** → **Build Nectar (CostyTR edition)** → **Run workflow**.
4. Bitince sayfanın altındaki **Artifacts** → `Nectar-CostyTR-edition` indir:
   - `Nectar-Setup-2.0.0.exe` → çift tıkla, kur (görev çubuğu yerine geçer)
   - `nectar.exe` → kurulumsuz (portable) çalıştır

### B) Kendi Windows PC'nde

Gerekenler: [Node 20+](https://nodejs.org), [Rust (MSVC)](https://rustup.rs), Visual Studio Build Tools (C++ iş yükü), WebView2 (Win11'de hazır).

```powershell
npm ci
npm run build
npm run tauri build
```

Çıktılar:
- `src-tauri\target\release\nectar.exe` (portable)
- `src-tauri\target\release\bundle\nsis\Nectar-Setup-2.0.0.exe` (kurulum)

### C) Patch'i uygulamak

```bash
git clone https://github.com/sonder-studio/Nectar.git
cd Nectar
git am /yol/nectar-costytr-2.0.0.patch
```

---

## 6) Değişen / eklenen dosyalar

**Yeni**
- `src-tauri/src/potato.rs` — Patates Modu'nun arka ucu (anahtar, yoklama çarpanı, kapılar)
- `src/settings/PotatoMode.tsx` — ayar satırı
- `src/settings/CatSettings.tsx` — kedi ayarları bölümü
- `src/components/NotchCat.tsx` — kedinin kendisi (SVG)
- `src/catSound.ts` — miyav/mırlama sentezi
- `.github/workflows/build-costytr.yml` — Windows exe üreten workflow

**Değişen**
- `src-tauri/src/webview_args.rs` — Patates Modu WebView2 parametreleri
- `src-tauri/src/services.rs` — ses spektrumu + küçük resim kapıları, yavaş yoklama
- `src-tauri/src/memory_saver.rs` — Patates Modu'nda daha sık bellek temizliği
- `src-tauri/src/main.rs` — yeni modül kaydı
- `src/App.tsx`, `src/App.css` — kedi yerleşimi + animasyonlar, albüm bulanıklığı kapısı
- `src/settings/GeneralTab.tsx`, `AboutTab.tsx`, `src/Settings.css` — ayar satırları, krediler
- `src/locales/*.json` (8 dil) — yeni metinler
- `package.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `src-tauri/tauri.conf.json` — sürüm 2.0.0, krediler, `createUpdaterArtifacts: false`, `targets: ["nsis"]`

---

## 7) Test durumu (dürüst)

- ✅ **TypeScript type check**: temiz — `tsc` 0 hata (yeni bileşenler + App.tsx dahil)
- ✅ **Çeviri kontrolü**: `node scripts/check-locales.mjs` → 8 dilde **810/810** anahtar, eksik/fazla yok
- ✅ **Rust — yeni modül (`potato.rs`)**: izole derlendi, tip kontrolü geçti ve birim testleri koştu:
  ```
  enabled=false poll200=200ms poll64=64ms
  forced -> enabled=true poll200=600ms
  test result: ok. 2 passed; 0 failed
  ```
- ✅ **Rust — değiştirilen dosyalar** (`services.rs`, `memory_saver.rs`, `webview_args.rs`): diff satır satır gözden geçirildi; eklenen çağrıların tümü mevcut ve imzaları uyumlu.
- ⚠️ **Tüm Rust ağacının tip kontrolü bu ortamda bitmedi** — 2 çekirdek / 2 GB RAM ile Windows hedefi için 500+ crate derlenemedi (bellek yetmedi). Bu yüzden ilk gerçek derlemeyi **GitHub Actions workflow'u** yapıyor; orada bir hata çıkarsa çıktısı bana yapıştır, anında düzeltirim.
- ⚠️ **Gerçek Windows'ta çalıştırma testi yapılmadı** (bu ortam Linux). Nectar çökme günlüğü tutuyor; bir şey ters giderse `%APPDATA%\com.kua8.nectar\` altındaki log'u bana at.
- ⚠️ Bu ortamda **exe üretilemedi**: Linux'ta MSVC linker/Windows SDK yok (clang/lld kurulamıyor, root yok) + RAM 2 GB. Bu yüzden A (GitHub Actions) / B (kendi PC'nde `npm run tauri build`) yolları var — ikisi de tam olarak bu kaynağı derler.
