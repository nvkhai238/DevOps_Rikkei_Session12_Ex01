# Bài tập 1: Xử lý sự cố sập Nginx

Tình huống: đội phát triển thêm server block mới `app.conf`, reload Nginx thì lỗi và dịch vụ không khởi động lại được.

## Các file

| File | Nội dung |
|---|---|
| `app.conf.broken` | File cấu hình gốc bị lỗi (đúng như đề bài) |
| `app.conf` | File đã sửa, chép vào `/etc/nginx/sites-available/app.conf` |
| `app.py` | App giả lập ở `127.0.0.1:8080` để kiểm tra proxy sau khi sửa |
| `run-output.txt` | Output thật khi chạy trong lab Ubuntu 24.04 |
| `nginx_reload_error.png` | Tái hiện lỗi: reload, restart thất bại, site sập, `nginx -t` chỉ ra dòng lỗi |
| `nginx_fixed.png` | Sửa lỗi, `nginx -t` thành công, dịch vụ chạy lại |

Lab: container Ubuntu 24.04.5 LTS chạy systemd, `nginx 1.24.0`. Container `client` đóng vai người dùng, tên `example.com` trỏ về lab.

## 1. Nguyên nhân

```text
 5      location / {
 6          proxy_pass http://localhost:8080          <- thiếu dấu ;
 7          proxy_set_header Host $host;              <- Nginx báo lỗi ở đây
```

**Dòng 6 thiếu dấu chấm phẩy `;` ở cuối `proxy_pass http://localhost:8080`.**

Nginx không đọc theo dòng mà đọc theo token, và một chỉ thị chỉ kết thúc khi gặp `;` (hoặc `{` với block). Vì dòng 6 không có `;`, Nginx đọc tiếp sang dòng 7 và hiểu thành **một** chỉ thị duy nhất:

```text
proxy_pass http://localhost:8080 proxy_set_header Host $host;
```

`proxy_pass` chỉ nhận đúng 1 tham số nhưng ở đây có 4, nên cấu hình bị từ chối. Nginx chỉ nhận ra lỗi khi gặp `;` ở **dòng 7**, nên thông báo lỗi trỏ vào dòng 7 dù chỗ sai thật nằm ở dòng 6. Quy tắc khi đọc lỗi cú pháp Nginx: nếu dòng được báo trông đúng, hãy xem dòng **ngay phía trên** nó.

Thông báo thật trên nginx 1.24.0 (Ubuntu 24.04):

```text
[emerg] invalid number of arguments in "proxy_pass" directive in /etc/nginx/sites-enabled/app.conf:7
```

Đề bài ghi `unexpected "proxy_set_header" ... app.conf:7`. Câu chữ khác nhau tùy phiên bản và ngữ cảnh, nhưng cùng chỉ vào dòng 7 và cùng một nguyên nhân: thiếu `;` ở chỉ thị phía trên.

### Vì sao "dịch vụ không thể khởi động lại"

- `systemctl reload nginx` với file lỗi: lệnh thất bại, nhưng Nginx vẫn chạy bằng cấu hình cũ.
- `systemctl restart nginx` với file lỗi: Nginx dừng thành công nhưng không start lại được vì không đọc được cấu hình. Trong lab: `restart exit code: 1`, `systemctl is-active nginx` trả `failed`, client nhận `curl: (7) Failed to connect ... port 80`. **Toàn bộ các site trên Nginx đó đều sập**, không riêng `example.com`.

![reload error](nginx_reload_error.png)

## 2. Sửa lỗi

Thêm `;` vào cuối dòng 6:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 3. Lệnh kiểm tra và khởi động lại dịch vụ

```bash
sudo nginx -t                                   # 1. kiểm tra cú pháp toàn bộ cấu hình
sudo nginx -t && sudo systemctl restart nginx   # 2a. Nginx đang chết (như sự cố này): phải start/restart
sudo nginx -t && sudo systemctl reload nginx    # 2b. Nginx đang chạy: chỉ reload, không ngắt kết nối
systemctl status nginx --no-pager               # 3. xác nhận dịch vụ active
curl -I http://example.com                      # 4. kiểm tra từ phía người dùng
```

- `nginx -t` đọc toàn bộ cấu hình (gồm các file `include` như `sites-enabled/*`) và báo `syntax is ok` / `test is successful` hoặc dòng lỗi cụ thể. Nó không đụng tới process đang chạy.
- Dùng `&&` để lệnh restart/reload chỉ chạy khi test thành công.
- Trong sự cố này Nginx đã bị dừng (do restart với file lỗi), nên phải dùng `restart` (hoặc `start`). Các lần sửa cấu hình sau, khi Nginx đang chạy, dùng `reload` để không làm rớt kết nối của khách đang truy cập.

Kết quả sau khi sửa:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
active
root@client:~# curl -si http://example.com/
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
{"service": "webapp", "port": 8080, ..., "host": "example.com", "x_real_ip": "192.168.160.3", ...}
```

![fixed](nginx_fixed.png)

## Bài học

- Luôn chạy `nginx -t` trước khi reload/restart. Nếu đội phát triển chạy `nginx -t` trước thì lỗi được phát hiện mà site không bị sập.
- Ưu tiên `reload` thay vì `restart`: với file lỗi, reload chỉ thất bại và giữ cấu hình cũ, còn restart làm sập dịch vụ.
