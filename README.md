# Inventaris Barang — Jetpack Compose Android App - Inventaris Barang (Tambah, Edit. Hapus)

Aplikasi manajemen inventaris barang sederhana menggunakan **Jetpack Compose**, **Navigation Compose**, dan **SharedPreferences** untuk penyimpanan lokal.

**Tampilan Sebelum di tambahkan dan di isi**   &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;  &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;   &nbsp;&nbsp;&nbsp;    **Tampilan Sesudah menambahkan barang dan di simpan** <br> <br>
<img  height="340" alt="Screenshot_20260726_085646" src="https://github.com/user-attachments/assets/c7876a6e-21ed-47e0-bcdb-2e7539bda7f7" />&nbsp; &nbsp;&nbsp;&nbsp;
<img  height="340" alt="Screenshot_20260726_085656" src="https://github.com/user-attachments/assets/7b3ca7ec-9167-40fd-b103-41995ebfb92a" />  &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;  &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
<img height="340" alt="Screenshot_20260726_090923" src="https://github.com/user-attachments/assets/524d45c7-96db-41ff-802e-18f941ad1f48" />&nbsp; &nbsp;&nbsp;&nbsp;
<img height="340" alt="Screenshot_20260726_090913" src="https://github.com/user-attachments/assets/31eb0448-afe0-4699-bfb9-7ffdcd1473a6" />

**Tampilan Detail Barang** &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;
 **Tampilan Form Edit** &nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; **Tampilan Ketika di klik button hapus** <br> <br>
<img  height="340" alt="Screenshot_20260726_090928" src="https://github.com/user-attachments/assets/1acea342-ecb3-4bf9-9ecc-e7f2d5319094" /> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img  height="340" alt="Screenshot_20260726_090949" src="https://github.com/user-attachments/assets/287d8465-5f60-4612-b677-a4f76e989b28" />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img height="340" alt="Screenshot_20260726_091151" src="https://github.com/user-attachments/assets/0699ae17-b07d-49dc-becf-333b44f81179" />

---

## Fitur Utama

| Fitur | Keterangan |
|-------|------------|
| Daftar Barang | LazyColumn dengan card, search, badge stok |
| Detail Barang | Info lengkap, gambar besar, tombol Edit & Hapus |
| Tambah/Edit Barang | Form input lengkap, upload gambar dari galeri |
| Penyimpanan Lokal | SharedPreferences + Gson (JSON serialization) |
| Gambar Persisten | URI + takePersistableUriPermission |
| Notifikasi | Snackbar untuk feedback aksi (tambah/edit/hapus) |
| Tema | Material3 + Dynamic Color (Android 12+) |

---

## Cara Membuka Project

1. Buka **Android Studio** (Hedgehog / Koala ke atas)
2. Pilih **File → Open**
3. Arahkan ke folder `InventarisBarang/`
4. Tunggu Gradle sync selesai
5. Klik **Run ▶** untuk menjalankan di emulator atau device

---

## Struktur Folder

```
InventarisBarang/
├── app/src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/example/inventarisbarang/
│   │   ├── MainActivity.kt                    ← Entry point
│   │   ├── model/
│   │   │   └── Barang.kt                      ← Data class
│   │   ├── data/
│   │   │   └── BarangRepository.kt            ← CRUD SharedPreferences
│   │   ├── navigation/
│   │   │   └── AppNavigation.kt               ← Route definitions
│   │   ├── screen/
│   │   │   ├── DaftarBarangScreen.kt           ← Screen 1: List
│   │   │   ├── DetailBarangScreen.kt           ← Screen 2: Detail
│   │   │   └── TambahBarangScreen.kt           ← Screen 3: Form
│   │   └── ui/theme/
│   │       └── Theme.kt                       ← Material3 theme
│   └── res/
│       ├── drawable/                           ← Launcher icon vectors
│       └── values/                             ← Themes, strings, colors
├── build.gradle.kts                            ← Project-level
├── settings.gradle.kts
├── gradle.properties
└── gradle/wrapper/
    └── gradle-wrapper.properties
```

---

## Dependencies

| Library | Versi | Kegunaan |
|---------|-------|----------|
| Compose BOM | 2024.12.01 | Konsistensi versi semua Compose libs |
| Navigation Compose | 2.8.5 | Navigasi antar screen |
| Coil Compose | 2.7.0 | Load gambar dari URI secara asinkron |
| Gson | 2.11.0 | Serialisasi/deserialisasi JSON |
| Material3 | (via BOM) | UI components + theming |

---

## Teknologi & Konsep

- **Kotlin 2.1** + Compose Compiler Plugin
- **Jetpack Compose** (deklaratif UI)
- **Navigation Compose** (NavHost, NavController, NavArgument)
- **SharedPreferences** + Gson untuk penyimpanan lokal
- **ActivityResultContracts.GetContent** untuk image picker
- **takePersistableUriPermission** untuk akses gambar permanen
- **Material3 Dynamic Color** (Android 12+)
- **Snackbar** sebagai notifikasi aksi
- **AlertDialog** untuk konfirmasi hapus
