# Developer Guides

## Feature

### Login System

Untuk system login akan ada beberapa input:

- **Display Name**: Nama yang akan ditampilkan ke publik.
- **Username**: Nama unik yang digunakan untuk login.
- **Password**: Kata sandi untuk otentikasi.
- **Email**: Digunakan untuk verifikasi akun dan notifikasi.

Pengguna dapat melakukan aktivitas tanpa perlu verifikasi email. Namun, beberapa halaman atau fitur akan memerlukan akun yang telah terverifikasi.

Setiap pengguna dapat memiliki **Title** (Gelar/Peran). Halaman voting tertentu hanya dapat diakses oleh pengguna yang memiliki *title* yang sesuai.

## Later

### Optimization

#### Caching

Untuk sistem voting, akan diimplementasikan caching menggunakan **Redis** guna mempercepat waktu respons dan mengurangi beban pada database.

#### Database

- Di area yang melibatkan query data yang berat dan kompleks, pertimbangkan untuk menggunakan **raw query**.

#### N8N Integration

Akan diintegrasikan dengan **N8N** untuk otomatisasi alur kerja, seperti melacak *issue* baru di GitHub dan mengirimkan notifikasi secara otomatis ke Discord.
