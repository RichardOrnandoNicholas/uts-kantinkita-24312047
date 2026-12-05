# Acceptance Criteria

## Issue #1 — Kasir dapat masuk ke sistem
- Given kasir memiliki akun terdaftar, when memasukkan kredensial yang benar, then sistem membuka halaman kasir.
- Given kredensial salah, when kasir mencoba masuk, then sistem menampilkan pesan kesalahan dan tidak membuka halaman kasir.

## Issue #5 — Kasir dapat mencatat transaksi
- Given kasir memilih satu atau lebih menu yang tersedia, when transaksi disimpan, then transaksi tercatat dengan item dan jumlah yang dipilih.
- Transaksi tidak dapat disimpan jika keranjang kosong.

## Issue #9 — Mahasiswa dapat membuat preorder
- Given mahasiswa memilih menu dengan stok tersedia, when mengisi jumlah dan waktu pengambilan lalu mengirim preorder, then sistem menyimpan pesanan.
- Jika stok tidak mencukupi, sistem menolak preorder dan menampilkan informasi yang jelas.

## Issue #11 — Mahasiswa dapat melihat status pesanan
- Mahasiswa dapat melihat status pesanan miliknya.
- Status yang ditampilkan sesuai pembaruan terakhir dari kasir.
