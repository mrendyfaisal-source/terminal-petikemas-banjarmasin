# Kinerja Terminal Petikemas Banjarmasin

Dashboard kunjungan kapal Januari–Desember 2026, diimprove dari dashboard lama buatan Claude dan diperbarui dengan data Desember.

- `index.html`: dashboard dengan filter bulan/pelayaran/kapal, market share, waiting time, penyebab henti, dan kunjungan per kapal
- `data.json`: ringkasan bulanan, 957 kunjungan per kapal, dan penyebab henti
- `perbarui.html`: menyiapkan `data.json` baru dari file Excel kinerja
- `simulasi.html`: simulasi interaktif jumlah kapal pelayaran rute Surabaya–Banjarmasin, update Desember sementara
- `manifest.webmanifest`, `sw.js`, `icons/`: bisa dipasang di Layar Utama dan dibuka offline dengan data terakhir
- `.github/workflows/deploy-pages.yml`: deploy otomatis ke GitHub Pages setiap push ke `main`

Data per 7 Desember 2026 pukul 15.45 WITA. Desember masih sementara: 18 kapal, 9.824 box, dan 11.680 TEUs. Total sementara 957 kapal, 468.078 box, dan 557.671 TEUs.

Website: https://mrendyfaisal-source.github.io/terminal-petikemas-banjarmasin/
