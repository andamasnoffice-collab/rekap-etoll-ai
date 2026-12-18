# Guest Read Model — Security Contract

## Tujuan

Mempertahankan akses tanpa login untuk tab **Dashboard** dan **Tabel Transaksi** tanpa membuka Firebase Realtime Database utama kepada publik.

## Status implementasi

Dokumen ini adalah kontrak implementasi, bukan endpoint aktif. Repository saat ini hanya berisi aplikasi HTML, Firebase Rules, dan workflow validasi; belum ada source Cloud Functions/API server tepercaya. Jangan mengaktifkan akses publik ke node `cards`, `transactionsByMonth`, atau `monthlyDeposits` sebagai jalan pintas.

## Arsitektur wajib

1. Browser guest memanggil HTTPS endpoint publik khusus, misalnya `GET /api/guest-dashboard` dan `GET /api/guest-transactions?month=YYYY-MM`.
2. Endpoint berjalan pada backend tepercaya (Firebase Cloud Functions/Cloud Run) dengan Firebase Admin SDK.
3. Backend membaca Firebase menggunakan service identity di server, bukan kredensial Admin yang ditanam di HTML.
4. Backend membentuk response baru berdasarkan allowlist field. Jangan mengembalikan objek Firebase mentah lalu menghapus field sensitif secara blacklist.
5. Nomor kartu pada response publik hanya berupa `cardLast4`; nomor penuh tidak boleh ada pada response, log, error, cache, maupun payload browser.
6. Firebase Rules utama tetap menolak pembacaan unauthenticated. Tidak ada root-level public `.read`.
7. Admin tetap menggunakan Email/Password + custom claim `admin: true`. Reader terautentikasi tetap mengikuti Rules dan kewenangan yang ditetapkan; guest endpoint tidak memberikan hak tulis.

## Kontrak data publik

Response hanya boleh memuat data yang diperlukan Dashboard dan Tabel Transaksi, misalnya:

- Dashboard: agregat jumlah transaksi dan total nominal per periode yang disetujui.
- Transaksi: tanggal, merchant, nominal, invoice/reference yang telah dinilai aman, dan `cardLast4`.
- Kartu: label tampilan non-identifying yang diperlukan dan `cardLast4`.

Jangan publikasikan saldo individual, bukti pembayaran/URL Drive, nama lengkap driver, nomor polisi, data kasbon, profil SPJ, master data, token, UID, atau field internal lain kecuali ada kebutuhan bisnis yang disetujui dan dasar akses yang sah.

## Pembentukan 4 digit terakhir

Backend menghitung dari nomor kartu sumber di server:

```js
function cardLast4(value) {
  const digits = String(value ?? '').replace(/\\D/g, '');
  return digits.length >= 4 ? digits.slice(-4) : null;
}
```

Jangan pernah mengirim nomor lengkap ke client untuk kemudian dimasking dengan JavaScript.

## Pengamanan endpoint

- Hanya metode GET dan parameter tervalidasi; bulan harus cocok dengan `YYYY-MM`.
- Terapkan rate limiting, batas jumlah hasil/paginasi, timeout, dan response size limit.
- Gunakan cache publik singkat hanya untuk response yang sudah disanitasi; jangan cache data mentah.
- Jangan menerima path Firebase, nama node, atau query bebas dari client.
- Cegah CORS wildcard bila tidak diperlukan; tetap anggap CORS bukan mekanisme autentikasi.
- Jangan memasukkan nomor kartu penuh atau isi transaksi sensitif ke log.
- App Check dapat menjadi lapisan tambahan untuk klien resmi, tetapi bukan pengganti otorisasi dan redaksi data.

## Uji wajib sebelum guest dibuka

1. Request tanpa login berhasil hanya pada endpoint guest.
2. Request langsung ke Firebase REST untuk `/cards.json`, `/transactionsByMonth.json`, dan node privat lainnya tetap ditolak tanpa auth.
3. Telusuri response, Network, source map, local/session storage, cache, dan log: tidak boleh ada nomor kartu penuh.
4. Pastikan hanya empat digit terakhir yang tersedia untuk setiap kartu.
5. Pastikan guest tidak dapat membaca master driver/vehicle, kasbon, SPJ, riwayat bukti deposit, atau mengirim write.
6. Pastikan Dashboard dan Tabel Transaksi tetap tampil pada refresh, termasuk mobile.
7. Jika backend gagal, tampilkan status gagal/muat ulang; jangan tampilkan cache internal atau data contoh sebagai data resmi.

## Prasyarat yang belum tersedia

- Source backend/Cloud Functions atau Cloud Run beserta konfigurasi deploy.
- Definisi allowlist final berdasarkan field transaksi aktual.
- Akses untuk deploy dan pengujian endpoint pada project Firebase produksi.

Sebelum prasyarat tersebut tersedia dan seluruh uji lulus, guest harus tetap tidak mendapat data transaksi dari Firebase utama.