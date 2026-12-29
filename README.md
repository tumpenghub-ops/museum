# Wiki Museum

Sumber [wiki.museumpurnabhaktipertiwi.com](https://wiki.museumpurnabhaktipertiwi.com),
ensiklopedia Museum Purna Bhakti Pertiwi dan ilmu permuseuman, dibangun dengan
[Quartz 5](https://quartz.jzhao.xyz/).

Repo ini **repo catatan saja**: isinya konten Markdown dan konfigurasi, bukan
salinan kode Quartz. Quartz GitHub Action yang membangun situsnya.

```text
content/              halaman wiki (Markdown, bisa dibuka sebagai vault Obsidian)
quartz.config.yaml    konfigurasi situs
quartz.lock.json      versi plugin terkunci (muncul bila plugin tambahan dipakai)
quartz/static/        favicon dan og-image (bila ada)
quartz/styles/        gaya khusus (bila ada)
.github/workflows/    build check PR + deploy otomatis
docs/server-setup.md  penyiapan server dan secrets (sekali saja)
```

## Cara mengubah wiki

1. Buat branch, ubah atau tambah file Markdown di `content/`.
2. Buka pull request ke `main`. Workflow **Build check** memastikan situs
   berhasil dibangun.
3. Merge ke `main` → workflow **Deploy Wiki Museum** otomatis membangun dan
   men-deploy ke server Museum. Tidak ada langkah deploy manual.

Nama file menentukan URL: `content/bapak-soeharto.md` tayang di
`wiki.museumpurnabhaktipertiwi.com/bapak-soeharto`. Tautan antarhalaman memakai
wikilink, misalnya `[[bapak-soeharto|Bapak Soeharto]]`.

## Deploy dan rollback

Setiap deploy masuk ke folder rilis baru
`/var/www/wiki-releases/releases/<commit>/` di server, lalu symlink
`/var/www/wiki-releases/current` digeser ke rilis itu. Lima rilis terakhir
disimpan.

Rollback: geser symlink `current` kembali ke rilis sebelumnya di server, atau
revert commit-nya di GitHub — merge revert akan men-deploy ulang otomatis.

Versi Quartz dikunci di workflow (`quartz-version`). Naikkan versinya lewat PR
tersendiri setelah membaca catatan upgrade Quartz, jangan bersamaan dengan
perubahan konten.

## Sejarah

Konten awal dimigrasi 29 Desember 2026 dari
[museumpurnabhaktipertiwi.com/wiki/](https://museumpurnabhaktipertiwi.com/wiki/)
(10 halaman). Alamat lama itu dipertahankan untuk sementara dan tidak
dijadikan sumber lagi; repo ini sumber kebenarannya.

Deploy otomatis ke server Museum aktif sejak 29 Desember 2026 (merge ke main).
