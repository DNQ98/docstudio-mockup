# DocStudio – Mockup UI (CodePulse)

**Live (GitHub Pages):** https://dnq98.github.io/docstudio-mockup/

Mockup tương tác chức năng **DocStudio** trên CodePulse: kho nghiệp vụ có phiên bản; sinh BRD, SRS, test case, script automation từ kho, có duyệt và truy vết.

## Các màn hình (tab) – mở `index.html#<tab>`
| Tab | Anchor | Nội dung |
|---|---|---|
| Kho nghiệp vụ | `#kho` | Thư viện **tài liệu đã duyệt** gom theo cây Module → Chức năng: BRD, SRS, Test case manual, Biên bản nghiệm thu. Lọc theo loại (có số lượng), tìm kiếm, ẩn chức năng chưa có tài liệu. Mỗi chức năng có nhãn loại đã có / ＋ để sinh loại còn thiếu (chuyển sang Sinh tài liệu đã chọn sẵn). Panel phải: tổng quan độ phủ theo loại, hoặc xem nhanh tài liệu (Mở đầy đủ, Xuất, Mở trong Testcase, Tạo bản nháp mới). Tài liệu gộp nhiều chức năng hiện dưới từng chức năng |
| Import | `#import` | Thư viện nguồn theo cây Module → Chức năng (+ Chưa phân loại, Chung toàn dự án). 6 loại nguồn: Tài liệu thô, UI mockup, Trang UI, Code, Trang công khai, Ảnh chụp. Nguồn kế thừa từ module/dự án, AI đề xuất nơi gắn, Đưa vào kho → lần import → duyệt → kho phiên bản mới |
| Sinh tài liệu | `#tailieu` | B1 chọn một hoặc nhiều định dạng: BRD, SRS, Test case manual, Biên bản nghiệm thu. B2 chọn một hoặc nhiều chức năng trên cây (chỉ mục đã duyệt), chọn Gộp / Tách theo chức năng. Sinh xong mở drawer: tab từng tài liệu, sửa trực tiếp (định dạng chữ, thêm ca TC), Lưu nháp / Lưu & gửi duyệt; QA Lead Duyệt / Trả lại; tài liệu đã duyệt chỉ xem, sửa bằng bản nháp mới. Danh sách tài liệu lọc theo trạng thái |
| Testcase (module CodePulse) | `#testcase` | Màn Testcase giả lập để thấy liên kết: Bộ = Module kho, Thư mục = Chức năng, mỗi ca có nhãn nguồn `DocStudio · R8 · kho v1` (bấm mở lại tài liệu nguồn), lọc theo Nguồn, cờ “sửa tay” / “cần test lại”. Tab Cần test lại (nghiệp vụ đổi), Baseline, Ma trận truy vết theo mục kho, Nhật ký thay đổi |
| Truy vết | `#truyvet` | Ma trận Mục nghiệp vụ × BRD / SRS / Test case / Automation, lọc quy tắc chưa có test case |
| Cấu hình | `#cauhinh` | Repo automation (repo, framework, command .claude, nhánh MR), Mẫu BRD, Mẫu SRS |

Một file `index.html` duy nhất, không cần build. Dữ liệu mẫu lấy từ dự án OMICX-TESTER (v1).

> Dữ liệu mẫu: module Admin – Quản lý bảng giá lấy theo màn hình thật; chức năng của 4 module còn lại và 2 quy tắc chờ duyệt là dữ liệu minh hoạ.

## Liên kết DocStudio ↔ Testcase
- Test case manual **đã duyệt** → QA Lead bấm **Đồng bộ sang Testcase** (duyệt TC sẽ tự mở hộp xem trước).
- Hộp xem trước: đích Bộ/Thư mục (tạo mới nếu chưa có), số ca **mới · cập nhật · xung đột · lưu trữ · không đổi**; chặn nếu ca thiếu tiêu đề/bước/kết quả; xung đột với ca đã sửa tay trong Testcase cho chọn giữ bản nào; tuỳ chọn tạo baseline.
- Khoá ca = mã mục kho + loại ca → sinh lại không tạo trùng, giữ mã C123 và lịch sử Test run; ca không còn trong bản mới được lưu trữ, không xoá.
- Kho lên phiên bản mới có quy tắc đổi (thử duyệt import #2 ở tab Import – R8 đổi) → ca gắn R8 vào **Cần test lại**, tài liệu TC gắn nhãn “Nghiệp vụ đổi – cần sinh lại”.
- Các tài liệu đã duyệt SRS/BB Text to Speech, BRD Speech to Text, BRD gộp Quy tắc chung + Speech to Text, BRD Đăng nhập là dữ liệu minh hoạ cho thư viện Kho.
- Biên bản nghiệm thu lấy Số TC / Pass / Fail từ Test run của các ca đã đồng bộ. Kết quả Test run #1 (3 Pass, 1 Fail) và ca C102 “sửa tay” là dữ liệu minh hoạ.

## Import test case / test suite (module Testcase)
- Nút **Import test case** (hoặc icon upload ở “Bộ testcase”); khi đang ở một thư mục có nút **Import vào chức năng này**.
- B1 Nguồn: file .csv (đọc thật) / .xlsx (mockup dùng dữ liệu mẫu), link Google Sheet, tải file mẫu, dùng dữ liệu mẫu.
- B2 Import vào đâu: **cả bộ / test suite theo cột Chức năng** (mỗi dòng vào thư mục chức năng tương ứng, bộ = module) hoặc **tất cả vào một chức năng**. Ghép cột tự nhận diện (Tiêu đề, Bước, Kết quả bắt buộc; Chức năng, Quy tắc, Loại, Ưu tiên, ID gốc). Xử lý ca trùng tiêu đề: cập nhật / bỏ qua / tạo mới.
- B3 Xem trước: từng dòng có chức năng đích (sửa được), quy tắc gắn (tự khớp R7/R8/AC), trạng thái Mới / Trùng → cập nhật / Thiếu bước-kết quả / Không khớp chức năng; bỏ tích dòng không import; chặn khi còn dòng lỗi.
- Ca import có nhãn nguồn `Import · tên file · R7`, lọc Nguồn = Import; gắn quy tắc thì được tính vào Ma trận truy vết và nhãn TC ở DocStudio. Import cập nhật ca từ DocStudio sẽ gắn cờ “sửa tay”.

## Mẫu test case OMICX (TestRail, 18 cột)
`ID, Section, References, Attachments, Title, Preconditions, Created By, Created On, Priority, Steps, Expected Result, Steps (Step), Steps (Expected Result), Suite, Suite ID, Type, Updated By, Updated On`
- **Sinh trong DocStudio:** bảng hiển thị ID · Section (`05 - Cấu hình Bảng giá – Text to Speech`) · References (R8/AC) · Title · Preconditions · Priority (Critical/High/Medium/Low) · Steps (Step) · Steps (Expected Result) · Type (Functional/Other/Security).
- **Xuất .xlsx (SheetJS, thật):** đủ 18 cột, mỗi bước 1 dòng; Suite = `Master`, Suite ID = `S397` (hằng `TC_SUITE`). Có ở drawer và nút Xuất của module Testcase (xuất danh sách đang lọc).
- **Import:** đọc thật .xlsx/.csv theo mẫu, nhận cả 2 kiểu ghi bước (gộp 1 ô hoặc tách mỗi bước 1 dòng); Section `01 - Đăng nhập` tự khớp chức năng; ca trùng theo ID gốc hoặc Title. File mẫu tải về: `Mau_test_case_OMICX.xlsx`.

### 2 dạng test case OMICX
| Dạng | Cách ghi | Mẫu chuẩn |
|---|---|---|
| **Test case (Text)** | Mỗi ca 1 dòng; bước gộp ở `Steps`, kết quả ở `Expected Result` | `Mau_test_case_text_OMICX.xlsx` |
| **Test case (Steps)** | `Steps`/`Expected Result` trống; mỗi bước 1 dòng ở `Steps (Step)` / `Steps (Expected Result)` | `Mau_test_case_steps_OMICX.xlsx` |
- **Sinh tài liệu:** chọn Test case manual → chọn dạng Text / Steps (kèm link tải mẫu). Tài liệu đặt tên `Test case (Text|Steps) - …`.
- **Import:** bước 1 bắt buộc chọn dạng (2 thẻ có minh hoạ + Tải mẫu chuẩn); ghép cột theo dạng; tự nhận diện dạng thực tế của file và cảnh báo nếu chọn nhầm (nút chuyển dạng).
- **Xuất:** drawer xuất theo dạng của tài liệu; module Testcase hỏi xuất dạng Text hay Steps (tự chuyển: Steps → Text gộp bước; Text → Steps tách bước, kết quả ở bước cuối).
- Mẫu chuẩn tải về giữ nguyên nội dung 2 file mẫu OMICX.

## Giao diện test case kiểu TestRail
Dùng chung cho module Testcase (`#testcase`) và test case vừa sinh trong drawer của tab Sinh tài liệu.
- **Module Testcase (3 cột):**
  - **Trái:** cây Bộ testcase → thư mục, có Subgroups. Tự ẩn khi màn hẹp hơn 1640px, mở lại bằng nút đầu thanh công cụ.
  - **Giữa:** thanh công cụ gồm *Sort: Section / Priority / ID*, *Filter* (Type, Priority, Result, Source), ô tìm, *Add Label*, *Assign To*, *Add Results*, *Remove / Restore* (lưu trữ, không xoá) và *Columns*. Ca được nhóm theo Section, mỗi nhóm có số ca và thanh tiến độ Passed / Failed / Blocked / Retest / Untested. Bảng gồm ô chọn, ID, Title, Result và Test Labels (DocStudio · mã quy tắc, Import, Cần test lại, Sửa tay, nhãn tự thêm).
  - **Phải:** panel chi tiết gồm chấm trạng thái, ID, tiêu đề, nút *Edit* (sửa tay và gắn cờ xung đột khi đồng bộ lại), Test Labels, ô thông tin (Type, Priority, Estimate, References, Template, Section, Assigned To, Bộ testcase), Preconditions, Steps và Expected Result. Dạng Text hiện 2 khối, dạng Steps hiện bảng mỗi bước 1 dòng. Có 3 tab *Results & Comments / History & Context / Defects* (Push defect giả lập) và các nút *Add Result*, *Pass & Next ▾* (Failed / Blocked / Retest & Next), *Assign To*.
- **Import from CSV (4 bước kiểu TestRail):** mở bằng nút *Import* trên thanh công cụ hoặc icon upload ở cây bộ testcase.
  1. **Load File and Settings:** chọn file CSV/xlsx (hoặc dữ liệu mẫu). *Format & Mapping*: cấu hình mapping mới hoặc nạp file cấu hình .json. *Advanced Options → Import To*: theo cột Section trong file, hoặc vào 1 thư mục chức năng trên cây.
  2. **File Format:** chọn Template Steps / Text, tự nhận diện dạng của file.
  3. **Column Mapping:** ghép cột, chọn cách xử lý ca trùng, lưu cấu hình mapping (.json) để dùng lại.
  4. **Preview & Import:** đếm ca mới / cập nhật / lỗi, sửa Section đích từng ca, bỏ tích ca không import.
- **Thêm ca thủ công:**
  - Cách mở: nút *Add Case* trên thanh công cụ, hoặc link *Add Case | Add Subsection* dưới mỗi section.
  - Panel bên phải chuyển thành form: Title (bắt buộc), chọn Template Steps hoặc Text, Section, Type, Priority, Estimate, References, Assigned To, Preconditions, Steps và Expected Result.
  - Nút *Add Test Case*, *Add & Next* (lưu rồi mở form trống cùng section) và *Cancel*.
  - Ca tạo tay gắn nhãn *Tạo tay*, không bị ghi đè khi đồng bộ từ DocStudio.
  - *Add Subsection* tạo section trống để thêm ca vào.
- **Tab Test run (Test Runs & Results):**
  - **Cột trái:** nút *Add Test Run* và *Add Test Plan*, số run đang mở và đã xong, *Group By* (Day / Milestone / Người tạo), *Order By* (Date / Name).
  - **Khu chính:** mục *Open* có *Select all*, nhóm theo ngày, mỗi run có thanh tiến độ Passed / Retest / Blocked / Failed / Untested và % Passed. Chọn run để *Close run*; mục *Completed* thu gọn được.
  - **Trang Add Test Run / Add Test Plan:** Add File (kéo thả), Name, References, Milestone, Assign To (riêng test plan có thêm *Số test run trong plan*), Description, Start Date / End Date.
    - Chỉ dùng *Select specific test cases*; bỏ *Include all* và *Dynamic Filtering*.
    - *change selection* mở hộp chọn ca theo section, chọn nhanh: Tất cả / Cần test lại / Từ DocStudio / Lần trước Failed.
    - Bắt buộc có Name và ít nhất 1 ca; End Date phải sau Start Date.
  - **Chi tiết run (Tests & Results), mở khi bấm tên run:**
    - **Đầu trang:** mã run, tên, nút *Close / CSV / Rerun / Edit*.
    - **Thẻ tổng hợp:** biểu đồ tròn Passed / Blocked / Retest / Failed kèm %, và thẻ “xx% passed · n / tổng untested”.
    - **Cột trái:** người tạo, ngày, Milestone, References, cây *Test Runs* theo section (lọc được).
    - **Danh sách test** (mã T…) nhóm theo section; cột Status là menu Passed / Failed / Blocked / Retest / Untested sửa ngay trên dòng.
    - **Bấm một test:** mở panel chi tiết có Preconditions, Steps, Results & Comments, *Pass & Next ▾*, *Assign To*.
    - **Thao tác hàng loạt:** Add Label / Assign To / Add Results / Remove.
    - Không có AI Priority / AI Reason / Prioritize.
  - Run *Sprint S116* liên kết Testcase: số liệu lấy từ kết quả chạy thật của các ca, bấm vào thì mở Tests & Results.
- **Test case sinh trong DocStudio:** drawer mở rộng thành danh sách theo Section kèm panel chi tiết cùng kiểu.
  - **Khi bản nháp:** sửa trực tiếp Title, Type, Priority, Preconditions và từng bước (*+ Thêm bước*), thêm hoặc xoá ca. Thay đổi ghi vào bảng của tài liệu, nên đồng bộ và xuất .xlsx vẫn dùng chung dữ liệu.
  - **Khi đã đồng bộ:** hiện mã ca bên Testcase cùng kết quả chạy gần nhất.
  - Nút *Bảng theo mẫu xuất Excel* chuyển về bảng 18 cột như trước.

## Quản lý theo dự án & chia nhỏ (tab Import)
- **Dự án:** ô "Dự án" ở đầu trang chuyển dự án / tạo dự án / quản lý dự án. Mỗi dự án có cây nghiệp vụ, nguồn, các lần import và phiên bản kho riêng; QA Lead của dự án duyệt. Dữ liệu minh hoạ: OMICX-TESTER (đầy đủ), OMICRM-CORE (kho v3), OMICX-MOBILE (dự án trống).
- **Thanh dự án** trong tab Import: số module, chức năng, nguồn, nguồn chưa vào kho, lần chờ duyệt; nút Quản lý dự án.
- **Tạo dự án:** tên, mã, mô tả, QA Lead, thành viên; khởi tạo cây trống hoặc sao chép cấu trúc module/chức năng từ dự án khác; tuỳ chọn liên kết nguồn "Chung toàn dự án".
- **Chia nhỏ tài liệu:** nguồn bao nhiều chức năng (vd. `BRD-TaiKhoan-DangNhap-DangKy-QuenMatKhau.docx` trong Chưa phân loại) → AI đề xuất chia thành từng phần theo tiêu đề, mỗi phần gắn một chức năng (có sẵn / tạo mới / Chung toàn dự án). File gốc giữ ở cấp module với trạng thái "Đã chia nhỏ". Nút kéo (✂) trên mọi tài liệu / mockup.
- **Chia gói import:** mỗi lần đưa vào kho được chia thành gói theo module; QA Lead duyệt hoặc trả lại từng gói, gói trả lại không chặn các gói khác. Nút "Đưa tất cả nguồn mới vào kho".
- Kho / Sinh tài liệu / Truy vết vẫn dùng dữ liệu OMICX-TESTER khi chọn dự án khác (có ghi chú trên trang).
