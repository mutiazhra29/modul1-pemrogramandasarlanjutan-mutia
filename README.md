# Modul 1 — Fungsi pada Python

Kumpulan contoh program praktikum untuk belajar fungsi dasar pada Python. Contoh-contoh di folder ini memperlihatkan cara membuat dan memanggil fungsi, menggunakan parameter, mengembalikan nilai, menerima banyak argumen, mengolah input pengguna, serta memahami variabel lokal dan global.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh ini, diharapkan dapat:

- Menjelaskan kegunaan fungsi dan cara memanggilnya.
- Membedakan parameter dengan argumen.
- Menggunakan argumen posisi dan argumen bernama.
- Memahami perbedaan `print()` dan `return`.
- Menggunakan `*args` untuk menerima sejumlah argumen.
- Membaca input pengguna dan mengubah teks menjadi bilangan.
- Menggunakan list, perulangan, dan list comprehension sederhana.
- Membedakan variabel lokal dan global.

## Daftar program

| File | Materi |
|---|---|
| `NotFungsi.py` | Contoh salam berulang tanpa fungsi. |
| `Fuungsi_SalamPagi.py` | Membuat fungsi salam dengan satu parameter. |
| `FungsiPython.py` | Membuat dan memanggil fungsi tanpa parameter. |
| `Fungsi_2Parameter.py` | Fungsi dengan dua parameter posisi untuk menghitung luas persegi panjang. |
| `Fungsi_Keyword.py` | Memanggil fungsi dengan argumen bernama, sehingga urutan argumen dapat berbeda. |
| `FungsiReturn.py` | Mengembalikan hasil perhitungan menggunakan `return`. |
| `Fungsi_ArgFleksibel.py` | Menjumlahkan sejumlah argumen menggunakan `*args`. |
| `FungsiInput_ArgFleksibel.py` | Membaca beberapa bilangan dari satu baris input dan menjumlahkannya. |
| `FungsiInput2_ArgFleksibel.py` | Meminta jumlah bilangan, lalu membaca bilangan satu per satu. |
| `FungsiVar_GlobalLocal.py` | Membandingkan variabel global dengan variabel lokal bernama sama. |
| `FungsiVar_GlobalLocal2.py` | Membaca variabel global dari fungsi dan menunjukkan batas ruang lingkup variabel lokal. |

## Persiapan

Pastikan Python 3 sudah terpasang. Periksa instalasi melalui terminal:

```text
python --version
```

Jika perintah `python` tidak tersedia di Windows, coba:

```text
py --version
```

## Menjalankan program

Buka terminal pada folder ini dan jalankan file yang ingin dipelajari. Contoh:

```text
python Fungsi_ArgFleksibel.py
```

Di Windows, perintah berikut juga dapat digunakan:

```text
py Fungsi_ArgFleksibel.py
```

Program yang meminta input akan menunggu sampai bilangan dimasukkan. Pada `FungsiInput_ArgFleksibel.py`, masukkan bilangan dipisahkan spasi, misalnya `3 5 7`. Pada `FungsiInput2_ArgFleksibel.py`, masukkan jumlah bilangan terlebih dahulu, lalu isi setiap bilangan sesuai permintaan program.

## Konsep penting

### Fungsi, parameter, dan argumen

`def` digunakan untuk membuat fungsi. Nama di dalam tanda kurung pada definisi fungsi disebut **parameter**. Nilai yang diberikan saat fungsi dipanggil disebut **argumen**.

```python
def salam(nama):       # nama adalah parameter
    print("Halo", nama)

salam("Adi")           # "Adi" adalah argumen
```

Fungsi dapat dipakai kembali dengan argumen yang berbeda, sehingga kita tidak perlu menyalin blok kode yang sama.

### `print()` dan `return`

`print()` menampilkan informasi ke layar. `return` mengirimkan hasil dari fungsi agar dapat disimpan atau dipakai lagi oleh program.

### `*args`

Pada definisi fungsi, `*args` menampung argumen posisi dalam sebuah tuple. Pada pemanggilan seperti `jumlahkan(*bilangan)`, tanda `*` membongkar isi daftar menjadi argumen-argumen terpisah.

### Input, daftar, dan perulangan

`input()` menghasilkan teks. `int()` mengubah teks angka menjadi bilangan bulat, `split()` memecah teks berdasarkan spasi, dan `append()` menambahkan nilai ke daftar. `for` mengulang pekerjaan untuk setiap nilai atau nomor urut.

### Variabel lokal dan global

Variabel yang dibuat di luar fungsi dapat diakses dari berbagai bagian program dan disebut **global**. Variabel yang dibuat di dalam fungsi disebut **lokal** dan hanya berlaku di dalam fungsi tersebut.

## Catatan

- Contoh luas menghitung persegi panjang dengan rumus `panjang × lebar`.
- Input harus berupa bilangan bulat yang valid. Masukan kosong atau teks nonangka dapat menyebabkan error karena validasi input belum diterapkan.
- Nama file `Fuungsi_SalamPagi.py` memang menggunakan ejaan tersebut; gunakan nama file persis saat menjalankannya.
