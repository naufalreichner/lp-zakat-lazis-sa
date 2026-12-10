# Landing Page Zakat Maal — LAZIS Sultan Agung

Landing page mobile-first (`480px`) untuk edukasi, perhitungan, dan penyaluran **7 Jenis Zakat Maal** bersama **LAZIS Sultan Agung** (SK Kemenag RI No. 614 Tahun 2026), di-deploy menggunakan Scalev HTML Mode.

- **Live URL:** https://kreatf.id/lazis-sultanagung-zakat
- **Halaman Pembayaran Resmi:** https://kreatf.id/pembayaran-resmi-lazis-sultan-agung
- **Repository:** https://github.com/naufalreichner/lp-zakat-lazis-sa
- **Scalev Reference:** Page ID `415694` · Custom Domain `kreatf.id` (`169535`)

---

## Fitur Utama

1. **Dark Emerald Hero Card & Dynamic UTM Angle (`?angle=...`)**
   - Mendukung *Message Match* otomatis dari iklan Meta Ads & Google Ads melalui parameter URL:
     - `?angle=simpanan` *(default)*
     - `?angle=emas`
     - `?angle=dagang`
     - `?angle=investasi`
     - `?angle=pertanian`
   - Menyesuaikan eyebrow, headline `<h1>`, subhead, dan tab default kalkulator secara otomatis.

2. **Kalkulator 7 Jenis Zakat Maal (Acuan SK Ketua BAZNAS No. 15 Tahun 2026)**
   - **Zakat Emas:** Nishab `85 gram` (kadar **14 Karat**), haul 1 tahun, tarif `2,5%`.
   - **Zakat Perak:** Nishab `595 gram`, haul 1 tahun, tarif `2,5%`.
   - **Zakat Perdagangan:** `(Modal diputar + Keuntungan + Piutang lancar) − (Hutang + Kerugian)`, nishab setara 85g emas (`Rp 91.681.728/tahun`), haul 1 tahun, tarif `2,5%`.
   - **Zakat Pertanian:** Nishab 5 wasaq (`652,8 kg` beras), tarif `10%` (tadah hujan/sungai) atau `5%` (pengairan).
   - **Zakat Investasi (*Al-Mustaghallat*):** Tarif `5%` (penghasilan kotor) atau `10%` (penghasilan bersih) dari hasil investasi tanpa unsur modal.
   - **Zakat Uang Simpanan & Deposito:** Nishab `Rp 91.681.728/tahun`, haul 1 tahun, surplus kebutuhan & bebas hutang, tarif `2,5%`.
   - **Zakat Rikaz (Harta Temuan):** Tanpa nishab & tanpa haul, tarif `20%`.

3. **Media Penyaluran & Performa Mobile (IAB Ready)**
   - Single-file HTML (`~115.5 KB`) tanpa framework berat untuk loading cepat di Meta In-App Browser.
   - **Video Penyaluran:** 6 YouTube Shorts (`9:16`) menggunakan thumbnail facade `i.ytimg.com` + modal player (iframe hanya dimuat saat diklik).
   - **Dokumentasi Penyaluran:** Auto-slide galeri foto program pemberdayaan & penyaluran 8 Asnaf.
   - **Sticky WhatsApp Amil (`085111368053`):** Muncul setelah melewati Hero CTA, memisahkan alur *Konsultasi Hitung & Akad* vs *Konfirmasi Pembayaran*.

---

## Arsitektur Tracking (Meta Andromeda + Google Power Pack)

- **Container & Pixel:**
  - Google Tag Manager: `GTM-K8LZLQZ4`
  - Meta Pixel: `1348134807336234`
- **First-Party Attribution & Cross-Page Continuity:**
  - Menangkap dan menyimpan `gclid`, `wbraid`, `gbraid`, `fbclid`, `utm_*`, dan `angle` ke `localStorage` (`zm_attr_v1`) serta membentuk cookie `_fbc` bila terdapat `fbclid`.
  - Menghasilkan `external_id` anonim (`zm_...`) untuk menjaga privasi muzakki (*"Hamba Allah"*) sekaligus meningkatkan konsistensi sinyal Meta Pixel/CAPI.
  - Seluruh parameter atribusi otomatis diteruskan saat redirect ke `https://kreatf.id/pembayaran-resmi-lazis-sultan-agung`.
- **Event Deduplication & Value-Based Tiering:**
  - `PageView` + `zm_attribution_ready` (sinkron `eventID` / `event_id`).
  - `Contact` / `zakat_wa_consult` (`value: 1000`) — sinyal mikro untuk konsultasi WA agar tidak meracuni optimasi konversi.
  - `ViewContent` / `zakat_type_view` & `zakat_video_play` — hanya terpicu saat interaksi aktif user.
  - `ZakatCalculated` / `zakat_calculated` — debounced `900ms` saat hasil hitung mencapai status **Wajib Zakat**.
  - `InitiateCheckout` / `begin_checkout` — sinyal utama menuju halaman pembayaran resmi lengkap dengan payload GA4 `ecommerce.items`.
  - `Lead` + `CustomDonate` / `zakat_wa_confirm` — saat user klik konfirmasi akad setelah pembayaran.

---

## Struktur File

```text
.
├── README.md
└── zakat-maal-lazis-sa.html   # Landing page single-file (HTML + CSS + JS)
```
