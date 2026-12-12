---
layout: default
title: Chính sách quyền riêng tư của SmartPhoto
lang: vi
---

{% include langs.html kind="privacy" %}

# Chính sách quyền riêng tư của SmartPhoto

Ngày có hiệu lực: 13 tháng 12 năm 2026

SmartPhoto là ứng dụng sắp xếp, xem và chỉnh sửa ảnh trên Windows. Chính sách này giải thích cách SmartPhoto xử lý dữ liệu của bạn. Nếu có sự khác biệt giữa các phiên bản ngôn ngữ, phiên bản tiếng Trung giản thể sẽ được ưu tiên áp dụng.

## Tóm tắt

- Ảnh, khuôn mặt, địa điểm và kết quả nhận dạng chỉ được lưu trên máy tính của bạn và không được tải lên.
- Không có tài khoản, không thu thập số liệu thống kê sử dụng, không có quảng cáo.
- SmartPhoto chỉ kết nối mạng trong các trường hợp được liệt kê tại mục “Các tính năng sử dụng mạng” dưới đây, và không trường hợp nào gửi ảnh của bạn.

## Dữ liệu được lưu trên máy tính của bạn

SmartPhoto lưu các dữ liệu sau trên máy tính của bạn để sắp xếp và tìm kiếm ảnh:

- Chỉ mục ảnh: vị trí tệp, thời gian chụp, địa điểm, kích thước, v.v., cùng với ảnh thu nhỏ.
- Kết quả nhận dạng: văn bản trong ảnh, kết quả phân tích nội dung, các nhóm khuôn mặt và thú cưng, cùng với tên bạn đã đặt.
- Thao tác của bạn: mục yêu thích, album, lịch sử chỉnh sửa, cài đặt, v.v.

Các dữ liệu này được lưu trong thư mục dữ liệu của SmartPhoto (có thể mở tại “Cài đặt › Chẩn đoán”), không được ghi vào tệp ảnh và không được đưa kèm khi xuất hoặc chia sẻ ảnh. Đối với phiên bản cài đặt từ Microsoft Store, Windows sẽ xóa thư mục này khi gỡ cài đặt.

Bản thân các tệp ảnh vẫn nằm trong các thư mục bạn đã chọn. SmartPhoto chỉ thay đổi tệp ảnh khi bạn thực hiện các thao tác như chỉnh sửa, xóa, di chuyển; ảnh bị xóa trước tiên sẽ được chuyển vào “Đã xóa gần đây”.

**Nhận dạng khuôn mặt**: được thực hiện trên máy tính của bạn và có thể tắt tại “Cài đặt › Người và thú cưng”. Khi tắt, toàn bộ dữ liệu khuôn mặt, thú cưng và tên bạn đã đặt sẽ bị xóa. Ảnh trong album riêng tư không được nhận dạng.

**Album riêng tư**: ảnh được mã hóa rồi lưu trong thư mục bạn chọn (mặc định là “Tài liệu\SmartPhoto Private”). SmartPhoto không lưu mật khẩu của bạn; nếu quên mật khẩu mà không có khóa khôi phục thì không ai có thể mở được.

**Sao lưu**: chỉ ghi vào thư mục do chính bạn chọn.

## Các tính năng sử dụng mạng

SmartPhoto kết nối mạng trong các trường hợp sau. Ngoài các trường hợp này, việc sắp xếp, nhận dạng và chỉnh sửa của SmartPhoto đều được thực hiện trên máy tính và không cần mạng.

| Tính năng | Dịch vụ được kết nối | Nội dung được gửi |
| --- | --- | --- |
| Tải xuống mô hình AI (Tìm theo nội dung, Tra cứu hình ảnh, Sửa khuyết điểm, Tách chủ thể, Tự động tô màu; khi bạn bật hoặc sử dụng lần đầu) | Hugging Face (huggingface.co) | Yêu cầu tải tệp thông thường. Không gửi ảnh. |
| Bản đồ trực tuyến (hỏi khi mở bản đồ lần đầu, có thể tắt trong cài đặt) | OpenFreeMap (tiles.openfreemap.org) | Khu vực bản đồ bạn đang xem. Không gửi ảnh, cũng không gửi vị trí của ảnh. |
| Nhận qua LocalSend (mặc định tắt) | Các thiết bị trong cùng mạng cục bộ | Chỉ nhận tệp do thiết bị khác gửi đến trong mạng cục bộ, không đi qua Internet. |
| Nhạc nền Spotify (chỉ khi bạn nhập Client ID của riêng mình và đăng nhập) | Spotify (accounts.spotify.com, api.spotify.com) | Thông tin đăng nhập do trang web của Spotify xử lý; SmartPhoto đọc các bài hát trong danh sách phát bạn chỉ định. Thông tin xác thực đăng nhập được lưu trong Trình quản lý Thông tin xác thực của Windows. |
| Mở trang web (ví dụ “Xem trên Wikipedia” của Tra cứu hình ảnh, trang tiện ích mở rộng trên Microsoft Store) | Trang web do trình duyệt của bạn mở | Do trình duyệt mở; áp dụng chính sách quyền riêng tư riêng của trang web đó. |

Khi kết nối với các dịch vụ trên, bên kia sẽ thấy địa chỉ IP của bạn và các thông tin tương tự như với mọi yêu cầu mạng thông thường; áp dụng chính sách quyền riêng tư riêng của từng dịch vụ.

## Những việc chúng tôi không làm

- Không tải lên ảnh, dữ liệu khuôn mặt hoặc thông tin vị trí.
- Không thu thập số liệu thống kê sử dụng hoặc báo cáo sự cố. Tệp crash.log được tạo khi xảy ra lỗi chỉ được lưu trên máy tính của bạn; chúng tôi chỉ thấy tệp này khi chính bạn gửi cho chúng tôi.
- Không hiển thị quảng cáo, không chia sẻ hoặc bán dữ liệu cho bên thứ ba.

## Microsoft Store

Khi cài đặt và cập nhật qua Microsoft Store, Microsoft xử lý dữ liệu liên quan (ví dụ lịch sử tải xuống và mua hàng) theo tuyên bố về quyền riêng tư của chính Microsoft; SmartPhoto không thể truy cập các dữ liệu này.

## Trẻ em

SmartPhoto không thu thập thông tin cá nhân của bất kỳ ai, kể cả trẻ em.

## Thay đổi chính sách này

Khi chính sách này thay đổi, chúng tôi sẽ cập nhật trang này và sửa ngày có hiệu lực.

## Liên hệ

Nếu có thắc mắc, vui lòng gửi email đến {{ site.support_email }}.
