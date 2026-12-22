[English](README.md) | **Bahasa Indonesia**

# SynthV2Indonesian
Berkreasi dengan vokal bahasa Indonesia jadi lebih mudah.

## Pengantar
SynthV2Indonesian menambahkan dukungan pelafalan bahasa Indonesia dan terjemahan antarmuka bahasa Indonesia untuk Synthesizer V Studio 2 Pro.

Sebelumnya, membuat vokal bahasa Indonesia memerlukan pemecahan not dan pencampuran pengaturan bahasa antar-not untuk mendapatkan bunyi yang sesuai. Sejak [Synthesizer V Studio 2 Pro 2.3.0](https://dreamtonics.com/synthesizer-v-studio-2-pro-2-3-0-update-and-improvements/), editor mendukung X-SAMPA lintas bahasa secara langsung. Kamus ini memakai sistem tersebut untuk menentukan pelafalan bahasa Indonesia tanpa perlu lagi mencampur pengaturan bahasa.

Dukungan ini dibuat oleh komunitas, bukan mode bahasa Indonesia atau basis data suara resmi yang baru. Kamus ditempatkan di folder bahasa Spanyol, tetapi pelafalannya memakai X-SAMPA.

Repositori ini berisi:
- **`SynthV2Indonesian.json`**: Kamus pelafalan bahasa Indonesia dengan 33.534 entri.
- **`SynthV2Indonesian-syllables.json`**: Kamus suku kata dengan 58.580 entri, mencakup semua suku kata bahasa Indonesia yang mungkin.
- **`id-id.txt`**: Terjemahan antarmuka bahasa Indonesia.

`SynthV2Indonesian.json` dibuat ulang dari awal. Entrinya divalidasi silang memakai teks dan lirik lagu bahasa Indonesia yang nyata, bukan hanya disusun dari daftar kata, dan berkasnya berupa JSON biasa tanpa struktur khusus editor, sehingga data yang sama juga bisa dipakai untuk tugas linguistik komputasional lain.

Synthesizer V memiliki masalah yang diketahui dan masih berlangsung hingga kini: pemecahan suku kata melalui kamus kustom tidak bekerja sebagaimana mestinya. `SynthV2Indonesian-syllables.json` dibuat karena itu: setiap suku kata bahasa Indonesia punya entrinya sendiri, sehingga kata yang dinyanyikan pada beberapa not bisa dicocokkan suku kata demi suku kata tanpa bergantung pada pemecah otomatis editor.

Repositori ini akan terus hidup dan berkembang mengikuti pembaruan Synthesizer V, dengan perbaikan kamus, perubahan terjemahan, dan penyesuaian kompatibilitas.

## Mulai Cepat / Penggunaan

### Persyaratan
Gunakan **Synthesizer V Studio 2 Pro 2.3.0 atau yang lebih baru**. Menurut Dreamtonics, banyak fitur 2.3.0 memerlukan **suara versi 205**. Perbarui suara yang didukung melalui Product Manager dan periksa ketersediaan pembaruan dari penyedia suara Anda.

> **Catatan:** Windows dan macOS menyembunyikan sebagian folder di bawah ini. Cara menampilkannya:
> - **Windows:** di File Explorer, aktifkan **View > Show > Hidden items** (Item tersembunyi). Untuk Windows 10: **View > Hidden items**.
> - **macOS:** di Finder, tekan **Command+Shift+.** (titik).
>
> Hati-hati, jangan menghapus atau mengubah berkas lain di sana.

### Memasang kamus
1. Unduh [`SynthV2Indonesian.json`](SynthV2Indonesian.json) dan [`SynthV2Indonesian-syllables.json`](SynthV2Indonesian-syllables.json).
2. Tutup Synthesizer V Studio 2, lalu salin kedua berkas ke folder kamus bahasa Spanyol berikut. Buat folder tersebut jika belum ada.

**Windows**
```text
C:\Users\<username>\AppData\Roaming\Dreamtonics\Synthesizer V Studio 2\dicts\spanish
```

**macOS**
```text
/Users/<username>/Library/Application Support/Dreamtonics/Synthesizer V Studio 2/dicts/spanish
```

Ganti `<username>` dengan nama akun Anda.

3. Buka kembali Synthesizer V Studio 2. Atur bahasa not yang akan digunakan ke **Spanish** (bahasa Spanyol), lalu pilih kamus bahasa Indonesia yang sudah dipasang pada panel Dictionary. Kedua berkas muncul di sana sebagai kamus yang terpisah, jadi pilih yang sesuai dengan kebutuhan Anda.
4. Masukkan lirik bahasa Indonesia. Periksa fonem yang dihasilkan dan dengarkan hasilnya. Sesuaikan entri kamus atau fonem not jika perlu.

Setiap entri memuat `"phoneset": "xsampa"`, jadi begitu lirik cocok dengan sebuah entri, editor membaca entri tersebut sebagai X-SAMPA dengan sendirinya. Tidak ada opsi lain yang perlu diaktifkan agar kamus bekerja.

Kamus ini berisi pasangan kata dan pelafalannya, bukan mesin konversi ejaan ke bunyi bahasa Indonesia yang lengkap. Untuk kata yang belum tercakup, tambahkan entri pada panel Dictionary atau masukkan fonem X-SAMPA secara manual. Pemisahan suku kata tetap diperlukan ketika satu kata dinyanyikan pada beberapa not. Bedanya, Anda tidak perlu lagi memecah not hanya untuk meminjam bunyi dari bahasa lain.

### Kata yang tersebar di beberapa not
Karena pemecahan suku kata melalui kamus kustom masih belum andal, `SynthV2Indonesian-syllables.json` memuat setiap suku kata bahasa Indonesia sebagai entri tersendiri. Ketika satu kata dinyanyikan pada lebih dari satu not, setiap not bisa berisi satu suku kata dan tetap menghasilkan fonem yang dimaksud. Kuncinya ditulis sesuai ejaan suku kata tersebut, termasuk digraf `ny`, `ng`, `sy`, dan `kh`; entri dengan awalan `?` mencakup suku kata yang dimulai dengan hentian glotal. Tanda `?` hanya digunakan sebagai penanda kunci pencarian; pelafalan yang disimpan menggunakan `cl` untuk penutupan glotal.

Kedua berkas memakai inventaris fonem yang sama, sehingga tabel di bawah berlaku untuk keduanya.

### Memasang terjemahan antarmuka
1. Unduh [`id-id.txt`](id-id.txt).
2. Tutup Synthesizer V Studio 2, lalu salin berkas ke folder yang sesuai dengan sistem operasi Anda. Anda mungkin memerlukan izin administrator.

**Windows**
```text
C:\ProgramData\Dreamtonics\Synthesizer V Studio 2\translations
```

**macOS**
```text
/Library/Application Support/Dreamtonics/Synthesizer V Studio 2/translations
```

Di Finder, tekan **Command+Shift+G**, lalu tempel jalur di atas. Gunakan `/Library` yang berlaku untuk semua pengguna, bukan `~/Library`.

3. Buka kembali editor dan pilih **Bahasa Indonesia** pada pengaturan bahasa antarmuka.

Terjemahan antarmuka dan kamus pelafalan berdiri sendiri. Anda bisa memakai salah satunya tanpa memasang yang lain.

## Inventaris Fonem dan Contoh
Kamus yang disertakan memakai **32 token X-SAMPA yang berbeda**. Tabel berikut menggambarkan entri yang ada, termasuk semivokal, hentian glotal, dan varian konsonan letup tanpa pelepasan. Huruf besar dan kecil dibedakan: `j` dan `J` mewakili bunyi yang berbeda. Pisahkan setiap token dengan spasi.

### Vokal
| Token | Bunyi | Contoh dalam kamus | Pelafalan tersimpan |
| --- | --- | --- | --- |
| `a` | a | aku | `a kk u` |
| `i` | i | ibu | `i b u` |
| `u` | u | aku | `a kk u` |
| `e_o` | e madya (e taling) | enak | `e_o n a k}` |
| `@` | Schwa (e pepet) | empat | `@ m pp a t}` |
| `o_o` | o madya | obat | `o_o b a t}` |

Gunakan `e_o` dan `o_o` persis seperti yang tertulis di berkas. Jangan menyingkatnya menjadi `e` dan `o` saat menyalin pelafalan ini.

### Konsonan dan semivokal
| Token | Bunyi / petunjuk ejaan | Contoh dalam kamus | Pelafalan tersimpan |
| --- | --- | --- | --- |
| `pp` | p | apa | `a pp a` |
| `b` | b | batu | `b a tt u` |
| `tt` | t | satu | `s a tt u` |
| `d` | d | dua | `d u a` |
| `kk` | k | kaki | `kk a kk i` |
| `g` | g | gigi | `g i g i` |
| `tS` | c | cinta | `tS i n tt a` |
| `dZ` | j | ajak | `a dZ a k}` |
| `m` | m | mata | `m a tt a` |
| `n` | n | nama | `n a m a` |
| `J` | ny | nyanyi | `J a J i` |
| `N` | ng | bunga | `b u N a` |
| `f` | f | afdal | `a f d a l` |
| `s` | s | satu | `s a tt u` |
| `z` | z | zaman | `z a m a n` |
| `S` | sy | syukur | `S u kk u 4` |
| `x` | kh | khusus | `x u s u s` |
| `h` | h | hari | `h a 4 i` |
| `l` | l | lama | `l a m a` |
| `4` | r ketuk | rasa | `4 a s a` |
| `w` | w / semivokal | waktu | `w a k} tt u` |
| `j` | y / semivokal | yakin | `j a kk i n` |

`pp`, `tt`, dan `kk` adalah konsonan letup tanpa aspirasi, sama dengan simbol X-SAMPA yang dipakai Synthesizer V untuk `b`, `d`, dan `g` bahasa Mandarin. Bunyi *p*, *t*, dan *k* dalam bahasa Indonesia tidak beraspirasi, sedangkan saat diuji, beberapa suara memberi aspirasi yang tidak wajar pada `p`, `t`, dan `k` biasa.

### Hentian glotal dan konsonan letup tanpa pelepasan
| Token | Bunyi | Contoh dalam kamus | Pelafalan tersimpan |
| --- | --- | --- | --- |
| `cl` | Hentian glotal | berdoa | `b @ 4 d o_o cl a` |
| `p}` | p tanpa pelepasan | atap | `a tt a p}` |
| `t}` | t tanpa pelepasan | alat | `a l a t}` |
| `k}` | k tanpa pelepasan | adik | `a d i k}` |

Pilihan notasi di seluruh bagian ini berdasarkan meta-analisis dan pengujian yang ketat. Pilihan ini tetap merupakan pilihan dalam kamus, bukan pernyataan bahwa semua penutur bahasa Indonesia memakai bunyi yang sama: konsonan letup di akhir suku kata, vokal, dan kata serapan mungkin perlu disesuaikan dengan pelafalan yang dituju dan suara yang digunakan.

### Coba satu frasa
Kamus memuat setiap kata dalam **aku cinta indonesia**:

| Kata | X-SAMPA |
| --- | --- |
| aku | `a kk u` |
| cinta | `tS i n tt a` |
| indonesia | `i n d o_o n e_o s i a` |

Untuk memperbaiki atau menambahkan kata, ikuti format kamus yang sudah ada:

```json
{
  "w": "nyanyi",
  "p": "J a J i",
  "phoneset": "xsampa"
}
```

Tempatkan entri di dalam larik `data` pada tingkat teratas berkas JSON. Pastikan JSON tetap valid, termasuk penggunaan koma antar-entri. Tata letak sederhana inilah yang membuat berkasnya bisa dipakai ulang di luar editor: sebuah kunci, rangkaian X-SAMPA yang dipisahkan spasi, dan nama phoneset, sehingga skrip atau alat lain bisa membacanya langsung.

## Lisensi
Berkas dukungan bahasa Indonesia dalam repositori ini dilisensikan dengan [Lisensi MIT](LICENSE).

**Synthesizer V © Dreamtonics.** Synthesizer V Studio dan basis data suaranya merupakan produk terpisah yang tunduk pada lisensi masing-masing. Repositori ini tidak memberikan hak atas produk tersebut dan bukan rilis resmi Dreamtonics.

## Kontribusi
Koreksi pelafalan, perbaikan terjemahan, dan pull request dipersilakan. Untuk perubahan kamus, sertakan kata, usulan pelafalan X-SAMPA, dan alasan koreksinya. Untuk laporan kompatibilitas, sertakan versi Synthesizer V dan versi basis data suara yang digunakan.
