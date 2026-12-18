# Tổng hợp công việc Jira và gợi ý nội dung CV

- **Người được tổng hợp:** danglm2
- **Ngày tổng hợp:** 25/11/2026
- **Nguồn:** Jira, các công việc hiện có assignee là người dùng.
- **Truy vấn:** `assignee = currentUser() ORDER BY created DESC`
- **Phạm vi:** Tất cả project truy cập được, không giới hạn thời gian hoặc trạng thái; bao gồm Task, Sub-task, Story, bugs và các loại công việc khác.

> Báo cáo phản ánh các công việc hiện vẫn được giao cho bạn tại thời điểm truy xuất, không bao gồm đầy đủ các việc từng giao cho bạn rồi chuyển assignee. Trạng thái Jira và nội dung ticket là bằng chứng về phạm vi được giao, không tự chứng minh quyền sở hữu duy nhất, việc đã merge code hoặc đã phát hành production.

## 1. Tổng quan

Đã rà soát **373 công việc**, với 373 issue key duy nhất. Kết quả tìm kiếm đã đến trang cuối (`isLast = true`, không còn continuation token).

### Phân bố theo project

| Project | Số công việc |
|---|---:|
| BDSVH | 316 |
| BDSKD | 32 |
| BDSTM | 24 |
| BDXD | 1 |
| **Tổng** | **373** |

### Phân bố theo trạng thái hiện tại

| Trạng thái | Số công việc |
|---|---:|
| Done | 274 |
| Closed | 69 |
| BA Closed | 2 |
| QC Closed | 5 |
| New | 2 |
| In Progress | 1 |
| In Review | 1 |
| Ready for Test | 2 |
| QC Done | 1 |
| Cancelled | 11 |
| WON'T FIX | 5 |
| **Tổng** | **373** |

- **343** công việc đang ở trạng thái Done hoặc Closed.
- **7** công việc ở BA Closed hoặc QC Closed.
- **7** công việc ở New, In Progress, In Review, Ready for Test hoặc QC Done.
- **16** công việc ở Cancelled hoặc WON'T FIX; không nên đưa vào thành tích đã hoàn thành.

Các bản ghi trả về có ngày tạo từ **31/01/2026 đến 25/11/2026**. Đây không phải căn cứ xác định thời gian làm việc tại công ty hoặc thời điểm thực tế hoàn thành công việc.

[Truy vấn Jira toàn bộ công việc hiện được giao](https://vin3s.atlassian.net/issues/?jql=assignee%20%3D%20currentUser%28%29%20ORDER%20BY%20created%20DESC)

**Lưu ý:** `currentUser()` phụ thuộc người đang mở liên kết. Truy vấn trên sẽ hiển thị công việc của người mở, không phải lúc nào cũng là danglm2. Báo cáo này là bản tổng hợp tại thời điểm truy xuất, không phải bản export chi tiết từng dòng của 373 ticket.

## 2. Tổng hợp các nhóm kinh nghiệm

### 2.1. Hiện đại hóa ứng dụng iOS

Phạm vi Jira ghi nhận:

- Nâng cấp thư viện và thay thế API deprecated.
- Dọn CocoaPods và framework native không còn sử dụng.
- Xử lý font, layout và các cảnh báo tương thích.
- Cập nhật navigation bar, tab bar và giao diện theo phiên bản hệ điều hành.
- Chuyển đổi UIScene lifecycle.

**Ví dụ:** BDSTM-2535 đến BDSTM-2542; BDSVH-8952.

[Nguồn: BDSTM-2536 — Dọn thư viện CocoaPods và nâng cấp pod](https://vin3s.atlassian.net/browse/BDSTM-2536)

### 2.2. Xử lý build và tương thích nền tảng

- Khắc phục build/chạy trên Apple Silicon Simulator.
- Xử lý SDK không có simulator slice, điều chỉnh cấu hình Pods và liên kết framework.
- Tách phần SDK thật và stub phục vụ simulator.

Ticket BDSVH-9407 ghi nhận build/chạy được trên simulator, nhưng cũng nêu giới hạn: đăng ký khuôn mặt, quét QR vé xe và định vị trong nhà không hoạt động trên simulator; chưa kiểm tra lại Release từ DerivedData sạch.

**Ví dụ:** BDSVH-9407, BDSVH-9410.

[Nguồn: BDSVH-9407 — Chạy app trên Simulator Apple Silicon](https://vin3s.atlassian.net/browse/BDSVH-9407)

### 2.3. Xác thực và bảo mật mobile

- Microsoft SSO, nâng cấp LoginAD sang PKCE và bổ sung 2FA.
- Đăng nhập sinh trắc học và xử lý refresh token.
- Tham gia xử lý các finding ANBM/SCA, cấu hình bảo mật và các luồng liên quan WebView/deeplink.
- Trên Android: gắn việc giải mã refresh token với xác thực sinh trắc học bằng Keystore/CryptoObject.

**Ví dụ:** BDSVH-469, BDSVH-545, BDSVH-8967, BDSVH-9294.

- [BDSVH-8967 — Nâng cấp LoginAD sang PKCE](https://vin3s.atlassian.net/browse/BDSVH-8967)
- [BDSVH-9294 — Bảo vệ refresh token bằng sinh trắc học](https://vin3s.atlassian.net/browse/BDSVH-9294)

### 2.4. Phát triển tính năng mobile

- Gọi thang máy, lịch sử và danh sách yêu thích.
- Phân ca: ca của tôi, ca của nhân viên và thêm phân ca.
- Đăng ký khuôn mặt, xác thực và đăng tải giấy tờ.
- Thông báo đẩy, profile, tin tức, routing/deeplink và tích hợp Intercom.

**Ví dụ:** BDSVH-4190, BDSVH-6520–6524, BDSVH-6670, BDSVH-7041–7042, BDSVH-7858–7864.

[Nguồn: BDSVH-4190 — Nhóm tính năng gọi thang máy](https://vin3s.atlassian.net/browse/BDSVH-4190)

### 2.5. Hiệu năng và độ ổn định

- Áp dụng Kingfisher downsampling tại khoảng **30 cell/view**.
- Cache việc đăng ký NIB để tránh xử lý lặp khi cuộn danh sách.
- Tránh reload khi chọn lại cùng trung tâm thương mại và dọn file thừa.
- Tối ưu tải API; xử lý crash Realm, truy cập mảng và vòng đời đối tượng.
- Tích hợp Sentry để hỗ trợ theo dõi lỗi.

**Ví dụ:** BDSTM-2549; BDSVH-3476–3478, BDSVH-8688, BDSVH-9334–9338.

- [BDSTM-2549 — Tối ưu tải ảnh, danh sách và dọn file thừa](https://vin3s.atlassian.net/browse/BDSTM-2549)
- [BDSVH-8688 — Tích hợp Sentry](https://vin3s.atlassian.net/browse/BDSVH-8688)

### 2.6. CI/CD và quy trình phát triển

- Xây dựng build pipeline cho ứng dụng.
- Cập nhật CI/CD và tài liệu bàn giao cho DevOps.
- Tích hợp GitLab CI, pre-commit hook và CODEOWNERS.
- Trên Android: fastlane, Makefile và phân phối bản build qua Firebase App Distribution.

**Ví dụ:** BDSVH-3480–3481, BDSVH-4885, BDSVH-9573; BDSTM-2531.

- [BDSVH-9573 — Cập nhật CI/CD và tài liệu DevOps](https://vin3s.atlassian.net/browse/BDSVH-9573)
- [BDSTM-2531 — fastlane, Makefile và Firebase App Distribution](https://vin3s.atlassian.net/browse/BDSTM-2531)

### 2.7. Kiến trúc và tài liệu kỹ thuật

- Refactor source code và routing.
- Tách component dùng chung, chuẩn hóa tổ chức code.
- Soạn tài liệu kiến trúc module, MVVM, Reactive/Rx và RxFlow cho người mới.

**Ví dụ:** BDSVH-3857, BDSVH-4883, BDSVH-9408–9409.

**Giới hạn:** BDSVH-9408 ghi rõ README đã sửa nhưng chưa commit tại thời điểm mô tả.

[Nguồn: BDSVH-9408 — Tài liệu kiến trúc và Reactive](https://vin3s.atlassian.net/browse/BDSVH-9408)

### 2.8. Android

- Hỗ trợ thiết bị 16 KB page size và màn hình lớn/máy gập.
- Xử lý crash liên quan R8 và nâng cấp thư viện.
- Bảo mật sinh trắc học, cấu hình release/UAT và các vấn đề giao diện theo phiên bản Android.

**Ví dụ:** BDSVH-428, BDSVH-9286–9295; BDSTM-2530.

[Nguồn: BDSVH-9295 — Hỗ trợ màn hình lớn](https://vin3s.atlassian.net/browse/BDSVH-9295)

### 2.9. SaleKit và ứng dụng kinh doanh bất động sản

- Danh sách, tìm kiếm và chi tiết dự án/phân khu/tòa.
- Quỹ căn, tài liệu pháp lý và tài liệu chính sách bán hàng.
- Preview/download tài liệu và tích hợp entrypoint SaleKit vào Call Screen.

**Ví dụ:** BDSKD-3376–3384, BDSKD-3631–3638.

[Nguồn: BDSKD-3636 — Preview/download tài liệu](https://vin3s.atlassian.net/browse/BDSKD-3636)

### 2.10. Web, CMS và miniapp

- Website/CMS BVVC: giao diện, API nội dung và upload file.
- Hỗ trợ triển khai staging, go-live và xử lý finding bảo mật.
- Quản lý vai trò, phân quyền menu/chức năng và cây đơn vị.
- Giao diện miniapp HTML/CSS.

**Ví dụ:** BDSVH-969, BDSVH-1180–1185, BDSVH-1310–1316, BDSVH-2401–2443.

[Nguồn: BDSVH-969 — Xây dựng Website BVVC](https://vin3s.atlassian.net/browse/BDSVH-969)

## 3. Định hướng nội dung CV

### Định vị đề xuất

**iOS Developer / Mobile Engineer — phát triển tính năng, hiện đại hóa ứng dụng, bảo mật và ổn định sản phẩm.**

Kinh nghiệm nổi bật không chỉ là sửa lỗi, mà còn bao gồm phát triển tính năng nghiệp vụ, tích hợp xác thực, xử lý tương thích SDK/framework, tối ưu hiệu năng và xây dựng quy trình phát hành.

### Giới thiệu ngắn — bản nháp

> Mobile Engineer tập trung vào phát triển và hiện đại hóa ứng dụng iOS, có kinh nghiệm triển khai tính năng nghiệp vụ, tích hợp xác thực, xử lý các vấn đề bảo mật, tối ưu hiệu năng và xây dựng quy trình CI/CD. Đồng thời có kinh nghiệm tham gia phát triển Android, miniapp và tích hợp hệ thống.

### Bullet kinh nghiệm có thể sử dụng

> Chỉ giữ các ý phản ánh đúng đóng góp trực tiếp của bạn. Với công việc có mô tả chưa commit, chưa kiểm chứng hoặc chưa nghiệm thu, cần xác nhận lại trước khi trình bày như thành tích hoàn thành.

- **Phát triển tính năng mobile từ giao diện đến tích hợp API** cho các luồng gọi thang máy, lịch sử/yêu thích, phân ca, đăng ký khuôn mặt, thông báo và quản lý tài khoản.
- **Hiện đại hóa ứng dụng iOS** thông qua nâng cấp CocoaPods, loại bỏ thư viện/framework không còn sử dụng, thay thế API deprecated và cập nhật giao diện theo phiên bản hệ điều hành.
- **Triển khai và nâng cấp các luồng xác thực**, bao gồm Microsoft SSO, PKCE, 2FA và sinh trắc học; tham gia khắc phục các finding bảo mật ứng dụng.
- **Tối ưu tải ảnh và hiển thị danh sách** bằng Kingfisher downsampling tại khoảng **30 cell/view**, cache đăng ký NIB và loại bỏ các lần reload không cần thiết.
- **Cải thiện độ ổn định ứng dụng** bằng xử lý các nhóm crash liên quan đến Realm, truy cập mảng và quản lý vòng đời đối tượng; tích hợp Sentry để hỗ trợ theo dõi lỗi.
- **Xây dựng và duy trì build pipeline/CI/CD**, phối hợp bàn giao tài liệu cho DevOps và xử lý các vấn đề tương thích SDK/framework khi build trên Apple Silicon Simulator.

### Điều chỉnh theo vị trí ứng tuyển

**Với vị trí iOS chuyên sâu:**

- Ưu tiên xử lý simulator/SDK, hiệu năng, crash, bảo mật và kiến trúc module.
- Trình bày Android/Web/CMS như kinh nghiệm bổ trợ, không để lấn át chuyên môn chính.

**Với vị trí Mobile Engineer đa nền tảng:**

- Bổ sung kinh nghiệm Android 16 KB page size, biometric Keystore và R8.
- Nhấn mạnh khả năng làm việc với CI/CD, fastlane và Firebase App Distribution.

## 4. Những điểm chưa nên khẳng định quá mức

### Không đồng nhất số ticket với thành tích độc lập

Không viết “hoàn thành 373 task”. Tổng số có cả việc bị hủy, không sửa và chưa kết thúc; đồng thời bao gồm cả parent và sub-task, không tương đương 373 tính năng độc lập.

### Không tự thêm số liệu tác động

Dữ liệu đã đọc chưa cung cấp số đo trước/sau đủ để viết:

- Giảm crash X%.
- Tăng tốc ứng dụng Y%.
- Giảm thời gian build Z%.

Có thể mô tả kỹ thuật và phạm vi tối ưu; không tự suy ra tỷ lệ cải thiện.

### Done không tự chứng minh đã merge hoặc release

Một số ticket Duo mới ghi rõ thay đổi còn staged/chưa commit/chưa kiểm chứng. README ở BDSVH-9408 cũng ghi chưa commit. Không dùng các ticket này để khẳng định đã phát hành production nếu chưa có bằng chứng bổ sung.

- [BDSVH-9905 — Tab Bar iOS và Duo](https://vin3s.atlassian.net/browse/BDSVH-9905)
- [BDSVH-9408 — Tài liệu kiến trúc và Reactive](https://vin3s.atlassian.net/browse/BDSVH-9408)

### Không khẳng định đã khép toàn bộ finding bảo mật

- BDSVH-8250 và BDSVH-8238 đang ở **Ready for Test**.
- BDSVH-6703 đang ở **QC Done**.
- BDSVH-9463 còn ghi các bước thu hồi/đổi key và phê duyệt; việc ignore finding không thay thế cho thu hồi key.

Nguồn:

- [BDSVH-8250](https://vin3s.atlassian.net/browse/BDSVH-8250)
- [BDSVH-8238](https://vin3s.atlassian.net/browse/BDSVH-8238)
- [BDSVH-6703](https://vin3s.atlassian.net/browse/BDSVH-6703)
- [BDSVH-9463](https://vin3s.atlassian.net/browse/BDSVH-9463)

### Không suy ra vai trò hoặc quyền sở hữu duy nhất

Assignee không đủ để xác nhận bạn là người duy nhất thực hiện, người thiết kế toàn bộ hệ thống hoặc giữ vai trò Lead.

Trong 373 ticket có **126 ticket không có mô tả**; một phần phạm vi chỉ xác định được từ tiêu đề. Báo cáo đã rà toàn bộ danh mục và đối chiếu mô tả các nhóm chính, không xác minh repository, pull request hoặc toàn bộ lịch sử thay đổi.

## 5. Kết luận

Câu chuyện phù hợp nhất cho CV là:

> **Phát triển tính năng mobile kết hợp hiện đại hóa ứng dụng, bảo mật và ổn định sản phẩm.**

Nên chọn một số đóng góp tiêu biểu có thể giải thích rõ vấn đề, cách xử lý và kết quả kiểm chứng, thay vì liệt kê hàng trăm ticket hoặc chỉ ghi chung “fix bug”.
