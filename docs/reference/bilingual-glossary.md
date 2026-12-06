
# English–Vietnamese Terminology Glossary

## Purpose

This glossary establishes consistent English and
Vietnamese terminology for the BookStack
Technical Documentation project.

Use the preferred terms when writing, translating,
reviewing, and maintaining documentation.

The Vietnamese equivalents are project-specific
translation conventions, not official BookStack
localization strings.

## 1. Content Management

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Knowledge base | Kho tri thức | An organized collection of information and documentation. |
| Shelf | Kệ sách | A content type used to group related books. |
| Book | Sách | A collection of pages and optional chapters. |
| Chapter | Chương | A grouping of related pages within a book. |
| Page | Trang | An individual item containing documentation. |
| Content hierarchy | Cấu trúc phân cấp nội dung | Relationships between content types. |
| Content owner | Chủ sở hữu nội dung | The user assigned ownership of a content item. |
| Breadcrumb | Đường dẫn điều hướng | A navigation element showing the current content location. |
| Page editor | Trình soạn thảo trang | An interface for creating or modifying page content. |
| Draft | Bản nháp | Content that has not been published. |
| Publish | Xuất bản | Make documentation available to its intended audience. |
| Attachment | Tệp đính kèm | A file associated with a content item. |
| Tag | Thẻ | Metadata used to classify or identify content. |
| Search query | Truy vấn tìm kiếm | Text entered to retrieve matching content. |
| Search result | Kết quả tìm kiếm | A content item returned by a search. |
| Content excerpt | Đoạn trích nội dung | A portion of content displayed as a preview. |

## 2. Revision Management

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Revision | Phiên bản chỉnh sửa | A recorded state of page content. |
| Revision history | Lịch sử chỉnh sửa | A collection of available page revisions. |
| Current version | Phiên bản hiện tại | The active version of a page. |
| Historical revision | Phiên bản chỉnh sửa trước đó | An earlier recorded state of a page. |
| Preview | Xem trước | View content before applying or publishing changes. |
| Compare changes | So sánh thay đổi | Inspect differences between recorded content states. |
| Restore a revision | Khôi phục phiên bản chỉnh sửa | Recover page content from an earlier revision. |
| Changelog | Nhật ký thay đổi | A record describing changes. |
| Revision retention | Lưu giữ phiên bản chỉnh sửa | The preservation of historical revisions. |
| Metadata | Siêu dữ liệu | Information describing a content item or record. |

## 3. Authentication and Access Control

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Authentication | Xác thực | Verification of a user's identity. |
| Authorization | Phân quyền | Determination of permitted actions and access. |
| Access control | Kiểm soát truy cập | Mechanisms that regulate access to resources. |
| User account | Tài khoản người dùng | An individual identity used to access the system. |
| Administrator | Quản trị viên | A user responsible for system administration. |
| Role | Vai trò | A collection of permissions assigned to users. |
| Permission | Quyền | Authorization to perform a specific action. |
| Role-based access control (RBAC) | Kiểm soát truy cập dựa trên vai trò | An access control model based on assigned roles. |
| System permissions | Quyền hệ thống | Permissions governing application-wide capabilities. |
| Asset permissions | Quyền đối với nội dung | Default permissions governing content operations. |
| Content-level permissions | Quyền ở cấp nội dung | Permissions configured for specific content items. |
| Permission inheritance | Kế thừa quyền | Application of parent-level permissions to descendant content. |
| Permission override | Ghi đè quyền | A rule that changes otherwise applicable permissions. |
| Read-only access | Quyền chỉ đọc | Access that permits reading but not modification. |
| Least privilege | Đặc quyền tối thiểu | Granting only the access necessary for a task. |
| Public access | Truy cập công khai | Access available to unauthenticated visitors. |
| Credentials | Thông tin xác thực | Information used to authenticate an identity. |
| Access denied | Truy cập bị từ chối | A result indicating insufficient permission. |
| Multi-factor authentication (MFA) | Xác thực đa yếu tố | Authentication using multiple verification factors. |

## 4. Deployment and Infrastructure

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Deployment | Triển khai | Making an application operational in an environment. |
| Instance | Phiên bản chạy độc lập | A separately running installation of an application. |
| Container | Container | An isolated execution environment for an application. |
| Container image | Image container | A packaged template used to create containers. |
| Docker Engine | Docker Engine | The technology responsible for running containers. |
| Docker Compose | Docker Compose | A tool for defining and managing multi-container applications. |
| Environment variable | Biến môi trường | A named value supplied to an application environment. |
| Configuration file | Tệp cấu hình | A file containing application or system settings. |
| Persistent storage | Bộ lưu trữ bền vững | Storage that preserves data beyond a process or container lifecycle. |
| Named volume | Volume có tên | Docker-managed storage identified by a name. |
| Bind mount | Gắn kết thư mục hoặc tệp | Mapping a host path into a container. |
| Port mapping | Ánh xạ cổng | Mapping a host port to a container port. |
| Image tag | Thẻ image | A label used to identify an image reference. |
| Image digest | Mã định danh nội dung image | A cryptographic identifier for image content. |
| Database migration | Chuyển đổi cấu trúc cơ sở dữ liệu | A controlled change to database structure or data. |
| Relational database | Cơ sở dữ liệu quan hệ | A database that organizes data using relational structures. |
| Application key | Khóa ứng dụng | A secret used for application encryption and related security functions. |
| Virtualization | Ảo hóa | Technology that supports virtual computing environments. |
| Production environment | Môi trường vận hành thực tế | An environment used to deliver operational services. |
| Test environment | Môi trường kiểm thử | An environment used to validate system behavior. |

## 5. Backup and Recovery

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Backup | Sao lưu | Creating a copy of data for future recovery. |
| Backup archive | Tệp lưu trữ sao lưu | An archive containing backed-up data. |
| Cold backup | Sao lưu ngoại tuyến | A backup created while relevant services are stopped. |
| Physical backup | Sao lưu vật lý | A backup of underlying data files. |
| Logical backup | Sao lưu logic | A backup representing database objects and records in a logical format. |
| Restore | Khôi phục | Reconstructing data from a backup or earlier state. |
| Recovery | Phục hồi | Returning a system or its data to an operational state. |
| Recovery instance | Instance phục hồi | A separate application installation used to restore and verify data. |
| Checksum | Mã kiểm tra tính toàn vẹn | A calculated value used to detect data changes. |
| Data integrity | Tính toàn vẹn dữ liệu | The preservation of data accuracy and consistency. |
| Data persistence | Khả năng lưu giữ dữ liệu | The continued availability of data beyond a component lifecycle. |
| Retention policy | Chính sách lưu giữ | Rules defining how long data or backups are preserved. |
| Recovery point objective (RPO) | Mục tiêu điểm phục hồi | The maximum acceptable data loss expressed in time. |
| Recovery time objective (RTO) | Mục tiêu thời gian phục hồi | The target time for restoring service. |
| Downtime | Thời gian gián đoạn dịch vụ | A period during which a service is unavailable. |

## 6. Troubleshooting and Verification

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Troubleshooting | Chẩn đoán và xử lý sự cố | Identifying and resolving technical problems. |
| Symptom | Triệu chứng | An observable indication of a problem. |
| Root cause | Nguyên nhân gốc rễ | The underlying cause of an issue. |
| Diagnosis | Chẩn đoán | Investigation to identify the cause of a problem. |
| Error message | Thông báo lỗi | Information displayed when an operation fails. |
| Application log | Nhật ký ứng dụng | Recorded application events and diagnostic information. |
| Stack trace | Dấu vết ngăn xếp | Diagnostic information showing function calls associated with an error. |
| Workaround | Giải pháp tạm thời | An alternative method used to avoid an unresolved problem. |
| Resolution | Cách khắc phục | An action that addresses an identified issue. |
| Test case | Trường hợp kiểm thử | A defined test used to evaluate system behavior. |
| Expected result | Kết quả mong đợi | The intended outcome of an operation. |
| Actual result | Kết quả thực tế | The outcome observed during execution. |
| Technical verification | Xác minh kỹ thuật | Checking technical claims against evidence. |
| Regression testing | Kiểm thử hồi quy | Testing whether changes have affected previously working behavior. |
| Reproduce | Tái hiện | Repeat the conditions or actions that produce an observed result. |
| Technical limitation | Giới hạn kỹ thuật | A restriction affecting functionality or applicability. |

## 7. Technical Writing and Documentation

| English term | Preferred Vietnamese term | Definition |
| --- | --- | --- |
| Technical documentation | Tài liệu kỹ thuật | Information supporting the understanding and use of technical products. |
| Target audience | Đối tượng người đọc | The intended users of a document. |
| Audience analysis | Phân tích người đọc | Identifying reader characteristics, goals, and information needs. |
| User guide | Hướng dẫn sử dụng | Documentation supporting user tasks. |
| Administration manual | Sổ tay quản trị | Documentation supporting system administration. |
| Getting started guide | Hướng dẫn bắt đầu | Documentation introducing essential concepts and initial tasks. |
| How-to guide | Hướng dẫn thực hiện | Documentation explaining how to complete a specific task. |
| Conceptual documentation | Tài liệu khái niệm | Documentation explaining concepts and relationships. |
| Reference documentation | Tài liệu tham chiếu | Structured information intended for lookup. |
| Deployment guide | Hướng dẫn triển khai | Documentation explaining how to deploy an application. |
| Release notes | Ghi chú phát hành | Documentation explaining changes in a product release. |
| Migration guide | Hướng dẫn chuyển đổi | Documentation supporting transitions between systems or versions. |
| Prerequisites | Điều kiện tiên quyết | Requirements that must be satisfied before a task. |
| Procedure | Quy trình thao tác | An ordered set of actions for completing a task. |
| User interface (UI) | Giao diện người dùng | The interface through which users interact with a system. |
| Style guide | Quy chuẩn biên soạn | Rules governing documentation language, structure, and formatting. |
| Terminology | Hệ thuật ngữ | Specialized terms used within a domain. |
| Glossary | Bảng thuật ngữ | A collection of terms and definitions. |
| Subject matter expert (SME) | Chuyên gia nghiệp vụ hoặc kỹ thuật | A person with specialized knowledge relevant to the documentation. |
| Technical review | Rà soát kỹ thuật | Evaluation of technical accuracy and completeness. |
| Editorial review | Rà soát biên tập | Evaluation of language, clarity, consistency, and structure. |
| Usability testing | Kiểm thử khả năng sử dụng | Evaluation of how effectively users complete tasks. |
| Acceptance criteria | Tiêu chí nghiệm thu | Conditions required for a deliverable to be accepted. |
| Friction log | Nhật ký trở ngại | A record of observations and difficulties during user tasks. |
| Version control | Quản lý phiên bản | Tracking and managing changes to files or content. |

## 8. Translation Rules

### Preserve Product Names

Do not translate established product and
technology names, including:

- BookStack
- Docker
- Docker Compose
- MariaDB
- PowerShell
- Git
- GitHub
- MkDocs
- WSL

### Preserve Interface Labels

Keep exact interface labels in English when
documenting the English BookStack interface.

Correct:

    Chọn Settings > Users.

Avoid replacing interface labels with Vietnamese
translations that do not appear on the interface.

### Preserve Technical Identifiers

Do not translate:

- Commands.
- File names.
- File paths.
- URLs.
- Environment variables.
- Configuration keys.
- Container names.
- Code identifiers.

Examples:

    APP_KEY
    DB_PASSWORD
    compose.yaml
    docker compose up -d

### Preserve Error Messages

Keep the original error message available
for troubleshooting and searching.

Provide a Vietnamese explanation when necessary.

Example:

    Unsupported cipher or incorrect key length.

    Giải thích: Thuật toán mã hóa hoặc độ dài
    khóa mã hóa không hợp lệ.

### Introduce Abbreviations

Define abbreviations on their first use
when the intended audience may be unfamiliar
with them.

Example:

    Kiểm soát truy cập dựa trên vai trò
    (Role-Based Access Control — RBAC).

### Distinguish Similar Terms

| Terms | Translation distinction |
| --- | --- |
| Authentication / Authorization | Xác thực / Phân quyền |
| Backup / Restore / Recovery | Sao lưu / Khôi phục / Phục hồi |
| Product version / Page revision | Phiên bản sản phẩm / Phiên bản chỉnh sửa |
| Deployment / Installation | Triển khai / Cài đặt |
| Error / Warning | Lỗi / Cảnh báo |
| Role / Permission | Vai trò / Quyền |
| Changelog / Release notes | Nhật ký thay đổi / Ghi chú phát hành |

## 9. Glossary Maintenance

When adding or changing terminology:

1. Identify the technical concept.
2. Review relevant product documentation.
3. Check existing glossary entries.
4. Select the preferred translation.
5. Review the term in its documentation context.
6. Update affected English and Vietnamese documents.
7. Record substantial terminology changes in Git.

Avoid introducing multiple Vietnamese terms
for the same concept without a documented reason.

## 10. Related Documentation

- [Audience Analysis](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/research/audience-analysis.md)
- [Documentation Plan](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/research/documentation-plan.md)
- [BookStack Official Documentation](https://www.bookstackapp.com/docs/)
