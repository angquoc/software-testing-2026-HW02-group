# EShop Software Testing: Repo chung của nhóm (HW02 Domain Testing, HW04 Automation Testing, HW05 Performance Testing, HW06 API Testing)

Repo này **chỉ dùng cho GitHub Issues** (bug report của cả nhóm ở HW02, HW04, HW05 và HW06) và bảng phân công.
Bài làm của mỗi người nằm ở **repo cá nhân riêng** (xem mục 2). Phần riêng của HW04 ở mục 6, của HW05 ở mục 7, của HW06 ở mục 8.

- SUT: [EShop](https://github.com/ttbhanh/eshop-sut)
- Đặc tả (oracle): `README.md` của repo EShop

---

## 1. Phân công feature

Quy tắc:
- Mỗi người làm đúng 4 feature: Pool A, B, C trên Web và Pool D trên Mobile.
- Mỗi FR chỉ có **một người** làm trong cả nhóm, tính chung Web và Mobile.

| Thành viên | MSSV | Pool A (Web) | Pool B (Web) | Pool C (Web Admin) | Pool D (Mobile) |
|---|---|---|---|---|---|
| Trần Thanh An | 23120017 | FR-02 Đăng nhập & khóa tài khoản | FR-09 Mã giảm giá | FR-16 Import sản phẩm từ CSV | FR-06 Chi tiết sản phẩm |
| Hồ Thùy Hương | 23120046 | FR-03 Quên & đặt lại mật khẩu | FR-08 Thanh toán | FR-15 Quản lý sản phẩm | FR-10 Trạng thái đơn hàng (hủy đơn, FR-20) |
| Nguyễn Thị Ánh Ngọc | 23120061 | FR-01 Đăng ký | FR-07 Giỏ hàng | FR-17 Quản lý mã giảm giá | FR-04 Hồ sơ cá nhân |

Muốn đổi feature thì báo cả nhóm trước, sau đó sửa bảng này. Lịch sử commit giữ lại mọi thay đổi.

---

## 2. Repo cá nhân (mỗi người tự tạo)

HW02 là **bài cá nhân**. Đề ghi rõ: Chép bài của nhau, **kể cả chép prompt**, thì cả hai người đều bị 0 điểm.

1. Mỗi người tự tạo một repo **Private** trên GitHub cho bài làm của mình, ví dụ `software-testing-2026-HW02`.
2. **Không** add thành viên khác vào repo cá nhân, **không** gửi prompt, prompt log hay Agent Skill cho nhau.
3. Commit theo từng bước của từng feature (đề bắt buộc). Cuối cùng xuất `git log` ra file text để nộp.
4. Khi review chéo (policy môn học yêu cầu), chỉ gửi nhau **báo cáo** (report, test case, bug report), không gửi prompt.

Những thứ dùng chung trong nhóm: **Bảng phân công mục 1**, **quy ước commit mục 3**, **quy ước Issues mục 4**, và **dữ liệu/môi trường EShop**.

---

## 3. Quy ước commit

```
[<phạm vi>][<bước>] <Verb> <nội dung>
```

- Viết bằng **tiếng Anh**, bắt đầu bằng **động từ ở dạng mệnh lệnh** (Add, Identify, Design, Fix, Update…), không có dấu chấm ở cuối.
- Mỗi commit chỉ chứa **một bước**, không gộp nhiều bước vào một commit.

### 3.1 Commit cho bước kiểm thử (repo cá nhân)

`<phạm vi>` = `<Pool>-<FR>`, ví dụ `A-FR01`, `B-FR09`, `C-FR17`, `D-FR04` (Pool D = Mobile).

| Bước | Nội dung | Ví dụ |
|---|---|---|
| S0 | Trích đặc tả, khám phá giao diện | `[B-FR09][S0] Extract spec and explore UI` |
| S1 | Xác định biến Input / Output | `[B-FR09][S1] Identify input/output variables` |
| S2 | Chia lớp tương đương | `[B-FR09][S2] Identify equivalence classes` |
| S3 | Thiết kế test case Domain Testing | `[B-FR09][S3] Design domain test cases` |
| S4 | Thiết kế test case BVA | `[B-FR09][S4] Design boundary value test cases` |
| S5 | Review, bổ sung test case | `[B-FR09][S5] Review and add missing test cases` |
| S6 | Thực thi test, ghi kết quả | `[B-FR09][S6] Execute tests and record results` |
| S7 | Báo bug, tạo issue | `[B-FR09][S7] Report bugs` |
| S8 | Phân tích phần AI bỏ sót | `[B-FR09][S8] Analyse AI gaps` |

Nếu phải sửa lại một bước đã commit thì giữ nguyên tag của bước đó, ví dụ `[B-FR09][S2] Fix missing invalid class for expired coupon`.

### 3.2 Commit không thuộc feature nào

| Phạm vi | Dùng khi | Ví dụ |
|---|---|---|
| `[setup]` | Cấu trúc thư mục, công cụ, cấu hình | `[setup] Init folder structure` |
| `[skill]` | Agent Skill | `[skill] Add boundary value analysis skill` |
| `[report]` | Báo cáo chung, README, AI Critique, Audit | `[report] Add AI critique` |
| `[forms]` | Các form AI-0x | `[forms] Fill AI-02 audit report` |
| `[docs]` | Tài liệu của repo chung | `[docs] Update feature allocation` |
| `[template]` | Issue template của repo chung | `[template] Add severity field` |

---

## 4. Quy ước GitHub Issues

### 4.1 Ai báo bug nào

- Mỗi người chỉ báo bug tìm được **trong feature mình phụ trách**. Mỗi bug là một issue riêng.
- Trước khi tạo issue, **tìm xem đã có issue tương tự chưa**. Nếu cùng một lỗi cũng xuất hiện ở feature của người khác, ghi `Related #<số issue>` trong phần ghi chú thay vì tạo issue trùng.
- Bắt buộc dùng template **Bug report**. Phải có **ảnh chụp**: Kéo thả ảnh vào ô "Ảnh chụp".
- Tự gán (Assignees) issue cho chính mình.

### 4.2 Tiêu đề issue

```
[MSSV][FR-xx][Web|Admin|Mobile] Mô tả ngắn: Hành vi sai so với đặc tả
```

Ví dụ: `[23120061][FR-09][Web] Mã SAVE10 không áp dụng khi tổng đơn đúng bằng 300.000₫`

### 4.3 Label

| Nhóm | Label | Ý nghĩa |
|---|---|---|
| Loại | `bug` | Tự gắn bởi template |
| Mức độ | `severity: critical` | Mất dữ liệu, lỗ hổng bảo mật, chặn luồng chính (không mua hàng/đăng nhập được) |
| | `severity: high` | Sai nghiệp vụ quan trọng, không có cách đi vòng |
| | `severity: medium` | Sai nghiệp vụ hoặc validation, có cách đi vòng |
| | `severity: low` | Lỗi giao diện, câu chữ, ảnh hưởng nhỏ |
| Nền tảng | `platform: web` / `platform: admin` / `platform: mobile` | Frontend Web / Web Admin / App Mobile |
| Kỹ thuật | `technique: EP` / `technique: BVA` | Tìm ra nhờ Equivalence Partitioning hay Boundary Value Analysis |
| Pool | `pool: A` / `pool: B` / `pool: C` / `pool: D` | Pool của feature |

Mã FR đã ghi ở tiêu đề nên không cần label riêng cho từng FR.

**Cách gắn label cho mỗi issue:**

- Gắn đủ **4 nhóm**: 1 `severity` + 1 `platform` + ít nhất 1 `technique` + 1 `pool`. Label `bug` được template gắn sẵn.
- `technique`: Nếu test case phát hiện bug thuộc phần BVA (giá trị biên) thì gắn `technique: BVA`; thuộc lớp tương đương thì gắn `technique: EP`; nếu cả hai đều phát hiện được thì gắn cả hai.
- `pool` và `platform` phải khớp với bảng phân công ở mục 1. Ví dụ: FR làm trên Mobile thì gắn `pool: D` + `platform: mobile`.
- Chỉ dùng các label có sẵn. Cần thêm label thì báo nhóm, không tự tạo.

**Chọn severity:** Đi lần lượt từng câu hỏi, gặp câu trả lời "Có" đầu tiên thì dừng.

1. Lỗi làm lộ hoặc mất dữ liệu, vượt quyền, hay chặn hẳn luồng chính (không đăng ký, đăng nhập, mua hàng được)? → `severity: critical`
2. Hệ thống chấp nhận dữ liệu sai hoặc tính sai mà người dùng không có cách nào tránh? → `severity: high`
3. Sai quy tắc nghiệp vụ hoặc validation, nhưng vẫn có cách đi vòng để làm đúng? → `severity: medium`
4. Chỉ sai giao diện, câu chữ, thông báo, không ảnh hưởng dữ liệu? → `severity: low`

Ví dụ một issue đầy đủ: `bug`, `severity: medium`, `platform: web`, `technique: BVA`, `pool: A`

**Màu label** (để cả nhóm nhìn quen mắt):

| Label | Màu |
|---|---|
| `severity: critical` | `#B60205` |
| `severity: high` | `#D93F0B` |
| `severity: medium` | `#FBCA04` |
| `severity: low` | `#C2E0C6` |
| `platform: *` | `#1D76DB` |
| `technique: *` | `#5319E7` |
| `pool: *` | `#BFDADC` |

### 4.4 Trạng thái

- **Open:** Mới báo.
- Nếu phát hiện báo nhầm (hiểu sai đặc tả, lỗi do môi trường): **Close as not planned** và ghi lý do.
- Không xoá issue.

---

## 5. Môi trường EShop dùng chung

- Tài khoản mặc định: Admin `admin@eshop.com` / `Admin123!`; User `test@eshop.com` / `Test1234!`
  (`setup_guide.md` của EShop ghi mật khẩu admin `admin123` là **sai**, mật khẩu đúng trong DB là `Admin123!`).
- Reset dữ liệu trước mỗi đợt test: `cd backend && node database.js`.
- Mobile: Sửa `API_URL` trong `frontend-mobile/App.js` thành IP LAN của máy mình. Điện thoại và máy tính dùng chung Wi-Fi.

---

## 6. HW04 Automation Testing

- **Feature:** Đề HW04 yêu cầu tự động hóa lại đúng 3 feature Web của HW02 (Pool A, B, C) theo bảng phân công ở mục 1. Pool D (Mobile) không dùng ở HW04.
- **Issues:** Bug tìm được ở HW04 báo ở repo này, dùng cùng template **Bug report**, cùng quy ước tiêu đề và label ở mục 4. Mục 2 và mục 3 vẫn áp dụng: Bài HW04 nằm ở repo cá nhân riêng.
- **Label `hw: HW04`:** Gắn thêm cho mọi issue mới của HW04, để lọc trang Issues khi chụp ảnh nộp bài. Màu `#0E8A16`.
- **`technique`:** Gắn theo kỹ thuật (EP hoặc BVA) của test case HW02 mà script tự động hóa.
- **Bug đã có issue từ HW02:** Không tạo issue mới. Bình luận vào issue cũ: Tên script, trình duyệt, kết quả assertion, ảnh chụp, và ghi rõ "HW04".

---

## 7. HW05 Performance Testing

Đề: `2026.HW05.Performance Testing_En.pdf` (mục `§` bên dưới là mục của đề). Hạn nộp: 13:00 thứ Tư 02/12/2026.
Đặc tả: `README.md` và `api_specification.md` của repo EShop. Các mục 2 đến 5 ở trên vẫn áp dụng, trừ những điểm ghi khác trong mục này.

### 7.1 Phân công workflow

Quy tắc (đề §5 và Task 1):

- Mỗi người chọn đúng 1 workflow end-to-end. Cả 3 test plan Load, Stress, Spike của người đó chạy cùng workflow này.
- Workflow phải phủ đủ 3 nhóm endpoint: Auth-heavy, read-heavy, transactional.
- Không ai được trùng workflow với người khác. Vì workflow nào cũng phải đăng nhập (giỏ hàng và thanh toán cần JWT), nhóm hiểu "không trùng" là: Hai workflow bất kỳ khác nhau ở ít nhất 2 trong 3 nhóm endpoint.
- Chọn trong file `HW05_Chon_workflow_Nhom.xlsx` (gửi kèm khi chia việc): Sheet "Chọn workflow", cột "Người chọn". Sheet "Kiểm tra" phải báo "Đã chọn 1 workflow" cho cả 3 người, sau đó chép kết quả vào bảng dưới.
- Muốn tự đề xuất workflow ngoài 6 dòng có sẵn: Điền dòng "Tự đề xuất" trong file Excel, tự kiểm tra quy tắc trên, báo cả nhóm trước khi chốt.

6 workflow có sẵn (các bước, dữ liệu CSV, chỗ khó khi chạy tải ở file Excel):

| Mã | Workflow | Auth-heavy | Read-heavy | Transactional | Mức độ |
|---|---|---|---|---|---|
| W1 | Xem hàng rồi mua ngay | `POST /api/login` | `GET /api/products`, `GET /api/products/:id` | `POST /api/cart`, `GET /api/cart`, `POST /api/checkout` | Nhẹ |
| W2 | Tìm kiếm và dùng mã giảm giá | `POST /api/login` | `GET /api/categories`, `GET /api/products?search=` | `POST /api/cart`, `POST /api/apply-coupon`, `POST /api/checkout`, `POST /api/coupon-usage` | Nặng |
| W3 | Khách mới đăng ký rồi mua | `POST /api/register`, `POST /api/login`, `GET /api/users/me` | `GET /api/products/:id`, `GET /api/orders/:id` | `POST /api/cart`, `POST /api/checkout` | Vừa |
| W4 | Đặt đơn rồi hủy | `POST /api/login`, `PUT /api/users/me` | `GET /api/products`, `GET /api/orders/my-orders` | `POST /api/cart`, `POST /api/checkout`, `PUT /api/orders/:id/cancel` | Vừa |
| W5 | Khách đặt hàng, admin xác nhận | `POST /api/login` (khách và admin) | `GET /api/products/:id`, `GET /api/admin/orders` | `POST /api/cart`, `POST /api/checkout`, `PUT /api/admin/orders/:id/status` | Nặng |
| W6 | Quên mật khẩu rồi mua | `POST /api/forgot-password`, `POST /api/reset-password`, `POST /api/login` | `GET /api/products?search=`, `GET /api/products/:id` | `POST /api/cart`, `POST /api/checkout` | Nặng |

W1 trùng ví dụ của đề. Policy môn học ghi: Chọn việc quá đơn giản thì điểm tối đa bị giới hạn. Nên cân bằng mức độ giữa các thành viên.

| Thành viên | MSSV | Workflow | Mức độ | Ngày chốt |
|---|---|---|---|---|
| Trần Thanh An | 23120017 | W2 Tìm kiếm và dùng mã giảm giá | Nặng | 30/11/2026 |
| Hồ Thùy Hương | 23120046 | W6 Quên mật khẩu rồi mua | Nặng | 29/11/2026 |
| Nguyễn Thị Ánh Ngọc | 23120061 | W3 Khách mới đăng ký rồi mua | Vừa | 29/11/2026 |

Muốn đổi lựa chọn thì báo cả nhóm trước, sửa file Excel, sau đó sửa bảng này.

### 7.2 Repo cá nhân

- Đề §14 yêu cầu nộp link repo public chứa test plan và file dữ liệu: Để Private khi làm, chuyển Public lúc nộp.
- Không gửi cho nhau test plan (`.jmx`), file CSV, file `.jtl`, prompt, prompt log hay Agent Skill.
- Đề §11: Tên test plan, file `.jtl`, video và hardware report phải là của chính mình, chạy trên máy của mình. Hostname trong hardware report phải khớp các bài trước.

### 7.3 Quy ước commit

Dùng định dạng ở mục 3, với phạm vi và bước của HW05 dưới đây. Đề §12 yêu cầu mỗi bước một commit (ví dụ: Từng test plan, phần phân tích AI, phần đề xuất).

| Phạm vi | Bước | Nội dung | Ví dụ |
|---|---|---|---|
| `T1` | `design` | Workload model, tham số từng kịch bản, ngưỡng đạt | `[T1][design] Add workload model and scenario parameters` |
| `T1` | `data` | File CSV dữ liệu | `[T1][data] Add CSV test data for accounts and products` |
| `T1` | `env` | Hardware report, bảng cấu hình, phiên bản công cụ | `[T1][env] Add hardware report and spec table` |
| `T1` | `video` | Link video demo | `[T1][video] Add demo video links` |
| `T1` | `bugs` | Bug report, ảnh trang Issues | `[T1][bugs] Report bugs found under load` |
| `Load`, `Stress`, `Spike`, `Soak` | `plan` | Test plan bản AI sinh, lưu nguyên văn | `[Load][plan] Add AI-generated load test plan` |
| `Load`, `Stress`, `Spike`, `Soak` | `review` | Test plan đã review và sửa, bảng "Thay đổi so với bản AI" | `[Load][review] Fix think time and add response assertions` |
| `Load`, `Stress`, `Spike`, `Soak` | `run` | File `.jtl`, HTML report, ảnh JMeter và resource monitor, các bước reset khóa tài khoản | `[Spike][run] Add spike run logs, HTML report and screenshots` |
| `Load`, `Stress`, `Spike`, `Soak` | `result` | Kết luận số liệu (với `Soak`: Ngưỡng chịu tải) | `[Soak][result] Record endurance threshold` |
| `T2` | `analysis` | Bản phân tích AI viết từ `.jtl`, lưu nguyên văn | `[T2][analysis] Add AI analysis of JTL logs` |
| `T2` | `review` | Chỗ AI đọc sai, giá trị đúng trích từ `.jtl` | `[T2][review] Correct misread percentiles with raw values` |
| `T2` | `optimize` | Đề xuất tối ưu của AI, phân loại feasible hay hallucinated | `[T2][optimize] Classify AI optimization proposals` |
| `T3` | `proposal` | Mô hình continuous performance testing, đánh đổi | `[T3][proposal] Add continuous performance testing proposal` |
| `T3` | `flowchart` | Flow chart | `[T3][flowchart] Add pipeline flow chart` |

Commit không thuộc task nào dùng mục 3.2 (`[setup]`, `[skill]`, `[report]`, `[forms]`).

### 7.4 GitHub Issues

Bug của HW05 báo ở repo này, dùng template Bug report (chọn nền tảng "API (backend)").

- Ai báo: Mỗi người báo bug trên các endpoint thuộc workflow của mình. Endpoint có trong workflow của nhiều người (`POST /api/login`, `POST /api/cart`, `POST /api/checkout`): Ai gặp trước thì tạo issue, người sau bình luận thêm số liệu của mình.
- Bug đã có issue (ví dụ #90, #91 về khóa tài khoản, #14 về giỏ hàng không được xóa sau thanh toán): Không tạo issue mới. Bình luận vào issue cũ, ghi rõ "HW05", kịch bản, số thread, ảnh và số liệu.
- Bug chức năng thật (lỗi response, crash, sai chức năng) là bắt buộc báo. Issue hiệu năng (độ trễ cao, error rate cao) được khuyến khích, không có cũng không bị trừ (đề Task 1).

Tiêu đề:

```
[MSSV][FR-xx][API][Load|Stress|Spike|Soak] Mô tả ngắn: Hành vi sai so với đặc tả hoặc số liệu vượt ngưỡng
```

Ví dụ (giả định, chỉ minh họa cách viết; `2312xxxx` thay cho MSSV thật):

- `[2312xxxx][FR-xx][API][Stress] <endpoint> trả 500 khi số thread vượt <n>`
- `[2312xxxx][FR-xx][API][Soak] RAM của backend tăng liên tục trong <n> phút ở tải ổn định`

Label: Dùng tiếp `severity: *` và `pool: *`. Không dùng `technique: *` (kỹ thuật của HW02). Thêm các label sau:

| Label | Ý nghĩa | Màu |
|---|---|---|
| `hw: HW05` | Issue của HW05, để lọc trang Issues khi chụp ảnh nộp bài | `#0E8A16` |
| `platform: api` | Lỗi thấy ở backend API, không qua giao diện | `#1D76DB` |
| `scenario: load` / `scenario: stress` / `scenario: spike` / `scenario: soak` | Kịch bản làm lộ lỗi | `#5319E7` |
| `kind: performance` | Issue hiệu năng (độ trễ, error rate, tài nguyên), không phải sai chức năng | `#F9D0C4` |

Mỗi issue gắn đủ: 1 `severity` + 1 `pool` + `platform: api` + ít nhất 1 `scenario` + `hw: HW05`. Issue hiệu năng gắn thêm `kind: performance`.

Chọn severity cho HW05: Đi lần lượt từng câu hỏi, gặp câu trả lời "Có" đầu tiên thì dừng.

1. Backend dừng hẳn, mất hoặc hỏng dữ liệu, hay ghi sai dữ liệu khi nhiều người dùng cùng lúc? Chọn `severity: critical`.
2. Lỗi response hoặc sai chức năng xảy ra ngay ở mức tải dự kiến (kịch bản Load)? Chọn `severity: high`.
3. Lỗi chỉ xuất hiện khi vượt tải dự kiến (Stress, Spike), hoặc độ trễ vượt ngưỡng đã đặt ở mức tải dự kiến? Chọn `severity: medium`.
4. Chỉ chậm hơn ngưỡng khi vượt xa tải dự kiến, không có lỗi response? Chọn `severity: low`.

Bằng chứng trong issue:

- Ít nhất 1 ảnh thấy rõ lỗi: Listener hoặc HTML report của JMeter, kèm resource monitor nếu lỗi liên quan tài nguyên.
- Tên test plan, số thread, ramp-up, thời điểm chạy, tên file `.jtl`, các dòng `.jtl` liên quan (mã response, thời gian).
- Bug chức năng thấy dưới tải thì nên tái hiện thêm bằng một request đơn lẻ (curl hoặc Postman) để chắc không do tải gây ra.
- Báo nhầm (lỗi do môi trường, do test plan sai, máy quá tải vì chạy chung JMeter): Close as not planned và ghi lý do.

### 7.5 Môi trường EShop cho HW05

Các điểm dưới đây đọc từ mã backend commit `85af3ba` (`backend/server.js`, `backend/database.js`).

- Chỉ cần chạy backend: `cd backend && node server.js`, cổng `3000`. Perf test gọi thẳng API, không cần Web và Admin.
- Mỗi lần khởi động backend, DB bị xóa sạch và seed lại: 2 tài khoản ở mục 5, 3 danh mục, 5 sản phẩm (id 1 đến 5), 4 mã giảm giá, 0 đơn hàng. Tài khoản tự đăng ký sẽ mất sau mỗi lần restart, nên test plan phải tự đăng ký lại tài khoản trong CSV (ví dụ bằng setUp Thread Group gọi `POST /api/register`). Cột email không có ràng buộc duy nhất, nên đăng ký lại cùng email không báo lỗi.
- `node database.js` cũng reset DB như trên, nhưng giỏ hàng lưu trong RAM của tiến trình backend nên chỉ mất khi restart backend.
- Khóa tài khoản trong mã khác đặc tả: Mỗi lần sai mật khẩu bộ đếm tăng 2, nên sai lần thứ 2 là bị khóa (đặc tả: Sai 3 lần), và khóa 180 giây (đặc tả: 30 giây). Đã có issue #90, #91.
- Reset khóa tài khoản giữa các lần chạy, chọn một trong ba cách:
  1. Chờ hơn 180 giây.
  2. Restart backend. Mất luôn tài khoản đã đăng ký và đơn hàng.
  3. Chỉ xóa trạng thái khóa, giữ nguyên dữ liệu (chạy ở thư mục `backend`):
     ```
     python -c "import sqlite3; c=sqlite3.connect('database.sqlite'); c.execute('UPDATE users SET login_attempts=0, locked_until=NULL'); c.commit()"
     ```
     Lệnh đã thử đúng trên bản sao DB và khi backend đang chạy (29/11/2026): Tài khoản bị khóa trả 403, chạy lệnh xong đăng nhập lại được 200.
- Nhiều thread dùng chung một tài khoản mà có bước cố tình sai mật khẩu thì các thread sẽ khóa lẫn nhau. Workflow W5 có 1 tài khoản admin duy nhất nên rủi ro này cao nhất.
- Giỏ hàng trên server không được xóa sau thanh toán (issue #14), nên chạy càng lâu thì giỏ của mỗi tài khoản càng dài và RAM của backend tăng. Nên theo dõi khi chạy soak.
- Web frontend không gọi `POST /api/cart` (giỏ hàng nằm ở phía trình duyệt) và gửi `total_amount` từ client khi thanh toán. Test plan gọi API giỏ hàng là gọi đúng endpoint backend có, nhưng không giống hệt luồng của Web; ghi rõ điều này trong report.
- JWT không có hạn dùng, nên mỗi thread đăng nhập một lần rồi dùng token cho cả lượt chạy cũng được.
- JMeter và backend chạy chung một máy nên tranh CPU và RAM của nhau. Ghi điều này vào phần giới hạn của report.

---

## 8. HW06 API Testing

Đề: `2026.HW06.API Testing_En.pdf` (mục `§` bên dưới là mục của đề). Hạn nộp: 13:00 thứ Tư 09/12/2026.
Đặc tả: `README.md` (SRS, có SEC-01 đến SEC-07 ở mục 9) và `api_specification.md` của repo EShop. Các mục 2 đến 5 ở trên vẫn áp dụng, trừ những điểm ghi khác trong mục này.

### 8.1 Phân công feature

Quy tắc (đề §5):

- Mỗi người chọn 3 API: 1 feature Pool A, 1 Pool B, 1 Pool C. Không dùng Pool D (Mobile).
- Nhóm hiểu một API là một feature (FR) cùng nhóm endpoint của nó.
- Đề cấm trùng bộ ba API. Nhóm dùng quy tắc chặt hơn: Mỗi FR chỉ một người.
- Test case chỉ nhắm vào nhóm endpoint của FR mình chọn. Gọi endpoint của FR khác để chuẩn bị dữ liệu (đăng nhập lấy token, tạo đơn, đổi trạng thái đơn) thì được.
- Chọn trong file `HW06_Chon_feature_Nhom.xlsx` (gửi kèm khi chia việc): Sheet "Chọn feature", cột "Người chọn". Sheet "Kiểm tra" phải báo "Hợp lệ" cho cả 3 người, sau đó chép kết quả vào bảng dưới.
- Không chọn FR mà SRS không nêu trạng thái nào (FR-05, FR-06), vì đề §6.1 bắt test case mỗi API phủ chuyển trạng thái. Nên có ít nhất 1 FR có máy trạng thái (FR-02, FR-03, FR-10, FR-18).
- FR-12 và FR-13 không có trong danh sách: FR-12 là phần bảo mật của mọi API Pool C, FR-13 không có API riêng.

Nhóm endpoint của từng FR (lấy từ `backend/server.js`, commit `85af3ba`):

| Pool | FR | Nhóm endpoint |
|---|---|---|
| A | FR-01 Đăng ký | `POST /api/register` |
| A | FR-02 Đăng nhập & khóa tài khoản | `POST /api/login` |
| A | FR-03 Quên & đặt lại mật khẩu | `POST /api/forgot-password`, `POST /api/reset-password` |
| A | FR-04 Hồ sơ cá nhân | `GET /api/users/me`, `PUT /api/users/me` |
| B | FR-07 Giỏ hàng | `GET /api/cart`, `POST /api/cart` |
| B | FR-08 Thanh toán | `POST /api/checkout` |
| B | FR-09 Mã giảm giá | `POST /api/apply-coupon`, `POST /api/coupon-usage` |
| B | FR-10 Trạng thái đơn hàng (hủy đơn) | `PUT /api/orders/:id/cancel` |
| B | FR-11 Lịch sử đơn hàng | `GET /api/orders/my-orders`, `GET /api/orders/:id` |
| C | FR-14 Quản lý danh mục | `GET`, `POST /api/categories`, `PUT`, `DELETE /api/categories/:id` |
| C | FR-15 Quản lý sản phẩm | `POST /api/products`, `PUT`, `DELETE /api/products/:id` |
| C | FR-16 Import sản phẩm | `POST /api/admin/import-products` |
| C | FR-17 Quản lý mã giảm giá | `GET /api/coupons`, `POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id` |
| C | FR-18 Quản lý đơn hàng (admin) | `GET /api/admin/orders`, `PUT /api/admin/orders/:id/status` |
| C | FR-19 Quản lý người dùng | `GET /api/admin/users`, `DELETE /api/admin/users/:id` |

| Thành viên | MSSV | Pool A | Pool B | Pool C | Ngày chốt |
|---|---|---|---|---|---|
| Trần Thanh An | 23120017 | FR-02 Đăng nhập & khóa tài khoản | FR-09 Mã giảm giá | FR-16 Import sản phẩm từ CSV | 08/12/2026 |
| Hồ Thùy Hương | 23120046 | | | | |
| Nguyễn Thị Ánh Ngọc | 23120061 | FR-01 Đăng ký | FR-07 Giỏ hàng | FR-18 Quản lý đơn hàng (admin) | 06/12/2026 |

Muốn đổi lựa chọn thì báo cả nhóm trước, sửa file Excel, sau đó sửa bảng này.

### 8.2 Repo cá nhân

- Đề §14 yêu cầu nộp link repo public chứa collection, script và report: Để Private khi làm, chuyển Public lúc nộp.
- Không gửi cho nhau Postman collection, environment, file dữ liệu, workflow CI, prompt, prompt log hay Agent Skill.
- Đề §11: Ba thứ sau phải là của chính mình, không do AI tạo hay làm giả:
  - Ảnh console của pre-request script có header `X-Student-Id: <MSSV>`.
  - Output Newman có hostname là máy mình (`localhost` hoặc `127.0.0.1`).
  - Sơ đồ AI test generator, tự vẽ.

### 8.3 Quy ước commit

Dùng định dạng ở mục 3. Đề §12 yêu cầu mỗi bước một commit, gồm generation, audit, extension, execution của từng API.

| Phạm vi | Bước | Nội dung | Ví dụ |
|---|---|---|---|
| `<Pool>-<FR>` (ví dụ `A-FR01`) | `gen` | Test case AI sinh, lưu nguyên văn | `[A-FR01][gen] Add AI-generated test cases` |
| `<Pool>-<FR>` | `audit` | Nhãn VALID / INVALID / INCOMPLETE, lý do, bản sửa | `[A-FR01][audit] Label and correct AI test cases` |
| `<Pool>-<FR>` | `extend` | Test case tự thêm, lý do AI bỏ sót | `[A-FR01][extend] Add test cases the AI missed` |
| `<Pool>-<FR>` | `run` | Request trong collection, Newman HTML report | `[A-FR01][run] Add Newman run and HTML report` |
| `<Pool>-<FR>` | `bugs` | Bug report, ảnh trang Issues | `[A-FR01][bugs] Report bugs found by API tests` |
| `CI` | `pipeline` | Workflow GitHub Actions chạy Newman | `[CI][pipeline] Run Newman on every push` |
| `CI` | `pass` | Commit mẫu có lần chạy pass hết | `[CI][pass] Run the regression subset with all tests passing` |
| `CI` | `fail` | Commit mẫu có lần chạy fail đúng 1 test case | `[CI][fail] Add a test case that fails on the checkout total` |
| `CI` | `report` | CI/CD report, ảnh, link các lần chạy | `[CI][report] Add CI/CD report with run links` |
| `spec` | `gen`, `audit` | (Tùy chọn) Đặc tả OpenAPI và bản audit | `[spec][audit] Audit AI-generated OpenAPI file` |

Commit không thuộc phạm vi nào dùng mục 3.2 (`[setup]`, `[skill]`, `[report]`, `[forms]`).

### 8.4 GitHub Issues

Bug của HW06 báo ở repo này, dùng template Bug report, chọn nền tảng "API (backend)".

- Ai báo: Mỗi người báo bug trên nhóm endpoint của FR mình chọn.
- Bug đã có issue (ví dụ #44 đến #49, #60 đến #69, #85, #87, #121): Không tạo issue mới. Bình luận vào issue cũ, ghi rõ "HW06", tên request trong collection, ảnh Postman hoặc Newman.
- Đề §6.5: Mỗi issue có ảnh. Báo cả bug AI bỏ sót (tìm ra nhờ test case tự thêm).

Tiêu đề:

```
[MSSV][FR-xx][API] Mô tả ngắn: Hành vi sai so với đặc tả
```

Ví dụ (giả định, chỉ minh họa cách viết): `[2312xxxx][FR-xx][API] PUT /api/... trả 200 khi user thường gọi API admin`

Label: Dùng tiếp `severity: *` (cách chọn ở mục 4.3) và `pool: *`, cùng `platform: api`. Thêm các label sau:

| Label | Ý nghĩa | Màu |
|---|---|---|
| `hw: HW06` | Issue của HW06, để lọc trang Issues khi chụp ảnh nộp bài | `#0E8A16` |
| `technique: state` | Tìm ra nhờ test case chuyển trạng thái | `#5319E7` |
| `technique: security` | Tìm ra nhờ test case bảo mật (SEC-01 đến SEC-07, IDOR, leo quyền) | `#5319E7` |
| `technique: schema` | Tìm ra nhờ kiểm schema của response | `#5319E7` |
| `ai: missed` | Chỉ test case tự thêm mới tìm ra, test case AI sinh bỏ sót | `#F9D0C4` |

Test case phân hoạch miền dùng `technique: EP` hoặc `technique: BVA` như cũ.

Mỗi issue gắn đủ: 1 `severity` + 1 `pool` + `platform: api` + ít nhất 1 `technique` + `hw: HW06`. Bug AI bỏ sót gắn thêm `ai: missed`.

Bằng chứng trong issue:

- Ít nhất 1 ảnh thấy rõ lỗi: Request và response trong Postman, hoặc dòng fail trong Newman HTML report.
- Mã test case, tên request trong collection, method, URL, body gửi đi, mã response, body nhận về.

### 8.5 Môi trường EShop cho HW06

Các điểm ở mục 7.5 vẫn đúng: Chỉ cần backend, mỗi lần khởi động DB bị xóa và seed lại, khóa tài khoản khác đặc tả, giỏ hàng nằm trong RAM. Thêm cho HW06:

- Base URL `http://localhost:3000`. Đề §11 chấp nhận `localhost` hoặc `127.0.0.1` trong output Newman.
- Trạng thái đơn hàng: DB seed không có đơn nào. Test chuyển trạng thái phải tự tạo đơn (thêm giỏ, thanh toán) rồi dùng `PUT /api/admin/orders/:id/status` để đưa đơn tới trạng thái cần test.
- CI trên GitHub Actions: Runner phải tự clone EShop, cài và chạy backend trước khi chạy Newman.
- Postman monitor và mock server chạy trên cloud của Postman nên không gọi được `localhost`. Monitor có thể chạy vào mock server.
