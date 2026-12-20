# Sharing Sessions & Talks — Rusli Abdulah

Satu repo untuk semua slide sharing session, pelatihan, dan presentasi. Setiap talk punya folder sendiri, semua slide Beamer memakai satu tema bersama, dan GitHub Pages menampilkan halaman daftar beserta penampil slide.

Situs: `https://rabdulah85.github.io/<nama-repo>/` (mis. nama repo `talks`)

## Struktur

```
index.html                    halaman daftar (dibaca dari talks.json; bisa dicari)
viewer.html                   penampil slide PDF: viewer.html?talk=<id>
talks.json                    daftar talk: judul, acara, tanggal, tag, jenis
theme/regio-beamer.tex        tema bersama: headline hijau, judul biru, penekanan merah
templates/beamer/             template untuk talk baru
talks/
  2026-12-lpdp-feb-undip/
    slides.tex                sumber slide
    notes.tex                 catatan pembicara (tidak diterbitkan)
    public/                   (opsional) gambar/file lain yang boleh diterbitkan
.github/workflows/deploy.yml  kompilasi semua talk + deploy
```

## Menambah talk baru

1. Salin `templates/beamer/` menjadi `talks/YYYY-MM-nama-singkat/` (mis. `talks/2027-03-kausal-inferensi-unair/`).
2. Di `slides.tex` dan `notes.tex`, ganti `NAMA-FOLDER` dengan nama folder talk. Tema bersama dimuat otomatis.
3. Tambahkan satu entri di `talks.json`:
   ```json
   {
     "id": "2027-03-kausal-inferensi-unair",
     "type": "beamer",
     "title": "Judul",
     "subtitle": "Subjudul",
     "event": "Nama acara",
     "date": "2027-03-15",
     "tags": ["kausal", "ekonometrika"]
   }
   ```
4. Commit dan push. GitHub Actions mengompilasi PDF dan memperbarui situs.

Jenis talk di `talks.json`:
- `beamer`: dikompilasi dari `talks/<id>/slides.tex`, dibuka lewat `viewer.html`
- `html`: slide HTML yang sudah jadi (mis. Quarto revealjs hasil render) ditaruh di `talks/<id>/public/`; tambahkan `"file": "nama.html"` bila bukan `index.html`
- `link`: slide yang tetap disimpan di tempat lain; isi `"url"`

## Kompilasi lokal

```bash
cd talks/2026-12-lpdp-feb-undip
latexmk -pdf slides.tex     # slide
latexmk -pdf notes.tex      # catatan pembicara
```

Untuk melihat situs secara lokal, jalankan `python3 -m http.server` di root repo lalu buka `http://localhost:8000` (perlu `slides.pdf` hasil kompilasi).

## Mengedit di Overleaf (GitHub sync, akun premium)

Repo ini dibuat agar bisa dikompilasi langsung di Overleaf: tema dan gambar dicari baik dari folder talk maupun dari root project.

**Sekali saja**
1. Push repo ini ke GitHub.
2. Overleaf → *Account Settings* → hubungkan akun GitHub.
3. Overleaf → *New Project → Import from GitHub* → pilih repo ini. (Project Overleaf yang sudah ada tidak bisa ditautkan ke repo yang sudah ada; project harus dibuat lewat impor ini.)

**Setiap kali mengedit**
1. Di Overleaf: *Menu → GitHub → Pull GitHub changes* (bila ada perubahan dari GitHub).
2. *Menu → Main document* → pilih `talks/<id>/slides.tex` talk yang sedang dikerjakan. Compiler: pdfLaTeX.
3. Edit dan cek pratinjau.
4. *Menu → GitHub → Push Overleaf changes to GitHub*. GitHub Actions lalu membangun ulang situs.

**Aturan sederhana:** edit di satu tempat dalam satu waktu. Bila sempat mengedit di GitHub, *pull* dulu di Overleaf sebelum mengedit lagi.

Talk baru di Overleaf: salin folder `templates/beamer/` ke `talks/<id>/`, ganti `NAMA-FOLDER` di `slides.tex` dan `notes.tex` dengan `<id>`, lalu tambah entri di `talks.json`.

Gambar: taruh di `talks/<id>/public/` dan panggil cukup dengan nama file, mis. `\includegraphics[width=.5\textwidth]{foto-lab}`. Isi `public/` ikut terbit di situs.

## Mengaktifkan GitHub Pages

*Settings → Pages → Build and deployment → Source:* **GitHub Actions**. Selesai; setiap push ke `main` memicu build.

## Penanda isi

Perintah `\isi{...}` mencetak teks merah dalam kurung siku untuk bagian yang belum diisi. Cari `\isi{` sebelum presentasi.
