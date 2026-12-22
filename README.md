# DocStudio – Mockup UI (CodePulse)

**Live (GitHub Pages):** https://dnq98.github.io/docstudio-mockup/

Mockup tương tác chức năng **DocStudio** trên CodePulse: kho nghiệp vụ có phiên bản; sinh BRD, SRS, test case, script automation từ kho, có duyệt và truy vết.

## Các màn hình (tab) – mở `index.html#<tab>`
| Tab | Anchor | Nội dung |
|---|---|---|
| Kho nghiệp vụ | `#kho` | Cây Module → Chức năng → Quy tắc (Rx/AC) của phiên bản hiện hành, tìm mục, lịch sử phiên bản |
| Import | `#import` | Import nghiệp vụ mới (file/ảnh, link, văn bản dán, ghi chú cho AI), danh sách các lần import |
| Tài liệu | `#tailieu` | Sinh BRD / SRS / Test case / Script automation theo phạm vi; danh sách tài liệu (Nháp / Đã duyệt) |
| Truy vết | `#truyvet` | Ma trận Mục nghiệp vụ × BRD / SRS / Test case / Automation, lọc quy tắc chưa có test case |
| Cấu hình | `#cauhinh` | Repo automation (repo, framework, command .claude, nhánh MR), Mẫu BRD, Mẫu SRS |

Một file `index.html` duy nhất, không cần build. Dữ liệu mẫu lấy từ dự án OMICX-TESTER (v1).
