[![CI](https://github.com/celinenn/myportfolio-mobile/actions/workflows/main.yaml/badge.svg)](https://github.com/celinenn/myportfolio-mobile/actions/workflows/main.yaml)

## Setup

### Prerequisites

- Flutter SDK (stable channel)
- Android emulator or Chrome (or a physical Android device with USB debugging)
- The Django backend running locally or deployed (see [Backend](#backend))

### Installation

1. Clone the repository and open the project folder:

   ```bash
   git clone https://github.com/celinenn/myportfolio-mobile.git
   cd myportfolio-mobile
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```

3. Generate the JSON serialization code (`*.g.dart` files are not committed to Git):

   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

   Re-run this command every time you change a model class in `lib/models/`.

### Running the app

The API base URL defaults to `http://10.0.2.2:8000` (the host machine as seen from an Android emulator). Override it with `--dart-define=API_BASE_URL=...` for other targets.

| Target | Command |
| --- | --- |
| Android emulator (local Django) | `flutter run` |
| Chrome / Flutter Web (local Django) | `flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8000` |
| Physical Android device (local Django) | `adb reverse tcp:8000 tcp:8000` then `flutter run --dart-define=API_BASE_URL=http://localhost:8000` |
| Deployed backend | `flutter run --dart-define=API_BASE_URL=https://<your-deployed-django-domain>` |

To build a release APK against the deployed backend:

```bash
flutter build apk --release --dart-define=API_BASE_URL=https://celine-nafisa-myportfolio.pws.cs.ui.ac.id
```

The CI pipeline also builds the APK and uploads it as the `app-release-apk` artifact in the **Actions** tab. It reads the backend URL from the `API_BASE_URL` repository variable.

## Backend

- Django repository: https://github.com/celinenn/myportfolio
- Deployed API: https://celine-nafisa-myportfolio.pws.cs.ui.ac.id/api/v1/<section>/

To test locally, start the backend first:

```bash
python manage.py runserver
```

### API endpoints used

| Method | Path | Auth |
| --- | --- | --- |
| GET | `/api/v1/<section>/` | Public |
| POST | `/api/v1/<section>/` | `Authorization: Token <key>` |
| POST | `/api/v1/auth/token/` | Public (username + password) |
| POST | `/api/v1/auth/logout/` | `Authorization: Token <key>` |

### Test account

To let the teaching assistants verify the add flow, log in with:

- Username: `<test-username>`
- Password: `<test-password>`


# Name : Celine Nafisa Setiawan

### NPM : 2506590201
### Class : PBP D
### Jurusan : Ilmu Komputer


## Pertanyaan Relatif

### Tugas 7

1. Pohon widget merupakan gambaran bagaimana widget-widget saling bersarang (nested) di dalam aplikasi, mulai dari widget akar (root) hingga widget daun (leaf) yang paling spesifik. 
Sebuah widget parent dapat memiliki satu atau lebih widget child (melalui properti seperti child atau children). Sedangkan widget parent bertanggung jawab untuk mengatur tata letak (layout), batasan ukuran (constraints), dan perilaku turunannya.

2. List widget yang saya gunakan:
- __MaterialApp__: Widget akar (root) yang mengonfigurasi tema global, judul aplikasi, dan rute utama.
- __Scaffold__: Menyediakan kerangka visual dasar Material Design (seperti pengaturan AppBar, body, dan drawer).
- __AppBar__: Menampilkan bilah navigasi di bagian atas layar (judul halaman dan tombol aksi).
- __Padding__: Memberikan jarak ruang kosong (spacing/padding) di sekeliling widget turunannya.
- __Column / Row__: Menyusun widget anak secara vertikal (Column) atau horizontal (Row).
- _Center_: Menyelaraskan widget turunannya agar berada tepat di tengah area induknya.
- __GridView__: Menampilkan daftar item dalam bentuk kisi-kisi dua dimensi (grid), digunakan untuk tombol menu.
- __Card__: Menampilkan kotak bergaya material dengan efek bayangan (elevation) dan sudut melengkung.
- __InkWell__: Menambahkan efek animasi sentuhan interaktif (ripple effect) saat sebuah area atau kartu ditekan.
- __Icon__: Menampilkan ikon grafis vector (misalnya ikon folder, sekolah, atau tambah).
- __Text__: Menampilkan string teks dengan gaya font, ukuran, dan warna tertentu.
- __SizedBox__: Memberikan ukuran kotak tetap atau spasi kosong vertikal/horizontal antar widget.
- __Drawer__: Menyediakan menu navigasi samping (sidebar) yang dapat ditarik keluar.
- __ListView__: Membuat daftar elemen yang dapat digulir (scrollable), digunakan di dalam menu navigasi atau halaman daftar.
- __ListTile__: Baris berukuran tetap standar yang berisi ikon dan teks untuk menu di dalam Drawer.
- __Form__: Wadah (container) untuk mengelompokkan dan mengelola sekumpulan widget input formulir.
- __SingleChildScrollView__: Membuat konten di dalam formulir dapat digulir, mencegah error overflow saat papan ketik (keyboard) HP muncul.
- __TextFormField__: Kotak masukan teks interaktif yang dilengkapi validasi input.
- __DropdownButtonFormField__: Menu dropdown pilihan kategori yang terintegrasi dengan sistem formulir.
- __ElevatedButton__: Tombol aksi utama berbentuk terangkat untuk mengirimkan data formulir.
- __AlertDialog__: Jendela sembul (popup dialog) interaktif untuk menampilkan pesan sukses dan ringkasan data yang diisi.
- __TextButton__: Tombol teks sederhana yang biasa digunakan untuk aksi penutup pada dialog (misalnya tombol "OK").

3. MaterialApp berfungsi sebagai pembungkus utama yang menginisialisasi pustaka desain Material Design dari Google. Karena hampir semua komponen visual di Flutter bergantung pada sistem desain Material (seperti warna tema, teks standar, dan transisi halaman). Dengan menaruhkan MaterialApp pada root widget, semua widget akan mengimplementasikan desain dari Google ini.

4. Stateless widget merupakan widget yang bersifat statis (immutable). Artinya, tampilannya tidak akan berubah secara dinamis berdasarkan interaksi pengguna atau data internal setelah dirender. Sedangkan, Stateful widget merupakan widget yang bersifat dinamis karena memiliki objek State terpisah. Widget ini dapat memperbarui tampilannya secara langsung (re-render) ketika ada perubahan data atau interaksi pengguna (misalnya saat mengetik di form, mengubah nilai dropdown, atau menambah item). Gunakan stateless widget untuk bagian-bagian yang bersifat statis (tidak ada perubahan/penambahan data) dan gunakan stateful widget jika terdapat perubahan state seperti halaman forms.

5. BuildContext merupakan sebuah objek yang merepresentasikan lokasi widget di dalam pohon widget (widget tree). BuildContext penting karena berfungsi sebagai "peta" bagi Flutter untuk mengetahui posisi relatif suatu widget terhadap induk-induknya. Tanpa konteks ini, widget tidak dapat mencari tema (Theme.of(context)), bernavigasi (Navigator.push(context, ...)), atau memunculkan snackbar/dialog, etc. Setiap metode build(BuildContext context) menerima parameter ini secara otomatis dari kerangka kerja Flutter, yang kemudian diteruskan ke widget anak atau fungsi pendukung ketika kita ingin memanggil fungsi-fungsi navigasi atau memanipulasi tampilan.

6. Memasukkan perubahan kode yang baru ke dalam Virtual Machine yang sedang berjalan tanpa kehilangan status aplikasi saat ini. Sedangkan, hot restart memulai ulang aplikasi dari awal secara penuh. Kita perlu menggunakan hot restart jika terdapat perubahan yang sangat besar seperti perubahan global variabel, perubahan struktur aset, etc.


#### Pernyataan Penggunaan AI

Saya menggunakan bantuan AI dalam pengerjaan Tugas 7 ini, lebih tepatnya saya menggunakan AI Gemini dalam pengerjaan Tutorial 8 untuk persiapan Tugas 7 ini.

Proses saya mengerjakan Tugas ini:

1. Dalam pengerjaan Tutorial 8, saya menggunakan AI dalam memahami specs laptop saya dalam percobaan emulator (Ini sebelum saya mengetahui bahwa emulator bisa di web, jadi saya mengira harus di IDE atau di handphone menggunakan Dev Mode)
[Link Chat](https://share.gemini.google/yOZrAWL2bwML)

2. Selain itu, saya lanjutkan mengikuti langkah-langkah pada Tutorial 8 seperti biasa.

3. Kemudian, saya lanjut mengerjakan Tugas 7, saya mengimplementasikan halaman-halaman dari section-section portfolio saya seperti Education, Experience, etc. dan saya siapkan placeholder untuk logika navigasi pada page tsb.

4. Kemudian, saya mengimpelemtasikan background color pada setiap button section pada menu.dart dan juga mengimplementasikan SnackBar button.

5. Kemudian, saya selesaikan pengerjaan Tugas 7 dengan mengisi README.md ini.



### Tugas 8

1. Navigator.push() menambahkan rute halaman baru ke atas navigation stack (tumpukan halaman), Navigator.pushReplacement() mengganti rute halaman saat ini dengan rute halaman baru di dalam stack, sedangkan Navigator.pop() menghapus halaman saat ini dari puncak tumpukan (stack), yang berfungsi untuk menutup halaman atau dialog saat ini dan kembali ke halaman sebelumnya. Saya menggunakan Navigator.push() dalam membuka form dari kartu aksi agar saat pengguna menekan tombol "Add Item" dari kartu menu utama, mereka dapat dengan mudah kembali ke halaman utama menggunakan tombol back. Sedangkan, opsi Home di dalam drawer menggunakan Navigator.pushReplacement() (atau Navigator.push yang disesuaikan) untuk membawa pengguna kembali ke MyHomePage().

2. Scaffold bertindak sebagai kerangka dasar visual Material Design yang menyediakan struktur standar untuk menyusun komponen utama seperti AppBar, body, dan drawer, AppBar menjaga konsistensi bagian atas setiap halaman dengan menampilkan judul, tombol kembali, atau ikon aksi secara seragam, sedangkan Drawer menyediakan menu navigasi samping yang konsisten di setiap halaman, memudahkan pengguna berpindah antar menu (Home, Projects, Educations, Experiences, Skills, dan Add Item) tanpa kehilangan arah. Saya menggunakan warna utama tema portofolio (seperti Theme.of(context).colorScheme.primary atau Colors.indigo) pada properti backgroundColor di AppBar baik pada MyHomePage maupun di ItemFormPage, agar semua tema warnanya tetap sama.

3. Tata letak formulir dirancang secara vertikal menggunakan Column di dalam wadah Padding dan Form agar setiap elemen input (seperti dropdown kategori, teks judul, dan deskripsi) tersusun rapi dari atas ke bawah dan mudah dibaca oleh pengguna. SizedBox berperan memberikan jarak spasi vertikal yang konsisten antar komponen input agar tampilan form tidak terlihat sesak atau bertumpuk. Selain itu, terdapat juga SingleChildScrollView yang memungkinkan seluruh isi form digulir ke atas dan ke bawah sehingga tidak terjadi error bottom overflow.

4. GlobalKey<'FormState>: Berfungsi sebagai pengenal unik (identifier) yang memegang kendali atas status formulir (FormState), memungkinkan kita mengakses dan memvalidasi seluruh elemen input di dalamnya secara kolektif. validator() merupakan fungsi pengujian yang disematkan pada setiap TextFormField untuk memeriksa apakah nilai yang dimasukkan pengguna memenuhi aturan tertentu (misalnya tidak boleh kosong). validate() merupakan metode yang dipanggil pada _formKey.currentState!.validate() untuk menjalankan seluruh fungsi validator() di dalam form secara serentak. Salah satu contoh input form yang ditolak adalah nilai string kosong ("") pada kolom Title atau Description akan ditolak oleh validasi, memunculkan pesan error di bawah kolom input, dan mencegah data dikirim.... Mengapa Jenis Input / Papan Ketik Saja Belum Cukup? Mengatur tipe papan ketik (seperti TextInputType.number atau emailAddress) hanya membantu user experience saat mengetik, namun tidak dapat mencegah pengguna mengirimkan data kosong (null / ""), data yang tidak lengkap, atau format yang tidak sesuai aturan bisnis aplikasi. Oleh karena itu, logika validasi secara pemrograman melalui validator() tetap mutlak diperlukan untuk menjamin integritas data.


#### Pernyataan Penggunaan AI

Saya menggunakan bantuan AI dalam pengerjaan Tugas 8 ini, lebih tepatnya, saya menggunakan AI Claude untuk membantu dalam pembenaran error (yang saya sudah mencoba benarkan dengan sendiri namun gagal mulu) dan untuk refactoring

Proses saya mengerjakan Tugas ini:

1. Saya memulai pengerjaan Tugas 8 ini dengan mengikuti langkah-langkah pada Tutorial 9.

2. Kemudian, saat saya mendapatkan error, saya mencoba untuk membenarkan error tersebut dengan troubleshooting pada terminal (mencari tahu alasan error melalui terminal). Namun, saat saya sudah troubleshooting selama ++30 menit, saya mulai bertanya-tanya ke Calude untuk meminta bantuan mencari root masalahnya.

4. Kemudian, saat saya perlu refactoring, saya juga meminta bantuan pada Claud untuk membuat plan refactor (apa saja yang perlu di-refactor), etc.
[LINK CHAT](https://claude.ai/share/000ea53c-95a2-48e1-b52b-c2793fc60072)

5. Kemudian, saya selesaikan pengerjaan Tugas 8 dengan mengisi README.md ini.

### Tugas 9

1. Dengan menggunakan @JsonSerializable(FieldRename: FieldRename.snake) dan @JsonKey(includeToJson: false), kita dapat mencegah adanya error sdalam penamaan, something like memberi type safety dan konversi nama field otomatis antara Dart dengan camelCase dan Json dengan snake_case. Jika kita hanya menggunakan Map<String, dynamic> mentah, kesalahan ketik pada key akan baru ketahuan saat runtime, dan widget harus mengurus detail serialisasi/deserialisasi secara manual. Contohnya peran @JsonSerializable(fieldRename: FieldRename.snake): Mengotomatiskan pemetaan properti Dart seperti projectUrl atau projectImageUrl ke kunci JSON project_url dan project_image_url dan peran @JsonKey(includeToJson: false): Memastikan field yang dikelola server (seperti id atau timestamp buatan server) tidak ikut dikirim pada payload POST saat membuat entri baru. Bug yang dicegah dalam situasi ini ada jika id ikut kekirim dalam toJson() saat POST, backend DRF bisa menolak permintaan karena validasi field id yang read-only atau salah format (misalnya UUID tidak valid).

2. Future diinisialisasi di initState() karena metode build() di Flutter dapat dipanggil berkali-kali (saat animasi, perubahan ukuran layar, rebuild widget induk, atau hot reload). Jika panggilan HTTP (apiClient.fetchItems()) dibuat langsung di dalam build(), setiap rebuild akan memicu request jaringan baru berulang kali—menyebabkan flickering status loading, pemborosan kuota/bandwidth, dan race condition antar respons. Menyimpannya ke field state di dalam initState() memastikan request hanya berjalan sekali saat widget pertama kali dipasang (dan dapat dipicu ulang secara terukur saat pull-to-refresh atau tombol Retry). Dan ApiClient sebaiknya melempar ApiException daripada mengembalikan null karena mengembalikan null mengaburkan makna—apakah data memang tidak ada, atau server mengembalikan 401 Unauthorized, 403 Forbidden, 404 Not Found, atau 500 Internal Server Error. Dengan ApiException (yang membawa status code dan pesan error), UI dapat menampilkan pesan spesifik serta menangani 401.

3. SessionAuthentication pada Django stateful di server dan ideal untuk browser web karena dapat menghapus data sesi di server dan cookie di browser, sedangkan TokenAuthentication pada DRF Flutter stateles per permintaan dan ideal untuk aplikasi mobile karena dapat menghapus record token pengguna di endpoint logout sehingga token langsung tidak valid. myportfolio-mobile menggunakan TokenAuthentication sementara SessionAuthentication tetap aktif di Django agar halaman web/admin Django atau klien berbasis sesi tetap berfungsi, sementara permintaan API tanpa token valid dari klien mobile/API tetap mendapat respons 401 Unauthorized alih-alih jatuh ke alur sesi web.

4. Peran build(very_good_workflows) adalah untuk menjalankan Continuous Integration (CI) standar proyek Flutter/Dart—menyiapkan lingkungan Flutter, mengambil dependensi, menjalankan build_runner (pada konfigurasi tutorial/proyek), memeriksa format kode (dart format), menjalankan analisis statis (flutter analyze), serta menjalankan pengujian unit/widget. Dan build_apk untuk membangun artefak APK rilis aplikasi Android (misalnya flutter build apk --release ... dengan --dart-define=API_BASE_URL=...) dan mengunggahnya sebagai workflow artifact (seperti app-release-apk) agar bisa diunduh dan diuji langsung. *.g.dart dimasukkan ke .gitignore untuk mencegah merge conflict yang berisik dan diff besar pada pull request setiap kali model berubah.


#### Pernyataan Penggunaan AI

Saya menggunakan bantuan AI dalam pengerjaan Tugas 9 ini, lebih tepatnya, saya menggunakan AI Claude untuk membantu dalam pembuatan setup instructions dan CI badge pada README.md

Proses saya mengerjakan Tugas ini:

1. Saya memulai pengerjaan Tugas 9 ini dengan mengikuti langkah-langkah pada Tutorial 10 dan mengimplementasikan langkah-langkah yang sama pada tutorial tersebut untuk item-item/section-section selain Project.

2. Kemudian, saat saya menyampai step dimana saya perlu menambah badge CI dan setup instructions, saya juga meminta bantuan pada Claud untuk membuat script README.md nya agar instruksi setupnya tetap rapih dan sistematis pada README.md
[LINK CHAT](https://claude.ai/share/8f5a3ff6-544e-4de0-98f8-641cc06aca46)

3. Kemudian, saya selesaikan pengerjaan Tugas 9 dengan mengisi README.md ini dengan pertanyaan refleksi.