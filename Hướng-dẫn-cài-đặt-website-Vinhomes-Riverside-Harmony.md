# Hướng dẫn cài đặt trang web VHR2
## Cài đặt backend API

1. Cài đặt .NET Core
* Download .NET Core runtime:  
`wget https://download.microsoft.com/download/9/5/6/9568826C-E3F6-44A7-9F75-DD8E6AB29543/dotnet-centos-x64.1.1.1.tar.gz`

* Unzip:  
`tar -xvf dotnet-centos-x64.1.1.1.tar.gz`

* Chuyến sang folder share:  
```
rm dotnet-centos-x64.1.1.1.tar.gz
sudo mkdir -p /usr/share/dotnet
sudo mv ./* /usr/share/dotnet
```

* Tạo symlink:  
```
sudo ln -s /usr/share/dotnet/dotnet /usr/bin/dotnet
```
Kiểm tra lại
```
dotnet
```

2. Cài đặt MongoDB:
* Cài đặt theo hướng dẫn của trang sau:
[https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-centos-7](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-centos-7)
* Copy DB backup file lên server `vhrdb.zip`
* Unzip: `unzip vhrdb.zip`
* Restore database: `mongorestore`

3. Cài đặt Nginx:
Cài đặt theo hướng dẫn của trang sau:
```
sudo yum install epel-release
sudo yum install nginx
sudo systemctl start nginx
```

4. Restore asset files:
* Upload file `vhr-files.zip` lên server
* Unzip: `unzip vhr-files.zip`
* Tạo folder `data` cho ứng dụng:
```
sudo mkdir -p /var/www/data
```
* Move files sang folder:
```
sudo mv vhr /var/www/data
sudo chmod 755 /var/www/data/vhr
```

4. Setup API server
* Copy file `vhr-api.zip` lên server
* Unzip: `unzip vhr-api.zip`
* Copy folder:
```
sudo mkdir -p /var/www
sudo mv vhr-api /var/www
```
* Tạo systemd service:
```
sudo vim /etc/systemd/system/vhr-api.service
```
Paste nội dung sau:
```
[Unit]
Description=VHR API service

[Service]
WorkingDirectory=/var/www/vhr-api
User=ec2-user
ExecStart=/usr/bin/dotnet Dgm.Content.Api.dll
Restart=on-failure
RestartSec=10
SyslogIdentifier=vhr-api

[Install]
WantedBy=multi-user.target
```
* Khởi động service:
```
sudo systemctl daemon-reload
sudo systemctl start vhr-api
```

5. Setup giao diện người dùng
* Copy file `vhr-web.zip` lên server
* Unzip: `unzip vhr-web.zip`
* Copy folder: `sudo mv vhr-web /var/www`

6. Setup giao diện quản trị
* Copy file `vhr-admin.zip` lên server
* Unzip: `unzip vhr-admin.zip`
* Copy folder: `sudo mv vhr-admin /var/www`

7. Setup nginx:
* Tạo file configuration mới: `sudo vim /etc/nginx/conf.d/vhr.conf`
* Thêm vào file nội dung sau:
```
server {
        server_name theharmony-vinhomesriverside.com;
        root /var/www/vhr-web;
        index index.html;

        location /api {
                proxy_pass http://127.0.0.1:44400/api;
                proxy_set_header Host $host;
                proxy_set_header Connection "";
                proxy_http_version 1.1;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-Proto https;
                proxy_set_header X-Forwarded-For $remote_addr;
                proxy_set_header X-Forwarded-Host $remote_addr;
        }
        location /files {
                proxy_pass http://127.0.0.1:44400/files;
                proxy_set_header Host $host;
                proxy_set_header Connection "";
                proxy_http_version 1.1;
                 proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-Proto https;
                proxy_set_header X-Forwarded-For $remote_addr;
                proxy_set_header X-Forwarded-Host $remote_addr;
        }
        location /admin {
                alias /var/www/vhr-admin;
                try_files $uri $uri/ /index.html =404;
        }
        location / {
                add_header Access-Control-Allow-Origin *;
                try_files $uri $uri/ /index.html =404;
        }
}
```
* Kiểm tra:
Nếu configure chính xác thì khi vào địa chỉ: `https://theharmony-vinhomesriverside.com` các thông tin sẽ hiển thị lên. (Lưu ý: hệ thống hiện tại của DigiMed sử dụng Let's Encrypt để generate SSL cho VHR2, bên Vinhomes có thể làm theo hướng dẫn bên dưới để install SSL hoặc sử dụng SSL riêng)

* Cài đặt Let's encrypt:
```
sudo yum install certbot-nginx
sudo certbot
```
Khi chạy certbot (đã điền email, agree with Terms & Conditions, ...), bạn sẽ được nhìn thấy tối thiểu 1 website: `theharmony-vinhomesriverside.com`, sau khi chọn, hệ thống sẽ generate ra SSL certificate cho website này đồng thời tự động bổ sung vào configuration của Nginx.

Lưu ý: bạn cần phải thực sự trỏ domain của `theharmony-vinhomesriverside.com` về IP hiện tại thì bước verification mới có thể thực hiện được.
