# Penyiapan server dan secrets (sekali saja)

Deploy otomatis dari GitHub Actions ke server Museum butuh tiga hal yang
disiapkan sekali: folder rilis di server, root nginx subdomain, dan secrets di
repo GitHub. Selama secrets belum diisi, workflow deploy berhenti dengan pesan
jelas dan tidak mengubah apa pun di server.

## 1. Folder rilis di server

Sebagai user deploy (mis. `ubuntu`):

```bash
sudo mkdir -p /var/www/wiki-releases/releases
sudo chown -R ubuntu:ubuntu /var/www/wiki-releases
```

Folder ini terpisah dari `/var/www/wiki` (subdomain sementara) dan dari situs
utama, jadi keduanya tidak tersentuh deploy.

## 2. Kunci deploy khusus

Jangan pakai kunci SSH pribadi/admin sebagai secret GitHub. Buat pasangan kunci
khusus deploy:

```bash
ssh-keygen -t ed25519 -f wiki-deploy -C "github-actions wiki-museum" -N ""
```

- Kunci publik (`wiki-deploy.pub`) ditambahkan ke `~/.ssh/authorized_keys`
  user deploy di server.
- Kunci privat (`wiki-deploy`) menjadi secret `MUSEUM_SSH_KEY` di GitHub,
  lalu file lokalnya dihapus.

Di Windows, PuTTYgen juga bisa dipakai. Kunci publiknya salin dari kotak
"Public key for pasting into OpenSSH authorized_keys file". Kunci privatnya
**jangan** memakai file `.ppk` — GitHub Actions memakai OpenSSH, jadi ekspor
dulu lewat menu **Conversions → Export OpenSSH key**, dan isi file hasil ekspor
itulah yang menjadi secret `MUSEUM_SSH_KEY`.

## 3. Secrets dan variables di repo GitHub

Settings → Secrets and variables → Actions. Secrets (boleh di level environment
`production`):

| Nama | Isi |
| --- | --- |
| `MUSEUM_SSH_HOST` | host/IP server Museum |
| `MUSEUM_SSH_USER` | user deploy, mis. `ubuntu` |
| `MUSEUM_SSH_KEY` | kunci privat khusus deploy (langkah 2) |
| `MUSEUM_SSH_KNOWN_HOSTS` | baris known_hosts server, dari `ssh-keyscan -H <host>` |

Variable opsional: `MUSEUM_WIKI_RELEASES_DIR` bila folder rilis bukan
`/var/www/wiki-releases`.

## 4. Root nginx subdomain

Setelah deploy pertama berhasil (folder `current` ada), arahkan server block
`wiki.museumpurnabhaktipertiwi.com` ke rilis aktif. Quartz menghasilkan
`halaman.html`, jadi nginx perlu `try_files` untuk URL bersih dan halaman 404
Quartz:

```nginx
root /var/www/wiki-releases/current;
index index.html;

# URL lama berbentuk /wiki/... di subdomain diarahkan ke bentuk bersih
location = /wiki { return 301 /; }
location /wiki/ { rewrite ^/wiki/(.*)$ /$1 permanent; }

# Garis miring akhir: /bapak-soeharto/ -> /bapak-soeharto
rewrite ^/(.+)/$ /$1 permanent;

location / {
    try_files $uri $uri.html $uri/ =404;
}

error_page 404 /404.html;
location = /404.html { internal; }
```

Lalu `sudo nginx -t && sudo systemctl reload nginx`, dan verifikasi:

- `https://wiki.museumpurnabhaktipertiwi.com/` menampilkan Wiki Museum
- `https://wiki.museumpurnabhaktipertiwi.com/bapak-soeharto` terbuka
- halaman tidak ada menampilkan 404 berlogo wiki, bukan 404 nginx polos
- `https://museumpurnabhaktipertiwi.com/wiki/` lama tetap hidup

Situs utama `museumpurnabhaktipertiwi.com` dan path `/wiki/`-nya tidak diubah
oleh penyiapan ini. Redirect permanen dari `/wiki/*` lama ke subdomain adalah
keputusan terpisah setelah subdomain stabil.
