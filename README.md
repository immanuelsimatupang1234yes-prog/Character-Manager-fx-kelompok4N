# Character-Manager-fx-kelompok4N
# Character Manager FX v0.7 — Kelompok Character-Manager-fx-kelompok4N

Migrasi Character Manager dari Swing (v0.6) ke JavaFX + FXML (v0.7).
Mata Kuliah Java Visual (SIH-6406) · UNPRI Prodi Sistem Informasi.

## Anggota dan Peran
| Nama | NIM | Peran | Username GitHub | Branch |
|------|-----|-------|-----------------|--------|
| Marshall Aria Bima Ginting | 253303621253 | Model Manager      | marshallginting | feature/model |
| Yusup Aritonang | 253303621294 | View Manager       | yusupsimaremare | feature/view |
| Imanuel Christ P Simatupang | 253303621276 | Controller Manager | immanuelsimatupang1234yes-prog | feature/controller |

## Teknologi
Java 17 · JavaFX 21 · Maven · Scene Builder · VS Code

## Cara Menjalankan
    git clone https://github.com/immanuelsimatupang1234yes-prog/Character-Manager-fx-kelompok4N    cd Character-Manager-fx-kelompok4N
    mvn javafx:run

## Struktur Project
```text
   character-manager-fx-kelompok-8/
├── Screenshot/
│   ├── 01-kosong.png
│   ├── 02-data.png
│   ├── 03-error.png
│   └── 04-scene-builder.png
├── src/
│   ├── main/
│   │   ├── java/com/unpri/charactermanager/
│   │   │   ├── model/
│   │   │   │   ├── Character.java
│   │   │   │   ├── CharacterManager.java
│   │   │   │   └── CharacterType.java
│   │   │   ├── view/
│   │   │   │   └── CharacterController.java
│   │   │   └── CharacterManagerApp.java
│   │   └── resources/com/unpri/charactermanager/view/
│   │       └── CharacterView.fxml
│   └── test/
│       └── java/com/unpri/charactermanager/
│           └── ModelCheck.java
├── target/
├── .gitignore
├── CONTRACT.md
├── pom.xml
└── README.md
```

## Alur MVC (tombol Simpan)
View (klik Simpan) -> Controller.handleSave() -> Model.addCharacter()
-> Controller.refreshList() -> View (kartu dan bar status diperbarui)

## Screenshot
![Aplikasi kosong](Screenshot/01-kosong.png)
![Aplikasi berisi data](Screenshot/02-data.png)
![Pesan error validasi](Screenshot/03-error.png)
![Scene Builder](Screenshot/04-scene-builder.png)

## Bukti Model Bersih
Perintah: grep -rn "javafx\|javax.swing" src/main/java/com/unpri/charactermanager/model
Hasil: (kosong)

## Tabel Uji
| No | Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap |
|----|-------|------------------|-------------|------------------------|
| 1  | Nama kosong (`"   "`) | Pesan `"Nama wajib diisi"` dan border `nameField` merah | Sesuai harapan | Controller |
| 2  | Nama < 3 karakter (`"Al"`) | Pesan `"Nama harus 3-20 karakter"` | Sesuai harapan | Controller |
| 3  | Nama mengandung angka/simbol (`"Arjuna123"`) | Pesan `"Nama hanya huruf dan spasi"` | Sesuai harapan | Controller |
| 4  | Nama duplikat beda kapital (`"arjuna"`) | Pesan `"Nama sudah dipakai"` | Sesuai harapan | Controller & Model |
| 5  | Level bukan angka (`"abc"`) | Pesan `"Level harus berupa angka"` dan border `levelSpinner` merah | Sesuai harapan | Controller |
| 6  | Level 0 (di luar rentang 1–99) | Pesan `"Level harus 1-99"` | Sesuai harapan | Model |
| 7  | Role `MAGE` dengan Level 65 (> 60) | Pesan `"Level MAGE maksimal 60"` | Sesuai harapan | Model |
| 8  | Input valid (`"Gatotkaca"`, `WARRIOR`, Level `10`) | Tersimpan, kartu muncul (`HP:200 \| ATK:60`), pesan hijau `"Tersimpan: Gatotkaca"` | Sesuai harapan | Controller & Model |
| 9  | Klik tombol **Reset** setelah mengisi form / muncul error | Form kembali kosong (`WARRIOR`, Lv.1) dan pesan error hilang tanpa menambah data | Sesuai harapan | Controller |
| 10 | Centang checkbox **Tampilkan hanya MAGE** | Daftar kartu hanya menampilkan role `MAGE`, total & rata-rata level tetap menghitung semua karakter | Sesuai harapan | Controller |


## Kolaborasi Git
- Merge strategy: Merge commit
- Pull Request yang sudah merged:
  - [PR #1 feat(model): salin class Character, CharacterType, dan CharacterManager dari v0.6] https://github.com/immanuelsimatupang1234yes-prog/Character-Manager-fx-kelompok4N/pull/2
  - [PR #2 feat(view): perancangan antarmuka CharacterView.fxml dengan Scene Builder] https://github.com/immanuelsimatupang1234yes-prog/Character-Manager-fx-kelompok4N/pull/3
  - [PR #3 feat(controller): implementasi CharacterController, CharacterManagerApp, dan pom.xml]https://github.com/immanuelsimatupang1234yes-prog/Character-Manager-fx-kelompok4N/pull/4

## Pembagian Kerja (jika kelompok 2 orang, tulis perangkapan peran)
Kelompok 8 beranggotakan 3 orang sehingga tidak ada perangkapan peran. Setiap anggota mengerjakan bagiannya secara terpisah sesuai arsitektur MVC:
- *Marshall Aria Bima Ginting (Model Manager — feature/model):* Menyalin dan menjaga keutuhan logika inti pada Character.java, CharacterType.java, dan CharacterManager.java dari versi v0.6 tanpa ketergantungan GUI.
- *Yusup Aritonang (View Manager — feature/view):* Merancang antarmuka CharacterView.fxml menggunakan Scene Builder sesuai CONTRACT.md serta mendokumentasikan screenshot aplikasi.
- *Imanuel Christ P Simatupang (Controller Manager — feature/controller):* Mengonfigurasi pom.xml, membuat kelas utama CharacterManagerApp.java, serta mengimplementasikan validasi input dan penghubung event pada CharacterController.java.

## Analisis Individu (Google Docs, Bagian E di AP22)
- Marshall Aria Bima Ginting: https://docs.google.com/document/d/1oFK2sTsuu2n5G-11cFD_JRB72io9ND5tBhXRxE0qarc/edit?usp=sharing 
- Yusup Aritonang: https://docs.google.com/document/d/1frV1DsVnwGwK1olhAqvd5FIlmhlBxg0h/edit?usp=drive_link&ouid=117130834806065707688&rtpof=true&sd=true
- Imanuel Christ P Simatupang: https://docs.google.com/document/d/15gIisWJWzdDbZNsznfcuQ_wtGujnaNoSF9ypGeJ3KQs/edit?usp=sharing