# Rencana presentasi AC coupling untuk PT Woodone Integra Indonesia

Disusun 21 Des 2026. Sumber: proposal HME 250/Q.PLTS/HME/XII/2026 (10 Des 2026) dan katalog *SolaX C&I BESS solution and product*.

## 1. Yang sudah dipelajari

### Klien
PT Woodone Integra Indonesia: patungan Woodone Co. Ltd (Jepang) dan Integra Group, pabrik pintu dan jendela kayu di Krian, Sidoarjo. Pembaca presentasi kemungkinan campuran manajemen (Jepang dan Indonesia) dan tim teknik/maintenance pabrik.

### Sistem yang ditawarkan
- Dua sistem terpisah, masing-masing di MDP1 dan MDP2: 120 kW / 416 kWh per MDP.
- Tiap MDP: 2 unit SolaX ESS-AELIO AEL208-3A (60 kW / 208 kWh, LFP 314 Ah, pendingin cairan, IP55), 1 EMS1000 PRO BOX-8, meter DTSU666 + CT untuk zero export, panel AC combiner berdiri (MCCB NSX 250 A dan 125 A, PM5350).
- Baterai dipasang di sisi AC (AC coupling) berdampingan dengan inverter PV on-grid yang sudah ada.
- "Without switching": tanpa lemari NEXUS ZERO. Katalog SolaX hanya mewajibkan lemari switching untuk paralel lebih dari 3 unit. Dengan 2 unit per MDP, perpindahan on/off-grid dilakukan oleh port EPS di inverter Aelio sendiri (konfigurasi katalog hal. 21).

### Cara kerja (8 mode dari proposal)
1. Siang, PV memasok beban umum dan beban kritis.
2. PV berlebih: mengisi baterai.
3. Baterai penuh dan PV masih berlebih: meter di titik sambung PLN mendeteksi arus balik, EMS menurunkan daya inverter PV (zero export).
4. PV kurang: baterai menutup kekurangan, sisanya dari PLN.
5. Baterai di SOC minimum: berhenti discharge, sisa energi disimpan untuk beban kritis saat padam.
6. PLN padam siang: Aelio jadi pembentuk jaringan (grid-forming), inverter PV ikut menyala lagi, PV + baterai memasok beban kritis.
7. PLN padam malam: baterai memasok beban kritis sampai SOC minimum.

### Angka kunci
| Item | Nilai |
|---|---|
| Daya per MDP | 2 x 60 kW = 120 kW (puncak EPS 90 kW selama 10 detik per unit) |
| Energi per MDP | 2 x 208 kWh = 416 kWh |
| Total dua MDP | 240 kW / 832 kWh |
| Efisiensi bolak-balik (RTE) | hingga 90% |
| Waktu pindah ke cadangan | datasheet inverter: 0 ms; proposal: kurang dari 10 ms |
| Harga per MDP | Rp 2.639.426.630 (belum PPN) |
| Total A+B + PPN 11% | Rp 5.859.527.118,60 |
| Garansi | proposal: 10 tahun ESS, instalasi 12 bulan. Katalog: inverter 5 th (jadi 10 th bila terhubung SolaX Cloud), baterai 10 th, aksesori 2 th |

### Riset AC vs DC coupling
Untuk pabrik yang sudah punya PV, AC coupling umumnya pilihan yang lebih murah dan lebih aman karena inverter PV lama tetap dipakai dan baterai bisa ditambah terpisah. DC coupling unggul di bangunan baru atau saat inverter lama memang akan diganti, dan bisa menyimpan energi yang terpotong (clipping). Sumber: energy-storage.news, Stem, pv magazine.

## 2. Temuan yang perlu dicek sebelum presentasi

1. **Merek inverter PV yang sudah terpasang.** Zero export dan mode padam siang bergantung pada EMS1000 PRO yang bisa memerintah inverter PV. Diagram proposal memakai SolaX MEGA/FORTH. Kalau inverter Woodone merek lain, kompatibilitas harus dipastikan.
2. **Kemungkinan dobel hitung di BOQ.** AEL208-3A menurut datasheet sudah berisi inverter (dimensi dan berat "with inverter"), tetapi BOQ mencantumkan lagi "PCS Aelio 60 kW" x2 senilai Rp 211,8 juta per MDP.
3. **Waktu pindah tidak konsisten:** proposal menulis kurang dari 10 ms, datasheet 0 ms. Pilih satu angka.
4. **Garansi:** proposal menulis "10 tahun ESS" tanpa merinci inverter dan aksesori.
5. Salah tulis kecil di BOQ: "SPD DC 2P" padahal spesifikasinya SPD AC 3P+N; "Grounding Cable Ess Trene" padahal produknya Aelio; "Heavy Machinary".
6. **Judul harga** menulis "Solar PV System Rooftop Included", tetapi BOQ tidak berisi modul atau inverter PV.
7. **Data beban kritis Woodone belum ada.** Tanpa angka ini, lama cadangan saat padam tidak bisa dihitung (contoh: beban kritis 60 kW, 416 kWh, SOC 90%-10% -> sekitar 5,5 jam).

## 3. Konsep presentasi

Satu file HTML offline, 16:9, dibuka di browser dan bisa diproyeksikan. Gaya Apple: latar terang, satu gagasan per slide, judul besar, banyak ruang, warna aksen oranye dan hijau tua HME, panel translucent untuk kartu.

### Alur slide (12 slide)
1. **Sampul.** "Baterai untuk PLTS Woodone" + logo HME, nomor penawaran.
2. **Masalah yang dijawab.** Siang PV berlebih tidak terpakai karena zero export; PLN padam menghentikan beban kritis.
3. **AC coupling dalam satu gambar.** PV lama tetap, baterai disambung di sisi AC. Toggle interaktif "AC coupling / DC coupling" untuk membandingkan.
4. **Single line diagram interaktif.** SVG digambar ulang dari diagram proposal. Klik komponen (Aelio, EMS, meter/CT, combiner, beban kritis) untuk melihat fungsi dan spesifikasinya.
5. **Simulasi aliran daya sehari.** Slider jam 00:00-24:00: panah energi bergerak antara PV, baterai, beban, dan PLN, dengan SOC baterai berubah. Mencakup mode 1-5.
6. **Saat PLN padam.** Tombol "Padamkan PLN" (siang / malam): beban umum terputus, Aelio jadi grid-forming, beban kritis tetap menyala.
7. **Zero export.** Animasi meter mendeteksi arus balik, EMS menurunkan daya inverter PV.
8. **Kenapa tanpa lemari switching.** 2 unit per MDP masih di bawah batas 3 unit; perbandingan dengan konfigurasi NEXUS ZERO.
9. **Perangkat.** Kartu ESS-AELIO, EMS1000 PRO, panel combiner; foto produk diambil dari datasheet.
10. **Kapasitas per MDP dan kalkulator cadangan.** Input beban kritis (kW) -> perkiraan jam cadangan.
11. **Investasi dan garansi.** Harga per MDP dan total (kalau disetujui untuk ditampilkan).
12. **Langkah berikutnya.** Survei beban kritis, cek inverter PV, jadwal pemasangan 2 bulan.

### Interaksi dan gerak (skill apple-design)
- Navigasi: panah keyboard, swipe di layar sentuh dengan momentum dan rubber-band di slide pertama dan terakhir, indikator titik di bawah.
- Pegas tanpa pantulan untuk perpindahan slide; transisi bisa diinterupsi.
- Tombol merespons saat ditekan, bukan saat dilepas.
- Panel detail muncul dari komponen yang diklik dan kembali ke tempat yang sama.
- `prefers-reduced-motion`: animasi diganti cross-fade.
- Mode presenter: tombol `N` menampilkan catatan bicara.

### Gaya tulisan
Mengikuti PANDUAN-TULISAN.md dan aturan anti-AI di AGENTS.md: angka spesifik, kalimat pendek, tanpa klaim megah, tanpa em dash berlebihan, sentence case.

### File hasil
- `claude/desain/woodone-ac-coupling/index.html` (satu file, tanpa internet)
- `claude/desain/woodone-ac-coupling/aset/` (foto produk dari datasheet, logo HME dari `aset/`)

## 4. Peran Antigravity
Tidak wajib. UI, diagram SVG, dan animasi dikerjakan Claude di HTML supaya angka dan sambungan diagram tepat. Antigravity hanya berguna untuk satu hal opsional: gambar pembuka (render unit ESS-AELIO di samping pabrik Woodone). Catatan TUGAS.md: visual unit SolaX butuh acuan file 3D `.glb`, dan `.glb` untuk Aelio belum ada.

## 5. Yang perlu diputuskan pengguna
1. Bahasa presentasi: Indonesia, Inggris, atau dua bahasa (ada toggle).
2. Harga ditampilkan atau tidak.
3. Merek dan kapasitas inverter PV yang sudah ada di MDP1 dan MDP2.
4. Angka beban kritis per MDP (kalau ada).
5. Temuan BOQ nomor 2 dan 3 dikoreksi dulu atau tidak.
