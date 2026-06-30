# BÀI TẬP 2: Tối ưu hóa Prompt Đặc tả Yêu cầu Chức năng

## 1. Prompt tối ưu

```text
Vai trò: Bạn là System Analyst có kinh nghiệm phân tích yêu cầu hệ thống thương mại điện tử và bảo mật xác thực JWT/RBAC.

Mục tiêu: Soạn tài liệu Functional Requirements cho module Đăng nhập của dự án Shop AI, bảo đảm yêu cầu rõ ràng, có thể kiểm thử và xử lý đầy đủ các trường hợp ngoại lệ.

Ngữ cảnh: Shop AI dùng JWT để xác thực phiên làm việc và RBAC để phân quyền. Người dùng đăng nhập bằng tên đăng nhập/email và mật khẩu. Sau khi xác thực thành công, hệ thống cấp JWT chứa thông tin định danh và vai trò; các API được bảo vệ phải kiểm tra token và quyền truy cập.

Ràng buộc: Không mô tả thiết kế giao diện hoặc mã nguồn. Mỗi yêu cầu phải nêu điều kiện, xử lý và kết quả. Bắt buộc đặc tả rõ: (1) khi người dùng nhập sai mật khẩu quá 5 lần, (2) khi JWT hết hạn trong phiên làm việc, (3) khi tài khoản Inactive cố đăng nhập. Không được cấp JWT cho đăng nhập thất bại hoặc tài khoản Inactive; không được tiết lộ mật khẩu hay dữ liệu nhạy cảm.

Định dạng: Viết bằng tiếng Việt, dạng bảng gồm các cột Mã yêu cầu, Yêu cầu chức năng và Kết quả/ngoại lệ. Bao gồm các nhóm: đăng nhập thành công, xác thực JWT, phân quyền RBAC và xử lý ngoại lệ.
```

## 2. Functional Requirements do AI sinh ra

```text
| Mã yêu cầu | Yêu cầu chức năng | Kết quả/ngoại lệ |
|---|---|---|
| FR-01 | Hệ thống cho phép người dùng đăng nhập bằng tên đăng nhập/email và mật khẩu hợp lệ. | Nếu thông tin đúng và tài khoản Active, hệ thống xác thực thành công. |
| FR-02 | Sau khi đăng nhập thành công, hệ thống cấp JWT chứa định danh người dùng, vai trò và thời điểm hết hạn. | Không đưa mật khẩu hoặc dữ liệu nhạy cảm vào JWT. |
| FR-03 | Các API được bảo vệ phải kiểm tra JWT trước khi xử lý yêu cầu. | JWT thiếu, sai định dạng hoặc sai chữ ký bị từ chối với mã 401 Unauthorized. |
| FR-04 | Hệ thống phải kiểm tra vai trò/quyền RBAC của người dùng đối với API được gọi. | JWT hợp lệ nhưng không đủ quyền bị từ chối với mã 403 Forbidden. |
| FR-05 | Mỗi lần nhập sai mật khẩu, hệ thống ghi nhận số lần đăng nhập thất bại liên tiếp của tài khoản. | Nếu số lần sai vượt quá 5, hệ thống khóa tạm thời tài khoản theo chính sách cấu hình, không cấp JWT và ghi nhận sự kiện. |
| FR-06 | Khi người dùng đăng nhập thành công, hệ thống xóa bộ đếm số lần đăng nhập sai liên tiếp. | Phiên đăng nhập tiếp tục theo FR-02. |
| FR-07 | Khi JWT hết hạn trong lúc phiên làm việc đang diễn ra, hệ thống không cho phép sử dụng token đó cho các API được bảo vệ. | Trả mã 401 Unauthorized với trạng thái token hết hạn và yêu cầu người dùng đăng nhập lại để nhận JWT mới. |
| FR-08 | Hệ thống phải kiểm tra trạng thái tài khoản trước khi xác thực thành công. | Tài khoản Inactive bị từ chối đăng nhập, không cấp JWT/quyền truy cập và ghi nhận sự kiện. |
| FR-09 | Thông báo lỗi đăng nhập không được làm lộ mật khẩu hoặc thông tin nhạy cảm. | Trả thông báo phù hợp theo chính sách bảo mật của hệ thống. |
```
