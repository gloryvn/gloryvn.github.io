# GlorySpaceMain — Tổng quan dự án

| | |
|---|---|
| Loại tài liệu | Tổng hợp hiện trạng + kiến trúc + danh mục tính năng chưa phát triển |
| Ngày | 2026-10-24 |
| Phiên bản ứng dụng | V1.3.1 (theo `docs/ACCEPTANCE-REPORT.md`) |
| Phạm vi | `D:\!GlorySpace\GlorySpaceMain` (app WinUI 3, test, Supabase schema) và hub presence `D:\!GlorySpace\GlorySpaceHub\GloryServer-main` |
| Nguồn | Đọc trực tiếp mã nguồn, schema, README và các báo cáo trong `docs/` |
| Mức kiểm chứng | Tài liệu này **không chạy lại** build/test. Số test lấy từ báo cáo V1.3.1; các mục “đã chạy thật” là kết quả đã ghi trong báo cáo, không phải kết quả đo mới trong phiên này |

## Quy ước trạng thái

| Nhãn | Nghĩa |
|---|---|
| `ĐÃ CÓ` | Có mã nguồn và đã được build/chạy hoặc kiểm chứng ở mức được ghi rõ |
| `MỘT PHẦN` | Có mã nguồn nhưng thiếu chức năng, thiếu kiểm chứng, hoặc chỉ hoạt động trong một điều kiện |
| `CHƯA CÓ` | Không có mã nguồn, không có store, không có backend tương ứng |
| `ĐỀ XUẤT` | Chỉ là thiết kế/hướng đi, chưa có code, chưa build, chưa test |

---

## 0. Kết luận nhanh

GlorySpaceMain là một **workspace desktop cá nhân**, viết bằng WinUI 3, ưu tiên chạy cục bộ, có thêm ba lớp mạng tùy chọn:

1. **Supabase** cho đăng nhập, đồng bộ dự án/lịch, bạn bè và chat 1-1.
2. **GlorySpaceHub** (FastAPI + WebSocket) chỉ để báo presence và hiển thị dashboard thiết bị online.
3. **Supabase Storage** cho tệp đính kèm trong chat.

Điểm mạnh hiện tại: CRUD dự án và lịch chạy thật, lưu JSON nguyên tử, đồng bộ hai chiều có xử lý xung đột, đăng nhập Supabase chạy thật, chat 1-1 gửi được văn bản/ảnh/tệp, đa ngôn ngữ Việt/Anh, và bộ test unit tương đối dày.

Điểm chưa hoàn chỉnh lớn nhất:

- **Tasks, Documents, Files, AI Assistant, Activity history** vẫn là giao diện/empty state, chưa có store hay dịch vụ thật.
- **Chưa có cộng tác nhóm thật**: không có Teams, không có chat nhóm, không có dự án dùng chung, không có phân quyền.
- **Chat chưa realtime**: đang polling 4 giây; chưa có read receipt, unread badge, tìm kiếm tin nhắn, outbox offline.
- **Presence chỉ một chiều**: app báo online lên hub; app không hiển thị danh sách bạn bè online.
- **Chưa có GloryKey**: toàn bộ workspace không có một dòng mã nào liên quan GloryKey, FIDO2, WebAuthn, smart card hay USB security key.

### 0.1 Trạng thái GloryKey

Tính đến 2026-10-24, `GloryKey` **không tồn tại trong mã nguồn**. Đã grep toàn workspace (bỏ `node_modules`, `obj`, `bin`, `.vs`) với các từ khóa `GloryKey`, `FIDO2`, `WebAuthn`, `passkey`, `security key`, `USB key`, `smart card`, `PKCS#11`: **0 kết quả trong ứng dụng GlorySpace**. Hai kết quả duy nhất là tên icon của sample WinUI Gallery, không liên quan.

Vì vậy mục 8 của tài liệu này là **thiết kế kết hợp đề xuất**, không phải tính năng đã có. Nếu GloryKey là yêu cầu bắt buộc của sản phẩm, đây là khoảng trống lớn nhất giữa hiện trạng và mục tiêu.

---

## 1. Dự án là gì

### 1.1 Mục tiêu

Từ giao diện, tài liệu và luồng sử dụng, GlorySpace được định vị là:

- **Workspace cá nhân** cho sinh viên/nhóm nhỏ: quản lý dự án, lịch, tài liệu, tệp, ghi chú và trao đổi.
- **Local-first**: không có mạng vẫn tạo/sửa/xóa dự án và lịch; dữ liệu nằm trên máy trước, đồng bộ sau.
- **Tiếng Việt là ngôn ngữ mặc định**, có bản tiếng Anh; toàn bộ chuỗi UI đi qua resource.
- **Không bịa dữ liệu**: các trang chưa có nguồn phải hiện empty state giải thích, không hiển thị số liệu mẫu như thật.

### 1.2 Đối tượng sử dụng

- Người dùng cá nhân quản lý dự án học tập/cá nhân trên Windows.
- Nhóm nhỏ muốn chat 1-1 và chia sẻ sự hiện diện, chưa cần hệ thống quản trị nhóm phức tạp.
- Môi trường có thể mất mạng: dự án và lịch vẫn phải dùng được.

### 1.3 Ngoài phạm vi hiện tại

Các mục sau **không có** trong bản hiện tại, dù đôi khi tài liệu cũ nhắc tới:

- Quản lý công việc (task/work item) và tiến độ dự án.
- Thư viện tài liệu/tệp độc lập.
- AI Assistant thật.
- Team, chat nhóm, phân quyền, dự án dùng chung.
- Realtime chat, read receipt, thông báo đẩy.
- Đăng nhập bằng khóa phần cứng.
- Đóng gói MSIX/Microsoft Store, CI/CD, UI test tự động.

---

## 2. Kiến trúc tổng thể

```text
┌────────────────────────────── GlorySpaceMain (WinUI 3) ──────────────────────────────┐
│ Views (13 trang)  ──  ViewModels  ──  Services                                    │
│                                                                                    │
│  ProjectService ── JsonProjectRepository ── AtomicFile ── projects.json           │
│  ScheduleService ─ JsonScheduleRepository ─ AtomicFile ── schedule.json            │
│  SettingsService ─────────────────────────── AtomicFile ── settings.json           │
│  SupabaseAuthService ── DPAPI ── supabase-session.json                             │
│  SupabaseSyncService ── SyncMerge ── sync-state.json                               │
│  FriendService / MessageService ── Supabase PostgREST + Storage                    │
│  PresenceService ── WebSocket ── GlorySpaceHub                                     │
│  NotificationService (RAM) · Loc/Theme · AttachmentIntake                          │
└───────────────┬───────────────────────────────┬────────────────────────────────────┘
                │ HTTPS                         │ WSS
                ▼                               ▼
┌───────────────────────────────┐   ┌─────────────────────────────────────────────────┐
│ Supabase (hosted)             │   │ GlorySpaceHub — FastAPI trên Render              │
│ GoTrue: đăng nhập             │   │ Dashboard HTML + /api/* + /ws                    │
│ PostgREST: bảng/RPC           │   │ Presence RAM-only, không auth, không DB          │
│ Storage: bucket chat          │   │ Chỉ nhận hello/ping, không relay chat            │
└───────────────────────────────┘   └─────────────────────────────────────────────────┘
```

Ranh giới:

- Client **không** kết nối trực tiếp database; mọi thao tác đi qua PostgREST/RPC hoặc Storage.
- Client chỉ dùng **publishable key**; không có `service_role` trong app.
- Hub **không** phải backend nghiệp vụ: không lưu dự án, không chuyển tin nhắn, không xác thực người dùng.
- Dữ liệu cục bộ là nguồn chính cho dự án/lịch; Supabase là bản sao đồng bộ khi có mạng.

---

## 3. Công nghệ và cấu trúc mã nguồn

### 3.1 Stack

| Thành phần | Công nghệ |
|---|---|
| UI | WinUI 3, Windows App SDK 2.5.1, XAML |
| Runtime | .NET 8, `net8.0-windows10.0.19041.0` |
| Ngôn ngữ | C# nullable enabled |
| Kiến trúc UI | MVVM tự viết (`ObservableObject`, `RelayCommand`), không dùng CommunityToolkit.Mvvm |
| Lưu trữ cục bộ | JSON + ghi nguyên tử (`AtomicFile`), DPAPI cho session |
| Auth/cloud | Supabase GoTrue, PostgREST, Storage; gọi HTTP trực tiếp, không dùng SDK |
| Presence | WebSocket `ClientWebSocket` tới FastAPI |
| Test | xUnit 2.9.2 |
| Đóng gói | Unpackaged (`WindowsPackageType=None`) là cấu hình đã kiểm chứng; MSIX có công cụ nhưng chưa nghiệm thu |

### 3.2 Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `Views/` | 13 trang: Home, Workspace, Projects, ProjectDetail, Schedule, Friends, Messages, Tasks, Documents, Files, Assistant, Activity, Settings |
| `ViewModels/` | VM cho từng trang, `ProjectCatalog` dùng chung, `AccountViewModel`, `MessagesViewModel`, `FriendsViewModel` |
| `Services/` | Nghiệp vụ, repository, Supabase, sync, presence, notification, localization, theme, attachment |
| `Models/` | Entity và DTO thuần dữ liệu; không chứa `Brush` |
| `Dialogs/` | Project editor, schedule event, account, các dialog xác nhận |
| `Controls/`, `Converters/`, `Styles/` | Template, converter, màu và style |
| `Strings/vi-VN`, `Strings/en-US` | Resource `.resw`; khoảng 465 khóa mỗi ngôn ngữ |
| `supabase/` | `schema.sql` và migration idempotency |
| `GlorySpaceMain.Tests/` | 23 class test, 287 phương thức test, khoảng 349 case theo báo cáo V1.3.1 |

---

## 4. Chức năng đã phát triển

### 4.1 Shell và điều hướng

`ĐÃ CÓ`

- Cửa sổ chính tùy biến title bar, sidebar `NavigationView`, vùng nội dung `Frame`, nút Back.
- **11 mục sidebar** chia 3 nhóm:
  - Workspace: Overview, Workspace, Projects, Friends, Messages.
  - Productivity: Tasks, Documents, Files, AI Assistant.
  - System: Activity, Settings.
- `Schedule` và `ProjectDetail` **không có mục sidebar**; Schedule mở từ Home, Workspace, ProjectDetail và Tasks; ProjectDetail mở từ danh sách/tìm kiếm dự án.
- Tìm kiếm dự án ở header: gợi ý tối đa 8 kết quả, chọn gợi ý mở chi tiết, Enter mở trang Projects với bộ lọc.
- Flyout thông báo cục bộ, menu hồ sơ, đổi ngôn ngữ, đổi theme.
- Khi chưa đăng nhập, dialog tài khoản tự mở lúc khởi động; đóng dialog vẫn dùng app offline bình thường.

> Khác biệt cần xác nhận: báo cáo V1.1 ghi sidebar có 12 mục gồm Schedule và Teams; mã hiện tại có 11 mục, không có Schedule, và Teams đã được thay bằng Friends. Cần xác nhận đây là thay đổi có chủ ý hay lỗi điều hướng.

### 4.2 Bảng trạng thái theo trang

| Trang | Chức năng chính | Nguồn dữ liệu | Trạng thái | Ghi chú |
|---|---|---|---|---|
| Home / Overview | 4 thẻ thống kê, dự án gần đây, sự kiện hôm nay/sắp tới, rail lịch, thông báo phiên | `ProjectService`, `ScheduleService`, `NotificationService` | `ĐÃ CÓ` | Không còn số liệu online giả; có một sai lệch nhãn “created this week” nhưng thực tế đếm hôm nay (`HomeViewModel.cs:313`) |
| Workspace | Tóm tắt workspace, số dự án/sự kiện thật, đường dẫn dữ liệu, nút điều hướng | Service thật + `AppPaths` | `ĐÃ CÓ` | Ghi chú cũ “Friends/Messages chưa có dữ liệu” đã lỗi thời |
| Projects | Danh sách, lọc trạng thái + loại + tìm kiếm, tạo/sửa/xóa, mở chi tiết, mở thư mục dữ liệu | `ProjectService` + file JSON | `ĐÃ CÓ` | Không có phân trang; phù hợp dữ liệu nhỏ |
| ProjectDetail | Xem/sửa/xóa, timestamp thật, danh sách sự kiện gắn dự án | `ProjectService`, `ScheduleService` | `ĐÃ CÓ` | Không có tiến độ vì chưa có task |
| Schedule | Day/Week/Month, tạo/sửa/xóa sự kiện, kéo dài 15–1440 phút, gắn dự án tùy chọn | `ScheduleService` + `schedule.json` | `ĐÃ CÓ` | Không có lặp lại, nhiều ngày, nhắc hẹn, đồng bộ Google/Outlook |
| Friends | Tìm username chính xác, gửi/chấp nhận/từ chối/hủy lời mời, xóa bạn, mở chat | Supabase `friendships` + RPC | `ĐÃ CÓ` | Cần đăng nhập; chỉ quan hệ 1-1; luồng gửi/chấp nhận giữa hai tài khoản chưa được kiểm chứng đầy đủ |
| Messages | Danh sách hội thoại, thread phân trang, gửi text/ảnh/tệp, dán ảnh/tệp, kéo-thả, polling 4 giây | Supabase + Storage | `ĐÃ CÓ` | Chỉ chat 1-1; chưa realtime; chưa read receipt/unread; chưa tìm kiếm tin nhắn |
| Tasks | Empty state + 3 thẻ kế hoạch tĩnh + nút mở Schedule | Không có | `CHƯA CÓ` | Trang tự công bố “chưa có task store” |
| Documents | Empty state + nút sang Projects | Không có | `CHƯA CÓ` | Tài liệu hiện chỉ là một `ProjectType.Document`, không có kho tài liệu |
| Files | Empty state + mở thư mục dữ liệu | Không có | `CHƯA CÓ` | Không có thư viện tệp; đính kèm chỉ tồn tại trong chat |
| Assistant | Prototype chat; mọi nút mở dialog “chưa kết nối” | Không có | `CHƯA CÓ` | Không có AI provider, không có API key, không có store hội thoại |
| Activity | Nhật ký thao tác của phiên hiện tại | `NotificationService` (RAM) | `MỘT PHẦN` | Tối đa 20 mục; mất khi đóng app; không có lịch sử |
| Settings | Theme, ngôn ngữ, tên hiển thị, Hub URL, công tắc thông báo, tài khoản/sync, đường dẫn file | `SettingsService`, `Auth`, `Sync` | `ĐÃ CÓ` | 3 công tắc thông báo chỉ lưu preference, không gửi thông báo |

### 4.3 Nghiệp vụ và dịch vụ nền

#### Dự án

`ĐÃ CÓ`

- Entity `Project`: `Id`, `Name`, `Description`, `Status`, `Type`, `ColorKey`, `CreatedAt`, `UpdatedAt`.
- 4 trạng thái: Planning, Active, OnTrack, InReview.
- 6 loại: Document, Presentation, GraphicDesign, Programming, Electronics, Other.
- Giới hạn tên 80 ký tự, mô tả 280 ký tự.
- CRUD có validate, khóa đồng bộ, lỗi lưu trả về thông báo thật.
- Tìm kiếm theo tên + mô tả, không phân biệt hoa/thường; lọc theo trạng thái và loại.
- **Không có trường tiến độ**; `progress` cũ trong file được bỏ qua khi đọc và biến mất khi ghi lại.

#### Lịch

`ĐÃ CÓ`

- Entity `ScheduleEvent`: tiêu đề, ghi chú, `StartsAt`, `DurationMinutes`, `ProjectId` tùy chọn, màu, timestamp.
- CRUD đầy đủ; duration 15–1440 phút; lưới tháng 42 ô; panel ngày; chip sự kiện; xử lý quá nhiều sự kiện trong một ngày (`+N more`).
- Dữ liệu lưu riêng trong `schedule.json`, không lẫn vào project.

#### Tài khoản và đồng bộ

`ĐÃ CÓ` (mức sử dụng được, chưa production)

- Đăng ký/đăng nhập bằng username + mật khẩu qua Supabase GoTrue.
- Username được băm thành email nội bộ dạng `u<SHA256>@gloryspace.invalid`; email liên hệ là metadata tùy chọn.
- Access/refresh token lưu bằng DPAPI trong `supabase-session.json`.
- Refresh sớm 60 giây; refresh bị từ chối thì xóa phiên và phát `AuthChanged`.
- Đồng bộ **chỉ projects + schedule_events**, không đồng bộ bạn bè/chat.
- Đọc phân trang 500 bản ghi; upsert theo `(user_id, id)`; xóa mềm bằng `deleted_at`.
- Tự động đồng bộ sau khởi động 1,5 giây, định kỳ 2 phút, debounce 2,5 giây, flush khi đóng cửa sổ tối đa 4 giây.
- Merge ba chiều, last-write-wins, baseline lưu trong `sync-state.json`; xóa cục bộ thua sửa remote để tránh mất nội dung; tombstone luôn mới hơn baseline ít nhất 1 ms.
- Phát hiện baseline thuộc tài khoản khác → yêu cầu người dùng xác nhận trước khi merge.

#### Bạn bè

`ĐÃ CÓ`

- Tìm hồ sơ theo username chính xác qua RPC `search_gloryspace_profile`.
- Gửi lời mời, chấp nhận, từ chối, hủy, xóa bạn.
- Đọc danh sách qua RPC `gloryspace_friends`.
- Mở hội thoại 1-1 qua RPC `gloryspace_open_conversation`; chỉ cho phép khi còn quan hệ bạn bè `accepted`.

#### Chat 1-1

`ĐÃ CÓ`

- Danh sách hội thoại + tin cuối; mở thread; gửi text.
- Tải 40 tin mỗi trang; catch-up tối đa 200 tin/trang, 20 trang.
- Gửi ảnh/tệp lên Supabase Storage; signed URL 60 phút, cache 10 phút.
- Giới hạn 20 MB/tệp, tối đa 8 tệp/lần.
- Ba đường vào: FileOpenPicker, Ctrl+V (ảnh hoặc tệp), kéo-thả vào thread.
- Ảnh clipboard dạng DIB được chuyển thành PNG trước khi upload.
- Chống trùng bằng `client_message_id`; nếu cột migration chưa có, app tự tắt bảo vệ và gửi không kèm cột.
- Polling 4 giây khi trang Messages đang mở.

`MỘT PHẦN`

- Không có realtime transport; độ trễ tối đa khoảng 4 giây.
- Không có read receipt, unread badge, typing indicator, mention, tìm kiếm tin nhắn.
- Không có cache thread/outbox offline; mất mạng thì không gửi được và không đọc được lịch sử từ máy.
- Chỉ hội thoại 2 người; không có chat nhóm.

#### Thông báo

`ĐÃ CÓ`

- `NotificationService` giữ tối đa 20 mục trong RAM.
- Sinh thông báo từ tạo/sửa/xóa dự án và sự kiện.
- Flyout trong cửa sổ chính; nút Clear.

`CHƯA CÓ`

- Lưu thông báo qua restart.
- Toast Windows, push, email.
- Server thông báo; 3 công tắc trong Settings chỉ lưu preference.

#### Presence

`ĐÃ CÓ`

- `PresenceService` mở WebSocket tới `HubUrl` + `/ws` khi app chạy.
- Gửi `hello` với `client`, `userId`, `name`, `device`, `version`; sau đó ping mỗi 20 giây.
- Reconnect backoff 2–30 giây kèm jitter; lỗi hub không chặn app offline.
- Hub timeout 60 giây, hiển thị thiết bị online trên dashboard.

`MỘT PHẦN`

- App **không đọc/hiển thị** danh sách người online; vòng receive chỉ đọc rồi bỏ.
- Hub không xác thực; `userId` do client tự khai nên có thể mạo.
- Hub lưu RAM, restart là mất; không phù hợp nhiều instance.

#### Cài đặt, ngôn ngữ, theme

`ĐÃ CÓ`

- Theme Light/Dark/System, lưu và khôi phục sau restart.
- Ngôn ngữ Việt/Anh, đổi tức thời không cần restart; test kiểm tra parity key giữa hai locale.
- Tên hiển thị, Hub URL, đường dẫn file dữ liệu.
- Tài khoản: đăng nhập/đăng xuất, trạng thái sync, xử lý xung đột tài khoản.

#### Lưu trữ cục bộ

`ĐÃ CÓ`

- `%LOCALAPPDATA%\GlorySpace\data` cho bản unpackaged; `LocalFolder\data` cho bản packaged.
- 5 file: `projects.json`, `schedule.json`, `settings.json`, `supabase-session.json`, `sync-state.json`.
- Ghi nguyên tử: file tạm + `File.Replace` + `.bak`, khóa theo từng file, 4 lần thử.
- File JSON hỏng được giữ nguyên, không ghi đè; app chuyển sang chế độ không ghi được và báo lỗi.
- Session Supabase mã hóa bằng DPAPI với entropy cố định `GlorySpace.Supabase.Session.v1`.
- Projects/schedule/settings **không** mã hóa.

#### Tệp đính kèm

`ĐÃ CÓ`

- `AttachmentIntake` là nơi duy nhất quyết định MIME và luật nhận tệp cho cả ba đường vào.
- Loại bỏ thư mục, tệp không tồn tại, tệp 0 byte, tệp > 20 MB, tệp đang bị khóa, và phần vượt quá 8 tệp.
- Ảnh clipboard được mã hóa lại thành PNG; nếu DIB thiếu BMP header thì ghép header rồi thử lại.

### 4.4 Luồng dữ liệu chính

**Tạo/sửa dự án**

```text
View → ViewModel → ProjectService → JsonProjectRepository → AtomicFile
                         │
                         ├→ ProjectCatalog (cập nhật tại chỗ)
                         ├→ NotificationService
                         └→ SupabaseSyncService.NotifyLocalChange()
```

**Gửi tin nhắn**

```text
MessagesPage → MessagesViewModel → MessageService
                                   ├→ Storage upload (nếu có tệp)
                                   ├→ PostgREST insert messages
                                   └→ cập nhật conversation preview
```

**Presence**

```text
App khởi động → PresenceService.Start() → WebSocket /ws
     → hello → ping 20s → hub cập nhật dashboard
     → app đóng → StopAsync() → hub xóa khỏi danh sách
```

### 4.5 Mức kiểm chứng đã ghi nhận

- Báo cáo V1.3.1: build 0 warning/0 error; `349 passed / 0 failed / 0 skipped`.
- Đã kiểm chứng trên app thật: đăng nhập, tạo/sửa/xóa dự án, tạo/sửa/xóa sự kiện, chat gửi text/ảnh/tệp, dán ảnh, dán tệp, FileOpenPicker, restart giữ dữ liệu.
- **Chưa kiểm chứng đầy đủ**: gửi/chấp nhận lời mời bạn bè giữa hai tài khoản thật; kéo-thả bằng chuột thật từ Explorer; Light theme trên toàn bộ các trang; nhịp poll 4 giây khi tài khoản kia gửi tin; đo reconnect thật của hub khi rút mạng.
- Không có UI test tự động; các kiểm chứng giao diện là thao tác tay qua UI Automation + ảnh chụp.

---

## 5. Dữ liệu và backend

### 5.1 Tệp cục bộ

| Tệp | Nội dung | Ghi chú |
|---|---|---|
| `projects.json` | Mảng project | camelCase, `WriteIndented`; không có `progress` |
| `schedule.json` | Mảng sự kiện | `startsAt` là `DateTimeOffset`; `projectId` liên kết mềm |
| `settings.json` | Theme, language, displayName, hubUrl, deviceId, 3 cờ thông báo | Không chứa token |
| `supabase-session.json` | Envelope `{version, protected}` | DPAPI; xóa cả `.bak` khi đăng xuất |
| `sync-state.json` | Baseline merge + trạng thái tài khoản | Dùng để phát hiện xung đột |
| `*.json.bak` | Bản trước khi ghi | Do `File.Replace` tạo |
| `*.<guid>.tmp` | File tạm | Xóa sau khi swap |

### 5.2 Supabase

Schema hiện tại tạo **7 bảng**, 1 bucket Storage và 8 hàm RPC:

| Bảng | Vai trò | Khóa/ràng buộc chính |
|---|---|---|
| `profiles` | Hồ sơ người dùng | PK = FK `auth.users(id)`; username unique không phân biệt hoa/thường |
| `projects` | Dự án | PK `(user_id, id)`; RLS theo `auth.uid()` |
| `schedule_events` | Sự kiện lịch | PK `(user_id, id)`; `project_id` không FK |
| `friendships` | Lời mời/kết bạn | Unique cặp `least/greatest`; trạng thái `pending/accepted` |
| `conversations` | Hội thoại 1-1 | Không có bảng thành viên nhóm riêng |
| `conversation_members` | Thành viên hội thoại | PK `(conversation_id, user_id)` |
| `messages` | Tin nhắn | `kind` text/image/file; `client_message_id` unique từng phần |

RPC chính:

| RPC | Mục đích |
|---|---|
| `search_gloryspace_profile(text)` | Tìm đúng một hồ sơ theo username, loại chính mình |
| `gloryspace_friends()` | Danh sách bạn bè + lời mời + hồ sơ bên kia |
| `gloryspace_is_conversation_member(uuid)` | Kiểm tra thành viên cho RLS/Storage |
| `gloryspace_conversation_has_friendship(uuid)` | Kiểm tra quan hệ bạn bè còn hiệu lực |
| `gloryspace_open_conversation(uuid)` | Tìm hoặc tạo hội thoại 2 người |
| `gloryspace_conversations()` | Danh sách hội thoại + tin cuối |
| `gloryspace_chat_conversation_id(text)` | Parse đường dẫn Storage |
| `gloryspace_can_access_chat_object(text)` | Policy truy cập file chat |

RLS:

- Bật cho cả 7 bảng.
- `anon` bị thu hồi toàn bộ quyền trên bảng/RPC.
- `projects`/`schedule_events` chỉ SELECT/INSERT/UPDATE bản ghi của chính mình; không cấp DELETE (xóa mềm).
- `messages` bất biến sau khi gửi; chỉ thành viên còn quan hệ bạn bè mới gửi được.
- Storage bucket `chat` là private; signed URL có thời hạn.

Trigger đáng chú ý:

- `on_auth_user_created_gloryspace`: tạo `profiles` từ metadata khi đăng ký.
- `keep_newest_gloryspace_row`: từ chối ghi đè bằng bản cũ hơn trên `projects`/`schedule_events`.
- Trigger cập nhật `updated_at` cho profile/friendship.

### 5.3 Quy tắc đồng bộ

- Phạm vi: chỉ `projects` và `schedule_events`.
- So sánh ba chiều: bản cục bộ, bản remote, baseline.
- Không có baseline: bên nào `updated_at` mới hơn thắng; bằng nhau thì tin server.
- Xóa cục bộ thua sửa remote để không mất nội dung.
- Row biến mất khỏi server (bị xóa ngoài app) được upload lại.
- Id không phải UUID bị bỏ qua.
- Lỗi ghi baseline không làm fail toàn bộ sync; chỉ mất baseline lần sau.
- Xung đột tài khoản: baseline thuộc user khác → yêu cầu xác nhận trước khi merge.

### 5.4 GlorySpaceHub

| Mục | Hiện trạng |
|---|---|
| Công nghệ | FastAPI + Uvicorn, Jinja2, JS tĩnh |
| Endpoint | `GET /`, `/api/logs`, `/api/stats`, `/api/users`, `/health`, `WS /ws` |
| Giao thức | `hello`/`identify` (client `gloryspace`), `ping` → `pong`, broadcast `users` |
| Heartbeat | App ping 20 giây; hub timeout 60 giây; watchdog quét 15 giây |
| Lưu trữ | RAM: `dict` socket, log `deque(maxlen=200)`, biến đếm |
| Xác thực | Không có |
| Dashboard | Thiết bị online, log request, uptime, ping; không hiển thị nội dung chat |
| Deploy | Render free tier; ngủ sau khoảng 15 phút idle; nên chạy 1 instance |
| Giới hạn | Không DB, không auth, không rate limit, không relay chat, state mất khi restart |

---

## 6. Bảo mật hiện tại

### 6.1 Biện pháp đang có

| Lớp | Hiện trạng |
|---|---|
| Tài khoản | Username + mật khẩu qua Supabase GoTrue; không lưu mật khẩu trong app |
| Phiên | Access/refresh token mã hóa bằng DPAPI; refresh sớm; logout xóa file |
| Phân quyền dữ liệu | RLS trên toàn bộ bảng; `anon` bị thu hồi; client chỉ dùng publishable key |
| Tệp chat | Bucket private; signed URL 60 phút; policy theo thành viên hội thoại |
| Cục bộ | Ghi nguyên tử; file hỏng không bị ghi đè |
| Hub | Không nhận dữ liệu nhạy cảm; chỉ hello/ping; giới hạn kích thước message 4000 byte |

### 6.2 Khoảng trống bảo mật

| Vấn đề | Mức độ | Ghi chú |
|---|---|---|
| Chưa có khóa phần cứng/2FA | Cao nếu sản phẩm yêu cầu | Hiện chỉ username + mật khẩu; không có GloryKey, TOTP, WebAuthn |
| `service_role` từng bị dán ra ngoài | Cao | Phải rotate trong Supabase Dashboard; không đưa vào source/chat/tài liệu |
| Hub công khai, không auth | Trung bình-cao | Ai cũng xem được log IP, tên hiển thị, GUID thiết bị; `userId` có thể mạo |
| Dữ liệu cục bộ không mã hóa | Trung bình | Projects/schedule/settings đọc được bởi bất kỳ tiến trình cùng user |
| Chat không E2EE | Trung bình | Nội dung nằm plaintext trong Supabase; nhà cung cấp/quản trị có thể đọc |
| Không có rate limit/khóa tài khoản | Trung bình | Phụ thuộc Supabase; chưa có chính sách riêng |
| Không có audit log đăng nhập | Trung bình | Chỉ có log hub, không gắn với tài khoản |
| Không có quy trình thu hồi phiên/thiết bị | Trung bình | Đăng xuất cục bộ, không có danh sách phiên |
| Không có backup/export dữ liệu | Trung bình | Người dùng phải tự sao lưu thư mục `data` |

### 6.3 Việc cần làm ngay

1. Rotate `service_role` nếu chưa làm; xác nhận không còn trong bất kỳ file nào.
2. Tạo backup/version control cho workspace (hiện **không có git repo**).
3. Chốt mô hình mối đe dọa cho GloryKey trước khi viết code.
4. Thêm giới hạn/kiểm tra cho hub nếu tiếp tục dùng công khai.
5. Ghi rõ trong UI/tài liệu rằng hub không phải kênh chat và không xác thực danh tính.

---

## 7. Tính năng chưa phát triển

Phần này là danh mục đầy đủ các khoảng trống, kèm điều kiện cần để làm. Các mục `MỘT PHẦN` đã có code nhưng chưa đủ; các mục `CHƯA CÓ` không có mã nguồn.

### 7.1 Quản lý công việc và nội dung

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| Task/work item | Trang Tasks + 3 thẻ kế hoạch tĩnh | Model `Task`, repository, service, VM, CRUD, gắn project, trạng thái hoàn thành | `CHƯA CÓ` |
| Tiến độ dự án | Không có | Suy ra `done/total` từ task; hiển thị trên card/detail | `CHƯA CÓ` |
| Documents | `ProjectType.Document` | Kho tài liệu, editor, metadata, tìm kiếm, liên kết project | `CHƯA CÓ` |
| Files | Mở thư mục dữ liệu | Thư viện tệp, upload/download, phân loại, tìm kiếm, quota | `CHƯA CÓ` |
| AI Assistant | Prototype giao diện | Provider AI, API key an toàn, store hội thoại, ngữ cảnh dự án, streaming | `CHƯA CÓ` |
| Activity history | Nhật ký phiên hiện tại | Lưu bền, phân trang, lọc theo đối tượng, audit | `MỘT PHẦN` |
| Tìm kiếm toàn cục | Tìm dự án + username | Tìm sự kiện, tin nhắn, tệp, tài liệu, task | `MỘT PHẦN` |
| Sao lưu/khôi phục | File `.bak` | Export/import, backup định kỳ, phục hồi giao diện | `CHƯA CÓ` |

### 7.2 Cộng tác và chat

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| Team/nhóm | Không | Model Team, thành viên, vai trò, lời mời, quyền | `CHƯA CÓ` |
| Chat nhóm | Chat 1-1 | Hội thoại >2 người, quản lý thành viên, rời nhóm | `CHƯA CÓ` |
| Dự án dùng chung | Dự án thuộc từng user | Chủ sở hữu nhóm, chia sẻ, phân quyền, RLS theo team | `CHƯA CÓ` |
| Realtime chat | Polling 4 giây | WebSocket/Supabase Realtime, trạng thái kết nối, retry | `MỘT PHẦN` |
| Read receipt/unread | Không | Bảng `message_reads`, badge, đánh dấu đã đọc | `CHƯA CÓ` |
| Typing indicator | Không | Presence theo hội thoại | `CHƯA CÓ` |
| Mention | Không | Parse `@username`, thông báo | `CHƯA CÓ` |
| Tìm kiếm tin nhắn | Không | Full-text search, phân trang kết quả | `CHƯA CÓ` |
| Outbox offline | Không | Hàng đợi gửi, idempotency, thứ tự, trạng thái pending/failed | `CHƯA CÓ` |
| Cache hội thoại | Không | SQLite/JSON cache để đọc offline | `CHƯA CÓ` |
| E2EE | Không | Quyết định có/không; nếu có phải đổi tìm kiếm và key management | `CHƯA CÓ` |
| Chính sách dữ liệu | Không | Xóa/ẩn lịch sử khi rời nhóm, export, retention | `CHƯA CÓ` |

Lưu ý: tài liệu `ONLINE-COLLABORATION-DESIGN.md` mô tả SignalR, Ed25519, team, thread theo dự án. Đó là **đề xuất cũ**, chưa có code; hướng presence hiện hành là hub FastAPI. Không nên coi tài liệu đó là thiết kế đang triển khai.

### 7.3 Lịch

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| Sự kiện lặp lại | Không | RRULE hoặc mô hình recurrence | `CHƯA CÓ` |
| Sự kiện nhiều ngày | Một `StartsAt` + duration | `EndAt`/all-day, hiển thị multi-day | `CHƯA CÓ` |
| Nhắc hẹn | Không | Notification scheduler, toast | `CHƯA CÓ` |
| Đồng bộ Google/Outlook | Không | OAuth, calendar API, đồng bộ hai chiều | `CHƯA CÓ` |
| Múi giờ | Lưu `DateTimeOffset` | Chọn múi giờ, hiển thị theo múi giờ người xem | `MỘT PHẦN` |
| Phát hiện trùng lịch | Không | Cảnh báo chồng chéo | `CHƯA CÓ` |
| Liên kết task | Chỉ liên kết project | Task theo sự kiện/dự án | `CHƯA CÓ` |

### 7.4 Danh tính và tài khoản

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| GloryKey | Không | Toàn bộ tích hợp khóa phần cứng | `CHƯA CÓ` |
| 2FA/MFA | Không | TOTP, WebAuthn, recovery codes | `CHƯA CÓ` |
| Quên mật khẩu | Không | Luồng reset qua email thật; hiện username ánh xạ email nội bộ | `CHƯA CÓ` |
| Khôi phục tài khoản | Không | Recovery code, xác nhận thiết bị, admin reset | `CHƯA CÓ` |
| Quản lý thiết bị/phiên | Không | Danh sách phiên, thu hồi từ xa | `CHƯA CÓ` |
| Audit đăng nhập | Không | Log ai đăng nhập, từ đâu, thất bại bao nhiêu lần | `CHƯA CÓ` |
| Xóa/export tài khoản | Không | Quy trình GDPR-style | `CHƯA CÓ` |
| Đa tài khoản | Một tài khoản tại một thời điểm | Chuyển nhanh, lưu nhiều phiên | `CHƯA CÓ` |

### 7.5 Presence và thông báo

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| Hiển thị online trong app | Gửi hello/ping | Đọc danh sách, hiển thị bạn bè online, trạng thái idle | `MỘT PHẦN` |
| Online theo bạn bè | Không | Lọc presence theo quan hệ bạn bè | `CHƯA CÓ` |
| Last seen | Không | Lưu thời điểm cuối, hiển thị “x phút trước” | `CHƯA CÓ` |
| Thông báo đẩy | Không | Toast Windows, push, email | `CHƯA CÓ` |
| Lưu thông báo | RAM 20 mục | `notifications.json`, lịch sử, đánh dấu đã đọc | `CHƯA CÓ` |
| Hub bền vững | RAM | DB, auth, rate limit, multi-instance | `CHƯA CÓ` |

### 7.6 Hạ tầng, phát hành, vận hành

| Hạng mục | Hiện có | Thiếu | Trạng thái |
|---|---|---|---|
| Git/version control | Không có repo | Init git, tag phiên bản, backup | `CHƯA CÓ` |
| CI/CD | Không | Build/test tự động, publish artifact | `CHƯA CÓ` |
| MSIX/Store | Công cụ có sẵn | Đóng gói, ký, cập nhật; `runFullTrust` chặn Store | `CHƯA CÓ` |
| UI automation test | Script tay `_verify` | Test harness ổn định, chạy trong CI | `CHƯA CÓ` |
| Migration dữ liệu | Không có `schemaVersion` | Version field + migration cho JSON | `CHƯA CÓ` |
| Phân trang Projects | Không | Sort + paging khi dữ liệu lớn | `CHƯA CÓ` |
| Observability | Log cục bộ/hub | Telemetry, crash report, metric | `CHƯA CÓ` |
| Đa instance hub | 1 instance RAM | Shared store + sticky session hoặc stateless presence | `CHƯA CÓ` |

### 7.7 Đã có code nhưng chưa kiểm chứng đủ

Các mục này **không phải** “chưa phát triển”; chúng đã có code nhưng báo cáo chưa xác nhận đầy đủ:

- Gửi/chấp nhận lời mời bạn bè giữa hai tài khoản thật.
- Kéo-thả tệp bằng chuột thật từ Explorer (mới kiểm chứng logic sau cú thả và đường dán tệp).
- Light theme trên toàn bộ các trang.
- Nhịp polling 4 giây khi tài khoản thứ hai gửi tin.
- Reconnect thật của hub khi rút mạng 30 giây.
- Chạy bản packaged/MSIX.

---

## 8. GloryKey — khóa đăng nhập phần cứng

> Trạng thái: `CHƯA CÓ` trong mã nguồn. Toàn bộ mục này là thiết kế đề xuất để trả lời câu hỏi “nếu kết hợp GloryKey thì làm thế nào”, không phải mô tả tính năng đã hoàn thành.

### 8.1 Hiện trạng đăng nhập

Luồng hiện tại:

```text
AccountDialog
  → SupabaseAuthService.SignInAsync(username, password)
  → username được băm thành email nội bộ
  → POST /auth/v1/token?grant_type=password
  → access_token + refresh_token
  → SupabaseSessionStore (DPAPI) → supabase-session.json
  → SupabaseRestClient dùng access_token cho PostgREST/Storage
```

Đặc điểm:

- Không có yếu tố phần cứng nào.
- Không có MFA.
- Không có khôi phục mật khẩu.
- Session được bảo vệ bằng DPAPI theo tài khoản Windows, không theo thiết bị rời.
- Bất kỳ ai đăng nhập được Windows bằng tài khoản của người dùng đều có thể mở app và dùng session đã lưu.

### 8.2 GloryKey có thể đóng vai trò gì

Có ba mức, tăng dần theo độ bảo mật và công sức:

| Mức | Cơ chế | Bảo vệ được gì | Không bảo vệ được gì | Khi nào chọn |
|---|---|---|---|---|
| A. Khóa cục bộ | App yêu cầu GloryKey ký challenge trước khi giải mã session/khởi động sync | Người khác dùng chung máy, mở app khi chủ vắng mặt | Malware chạy cùng user; password vẫn dùng được nếu fallback | Bước đệm UX, demo |
| B. Yếu tố thứ hai | Đăng nhập = password + GloryKey assertion | Lộ mật khẩu vẫn không vào được nếu không có khóa | Phishing có thể lừa cả hai; vẫn cần password | Mục tiêu gần hạn, ít thay đổi backend |
| C. Khóa chính (passwordless) | GloryKey là yếu tố duy nhất; server xác minh assertion và cấp phiên | Không còn mật khẩu để lộ/dò; UX tốt | Phức tạp recovery, cần broker/DB, cần chuẩn hóa thiết bị | Dài hạn, nếu GloryKey là FIDO2 chuẩn |

Khuyến nghị: **B là mục tiêu gần hạn**, **C là mục tiêu dài hạn**, **A chỉ là cầu nối**. Không nên quảng cáo A là “đăng nhập bằng khóa phần cứng” nếu password vẫn là đường vào chính.

### 8.3 Hai hướng kỹ thuật

#### Hướng 1 — GloryKey tương thích FIDO2/WebAuthn (ưu tiên)

- Dùng chuẩn WebAuthn/CTAP2 thay vì tự viết giao thức.
- Windows có sẵn hạ tầng WebAuthn/Windows Hello; thiết bị FIDO2 USB có thể dùng làm authenticator.
- Server lưu `credential_id`, public key, sign counter; không bao giờ giữ private key.
- Ưu điểm: chuẩn, có ecosystem, chống phishing theo origin/RP ID, hỗ trợ user verification (PIN/biometric).
- Nhược điểm: cần xác định RP ID/origin phù hợp với ứng dụng desktop unpackaged; cần backend xác minh assertion; cần kiểm tra Supabase có hỗ trợ passkey hay không (nếu không, phải làm broker).

#### Hướng 2 — GloryKey là thiết bị proprietary

- Thiết bị cung cấp SDK/driver và API ký challenge (thường ECDSA P-256).
- App gọi SDK để tạo cặp khóa trong secure element; chỉ public key ra ngoài.
- Server xác minh chữ ký trên nonce; lưu public key + counter.
- Ưu điểm: phụ thuộc thiết bị cụ thể, có thể tích hợp sâu.
- Nhược điểm: khóa vào SDK/vendor; khó thay thiết bị; rủi ro nếu vendor không có secure element hoặc API không đủ chắc.
- **Không tự viết thuật toán mã hóa**; chỉ dùng chữ ký chuẩn do thiết bị/SDK cung cấp.

### 8.4 Kiến trúc kết hợp đề xuất

```text
┌──────────────┐      USB/HID/CTAP2      ┌─────────────────────────────┐
│  GloryKey    │ ◄─────────────────────► │ Windows WebAuthn / vendor   │
│  (secure     │                         │ SDK trên máy người dùng     │
│   element)   │                         └──────────────┬──────────────┘
└──────────────┘                                        │
                                                        ▼
┌──────────────────────────── GlorySpaceMain ─────────────────────────────┐
│ GloryKeyService                                                         │
│  - phát hiện thiết bị, trạng thái cắm/rút                               │
│  - enroll: tạo credential, gửi public key                              │
│  - assert: ký challenge, gửi assertion                                 │
│  - khóa/mở khóa cục bộ (tùy chọn)                                      │
│                                                                         │
│ AccountViewModel / AccountDialog / Settings (Security section)          │
│ SupabaseAuthService (chỉ gọi hook xác thực, không nhúng logic khóa)    │
│ SupabaseSessionStore (tùy chọn: session chỉ dùng sau khi mở khóa)      │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ HTTPS
                                ▼
┌────────────────────── Auth broker / backend ────────────────────────────┐
│ - phát challenge, xác minh assertion, chống replay                     │
│ - lưu hardware_credentials, auth_challenges, auth_audit                │
│ - cấp phiên Supabase (custom JWT) hoặc xác nhận yếu tố thứ hai         │
│                                                                         │
│ Lựa chọn: Supabase Edge Function + bảng riêng, hoặc dịch vụ auth riêng │
│ Không đặt logic này trong hub FastAPI RAM-only hiện tại.               │
└─────────────────────────────────────────────────────────────────────────┘
```

Điểm quan trọng: **hub presence hiện tại không đủ điều kiện làm auth broker** vì không có DB, không auth, state mất khi restart. Nếu cần broker, phải thêm database và mô hình bảo mật riêng, hoặc dùng Supabase Edge Functions/dịch vụ ngoài.

### 8.5 Luồng nghiệp vụ đề xuất

#### Đăng ký khóa (enrollment)

1. Người dùng đăng nhập bằng phương thức hiện tại.
2. App phát hiện GloryKey; hiển thị tên thiết bị, loại, khả năng user verification.
3. App yêu cầu tạo credential; thiết bị yêu cầu chạm/PIN.
4. App gửi `credential_id`, public key, thuật toán, tên thiết bị lên backend.
5. Backend lưu vào `hardware_credentials`, gắn với `user_id`; ghi audit.
6. App đề nghị đăng ký **ít nhất hai khóa** hoặc tạo recovery codes một lần.
7. Không cho đăng ký khóa nếu phiên hiện tại chưa được xác minh gần đây (re-auth).

#### Đăng nhập bằng GloryKey

1. Người dùng chọn tài khoản hoặc nhập username.
2. App xin challenge từ backend: nonce ngẫu nhiên, TTL ngắn (ví dụ 60 giây), gắn với user + RP ID.
3. App gọi thiết bị ký challenge; người dùng chạm/PIN.
4. App gửi assertion: `credential_id`, `client_data_json`, `authenticator_data`, `signature`.
5. Backend xác minh:
   - challenge còn hạn, chưa dùng;
   - credential thuộc đúng user, chưa revoked;
   - chữ ký hợp lệ với public key;
   - sign counter không giảm (nếu thiết bị hỗ trợ);
   - user presence/user verification đạt yêu cầu.
6. Nếu là yếu tố thứ hai: backend trả `ok`, app tiếp tục đăng nhập password và lưu session.
7. Nếu là passwordless: backend cấp phiên (custom JWT hoặc token trao đổi một lần); app lưu session qua DPAPI.
8. Ghi audit: thời gian, thiết bị, kết quả, IP (nếu có chính sách).

#### Khóa cục bộ (tùy chọn)

1. Khi app khởi động, trước khi đọc session, yêu cầu GloryKey ký challenge cục bộ.
2. Chỉ sau khi xác minh mới giải mã session và bật sync/presence.
3. Rút khóa giữa chừng: app khóa UI, dừng sync, có thể giữ tiến trình nhưng không cho thao tác.
4. Fallback: password hoặc recovery code; không được im lặng bỏ qua.

### 8.6 Dữ liệu đề xuất

```text
hardware_credentials
  id                uuid primary key
  user_id           uuid references auth.users(id)
  credential_id     text unique
  public_key        text
  algorithm         text        -- ví dụ ES256
  label             text        -- "GloryKey USB 1"
  sign_count        bigint
  created_at        timestamptz
  last_used_at      timestamptz
  revoked_at        timestamptz null

auth_challenges
  id                uuid primary key
  user_id           uuid
  nonce             text unique
  purpose           text        -- enroll / sign_in / unlock
  expires_at        timestamptz
  used_at           timestamptz null

auth_audit
  id                uuid primary key
  user_id           uuid
  event             text        -- enroll / sign_in_ok / sign_in_failed / revoke
  credential_id     text null
  device_label      text null
  ip                inet null
  created_at        timestamptz
```

Ghi chú:

- Không lưu private key, seed, hay PIN.
- `public_key`/`credential_id` không phải secret nhưng vẫn nên hạn chế đọc.
- Bảng auth phải có RLS hoặc chỉ truy cập qua backend; client không được tự ghi `auth_audit`.

### 8.7 Điểm sửa trong mã nguồn (đề xuất)

| File | Thay đổi |
|---|---|
| `Services/GloryKeyService.cs` | Mới: phát hiện thiết bị, trạng thái, enroll, assert, lỗi, sự kiện |
| `Services/AppServices.cs` | Đăng ký singleton `GloryKey`; khởi tạo sau `Settings` |
| `Dialogs/AccountDialog.xaml(.cs)` | Nút “Đăng nhập bằng GloryKey”, trạng thái cắm/rút, lỗi |
| `ViewModels/AccountViewModel.cs` | State machine: signed out, password ok, key required, verifying, locked |
| `Services/SupabaseAuthService.cs` | Hook xác thực yếu tố thứ hai; không nhúng logic thiết bị |
| `Services/SupabaseSessionStore.cs` | Tùy chọn: chỉ giải mã sau khi mở khóa bằng khóa; không lưu key material |
| `Views/SettingsPage.xaml(.cs)` + `SettingsViewModel` | Mục Security: đăng ký/thu hồi khóa, lần dùng cuối, recovery codes |
| `supabase/schema.sql` + migration | Ba bảng đề xuất + RLS/policy |
| `GlorySpaceMain.Tests/` | `GloryKeyServiceTests` với provider giả; `AccountViewModelTests`; test lỗi/replay/revoke |
| Backend broker | Chỉ thêm khi chọn mức B/C; không dùng hub RAM-only |

### 8.8 Yêu cầu bảo mật

- Private key không rời thiết bị; không export; không ghi file.
- Dùng chuẩn (WebAuthn/CTAP2) hoặc SDK có secure element; không tự chế crypto.
- Challenge dùng một lần, TTL ngắn, gắn với user + RP ID + purpose.
- Kiểm tra sign counter nếu thiết bị hỗ trợ; phát hiện clone.
- Yêu cầu user presence; ưu tiên user verification (PIN/biometric).
- Rate limit, audit, cảnh báo nhiều lần thất bại.
- Recovery: hai khóa + recovery code một lần; quy trình thu hồi rõ ràng.
- Không gửi password/token lên hub; hub vẫn chỉ presence.
- Không đưa `service_role` vào client; rotate khóa đã lộ.
- Ghi rõ mô hình mối đe dọa: thiết bị mất, malware cùng user, phishing, replay, clone, insider.
- Nếu chỉ làm mức A, phải nói rõ trong UI: “khóa bảo vệ việc mở app, không thay thế xác thực tài khoản”.

### 8.9 Phân kỳ đề xuất

| Giai đoạn | Mục tiêu | Việc chính | “Xong” nghĩa là |
|---|---|---|---|
| G0 — Spike | Chốt giao thức và khả năng thiết bị | Kiểm tra GloryKey có phải FIDO2/CTAP2 hay proprietary; thử detect + ký/verify challenge trên máy thật; đo hành vi cắm/rút | Có báo cáo: thiết bị hỗ trợ gì, API nào, RP ID/origin nào, rủi ro |
| G1 — Khóa cục bộ | Chặn mở app khi không có khóa | `GloryKeyService`, màn hình mở khóa, Settings đăng ký khóa, fallback password/recovery | Cắm khóa mở được; rút khóa khóa UI; sai khóa báo lỗi; test giả lập pass |
| G2 — Yếu tố thứ hai | Password + GloryKey | Broker xác minh assertion, bảng auth, audit, recovery, thu hồi | Đăng nhập thật với password + khóa; lộ password không đủ; audit ghi đúng; test replay/revoke |
| G3 — Passwordless | GloryKey là yếu tố chính | Custom JWT/token exchange, multi-device, recovery, admin, penetration test | Đăng nhập không password; mất khóa khôi phục được; thu hồi từ xa; kiểm thử bảo mật |

Thứ tự này giữ nguyên nguyên tắc “đo trước, làm UI sau”: G0 phải xác nhận thiết bị và backend trước khi đầu tư G1–G3.

### 8.10 Câu hỏi cần chốt trước khi code

1. GloryKey là thiết bị **FIDO2/WebAuthn chuẩn** hay **proprietary**? Có SDK/tài liệu giao thức không?
2. Thiết bị có **secure element**, **user verification** (PIN/biometric) và **sign counter** không?
3. GloryKey thay thế password hay chỉ là yếu tố thứ hai?
4. Backend nào xác minh assertion: Supabase native passkey (nếu có), Supabase Edge Function, hay broker riêng?
5. Chính sách recovery: hai khóa, recovery code, admin reset, hay xác nhận thiết bị khác?
6. Mô hình triển khai: chỉ desktop unpackaged, hay cần MSIX/Store? Điều này ảnh hưởng RP ID/origin và cách gọi WebAuthn.
7. Có yêu cầu doanh nghiệp nào khác không (PKI/smart card, chính sách khóa, audit retention)?
8. Ai vận hành backend auth và ai chịu trách nhiệm rotate/revoke?

---

## 9. Build, test và chạy

### 9.1 Lệnh đã dùng thành công

```bash
# Test toàn solution (bắt buộc Platform=x64 và WindowsPackageType=None)
dotnet test GlorySpaceMain.slnx -p:WindowsPackageType=None -p:Platform=x64

# Build app
dotnet build GlorySpaceMain/GlorySpaceMain.csproj \
  -p:WindowsPackageType=None -p:Platform=x64 \
  -p:RuntimeIdentifier= -p:SelfContained=false

# Chạy bản unpackaged
bin/x64/Debug/net8.0-windows10.0.19041.0/GlorySpaceMain.exe
```

Lưu ý:

- Thiếu `-p:Platform=x64` dễ rơi vào ARM64 và lỗi host `dotnet.exe`.
- Thiếu `-p:WindowsPackageType=None` gặp `REGDB_E_CLASSNOTREG` khi test.
- Phải đóng app trước khi build vì exe bị khóa.
- **Không chạy** exe trong `bin\x64\Debug\...\win-x64`; thư mục đó có thể là bản cũ sót lại, không được cập nhật bởi lệnh build trên.

### 9.2 Phạm vi test

- 23 class, 287 phương thức test, khoảng 349 case.
- Bao phủ: project service/repository/model, schedule, settings, atomic file, notification, relative time, localization, attachment intake, Supabase auth/config/session/sync, sync merge/apply/state, friends, messages, view models.
- Có `FakeSupabaseServer` mô phỏng GoTrue + PostgREST + Storage, với các cờ offline/fail/unauthorized.
- **Không có** test cho `PresenceService`, `ThemeService`, `WorkspaceViewModel`, `DataFolderActions`, `AccountSyncFlow`, và không có UI/XAML test.
- DPAPI được kiểm gián tiếp qua round-trip session, không lộ token/email plaintext.

### 9.3 Trạng thái kiểm chứng

Theo báo cáo V1.3.1:

```text
Build succeeded. 0 Warning(s) 0 Error(s)
Passed! Failed: 0, Passed: 349, Skipped: 0, Total: 349
```

Tài liệu này không chạy lại các lệnh trên. Nếu cần xác nhận hiện trạng tại thời điểm đọc, hãy chạy lại và đối chiếu.

---

## 10. Độ chín, rủi ro và lệch tài liệu

### 10.1 Ma trận độ chín

| Khu vực | Mức | Nhận xét |
|---|---|---|
| Dự án + lịch cục bộ | Sử dụng được | CRUD, lưu bền, test tốt; thiếu task/progress, phân trang |
| Đăng nhập + đồng bộ | Sử dụng được, chưa production | Chạy thật; thiếu recovery, MFA, quản lý phiên |
| Bạn bè + chat 1-1 | Sử dụng được | Chạy thật; chưa realtime, chưa offline cache, chưa kiểm chứng E2E đầy đủ |
| Presence | Thử nghiệm | Chỉ báo online; hub công khai, RAM-only |
| Tasks/Documents/Files/Assistant | Giao diện | Chưa có store/dịch vụ |
| Team/cộng tác nhóm | Chưa có | Không có model/quyền/dự án chia sẻ |
| GloryKey | Chưa có | Không có mã nguồn |
| Phát hành | Dev build | Unpackaged; chưa MSIX/Store/CI |

### 10.2 Rủi ro hàng đầu

1. **Không có git/version control** trong workspace; mất dữ liệu hoặc không rollback được.
2. **`service_role` từng lộ**; nếu chưa rotate là rủi ro cao.
3. **Hub công khai, không auth, RAM-only**; không dùng cho production hoặc dữ liệu nhạy cảm.
4. **Dữ liệu cục bộ không mã hóa**; bất kỳ tiến trình cùng user đọc được.
5. **Phụ thuộc Supabase**; schema và chính sách auth nằm ngoài repo, thay đổi có thể làm hỏng app.
6. **Polling chat** không scale; 4 giây/tài khoản và tải lại danh sách hội thoại.
7. **Chưa có UI automation**; hồi quy giao diện phải kiểm tra tay.
8. **Tài liệu lệch mã**; dễ đọc sai trạng thái tính năng.
9. **`runFullTrust`** trong manifest chặn phát hành Microsoft Store.
10. **Không có backup/export** cho người dùng cuối.

### 10.3 Lệch tài liệu đã phát hiện

| Tài liệu | Nội dung cũ | Hiện trạng |
|---|---|---|
| `docs/ACCEPTANCE-REPORT.md` mục A.3 | “Backend, đăng nhập, đồng bộ, cộng tác thời gian thực, presence chưa triển khai” | Đã có Supabase auth/sync, friends/chat, presence hub; câu này chỉ còn đúng cho giai đoạn V1.0 |
| `docs/ACCEPTANCE-REPORT.md` mục G.2 | Sidebar 12 mục gồm Schedule và Teams | Mã hiện tại 11 mục, không có Schedule; Teams đã thay bằng Friends |
| `docs/SUPABASE-SETUP.md` | “Tệp tạo bốn bảng” | `schema.sql` tạo 7 bảng + bucket + 8 RPC |
| `docs/SUPABASE-SETUP.md` | “Các trang mẫu Messages, Files… chưa có dữ liệu thật” | Messages/Friends đã có dữ liệu Supabase thật; Files vẫn chưa |
| `Strings/en-US`, `Strings/vi-VN` | Ghi chú Workspace nói Friends/Messages chưa có nguồn dữ liệu | Đã lỗi thời |
| `docs/ONLINE-COLLABORATION-DESIGN.md` | SignalR, Ed25519, team, thread dự án | Chỉ là đề xuất, chưa code; presence hiện hành dùng hub FastAPI |
| `docs/ACCEPTANCE-REPORT.md` các mục V1.0/V1.1 | Số test 181/191 | Số hiện hành theo V1.3.1 là 349 |

---

## 11. Roadmap đề xuất

### P0 — An toàn và ổn định (trước khi thêm tính năng)

1. Rotate `service_role`; kiểm tra không còn trong source/chat/log.
2. Tạo git repo hoặc cơ chế backup tự động cho workspace.
3. Sửa các lệch tài liệu ở mục 10.3.
4. Xác nhận sidebar cố ý bỏ Schedule hay là lỗi.
5. Kiểm chứng E2E luồng bạn bè giữa hai tài khoản thật.
6. Chốt giao thức GloryKey và mô hình mối đe dọa (G0).

### P1 — Hoàn thiện sản phẩm cốt lõi

1. Tasks: model/repository/service/VM, CRUD, gắn project; suy ra tiến độ.
2. Realtime chat: chọn Supabase Realtime hoặc WebSocket; bỏ polling.
3. Read receipt/unread badge; đánh dấu đã đọc.
4. Cache hội thoại + outbox offline.
5. Hiển thị presence trong app (bạn bè online, last seen).
6. Lưu thông báo qua restart; toast Windows.
7. Phân trang/sort Projects.

### P2 — Cộng tác và mở rộng

1. Team, thành viên, vai trò, lời mời; dự án dùng chung + RLS theo team.
2. Chat nhóm.
3. GloryKey G1 (khóa cục bộ) → G2 (yếu tố thứ hai) → G3 (passwordless).
4. Documents/Files thật; tìm kiếm toàn cục.
5. Lịch: lặp lại, nhiều ngày, nhắc hẹn, đồng bộ Google/Outlook.
6. AI Assistant có provider thật và chính sách dữ liệu.

### P3 — Vận hành và phát hành

1. MSIX/Store (xử lý `runFullTrust`), ký số, cập nhật.
2. CI/CD build/test/publish.
3. UI automation test.
4. `schemaVersion` và migration.
5. Hub có DB/auth/rate limit nếu muốn dùng ngoài nội bộ.
6. Quyết định E2EE; nếu có, thiết kế lại tìm kiếm và key management.
7. Observability, crash report, backup/export.

---

## 12. Phụ lục

### 12.1 Bản đồ file quan trọng

| File | Vai trò |
|---|---|
| `GlorySpaceMain/MainWindow.xaml(.cs)` | Shell, sidebar, header search, notification, profile |
| `GlorySpaceMain/Views/MessagesPage.xaml(.cs)` | Chat UI, polling, dán/kéo-thả |
| `GlorySpaceMain/Views/FriendsPage.xaml(.cs)` | Bạn bè, lời mời |
| `GlorySpaceMain/Views/SchedulePage.xaml(.cs)` | Lịch Day/Week/Month |
| `GlorySpaceMain/Views/TasksPage.xaml` | Placeholder task |
| `GlorySpaceMain/Services/SupabaseAuthService.cs` | Đăng ký/đăng nhập/refresh/logout |
| `GlorySpaceMain/Services/SupabaseSyncService.cs` | Đồng bộ projects/schedule |
| `GlorySpaceMain/Services/MessageService.cs` | Chat + Storage + idempotency |
| `GlorySpaceMain/Services/FriendService.cs` | Bạn bè + RPC |
| `GlorySpaceMain/Services/PresenceService.cs` | WebSocket hello/ping |
| `GlorySpaceMain/Services/AttachmentIntake.cs` | Luật nhận tệp + DIB→PNG |
| `GlorySpaceMain/Services/DpapiProtector.cs` | Mã hóa session |
| `supabase/schema.sql` | 7 bảng + RLS + trigger + RPC + Storage |
| `GlorySpaceHub/GloryServer-main/main.py` | Hub FastAPI + WS + dashboard |
| `docs/ACCEPTANCE-REPORT.md` | Báo cáo nghiệm thu theo phiên bản |
| `docs/SUPABASE-SETUP.md` | Hướng dẫn cấu hình Supabase |
| `docs/ONLINE-COLLABORATION-DESIGN.md` | Đề xuất cũ về SignalR/team/chat |

### 12.2 Thuật ngữ

| Thuật ngữ | Nghĩa trong dự án |
|---|---|
| Project | Dự án cá nhân, có trạng thái và loại; không có tiến độ |
| Schedule event | Sự kiện lịch, gắn project tùy chọn |
| Presence | Trạng thái thiết bị đang online trên hub |
| Sync baseline | Bản ghi cuối cùng đã đồng bộ, dùng cho merge ba chiều |
| Tombstone | Bản ghi đã xóa mềm, dùng để lan truyền xóa |
| RLS | Row Level Security của Supabase |
| DPAPI | Data Protection API của Windows, dùng mã hóa session |
| GloryKey | Khóa đăng nhập phần cứng; **chưa có trong dự án** |

### 12.3 Nguyên tắc khi tiếp tục phát triển

1. Không hiển thị số liệu/presence khi chưa có nguồn thật.
2. Model thuần dữ liệu, không chứa kiểu UI.
3. Mọi ghi đi qua interface/service, không gọi file/HTTP trực tiếp từ View.
4. Local-first: mất mạng không được làm mất khả năng đọc dự án/lịch.
5. Mọi chuỗi UI phải có key ở cả `vi-VN` và `en-US`.
6. Thay đổi giao diện phải kiểm chứng trên app thật, không chỉ build xanh.
7. Việc chưa làm phải ghi rõ là chưa làm; không giả lập thành công.
8. GloryKey chỉ được coi là “đã có” khi có code, test và bằng chứng chạy với thiết bị thật.
