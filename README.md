<p align="center"><img src="images/logo.svg" width="88" alt=""></p>
<h1 align="center">DB PDF Pro</h1>
<p align="center">Phần mềm xem, sửa và tổ chức PDF bằng tiếng Việt cho Windows.<br>Mọi việc chạy trên máy của bạn, tài liệu không bị gửi lên mạng.</p>
<p align="center"><b><a href="https://github.com/dongbuj/db-pdf-pro-releases/releases/latest">Tải bản mới nhất</a></b> · <a href="HUONG-DAN.md">Hướng dẫn</a> · <a href="#giá-bản-đầy-đủ">Giá</a> · <a href="#liên-hệ">Liên hệ</a></p>

![Cửa sổ chính của DB PDF Pro](images/chinh-sua.png)

## Tải và cài đặt

1. Mở [trang tải bản mới nhất](https://github.com/dongbuj/db-pdf-pro-releases/releases/latest).
2. Trong mục **Assets**, bấm tệp có tên kết thúc bằng `Setup_x64.exe`. Các tệp còn lại dành cho trình cập nhật.
3. Chạy tệp vừa tải và làm theo hướng dẫn. Không cần quyền quản trị.

**Yêu cầu:** Windows 10 hoặc 11, bản 64 bit, có Microsoft Edge WebView2 Runtime (Windows 11 có sẵn).

<details>
<summary>Windows hiện "Windows protected your PC"?</summary>

Bộ cài chưa có chứng thư trả phí của Windows nên có thể bị cảnh báo. Nếu tệp tải đúng từ trang này, bấm **More info** rồi **Run anyway**.

Muốn chắc chắn tệp không bị thay đổi, mở PowerShell tại thư mục tải về và chạy lệnh sau, thay tên tệp cho đúng:

```powershell
Get-FileHash .\DB_PDF_Pro_vX.Y.Z_Setup_x64.exe
```

Dãy mã nhận được phải giống trong tệp `.sha256` cùng phiên bản.

</details>

## Chức năng

| | Miễn phí | Đầy đủ |
|---|:-:|:-:|
| Mở và xem, nhiều tab, tìm chữ, in | ✅ | ✅ |
| Xoay, sắp xếp, thêm, xoá, gộp, tách trang | ✅ | ✅ |
| Bản nháp tự động, giữ bản trước khi lưu | ✅ | ✅ |
| Xuất ảnh PNG 150 DPI và văn bản TXT | ✅ | ✅ |
| Sửa chữ, bảng, ảnh và đối tượng có sẵn trong PDF | | ✅ |
| Thêm chữ và hình vào trang, lưu thành chữ thật chọn và chép được | | ✅ |
| Tô sáng, ghi chú, con dấu, chữ ký, ký số | | ✅ |
| Đặt mật khẩu, che nội dung mật, xoá metadata | | ✅ |
| Đóng và gỡ watermark, đầu trang, số trang | | ✅ |
| Nhận dạng chữ (OCR) tiếng Việt và tiếng Anh, không cần mạng | | ✅ |
| Chuyển PDF sang Word và Excel, ảnh 300 DPI, ảnh sang PDF, nén | | ✅ |
| Xử lý hàng loạt nhiều tệp | | ✅ |
| So sánh hai tệp PDF | | ✅ |
| Kiểm tra dấu hiệu tệp PDF đã bị chỉnh sửa | | ✅ |
| Đọc và sửa mã QR, mã vạch | | ✅ |
| Kiểm tra bộ chứng từ Booking, SI, B/L, Invoice, Packing list | | ✅ |
| Bảng tổng hợp nhiều booking, B/L ra Excel | | ✅ |

Máy mới được **dùng thử 7 ngày** đủ mọi chức năng, không cần thẻ thanh toán. Hết hạn thì phần mềm trở về bản Miễn phí, tài liệu vẫn mở được.

### So sánh hai bản PDF

![So sánh hai tệp PDF, các chỗ khác được đánh dấu](images/so-sanh.png)

### Kiểm tra bộ chứng từ xuất nhập khẩu

![Bảng đối chiếu Invoice, Packing list, Booking, SI và B/L](images/bo-chung-tu.png)

<sub>Tài liệu trong ảnh là dữ liệu mẫu.</sub>

## Giá bản Đầy đủ

| Gói | Giá |
|---|--:|
| 6 tháng (cho 1 máy) | **229.000đ** |
| 1 năm (cho 1 máy, thêm máy thứ hai 100.000đ) | **399.000đ** |
| Mua một lần (dùng mãi trên 2 máy, kèm 2 năm cập nhật) | **1.290.000đ** |
| Gia hạn cập nhật 2 năm (cho gói Mua một lần, không bắt buộc) | **490.000đ** |
| Công ty, 5–9 máy (mỗi máy một năm) | **339.000đ** |
| Công ty, từ 10 máy (mỗi máy một năm) | **299.000đ** |

Gói 6 tháng và 1 năm dùng trên một máy, gói 1 năm thêm được máy thứ hai. Gói Mua một lần dùng mãi trên hai máy của cùng một người: hết 2 năm cập nhật, phần mềm vẫn dùng bình thường. Đổi máy được cấp mã mới, giữ nguyên ngày hết hạn.

**Cách mua:** trong phần mềm, tạo tài khoản ở **Cài đặt → Tài khoản**, mở **Bản quyền**, bấm **Chép yêu cầu** và gửi cho người bán kèm gói muốn mua. Dán tin nhắn nhận được là dùng được ngay, không cần mạng.

## Cập nhật

- **Có mạng:** mở **Cài đặt → Thông tin phiên bản** và kiểm tra cập nhật. Bản cập nhật được kiểm tra chữ ký trước khi cài.
- **Máy không có mạng:** liên hệ người bán để nhận tệp cập nhật.
- **Đang dùng bản 1.9.11 trở về trước:** tải và cài tay một lần từ trang này. Tài khoản và cài đặt được giữ nguyên.

Những thay đổi của từng bản nằm ở [trang phát hành](https://github.com/dongbuj/db-pdf-pro-releases/releases).

## Riêng tư

- Không quảng cáo, không theo dõi, không tự gửi báo cáo lỗi.
- Phần mềm chỉ kết nối mạng để kiểm tra cập nhật và tải phông chữ, và hỏi bạn trước.

Đọc đầy đủ: [Quyền riêng tư](QUYEN-RIENG-TU.md) · [Điều khoản sử dụng](DIEU-KHOAN.md)

## Liên hệ

- **DonB**
- Điện thoại, Zalo: [076 808 3056](https://zalo.me/0768083056)
- Email: dongbuj@gmail.com

Khi báo lỗi, mở **Giới thiệu và chẩn đoán** trong phần mềm và bấm **Sao chép báo cáo**. Vui lòng không đăng tài liệu, mã kích hoạt hay thông tin cá nhân lên mục Issues, vì ai cũng xem được.

---

<sub>© 2026 DonB. Giữ mọi quyền. DB PDF Pro là phần mềm có bản quyền, kho này chỉ dùng để phát hành và không chứa mã nguồn. Không được sao chép, dịch ngược hoặc đưa mã chương trình vào công cụ AI để tạo sản phẩm tương tự, xem [Điều khoản sử dụng](DIEU-KHOAN.md). Giấy phép của các thư viện đi kèm xem trong phần mềm, mục Giới thiệu và chẩn đoán.</sub>
