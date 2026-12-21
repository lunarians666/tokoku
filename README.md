# Toko online + admin (Netlify)

Isi folder:
- index.html : tampilan toko untuk pembeli
- products.json : data produk dan data toko
- admin/ : panel admin (Decap CMS) di alamat /admin/

## Cara memasang

1. Buat repository baru di GitHub, lalu unggah seluruh isi folder ini ke sana.
   (Drag and drop folder ke Netlify tidak cukup, karena panel admin butuh repository.)
2. Di Netlify: Add new site > Import an existing project > pilih repository tadi.
   Build command dikosongkan. Publish directory diisi ".".
3. Di Netlify buka Site configuration > Identity > Enable Identity.
   - Registration preferences: Invite only.
   - Services > Git Gateway: Enable Git Gateway.
4. Buka tab Identity > Invite users, masukkan email Anda. Klik link di email, lalu buat kata sandi.
5. Buka https://NAMA-SITUS-ANDA.netlify.app/admin/ dan masuk.

## Memakai panel admin

Buka /admin/, pilih Toko > Produk dan data toko. Tambah atau ubah produk, atur stok, lalu tekan Publish.
Setiap Publish tersimpan ke GitHub dan Netlify memperbarui situs dalam sekitar 1 menit.

Setelah pesanan dikonfirmasi lewat WhatsApp, kurangi stok produknya di panel ini.
Stok 0 otomatis tampil "Stok habis". Stok dikosongkan berarti tanpa batas (cocok untuk Pre-Order).

## Catatan
- Cabang utama repository diatur di admin/config.yml (baris branch). Ganti jika bukan "main".
- Nomor WhatsApp diisi angka saja, contoh 6281234567890.
