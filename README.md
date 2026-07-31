# 1. AWS Security Group

Inbound rules me allow karo:

| Type       | Port |
| ---------- | ---- |
| SSH        | 22   |
| HTTP       | 80   |
| HTTPS      | 443  |
| Custom TCP | 9000 |
| Custom TCP | 9001 |

---

# 2. DNS (Cloudflare)

Create:

| Type | Name | Value         |
| ---- | ---- | ------------- |
| A    | s3   | AWS_PUBLIC_IP |
| A    | *.s3 | AWS_PUBLIC_IP |

Cloudflare proxy OFF (grey cloud)

---

# 3. Install Packages

```bash id="w0f2cn"
apt update && apt upgrade -y
apt install nginx certbot python3-certbot-nginx wget curl unzip nano ufw -y
```

---

# 4. Firewall

```bash id="f4n9js"
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 9000/tcp
ufw allow 9001/tcp

ufw --force enable
```

Check:

```bash id="r7x3pl"
ufw status
```

---

# 5. Install MinIO

```bash id="g6m1qb"
wget https://dl.min.io/server/minio/release/linux-amd64/minio \
-O /usr/local/bin/minio
```

```bash id="k8z5tw"
chmod +x /usr/local/bin/minio
```

Check:

```bash id="a2u4vy"
minio --version
```

---

# 6. Create Storage

```bash id="n3s7dx"
mkdir -p /mnt/data
mkdir -p /etc/minio
```

---

# 7. Create MinIO User

```bash id="p9v2he"
useradd -r minio -s /usr/sbin/nologin
chown -R minio:minio /mnt/data
chown -R minio:minio /etc/minio
```

---

# 8. MinIO Config

```bash id="m5t8ka"
nano /etc/default/minio
```

Paste:

```env id="v1q7ld"
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=StrongPassword123!

MINIO_VOLUMES="/mnt/data"

MINIO_OPTS="--console-address :9001"

MINIO_SERVER_URL="https://s3.greathost.in"

MINIO_DOMAIN="s3.greathost.in"
```

Save.

---

# 9. MinIO Service

```bash id="x4e6ru"
nano /etc/systemd/system/minio.service
```

Paste:

```ini id="z7c2mf"
[Unit]
Description=MinIO
After=network-online.target
Wants=network-online.target

[Service]
User=minio
Group=minio

EnvironmentFile=/etc/default/minio

ExecStart=/usr/local/bin/minio server $MINIO_VOLUMES $MINIO_OPTS

Restart=always
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

---

# 10. Start MinIO

```bash id="u8n1yo"
systemctl daemon-reload
systemctl enable minio
systemctl start minio
```

Check:

```bash id="e3w9si"
systemctl status minio
```

---

# 11. Install SSL

Run:

```bash id="d0j5kr"
certbot certonly --manual \
--preferred-challenges dns \
-d "*.s3.greathost.in" \
-d "s3.greathost.in"
```

Cloudflare me 2 TXT records add karna:

Name:

```txt id="b6h2tv"
_acme-challenge.s3
```

Values:

(certbot jo 2 values de)

Check:

```bash id="q4m7cx"
dig TXT _acme-challenge.s3.greathost.in +short
```

Dono visible ho jaye to Enter.

---

# 12. Nginx Reverse Proxy

Delete default:

```bash id="l2r8wn"
rm -f /etc/nginx/sites-enabled/default
```

Create config:

```bash id="s9k3pd"
nano /etc/nginx/sites-available/minio
```

Paste:

```nginx id="h5y1qe"
server {
    listen 80;
    server_name s3.greathost.in *.s3.greathost.in;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name s3.greathost.in *.s3.greathost.in;

    ssl_certificate /etc/letsencrypt/live/s3.greathost.in/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/s3.greathost.in/privkey.pem;

    client_max_body_size 0;

    proxy_buffering off;
    proxy_request_buffering off;

    location / {

        proxy_pass http://127.0.0.1:9000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_http_version 1.1;

        proxy_set_header Connection "";

        chunked_transfer_encoding off;
    }
}
```

Enable:

```bash id="t6u4zx"
ln -s /etc/nginx/sites-available/minio /etc/nginx/sites-enabled/minio
```

Test:

```bash id="w1p8ac"
nginx -t
```

Restart:

```bash id="c7f9dl"
systemctl restart nginx
```

---

# 13. Open URLs

Console:

```txt id="o2v5mk"
https://s3.greathost.in
```

Bucket file:

```txt id="i8n1sy"
https://bucket.s3.greathost.in/file.jpg
```

---

##BB https lagana hai cat /etc/nginx/sites-enabled/minio

# 14. Install MC Client yahja se vps ka kam shuru

```bash id="j4d7qe"
wget https://dl.min.io/client/mc/release/linux-amd64/mc \
-O /usr/local/bin/mc
```

```bash id="f9s2ka"
chmod +x /usr/local/bin/mc
```

---

## aaPanel me VPS haina to yahi karna hai

ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 8888/tcp
ufw reload
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
mv mc /usr/local/bin/
mc --version

new minIO server setup hone ke baad vps panel par chalao
mc alias set ALIAS_UNIQUE_REGION http://IP:9000 admin pass

mc admin info myminio
nano /www/server/php/83/etc/php.ini
find disable_functions and remvoe this "passthru,exec,system,shell_exec,popen,proc_open"
php -r "var_dump(function_exists('exec'));"
bt restart
nginx -t
bt reload

# 15. Connect MC

```bash id="g3w8uh"
mc alias set local https://s3.greathost.in admin StrongPassword123!
```

---

# 16. Create Bucket

```bash id="r6v1xo"
mc mb local/test
```

Public:

```bash id="m0k5ep"
mc anonymous set public local/test
```

Upload:

```bash id="u7q9lc"
mc cp test.jpg local/test
```

Open:

```txt id="y4n2ab"
https://test.s3.greathost.in/test.jpg
```
