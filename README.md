# Buku Tamu Kampus (Minggu 11)

## Identitas
- Nama: Evan Janitra Prabandara Rauuf
- NIM: A12.2025.07363
- Mata kuliah: Pemrograman Web Dasar, Sistem Informasi UDINUS
- Tema: Buku Tamu
- Minggu: 11 (membaca dan menampilkan data POST)

## Tentang proyek ini
Di minggu 11 aku bikin aplikasi bisa baca tiga isian dari form (nama, email, pesan) lewat `$_POST`, lalu menampilkannya lagi di halaman respons. Teksnya dirapikan pakai `trim` dan ditampilkan lewat `htmlspecialchars` supaya tag HTML yang diketik user tidak ikut jalan.

Yang belum ada di tahap ini:
- Validasi isian (wajib isi, format email, batas panjang), baru dikerjakan di minggu 12
- Penyimpanan data ke database
- Kirim email beneran

## Cara menjalankan
1. Nyalakan Apache di XAMPP Control Panel (MySQL tidak perlu).
2. Taruh folder proyek di `C:\xampp\htdocs\demo`.
3. Buka `http://localhost/demo/index.php` di browser.

Bukanya harus lewat localhost ya, jangan klik dua kali filenya, karena PHP cuma jalan kalau lewat server.

## Isi folder
| File | Fungsinya |
|---|---|
| `index.php` | Form dengan tiga kolom (`nama`, `email`, `pesan`), pakai `action="proses.php"` dan `method="post"` |
| `style.css` | Tampilan form dan halaman respons |
| `proses.php` | Menerima data POST, `trim`, lalu menampilkannya dengan `htmlspecialchars` |
| `latihan.php` | Latihan variabel dan `if` dari minggu 10 |
| `cek-lingkungan.php` | Buat ngecek versi PHP dan mbstring (minggu 10) |

## Hubungan name dan kunci POST
| name di HTML | Dibaca di PHP | Contoh |
|---|---|---|
| `nama` | `$_POST["nama"]` | Rani |
| `email` | `$_POST["email"]` | rani@example.com |
| `pesan` | `$_POST["pesan"]` | Halo kampus |

Yang menentukan kunci POST itu atribut `name`, bukan `id` atau tulisan label. `id` cuma dipakai buat nyambungin `label for` dan DOM.

## Cara kerja `proses.php`
1. Kalau requestnya bukan POST, langsung ditolak dengan status 405.
2. Ambil tiga nilai dari `$_POST`. Kalau kuncinya tidak ada, pakai `""` lewat `??`.
3. Kalau ada nilai yang bukan teks (misalnya dikirim sebagai `nama[]`), ditolak dengan status 400.
4. Semua nilai di-`trim` untuk buang spasi di pinggir.
5. Tampilkan pakai `htmlspecialchars($nilai, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8")`.

## Hasil pengujian

### Versi satu kolom (langkah 11.2 dan 11.3)
| ID | Yang dicoba | Harapan | Hasil aktual | Status (L/G) |
|---|---|---|---|---|
| W11-01 | Nama `Rani`, kolom lain valid | Muncul `Nama: Rani` | Muncul `Nama: Rani` | L |
| W11-02 | Nama `   Rani   ` (ada spasi di pinggir) | Spasinya hilang, jadi `Nama: Rani` | Muncul `Nama: Rani`, nilai `$nama` setelah trim adalah `"Rani"` | L |
| W11-03 | Buka `proses.php` langsung dari address bar | Ditolak, status 405 | Muncul tulisan "Gunakan form untuk mengirim data.", status di Network 405 | L |
| W11-04 | Ganti `name="nama"` jadi `name="nama_lengkap"`, lalu kirim | Nama jadi kosong | Halaman muncul tapi bagian Nama kosong, karena `$_POST["nama"]` tidak ada | L |

Setelah W11-04, `name="nama"` sudah aku kembalikan dan kubuktikan dengan kirim ulang form: sudah, nama `Rani` tampil lagi.

### Versi tiga kolom (langkah 11.4 sampai 11.6)
Pakai nama `Rani` dan email `rani@example.com`, yang diganti-ganti cuma isi pesan.

| ID | Yang dicoba | Harapan | Hasil aktual | Status (L/G) |
|---|---|---|---|---|
| W11-05 | Pesan `Halo kampus` | Nama, email, dan pesan tampil sesuai isian | Tampil Nama: Rani, Email: rani@example.com, Pesan: Halo kampus | L |
| W11-06 | Pesan `<b>Halo</b>` | Tampil apa adanya sebagai teks, tidak jadi tebal | Tampil persis `<b>Halo</b>`, tidak tebal | L |
| W11-07 | Pesan dua baris | Dua barisnya tetap kelihatan | Dua baris tetap terpisah di halaman respons | L |
| W11-08 | Buka `proses.php` langsung dari address bar | GET ditolak, status 405 | Ditolak, status 405 | L |

Hasil cek di DevTools (F12 > Network > `proses.php`): metodenya POST, dan di Payload ada kunci `nama`, `email`, `pesan` dengan nilai yang sama persis seperti yang diketik di form.

Tangkapan layar (disimpan di folder `bukti/`):
- Hasil normal: `bukti/w11-05.png`
- `<b>Halo</b>` tampil sebagai teks: `bukti/w11-06.png`

## Kendala dan perbaikan
| Gejala | Dugaan penyebab | Yang diperiksa | Perbaikan | Hasil uji ulang |
|---|---|---|---|---|
| Setelah edit `proses.php`, halaman tidak berubah | File belum disimpan | Cek tanda belum tersimpan di editor dan URL yang dibuka | Simpan file (Ctrl+S), lalu refresh | Halaman berubah sesuai kode terbaru |

