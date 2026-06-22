# Hướng Dẫn Các Màn Hình (Screen Guide)

> Tài liệu này mô tả toàn bộ các màn hình trong ứng dụng, luồng điều hướng, và các nút bấm dẫn đến đâu.  
> Mục đích: giúp người đọc mới nhanh chóng nắm bắt toàn bộ UI mà không cần chạy app.

---

## Mục Lục

1. [Tổng Quan Số Màn Hình](#1-tổng-quan-số-màn-hình)
2. [Sơ Đồ Điều Hướng](#2-sơ-đồ-điều-hướng)
3. [Phân Quyền Theo Role](#3-phân-quyền-theo-role)
4. [Chi Tiết Từng Màn Hình](#4-chi-tiết-từng-màn-hình)
   - [Home](#41-home--)
   - [Login](#42-login----login)
   - [Register](#43-register----register)
   - [Game Selection](#44-game-selection----game-selection)
   - [Server Selection](#45-server-selection----server-selection)
   - [Analyze](#46-analyze----analyze)
   - [History](#47-history----history)
   - [Dashboard](#48-dashboard----dashboard)
   - [Auto](#49-auto----auto)
   - [Players](#410-players----players)
   - [Profile](#411-profile----profile)
   - [Activity Heatmap](#412-activity-heatmap----activity-heatmap)
   - [Admin Layout](#413-admin-layout----admin)
   - [Admin Users](#414-admin-users----adminusers)
   - [Admin Section](#415-admin-section-placeholder)
5. [Shared Components](#5-shared-components)

---

## 1. Tổng Quan Số Màn Hình

Ứng dụng có **15 màn hình / route** chính:

| # | Tên Màn Hình | URL | Ai xem được |
|---|---|---|---|
| 1 | Home (Landing Page) | `/` | Tất cả |
| 2 | Login | `/login` | Guest |
| 3 | Register | `/register` | Guest |
| 4 | Game Selection | `/game-selection` | Đã đăng nhập |
| 5 | Server Selection | `/server-selection?game={id}` | Đã đăng nhập |
| 6 | Analyze | `/analyze?game=...&server=...` | Đã đăng nhập |
| 7 | History | `/history` | Đã đăng nhập (non-admin) |
| 8 | Dashboard | `/dashboard` | Đã đăng nhập |
| 9 | Auto | `/auto` | Đã đăng nhập |
| 10 | Players | `/players` | Đã đăng nhập |
| 11 | Profile | `/profile` | Đã đăng nhập |
| 12 | Activity Heatmap | `/activity-heatmap` | **Admin only** |
| 13 | Admin Panel (Layout) | `/admin` | **Admin only** |
| 14 | Admin Users | `/admin/users` | **Admin only** |
| 15 | Admin Section (placeholder) | `/admin/ui`, `/admin/charts`, ... | **Admin only** |

---

## 2. Sơ Đồ Điều Hướng

```
┌─────────────────────────────────────────────────────────────────┐
│                          HOME (/)                               │
│  [Upload Screenshot] ──(guest)──→ /login                        │
│  [Upload Screenshot] ──(logged)─→ /game-selection               │
│  [Watch Demo]        ──→ (không làm gì)                         │
│  [Start Free Analysis] ──→ giống Upload Screenshot              │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼ Navbar (luôn hiển thị)
    ┌──────────┬──────────┬──────────┬─────────────┬──────────────┐
    │ /players │  /auto   │ /history │  /profile   │  /admin      │
    │          │          │(non-admin│             │  (admin only)│
    └──────────┴──────────┴──────────┴─────────────┴──────────────┘

LUỒNG PHÂN TÍCH SCREENSHOT:
/game-selection
    │  [Chọn game card]
    ▼
/server-selection?game={id}
    │  [Chọn server] → [Continue]
    ▼
/analyze?game=...&server=...
    │  [Upload ảnh] → [Analyze Now]
    ▼
  Kết quả hiển thị inline (bảng xếp hạng)
    │  [History button ở header]
    ▼
/history

LUỒNG ADMIN:
/admin  (sidebar layout)
  ├── /admin/users     → quản lý user (CRUD)
  ├── /admin/history   → xem + xóa lịch sử phân tích
  └── /admin/dashboard → biểu đồ điểm theo player
```

---

## 3. Phân Quyền Theo Role

| Tính năng | Guest | User | Admin |
|---|:---:|:---:|:---:|
| Xem trang Home | ✅ | ✅ | ✅ |
| Đăng nhập / Đăng ký | ✅ | - | - |
| Upload & phân tích ảnh | - | ✅ | ✅ |
| Xem History | - | ✅ | ✅ |
| Xóa History | - | - | ✅ |
| Xem Players | - | ✅ | ✅ |
| Xem Auto | - | ✅ | ✅ |
| Xem Profile | - | ✅ | ✅ |
| Activity Heatmap | - | - | ✅ |
| Admin Panel (Users CRUD) | - | - | ✅ |

---

## 4. Chi Tiết Từng Màn Hình

---

### 4.1 Home — `/`

**Mô tả:** Trang landing page giới thiệu ứng dụng. Gồm các section: Hero, Features, HowItWorks, CTA, Footer.

**Các nút / hành động:**

| Nút / Link | Điều kiện | Dẫn đến |
|---|---|---|
| Logo (Navbar) | - | `/` |
| **Player** (Navbar) | - | `/players` |
| **Auto** (Navbar) | - | `/auto` |
| **Heatmap** (Navbar) | Admin only | `/activity-heatmap` |
| **History** (Navbar) | Logged-in, non-admin | `/history` |
| **Admin Panel** (Navbar) | Admin only | `/admin` |
| **[username]** (Navbar) | Logged-in | `/profile` |
| **Logout** (Navbar) | Logged-in | Xóa token → ở lại `/` |
| **Login** (Navbar) | Guest | `/login` |
| **Upload Screenshot** (Hero) | Guest | `/login` |
| **Upload Screenshot** (Hero) | Logged-in | `/game-selection` |
| **Watch Demo** | - | Không làm gì (UI only) |
| **Start Free Analysis** (CTA) | Guest | `/login` |
| **Start Free Analysis** (CTA) | Logged-in | `/game-selection` |

> **Lưu ý:** Section `AnalysisResult` ở Home là demo tĩnh, nút "View Full Report" không điều hướng đến đâu.

---

### 4.2 Login — `/login`

**Mô tả:** Form đăng nhập. Nền animation fall-beam. Có logo và liên kết quay về.

**Form fields:** Email, Password, Remember Me (checkbox)

**Các nút / hành động:**

| Nút / Link | Dẫn đến / Hành động |
|---|---|
| **Sign In** (submit) | POST `/auth/login` → lưu token → `/` |
| **Continue with Google** | Không làm gì (UI only) |
| **Sign up** | `/register` |
| **Back to Home** | `/` |
| **Forgot password?** | Không làm gì (UI only) |

---

### 4.3 Register — `/register`

**Mô tả:** Form đăng ký tài khoản. Cùng style với Login.

**Form fields:** Username, Email, Password, Confirm Password

**Các nút / hành động:**

| Nút / Link | Dẫn đến / Hành động |
|---|---|
| **Create Account** (submit) | POST `/auth/register` → hiện thông báo thành công → chuyển `/login` sau 800ms |
| **Sign in** | `/login` |
| **Back to Home** | `/` |

---

### 4.4 Game Selection — `/game-selection`

**Mô tả:** Bước 1 của luồng phân tích. Hiển thị lưới các game card tải từ API. Dùng `UserPageShell`.

**Các nút / hành động:**

| Nút / Link | Dẫn đến |
|---|---|
| **Back** (header) | `/` |
| **[Game Card]** (mỗi game) | `/server-selection?game={gameId}` |

---

### 4.5 Server Selection — `/server-selection?game={gameId}`

**Mô tả:** Bước 2 của luồng phân tích. Chọn server sau khi đã chọn game. Sidebar hiện tên game đã chọn.

**Các nút / hành động:**

| Nút / Link | Dẫn đến / Hành động |
|---|---|
| **Back** (header) | `/game-selection` |
| **Server dropdown** | Chọn server từ danh sách |
| **Continue** | `/analyze?game={gameId}&server={serverId}&serverName={name}` |

---

### 4.6 Analyze — `/analyze?game=...&server=...`

**Mô tả:** Bước 3 — màn hình chính để upload ảnh và xem kết quả phân tích AI. Giao diện fullscreen chia 2 cột: trái là vùng upload, phải là preview + kết quả.

**Các nút / hành động:**

| Nút / Link | Dẫn đến / Hành động |
|---|---|
| **Back** (header) | `/game-selection` |
| **History** (header) | `/history` |
| **Vùng upload** (click hoặc kéo-thả) | Mở file picker / nhận file ảnh |
| **Analyze Now** (sau khi chọn ảnh) | POST ảnh → `/ai/analyze` → hiện bảng kết quả inline |
| **Clear & Upload New** | Xóa ảnh và kết quả, reset về trạng thái ban đầu |

**Sau khi phân tích, kết quả hiện inline gồm:**
- Bảng xếp hạng (Rank, Player Name, Guild, Score)
- Confidence %, AI model version, thời gian xử lý

---

### 4.7 History — `/history`

**Mô tả:** Danh sách các lần phân tích đã thực hiện. Mỗi record có thể mở rộng để xem chi tiết bảng xếp hạng. Dùng chung cho cả user thường (`/history`) và admin (`/admin/history`).

**Header:**

| Nút / Link | Điều kiện | Dẫn đến |
|---|---|---|
| **Back** | Non-admin | `navigate(-1)` (quay lại trang trước) |
| **Dashboard** | - | `/dashboard` |
| **New Analysis** | - | `/game-selection` |

**Bộ lọc (filter controls):**
- Sort By: analysisId / processedTime / gameName / serverName
- Order: Ascending / Descending
- Start Date, End Date (date picker)
- Game Name (text input)

**Mỗi record trong danh sách:**

| Hành động | Điều kiện | Kết quả |
|---|---|---|
| Click vào row | - | Mở rộng / thu gọn chi tiết bảng xếp hạng |
| **View image** link | Có imageUrl | Mở ảnh trong tab mới |
| **Delete** button | Admin only | Mở confirm dialog → xác nhận → DELETE `/ai/{id}` |

**Phân trang:** Prev / chọn số trang / Next

---

### 4.8 Dashboard — `/dashboard`

**Mô tả:** Trang phân tích điểm số theo player. Có biểu đồ đường (area chart) thể hiện điểm qua thời gian và bảng lịch sử chi tiết. Có thể truy cập trực tiếp qua `/dashboard` hoặc qua sidebar admin `/admin/dashboard`.

**Các nút / hành động:**

| Nút / Link | Hành động |
|---|---|
| **Player search input** | Lọc danh sách player theo tên |
| **Player dropdown** | Chọn player → cập nhật biểu đồ và bảng |
| **Area chart** | Hover → tooltip hiện điểm + rank tại từng lần phân tích |

> Không có nút điều hướng ra ngoài trong component này. Truy cập qua sidebar hoặc link từ History.

---

### 4.9 Auto — `/auto`

**Mô tả:** Xem ảnh đã được upload tự động lên cloud và kích hoạt phân tích tự động. Dùng `UserPageShell`.

**Các nút / hành động:**

| Nút / Link | Dẫn đến / Hành động |
|---|---|
| **Back** | `/` |
| **Analyze Latest** | POST `/ai/analyze/automatic` → phân tích ảnh cloud mới nhất |

> Grid ảnh hiện ra là read-only, không click được từng ảnh.

---

### 4.10 Players — `/players`

**Mô tả:** Bảng tra cứu player. Hỗ trợ tìm kiếm theo tên hoặc server ID. Dùng `UserPageShell`.

**Các nút / hành động:**

| Nút / Link | Hành động |
|---|---|
| **Back** | `/` |
| **Search input** (tên player) | Tự động tìm sau 500ms debounce hoặc nhấn Enter |
| **Server ID input + Search button** | Tìm player theo server ID |
| **Prev / Next** | Phân trang kết quả |
| **Page selector dropdown** | Nhảy đến trang cụ thể |

> Bảng hiện ID, Player Name, Guild, Score, Rank, Server — chỉ đọc, không click được từng dòng.

---

### 4.11 Profile — `/profile`

**Mô tả:** Trang chỉnh sửa thông tin tài khoản. Yêu cầu đăng nhập (redirect sang `/login` nếu chưa có token). Dùng `UserPageShell`.

**Các nút / hành động:**

| Nút / Link | Hành động |
|---|---|
| **Back** | `navigate(-1)` (quay lại trang trước) |
| **Refresh** | Tải lại thông tin profile từ API |
| **Username input** | Chỉnh sửa tên hiển thị |
| **Email input** | Chỉnh sửa email |
| **Save Changes** (submit) | PUT `/Users/profile` → lưu thay đổi |
| **Reset** | Hoàn tác về giá trị ban đầu khi load |

---

### 4.12 Activity Heatmap — `/activity-heatmap`

**Mô tả:** Màn hình dành riêng cho Admin. Hiển thị heatmap 7×6 (ngày × khung giờ) và biểu đồ cột theo tháng thể hiện mức độ hoạt động của player.

**Màu sắc heatmap:**
- 🔵 Xanh dương = không có / ít hoạt động
- 🟢 Xanh lá (teal) = điểm tăng
- 🔴 Đỏ = điểm giảm

**Các nút / hành động:**

| Nút / Link | Hành động |
|---|---|
| **Back** | `navigate(-1)` |
| **Player selector dropdown** | Lọc heatmap theo player ("All Players" hoặc 1 player cụ thể) |
| **Hover ô heatmap** | Tooltip hiện: ngày, khung giờ, giá trị, số lượng entry, xu hướng |

---

### 4.13 Admin Layout — `/admin`

**Mô tả:** Khung bố cục cho toàn bộ khu vực admin. Gồm sidebar trái + vùng content phải (Outlet). Yêu cầu role admin — non-admin bị redirect về `/login`.

**Sidebar navigation:**

| Link | Dẫn đến |
|---|---|
| Logo / "Admin Panel" | `/` (trang chủ) |
| **Users** | `/admin/users` |
| **History** | `/admin/history` |
| **Dashboard** | `/admin/dashboard` |

---

### 4.14 Admin Users — `/admin/users`

**Mô tả:** Quản lý tài khoản người dùng. CRUD đầy đủ. Hiển thị bên trong AdminLayout.

**Các nút / hành động:**

| Nút / Link | Hành động |
|---|---|
| **Create User** (header) | Mở modal tạo user mới |
| ↳ Form: Username, Email, Password, Role | Điền thông tin |
| ↳ **Create User** (modal confirm) | POST `/Users` → đóng modal → reload danh sách |
| ↳ **Cancel / X** | Đóng modal |
| **Refresh** | Tải lại danh sách user từ API |
| **Search input** | Lọc theo ID / username / email (debounce 400ms) |
| **Sort By dropdown** | Sắp xếp theo userid / username / email / role |
| **Order toggle** | Đổi giữa Ascending ↔ Descending |
| **Click column header** (ID, Username, Email, Role) | Sort theo cột đó |
| **Clear filters** | Xóa ô tìm kiếm |
| **Delete** (mỗi dòng) | Mở confirm dialog → xác nhận → DELETE `/Users/{id}` |
| **Prev / Next / Page selector** | Phân trang |

---

### 4.15 Admin Section (placeholder)

**URL:** `/admin/ui`, `/admin/charts`, v.v.

**Mô tả:** Màn hình placeholder. Hiển thị tiêu đề section và dòng chữ _"This section is ready. Add your features here."_ Chưa có chức năng.

---

## 5. Shared Components

### Navbar
Hiển thị ở tất cả trang light-theme (Home, các trang dùng `UserPageShell`).

```
[Logo] [Player] [Auto] [Heatmap*] [History**] [Admin Panel*] [username / Login] [Logout**]
                                  *admin only  **logged-in
```

### UserPageShell
Wrapper dùng cho các trang: GameSelection, ServerSelection, Players, Profile, Auto.  
Cung cấp: Navbar + nút Back + tiêu đề trang + sidebar tùy chọn + nền animation.

### ConfirmDialog
Dialog xác nhận dùng chung cho các thao tác xóa (Delete History, Delete User).

---

*Tài liệu này được tạo tự động từ source code. Cập nhật khi có thay đổi UI.*
