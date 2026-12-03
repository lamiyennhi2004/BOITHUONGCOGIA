# Cập nhật bồi thường có giá

Trang web cập nhật file `BỒI_THƯỜNG_CÓ_GIÁ.xlsx` từ file **Bán hàng** (MISA eShop) và **Bảng kê hóa đơn**: tự thêm đơn bồi thường / khiếu nại / thất lạc / tráo hàng còn thiếu, loại đơn trùng, tra tên shop theo mã đơn. Mọi xử lý chạy ngay trong trình duyệt, file **không được gửi lên máy chủ nào**.

## Cách dùng

1. Mở `index.html` (hoặc link GitHub Pages) bằng **Chrome hoặc Edge** trên máy tính.
2. Bấm **Chọn thư mục**, chọn thư mục lớn chứa dữ liệu. Trang quét cả các thư mục con và hiện đường dẫn file tìm được trong từng ô:

   | Ô | Nhận theo tên file | Bắt buộc |
   |---|---|---|
   | Danh sách bồi thường cũ | có `BOI_THUONG` (phải có cột STT, Số chứng từ eShop, Phân loại) | không |
   | Bán hàng | có `Ban_hang` | có |
   | Bảng kê hóa đơn | có `Bang_ke` + `hoa_don` | có |
   | Tra tên shop Shopee | có `Shopee` + `Tonghop` hoặc `BaoCao` | không |
   | Tra tên shop TikTok | có `TIKTOK` + `don_hang` | không |

   Không phân biệt hoa thường, có dấu hay không dấu. Nếu một loại có nhiều bản, trang dùng bản sửa gần nhất. Bỏ qua file tạm `~$`, thư mục ẩn và các bản sao lưu `_sao_luu_`.
   Có thể bấm vào từng ô (hoặc kéo thả file vào) để chọn tay.
3. Bấm **Cập nhật danh sách**, xem kết quả và các cảnh báo.
4. Bấm **Ghi thẳng vào file gốc** (tự tạo bản sao lưu cạnh file gốc trước khi ghi) hoặc **Tải file mới về máy**.
5. Lần sau bấm **Dùng lại thư mục** là chạy tiếp; bấm **Quét lại** khi vừa thả file mới vào.

Trình duyệt khác (Safari, Firefox) dùng nút **Chọn thư mục (cách khác)**, kết quả sẽ được tải về máy.

### File đang mở / đang đồng bộ

File đang mở trong Excel hoặc OneDrive đang đồng bộ có thể không đọc được. Trang sẽ bỏ qua file đó, liệt kê trong mục "Bỏ qua … file không đọc được" và chạy tiếp với file khác. Đóng file (hoặc chờ đồng bộ xong) rồi bấm **Quét lại**. Khi ghi thẳng vào file gốc, file đó cũng cần đang đóng trong Excel.

## Quy tắc xử lý

- Loại trùng theo cột **Số chứng từ eShop** (KT-...). Đơn đã có trong file cũ giữ nguyên, không bị ghi đè. Sắp xếp ngày mới → cũ.
- Đơn được nhận là bồi thường khi **Ghi chú** trong Bảng kê có chữ khiếu nại, bồi thường, thất lạc hoặc tráo hàng. Phiếu tặng, xuất bù, bảo hành bị bỏ qua.
- **Tên shop** ưu tiên tra theo mã đơn trong file Shopee/TikTok; không tra được thì quy đổi từ cột Khách hàng của Bán hàng. Kết quả tra cứu được lưu trong trình duyệt, lần sau không cần nạp lại file lớn (có nút xoá).
- Tuỳ chọn **Sửa Tên shop của dòng cũ theo tra cứu**.
- File xuất ra giữ đúng mẫu: sheet "Bồi thường", Table1 kiểu TableStyleMedium13, font Times New Roman, cột Tổng tiền tô vàng chữ đỏ, cố định 4 dòng đầu + 3 cột đầu.

Muốn sửa bảng quy đổi tên shop, mở `index.html` và tìm `SHOP_MAP` / `SHOP_DISPLAY`.

## Đã kiểm tra

Chạy trang cũ và trang mới trên cùng bộ dữ liệu mẫu (4 kịch bản: làm mới từ đầu, cập nhật vào file cũ có/không có tra cứu, có bật sửa tên shop): file Excel xuất ra **giống từng byte** (trừ ngày tạo file). Đã thử quét thư mục lồng nhiều cấp, file bị khoá, dùng lại thư mục và ghi thẳng kèm sao lưu.

Thay đổi nhỏ so với bản cũ: bản cũ không tự nhận được file Bán hàng khi chọn thư mục (lỗi so tên), bản mới đã nhận đúng; bản sao lưu được ghi cạnh file gốc (kể cả khi file gốc nằm trong thư mục con).

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub, tải `index.html` và `README.md` lên.
2. Vào **Settings → Pages**, phần *Build and deployment* chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1-2 phút, link có dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

`index.html` đã gộp sẵn thư viện SheetJS 0.18.5 và ExcelJS 4.4.0, không cần mạng: mở trực tiếp file bằng Chrome/Edge cũng chạy được.
