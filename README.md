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
