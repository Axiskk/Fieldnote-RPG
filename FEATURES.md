# FIELDNOTE / RPG — Danh sách chức năng hiện có (`v2.8.0`)

Tài liệu tổng hợp toàn bộ chức năng đang hoạt động trong ứng dụng web **FIELDNOTE / RPG** (PWA, **STAT algorithm v2**).

---

## 1. Nền tảng & Cài đặt (PWA)
- Chạy bằng **HTML, CSS và JavaScript thuần**, không cần framework hay máy chủ riêng.
- Cài trực tiếp lên **màn hình chính Android** (mở toàn màn hình, hỗ trợ **offline** nhờ `sw.js`).
- Giao diện ưu tiên **điện thoại** và tương thích **máy tính**, thanh điều hướng **5 mục**: **Overview · Skills · Milestones · Records · Settings**.
- Biểu tượng ứng dụng đồng màu nền màn hình chờ (`#101820`), không viền hộp.
- **Lưu ý triển khai GitHub Pages:** File chính phải tên là **`index.html`** ở thư mục gốc (không xóa `index.html` để tránh lỗi **404**).

---

## 2. Màn hình Tổng quan (Overview)
- **Hồ sơ nhân vật:** Tên hiển thị, tổng XP, thanh tiến độ cấp độ và danh hiệu theo cấp (`Initiate`, `Apprentice`, `Practitioner`, `Specialist`, `Veteran`, `Master`).
- **Dòng động lực trong ngày:**
  - Khi đã có XP hôm nay: `Today: +XX XP · Keep the momentum going.`
  - Khi chưa có XP hôm nay: `One small rep today beats zero.`
- **Lưới 4 chỉ số `2×2` (`WIT`, `STR`, `END`, `DIS`):**
  - Hiển thị đồng thời **điểm `0–100`** và **cấp độ `LVL 0–6`**.
  - Chạm vào từng ô để mở trang chi tiết, xem thành phần điểm và ghi nhận đánh giá.
- **Today & this week:** Bảng check-in nhanh nhiệm vụ ngày/tuần ngay trên trang chủ.
- **Current focus:** Hiển thị tối đa 3 cột mốc chưa hoàn thành.
- **Recent achievements:** Hiển thị 3 thành tựu mới nhất.

---

## 3. Hệ thống XP & Cấp độ
- **Công thức tăng dần:**
  $$\text{XP cần để lên cấp } L \to L+1 = 250 + 150 \times (L - 1)$$
  - `L1 → L2`: `250 XP` · `L2 → L3`: `400 XP` · `L3 → L4`: `550 XP` · `L6 → L7`: `1,000 XP` · `L10 → L11`: `1,600 XP`.
- **Tách biệt rõ ràng:** XP chỉ phản ánh **cột mốc và nhiệm vụ đã hoàn thành**, **không** tự động làm tăng điểm chỉ số.
- **Chống cộng trùng XP:** Kiểm tra qua danh sách giao dịch (`transactions`) để không cộng XP hai lần cho cùng một cột mốc.

---

## 4. Hệ thống 4 Chỉ số — `STAT algorithm v2` (`WIT`, `STR`, `END`, `DIS`)
Mỗi chỉ số có trang chi tiết gồm: **Điểm (`0–100`)**, **Cấp (`L0–L6`)**, **trạng thái (`Unassessed` / `Partial` / `Complete` / `Stale` > 180 ngày)**, **xu hướng `1M / 3M / 6M`**, **danh sách mốc chuẩn** và **lịch sử đánh giá** (có thể xóa bản ghi nhập nhầm).

### Thang quy đổi chung
- `0` / chưa đánh giá → `L0 · Baseline`
- `1–19` → `L1 · Foundation`
- `20–34` → `L2 · Elementary`
- `35–54` → `L3 · Intermediate`
- `55–74` → `L4 · Advanced`
- `75–89` → `L5 · Proficient`
- `90–100` → `L6 · Expert`

### Cách đo từng chỉ số (`v2.8.0`)
- **`WIT` (Reasoning & Analysis — thay cho `INT`):**
  - Trung bình đều **3 mảng** (chỉ hiện điểm tổng khi đã đánh giá đủ cả 3):
    1. **Fluid Reasoning**
    2. **Logical & Critical Thinking**
    3. **Quantitative Reasoning**
  - Năng lực ngoại ngữ (English/CEFR/IELTS) được tách sang theo dõi trong **Skills**.
- **`STR` (Strength):**
  - **50% Powerlifting:** **Big 3 Strength Ratio** (Squat, Bench Press, Deadlift — tổng 1RM ước tính theo Epley chia cho cân nặng cơ thể).
  - **50% Calisthenics:** Trung bình các bài **Pull-ups**, **Weighted Dips**, **Pistol Squats**.
- **`END` (Endurance):**
  - Tổng hợp có trọng số: **50% chạy 5 km** + **30% Plank** + **20% Dead hang**.
  - Bài kiểm tra nền hiếu khí (**Aerobic baseline**) được theo dõi riêng, **không** ảnh hưởng điểm tổng `END`.
- **`DIS` (Discipline):**
  - Tính trên cửa sổ **30 ngày trọn vẹn gần nhất** (không tính ngày chưa kết thúc / tuần chưa kết thúc):
    - **40% Consistency** (tỉ lệ tuần đạt ≥ 50% mục tiêu)
    - **35% Reliability** (tỉ lệ kỳ hoàn thành đủ 100% mục tiêu)
    - **25% Completion** (tổng lượt hoàn thành ÷ tổng lượt dự kiến)
  - Lưu **lịch sử thay đổi cấu hình nhiệm vụ** (`missionConfigHistory`) và **nhiệm vụ đã lưu trữ** (`archivedMissions`) để tính điểm quá khứ chính xác.

---

## 5. Nhiệm vụ Tuần & Ngày (Missions)
Nằm trong mục **Milestones → Missions** (và check-in nhanh ở **Overview → Today & this week**):
- **Nhiệm vụ tuần (`Weekly`, thứ Hai → Chủ Nhật):** Mục tiêu `1–14` lần/tuần; mặc định **10% XP** của cột mốc liên kết; cộng/trừ XP theo **tỉ lệ chính xác** khi bấm `+` / `−`.
- **Nhiệm vụ ngày (`Daily`):** Nút bật/tắt nhanh `Mark` / `✓ Done`; mặc định **25% XP nhiệm vụ tuần** (`2.5%` XP cột mốc, số nguyên, tối thiểu `1 XP`).
- Hỗ trợ **thêm, sửa** (lưu mốc ngày có hiệu lực để không làm sai lịch sử `DIS`) và **xóa/lưu trữ** nhiệm vụ (giữ nguyên XP đã kiếm).

---

## 6. Kỹ năng (Skills)
- Phân nhóm tự động theo danh mục (kèm 8 danh mục gợi ý, vẫn cho nhập tự do), sắp xếp theo bảng chữ cái (`Uncategorized` cuối cùng).
- Thiết lập cấp độ `0–6`, **ghi chú tiêu chí tiến bộ**, thanh tiến độ cột mốc hoàn thành.
- Hỗ trợ **thêm, sửa, xóa** (khi xóa, cột mốc liên kết giữ nguyên ở `General / not linked`).

---

## 7. Cột mốc (Milestones) & Xác minh
- Thanh chuyển đổi gọn **`Milestones | Missions`**.
- Gợi ý XP tự động khi tạo mới theo hạng bằng chứng: `C = 100`, `B = 200`, `A = 400`, `S = 750`.
- Thẻ **Verify milestone** trực tiếp để ghi kết quả, nguồn đánh giá và ghi chú trước khi cộng XP.
- Hỗ trợ sửa cột mốc chưa hoàn thành; xóa cả cột mốc chưa/đã hoàn thành (tự đồng bộ xóa bên **Records** và trừ lại đúng số XP).

---

## 8. Hồ sơ Thành tựu (Records / Achievements)
- Lưu đầy đủ ngày hoàn thành, XP, hạng bằng chứng, kỹ năng, nguồn đánh giá, kết quả và ghi chú.
- Có nút **Delete** đồng bộ với **Milestones** và **XP**.

---

## 9. Trải nghiệm & Phản hồi
- **Âm thanh Web Audio API** (không cần file MP3): bíp nhẹ, chuông đôi hoàn thành, hợp âm đi lên khi **Level Up**.
- **Rung Android (`navigator.vibrate`)**, **toast thông báo**, hiệu ứng nảy số XP, phát sáng thanh tiến độ.
- Bật/tắt âm thanh, rung và nút **Test chime** trong **Settings → Feedback**.

---

## 10. Cài đặt, Sao lưu & An toàn dữ liệu
- Đổi tên hồ sơ, nút **Install app** (PWA), xuất/nhập bản sao lưu `.json` có kiểm tra dữ liệu (`normalizeData`), cảnh báo lỗi lưu bộ nhớ, đặt lại dữ liệu cục bộ.
- Lưu bằng `localStorage` (khóa `fieldnote_rpg_v1`), không hết hạn như cookie phiên.

---

## Lịch sử phiên bản tóm tắt
- **`v2.0.0`** — Chuyển sang PWA (cài lên Android, chạy offline, sao lưu & kiểm tra dữ liệu an toàn).
- **`v2.1.0`** — Thêm đánh giá chỉ số `INT`, `STR`, `END` và đường cong XP mới (`250 + 150×(L-1)`).
- **`v2.1.1`** — Sửa lỗi bố cục thẻ chỉ số và nhãn cấp độ trên màn hình điện thoại hẹp.
- **`v2.2.0`** — Thêm sửa/xóa kỹ năng và sửa cột mốc chưa hoàn thành.
- **`v2.3.0`** — Gợi ý XP theo hạng bằng chứng, thẻ xác minh cột mốc và lưu nguồn/kết quả.
- **`v2.3.1`** — Cho phép xóa cột mốc/bản ghi đã hoàn thành (đồng bộ trừ XP).
- **`v2.4.0`** — Phân nhóm kỹ năng theo danh mục, gợi ý 8 danh mục, thanh tiến độ và tiêu chí tiến bộ.
- **`v2.5.0`** — Thêm chỉ số xu hướng `1M / 3M / 6M` trong từng trang chỉ số.
- **`v2.6.0`** — Thêm chỉ số `DIS`, nhiệm vụ tuần/ngày (XP theo tỉ lệ) và lưới chỉ số `2×2`.
- **`v2.7.0`** — Thêm âm thanh, rung Android, toast thông báo, hiệu ứng thanh XP và dòng động lực trong ngày.
- **`v2.7.1`** — Chỉnh biểu tượng ứng dụng hòa vào nền màn hình chờ Android (`#101820`).
- **`v2.8.0`** — Nâng cấp **STAT algorithm v2**: đổi `INT` → `WIT` (3 mảng tư duy đều nhau), nâng cấp `STR` (50% Powerlifting + 50% Calisthenics gồm weighted dips & pistol squats), `END` có trọng số + aerobic baseline riêng, `DIS` (40% consistency + 35% reliability + 25% completion) kèm lịch sử cấu hình/lưu trữ nhiệm vụ và cảnh báo dữ liệu cũ (`Stale` > 180 ngày).
