# Changelog — dev-extensions/kernel

## [Unreleased]

### Moved
- **[28/12/2026] `tools/gdrive-mirror-cli` (Go) chuyển sang repo `server-tools`, thư mục `drive-sync/tham-khao/gdrive-mirror-cli`.**
  App ngừng vận hành, giữ để tham khảo; đồng bộ Google Drive ⇄ OneDrive nay do `drive-sync/drive-bisync.sh` chạy trên server.
  Lệnh PHP `gdrive:mirror:sync` không phụ thuộc app và giữ nguyên. File build sẵn nằm trong lịch sử git, commit `97ff9c2`.

### Added
- **[30/10/2026] `apps_telegram_send_message()` ghi `[Telegram::Sent]` kèm `message_id`.**
  Trước đây hàm `return` thẳng kết quả mà không ghi gì ⇒ **không có bằng chứng tin đã gửi ở bất kỳ
  đâu**. Cái giá đã trả thật đêm 29→30/10: chủ sản phẩm báo "lead không thấy thông báo", log chỉ có
  `TelegramSubJob is running` rồi im — không phân biệt được "đã gửi, người xem tìm sót" với "gửi
  hỏng"; mất một tiếng điều tra và ra kết luận SAI (tin đã tới, nằm ở nhóm Telegram khác).
  Nay ghi `message_id` (Telegram cấp — thứ duy nhất chứng minh tin nằm trên server của họ), `chat_id`,
  `message_thread_id`, `channel`. **CHỈ khoá định danh, KHÔNG ghi lại nội dung** — dòng
  `telegramDfOptions` phía trên đã chở nguyên văn tin kèm tên/SĐT khách vào log, không nhân đôi PII.
  Bọc `try/catch` + nullsafe: dòng chẩn đoán KHÔNG được làm hỏng một lượt gửi đã thành công (bài học
  từ `apps_cache_group_version()` cùng đợt — thêm log vào đường chạy nóng đã làm chết 3 ca test leadgen).
  Khối `catch` cũng chuyển sang nullsafe cùng lý do.

### Fixed (tiếp)
- **[29/10/2026] 🔴 Log chẩn đoán của `apps_cache_group_version()` làm CHẾT lượt ghi cache khi logger
  không dùng được.** Bản vá nhãn-duy-nhất ghi log WARNING ngay trên **đường chạy bình thường** (bản gốc
  chỉ ghi log trong `catch`), nên nó chạm ngữ cảnh mà `Log::channel()` trả `null` — ví dụ bộ test dùng
  `Log::spy()`. Khi đó `->warning()` ném `Error`, trào ngược qua `apps_cache_get_key()` lên
  `apps_cache_store()`; tệ hơn, khối `catch` ở đó lại gọi `apps_log($logger)->error(...)` cũng null ⇒
  **lỗi đã bắt được biến thành fatal và che mất nguyên nhân gốc**.
  Đã xảy ra thật: `LeadAssignmentNullDecisionLoggingTest` chết 3 ca (`Call to a member function error()
  on null` tại `helpers.php:2553`) — chính bộ test này XANH trước bản vá cache.
  Vá: (a) bọc `try/catch` quanh dòng log chẩn đoán — mất một dòng log không đáng đổi lấy một lượt ghi
  cache của lead; (b) 13 lời gọi `apps_log($logger)->` trong cả bộ `apps_cache_*` chuyển sang nullsafe
  `?->` để khối `catch` không bao giờ tự chết nữa.
  ⚠️ Port sang dòng v6 (PHP 7.4) phải viết lại `?->` — xem `CLAUDE.md` mục Nhánh.

### Removed
- **[29/10/2026] Xoá 2 test chết `tests/Unit/AppsGsheetWriteTest.php` và `AppsGsheetAppendSucceededTest.php`** —
  `vendor/bin/phpunit` fatal vì chúng gọi 5 hàm không còn tồn tại (`apps_gsheet_order_row`,
  `apps_gsheet_update_succeeded`, `apps_gsheet_is_grid_limit_error`, `apps_gsheet_is_transient_error`,
  `apps_gsheet_append_succeeded`). Đã kiểm tại nguồn: cả 5 đều **0 định nghĩa** trong toàn repo, bị gỡ
  bởi chuỗi revert `77ce80d`/`cdfc07f`.
  🔴 **KHÔNG viết test thay cho 5 hàm này.** Chúng bị gỡ **CÓ CHỦ ĐÍCH**: chủ sản phẩm chốt 27/09/2026
  giữ `append()` trần và **chấp nhận lỗi Filter/ẩn**, xử lý bằng cách dặn khách — xem khối cảnh báo
  "🔴🔴 ĐỪNG SỬA KHỐI GHI NÀY" trong `apps_google_sheet()`. Viết lại test cho chúng là vô tình dựng lại
  áp lực khôi phục một cơ chế đã trả giá để gỡ bỏ.
  Logic gsheet thuần **đang tồn tại** vẫn được phủ đủ bởi `AppsGsheetAppendRangeTest`
  (`apps_gsheet_append_range` + `apps_gsheet_range_starts_at_column_a`); `apps_gsheet_header_row()` cần
  Google API thật nên không unit-test được. Kết quả: `vendor/bin/phpunit` **144/144 xanh**.

### Fixed
- **[29/10/2026] 🔴 `apps_cache_*`: dữ liệu đã xoá SỐNG LẠI khi khoá phiên bản nhóm biến mất.**
  Versioned-namespace không xoá key thành viên, chỉ đổi con trỏ. Mốc khởi tạo là `0` ⇒ nếu khoá
  `cachever:<nhóm>` mất (FLUSHDB, đổi `maxmemory-policy` sang `allkeys-lru` rồi evict, dựng Redis mới)
  mà entry cũ CHƯA hết TTL, version quay về 0 và mọi key cũ được trỏ lại ⇒ phục vụ dữ liệu đã xoá về
  mặt logic. Đúng lớp sự cố 11/09/2026 (webhook chọn nhầm kênh đã xoá mềm).
  **Đã tái hiện**: test dựng kịch bản mất khoá, giá trị `kenh-da-xoa` QUAY VỀ trên code trước khi vá.
  Nay nhãn phiên bản là **chuỗi DUY NHẤT** `time()-<random>` thay vì số đếm tăng dần; "xoá nhóm" =
  đổi sang một nhãn chưa từng dùng.
  ⚠️ **Hai cách gieo đã thử và đều HỎNG, đừng quay lại**: (a) gieo `0` + đếm tăng — mất khoá là tua
  về 0, trùng ngay nhãn đầu; (b) gieo `time()` + đếm tăng — mất khoá trong CÙNG GIÂY ra đúng con số
  cũ, và nhóm bị xoá hơn 1 lần/giây thì bộ đếm vượt mặt đồng hồ nên mốc gieo lại rơi vào khoảng số
  ĐÃ DÙNG. Bản (b) từng được commit và test bắt được ngay. Nhãn không cần tăng dần — chỉ cần chưa
  từng dùng.
  Lợi ích phụ: nhãn ghi bằng `Cache::forever()` chạy đúng trên MỌI driver ⇒ lớp lỗi "xoá nhóm vô
  hiệu trên database/memcached" (vá riêng ở `5d1dde2`) biến mất tận gốc, không cần nhánh phòng cho
  `Cache::increment()` nữa. Ý đồ bản vá đó được giữ nguyên, chỉ đạt theo cách khác.
  Mỗi lần gieo lại nhãn ghi log WARNING kèm diễn giải (bình thường khi nhóm chạy lần đầu; là sự cố
  nếu nhóm đã chạy ổn định) để theo dõi vài ngày.
  Đã đo môi trường thật trước khi chọn: Redis `maxmemory-policy=volatile-lru` (khoá không TTL như khoá
  version KHÔNG bị evict) + `appendonly=no`/RDB (khôi phục nhất quán cả version lẫn dữ liệu) ⇒ xác suất
  thấp; `time()` là lưới đỡ cho các đường còn lại.
  Test: `AppsCacheVersionedNamespaceTest` (6 ca, ở repo app `dev/plugins/connection-core`) — 2 ĐỎ trước vá.
- **[29/10/2026] `apps_cache_flush(null, $group)` không có tác dụng trên driver database/memcached.**
  Xoá nhóm = `Cache::increment('cachever:<nhóm>')`, nhưng `DatabaseStore`/`MemcachedStore` trả `false`
  và KHÔNG tạo key khi key chưa tồn tại ⇒ version luôn là 0, mọi lần xoá nhóm đều vô hiệu, dữ liệu cũ
  được trả ra tới hết TTL. Nay `increment` trả `false` thì ghi `version + 1`. Redis/file/array không đổi.
  Kiểm bằng script giả lập 2 kiểu driver: FAIL trên code trước, OK sau khi sửa.

### Changed
- **[29/10/2026] `apps_cache_*` — chuyển sang versioned-namespace, bỏ danh sách thành viên nhóm (FIFO 100 key).**
  Theo `tasks/audit-he-thong-toi-uu-chuyen-sau.md` §2.5 (user đồng ý áp đề xuất này).
  - **Trước:** mỗi nhóm giữ một mảng tối đa 100 key thật (`Cache::get`/`Cache::forever` đọc-kèm-ghi, KHÔNG khoá).
    Nhóm vượt 100 key ⇒ key CŨ NHẤT bị xoá dù còn hạn (tự xoá dữ liệu còn sống). `apps_cache_flush(key)`
    đơn lẻ còn phải quét MỌI nhóm để dò-xoá key khỏi danh sách thành viên ⇒ O(số nhóm) round-trip.
  - **Nay:** mỗi nhóm chỉ giữ MỘT số nguyên "version" (`cachever:<groupSlug>`, mặc định 0). Key thật nhúng
    version (`{app}:{group}:v{N}:{key}`). Xoá cả nhóm = `Cache::increment()` — 1 lệnh, atomic (Redis — driver
    thật của app này), không cần biết key nào đang tồn tại. Key cũ tự hết hạn theo TTL gốc, không ai dọn tay.
    Xoá 1 key đơn lẻ (`apps_cache_flush($key)`, không group) không đổi — vẫn `Cache::forget()` trực tiếp.
  - **Giữ nguyên chữ ký** `apps_cache_get/store/flush/reset()` — nơi gọi không phải đổi gì.
  - Đổi định dạng khoá ⇒ **cache cũ coi như mất ở lần đầu deploy** (đọc theo khoá mới sẽ miss, tự nạp lại
    bình thường qua TTL — không phải mất dữ liệu, chỉ mất cache tạm thời).
  - **Giới hạn kiểm chứng tại kernel:** bộ test của repo này (`tests/Unit`, PHPUnit thuần không có Laravel
    container) không dựng được `Cache`/`Redis` facade. Xác minh thật nằm ở app tiêu thụ
    (`apis.pull.vn/dev/plugins/connection-core/tests/Feature/ConnectionListCacheInvalidationTest.php`) — test
    đó trước đây dựng trực tiếp khoá nội bộ cũ (`md5('group_'.slug)`) nên phải viết lại để đi qua API công
    khai (`apps_cache_get/store`) thay vì biết trước định dạng khoá — xem commit riêng ở repo app.

### Fixed
- **[29/10/2026] Sửa các lỗi đã xác định chắc chắn qua audit** (`tasks/audit-he-thong-toi-uu-chuyen-sau.md`).
  Mỗi mục có kiểm tra trước/sau; lỗi chưa tường minh để agent của app tích hợp tự xử lý
  (`tasks/kiem-thu-sau-trien-khai.md`).
  - `apps_phone_convert`: regex `[^0-9.]` giữ lại dấu chấm ⇒ `0982.311.866` không được chuẩn hoá. Nay `[^0-9]`.
  - `apps_leadgen_prepare_data`: gán nhầm `$data['mau_xe_ma_ban_quan_tam']` (biến không tồn tại) ⇒ trường
    này không bao giờ được chuẩn hoá. Nay `$lead[...]`, cùng giá trị chuẩn hoá với `model`/`dong_xe`.
  - `MemberBirthdayNotification`: member không có email ⇒ `toMail()` lỗi biến chưa định nghĩa; `catch` gọi
    `dd()` dừng tiến trình worker. Nay `via()` trả `[]` khi không có email; `catch` ghi log rồi ném lại.
  - `Collection::whereCaseInsensitive`: `strtolower` không hạ chữ có dấu (`ĐÀ NẴNG` ≠ `đà nẵng`). Nay `mb_strtolower`.
  - `routes/web.php`: gỡ `GET /test` — trỏ tới `KernelController@test` không tồn tại, luôn lỗi 500.
  - Google Sheets: `apps_google_sheet_update_by_log()` để lại range trên instance `Sheets` dùng chung ⇒ lượt
    đọc header kế tiếp đọc sai vùng. Nay dọn range trong `finally`, và đường đọc header dọn range trước `ranges()`.
  - `env()` gọi lúc chạy trả null khi `config:cache` (log level, URL login pull/vtiger, Telegram). Thêm
    `apps_env()`: đọc giá trị chụp sẵn ở `config('kernel.kernel.general.env.*')`, chưa có thì rơi về `env()`
    như cũ — không đổi hành vi khi không cache config.
  - Spread mảng key chuỗi (`...`) chỉ chạy từ PHP 8.1 (trả kết quả ghi Sheet, tuỳ chọn Telegram) ⇒ thay
    `array_merge`, kết quả y hệt; trên PHP 8.0 trước đây ném lỗi SAU KHI dòng đã ghi (gây ghi trùng khi thử lại).
  - `GDriveMirrorSync`: tên thư mục một cấp dài > 20 ký tự (vd "Marketing Materials 2026") bị nhận nhầm là
    Drive ID. Nay `looksLikeDriveId()` chỉ nhận `[A-Za-z0-9_-]{21,}`. Test `GDriveDriveIdDetectionTest`.
  - gdrive-mirror-cli: `--incremental` lấy start page token SAU khi liệt kê cây ⇒ thay đổi xảy ra trong lúc
    liệt kê bị bỏ sót vĩnh viễn. Nay lấy TRƯỚC khi liệt kê. Test `TestRun_IncrementalTokenTakenBeforeListing`
    (fail trên code cũ, pass trên code mới).
  - gdrive-mirror-cli: `--path D:\x` (giá trị tách bằng dấu cách) bị coi `D:\x` là folder ID. Nay giữ đúng
    giá trị cho cờ có giá trị. Test `TestExtractFolderIDs_SpaceSeparatedFlagValue`. `dist/` đã build lại.

- **[29/10/2026] Áp 2 đề xuất tối ưu rủi ro thấp từ `tasks/audit-he-thong-toi-uu-chuyen-sau.md`** (đã tự
  kiểm chứng tại nguồn trước khi sửa, theo quy trình "BẮT BUỘC" đầu tài liệu đó). Các đề xuất còn lại
  (giảm request Sheets, tách session khỏi route `api`, viết lại `apps_cache_*`) CHƯA áp — rủi ro/mức ảnh
  hưởng tới luồng ghi Sheet và mọi request API cần xác nhận riêng trước khi làm trên code đang chạy thật.
  - `FieldHelper::saveCustomFields`: 6 field × (1 SELECT + 1 INSERT/UPDATE), autocommit ⇒ 12 lần commit
    mỗi lead. Nay bọc `DB::transaction()` ⇒ còn 1 lần commit. KHÔNG đổi field nào được đọc/ghi, KHÔNG đổi
    `$data[$row['slug']]` (xem `tasks/kiem-thu-sau-trien-khai.md` mục B4 — đổi truy cập key là quyết định
    nghiệp vụ riêng, ngoài phạm vi sửa này). Giới hạn kiểm chứng: `DB::transaction()` cần container
    Laravel, bộ test của repo này (`tests/Unit`, PHPUnit thuần không có app) không dựng được — xác minh
    thực tế qua `test:guards` + smoke test ở app tiêu thụ (`apis.pull.vn`) sau khi cập nhật composer.
  - 5 hàm `apps_pull_login`/`apps_vtiger_login`/`apps_toyota_crm_login`/`apps_mmv_crm_login`/
    `apps_apollo_crm_login` (6 lời gọi `curl_init()`, kể cả bước getchallenge riêng của vtiger): trước đây
    KHÔNG hàm nào đặt `CURLOPT_CONNECTTIMEOUT`/`CURLOPT_TIMEOUT` ⇒ cURL mặc định chờ vô hạn, CRM đối tác
    treo là worker hàng đợi treo theo (đúng mô tả sự cố "đơ máy chủ" ghi sẵn trong comment dòng 1458).
    Nay thêm timeout qua `config('kernel.kernel.general.crm_login_timeout.{connect,total}')`, mặc định
    5s/20s. KHÔNG cache token, KHÔNG đổi `apps_pull_login()` gọi vòng về chính app, KHÔNG đổi nhánh trả
    lỗi — chỉ thêm trần thời gian (đúng bước "a" rủi ro thấp nhất trong 4 bước đề xuất của audit §2.3).

- **[Google Sheets][🔴 khối ghi dữ liệu] Lỗi "cột nhảy": lead bị ghi lệch sang phải +8 cột mỗi lượt (khách Thaco, 22–27/10/2026) — gốc rễ đã ĐO, đã sửa bằng cách neo range `'Tab'!A:A`.**

  **1. Triệu chứng.**
  - Sheet khách "Thaco CV_Raw Lead", tab `Raw Lead` (header A→M: Date, Name, Phone, Phiên bản, Nhu cầu, Khu vực,
    Địa chỉ, Showroom, Form Name, Form ID, Leadgen ID, Time, Additional data).
  - Từ 22/10/2026 12:38 (giờ VN), mỗi lead mới bắt đầu ở một cột xa hơn dòng trước ĐÚNG 8 cột: dòng 3605 ở `I`,
    3606 ở `Q`, 3607 ở `Y`, … dòng 3668 ở `CK:CW` (tab nở tới 101 cột). Thứ tự 13 ô TRONG từng dòng vẫn ĐÚNG; chỉ cột
    bắt đầu sai. API vẫn trả 200, `error=false`, không có log lỗi — lỗi IM LẶNG, khách phát hiện bằng mắt.
  - 66 lead bị ảnh hưởng (22/10 12:38 → 27/10 13:43). Người dùng đã sửa tay lại dữ liệu; code KHÔNG tự sửa/backfill.

  **2. Gốc rễ (đã đo, không phải suy đoán).**
  - Lời gọi ghi là `Sheets::…->sheetById()->append([$values])` của gói `revolution/laravel-google-sheets` với `range` =
    TÊN TAB, `insertDataOption` = `OVERWRITE` (mặc định của gói), `valueInputOption` = `RAW`. Kernel không chỉ định cột:
    Google `values.append` tự dò "bảng" trong cả tab rồi ghi từ CỘT ĐẦU của bảng nó dò ra.
  - Điều kiện kích hoạt: tab có dòng TRỐNG HOÀN TOÀN nằm giữa dữ liệu (xoá NỘI DUNG dòng bằng phím Delete thay vì
    "Delete row") VÀ các cột Địa chỉ/Showroom/Additional data (G, H, M) trống ở mọi lead. Khi đó Google coi khối bên phải
    (I..L) là bảng và ghi từ cột I; dòng vừa ghi lại có G/H-tương-ứng trống nên khối cuối của nó bắt đầu ở cột +8, dòng
    sau lại bắt đầu ở đó ⇒ tự lặp vô hạn.
  - Bằng chứng: (a) DB `leads.options → pushers.leadgen_notification_spreadsheet.data.updates.updatedRange`: lead tới
    22/10 07:39 (dòng 3604) đều `A…:M…`; lead 22/10 12:38 là `I3605:U3605`, rồi `Q3606`, `Y3607`, `AG3608`… (+8 mỗi lượt).
    (b) Lịch sử phiên bản của sheet (Drive revisions, so từng ô): bản 22/10 00:39 UTC có 0 dòng trống; bản 02:52 UTC (một
    người dùng của khách sửa tay) có 14 dòng trống hoàn toàn: 3511, 3516, 3520, 3530, 3531, 3556, 3558, 3565, 3567,
    3569, 3572, 3574, 3576, 3580; không đổi gì khác (độ rộng cột, lọc, validation, merge như cũ). (c) Tái hiện trên sheet
    thử dữ liệu giả cùng hình dạng — bảng ở mục 5.
  - ĐÃ BÁC BỎ: giả thuyết "cache/LKG header + `array_replace` lệch thứ tự cột" (mục 3.2 của `tasks/audit-gsheet-nhay-cot.md`
    lúc audit đầu). Thứ tự ô trong dòng luôn đúng, log 26/10 không có cảnh báo đọc header của Thaco. Khối sắp cột
    `array_replace` không liên quan lỗi này.

  **3. Thay đổi** (`helpers/helpers.php`, hàm `apps_google_sheet()` + hai hàm thuần mới).
  - Trước `append()`: dọn range của client dùng chung (`->range('')`), lấy tên tab bằng `->ranges()`; nếu tên tab không
    rỗng VÀ ô header đầu (`$headers[0]`, tức A1) không trống thì đặt `->range(apps_gsheet_append_range($tab))` =
    `'Tab'!A:A` (tên tab bọc nháy đơn, nhân đôi nháy đơn bên trong). Sau lượt ghi: `finally { ->range('') }`.
  - Mọi tham số khác KHÔNG đổi: vẫn `append([$values])` của gói, `RAW`, `OVERWRITE`; không tự tính dòng; không `values.update`.
  - Giữ cách cũ (không neo) khi: `$headers` rỗng hoặc `$with_keys=false` (A1 trống ⇒ bảng có thể cố ý bắt đầu ở cột
    khác), hoặc không phân giải được tên tab.
  - Log lỗi mới `[GSheet] Dòng vừa ghi KHÔNG bắt đầu ở cột A — nghi lệch cột` (kèm `updated_range`), qua
    `apps_gsheet_range_starts_at_column_a()`. CHỈ log: không đổi luồng, không chặn lead.
  - Hợp đồng ngầm của `A:A`: Google dò bảng chỉ qua cột A ⇒ mọi dòng lead PHẢI có giá trị ở cột A (Date). Dòng có dữ liệu
    nhưng ô A trống sẽ "vô hình" với lượt ghi sau và có thể bị GHI ĐÈ (vì OVERWRITE). Thaco: A luôn có (kiểm 27/10: duy nhất
    dòng 2174 có dữ liệu mà A trống — ghi chú tay ở D–F từ trước, không phải lead). Sheet khách mới: kiểm điều này.

  **4. Phần KHÔNG đổi và lịch sử liên quan.** Timeline theo git `helpers/helpers.php`:
  - 30/6 `82f7561` OP#3550: `append(…,'INSERT_ROWS')` + verify `updatedRows` (chống mất dòng khi tab bị Filter/ẩn).
  - 30/6 `fcccb52` OP#3551: chuyển sang `values.update A{count(cột A)+1}` ("miễn nhiễm Filter"); kèm `c19cbc1` OP#3552 (reset
    range — vì `range('A:A')`/`range('A{n}')` RÒ sang lượt ghi sau do client dùng chung), `45a54b7` OP#3553 (auto-grow),
    `3b89766` OP#3554 (retry/backoff), `780d76a` OP#3555.
  - SỰ CỐ NGHIÊM TRỌNG của bản `values.update`: ghi dồn nhiều lead + Google đọc-sau-ghi trễ ⇒ mọi lead đọc `count(A:A)`
    cũ ⇒ cùng ghi `A2` ⇒ ĐÈ lên nhau, mất lead im lặng cho mọi khách (sheet "Follow CRM - Teraco": 5/5 lead cùng
    `A2:G2`). Phân tích: `dev/plugins/lead/docs/AUDIT-gsheet-2026-07-04.md`.
  - 9/7 `b303f82` OP#3556: revert về `append(INSERT_ROWS)`. 21 phút sau `77edbeb` "revert to before 30/6" (message không ghi
    lý do) kéo code về `->append([$values])` trần ⇒ **từ 9/7 đến nay `insertDataOption` = OVERWRITE (mặc định của gói);
    INSERT_ROWS và verify `updatedRows` cũng đã mất.** Lý do gỡ `INSERT_ROWS` không được ghi trong
    commit message.
  - Chủ sản phẩm chốt 27/09/2026: giữ `append()` trần, chấp nhận lỗi Filter/ẩn, dặn khách không bật filter/ẩn dòng tab
    đích (comment "ĐỪNG SỬA KHỐI GHI NÀY" trong code). Chủ sản phẩm 27/10: "append là đúng và đang dùng; `.update` mới là
    thứ sinh lỗi". Bản sửa chỉ đổi PHẠM VI DÒ BẢNG, không đổi ai tính dòng cuối (vẫn là Google, phía server).

  **5. Kiểm chứng (27/10/2026).** Sheet thử dữ liệu giả, 3.604 dòng, G/H/M trống, 14 dòng trống đúng số dòng thật của
  Thaco, gọi đúng như kernel (`range` = tên tab, `OVERWRITE`) trừ cột "Range":

  | Kịch bản | Range | 3 lượt ghi liên tiếp |
  |---|---|---|
  | không có dòng trống | tên tab | A3605, A3606, A3607 |
  | 14 dòng trống (cách cũ) | tên tab | **I3605, Q3606, Y3607** (đúng như production) |
  | 14 dòng trống | tên tab + `INSERT_ROWS` | I, Q, Y — đổi insertDataOption KHÔNG cứu |
  | 14 dòng trống | `A:M` | I, I, I |
  | 14 dòng trống | `A1` / `A1:M1` | ghi vào chính các dòng trống 3511, 3516, 3520 |
  | 14 dòng trống | **`'Tab'!A:A`** | **A3605, A3606, A3607** |
  | xoá cả 3 dòng cuối | tên tab / `A:A` | I3602, Q3603 / **A3602, A3603** |
  | rác sẵn bên phải (3 dòng ở I…) | tên tab / `A:A` | AG3608, AO3609 / **A3605, A3606** (ghi chồng lên dòng rác) |
  | dòng ẩn 3600–3604 | tên tab / `A:A` | I3600 hai lần / A3600 hai lần — GHI ĐÈ dòng ẩn, như cũ, KHÔNG đổi |
  | G/H có dữ liệu | tên tab / `A:A` | đều A |

  - Qua chính `apps_google_sheet()` trên sheet thử: trước sửa I, Q, Y; sau sửa A, A, A (3 lượt trong CÙNG tiến trình ⇒
    chứng minh range đã được dọn, không rò).
  - TRÊN SHEET THẬT của khách (cùng id lỗi), khi sheet còn 12 dòng trống giữa bảng: lead thật 15:44:50 do hệ thống tự ghi →
    `A3669:M3669` (DB + đọc lại ô); 2 dòng test `ZZ-TEST-XOA-1/2` bắn qua `apps_google_sheet()` → `A3670`, `A3671`
    (đọc lại bằng API: đúng 13 cột A–M).
  - Test đơn vị: `tests/Unit/AppsGsheetAppendRangeTest.php` (12 ca: bọc nháy, nháy đơn trong tên, tên tab giống ô như
    `E1`, và `AG…`/`AW…` KHÔNG bị nhận nhầm là cột A).

  **6. Nếu tái diễn — cách phát hiện.**
  - Log kênh đang ghi sheet, dòng `[GSheet] Dòng vừa ghi KHÔNG bắt đầu ở cột A — nghi lệch cột`.
  - Chỉ-đọc DB: `SELECT created_at, JSON_UNQUOTE(JSON_EXTRACT(options,'$.pushers.leadgen_notification_spreadsheet.data.updates.updatedRange')) rng FROM leads WHERE hub_id='<hub>' AND created_at >= '<ngày>' ORDER BY created_at;`
    — cột bắt đầu ≠ `A` là lệch. Đọc thêm lịch sử phiên bản của sheet để tìm người/lúc sửa tay.

  **7. Chưa biết / giới hạn.**
  - Cách Google dò bảng không có tài liệu chính thức; kết luận dựa trên thực nghiệm 27/10 (mỗi kịch bản chạy một lần, sheet
    thử 26 cột) và có thể đổi theo thời gian — log ở mục 6 là lưới bắt.
  - Ghi dồn đồng thời (stress 27/10: 8 tiến trình × 3 lượt cùng lúc, dữ liệu giả, MỘT lần chạy): cách cũ (range = tên tab,
    OVERWRITE) Google báo 24 lượt thành công nhưng chỉ 9 `updatedRange` khác nhau (7 lượt cùng `A3605`) ⇒ ghi đè nhau;
    `A:A` + OVERWRITE: 22 thành công, còn 17 dòng; `A:A` + `INSERT_ROWS`: 24/24. Đây là STRESS vượt xa tần suất thật,
    KHÔNG phải bằng chứng khách mất lead (chưa khách nào báo). Chưa đo `INSERT_ROWS` với dòng ẩn/Filter. Chưa đổi gì ở
    phần này.
  - Test cũ `AppsGsheetWriteTest` và `AppsGsheetAppendSucceededTest` gọi các hàm đã bị `77edbeb` gỡ
    (`apps_gsheet_order_row`, `apps_gsheet_append_succeeded`, …) ⇒ "undefined function" từ trước, KHÔNG do thay đổi này;
    dọn riêng. Test mới dùng `#[DataProvider]` (PHPUnit ≥ 10).
- **[gdrive-mirror-cli] Tên local chuẩn hoá Unicode NFC — hết vòng lặp bản xung đột trên OneDrive do hai
  item Drive trùng tên chỉ khác NFC/NFD (2026-10-27).** Phát hiện khi rà log: mỗi lần `--push-to`, robocopy
  copy lại đúng 3 file (`New File`) và OneDrive sinh thêm 3 bản `-<máy>-N` (183→196 bản xung đột, 41/37/37
  bản trên 3 file). Gốc rễ ĐÃ ĐO trên đĩa: staging có 2 file hiển thị cùng tên, khác kích thước, một tên NFC
  (37 ký tự) một NFD (42 ký tự) — hai item Drive khác nhau (gõ trên Windows vs upload từ macOS). NTFS tách
  được, OneDrive coi là một tên. Khoá trùng cũ chỉ `ToLower` nên không thấy. Sửa: khoá so trùng mới
  `localpath.CollisionKey` (lower-case + NFC) và `logicalName()` so theo NFC ⇒ hai bản va chạm, bản sau nhận
  `_<id>` và được báo trong `name-duplicates/`. CHỈ khoá được chuẩn hoá, tên file giữ nguyên như Drive —
  bản đầu của fix này chuẩn hoá mọi tên về NFC và làm hỏng: rename-tracking dời 212 item, robocopy đẩy ~480
  file "mới" lên OneDrive cạnh bản NFD cũ (xung đột 196→242). `golang.org/x/text` từ indirect thành
  dependency trực tiếp. Các bản `-N` đã sinh KHÔNG tự mất (tool không xoá). Test:
  `TestCollisionKey_FoldsCaseAndNormalization`, `TestResolveSiblingNames_UnicodeNormalizationCollision`,
  `TestResolveSiblingNames_LoneNFDNameIsNotRewritten` (test đầu fail trước khi sửa). Kèm: `run-mirror.ps1` hết báo đỏ `NativeCommandError` và chữ Việt trong log hết vỡ
  (exe ghi log ra stderr bằng UTF-8).
- **[gdrive-mirror-cli] Thêm `find-name-twins.ps1` — quét/dọn cặp trùng tên NFC/NFD ở staging và OneDrive;
  README §11.7 ghi lại lần dọn thứ hai (2026-10-27).** OneDrive vẫn báo 63 lỗi "same name as another item"
  sau lần dọn bản xung đột: quét thấy 507 nhóm trùng (phần lớn là file con của 8 thư mục trùng). Diễn tập
  `robocopy /L` cho thấy push thật sẽ sinh lại lỗi vì **staging cũng chứa 7 cặp trùng** (do các lượt đổi tên
  trước đó; tool không bao giờ xoá file local). Đã chuyển (không xoá) 505 + 20 mục vào archive, chạy lại mục [2]
  để tool tải lại đúng tên Drive: staging và OneDrive đều 0 cặp, `robocopy /L` 0 file mới, không có bản xung đột
  mới. Script mặc định chỉ báo cáo (exit 3 nếu còn cặp), `-Apply` mới chuyển vào archive + `manifest.csv`. Test
  trên cây giả lập 5 tình huống: ban đầu bắt được lỗi gom nhóm (bản chạy trên dữ liệu thật không chạm tới vì 0
  nhóm), đã sửa rồi chạy report → `-Apply` → report lại. Không đổi code Go; exe trong `dist/` giữ nguyên
  (SHA-256 khớp bản đang chạy).
- **[gdrive-mirror-cli] `name-duplicates` nay bắt đúng case "Google-native trùng tên file thật"
  (Sheet/Doc/Slide không đuôi mở rộng, export ra trùng tên 1 file thường cùng thư mục).** Phát hiện
  thật 2026-10-26: Drive có cả 1 Google Sheet tên `Dịch Vụ Hosting - Domains` (native, Drive không
  lưu đuôi mở rộng) VÀ 1 file Excel thật `Dịch Vụ Hosting - Domains.xlsx` cùng thư mục — export của
  Sheet tự thêm `.xlsx`, trùng y hệt tên file thật. Đây là duplicate THẬT VĨNH VIỄN trên Drive (tái
  diễn ở MỌI lần mirror, không tự hết), nhưng `resolveSiblingNames` trước đó so `c.name` (tên Drive
  gốc, CHƯA thêm đuôi export) trực tiếp — 2 tên gốc không giống hệt byte-for-byte (`"...Domains"`
  so với `"...Domains.xlsx"`) nên bị xếp nhầm vào loại "trùng do sanitize ký tự" (bỏ qua, không báo
  cáo). Thêm hàm `logicalName()` (raw name + đuôi export NẾU LÀ Google-native) làm cơ sở so sánh
  thay vì `c.name` trực tiếp — bắt đúng cả 2 loại duplicate thật (tên gốc y hệt VÀ
  Google-native-trùng-file-thật) mà vẫn loại đúng trùng do sanitize ký tự (vì sanitize là hàm thuần
  của chính input, 2 input khác nhau chỉ trùng SAU sanitize mới là artifact, còn `logicalName` so
  sánh TRƯỚC sanitize). Test:
  `TestResolveSiblingNames_GoogleNativeVsLiteralFile_IsRealDuplicate` (`list_test.go`).
- **[gdrive-mirror-cli] `SanitizeComponent` nay cắt khoảng trắng ở ĐẦU tên, không chỉ cuối.** Phát
  hiện thật 2026-10-26: Drive item `" SOL24.0619 [in] PNJP E-Contract Management - Technical
  Proposal.pptx"` (khoảng trắng mở đầu) mirror xuống đúng tên gốc (NTFS cho phép) nhưng SharePoint/
  OneDrive — đích `--push-to` thật của hầu hết người dùng — từ chối đồng bộ tên bắt đầu/kết thúc
  bằng khoảng trắng, hiện thành mục "Sync issues" vĩnh viễn cho tới khi người thật tự đổi tên tay
  trên OneDrive. Cố ý KHÔNG cắt 1 dấu chấm đơn ở đầu (quy ước hidden-file `.env`/`.gitignore` — vẫn
  hợp lệ với SharePoint, chỉ cấm BẮT ĐẦU BẰNG HAI dấu chấm). Test:
  `TestSanitizeComponent_LeadingSpace`,
  `TestSanitizeComponent_LeadingSingleDotIsHiddenFileConventionNotTrimmed` (`localpath_test.go`).

### Added
- **[gdrive-mirror-cli] Report `name-duplicates/<folderTag>.md` — phát hiện duplicate THẬT trên
  Drive (2 Drive ID khác nhau, tên gốc y hệt nhau), tách bạch khỏi trùng do sanitize ký tự.**
  Phát hiện thật 2026-10-26: 1 file `.docx` bị lưu "Save As" trùng tên 2 lần cách nhau vài phút,
  sinh ra 2 Drive item khác ID, kích thước gần giống nhau — tool mirror đúng cả hai (gắn hậu tố ID
  cho bản đến sau, không đè/mất gì), nhưng log WARN cũ không phân biệt được đây là duplicate thật
  hay chỉ là 2 file khác nhau tình cờ sanitize ra cùng tên cục bộ (vd `a:b.pdf` và `a_b.pdf` cùng
  thành `a_b.pdf` — không phải duplicate). `resolveSiblingNames` (`internal/mirror/list.go`) nay so
  tên GỐC (trước sanitize) của 2 bên khi có collision: tên gốc y hệt → gắn `duplicateOfID`;
  `assembleItems` gom các cặp này vào `Stats.NameDuplicates`
  (`internal/report.NameDuplicate`/`NameDuplicateEntry`). Report mới
  (`internal/report/duplicates.go`: `BuildNameDuplicatesReport`/`WriteNameDuplicatesReport`) theo
  đúng lifecycle của `unexportable/*.md` — luôn ghi đè, phản ánh hiện trạng, tự xoá khi hết duplicate
  — liệt kê link Drive 2 bên để người thật so nội dung và tự xoá bản dư TRÊN DRIVE (tool không tự
  xoá). Test: `TestResolveSiblingNames_TrueDriveDuplicate_*`,
  `TestAssembleItems_TrueDuplicateRecordedInStats` (`list_test.go`),
  `TestBuildNameDuplicatesReport_*`/`TestWriteNameDuplicatesReport_*` (`duplicates_test.go`).
- **[gdrive-mirror-cli] Rename/move tracking — tự dời file/folder local theo Drive, không sinh
  duplicate khi Google Doc/Sheet/Slide bị đổi tên.** Trước đây khi 1 item đổi tên trên Drive (cùng
  ID, tên mới), lần mirror sau tạo file local tên mới nhưng KHÔNG xoá file cũ (tool không bao giờ
  xoá local) → 2 file cùng nội dung, chỉ khác tên, nằm cạnh nhau — dễ gặp và dễ nhầm nhất với
  export Google-native (`.docx`/`.xlsx`/`.pptx`...) vì cả 2 bản trông như file Office thật.
  `buildPlan` nay tra 1 chỉ mục Drive-ID → đường-dẫn-local-lần-trước (file JSON dùng chung với
  manifest `--incremental`, nhưng được ghi ở **mọi** lần chạy, không riêng khi bật
  `--incremental`); phát hiện ID cũ ở path khác → `os.Rename` tại chỗ sang path mới (không tải
  lại) thay vì tải mới + bỏ mặc bản cũ. Đổi tên 1 folder dời nguyên cả cây con trong 1 lệnh (nhờ
  thứ tự liệt kê depth-first, folder luôn đứng trước con). Mọi tình huống không chắc (bản cũ đã
  mất, đích đã có file, 2 đường dẫn khác ổ đĩa khiến rename lỗi) rơi về hành vi cũ — không bao giờ
  ghi đè/xoá. `internal/mirror/sync.go::applyKnownRename/loadRenameIndex`,
  `internal/mirror/incremental.go::persistItemIndex` (đổi tên từ `bootstrapIncrementalManifest`,
  bỏ điều kiện `cfg.Incremental` cho việc lưu chỉ mục — chỉ còn gate phần gọi Changes API riêng
  của `--incremental`). Summary cuối run có thêm dòng `Renamed`. Test:
  `TestBuildPlan_KnownRename_*` (`sync_test.go`).
- **[gdrive-mirror-cli] `--scan-duplicates` — quét phát hiện duplicate đã tồn tại TỪ TRƯỚC khi có
  rename-tracking.** Rename-tracking (mục trên) chỉ chặn duplicate MỚI từ nay — cây đã mirror từ
  trước (hoặc 1 lần chạy lỗi giữa đường) có thể đã có sẵn file mồ côi. Cờ mới, chạy thay cho 1 lần
  sync bình thường, chỉ liệt kê Drive + quét `--path`, KHÔNG tải/di chuyển/xoá gì. Chia 2 nhóm:
  "xác nhận trùng" (MD5 local khớp đúng MD5 Drive đang báo cho 1 item hiện tại — chỉ khả thi với
  file thường, Google-native không có MD5 từ Drive để so) và "nghi ngờ — cần tự soát" (không khớp
  được bằng MD5, có gợi ý cùng-thư-mục-cùng-đuôi khi tìm được nhưng không khẳng định — đúng nhóm
  mà duplicate dạng `.docx`/`.xlsx` thường rơi vào). Không bao giờ tự xoá/di chuyển — chỉ báo cáo.
  `internal/mirror/scan.go` (`ScanDuplicates`, `RenderDuplicateScanReport`), `main.go`. Test:
  `scan_test.go`.
- **[gdrive-mirror-cli] Fast-path bỏ qua hash MD5 lại cho file không đổi (delta-check).** Rà soát
  quá trình kéo dữ liệu Drive → local: với cây lớn ít thay đổi (ca phổ biến nhất — cron chạy lại
  định kỳ), `evaluateLocal` cũ luôn đọc lại TOÀN BỘ nội dung mỗi file size-khớp để tính MD5 so với
  Drive, dù file đó không đổi gì — chi phí đọc đĩa + CPU hash lặp lại trên TOÀN BỘ dung lượng cây
  mỗi lần chạy. `downloadItem` đã luôn gán `mtime` local đúng bằng `modifiedTime` của Drive sau mỗi
  lần tải thành công (`os.Chtimes`) — nên nếu size khớp VÀ mtime local khớp TUYỆT ĐỐI với mtime
  Drive đang báo, đó chỉ có thể là đúng bản đã tải thành công lần trước khớp MD5 đó, không cần đọc
  lại để hash nữa. Mọi trường hợp mtime không khớp tuyệt đối (lần tải đầu, nội dung thật sự đổi,
  filesystem không hỗ trợ `Chtimes`) vẫn hash đầy đủ như cũ — không giảm độ chính xác, chỉ bỏ việc
  đọc dư thừa khi câu trả lời đã chắc chắn. `internal/mirror/download.go::evaluateLocal`. Test:
  `TestEvaluateLocal_FastPath_SkipsHashWhenMTimeExactlyMatchesRemote`,
  `TestEvaluateLocal_FastPath_FallsBackToHashWhenMTimeDiffers` (`download_test.go`).
- **[gdrive-mirror-cli] `--push-to` — backup vào OneDrive/Google Drive/Dropbox nhanh mà vẫn an
  toàn, thay cho `--path` trỏ thẳng.** User yêu cầu backup thẳng vào OneDrive "nhanh nhất có
  thể" sau khi bản trước từ chối `--path` trỏ vào đó (xem mục Fixed cùng ngày bên dưới) — thay vì
  chỉ chặn, thêm đường đi CHÍNH THỨC: `--path` vẫn là local thuần (qua preflight, giữ nguyên
  state/`--incremental`), `--push-to=<thư mục OneDrive>` đẩy phần vừa tải sang đó ngay SAU khi
  mirror xong, trong CÙNG một lệnh. Bước tải (hay ghi đè dồn dập) không còn đụng thư mục sống;
  bước đẩy là MỘT thao tác gọn, chỉ ghi file thật sự mới/đổi (so size+mtime trước — giống hệt
  delta-check của chính tool) → lần chạy lặp lại gần như tức thời nếu không có gì đổi. Windows:
  `robocopy /E /MT:8` (đa luồng, có sẵn hệ điều hành); nơi khác: bộ copy Go tích hợp
  (`internal/mirror/push.go`), cùng atomic-write-then-rename như `downloadItem`. **Không `/MIR`,
  không xoá gì ở đích** — khớp triết lý "không bao giờ xoá file local" của cả tool. Vẫn còn rủi ro
  dư không thể loại bỏ 100% (giới hạn của chính OneDrive khi còn client sống canh thư mục), nhưng
  loại bỏ đúng nguyên nhân đã đo: ghi lặp dồn dập rải suốt phiên `--concurrency` cao, thay bằng
  một đợt ghi gọn. README §"Cách được khuyến nghị — --push-to", RUN-SAMPLES §3.12. Test:
  `internal/mirror/push_test.go` (11 test: skip-khi-giống-hệt, recopy-khi-đổi, không xoá file lạ ở
  đích, dung sai mtime 2s cho FAT32, diễn giải exit code robocopy).

### Fixed
- **[gdrive-mirror-cli] `--path` trỏ vào thư mục OneDrive/Google Drive/Dropbox đang sync sống →
  tự đẻ file trùng tên tăng dần mỗi lần chạy (sự cố thật, đã đo trên production).** `--path` được
  trỏ thẳng vào `C:\Users\<user>\OneDrive - <org>` — mỗi lần tool tải-lại-rồi-`rename`-đè (dù nội
  dung giống hệt: cùng size, cùng mtime), OneDrive client hiểu nhầm thành sửa xung đột đồng thời
  và tự đẻ bản mới đánh số thay vì hoà giải (`file.docx` → `file-2.docx` → … → `file-21.docx` sau
  ~20 lần chạy). Đây KHÔNG phải bug ở logic chống trùng tên phía Drive (`resolveSiblingNames`/
  `disambiguate` — luôn nhúng ID hex, không sinh số trần) — nó là hai sync engine (tool này +
  OneDrive client) cùng canh một thư mục. **Fix:** package mới `internal/cloudsync` nhận diện
  `--path` nằm trong root một client cloud-sync đang theo dõi (qua biến môi trường
  `OneDrive`/`OneDriveConsumer`/`OneDriveCommercial` trên Windows, hoặc qua tên đường dẫn
  `~/Library/CloudStorage/...`/`Dropbox`/`iCloud Drive` trên macOS) và **từ chối chạy ở preflight**
  (trước khi đụng byte nào) với thông báo giải thích + hướng dẫn dùng `robocopy /MIR` một bước
  riêng sau khi mirror ra ổ local thuần; cờ `--allow-cloud-sync-path` để bỏ qua nếu người dùng
  chắc chắn muốn tiếp tục. README §"KHÔNG mirror thẳng vào thư mục cloud-sync sống" +
  RUN-SAMPLES §3.12. Test: `internal/cloudsync/cloudsync_test.go`.

### Added
- **[gdrive-mirror-cli] Song song hoá giai đoạn LIỆT KÊ Drive (`--list-concurrency`, mặc định
  `8`).** Trước đây `ListFolderRecursive` đệ quy vào từng thư mục con TUẦN TỰ (mỗi thư mục = 1
  request `files.list` chờ xong mới sang thư mục kế) — cây vài nghìn thư mục mất nhiều phút chỉ để
  liệt kê, trước khi tải file đầu tiên. Nay tách thành 2 pha: fetch CONCURRENT (bounded
  worker pool, `internal/mirror/list.go`), rồi assemble lại thứ tự depth-first THUẦN IN-MEMORY
  (`assembleItems`) — giữ nguyên tuyệt đối hợp đồng `--limit` ("N item đầu theo thứ tự depth-first",
  RUN-SAMPLES §0.5) bất kể goroutine chạy xong theo thứ tự nào. Test ordering-preservation:
  `internal/mirror/list_test.go` (`TestAssembleItems_*`). Race-tested (`go test -race`).
- **[gdrive-mirror-cli] Đồng bộ tăng-dần thật qua Drive Changes API (`--incremental`).** Trước
  đây MỌI lần chạy đều liệt kê lại TOÀN BỘ cây rồi so delta từng file — đúng nhưng tốn cho cron
  định kỳ trên cây lớn ít đổi. `--incremental` tự lưu một manifest (toàn bộ item đã biết) + page
  token của Drive Changes API sau lần chạy đầu (full listing như cũ); các lần sau hỏi Drive "có gì
  đổi kể từ token" rồi **chỉ liệt kê lại đúng những folder bị ảnh hưởng** (thêm/sửa/xoá/di chuyển
  file, kể cả cascade khi một folder ĐANG THEO DÕI bị đổi tên/di chuyển làm path của mọi hậu duệ
  cũ không còn khớp). Manifest/token thiếu/hỏng/Changes-API-lỗi → tự quay về liệt kê đầy đủ (không
  bao giờ fatal), tự bootstrap lại — an toàn bật/tắt `--incremental` tuỳ ý giữa các lần chạy. File
  mới: `internal/mirror/incremental.go` (logic thuần `computeDirtyFolders`/`mergeManifest` tách
  riêng để unit-test không cần Drive API thật), `internal/report/incremental.go` (persist).
  README §"Incremental sync". Test: `internal/mirror/incremental_test.go`.
- **[gdrive-mirror-cli] Tinh chỉnh HTTP transport cho tải file đồng thời.** `MaxIdleConnsPerHost`
  mặc định của Go chỉ là `2` — với `--concurrency`/`--list-concurrency` cao hơn, phần lớn request
  tới `www.googleapis.com` phải bắt tay TCP+TLS lại từ đầu thay vì tái dùng kết nối rảnh. Nay
  `internal/mirror/sync.go::newHTTPClientForDrive` tự dựng `http.Client` (đọc credentials JSON
  qua `golang.org/x/oauth2/google` thay vì `option.WithCredentialsFile` — hai cách tương đương,
  cách này cho phép tuỳ biến `*http.Transport` bên dưới) với `MaxIdleConnsPerHost` theo đúng mức
  concurrency đang cấu hình.

### Fixed
- **[Log::channel] Thay bằng `apps_log()` ở 72 chỗ trong `helpers/helpers.php`.** Gói này có HAI đường
  ghi log và chúng KHÔNG tương đương: `apps_log($name)` đi qua `apps_log_channel()`, hàm đó **tự
  `Config::set()` cấu hình channel nếu chưa có** nên tên nào cũng chạy; còn `Log::channel($name)`
  **không đăng ký gì** — gặp tên lạ là ném `InvalidArgumentException: Log [x] is not defined`, Laravel
  rơi về emergency logger và **dòng log thật bị mất**. 72 lời gọi trong helper dùng đường thứ hai, nên
  chúng chỉ chạy được khi trong CÙNG request đã có ai đó gọi `apps_log()` với đúng tên ấy (lần gọi đó
  đã `Config::set` hộ) — một phụ thuộc ngầm vào **thứ tự thực thi**. Đường nào gửi Telegram mà chưa
  từng ghi log qua `apps_log()` thì nổ.
  - Đo trên một project dùng gói này (21/08/2026): **1.316** dòng `laravel.EMERGENCY: Unable to create
    configured logger` — `authentication` 1.251 · `messaging_message` 56 · `ai-engine-health` 7 ·
    `gitlab-webhook` 2. Ca `authentication` đến từ listener gửi Telegram lúc đăng nhập.
  - **KHÔNG đổi** 5 chỗ `Log::channel($channelName)`: biến đó đã đi qua `apps_log_channel()` ngay trong
    hàm (`$channelName = $channel ? apps_log_channel($channel) : config('logging.default')`) nên vốn đã
    an toàn. Cũng không đổi `Log::channel('daily')` nằm trong docblock.
  - **Không có nguy cơ đệ quy**: 72 chỗ nằm ở dòng 290–2996, ngoài vùng định nghĩa `apps_log_channel()`
    (944–980) và `apps_log()` (981–985). Các hàm đều khai trong `if (!function_exists(...))` nên không
    được hoisted, nhưng mọi lời gọi đều nằm BÊN TRONG hàm khác — chỉ chạy sau khi file đã nạp xong.
  - Diff thuần đổi tên: 72 insertions, 72 deletions, không dòng nào khác.
- **[apps_google_sheet / OAuth2] Cache access token thay vì refresh MỖI lần ghi Sheet.** Nhánh
  `oauth2` dựng `$accessToken` chỉ gồm `access_token` + `refresh_token`, THIẾU `expires_in`/`created`
  → `Google\Client::isAccessTokenExpired()` luôn trả `true` → `Revolution SheetsClient::setAccessToken()`
  gọi `fetchAccessTokenWithRefreshToken()` ở MỖI lần gọi Sheets → mỗi ghi Sheet = 1 request thừa tới
  `oauth2.googleapis.com/token`. Khi sync ồ ạt (nhiều worker) → Google throttle tầng TLS
  (`sslv3 alert handshake failure`) → ghi Sheet fail rải rác. **Fix:** refresh ĐÚNG MỘT LẦN qua
  `Google\Client` (config `google.client_id`/`client_secret`) rồi CACHE token đầy đủ (kèm `expires_in`+`created`)
  theo khóa `sha1(refresh_token)`, TTL = `expires_in − 120s`, tái dùng tới gần hết hạn → cắt ~50% request
  tới Google, hết throttle. Generic cho mọi project dùng helper. Có fallback về hành vi cũ nếu thiếu
  `refresh_token`/config/refresh lỗi (không bao giờ tệ hơn trước). File: `helpers/helpers.php` (nhánh oauth2).
- **[Kernel API] Fix public CMS plugin endpoint `/api/v1/cms/plugins/get-plugins` returning HTML dump.** The controller accidentally called `dd(get_active_plugins())`, causing a 500 error and dumping plugin data as HTML. Now it returns a safe JSON payload with `active_plugins`.
- **[GDriveMirrorSync] Ghi file ATOMIC (write-then-rename) — bản PHP từng kém an toàn hơn bản
  Go.** Trước đây PHP ghi THẲNG vào file đích (`streamDownloadViaApi()`, nhánh export Google
  Native `File::put()`, nhánh stream thường `fopen('w')`) — crash/mất mạng/rút ổ giữa chừng để
  lộ 1 file CỤT ngay tại path thật cho tới lần sync kế tiếp mới tự chữa (self-heal qua delta
  check), trong khoảng đó người dùng thấy 1 file trông như thật nhưng hỏng. Bản Go
  (`tools/gdrive-mirror-cli/internal/mirror/download.go::downloadItem`/`tempDownloadPath`) đã
  ghi ra file tạm rồi `rename()` nên không bao giờ lộ file cụt.
  - Thêm `atomicTempPath()` (static, pure): tên file tạm ĐỘ DÀI CỐ ĐỊNH dạng
    `.<8 hex hash targetPath>-<8 hex runId>.tmp`, cùng thư mục với đích, KHÔNG nối vào tên đích
    (tránh cộng byte lên tên component có thể đã sát trần 255 byte — mirror finding L1 bản Go).
  - Thêm `atomicPutContents()` (export Google Native) và `atomicWriteStream()`
    (`streamDownloadViaApi()` + nhánh stream thường): ghi ra file tạm, `rename()` vào đích CHỈ
    KHI thành công trọn vẹn; lỗi bất kỳ lúc nào → xoá file tạm, KHÔNG đụng file đích cũ. Lỗi
    mở/ghi/rename vẫn phân loại/đếm circuit-breaker ĐÚNG như trước (message vẫn chứa tên hàm PHP
    gốc, đã có sẵn trong `isLocalFsError()`'s `fsFunctionMarkers`).
  - Thêm `isOwnAtomicTempFilename()` (static, pure) + `cleanupStaleAtomicTempFiles()`: dọn file
    tạm mồ côi sót lại từ 1 run bị crash/kill giữa chừng, chạy ở đầu mỗi run (sau preflight write
    probe). Chỉ xoá file khớp ĐÚNG mẫu tên VÀ cũ hơn 6 giờ (`STALE_ATOMIC_TMP_AGE_SECONDS`) —
    tránh xoá nhầm file tạm của 1 run song song đang tải file lớn, và tuyệt đối không đụng file
    nào khác của người dùng (nguyên tắc "KHÔNG xoá file local" của tool).
  - Test mới: `tests/Unit/GDriveAtomicWriteTest.php` (18 test — độ dài cố định bất kể tên đích
    dài bao nhiêu, cùng thư mục với đích, và mẫu nhận diện file-tạm không khớp nhầm file thường).
- **[GDriveMirrorSync + gdrive-mirror-cli] Hậu tố chống trùng: ID ngắn và bộ đếm dự phòng.**
  Bắt được khi review port PHP (2026-07-19) — khiếm khuyết có ở CẢ hai bản, đã sửa đồng bộ:
  - vòng dò hậu tố bắt đầu ở `8` cứng nên ID Drive ngắn hơn 8 ký tự làm nhánh ID không chạy lần
    nào, rơi thẳng xuống nhánh bộ đếm dự phòng → `min(8, strlen($id))`;
  - nhánh bộ đếm nối `-2` vào SAU phần mở rộng (`bao cao_ID.pdf-2`) → file mất đuôi `.pdf` và
    không còn mở được theo association. Gom về một hàm `withSuffixBeforeExt()` dùng chung cho
    mọi kiểu hậu tố để không call site nào nối ra sau đuôi được nữa.
  Có test hồi quy ở cả hai bản (`GDriveResolveSiblingNamesTest`, `list_test.go`).
- **[GDriveMirrorSync] Port bộ fix C1-C5/L1-L3 (trùng tên + an toàn tên file mọi OS) từ bản Go
  `tools/gdrive-mirror-cli` (commit `2dc0969`) sang `GDriveMirrorSync.php`.**
  Bản PHP (chế độ Service Account/Drive API — `fetchFolderChildrenViaApi()`) từng có 8 lỗi:
  - **C1** — 2 file Drive khác nhau chỉ khác hoa/thường bị NTFS/APFS coi là 1 file → ghi đè mất
    dữ liệu im lặng (`$usedLocalPaths` so khớp phân biệt hoa-thường).
  - **C2** — file và folder trùng tên cùng cha → file ghi đè lên thư mục → fail mãi mãi.
  - **C3** — 2 folder trùng tên → nội dung 2 cây con Drive gộp lẫn lộn im lặng.
  - **C4** — hậu tố chống trùng gán theo THỨ TỰ Drive trả về (không đảm bảo ổn định giữa 2 lần
    gọi) → Drive đổi thứ tự là sinh bản sao rác vô hạn (tool không bao giờ xoá file local).
  - **L1** — không giới hạn 255 byte/component (giới hạn cứng NTFS); đuôi export + hậu tố chống
    trùng cộng thêm mà không kiểm tra.
  - **L2** — ký tự Windows cấm (`< > : " | ? * \ /`) không được lọc khỏi tên Drive.
  - **L3** — tên thiết bị Windows dành riêng (`CON`, `PRN`, `COM1-9`, `LPT1-9`…) không bị chặn.
  - **C5** — Drive cho phép `/` và `..` trong tên → nối chuỗi trần (`"{$baseLocalPath}/{$syncPath}"`)
    có thể ghi RA NGOÀI thư mục đích.

  **Fix:**
  1. Thêm 3 static pure helper (port 1:1 `internal/localpath/localpath.go`): `sanitizeNameComponent()`
     (lọc ký tự cấm/control + trim dấu chấm-space cuối + chặn tên reserved), `truncateNameComponent()`
     (cap 255 BYTE UTF-8, cắt đúng ranh giới ký tự, hash chống đụng khi cắt thật — kèm fix bẫy
     `pathinfo(PATHINFO_EXTENSION)` lấy dấu chấm CUỐI làm "extension" khiến tên kiểu VN
     `"Bao cao Q1.2026 - <text dài>"` giữ nguyên đuôi dài verbatim và VƯỢT trần 255 byte), và
     `safeJoinLocalPath()` (nối + xác thực path nằm trong root, chuẩn hoá bằng logic CHUỖI THUẦN
     vì `realpath()` trả `false` khi path chưa tồn tại).
  2. Tách `fetchFolderChildrenViaApi()` thành `collectRawChildrenViaApi()` (gom đủ mọi trang con
     TRỰC TIẾP trước, giữ nguyên `withRetry()`/BUG A-1/BUG B) + `resolveSiblingNames()` (dedup
     THUẦN, chung 1 namespace file+folder, khoá theo Drive file ID TĂNG DẦN — không theo thứ tự
     `files.list` trả về) — tên collision giờ quyết định SAU KHI đã thấy đủ tập anh em, ổn định
     bất kể Drive trả về theo thứ tự nào.
  3. `handle()`: bỏ khối "Handle Name Collisions" cũ (đổi tên bằng cách nối 8 ký tự ID theo thứ
     tự gặp trong vòng lặp chính) — dedup thật đã chuyển lên tầng listing. `$usedLocalPaths` giữ
     lại làm LỚP PHÒNG THỦ: còn đụng ở đây tức bug tầng trên → log ERROR + `failed_files`
     (permanent), KHÔNG âm thầm đổi tên/ghi đè. `$absoluteLocalPath` dùng `safeJoinLocalPath()`
     thay nối chuỗi trần — bị từ chối thì permanent, KHÔNG tính vào circuit breaker ổ đĩa.
     `$localPrefix` (tên folder gốc) cũng qua sanitize+truncate.
  4. `classifyDriveError()`/`isLocalFsError()`: thêm `isInvalidLocalName()` (nhận diện
     `ENAMETOOLONG`/EINVAL kèm path tuyệt đối/lỗi `safeJoinLocalPath()`) — gọi SỚM NHẤT, luôn
     permanent, và luôn KHÔNG được tính là bằng chứng ổ đĩa cục bộ hỏng (nguyên tắc bất đối xứng
     giống `isLocalFsError()`: đoán nhầm "ổ hỏng" ABORT OAN cả run, nặng hơn đoán nhầm "lỗi tên").

  **Khác bản Go về kiến trúc** (không port nguyên văn, xử lý riêng — xem báo cáo triển khai):
  - Bản Go ghi file qua temp-file có tên ĐỘ DÀI CỐ ĐỊNH (`tempDownloadPath()`) rồi rename — bản
    PHP vốn đã KHÔNG dùng temp-file (`streamDownloadViaApi()`/`File::put()` ghi thẳng vào đích,
    đúng docblock "KHÔNG tạo file .bak/.old/.tmp"), nên không có gì cần sửa cho phần này; trần
    255 byte của `truncateNameComponent(..., reserve: 0)` đã đủ vì không có hậu tố tạm nào phải
    chừa chỗ.
  - Bản PHP có nhánh "Deep Check" (`files->get()` lấy lại mimeType khi listing thiếu/generic) mà
    bản Go không có — nếu Deep Check phát hiện exportSpec KHÁC với cái `resolveSiblingNames()` đã
    dùng ở tầng listing, `handle()` vẫn append đuôi export CÓ ĐIỀU KIỆN (chỉ khi tên hiện tại
    CHƯA có đúng đuôi) để không mất phần mở rộng ở ca hiếm này.

  Test: `tests/Unit/GDriveLocalPathTest.php` (19 test — sanitize/truncate/safeJoin, bao gồm bẫy
  `pathinfo` đuôi dài), `tests/Unit/GDriveResolveSiblingNamesTest.php` (10 test — C1/C2/C3/C4 +
  Google-native export ext + sanitize-before-dedup), `tests/Unit/GDriveInvalidLocalNameTest.php`
  (10 test — `isInvalidLocalName()` + tích hợp `classifyDriveError()`/`isLocalFsError()`). Đã
  sanity-check: tạm revert case-folding trong `resolveSiblingNames()` → test C1 đỏ đúng như kỳ
  vọng (RULE #0.0), rồi khôi phục lại.

- **[GDriveMirrorSync] Preflight ghi-thử THẬT (`writeProbe()`) thay `is_writable()`.**
  Sự cố THẬT 2026-07-18 (run `7fe28ffb`, mirror folder `HopDong_KhachHang/2026`): ổ exFAT ngoài
  `/Volumes/WD-DATA1` hỏng I/O — `is_writable()` báo `true` nhưng `mkdir`/ghi thật ném
  `"Input/output error"` (errno=5). Preflight cũ (chỉ `is_writable()`) lọt qua → list 227 item
  Drive → mirror → đụng circuit breaker sau 20 lỗi filesystem liên tiếp (~1 phút phí; circuit
  breaker HOẠT ĐỘNG ĐÚNG, abort sạch, 0 data-loss — nhưng lẽ ra bắt được sớm hơn). Fix: preflight
  ghi 1 file probe thật (`file_put_contents` → đọc lại → xoá); fail → abort NGAY trước khi list
  Drive. Bắt được ổ read-only / hỏng-I/O mà `is_writable()` bỏ sót.
  ⚠️ Giới hạn đã đo & ghi rõ trong code: khi ổ wedged NẶNG (I/O treo hẳn, `mkdir`/`diskutil
  unmount` cũng đơ) thì `file_put_contents` cũng treo — PHP không timeout I/O file cục bộ mà không
  cần pcntl. KHÔNG regression (ổ treo thì code cũ cũng treo ở lần ghi đầu). Ổ treo cứng =
  pathology phần cứng, phải rút-cắm-lại/reboot.
  Test: `tests/Unit/GDriveWriteProbeTest.php` (4 test, thư mục tạm THẬT). Verify-live trên ổ
  fast-error hoãn tới khi ổ hồi phục (hiện ổ đang treo cứng).

### Added
- **[GDriveMirrorSync] Spreadsheet danh sách file lỗi — TỰ ĐỘNG xuất mỗi lần chạy có `failed_files` (mặc định BẬT, không cần cờ).**
  User dùng Excel trên macOS locale Việt Nam — JSON report cũ (`failed/failed-*.json`) không mở
  trực tiếp bằng Excel được, phải tự viết script chuyển đổi mỗi lần cần soi lỗi.
  Nay `finalReport()` tự gọi `writeFailedSpreadsheet()` ngay sau `writeFailedReport()`: ghi
  `storage/app/gdrive-sync/<dmY_His>.xlsx` (vd `17072026_231609.xlsx`) nếu project có
  OpenSpout/PhpSpreadsheet, ngược lại `.csv` với **BOM UTF-8 + dấu `;`** (Excel trên macOS locale
  VN coi `,` là dấu thập phân → CSV chuẩn dùng `,` bị dồn hết vào 1 cột — đây là lý do chính user
  gặp phải). Kernel package KHÔNG hard-depend OpenSpout/PhpSpreadsheet (chỉ pull-server có) nên
  chọn writer qua `class_exists()` guard.
  20 cột: `file, path, local_path, folder_root_id, loai, google_native, mime_type, size_bytes,
  size, category, error_reason, permanent, attempts, error_message, drive_id, drive_link, run_id,
  report_time, trung_file, dong_dai_dien` — sort permanent trước → category → size giảm dần;
  `trung_file`/`dong_dai_dien` đánh dấu (không xoá dòng) khi cùng 1 file Drive lặp qua nhiều folder
  gốc lồng nhau. Giữ 10 bản mới nhất (tái dùng ngưỡng `MAX_FAILED_REPORTS`), lưu ở root
  `storage/app/gdrive-sync/` (không phải `failed/`).
  Logic build dòng tách thành `buildFailedRows()` (pure/static) + `renderFailedCsv()` (pure/static)
  để test không cần boot Laravel/OpenSpout. Test: `tests/Unit/GDriveFailedRowsTest.php` (11 test).
  Nhánh `.xlsx` không test được trong kernel (thiếu lib) — verify live ở pull-server.

### Fixed
- **[GDriveMirrorSync][🔴 file âm thầm thiếu khỏi mirror LẪN manifest] `cannotDownloadFile` vào allowlist permanent.**
  Phát hiện khi CHẠY THẬT để verify các fix bên dưới (run `9cd3158b` 2026-07-17): file dính 403
  `reason: cannotDownloadFile` ("This file cannot be downloaded by the user" — chủ file TẮT quyền
  tải xuống cho người xem). Reason này KHÔNG có trong `$permanentReasons` → rơi xuống nhánh
  403-fallback → `retryable=true` → hai hậu quả: (1) mỗi file đốt 3 retry × backoff (2+4+8=14s) rồi
  vẫn fail — retry KHÔNG BAO GIỜ khỏi vì chỉ chủ file đổi setting chia sẻ mới gỡ được; (2) NẶNG HƠN
  — không được đánh `permanent` nên KHÔNG lọt vào manifest `unexportable/` (vốn chỉ liệt kê item
  permanent) → file thiếu khỏi mirror mà không ai nhìn thấy.
  **Số đo thật** (report `failed-66c5cc45-20260717-150730.json` + manifest `66c5cc45.md`): run fail
  28 file = 23 permanent + 5 retryable; 5 retryable đó ĐÚNG BẰNG 5 file `cannotDownloadFile` (reason
  DUY NHẤT bị phân loại nhầm trong cả run), và manifest liệt kê đúng 23 file (13 `exportSizeLimit` +
  7 `cannotExportFile` + 3 `fileNotDownloadable`) — 5 file kia KHÔNG xuất hiện dòng nào, tức thiếu
  khỏi cả mirror LẪN tài liệu sinh ra để báo "đang thiếu gì".
  Đây ĐÚNG class bug với `cannotExportFile` đã vá 2026-07-16. Fix: thêm vào allowlist + ghi chú
  manifest nêu rõ cách gỡ (xin chủ bật lại "Viewers can download") — khác `cannotExportFile` vốn vô
  phương cứu. Test hồi quy dùng body JSON copy nguyên văn từ log.
- **[GDriveMirrorSync][🔴🔴 1 lỗi đọc đĩa giết CẢ RUN] Guard I/O cho delta-check (`md5_file()`/`filesize()`/`File::lastModified()`).**
  Phát hiện từ log THẬT (`storage/logs/pull.vn-2026-07-17.log` trên pull-server, run `f0547f35`
  01:19:20): ổ đích exFAT ngoài (`/Volumes/WD-DATA1`) rớt kết nối giữa chừng khi `md5_file()` đang đọc
  file local để so sánh delta → PHP ném `E_WARNING` `"md5_file(): Read of 8192 bytes failed with
  errno=5 Input/output error"` → Laravel `HandleExceptions` biến WARNING thành `ErrorException` →
  KHÔNG có try/catch nào trong vòng lặp bắt được (chưa có trước đây) → thoát thẳng ra try/catch NGOÀI
  CÙNG của `handle()` → 💥 Fatal Error giết CẢ run (5760 item, kể cả item hoàn toàn khoẻ mạnh).
  Fix: bọc toàn bộ khối delta-check trong try/catch `\Throwable`. Lỗi đọc local → KHÔNG skip, KHÔNG
  fatal — coi như "không verify được bản local", rơi xuống nhánh download lại (self-heal, khớp hành
  vi đã có sẵn cho size/MD5 mismatch). Log warning kèm `run_id`/`path`/`error`.
- **[GDriveMirrorSync][🔴 retry vô ích khi ổ đĩa hỏng] Tách lỗi filesystem cục bộ khỏi `classifyDriveError()` + circuit breaker.**
  Log THẬT (run `f0547f35` 01:19-01:21): hàng chục file liên tiếp lặp lại y hệt lỗi
  `"mkdir(): Permission denied"` (mkdir gọi từ `File::ensureDirectoryExists()` bên trong callback
  download của `withRetry()`) — mỗi file bị `classifyDriveError()` string-match nhầm thành
  `'Permission denied'` retryable=true (đúng cho lỗi Drive API, SAI cho lỗi ổ đĩa cục bộ) → tốn 3 lần
  retry × backoff (2+4+8=14s) MỖI FILE trong khi ổ đã hỏng — đốt ~2 phút chỉ để fail đều đặn.
  Fix: `isLocalFsError()` (pure/static — nhận diện qua marker tên hàm PHP filesystem
  `mkdir(`/`fopen(`/`md5_file(`/… + cụm `errno=5`/`input/output error`/`read-only file system`/
  `no space left`; `"permission denied"` TRẦN chỉ nhận khi kèm đường dẫn tuyệt đối, tránh đoán nhầm
  lỗi Drive 403 — nghiêng an toàn về `false` khi không chắc). `withRetry()` kiểm `isLocalFsError()`
  TRƯỚC `classifyDriveError()`: nhận diện được → fail ngay, KHÔNG retry. Circuit breaker
  `MAX_CONSECUTIVE_LOCAL_FS_ERRORS = 20`: vượt ngưỡng lỗi filesystem cục bộ LIÊN TIẾP → ABORT TOÀN BỘ
  run (break khỏi cả 2 vòng foreach, vẫn chạy `finalReport()`), báo rõ đường dẫn ổ đích nghi hỏng.
  Preflight đầu `handle()`: kiểm thư mục đích tồn tại/tạo được + ghi được TRƯỚC khi list Drive — tránh
  lặp lại kịch bản run `b5200616` 08:54 (cày liệt kê Drive xong mới phát hiện đích không ghi được).
  Test: `tests/Unit/GDriveLocalFsErrorTest.php` (16 test — message thật từ log + body JSON Drive thật,
  hồi quy cho nguyên tắc bất đối xứng "không chắc → nghiêng retryable/không-abort").
- **[GDriveMirrorSync][🔴🔴 GHI RÁC LÊN ĐĨA + BÁO THÀNH CÔNG] `streamDownloadViaApi()` không kiểm HTTP status.**
  Phát hiện khi chạy sync THẬT trên một folder ~2700 item: một file 420 byte trên đĩa chứa **JSON lỗi
  403 của Google** (`fileNotDownloadable`) thay vì nội dung — mà run vẫn báo `❌ Errors encountered: 0`.
  Chuỗi nhân quả: file là `google-apps.shortcut` → không có trong `$exportMap` → bị coi là file nhị
  phân → `streamDownloadViaApi()` ghi thẳng body ra đĩa KHÔNG check status; `google/apiclient` set
  `http_errors=false` (Client.php:1265) nên Guzzle KHÔNG throw ở 4xx → `withRetry()` trả true →
  đếm là updated → `touch(mtime remote)` → delta-check lần sau (native không có md5 → so mtime) →
  **SKIP vĩnh viễn**. Rác tự bảo tồn, không bao giờ tự lành.
  ⚠️ Hệ quả: toàn bộ `classifyDriveError()` bị ĐI VÒNG QUA — nó chỉ chạy khi có exception.
  Fix: `assertDownloadOk()` (pure/static) check status → throw raw body → `classifyDriveError()` parse
  được reason. `fopen(...,'w')` chuyển xuống SAU check (nó truncate ngay lập tức → mở trước sẽ phá
  file tốt thành rỗng khi request lỗi). `files->export()` đã throw sẵn qua `REST::decodeHttpResponse()`
  → xác minh bằng đọc code, không sửa thừa.
- **[GDriveMirrorSync] `fileNotDownloadable` → permanent** (`Not downloadable (Docs Editors/shortcut)`).

### Added
- **[GDriveMirrorSync] Bỏ qua `google-apps.shortcut` trước khi tải** — shortcut là con trỏ, không phải
  nội dung; target của nó được sync riêng như file độc lập (kiểm chứng: spreadsheet thật cùng tên vẫn
  export đúng ra .xlsx 226KB). Skip + log info kèm run_id/path/shortcut_target_mime.


### Added
- **[GDriveMirrorSync][lỗ hổng dữ liệu vô hình] Manifest `storage/app/gdrive-sync/unexportable/<folderTag>.md` — liệt kê file KHÔNG THỂ mirror + link tải tay.**
  Trên dữ liệu thật: **29 file unique** (dedup theo Drive ID từ 74 entry qua 6 report) không bao giờ vào
  được mirror — 19× quá lớn (>10MB, lớn nhất 76MB; giới hạn cứng của API `files.export`), 10× bị chủ file
  khoá. Trước đây command vẫn in "✨ MIRROR SYNC COMPLETED" rồi kết thúc → muốn biết thiếu file nào phải
  đào JSON report thủ công. Nay: manifest Markdown nhóm theo reason, sort size giảm dần, kèm link
  `docs.google.com/...` build từ mimeType (không gọi API) để tải tay file >10MB. Console + log summary
  (`unexportable_manifest`) trỏ thẳng tới file.
  Key theo **folderTag + GHI ĐÈ** (khác `failed/` archive theo timestamp): mục đích là "hiện còn thiếu
  file nào", không phải lịch sử từng lần chạy. Run nào folder hết permanent-fail → xoá manifest cũ.
  Test: `tests/Unit/GDriveUnexportableManifestTest.php` (7 test, builder pure/static).

### Fixed
- **[GDriveMirrorSync][🔴 retry vô ích cho lỗi 403 vĩnh viễn] Phân loại lỗi Drive theo `reason` JSON, không string-match message.**
  Phân tích 74 entry lỗi thật (6 report `storage/app/gdrive-sync/failed/*.json`): 100% là 403 vĩnh viễn
  (`exportSizeLimitExceeded` 50×, `cannotExportFile` 24×) — 0 lỗi transient. `cannotExportFile` (file bị
  Google lock) từng bị dán nhãn nhầm "Permission denied" vì message chứa chuỗi "403" (string-match cũ),
  và bị **retry 3 lần vô ích** (backoff 2+4+8=14s/file) dù lỗi này KHÔNG BAO GIỜ tự khỏi. Fix: thêm
  `GDriveMirrorSync::classifyDriveError()` (pure/static) đọc `error.errors[0].reason` từ body JSON thật
  của Google trước, fallback heuristic string-match cho lỗi non-JSON (network/curl). `withRetry()` dừng
  ngay lập tức (không sleep) khi lỗi permanent; log mỗi lần retry thất bại (trước đây chỉ có console
  `comment()` — chạy qua cron là mất sạch). `categorizeError()` cũ giữ nguyên làm wrapper mỏng.
  Test hồi quy: `tests/Unit/GDriveErrorClassificationTest.php`.
- **[GDriveMirrorSync][🔴 rate-limit 403 bị nuốt thành permanent → mất file im lặng] Nguyên tắc allowlist cho `classifyDriveError()`.**
  Drive trả rate-limit dưới **cả 429 lẫn 403** (`dailyLimitExceeded`, `sharingRateLimitExceeded`). Chuỗi
  fallback ban đầu match `403` TRƯỚC `rate`/`quota` và trả `retryable=false` → lỗi TẠM THỜI bị coi là vĩnh
  viễn → file bị bỏ hẳn, âm thầm mất khỏi mirror. Ở code cũ thứ tự này vô hại (`categorizeError()` chỉ dùng
  để hiển thị), nhưng khi nó trở thành thứ QUYẾT ĐỊNH retry thì lỗi cosmetic thành lỗi mất dữ liệu.
  Fix: (1) bổ sung `dailyLimitExceeded`/`sharingRateLimitExceeded` vào transient; (2) kiểm rate/quota trước
  403; (3) **permanent = allowlist reason đã biết chắc, mọi thứ còn lại retryable=true** — vì hai chiều sai
  không cân xứng: đoán nhầm permanent = mất file vĩnh viễn, đoán nhầm retryable = phí ~14s backoff.
- **[GDriveMirrorSync][report tích luỹ vô hạn] Rotate `storage/app/gdrive-sync/failed/` — giữ 10 report mới nhất.**
  Đã thấy 6 report tích luỹ, trong đó 3 file (folder `66c5cc45`) + 2 file (folder `cb9bd785`) trùng nội
  dung hoàn toàn: cùng bộ file fail y hệt, mỗi lần chạy lại đẻ thêm 1 report mới, không ai dọn.
  Fix: `pruneOldFailedReports()` sau mỗi lần ghi report, giữ `MAX_FAILED_REPORTS = 10`.
- **[GDriveMirrorSync][docblock sai đường dẫn log] Sửa `storage/logs/laravel-YYYY-MM-DD.log` → `storage/logs/pull.vn-YYYY-MM-DD.log`** (channel `daily` của pull-server trỏ `pull.vn.log`, không phải mặc định Laravel).
- **[GDriveMirrorSync][skip im lặng mất dấu vết] Log warning cho các nhánh trước đây chỉ `$this->warn()`/`continue` im lặng**: service-account mode gặp path (không phải Folder ID), "Found 0 items", và empty catch của deep-check mimeType. Chạy qua cron trước đây các trường hợp này biến mất hoàn toàn khỏi log.

### Added
- **[GDriveMirrorSync] `--include-permanent`**: mặc định `--retry-failed` CHỈ nạp item retryable (bỏ qua item `permanent`); cờ này nạp cả 2 loại. Report JSON mỗi item thêm `permanent`/`error_reason`/`category`; payload top-level thêm `permanent_count`/`retryable_count`.
- **[GDriveMirrorSync] `run_id`** (uniqid ngắn) gắn vào mọi log entry của 1 lần chạy (START/END/warning/error) — truy vết được 1 run cụ thể khi chạy qua cron. Summary log (END) thêm `collisions`, `permanent_count`, `duration_sec`.

- **[Google Sheets][🔴🔴 CRITICAL — mất lead IM LẶNG do collision] `apps_google_sheet()` revert từ `values.update A{count(A:A)+1}` về `append(INSERT_ROWS)`.**
  Bản `values.update` tự đọc cột A rồi ghi `A{count+1}`: khi nhiều lead ghi dồn (queue burst) + Google
  **read-after-write lag**, mọi lead đọc `count(A:A)` bị stale (=1, chỉ thấy header) => cùng tính targetRow=2
  => **ĐÈ lên nhau ở A2**, chỉ dòng ghi cuối sống sót (data-loss IM LẶNG cho MỌI khách dù API trả 200).
  Case thực: sheet "Follow CRM - Teraco" **5/5 lead cùng `A2:G2`**, sheet khác (Toyota/TOY) append đúng dòng
  13203/20523. Fix: quay lại `append([$row],'RAW','INSERT_ROWS')` — Google tính dòng cuối **server-side
  ATOMIC** => hết collision; verify `apps_gsheet_append_succeeded`. Đánh đổi CÓ CHỦ ĐÍCH (user chốt): append
  dò "bảng" nên nếu KHÁCH tự bật Filter/ẩn có thể lệch — chấp nhận lỗi **chủ quan hiếm** này để đổi lấy chống
  mất-lead IM LẶNG cho MỌI khách. Giữ retry/backoff + reset singleton + Cache::lock. Gỡ helper
  `apps_gsheet_next_row_index` (nguồn bug). Test `AppsGsheetWriteTest` cập nhật (bỏ case next_row_index).
- **[Google Sheets][🔴 mất lead khi Google 503/500/429] Retry + backoff cho lỗi TẠM THỜI khi ghi sheet.**
  `values.update` gặp **503 UNAVAILABLE / 500 INTERNAL / 429 rate-limit** (Google hiccup hoặc ghi dồn dập
  vượt quota ~60/phút, vd backfill hàng loạt) => trước đây KHÔNG retry => lead RỚT (cả real-time lẫn
  backfill). Fix: `apps_gsheet_write_with_retry` bọc `->update()` — backoff luỹ thừa (0.5→1→2→4s) tối đa 4
  lần cho lỗi tạm thời, đồng thời tự nới grid nếu sheet đầy. Backoff cũng tự **throttle** nhịp ghi khi
  backfill. Helper thuần `apps_gsheet_is_transient_error` + test (grid-400/permission-403 KHÔNG retry).
- **[Google Sheets][🔴 lead kẹt khi sheet ĐẦY dòng] Tự nới grid (auto-grow) khi values.update vượt grid.**
  `values.update` (ghi tường minh A{last+1}) KHÔNG tự nới grid như `append(INSERT_ROWS)`. Khi sheet đầy
  (targetRow > rowCount) Google trả **400 "exceeds grid limits"** => lead KHÔNG đẩy được (sự cố thực tế:
  Toyota "Lead Hilux" đầy 19765 dòng + "DGM 2026" đầy 11929 dòng, kẹt từ đầu tháng 7). Fix: bắt lỗi
  grid-limit quanh `->update()` => `apps_gsheet_ensure_grid_capacity()` gọi `appendDimension` thêm 2000
  dòng cuối sheet => ghi lại. **KHÔNG phải chừa dòng trống thủ công** cho từng sheet khách; grid tự lớn
  theo lead. Helper thuần `apps_gsheet_is_grid_limit_error` + test `AppsGsheetWriteTest` (logic 3/3).
- **[Google Sheets][regression của chính bản values.update] Reset range Sheets tránh rò singleton.**
  Bản trước set `->range('A:A')`/`->range('A{n}')` nhưng KHÔNG xoá => `Sheets` là singleton trong
  worker => range rò sang LẦN GỌI KẾ TIẾP => lead thứ 2+ trong cùng worker process đọc header bị
  nhầm range => ghi hụt (API vẫn báo 200, totalUpdatedCells=1 rỗng). Phát hiện qua test 2 lần gọi
  liên tiếp dưới filter. Fix: `Sheets::range('')` trong `finally` sau mỗi lần ghi.


### Changed
- **[Google Sheets][triệt để] `apps_google_sheet()` chuyển từ `append()` sang ghi tường minh `values.update`.**
  `append()` để Google tự dò "bảng" để chèn -> Filter/ẩn/sort trên tab đích làm dò sai ranh giới
  => lead bị mất hoặc đặt nhầm chỗ (vẫn trả 200). Nay: tự đọc dòng cuối thật của cột khóa (A) rồi
  `values.update` vào range tường minh `A{last+1}` (KHÔNG qua table-detection => MIỄN NHIỄM filter/ẩn),
  có `Cache::lock` per-spreadsheet chống ghi đua, và verify `totalUpdatedCells/Rows>=1` chống báo
  thành công giả. Helper mới: `apps_gsheet_order_row`, `apps_gsheet_next_row_index`,
  `apps_gsheet_update_succeeded`. Test: `tests/Unit/AppsGsheetWriteTest.php`.
  Đã verify A/B trên sheet nháp (filter bật): values.update PERSIST.


### Fixed
- **[Bug][Google Sheets] `apps_google_sheet()` mất dòng khi tab đích bị Filter/ẩn.**
  Trước đây `append()` dùng `insertDataOption` mặc định = `OVERWRITE`. Khi worksheet đích
  đang bật Filter (hoặc ẩn dòng), table-detection của Google bị lệch → dòng mới bị ghi
  đè/nuốt vào vùng ẩn và **mất hẳn**, dù API trả HTTP 200 (báo "synchronized" giả).
  Sửa: dùng `->append([$values], 'RAW', 'INSERT_ROWS')` (chèn dòng vật lý, không đè;
  sheet bình thường vẫn rơi đúng cuối bảng) + verify `updates.updatedRows >= 1` qua helper
  mới `apps_gsheet_append_succeeded()` → nếu Google không ghi dòng nào thì trả `error: true`
  thay vì báo thành công giả. File: `helpers/helpers.php`. Test: `tests/Unit/AppsGsheetAppendSucceededTest.php`.
