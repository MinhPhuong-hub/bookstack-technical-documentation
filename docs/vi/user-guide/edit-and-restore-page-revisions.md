
# Chỉnh sửa và khôi phục phiên bản chỉnh sửa của trang

[Xem bản tiếng Anh](../../user-guide/edit-and-restore-page-revisions.md)

BookStack lưu giữ các phiên bản chỉnh sửa của trang,
giúp bạn xem lại những thay đổi và khôi phục nội dung
từ các phiên bản trước đó.

Hướng dẫn này trình bày cách chỉnh sửa trang, xem lịch
sử chỉnh sửa, so sánh thay đổi và khôi phục phiên bản cũ.

## Điều kiện tiên quyết

Trước khi bắt đầu, hãy đảm bảo bạn có:

- Quyền truy cập vào hệ thống BookStack.
- Một trang đã được tạo.
- Quyền chỉnh sửa trang.
- Quyền truy cập và khôi phục phiên bản chỉnh sửa.

Các thao tác khả dụng phụ thuộc vào quyền được cấp
cho tài khoản của bạn.

## 1. Chỉnh sửa trang

1. Mở trang cần cập nhật.
2. Chọn **Edit** trong bảng Actions.
3. Chỉnh sửa nội dung trong trình soạn thảo trang.
4. Lưu trang.

BookStack hiển thị nội dung đã cập nhật và ghi nhận
một phiên bản chỉnh sửa mới.

Kiểm tra số phiên bản trong bảng Details để xác minh
thay đổi đã được ghi nhận.

## 2. Xem lịch sử chỉnh sửa

1. Mở trang cần kiểm tra.
2. Chọn **Revisions** trong bảng Actions.

Màn hình Page Revisions hiển thị các phiên bản chỉnh sửa
hiện có và thông tin tương ứng.

| Thông tin | Mô tả |
| --- | --- |
| Revision number | Số thứ tự của phiên bản trong lịch sử chỉnh sửa. |
| Page Name / Editor Type | Tên trang và loại trình soạn thảo được sử dụng. |
| Created By / Revision Date | Người tạo và thời điểm tạo phiên bản. |
| Changelog | Mô tả thay đổi, nếu có. |
| Current Version | Xác định phiên bản hiện tại của trang. |

Tùy thuộc vào quyền truy cập và phiên bản được chọn,
các thao tác sau có thể khả dụng:

| Thao tác | Mục đích |
| --- | --- |
| Changes | Kiểm tra những thay đổi về nội dung. |
| Preview | Xem trước phiên bản cũ mà không khôi phục. |
| Restore | Khôi phục nội dung từ phiên bản cũ. |
| Delete | Xóa một phiên bản chỉnh sửa trước đó. |

## 3. So sánh thay đổi

Sử dụng chức năng so sánh để kiểm tra những thay đổi
được thực hiện trong quá trình cập nhật trang.

1. Mở **Revisions**.
2. Tìm phiên bản cần kiểm tra.
3. Chọn **Changes**, nếu thao tác này khả dụng.
4. Kiểm tra nội dung được đánh dấu.

Nội dung được bổ sung sẽ được đánh dấu bằng màu xanh lá.

Ví dụ, nếu một phần hướng dẫn xử lý sự cố được thêm
vào trang, màn hình so sánh sẽ làm nổi bật phần văn bản mới.

Sử dụng số phiên bản trong bảng Page Revisions để xác định
phiên bản cần kiểm tra.

Số hiển thị trên URL hoặc đường dẫn điều hướng có thể khác
với số phiên bản trong bảng.

## 4. Xem trước phiên bản cũ

Xem trước phiên bản trước khi khôi phục để xác nhận
phiên bản đó chứa nội dung cần thiết.

1. Mở **Revisions**.
2. Tìm phiên bản chỉnh sửa trước đó.
3. Chọn **Preview**.
4. Kiểm tra nội dung trang.
5. Quay lại màn hình Page Revisions.

Xác nhận rằng phiên bản được chọn chứa thông tin
bạn muốn khôi phục.

## 5. Khôi phục phiên bản cũ

Thao tác khôi phục thay thế nội dung hiện tại của trang
bằng nội dung từ phiên bản được chọn, đồng thời ghi nhận
một phiên bản chỉnh sửa mới.

Trước khi khôi phục, hãy kiểm tra nội dung cũ để tránh
vô tình thay thế những thay đổi còn hữu ích.

1. Mở **Revisions**.
2. Tìm phiên bản cần khôi phục.
3. Chọn **Preview** để kiểm tra nội dung.
4. Quay lại màn hình Page Revisions.
5. Chọn **Restore** tại phiên bản cần khôi phục.
6. Hoàn thành bước xác nhận nếu hệ thống yêu cầu.
7. Kiểm tra nội dung trang sau khi khôi phục.

Trang sẽ hiển thị nội dung đã được khôi phục.

Kiểm tra bảng Details và lịch sử chỉnh sửa để xác minh
một phiên bản mới đã được ghi nhận.

## 6. Hiểu cơ chế khôi phục

Giả sử một trang có lịch sử chỉnh sửa như sau:

| Phiên bản | Nội dung |
| --- | --- |
| #1 | Hướng dẫn cài đặt ban đầu. |
| #2 | Hướng dẫn cài đặt được bổ sung phần xử lý sự cố. |

Khi khôi phục Revision #1, BookStack tạo một phiên bản
mới chứa nội dung ban đầu.

    Revision #1: Nội dung ban đầu
         |
         v
    Revision #2: Nội dung đã cập nhật
         |
         | Khôi phục Revision #1
         v
    Revision #3: Nội dung ban đầu được khôi phục

Sau khi khôi phục, Revision #3 trở thành phiên bản hiện tại.

Thao tác khôi phục không đặt lại số phiên bản về số
của phiên bản cũ được chọn.

Trong trường hợp đã kiểm thử, Revision #1 và Revision #2
vẫn tồn tại trong lịch sử chỉnh sửa sau khi khôi phục.

## 7. Xác minh kết quả khôi phục

Sau khi khôi phục:

1. Xác nhận trang hiển thị đúng nội dung mong muốn.
2. Mở **Revisions**.
3. Tìm phiên bản mới.
4. Xác nhận phiên bản được đánh dấu **Current Version**.
5. Kiểm tra Changelog để xem thông tin khôi phục.

Nếu khôi phục nhầm nội dung, hãy tìm và xem trước
phiên bản cần thiết trước khi thực hiện lại thao tác.

## Giới hạn của lịch sử chỉnh sửa

Lịch sử chỉnh sửa không phải là một hệ thống sao lưu
dữ liệu lâu dài.

- Quyền truy cập phiên bản cũ phụ thuộc vào quyền
  của người dùng.
- Các phiên bản cũ có thể tự động bị xóa tùy theo
  cấu hình hệ thống.
- Không thể khôi phục một phiên bản không còn tồn tại
  thông qua màn hình Page Revisions.

Để phục hồi dữ liệu ở cấp hệ thống, hãy liên hệ
quản trị viên BookStack.

## Xử lý sự cố

### Không tìm thấy thao tác Revisions

Tài khoản của bạn có thể chưa được cấp quyền
truy cập lịch sử chỉnh sửa.

Liên hệ quản trị viên để kiểm tra quyền truy cập.

### Không tìm thấy phiên bản cần khôi phục

Phiên bản đó có thể đã bị xóa thủ công hoặc bị xóa
theo chính sách lưu giữ được cấu hình.

Liên hệ quản trị viên để xác định liệu còn phương án
phục hồi nào khác hay không.

### Số phiên bản tăng sau khi khôi phục

Đây là hành vi dự kiến của hệ thống.

BookStack ghi nhận nội dung được khôi phục dưới dạng
một phiên bản chỉnh sửa mới.

### Nội dung sau khi khôi phục không chính xác

Kiểm tra các phiên bản cũ bằng **Preview**, xác định
nội dung cần thiết và khôi phục phiên bản phù hợp.

## Tài liệu tham khảo

- [Roles and Permissions](https://www.bookstackapp.com/docs/user/roles-and-permissions/)
- [Revision Limit Configuration](https://www.bookstackapp.com/docs/admin/other-config/#revision-limit)
- [Backup and Restore](https://www.bookstackapp.com/docs/admin/backup-restore/)
- [Bảng thuật ngữ Anh – Việt](../../reference/bilingual-glossary.md)
