# CardioDose — Lembar Perhitungan Dosis Obat (GitHub Pages)

Aplikasi web statis satu file (`index.html`): isi data pasien, lihat preview, cetak lembar A4 portrait. Tanpa login, backend, atau database.

## Deploy
1. Unggah `index.html` dan `.nojekyll` ke root repository (hapus `.github/workflows/jekyll-docker.yml` dan `logo-rsua.png`; logo sudah tertanam di `index.html`).
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.

## Cara pakai
Isi **berat badan** (wajib; koma atau titik), lalu tinggi, umur, dan identitas. Tekan **Lihat preview lembar**, lalu **Cetak / Simpan PDF** (A4, portrait, skala 100%, aktifkan Background graphics). Esc menutup preview.

## Privasi
Data hanya diproses di browser dan tidak disimpan. Repository Pages bersifat publik: jangan menaruh data pasien nyata di kode. Ikuti kebijakan privasi RS.

## Rumus (sesuai kode)
- Vasoaktif (cc/jam): Dopamin/Dobutamin 5 mg/cc = dosis×60×BB/5000; Noradrenalin dan Adrenalin dalam nano (ng/kg/mnt) = dosis×60×BB/(1000×mcg/mL); Milrinon 0,2 mg/cc = dosis×60×BB/200; Nitrocyn 0,5 mg/cc = dosis(µg/mnt)×60/500.
- Milrinon loading: 50 µg/kg dalam 10 menit pada 0,2 mg/cc, laju = BB×50×6/200 cc/jam selama 10 menit (total BB×50/200 cc).
- Heparin 400 unit/kg; cc dihitung pada 1000 unit/cc (vial 5000 unit/cc harus diencerkan dulu). Protamin 4 mg/kg = 0,4×BB cc pada 10 mg/cc.
- Transamin 100 mg/cc: awal 50 mg/kg dalam 30 menit; lanjutan = dosis awal ÷ 4 = 12,5 mg/kg/jam.
- Precedex: mcg/jam = dosis(mcg/kg/jam)×BB; cc/jam = mcg/jam ÷ konsentrasi. BSA Mosteller.

## Belum diverifikasi (jangan dipakai klinis sebelum dikonfirmasi)
- Dopamin: Catatan 200 mg/50 cc (4 mg/cc) vs rumus 5 mg/cc.
- Noradrenalin: 4 mg/50 cc (0,08 mg/cc) tidak ada di tabel (0,1; 0,05; 0,0125 mg/cc).
- Transamin: dosis awal 50 mg/kg dan lanjutan 12,5 mg/kg/jam perlu dicek ke protokol RS.
- Nitrocyn: tabel kedua sampai 450 µg/menit.
- Tidak ada batas dosis maksimum, kontraindikasi, atau penyesuaian fungsi organ.

Alat bantu hitung, bukan rekomendasi dosis. Wajib double-check oleh dua tenaga berwenang, sesuai formularium, label produk, dan protokol RS.
