# Soundboard

Soundboard sederhana berbasis web untuk memutar koleksi suara sendiri. Aplikasi berjalan langsung di browser tanpa server atau dependensi tambahan.

## Fitur

- Tambahkan beberapa file audio sekaligus melalui tombol **+ Tambah suara** atau dengan menyeret file ke halaman.
- Putar dan hentikan suara lewat tombol pad atau pintasan keyboard.
- Atur volume keseluruhan maupun volume tiap suara.
- Aktifkan loop, geser posisi pemutaran, dan hentikan semua suara sekaligus.
- Ubah nama, warna, dan pintasan suara; hapus suara yang tidak diperlukan.
- Susun ulang pad dan simpan koleksi secara lokal di browser menggunakan IndexedDB.
- Mendukung tema terang/gelap mengikuti pengaturan sistem.

## Menjalankan

Buka `index.html` di browser modern. Tidak perlu proses instalasi maupun build.

## Cara menggunakan

1. Pilih **+ Tambah suara** dan pilih satu atau beberapa file audio. File juga dapat diseret ke halaman.
2. Klik pad untuk memutar atau menghentikan suara tersebut.
3. Gunakan tombol **✎** pada pad untuk mengubah nama, warna, pintasan, atau menghapus suara.
4. Gunakan tombol **🔁** untuk mengaktifkan atau mematikan loop.
5. Geser kontrol volume dan posisi pemutaran sesuai kebutuhan.
6. Gunakan tombol **Stop semua** atau tombol **Esc** untuk menghentikan semua suara yang sedang diputar.

### Pintasan keyboard

- Tekan pintasan satu karakter yang ditampilkan pada pad untuk memutar atau menghentikan suara.
- Tekan **Esc** untuk menghentikan semua suara.
- Pintasan dapat diatur melalui tombol **✎**. Jika pintasan yang sama sudah dipakai, pintasan pada suara sebelumnya akan dikosongkan.

## Format audio

Aplikasi menerima file audio yang dikenali browser. Format yang disebutkan dalam pemeriksaan file aplikasi meliputi MP3, WAV, OGG, M4A, AAC, dan FLAC; kemampuan memutar format tertentu bergantung pada browser.

## Penyimpanan dan privasi

Data suara disimpan di IndexedDB browser pada perangkat ini. File audio tidak diunggah ke server. Data biasanya tetap tersedia saat halaman dibuka kembali di browser yang sama, tetapi dapat hilang jika data situs/browser dihapus. Jika penyimpanan browser tidak tersedia atau penuh, aplikasi akan menampilkan pesan status.
