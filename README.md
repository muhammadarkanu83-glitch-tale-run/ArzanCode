# ArzanCode — Sales Portfolio (Single-File HTML)

Website portofolio **ArzanCode** — studio web custom di **Jakarta**.

Versi **1 file HTML** — tanpa Node.js, tanpa terminal, tanpa install apa pun. Cukup double-click `index.html`.

> **Status:** v1.0 — belum ada klien nyata. Website menampilkan **contoh lingkup pekerjaan** dan tidak mengklaim testimoni/klien palsu.

---

## ✨ Fitur

- Dark-first OS-inspired design — background `#0B1220`, cyan accent `#06B6D4`
- Bilingual **ID / EN** — tombol `EN` di navbar
- Section: Hero → Tentang → Contoh Karya → Layanan → Proses → Harga → FAQ → CTA + Form → Kontak → Footer
- FAQ accordion native (`<details>`)
- Form kontak: validasi, honeypot anti-spam, pesan sukses/error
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

## ⚠️ WAJIB GANTI SEBELUM PUBLISH

Cari di `index.html` (Ctrl+F / Cmd+F):

```
hello@arzancode.id
```

Ganti dengan **email asli kamu** (Gmail juga boleh, misal `arzancode@gmail.com`). Ini satu-satunya yang wajib diisi.

Opsional — ganti jika mau:
- `WhatsApp tersedia setelah kontak pertama` → nomor WA asli (misal `+62 812-3456-7890`)
- `Senin–Jumat, 09.00–17.00 WIB` → jam kerja kamu
- `Jakarta · Remote` → lokasi persis (misal `Jakarta Selatan · Remote`)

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
- Konsultasi gratis sebagai pintu masuk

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

- [ ] Ganti `hello@arzancode.id` dengan email asli
- [ ] (Opsional) Ganti nomor WhatsApp
- [ ] (Opsional) Ganti jam kerja & lokasi
- [ ] Cek tombol `EN` → semua teks berubah
- [ ] Submit form kosong → error muncul
- [ ] Submit form valid → sukses muncul
- [ ] Buka di HP → tidak ada scroll horizontal
- [ ] Tab keyboard → semua tombol/input bisa difokus
- [ ] Cari kata `BUTUH`, `TO CONFIRM`, `placeholder` → harus kosong

---

## 🔗 Menghubungkan Form ke Email

Form saat ini **simulasi**. Untuk benar-benar mengirim:

### Formspree (gratis, 50 kirim/bulan)
1. Daftar di https://formspree.io
2. Buat form → dapat endpoint `https://formspree.io/f/xxxxx`
3. Cari blok `// Simulasi kirim` (`setTimeout`) di `index.html`
4. Ganti dengan:

```js
fetch("https://formspree.io/f/xxxxx", {
  method: "POST",
  headers: { "Accept": "application/json" },
  body: formData
}).then(res => {
  if (res.ok) {
    msg.classList.add("success");
    msg.textContent = t.form_success;
    form.reset();
  } else {
    msg.classList.add("error");
    msg.textContent = t.form_error;
  }
  btn.disabled = false;
  btn.textContent = t.form_submit;
}).catch(() => {
  msg.classList.add("error");
  msg.textContent = t.form_error;
  btn.disabled = false;
  btn.textContent = t.form_submit;
});
```

### WhatsApp (paling cepat untuk freelancer)
```js
const phone = "6281234567890"; // tanpa + dan spasi
const text = `Halo ArzanCode,%0ANama: ${name}%0AEmail: ${email}%0APesan: ${message}`;
window.open(`https://wa.me/${phone}?text=${text}`, "_blank");
```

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
| Font tidak muncul | Butuh internet untuk Google Fonts |
| Tombol EN tidak bekerja | Cek console browser (F12) |
| Form tidak mengirim | Belum dihubungkan ke Formspree/WhatsApp — lihat bagian di atas |
| Layout rusak di HP | Cek tidak ada elemen width > 100% |

---

© ArzanCode. Seluruh hak dilindungi.
