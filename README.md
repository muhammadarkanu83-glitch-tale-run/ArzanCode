# ArzanCode — Sales Portfolio (Single-File HTML)

Website portofolio **ArzanCode** — studio web custom di **Jakarta**.

Versi **1 file HTML** — tanpa Node.js, tanpa terminal, tanpa install apa pun. Cukup double-click `index.html`.

> **Status:** v1.0 — belum ada klien nyata. Website menampilkan **contoh lingkup pekerjaan** dan tidak mengklaim testimoni/klien palsu. Kontak utama: **WhatsApp**.

---

## ✨ Fitur

- Dark-first OS-inspired design — background `#0B1220`, cyan accent `#06B6D4`
- Bilingual **ID / EN** — tombol `EN` di navbar
- Section: Hero → Tentang → Contoh Karya → Layanan → Proses → Harga → FAQ → CTA + Form → Kontak → Footer
- **WhatsApp-first**: kartu WA + form submit langsung buka `wa.me` dengan pesan terformat
- FAQ accordion native (`<details>`)
- Form kontak: validasi + honeypot anti-spam
- Responsif 360px → 1440px
- Aksesibel: skip link, label form, focus ring, `prefers-reduced-motion`
- SEO-ready: meta, Open Graph, schema `ProfessionalService` (area Jakarta)
- Font Inter + JetBrains Mono via Google Fonts

---

## 🚀 Cara Pakai

1. Buka folder project
2. Double-click `index.html`
3. Website langsung tampil di browser

Edit file → save → refresh (`Ctrl+R` / `Cmd+R`).

---

## ⚠️ WAJIB GANTI SEBELUM PUBLISH (1 tempat saja)

Buka `index.html`, cari blok ini di dalam `<script>`:

```js
/* ==================== GANTI NOMOR WA DI SINI ==================== */
const WA_NUMBER  = "6281234567890";      // format: 62 + nomor, tanpa +, spasi, atau 0 di depan
const WA_DISPLAY = "+62 812-3456-7890";  // format tampilan (bebas)
/* ================================================================= */
```

Ganti dengan nomor WA asli kamu:

- Nomor `081234567890` → tulis `6281234567890`
- `WA_DISPLAY` bebas formatnya, misal `+62 812-3456-7890` atau `0812-3456-7890`

Nomor ini dipakai di:
- Kartu WA di section Kontak
- Tombol submit form (buka WhatsApp dengan pesan terisi)
- Footer kontak

**Jangan lupa JSON-LD:** cari `"telephone":"+628..."` di tag `<script type="application/ld+json">` → ganti juga.

Opsional — ganti jika perlu:
- `Senin–Jumat, 09.00–17.00 WIB` → jam kerja kamu
- `Jakarta · Remote` → lokasi persis (misal `Jakarta Selatan · Remote`)

---

## 🧪 Tes Cepat Setelah Ganti Nomor

1. Refresh browser
2. Klik kartu **Chat WhatsApp langsung** → harus buka `wa.me` dengan pesan "Halo ArzanCode, saya tertarik konsultasi website."
3. Isi form:
   - Nama: `Test`
   - WA Anda: `08123`
   - Kebutuhan: `Company Profile`
   - Pesan: `Ini pesan uji coba minimal sepuluh karakter`
4. Klik **Kirim via WhatsApp** → buka WhatsApp dengan 4 baris pesan terisi

Kalau dua-duanya jalan → siap deploy.

---

## ✏️ Cara Edit Konten

Semua teks ada di tag `<script>` bagian bawah `index.html`, di objek `data`:

```js
const data = {
  id: { ... },   // Bahasa Indonesia
  en: { ... }    // Bahasa Inggris
};
```

**Edit di kedua blok (`id` dan `en`)** agar konsisten.

### Contoh: ubah deskripsi proyek

```js
projects: [
  {
    title: "Website Company Profile",
    industry: "UMKM & Perusahaan",
    desc: "Profil perusahaan yang rapi...",
    stack: ["Next.js", "Tailwind", "CMS"]
  },
  // ...
]
```

### Contoh: ubah FAQ

```js
faqs: [
  { q: "Pertanyaan...", a: "Jawaban..." },
  // ...
]
```

### Ubah jam kerja / lokasi

```js
contact_loc:"Jakarta · Remote",
contact_hours:"Senin–Jumat, 09.00–17.00 WIB",
```

---

## 📌 Kenapa tidak ada testimoni / angka / nama klien?

Karena belum ada klien nyata, website **tidak boleh mengarang**:
- ❌ testimoni palsu
- ❌ angka "30+ proyek"
- ❌ logo klien fiktif

Website menjual:
- Kejelasan proses (7 langkah dari discovery → support)
- Value proposition (custom, mobile-first, SEO-ready, garansi revisi)
- Contoh lingkup pekerjaan (bukan klaim hasil)
- **Konsultasi gratis via WhatsApp** sebagai pintu masuk

Jujur, tetap meyakinkan, tidak menipu.

---

## 🔁 Nanti kalau sudah ada klien

1. Ganti label `CONTOH KARYA` → `PORTOFOLIO`
2. Ganti `port_intro` dan `port_note`
3. Ganti tiap kartu dengan proyek nyata: judul, industri, masalah, solusi, hasil, stack
4. Bisa tambahkan lagi section **Testimoni** jika sudah punya kutipan + izin klien
5. Untuk studi kasus, format wajib: **Masalah → Solusi → Proses → Hasil → Testimoni**

---

## 🌐 Deploy ke Internet (Gratis)

### Netlify Drop (paling cepat)
1. Buka https://app.netlify.com/drop
2. Drag folder berisi `index.html` + `README.md`
3. Dapat URL `https://xxx.netlify.app` → live ✅

### Vercel
1. Buka https://vercel.com → daftar
2. New Project → Upload → drag folder → Deploy

### GitHub Pages
1. Buat repo public → upload `index.html`
2. Settings → Pages → Source `main` → Save
3. Live di `https://username.github.io/nama-repo`

---

## 📱 Checklist Sebelum Publish

- [ ] Ganti `WA_NUMBER` + `WA_DISPLAY` di `<script>` (1 tempat)
- [ ] Ganti `"telephone":"+62..."` di JSON-LD
- [ ] Tes kartu WA → buka `wa.me`
- [ ] Tes submit form → buka WA dengan pesan terisi
- [ ] Cek tombol `EN` → semua teks berubah
- [ ] Submit form kosong → error muncul
- [ ] Buka di HP → tidak ada scroll horizontal
- [ ] Tab keyboard → semua tombol/input bisa difokus
- [ ] Cari kata `BUTUH`, `TO CONFIRM`, `placeholder` → harus kosong

---

## 🎨 Palet & Tipografi

Ubah warna di `:root` (bagian atas CSS):

```css
:root{
  --bg:#0B1220;         /* background utama */
  --surface:#111827;    /* kartu */
  --surface2:#0F172A;   /* surface sekunder */
  --line:#1F2937;       /* border */
  --ink:#E5E7EB;        /* teks utama */
  --muted:#9CA3AF;      /* teks sekunder */
  --accent:#06B6D4;     /* aksen cyan */
  --accent-hover:#22D3EE;
}
```

---

## ⚠️ Troubleshooting

| Masalah | Solusi |
|---|---|
| File terbuka jadi text / kode | Ekstensi salah. Harus `index.html`, bukan `.txt` |
| Tombol WA tidak buka WhatsApp | Cek `WA_NUMBER` — harus `62...`, tanpa `+`, spasi, atau `0` di depan |
| Font tidak muncul | Butuh internet untuk Google Fonts |
| Tombol EN tidak bekerja | Cek console browser (F12) |
| Layout rusak di HP | Cek tidak ada elemen width > 100% |

---

© ArzanCode. Seluruh hak dilindungi.
