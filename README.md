# Studio Software Offline v7

## Isi paket
- `index.html` — aplikasi utama.
- `manifest.webmanifest` — manifest PWA dalam format JSON.
- `manifest.json` — salinan manifest JSON.
- `sw.js` — service worker untuk cache offline.
- `studio-config.json` — konfigurasi fitur.
- `icons/` — ikon aplikasi 192px dan 512px.
- `studio-software-offline-v6-original.html` — salinan cadangan sumber awal.

## Fitur
- Pembaca kode HTML dengan pewarnaan sintaks dan mode ketik otomatis.
- Pratinjau HTML di iframe sandbox.
- Pemindai statis sederhana untuk pola jaringan, pelacak, dan kode tersamar.
- Tab Kanvas dengan perekaman yang dipotong ke area kanvas.
- PWA dan cache dasar agar aplikasi dapat dibuka kembali offline setelah kunjungan pertama.

## Unggah ke GitHub Pages
1. Buat repository GitHub baru.
2. Ekstrak ZIP dan unggah seluruh isi folder ini ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu simpan.
5. Buka URL GitHub Pages yang diberikan. Buka sekali saat online agar service worker menyimpan file inti.
6. Jika tersedia, pilih **Add to Home screen** atau **Install app** dari browser.

## Cara merekam kanvas
1. Impor file HTML atau tempel kode.
2. Buka tab **Kanvas**.
3. Tekan **Mulai rekam kanvas**.
4. Pada dialog izin berbagi, pilih tab browser yang sedang menampilkan Studio ini.
5. Tekan **Berhenti** untuk menyimpan video `.webm`.

## Batasan teknis perekaman
Browser tidak menyediakan API standar untuk merekam DOM/iframe secara langsung tanpa izin berbagi layar. Karena itu, Studio meminta izin berbagi tab, mengambil stream tab yang dipilih, lalu memotong gambar stream sesuai posisi kotak kanvas. Video hasilnya hanya berisi area kanvas, bukan header dan kontrol Studio, selama posisi/ukuran halaman tidak berubah.
- Jangan berpindah tab, menggulir, atau mengubah ukuran jendela selama rekaman.
- Audio tidak direkam.
- Paling stabil di Chrome/Edge desktop terbaru melalui HTTPS (GitHub Pages menggunakan HTTPS).
- Browser Android tertentu tidak mendukung `getDisplayMedia`; bila tidak tersedia, gunakan browser desktop yang mendukung.
- Hasil rekaman berupa WebM; dukungan pemutaran dapat berbeda antarperangkat.

## Batasan offline dan keamanan
Service worker bekerja pada HTTPS atau localhost. Membuka HTML langsung dari `file://` tetap memungkinkan sebagian fungsi inti, tetapi PWA dan cache offline tidak aktif seperti pada hosting HTTPS. Kunjungan pertama perlu internet untuk memasang cache.
Pemindai keamanan hanya pemeriksaan pola teks, bukan audit keamanan menyeluruh. Jangan impor HTML yang tidak dipercaya. Pratinjau tetap berjalan dalam iframe sandbox.
