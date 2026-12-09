

# Aplikasi Kasir Toko — Flutter

Aplikasi kasir berbasis **Flutter** untuk membantu pengelolaan produk, stok, dan transaksi penjualan toko. Aplikasi menggunakan Firebase Authentication untuk autentikasi pengguna dan Cloud Firestore untuk penyimpanan serta sinkronisasi data.

## Fitur

### Autentikasi dan pengguna

- Login menggunakan email dan password melalui Firebase Authentication.
- Membaca profil pengguna dan role dari Cloud Firestore.
- Mendukung peran **Admin** dan **Kasir**.
- Memeriksa sesi pengguna saat aplikasi dibuka.
- Logout dari aplikasi dan mengakhiri sesi Firebase.

### Dashboard

- Menampilkan ringkasan penjualan dan jumlah transaksi hari ini.
- Menampilkan informasi yang disesuaikan dengan role pengguna.
- Admin dapat melihat ringkasan toko dan aktivitas transaksi terbaru.
- Ringkasan transaksi memperhitungkan nota yang tidak dibatalkan.

### Manajemen produk dan stok

- Menampilkan daftar produk dari Cloud Firestore secara real-time.
- Menambahkan, mengubah, dan menghapus produk oleh Admin.
- Menyimpan nama, kategori, harga, dan jumlah stok produk.
- Menampilkan detail produk.
- Mencari dan memfilter produk.
- Menggunakan sumber data produk yang sama pada halaman inventaris dan kasir.

### Kasir / Point of Sale (POS)

- Menampilkan produk yang tersedia untuk dijual.
- Mencari dan memfilter produk berdasarkan kategori.
- Menambahkan produk ke keranjang.
- Mengubah kuantitas dan menghitung subtotal.
- Memeriksa ketersediaan stok sebelum checkout.
- Mendukung diskon nominal maupun persentase.
- Memvalidasi nominal uang tunai yang diterima dan menghitung kembalian.
- Menyimpan transaksi ke Cloud Firestore serta memperbarui stok produk.
- Menggunakan ID checkout untuk membantu mencegah transaksi ganda saat percobaan checkout diulang.

### Riwayat transaksi dan struk

- Menampilkan riwayat transaksi dari Firestore.
- Memfilter riwayat berdasarkan rentang waktu.
- Mencari transaksi.
- Menampilkan detail nota/struk, termasuk item, subtotal, diskon, total, uang diterima, dan kembalian.
- Admin dapat melihat transaksi toko dan membatalkan nota.
- Kasir hanya dapat melihat transaksi miliknya.

## Teknologi yang digunakan

| Teknologi               | Kegunaan                                                          |
| ----------------------- | ----------------------------------------------------------------- |
| Flutter                 | Framework pengembangan aplikasi                                   |
| Dart                    | Bahasa pemrograman                                                |
| Material 3              | Komponen dan tema antarmuka                                       |
| Firebase Core           | Inisialisasi Firebase                                             |
| Firebase Authentication | Autentikasi email dan password                                    |
| Cloud Firestore         | Penyimpanan dan sinkronisasi data pengguna, produk, dan transaksi |

## Struktur proyek

```text
lib/
├── app/
│   ├── constants/       # Konstanta aplikasi
│   └── routes/          # Rute dan navigasi
├── features/
│   ├── auth/            # Login, autentikasi, dan model pengguna
│   ├── dashboard/       # Dashboard dan navigasi utama
│   ├── inventory/       # Produk dan pengelolaan stok
│   └── pos/             # Kasir, keranjang, pembayaran, struk,
│                        # dan riwayat transaksi
├── shared/
│   ├── utils/           # Utilitas bersama
│   └── widgets/         # Komponen UI yang digunakan ulang
├── firebase_options.dart # Konfigurasi Firebase
└── main.dart            # Entry point aplikasi
```

## Gambaran alur aplikasi

```mermaid
flowchart TD
    A([Mulai]) --> B[Login]
    B --> C{Autentikasi berhasil?}
    C -- Tidak --> B
    C -- Ya --> D[Ambil profil dan role dari Firestore]
    D --> E{Role pengguna}
    E -- Admin --> F[Dashboard Admin]
    E -- Kasir --> G[Dashboard Kasir]
    F --> H[Kelola produk dan stok]
    F --> I[Lihat ringkasan dan riwayat transaksi]
    G --> J[Buka halaman POS]
    H --> J
    J --> K[Pilih produk dan masukkan ke keranjang]
    K --> L[Atur kuantitas dan diskon]
    L --> M[Validasi stok dan pembayaran tunai]
    M --> N{Checkout berhasil?}
    N -- Tidak --> K
    N -- Ya --> O[Simpan transaksi dan perbarui stok]
    O --> P[Tampilkan struk]
    P --> Q([Selesai])
```

## Alur demo aplikasi

Video demo memperlihatkan alur berikut:

1. Login sebagai Admin.
2. Menambahkan produk atau stok.
3. Logout dari akun Admin.
4. Login sebagai Kasir.
5. Memilih produk dan melakukan transaksi.
6. Memproses pembayaran.
7. Menampilkan hasil transaksi atau struk.

## Video demo

[https://youtu.be/yo6LWKNWYVE](https://youtu.be/yo6LWKNWYVE)

[**Tonton Video Demo Aplikasi Kasir**](https://youtu.be/yo6LWKNWYVE)

```markdown
https://youtu.be/yo6LWKNWYVE
```

## Persyaratan

- Flutter SDK yang sesuai dengan batas versi pada `pubspec.yaml`.
- Dart SDK.
- Android Studio atau perangkat Android untuk menjalankan aplikasi.
- Proyek Firebase yang telah dikonfigurasi.
- Firebase Authentication dengan metode Email/Password diaktifkan.
- Cloud Firestore telah dibuat dan memiliki data pengguna sesuai struktur aplikasi.

## Instalasi dan menjalankan aplikasi

1. Clone repository:

   ```bash
   git clone https://github.com/syawil66/kasir_mobile.git
   cd kasir_mobile
   ```

2. Ambil dependensi:

   ```bash
   flutter pub get
   ```

3. Pastikan konfigurasi Firebase tersedia dan sesuai dengan proyek Firebase yang digunakan. Konfigurasi platform aplikasi berada di:

   ```text
   lib/firebase_options.dart
   ```

4. Jalankan aplikasi:

   ```bash
   flutter run
   ```

## Konfigurasi Firebase

Aplikasi menginisialisasi Firebase saat dijalankan. Pastikan konfigurasi Firebase sesuai dengan platform yang digunakan.

Secara umum, aplikasi menggunakan koleksi berikut di Cloud Firestore:

| Koleksi        | Kegunaan                 |
| -------------- | ------------------------ |
| `users`        | Profil pengguna dan role |
| `products`     | Data produk dan stok     |
| `transactions` | Data transaksi penjualan |

Dokumen pengguna menggunakan UID Firebase Authentication sebagai ID dokumen, sehingga aplikasi dapat mengambil profil pengguna melalui `users/{uid}`.

**Catatan:** struktur dan aturan keamanan Firestore harus disesuaikan dengan implementasi aplikasi. Jangan mengandalkan pembatasan pada antarmuka saja; terapkan Firestore Security Rules untuk membatasi akses berdasarkan autentikasi dan role.

## Pengujian

Jalankan pengujian Flutter dengan perintah:

```bash
flutter test
```

## Catatan implementasi

- Data produk inventaris dan katalog POS menggunakan Cloud Firestore.
- Proses checkout menyimpan transaksi dan memperbarui stok produk.
- Pembayaran yang ditampilkan pada alur transaksi adalah pembayaran tunai.
- Fitur QRIS atau integrasi payment gateway tidak dinyatakan sebagai pembayaran otomatis kecuali telah dikonfigurasi secara terpisah.
- Ringkasan dashboard dan riwayat transaksi bersumber dari data transaksi yang tersimpan.
- Hak akses Admin dan Kasir berbeda pada beberapa halaman dan tindakan aplikasi.

## Pengembangan selanjutnya

- Menambahkan metode pembayaran digital atau integrasi payment gateway.
- Menambahkan laporan penjualan dan ekspor laporan.
- Menambahkan pencetakan struk.
- Mengembangkan pengujian otomatis untuk alur autentikasi, stok, checkout, dan riwayat transaksi.

## Lisensi

\<tba>
