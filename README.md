# DocStudio – Mockup UI (CodePulse)

**Live (GitHub Pages):** https://dnq98.github.io/docstudio-mockup/

Mockup tương tác chức năng **DocStudio** trên CodePulse: kho nghiệp vụ có phiên bản; sinh BRD, SRS, test case, script automation từ kho, có duyệt và truy vết.

## Các màn hình (tab) – mở `index.html#<tab>`
| Tab | Anchor | Nội dung |
|---|---|---|
| Kho nghiệp vụ | `#kho` | Toàn bộ cây Module → Chức năng → Quy tắc đã được QA lead duyệt, chọn bằng checkbox kiểu phân quyền (chọn hết / một phần). Member chọn mục rồi sinh BRD / SRS / Test case / Script ngay tại tab; mục chờ duyệt bị khoá. Có nút chuyển vai trò Member / QA Lead (QA Lead duyệt hoặc từ chối mục chờ). Badge cho biết mục đã có BRD/SRS/TC/Auto chưa |
| Import | `#import` | Thư viện nguồn theo cây Module → Chức năng (+ Chưa phân loại, Chung toàn dự án). 6 loại nguồn: Tài liệu thô, UI mockup, Trang UI, Code, Trang công khai, Ảnh chụp. Nguồn kế thừa từ module/dự án, AI đề xuất nơi gắn, Đưa vào kho → lần import → duyệt → kho phiên bản mới |
| Sinh tài liệu | `#tailieu` | B1 chọn một hoặc nhiều định dạng: BRD, SRS, Test case manual, Biên bản nghiệm thu. B2 chọn một hoặc nhiều chức năng trên cây (chỉ mục đã duyệt), chọn Gộp / Tách theo chức năng. Sinh xong mở drawer: tab từng tài liệu, sửa trực tiếp (định dạng chữ, thêm ca TC), Lưu nháp / Lưu & gửi duyệt; QA Lead Duyệt / Trả lại; tài liệu đã duyệt chỉ xem, sửa bằng bản nháp mới. Danh sách tài liệu lọc theo trạng thái |
| Truy vết | `#truyvet` | Ma trận Mục nghiệp vụ × BRD / SRS / Test case / Automation, lọc quy tắc chưa có test case |
| Cấu hình | `#cauhinh` | Repo automation (repo, framework, command .claude, nhánh MR), Mẫu BRD, Mẫu SRS |

Một file `index.html` duy nhất, không cần build. Dữ liệu mẫu lấy từ dự án OMICX-TESTER (v1).

> Dữ liệu mẫu: module Admin – Quản lý bảng giá lấy theo màn hình thật; chức năng của 4 module còn lại và 2 quy tắc chờ duyệt là dữ liệu minh hoạ.
