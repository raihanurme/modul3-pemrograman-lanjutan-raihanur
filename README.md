# Modul 3: Bekerja dengan File di Python

Folder ini berisi contoh dan latihan untuk belajar membaca, menulis, menambahkan
isi, mengganti nama, dan menghapus file menggunakan Python.

## Apa yang dipelajari?

Program Python biasanya mengolah data selama program berjalan. Dengan operasi
file, program juga dapat menyimpan data ke file atau membaca kembali data yang
pernah disimpan.

Contoh-contoh dalam modul ini membahas:

- Membuka dan membaca file teks.
- Membaca seluruh isi file atau membacanya baris demi baris.
- Menulis isi ke file dan menambahkan isi baru.
- Mengganti nama dan menghapus file.
- Menggunakan `with` agar file ditutup kembali setelah selesai digunakan.

## Daftar contoh

| File | Materi |
| --- | --- |
| `BacaFile.py`, `BacaFile2.py` | Membaca isi `Latihan1.txt`. |
| `BacaFile3.py` | Membaca file baris demi baris. |
| `LoopFile.py` | Membandingkan membaca seluruh file dan membaca per baris. |
| `TulisFile.py` | Menulis teks ke `data_baru.txt`. |
| `AppendFile.py` | Menambahkan teks ke akhir `data_baru.txt`. |
| `BacaTulisFile.py` | Menulis ke `data.txt`, lalu membaca isinya. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt`. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut ada. |
| `Latihan.py` | Contoh alur menulis, membaca, mengganti nama, dan menghapus file. |
| `Tugas.py` | Latihan lanjutan tentang operasi file. |

File `.txt` di folder ini merupakan file contoh yang dipakai oleh beberapa
program.

## Menjalankan program

Pastikan Python sudah terpasang, lalu buka terminal di folder ini. Jalankan
satu program dengan perintah:

```text
python BacaFile.py
```

Di Windows, jika perintah `python` tidak dikenali, coba:

```text
py BacaFile.py
```

Ganti `BacaFile.py` dengan nama program yang ingin dicoba. Program-program ini
bisa dijalankan satu per satu dan tidak memerlukan paket tambahan.

## Arti mode file yang sering dipakai

```python
with open("catatan.txt", "r", encoding="utf-8") as file:
    isi = file.read()
```

- `"r"` berarti membaca file. File harus sudah ada.
- `"w"` berarti menulis. Jika file sudah ada, isinya akan diganti; jika belum
  ada, file baru dibuat.
- `"a"` berarti menambahkan isi di bagian akhir file. Jika belum ada, file baru
  dibuat.
- `encoding="utf-8"` membantu Python membaca dan menulis teks dengan benar.
- `with` akan menutup file secara otomatis setelah blok kode selesai.

`file.read()` membaca seluruh isi file. Untuk memproses satu baris pada satu
waktu, gunakan perulangan seperti `for baris in file:`.

## Perhatian sebelum menjalankan

Beberapa contoh benar-benar mengubah file:

- `TulisFile.py` menimpa isi `data_baru.txt`.
- `AppendFile.py` menambahkan teks ke `data_baru.txt`; menjalankannya berkali-kali
  akan menambahkan teks berkali-kali.
- `RenameFile.py` mengganti nama file latihan.
- `HapusFile.py` menghapus `data_baru.txt`.
- `Latihan.py` membuat, mengganti nama, lalu menghapus file hasilnya.

Jalankan program tersebut hanya jika Anda siap dengan perubahan itu. Gunakan
file latihan, bukan file penting. Untuk mengulang latihan rename, pastikan
`Latihan1.txt` tersedia kembali. Untuk latihan hapus, `data_baru.txt` dapat
dibuat kembali dengan menjalankan `TulisFile.py`.

## Cara belajar

1. Mulai dari `BacaFile.py` untuk melihat cara membaca teks.
2. Buka kode dan cocokkan nama file dengan file `.txt` yang digunakan.
3. Coba `TulisFile.py` dan periksa perubahan pada `data_baru.txt`.
4. Bandingkan mode `"w"` dengan `"a"` menggunakan file latihan.
5. Coba operasi rename dan hapus setelah memahami file mana yang akan berubah.
