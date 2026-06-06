# Flowchart Praktikum Python Pertemuan 9-13

# ([START]) dan ([END]) = Terminator
# [Proses] = Process
# [/Input atau Output/] = Input/Output
# {Kondisi} = Decision
# ((O)) = Connector

# -----------------
# Pertemuan 9
# -----------------

## Soal 1: Bubble Sort (Statis)

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nangka = 64, 34, 25, ...\nn = panjang angka]
    B --> C{Loop luar\ni valid dalam range n-1?}
    C -- Tidak --> H[/Cetak angka/]
    C -- Ya --> D{Loop dalam\nj valid dalam range 0 sampai n-i-1?}
    D -- Tidak --> G[i ditambah 1]
    G --> C
    D -- Ya --> E{angka index j\nlebih besar dari\nangka index j tambah 1?}
    E -- Tidak --> D
    E -- Ya --> F[Tukar elemen\nangka index j\ndengan angka index j tambah 1]
    F --> D
    H --> I([END])
```

---

## Soal 2: Interactive Bubble Sort

```mermaid
flowchart TD
    A([START]) --> B[/Input jumlah elemen n/]
    B --> C{Loop input data\ni lebih kecil dari n?}
    C -- Tidak --> F[Jalankan proses Bubble Sort\nNested loop sama seperti Soal 1]
    C -- Ya --> D[/Input nilai x/]
    D --> E[Append x ke list angka]
    E --> C
    F --> G[/Cetak angka/]
    G --> H([END])
```

---

## Soal 3: Method sort

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nbuah = mangga, apel, ...]
    B --> C[Jalankan buah.sort\nUrutan ascending secara in-place]
    C --> D[Jalankan buah.sort dengan reverse=True\nUrutan descending secara in-place]
    D --> E[/Cetak hasil akhir list/]
    E --> F([END])
```

---

## Soal 4: Method reverse

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nangka = 1, 2, 3, 4, 5]
    B --> C[Jalankan angka.reverse\nBalik urutan indeks secara fisik]
    C --> D[/Cetak angka\nOutput: 5, 4, 3, 2, 1/]
    D --> E([END])
```

---

## Soal 5: The Inner Life of List - Aliasing

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\na = 1, 2, 3\nb = a\nb menunjuk ke objek ID yang sama]
    B --> C[Modifikasi via variabel b\nb index 0 = 99]
    C --> D[/Cetak nilai a, b, id a, dan id b\nHasil ID terbukti identik/]
    D --> E([END])
```

---

## Soal 6 s.d 10: Operasi Slicing

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nmy_list = 10, 20, 30, 40, 50, 60, 70]
    B --> C[Evaluasi aturan batas slicing\n2 sampai 5 = indeks 2 sampai 4\n1 sampai -2 = indeks 1 sampai 7-2-1\n-5 sampai 4 = indeks 7-5 sampai 3\nsampai 3 = mulai dari 0 sampai 2\n3 sampai habis = mulai dari 3 sampai akhir]
    C --> D[/Cetak sub-list hasil potongan/]
    D --> E([END])
```

---

## Soal 11: Slice - Shallow Copy

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nmy_list = 10, 20, 30, 40, 50, 60, 70\nsalinan = my_list dengan slice penuh\nobjek baru terbentuk]
    B --> C[Modifikasi salinan\nsalinan index 0 = 999\nhanya mengubah elemen objek salinan]
    C --> D[/Cetak salinan yang berubah\ndan my_list yang tetap/]
    D --> E([END])
```

---

## Soal 12: Menghapus Slice

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nhapus_list = 10, 20, 30, 40, 50, 60]
    B --> C[Hapus dengan del hapus_list slice 1 sampai 4\nMemotong dan menghapus indeks 1, 2, 3]
    C --> D[/Cetak hapus_list\nOutput: 10, 50, 60/]
    D --> E([END])
```

---

## Soal 13 & 14: Menghapus Elemen vs Menghapus List

```mermaid
flowchart TD
    A([START]) --> B{Pilih metode hapus}
    B -- Metode clear --> C[Kosongkan isi objek\nvariabel tetap terdaftar]
    B -- Metode del --> D[Hancurkan total objek\ndan pointer dari memori]
    C --> E[/Cetak list kosong\nOutput: list kosong/]
    D --> F[/Memicu NameError\nkarena variabel tidak ada/]
    E --> G([END])
    F --> G
```

---

## Soal 15 & 16: Operator Keanggotaan in dan not in

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nwarna = merah, hijau, biru, ...]
    B --> C{Cek kondisi\noperator mana yang digunakan?}
    C -- Operator in --> D{Apakah elemen ada\ndalam list?}
    C -- Operator not in --> E{Apakah elemen tidak ada\ndalam list?}
    D -- Ya --> F[Hasil: True]
    D -- Tidak --> G[Hasil: False]
    E -- Ya --> H[Hasil: True]
    E -- Tidak --> I[Hasil: False]
    F --> J[/Cetak hasil boolean/]
    G --> J
    H --> J
    I --> J
    J --> K([END])
```

---

## Soal 17: Simple Program dari List - Statistik Dasar

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nnilai = 75, 90, 80, 65, 85]
    B --> C[Kalkulasi built-in\ntertinggi = max dari nilai\nterendah = min dari nilai\nrata-rata = sum dibagi len dari nilai]
    C --> D[/Cetak tertinggi, terendah, rata-rata/]
    D --> E([END])
```

---

## Soal 18: Simple Program dari List - Filtering Data

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\ndata = 1 sampai 10\nangka_genap = list kosong\nangka_ganjil = list kosong]
    B --> C{Ambil item x\ndari data}
    C -- Selesai --> H[/Cetak angka_genap\ndan angka_ganjil/]
    C -- Lanjut --> D{x modulo 2\nsamakan dengan 0?}
    D -- Ya --> E[angka_genap.append x]
    D -- Tidak --> F[angka_ganjil.append x]
    E --> C
    F --> C
    H --> I([END])
```

---

## Soal 19: Simple Program dari List - Nested List dan Lambda Sort

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nmahasiswa = Khalil 85, ...]
    B --> C[Urutkan data berdasarkan nilai\nmahasiswa.sort dengan key lambda x ambil x index 1]
    C --> D{Loop via enumerate mahasiswa\ndata habis?}
    D -- Ya --> F([END])
    D -- Tidak --> E[/Cetak nomor urut, nama, dan nilai/]
    E --> D
```

---

## Soal 20: Kuis 21 - List Comprehension

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nangka = list dari range 1 sampai 11]
    B --> C[Eksekusi list comprehension\nambil x dari angka jika x lebih besar dari 5\nfilter data secara implisit sekuensial]
    C --> D[/Cetak hasil filter\nOutput: 6, 7, 8, 9, 10/]
    D --> E([END])
```

---

## Soal 21: Kuis 22 - Inversi Slicing

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nkata = apel, mangga, jeruk, ...]
    B --> C[Slicing dari belakang ke depan\nkata_balik = kata dengan step -1\nmembaca seluruh list dengan langkah mundur]
    C --> D[/Cetak kata_balik/]
    D --> E([END])
```

# -----------------
# Pertemuan 10
# -----------------

## Soal 1: List Comprehensions

```mermaid
flowchart TD
    A([START]) --> B[Evaluasi 3 list comprehension\n1. Kuadrat: hitung x pangkat 2 untuk x dari 1 sampai 5\n2. Genap: ambil x jika x modulo 2 sama dengan 0\n3. Upper: ubah string ke huruf kapital]
    B --> C[/Cetak hasil squares, even, upper/]
    C --> D([END])
```

---

## Soal 2: Array 2 Dimensi - Matriks dan Transpose

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi matriks 3x3]
    B --> C[/Cetak matriks baris demi baris\nCetak elemen spesifik indeks 1 indeks 2 hasilnya 6/]
    C --> D[Proses transpose tukar sumbu\nSusun list baru dari matriks index j index i\ndengan i sebagai loop luar dan j sebagai loop dalam]
    D --> E[/Cetak matriks hasil transpose/]
    E --> F([END])
```

---

## Soal 3: List Multidimensi - Hierarki Data dan Flattening

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi list sekolah sebagai jagged list]
    B --> C[/Cetak sekat Kelas A, B, C\nCetak langsung sekolah index 1 index 1 index 1\nOutput: Decul/]
    C --> D[Proses flattening\nLoop semua kelas lalu loop semua siswa\nEkstrak nama siswa ke satu list linear]
    D --> E[/Cetak kumpulan nama semua siswa/]
    E --> F([END])
```

---

## Soal 4: Fungsi Berparameter - Kalkulasi Modular

```mermaid
flowchart TD
    A([START]) --> B[Definisikan 3 fungsi utama\nsorting_data dengan parameter data dan ascending\nfilter_list dengan parameter data dan batas\nstatistik dengan parameter data]
    B --> C[Inisialisasi variabel nilai]
    C --> D[Panggil fungsi sorting dan filter\nmenggunakan pure function sorted]
    D --> E[Panggil fungsi statistik\nhitung min, max, dan sum dibagi len]
    E --> F[/Cetak rangkuman data dan statistika/]
    F --> G([END])
```

---

## Soal 5: Kuis 1 - Evaluasi sorted vs .sort

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi list mahasiswa]
    B --> C[/Panggil sorted\nCetak list baru ascending dan descending\nList asli tidak berubah/]
    C --> D[Jalankan mahasiswa.sort\nObjek memori asli berubah]
    D --> E[/Cetak variabel mahasiswa langsung/]
    E --> F([END])
```

---

## Soal 6: Kuis 2 - Custom Sorting via Lambda Key

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi data_siswa sebagai list of dicts]
    B --> C{Pilih kriteria sort}
    C -- Berdasarkan nilai --> D[Lambda\nambil x index nilai]
    C -- Berdasarkan nama --> E[Lambda\nambil x index nama]
    C -- Berdasarkan panjang nama --> F[Lambda\nhitung len dari x index nama]
    D --> G[Eksekusi sorted sesuai kriteria]
    E --> G
    F --> G
    G --> H[/Cetak hasil iterasi terurut/]
    H --> I([END])
```

---

## Soal 7: Kuis 3 - Siklus Hidup Modifikasi List

```mermaid
flowchart TD
    A([START]) --> B[1. Inisialisasi awal list buah]
    B --> C[2. append durian\ntambah ke ujung list]
    C --> D[3. insert indeks 2 dengan semangka\nsisip di posisi indeks 2]
    D --> E[4. remove jeruk\nhapus elemen via nilai]
    E --> F[5. pop\npotong elemen dari ujung]
    F --> G[6. index mangga\ncari posisi elemen]
    G --> H[7. sort dan reverse\npenataan urutan]
    H --> I[/Cetak kondisi list di tiap tahap/]
    I --> J([END])
```

---

## Soal 8: Slice 4 - Pemotongan Kompleks dan Loncatan

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi\nangka = 10, 20, ... sampai 100]
    B --> C[Evaluasi aturan slicing\n2 sampai 5 = ambil indeks 2 sampai 4\nloncat 2 = langkah loncat 2 elemen ganjil\nmulai indeks 1 loncat 2 = indeks 1 lalu loncat 2\nstep -1 = membalik total dari belakang\n-5 sampai -2 = indeks negatif dari belakang]
    C --> D[Modifikasi slice\nganti angka index 0 sampai 3 dengan 1, 2, 3\nmengganti 3 elemen awal sekaligus]
    D --> E[/Cetak semua hasil potong dan mutasi/]
    E --> F([END])
```

# -----------------
# Pertemuan 11
# -----------------

## Soal 1, 2, 4 & 5: Mekanisme Void Return dan Implicit None

```mermaid
flowchart TD
    A([START]) --> B[Panggil fungsi]
    B --> C{Ada kondisi if?}
    C -- Ya --> D{Kondisi aktif?}
    C -- Tidak atau False --> E[Eksekusi baris\nprint konvensional]
    D -- Ya --> F[Cetak status]
    D -- Tidak --> G{Ada return eksplisit?}
    E --> G
    F --> H[return eksplisit]
    G -- Tidak atau absen --> I[return None\nsecara implisit]
    G -- Ya --> H
    H --> J[Tangkap nilai pemanggil\nJika tidak ditangkap\ndata dibuang di memori]
    I --> J
    J --> K[/Cetak hasil\nOutput: nilai atau None dengan tipe NoneType/]
    K --> L([END])
```

---

## Soal 3, 9, 10 & 11: Ekspresi Skalar dan Akumulator

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi argumen atau list]
    B --> C[Masuk ke scope fungsi]
    C --> D{Cek validasi list\napakah kosong atau nol?}
    D -- Kosong atau 0 --> E[return 0 atau False]
    D -- Aman --> F[Loop traversal atau operasi math\ntotal = sum dari data\nluas = panjang kali lebar]
    F --> G[return hasil kalkulasi]
    E --> H[/Tangkap dan cetak output\nVariabel global menerima data bersih/]
    G --> H
    H --> I([END])
```

---

## Soal 6, 7, 8, 12 & 13: List sebagai Input dan Output - Pipa Koleksi

```mermaid
flowchart TD
    A([START]) --> B[Passing list sebagai argumen]
    B --> C[Inisialisasi list kosong baru\nhasil = list kosong]
    C --> D{Ambil item dari list?}
    D -- Selesai --> H[return hasil\npassing alamat memori list baru]
    D -- Ya --> E{Sesuai kondisi?\ncontoh: modulo 2 sama dengan 0}
    E -- Ya --> F[hasil.append elemen yang dimodifikasi]
    E -- Tidak --> D
    F --> D
    H --> I[/Cetak list terfilter/]
    I --> J([END])
```

---

## Soal 14: Kuis 28 - Pola Pencarian Short-Circuit

```mermaid
flowchart TD
    A([START]) --> B[Terima list dan target angka]
    B --> C{Loop i dari 0\nsampai len data dikurangi 1\nselesai loop?}
    C -- Ya tidak ditemukan --> G[return False]
    C -- Tidak --> D{data index i\nsamakan dengan target?}
    D -- Tidak --> C
    D -- Ya --> E[return True\nfungsi berhenti seketika]
    E --> F([TERMINATE])
    G --> H([TERMINATE])
```

# -----------------
# Pertemuan 12
# -----------------

## Soal 1, 2, 3 & 4: Arsitektur Namespace dan Pengaruh Keyword global

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi scope global\ncontoh: angka = 50, saldo = 1000]
    B --> C[Panggil fungsi terkait]
    C --> D{Ada deklarasi\nkeyword global?}
    D -- Ya --> E[Ikat pointer ke\nmemori global]
    D -- Tidak --> F{Jenis operasi\ndi dalam fungsi?}
    F -- Baca saja --> G[Gunakan aturan LEGB\ncari ke luar objek]
    F -- Penugasan atau sama-dengan --> H[Buat variabel lokal baru\nshadowing]
    E --> I[Modifikasi atau eksekusi nilai]
    G --> I
    H --> I
    I --> J[/Cetak output\ncek efek perubahan di luar fungsi/]
    J --> K([END])
```

---

## Soal 5, 6, 7 & 8: Konfigurasi Parameter - Multi-parameter dan Default Value

```mermaid
flowchart TD
    A([START]) --> B{Apakah argumen\ndiisi oleh caller?}
    B -- Ya --> C[Gunakan nilai eksplisit\ndari caller]
    B -- Tidak --> D[Gunakan nilai default\ncontoh: alas = 10, tinggi = 5]
    C --> E[Hitung rumus internal lokal\nkalkulasi IMT atau segitiga]
    D --> E
    E --> F{Apakah fungsi\nmenggunakan return?}
    F -- Ya --> G[Kirim objek ke global scope\ndapat disimpan ke variabel]
    F -- Tidak atau print --> H[Cetak langsung ke konsol\ndan kembalikan None]
    G --> I([END])
    H --> I
```

---

## Soal 9 & 10: State Traversal Konvensional - Metode Iteratif

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi akumulator sementara\nhasil = 1 atau a dan b = 0 dan 1]
    B --> C{Selesai loop\nrange n?}
    C -- Ya --> E[/Return atau print hasil/]
    C -- Tidak --> D[Update nilai sekuensial\nhasil kali-sama-dengan i\natau a dan b = b dan a tambah b]
    D --> C
    E --> F([END])
```

---

## Soal 11 & 12: Struktur Kontrol Self-Invocation - Metode Rekursif

```mermaid
flowchart TD
    A([START]) --> B[Terima parameter input n]
    B --> C{Apakah memenuhi\nbase case?}
    C -- Ya --> D[return 1 atau n\nhentikan turunan stack]
    C -- Tidak --> E[Jalankan cabang rekursif\nn kali rekursif n dikurangi 1\natau rekursif n-1 tambah rekursif n-2\npush frame baru ke call stack]
    E --> F[Tunda operasi\ntunggu hasil dari bawah stack]
    F --> C
    D --> G[Selesaikan seluruh hitungan\nsecara runut balik\npop semua stack frame terbuka]
    G --> H[/Return hasil/]
    H --> I([END])
```

# -----------------
# Pertemuan 13
# -----------------

## Soal 1 s.d 5: Mekanisme Immutable Tuple dan Unpacking

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi tuple\nkendaraan = Motor, Mobil, ...]
    B --> C{Ingin mutasi data?}
    C -- Tidak --> D[Operasi read-only\nCetak via indeks dan len\nGabungan dan replikasi\nUnpacking nama, kelas, jurusan]
    C -- Ya --> E[Konversi ke list\nlist_kendaraan = list dari kendaraan]
    E --> F[Modifikasi nilai pada indeks list]
    F --> G[Kembalikan ke tuple\nkendaraan = tuple dari list_kendaraan]
    G --> H[/Cetak output/]
    D --> H
    H --> I([END])
```

---

## Soal 6 s.d 13: Manajemen Asosiatif Dictionary - Key-Value Hashing

```mermaid
flowchart TD
    A([START]) --> B[Inisialisasi mhs_dict sebagai dict kosong]
    B --> C{Pilih operasi dictionary}
    C -- Akses data --> D[Akses langsung via mhs_dict index key\natau via mhs_dict.get dengan key]
    C -- View object --> E[Ekstrak struktural\nvia .keys, .values, atau .items]
    C -- Update atau tambah --> F[Gunakan mhs_dict.update\natau penugasan langsung index key = value]
    C -- Deletion --> G[Hapus elemen terakhir secara LIFO\nvia .popitem]
    C -- Modifikasi --> H[Overwrite langsung nilai memori\nvia mhs_dict index nama = nilai baru]
    D --> I[/Cetak output/]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J([END])
```

---

## Soal 14 & 15: Arsitektur Intersepsi Kesalahan - Exception Pipeline

```mermaid
flowchart TD
    A([START]) --> B[Masuk ke blok try]
    B --> C[Eksekusi baris kalkulasi\nkonversi int dari data\npembagian 10 dibagi angka]
    C --> D{Apakah terjadi error?}
    D -- Tidak aman --> E[/Cetak hasil sukses/]
    D -- Ya --> F{Jenis error yang cocok?}
    F -- ValueError --> G[Cetak pesan\ninput harus angka bulat]
    F -- ZeroDivisionError --> H[Cetak pesan\ntidak boleh memasukkan angka 0]
    E --> I[/Cetak: Program Selesai/]
    G --> I
    H --> I
    I --> J([END])
```
