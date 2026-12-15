# Dokumentasi Dependensi

## Dependensi Utama
| Paket | Versi | Alasan |
|---|---|---|
| express | 4.22.3 | Framework web minimal untuk server HTTP latihan. Versi di-pin exact sesuai standar aplikasi produksi. Dinaikkan dari 4.18.2 ke 4.22.3 pada Latihan 4 untuk memperbaiki kerentanan hasil npm audit. |

## Keputusan Lain

### Studi Kasus 1: Dependency Hell
**Masalah.** Service A membutuhkan `lodash@3.10.1`, sedangkan Service B membutuhkan `lodash@4.17.21`
(versi MAJOR berbeda, ada breaking change). Keduanya harus berjalan di satu server.
Catatan: skenario di materi memakai nama `libX`; demo ini memakai lodash sebagai contoh nyata.

**Penyebab.** Satu runtime Node.js hanya menyelesaikan satu versi per nama paket pada satu
pohon dependensi. Jika dua service digabung dalam satu proyek, satu versi harus mengalah.

**Keputusan.** Isolasi per container: setiap service punya Dockerfile, package.json, dan
package-lock.json sendiri (folder `studi-kasus-1/service-a` dan `service-b`).

**Diagram.**

    Server (satu host)
    +--------------------+   +--------------------+
    | Container A        |   | Container B        |
    | Service A          |   | Service B          |
    | lodash 3.10.1      |   | lodash 4.17.21     |
    +--------------------+   +--------------------+

**Alternatif dan trade-off.**
| Strategi | Kelebihan | Kekurangan |
|---|---|---|
| Isolasi container (dipilih) | Tidak ada konflik, versi runtime ikut ter-pin, mudah direproduksi | Memakai lebih banyak disk dan RAM, perlu Docker |
| npm workspaces | Satu repo, dependensi bersama bisa di-hoist | Versi berbeda tetap tersimpan terpisah, struktur lebih rumit |
| Alias npm (`"lodash-v3": "npm:lodash@3.10.1"`) | Dua versi dalam satu proyek | Kode harus diubah, membingungkan, dependensi lama tetap dipertahankan |
| overrides/resolutions | Memaksa satu versi untuk semua | Berisiko merusak service yang butuh versi lama |

**Bukti.** `npm ls lodash` di tiap service dan hasil `docker run` kedua container
(lihat laporan, bagian Studi Kasus 1).