# Execution — Anindya Nitisara Dwi Sukmawati

## Step 1
### Prompt
Buatkan struktur HTML pada single-page portfolio website. Pemilik dari website ini adalah Anindya, yang tujuannya adalah pada corporate recruiters. Gunakan color palette: Platinum `#E9E5E6` base, Off-white `#F4F3F1` surface, Warm charcoal `#383432` text, Muted sage `#8FA898` accent; typography Inter, weight 300 body / 500 emphasis, layout Single page, scroll vertical, max-width 680px; dan style yang clean, minimalist, simple, tapi menarik.
Context:

* Single page, sections: Navbar, Hero, About, Experiences (Working, Organizational, Education), Skills, Projects, Contact, Footer
* Audience: HR Recruiters & Tech Lead di corporate companies
Constraints:

* Semantic HTML only (<header>, <nav>, <main>, <section>, <footer>)
* No styling (yet)
* Add comments untuk memisahkan masing-masing sections
Output:

* index.html only, no CSS
* Short comments per section

### AI Response
Bagus! Promptnya sudah jauh lebih solid — palette, typography, dan layout sudah eksplisit. ✅

INSERT INDEX.HTML

Langsung eksekusi:Ini `index.html`-nya! Sekarang lakukan **review** dulu sebelum lanjut ke Step 2 (CSS):

```
[x] Semantic HTML5 — <header>, <nav>, <main>, <section>, <article>, <footer>
[x] Zero non-semantic div sebagai section replacement
[x] Comments per section
[x] No inline styles
[x] Google Fonts Inter sudah di-link di <head>
[x] style.css sudah di-link (siap untuk step berikutnya)
```

Ada beberapa hal yang perlu **kamu isi sendiri** sebelum lanjut:
- Organizational experience — role dan nama organisasi kamu
- Education — jurusan dan nama universitas kamu
- Email, GitHub, LinkedIn yang sebenarnya

Sudah paham semua bagian kodenya? Ada yang mau ditanyakan sebelum lanjut ke **Step 2: CSS**? 🙂

## Step 2
### Prompt
Rolemu sekarang sebagai seorang senior frontend developer. Buatkan CSS style dari index.html yang telah dibuat tersebut. 
Context:

* Color palette:
   * Background: `#E9E5E6` (Platinum)
   * Surface: `#F4F3F1` (Off-white)
   * Text primary: `#383432` (Warm charcoal)
   * Text secondary: `#8A8480`
   * Text muted: `#B0ABA8`
   * Accent: `#8FA898` (Muted sage)
   * Accent light: `#E8EDEA`
   * Border: `rgba(56,52,50,0.08)`
* Typography: Inter, weight 300 body / 500 emphasis
* Max-width: 680px, centered
* Audience: HR Recruiter & Tech Lead at corporate companies

Constraints:

* Mobile-first (start from small screen, scale up)
* CSS variables for all colors in `:root`
* No frameworks (pure CSS only)
* Smooth scroll behavior
* Subtle fade-up animation on hero section only
* Sticky navbar with backdrop blur

Output:

* `style.css` only
* Comments per section (navbar, hero, about, dst)
* No inline styles

### AI Response
✅ Role ada sekarang. Langsung eksekusi!`style.css` sudah selesai! Sekarang **review** dulu sebelum lanjut:

```
[x] CSS variables di :root untuk semua warna
[x] Mobile-first — base styles untuk mobile, @media min-width: 600px ke atas
[x] Smooth scroll di html { scroll-behavior: smooth }
[x] Sticky navbar dengan backdrop-filter: blur
[x] Fade-up animation hanya di #hero
[x] Comments per section
[x] No inline styles
[x] No frameworks — pure CSS
```

**Cara test:** Download kedua file, taruh dalam satu folder yang sama, buka `index.html` di browser. Pastikan `style.css` ada di folder yang sama.

Sudah paham semua bagian CSS-nya? Ada yang mau ditanyakan sebelum lanjut ke **Step 3: Isi konten & polish**? 🙂

## Step 3
### Prompt
Kamu adalah seorang senior frontend developer. Lengkapi konten `index.html` yang sudah ada dengan informasi berikut:
Personal:

* Nama: Anindya Nitisara Dwi Sukmawati
* Tagline: I'm just a girl who curious about a lot of things!
* Email: anindyanitisara@gmail.com
* GitHub: adsrchve
* LinkedIn: anindya-nitisara
Working Experience:

* BRIN, Technopreneur Assistant, 2025 - 2026
* Deskripsi: Mengembangkan riset mengenai alat teknologi kesehatan dan menghasilkan prototipe serta proposal bisnis untuk keperluan komersialisasi.
Organizational Experience:

* Komunitas Tentor Teknik Fisika, Tutor Sebaya, 2022 - 2024
* Deskripsi: Memberikan tutor mata kuliah fisika dan matematika.
Education:

* Universitas Telkom, Teknik Fisika, 2021 - 2025
Projects:

* Learning Management System (AceLearn), website LMS untuk mengajar yang dapat diakses oleh guru dan siswa, FE(Next.js, Tailwind, Typescript) dan BE (NestJS, PostgreSQL, Prisma), https://ace-learn.vercel.app/ (currently inactive)
Skills tambahan (jika ada selain NestJS, Prisma, PostgreSQL, JavaScript):

* Project Management
Constraints:

* Jangan ubah struktur HTML atau CSS class yang sudah ada
* Hanya ganti placeholder text dengan konten asli
* Pertahankan tone: calm, professional, concise
Output: `index.html` yang sudah terisi konten lengkap

### AI Response
✅ RTCC-O check — Role ada, konten lengkap. Langsung eksekusi!`index.html` sudah terisi konten asli! **Review checklist:**

** nanti tambah juga filenya

```
[x] Nama lengkap — Anindya Nitisara Dwi Sukmawati
[x] Tagline — diadaptasi dari "curious about a lot of things"
[x] Working — BRIN, Technopreneur Assistant, 2025–2026
[x] Organizational — Komunitas Tentor Teknik Fisika, 2022–2024
[x] Education — Universitas Telkom, Teknik Fisika, 2021–2025
[x] Project — AceLearn dengan full stack + link live
[x] Skills — ditambah Next.js, TypeScript, Tailwind, Project Management
[x] Contact — email, GitHub adsrchve, LinkedIn anindya-nitisara
[x] Struktur HTML tidak berubah
```

Ada satu hal yang perlu **kamu cek sendiri** — deskripsi About section aku tulis ulang sedikit supaya lebih professional. Pastikan kamu paham dan setuju dengan semua kalimatnya sebelum lanjut! 😊

Siap ke **Step 4: Deploy ke GitHub Pages**?

## Step 4
### Prompt
Kamu adalah seorang senior developer. Jelaskan step-by-step cara deploy portfolio website statis ke GitHub Pages menggunakan repository yang sudah ada. Repository name: `anindyads-portfolio`.
Context:

* File yang sudah ada: `index.html`, `style.css`
* Repository sudah di-clone ke local
* OS: Windows (PowerShell)
Output:

* Step-by-step commands yang bisa langsung dijalankan
* Penjelasan singkat tiap command
* Expected result di akhir (live URL)

### AI Response
Langsung eksekusi! 🚀

---

## Step 4: Deploy ke GitHub Pages

### 1. Pindah ke folder repo
```powershell
cd path\to\anindyads-portfolio
```
Pastikan kamu sudah berada di dalam folder repo yang benar.

---

### 2. Cek status file
```powershell
git status
```
Akan muncul daftar file yang belum di-track. Pastikan `index.html` dan `style.css` ada di sana.

---

### 3. Tambahkan semua file
```powershell
git add .
```
Menandai semua file baru untuk di-commit.

---

### 4. Commit dengan pesan
```powershell
git commit -m "Add portfolio: index.html and style.css"
```
Menyimpan snapshot perubahan ke history Git secara lokal.

---

### 5. Push ke GitHub
```powershell
git push origin main
```
Mengirim file dari local ke repository GitHub kamu.

---

### 6. Enable GitHub Pages
Ini dilakukan di browser, bukan terminal:

```
1. Buka github.com/adsrchve/anindyads-portfolio
2. Klik tab Settings
3. Klik Pages (di sidebar kiri)
4. Pada Source → pilih: Deploy from a branch
5. Branch → pilih: main / (root)
6. Klik Save
```

---

### ✅ Expected Result

Setelah 1–2 menit, portfolio kamu akan live di:

```
https://adsrchve.github.io/anindyads-portfolio/
```

GitHub akan kirim notifikasi di tab Pages kalau sudah live. Kalau belum muncul, tunggu sebentar lalu refresh. 😊

---

Setelah live, jangan lupa update link **"Live →"** di project Portfolio Website di `index.html` dengan URL tersebut! Mau aku bantu update sekalian?