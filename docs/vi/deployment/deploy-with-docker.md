
# Triển khai BookStack bằng Docker

[Xem bản tiếng Anh](../../deployment/deploy-with-docker.md)

Hướng dẫn này trình bày cách triển khai BookStack
cùng MariaDB trên Windows bằng Docker Compose.

Sau khi hoàn thành, bạn sẽ có một hệ thống BookStack
đang hoạt động, có khả năng lưu giữ dữ liệu và cho phép
truy cập bằng tài khoản quản trị viên.

> Phương án triển khai này phục vụ mục đích phát triển,
> kiểm thử tài liệu và đánh giá sản phẩm trên môi trường local.
> Đây không phải hướng dẫn triển khai cho môi trường
> vận hành thực tế.

## 1. Điều kiện tiên quyết

Trước khi bắt đầu, hãy đảm bảo bạn có:

- Máy tính Windows tương thích với Docker Desktop.
- Tính năng ảo hóa phần cứng đã được bật.
- Docker Desktop được cấu hình sử dụng Linux containers.
- WSL 2.
- Docker Compose.
- Windows PowerShell.
- Kết nối Internet để tải container images.
- Cổng 6875 trên máy chủ chưa được sử dụng.

### Môi trường đã kiểm thử

| Thành phần | Phiên bản |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| WSL | 2.4.13.0 |
| Windows | 10.0.19045.6456 |

Quá trình triển khai sử dụng các container images
do cộng đồng LinuxServer.io duy trì.

## 2. Kiến trúc triển khai

Hệ thống gồm hai dịch vụ:

- BookStack: Ứng dụng web.
- MariaDB: Cơ sở dữ liệu quan hệ.

Docker Compose quản lý các dịch vụ, kết nối mạng
và volumes lưu giữ dữ liệu.

    Windows Host
    |
    | http://localhost:6875
    |
    Docker Compose Network
    |
    +-- BookStack (port 80)
    |   |
    |   +-- bookstack_data
    |   |
    |   +-- Kết nối cơ sở dữ liệu
    |       |
    +-- MariaDB (port 3306)
        |
        +-- mariadb_data

Ứng dụng chỉ được công bố trên địa chỉ loopback
của máy chủ.

Cổng cơ sở dữ liệu không được công bố ra máy chủ.

## 3. Kiểm tra Docker

Mở PowerShell và chạy:

```powershell
docker --version
docker compose version
wsl -l -v
docker info --format '{{.ServerVersion}}'
```

Xác nhận Docker Engine trả về phiên bản máy chủ
và docker-desktop sử dụng WSL 2.

Chạy container kiểm thử:

```powershell
docker run --rm hello-world
```

Kết quả mong đợi bao gồm:

```text
Hello from Docker!
This message shows that your installation appears
to be working correctly.
```

Nếu Docker Engine chưa khả dụng, hãy xử lý sự cố
trước khi tiếp tục triển khai.

## 4. Tạo thư mục triển khai

Tạo một thư mục làm việc riêng:

```powershell
mkdir "$HOME\bookstack-local"
cd "$HOME\bookstack-local"
```

Hướng dẫn này giả định bạn đang tạo một hệ thống mới.

Nếu thư mục đã chứa hệ thống BookStack hiện có,
không ghi đè các tệp cấu hình hoặc tệp môi trường.

Lưu giữ cấu hình nhạy cảm bên ngoài các Git
repository công khai.

## 5. Cấu hình biến môi trường

### 5.1. Tạo khóa ứng dụng

Tạo khóa mã hóa ứng dụng bằng BookStack image:

```powershell
docker run -it --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest appkey
```

Sao chép toàn bộ khóa được tạo, bao gồm tiền tố
`base64:` và các ký tự đệm ở cuối chuỗi.

BookStack sử dụng khóa ứng dụng để mã hóa dữ liệu
và thực hiện các chức năng bảo mật liên quan.

### 5.2. Tạo tệp môi trường

Các lệnh PowerShell sau kiểm tra khóa ứng dụng
và tạo mật khẩu cơ sở dữ liệu.

Chỉ thực hiện khi tạo một hệ thống mới.

```powershell
if (Test-Path .env) {
    throw "An environment file already exists. Do not overwrite it."
}

$appKey = (Read-Host "Enter BookStack APP_KEY").Trim()

if (-not $appKey.StartsWith("base64:")) {
    throw "APP_KEY must include the base64: prefix."
}

$keyBytes = [Convert]::FromBase64String(
    $appKey.Substring(7)
)

if ($keyBytes.Length -ne 32) {
    throw "APP_KEY must decode to 32 bytes."
}

$dbPassword = [guid]::NewGuid().ToString("N")
$rootPassword = [guid]::NewGuid().ToString("N")

@"
APP_KEY=$appKey
DB_PASSWORD=$dbPassword
DB_ROOT_PASSWORD=$rootPassword
"@ | Set-Content -Encoding ASCII .env
```

Tệp `.env` chứa các biến:

| Biến | Mục đích |
| --- | --- |
| APP_KEY | Khóa mã hóa ứng dụng. |
| DB_PASSWORD | Mật khẩu của tài khoản cơ sở dữ liệu dành cho ứng dụng. |
| DB_ROOT_PASSWORD | Mật khẩu tài khoản root của MariaDB. |

Không đưa tệp này lên repository công khai.

Bảo quản khóa ứng dụng an toàn. Việc thay đổi khóa
trên hệ thống hiện có có thể ảnh hưởng đến dữ liệu
đã được mã hóa.

## 6. Tạo cấu hình Docker Compose

Tạo tệp `compose.yaml`:

```powershell
notepad compose.yaml
```

Thêm cấu hình sau:

```yaml
services:
  bookstack:
    image: lscr.io/linuxserver/bookstack:latest
    container_name: bookstack
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Asia/Ho_Chi_Minh
      APP_URL: http://localhost:6875
      APP_KEY: ${APP_KEY}
      DB_HOST: mariadb
      DB_PORT: 3306
      DB_USERNAME: bookstack
      DB_PASSWORD: ${DB_PASSWORD}
      DB_DATABASE: bookstack
    volumes:
      - bookstack_data:/config
    ports:
      - "127.0.0.1:6875:80"
    depends_on:
      - mariadb
    restart: unless-stopped

  mariadb:
    image: lscr.io/linuxserver/mariadb:latest
    container_name: bookstack-db
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Asia/Ho_Chi_Minh
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: bookstack
      MYSQL_USER: bookstack
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mariadb_data:/config
    restart: unless-stopped

volumes:
  bookstack_data:
  mariadb_data:
```

Lưu và đóng tệp.

### Tham chiếu cấu hình

| Thiết lập | Mô tả |
| --- | --- |
| APP_URL | URL dùng để truy cập BookStack. |
| APP_KEY | Khóa mã hóa ứng dụng. |
| DB_HOST | Tên máy chủ của dịch vụ cơ sở dữ liệu trong mạng Compose. |
| DB_PORT | Cổng nội bộ của cơ sở dữ liệu. |
| DB_USERNAME | Tài khoản cơ sở dữ liệu được BookStack sử dụng. |
| DB_PASSWORD | Mật khẩu tài khoản cơ sở dữ liệu của ứng dụng. |
| DB_DATABASE | Tên cơ sở dữ liệu được BookStack sử dụng. |
| PUID | ID người dùng Linux được container image sử dụng. |
| PGID | ID nhóm Linux được container image sử dụng. |
| TZ | Múi giờ của container. |
| ports | Ánh xạ cổng máy chủ với cổng container. |
| volumes | Lưu giữ dữ liệu độc lập với vòng đời container. |
| depends_on | Xác định thứ tự khởi động dịch vụ. |
| restart | Xác định hành vi khởi động lại container. |

Thiết lập `depends_on` xác định thứ tự khởi động
nhưng không đảm bảo MariaDB đã sẵn sàng tiếp nhận
kết nối.

## 7. Triển khai dịch vụ

Kiểm tra tính hợp lệ của cấu hình Compose:

```powershell
docker compose config --quiet
```

Nếu cấu hình hợp lệ, khởi động các dịch vụ:

```powershell
docker compose up -d
```

Docker tải các images cần thiết, tạo containers,
volumes và khởi động hai dịch vụ.

Kiểm tra trạng thái:

```powershell
docker compose ps
```

Thông tin dịch vụ mong đợi:

| Container | Trạng thái mong đợi | Cổng |
| --- | --- | --- |
| bookstack | Up | 127.0.0.1:6875->80/tcp |
| bookstack-db | Up | 3306/tcp |

Container đang chạy không đồng nghĩa với việc
ứng dụng đã sẵn sàng hoạt động.

Kiểm tra nhật ký khởi động:

```powershell
docker logs --tail 80 bookstack
docker logs --tail 80 bookstack-db
```

Trong lần triển khai đầu tiên, MariaDB khởi tạo
cơ sở dữ liệu và BookStack thực hiện các bước
chuyển đổi cấu trúc cơ sở dữ liệu.

Xác nhận quá trình khởi tạo hoàn tất và không còn
lỗi chưa được xử lý trước khi truy cập ứng dụng.

## 8. Truy cập BookStack

Mở địa chỉ sau trong trình duyệt:

http://localhost:6875

Đối với hệ thống mới sử dụng image đã chọn,
sử dụng thông tin quản trị mặc định:

| Trường | Giá trị |
| --- | --- |
| Email | admin@admin.com |
| Password | password |

Sau khi đăng nhập:

1. Mở phần cài đặt tài khoản.
2. Thay đổi mật khẩu quản trị viên mặc định.
3. Lưu thay đổi.
4. Xác nhận có thể đăng nhập bằng mật khẩu mới.

Không tiếp tục sử dụng mật khẩu mặc định.

Mở Settings trong BookStack để xác định phiên bản
ứng dụng đã cài đặt.

## 9. Xác minh kết quả triển khai

Xác nhận các điều kiện sau:

- Docker Engine khả dụng.
- Cả hai container đang chạy.
- Cơ sở dữ liệu đã được khởi tạo.
- Quá trình chuyển đổi cấu trúc cơ sở dữ liệu
  của BookStack đã hoàn tất.
- Có thể truy cập ứng dụng tại localhost:6875.
- Quản trị viên có thể đăng nhập thành công.
- Mật khẩu quản trị viên mặc định đã được thay đổi.

### Xác minh khả năng lưu giữ dữ liệu

Tạo Book và Page kiểm thử:

| Trường | Giá trị |
| --- | --- |
| Book name | Deployment Verification |
| Page title | Persistence Test |
| Page content | This page verifies persistent storage in the BookStack Docker deployment. |

Lưu trang.

Trong môi trường kiểm thử local, xóa và tạo lại
các containers:

```powershell
docker compose down
docker compose up -d
docker compose ps
```

> CẢNH BÁO: Không thêm tùy chọn `-v` vào lệnh
> `docker compose down`. Tùy chọn này xóa các
> named volumes được khai báo trong cấu hình
> Compose và có thể làm mất dữ liệu ứng dụng
> cũng như cơ sở dữ liệu.

Sau khi các dịch vụ khởi tạo:

1. Mở http://localhost:6875.
2. Đăng nhập bằng tài khoản quản trị viên.
3. Mở Book Deployment Verification.
4. Mở Page Persistence Test.
5. Xác nhận nội dung ban đầu vẫn tồn tại.

Nếu trang vẫn khả dụng, dữ liệu trang đã được
lưu giữ qua quá trình tạo lại container.

Bài kiểm thử này không thay thế cho việc kiểm thử
sao lưu và phục hồi dữ liệu.

## 10. Quản lý hệ thống triển khai

Thực hiện các lệnh sau từ thư mục triển khai.

### Dừng dịch vụ

```powershell
docker compose stop
```

### Khởi động dịch vụ hiện có

```powershell
docker compose start
```

### Khởi động lại dịch vụ

```powershell
docker compose restart
```

### Kiểm tra trạng thái container

```powershell
docker compose ps
```

### Xem nhật ký ứng dụng

```powershell
docker logs --tail 80 bookstack
```

### Xem nhật ký cơ sở dữ liệu

```powershell
docker logs --tail 80 bookstack-db
```

### Xóa container mà không xóa volumes

```powershell
docker compose down
```

### Tạo lại container BookStack

Sau khi thay đổi biến môi trường của ứng dụng:

```powershell
docker compose up -d --no-deps --force-recreate bookstack
```

Chỉ khởi động lại container không làm áp dụng
những thay đổi đối với biến môi trường Compose.

Việc thay đổi các biến khởi tạo MariaDB sau khi
cơ sở dữ liệu đã được khởi tạo không tự động cập nhật
thông tin xác thực cơ sở dữ liệu hiện có.

## 11. Xử lý sự cố

### Docker Desktop không phát hiện hỗ trợ ảo hóa

**Triệu chứng**

Docker Desktop hiển thị:

```text
Virtualization support not detected
```

**Chẩn đoán**

Mở Windows Task Manager và chọn Performance > CPU.

Kiểm tra trạng thái Virtualization.

**Cách khắc phục**

Nếu ảo hóa đang bị tắt, bật thiết lập ảo hóa phần cứng
tương ứng trong BIOS hoặc UEFI.

Khởi động lại Windows và Docker Desktop.

**Xác minh**

```powershell
docker info --format '{{.ServerVersion}}'
docker run --rm hello-world
```

Nếu container kiểm thử chạy thành công,
Docker Engine đã hoạt động.

### BookStack hiển thị lỗi không xác định

**Triệu chứng**

Trình duyệt hiển thị:

```text
An unknown error occurred
```

**Chẩn đoán**

Kiểm tra nhật ký lỗi ứng dụng:

```powershell
docker exec bookstack tail -n 60 /config/log/bookstack/laravel.log
```

Nếu nhật ký chứa thông báo:

```text
Unsupported cipher or incorrect key length
```

Kiểm tra định dạng khóa ứng dụng mà không
hiển thị giá trị bí mật:

```powershell
$key = (Get-Content .env |
    Where-Object { $_ -match '^APP_KEY=' }) -replace '^APP_KEY=', ''

Write-Host "Has base64 prefix:" ($key.StartsWith("base64:"))
Write-Host "Key length:" $key.Length
```

Đối với khóa 32 byte được mã hóa Base64 trong
hệ thống này, độ dài chuỗi mong đợi là 51 ký tự,
bao gồm tiền tố.

Trong sự cố đã kiểm thử, khóa có độ dài 44 ký tự
và thiếu tiền tố `base64:`.

**Cách khắc phục**

Đối với hệ thống mới gặp đúng sự cố này,
xác nhận giá trị Base64 hiện có giải mã thành
32 byte trước khi bổ sung tiền tố bị thiếu.

Tạo lại container BookStack:

```powershell
docker compose up -d --no-deps --force-recreate bookstack
```

**Xác minh**

Mở BookStack và xác nhận màn hình đăng nhập
cũng như quá trình xác thực quản trị viên hoạt động.

Không thay thế khóa ứng dụng của hệ thống hiện có
mà chưa đánh giá ảnh hưởng đối với dữ liệu đã mã hóa.

### Kết nối cơ sở dữ liệu thất bại

Kiểm tra các giá trị cấu hình sau:

- DB_HOST khớp với tên dịch vụ MariaDB.
- DB_PORT khớp với cổng nội bộ của cơ sở dữ liệu.
- Tên cơ sở dữ liệu khớp nhau.
- Tên tài khoản cơ sở dữ liệu khớp nhau.
- Mật khẩu cơ sở dữ liệu khớp nhau.
- Container MariaDB đã hoàn thành quá trình khởi tạo.

Kiểm tra nhật ký của cả hai container để xác định
lỗi kết nối cơ sở dữ liệu cụ thể.

Tình huống này không xảy ra trong quá trình
triển khai đã ghi nhận.

## 12. Tái lập các phiên bản image đã kiểm thử

Quá trình triển khai ban đầu sử dụng các image tag
`latest` khả dụng vào ngày 07/12/2026.

Do tag `latest` có thể thay đổi, hãy ghi nhận
repository digest của mỗi image đã triển khai:

```powershell
docker image inspect lscr.io/linuxserver/bookstack:latest --format '{{json .RepoDigests}}'

docker image inspect lscr.io/linuxserver/mariadb:latest --format '{{json .RepoDigests}}'
```

Các image references đã ghi nhận:

**BookStack**

```text
lscr.io/linuxserver/bookstack@sha256:b78cfdc9035b4edc0195901fdf655591ddfce7245ebd5e282af5fdbef2fe1220
```

**MariaDB**

```text
lscr.io/linuxserver/mariadb@sha256:86d717f66b8319b6505aaf7864aac806959f2689a2aba70c85639a073eb6c5e7
```

Để sử dụng đúng các images này, thay thế các giá trị
image tương ứng trong `compose.yaml` bằng các digest
đã ghi nhận.

Việc tái lập toàn bộ quy trình triển khai mới bằng
các image digest này chưa được kiểm thử độc lập.

Việc cố định image theo digest cải thiện khả năng
tái lập môi trường nhưng không tự động cung cấp
các bản cập nhật bảo mật.

## 13. Lưu ý bảo mật

Đối với môi trường triển khai local:

- Thay đổi mật khẩu quản trị viên mặc định.
- Bảo vệ khóa ứng dụng.
- Bảo vệ thông tin xác thực cơ sở dữ liệu.
- Không đưa tệp .env lên repository công khai.
- Không công bố cổng cơ sở dữ liệu ra máy chủ.
- Giới hạn quyền truy cập ứng dụng qua localhost.
- Tắt truy cập công khai khi không cần thiết.
- Lưu giữ bản sao lưu ứng dụng và cơ sở dữ liệu.

Trước khi sử dụng BookStack trong môi trường
vận hành thực tế, cần đánh giá:

- Cấu hình HTTPS và reverse proxy.
- Giới hạn truy cập mạng.
- Yêu cầu xác thực.
- Kiểm soát truy cập dựa trên vai trò.
- Quản lý thông tin bí mật.
- Sao lưu và phục hồi sau sự cố nghiêm trọng.
- Cập nhật bảo mật và bảo trì.
- Giám sát và ghi nhật ký.

Các yêu cầu vận hành thực tế này nằm ngoài
phạm vi hướng dẫn.

## 14. Kết quả xác minh và giới hạn

Quá trình triển khai được kiểm thử thủ công
trên Windows với BookStack v26.09.3 và
MariaDB 11.8.10.

Các kết quả đã được xác minh:

- Thực thi Docker container.
- Khởi tạo ứng dụng và cơ sở dữ liệu.
- Truy cập ứng dụng trên localhost.
- Xác thực quản trị viên.
- Khắc phục lỗi mã hóa ứng dụng.
- Lưu giữ dữ liệu trang qua quá trình tạo lại container.

Hướng dẫn bổ sung bước kiểm tra khóa ứng dụng
để ngăn ngừa lỗi cấu hình đã gặp trong quá trình
kiểm thử.

Quy trình kiểm tra khóa được sửa đổi này cần
được thực thi kiểm chứng riêng.

Triển khai production, HTTPS và kiểm thử bảo mật
toàn diện chưa được xác minh.

Sao lưu và phục hồi không được kiểm thử như
một phần của quy trình triển khai ban đầu.

Xem [Deployment Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/deployment-verification-log.md)
để tham khảo môi trường kiểm thử, kết quả và
bằng chứng xử lý sự cố.

Xem [Back Up and Restore BookStack](../../administration/backup-and-restore.md)
để biết quy trình sao lưu và phục hồi được thực hiện
riêng trong dự án.

## 15. Tài liệu tham khảo

- [BookStack Installation Documentation](https://www.bookstackapp.com/docs/admin/installation/)
- [LinuxServer.io BookStack Image](https://docs.linuxserver.io/images/docker-bookstack/)
- [LinuxServer.io MariaDB Image](https://docs.linuxserver.io/images/docker-mariadb/)
- [Docker Desktop Installation on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Compose CLI Reference](https://docs.docker.com/reference/cli/docker/compose/)
- [Bảng thuật ngữ Anh – Việt](../../reference/bilingual-glossary.md)
