# AGENTS.md: Proyek UI/UX Kelompok (tenggat 18 Desember 2026)

Berkomunikasilah dalam bahasa Indonesia. Teks website juga berbahasa Indonesia.

## Hasil akhir
1. Website kelompok yang menautkan dua portofolio
2. Desain UI/UX dan prototipe: satu untuk industri, satu untuk pendidikan
3. Website portofolio industri dan pendidikan
4. Semuanya di-deploy ke Vercel

## Struktur folder
    template/Template_Semi-Portofolio_UI_UX.html   (jangan diubah)
    riset/industri/        data asli dari tim
    riset/pendidikan/      data asli dari tim
    public/index.html      web kelompok
    public/foto/           anggota-1.jpg s.d. anggota-4.jpg, produk-industri.jpg, produk-pendidikan.jpg
    public/industri/index.html
    public/pendidikan/index.html

## Web kelompok
- Urutan: judul dan deskripsi, 4 card anggota (foto, nama, NIM, peran), lalu 2 card produk
- Card produk bersampingan di desktop (industri dan pendidikan), bertumpuk di HP
- Latar putih, teks hitam, aksen #0070F3, font Geist
- Satu file HTML statis dengan CSS di dalamnya

## Portofolio
- Salin dari template, pertahankan struktur dan gayanya
- Urutan kerja, berhenti dan minta persetujuan di tiap tahap:
  1. Persiapan riset (pertanyaan wawancara, kompetitor beserta sumber)
  2. Analisis: affinity diagram, prioritas masalah, persona, POV, HMW, research question
  3. Site map dan user flow
  4. Wireframe lo-fi
  5. Design system
  6. Hi-fi dan prototipe
  7. Usability testing (dilakukan tim dengan pengguna asli), lalu iterasi
  8. Isi portofolio
- User flow hanya 4 komponen: Start/End, Decision, Page, Interaction/Action. Decision yang mengulang proses wajib punya loopback. Tanpa screenshot UI.
- Pengujian hanya Usability Testing. Dilarang mencantumkan Alpha, Beta, Black-Box, atau White-Box Testing.

## Figma
- Desain dan prototipe portofolio dibuat di Figma Design lewat MCP
- Figma Make boleh dipakai untuk eksplorasi. Baca lewat MCP resources. Jika tidak terbaca, katakan terus terang, jangan menebak.
- Cek akun dengan whoami sebelum membuat file baru

## Aturan wajib
- Jangan mengarang nama, NIM, data wawancara, kutipan, skor SUS, atau hasil uji. Jika belum ada, biarkan placeholder [ ] dan beri tahu.
- Jangan menimpa atau menghapus file tanpa persetujuan
- Jangan menulis token atau API key ke dalam file
- Deploy hanya setelah disetujui: cd public && npx vercel --prod

## Cek sebelum final
- Tidak ada placeholder [ ] atau kotak petunjuk template
- Link prototipe tanpa onclick="return false" dan berisi URL asli
- Halaman rapi di desktop dan HP, semua foto dan tautan berfungsi
- Ingatkan tim mengatur akses Figma "anyone with the link can view"
