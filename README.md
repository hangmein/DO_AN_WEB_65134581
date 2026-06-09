# 📚 BIBLIOTHECA

### *Thư viện của tri thức và những điều kỳ diệu*

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**BIBLIOTHECA** là hệ thống quản lý thư viện trực tuyến giúp thư viện số hóa toàn bộ nghiệp vụ: quản lý kho sách, độc giả, mượn – trả – gia hạn, đặt trước, xử lý phạt và thống kê. Giao diện mang phong cách cổ điển (gothic) sang trọng, phân quyền rõ ràng giữa **Quản trị viên – Thủ thư – Độc giả**.

---

## 📸 Giao diện ứng dụng

### Khu vực công khai (Độc giả)

| Ảnh 1 | Ảnh 2 |
|-------|-------|
| Trang chủ (slideshow & tra cứu sách) | Trang chi tiết sách 

<img width="1897" height="942" alt="image" src="https://github.com/user-attachments/assets/c82f7350-807f-4349-93fe-5f1d728fe5ad" />
<img width="1897" height="944" alt="Screenshot 2026-06-09 220834" src="https://github.com/user-attachments/assets/5881f5ec-7e7a-4a91-b893-dec81acebcc0" />


### Màn hình đăng nhập & hồ sơ

<img width="1902" height="939" alt="image" src="https://github.com/user-attachments/assets/887804d1-0d4a-449f-8875-c3ecac7400c6" />
<img width="1910" height="944" alt="image" src="https://github.com/user-attachments/assets/58581231-2e91-4231-b328-b22d4359f840" />


### Khu vực quản trị

| Ảnh 1 | Ảnh 2 | Ảnh 3 |
|-------|-------|-------|
| Bảng điều khiển (Dashboard) | Quản lý sách | Quản lý độc giả |

<img width="1894" height="946" alt="Screenshot 2026-06-09 221324" src="https://github.com/user-attachments/assets/93650111-4037-43ae-9a73-e393633cf9a1" />
<img width="1910" height="943" alt="Screenshot 2026-06-09 221355" src="https://github.com/user-attachments/assets/9b176276-3023-4808-ab5d-144f44eff221" />
<img width="1910" height="943" alt="Screenshot 2026-06-09 221355" src="https://github.com/user-attachments/assets/8c4e2c85-5ce4-40d4-bc6b-1d285819410b" />


### Nghiệp vụ mượn – trả & báo cáo

| Ảnh 1 | Ảnh 2 |
|-------|-------|
| Lập phiếu mượn / trả sách | Xử lý phạt & sách mất |

<img width="1900" height="949" alt="Screenshot 2026-06-09 221406" src="https://github.com/user-attachments/assets/5f4ef969-08c7-4da2-aacb-ddabf9b86a85" />
<img width="1900" height="946" alt="Screenshot 2026-06-09 221420" src="https://github.com/user-attachments/assets/fbe35f8c-5a44-44bd-afa1-2919c2f0f6c6" />


---

## ✨ Tính năng nổi bật

### 🔐 Tài khoản & Bảo mật
- Đăng nhập với xác thực **JWT (JSON Web Token)**
- Mật khẩu được mã hóa bằng **bcrypt** trước khi lưu
- Phân quyền 3 vai trò: **Quản trị viên**, **Thủ thư**, **Độc giả**

### 📖 Quản lý Kho sách
| Chức năng | Mô tả |
|-----------|-------|
| ➕ Thêm / Sửa sách | Quản lý đầu sách kèm thể loại, tác giả, NXB, kệ, ngôn ngữ |
| 🗑️ Thanh lý (xóa mềm) | Chuyển trạng thái sang *Thanh lý*, giữ nguyên lịch sử mượn trả |
| 📜 Lịch sử mượn | Xem toàn bộ lượt mượn – trả của từng cuốn sách |
| 📊 Thống kê tồn kho | Tổng số đầu sách, số cuốn, đang cho mượn, sẵn sàng |

### 🧑‍🤝‍🧑 Quản lý Độc giả
- Đăng ký thẻ thành viên (có thể kèm tài khoản đăng nhập)
- Gia hạn thẻ, khóa / mở thẻ độc giả
- Xem chi tiết quá trình mượn, số lần quá hạn, tổng tiền phạt
- Xóa độc giả an toàn (chỉ khi không còn sách mượn và không nợ phạt)

### 🔄 Nghiệp vụ Mượn – Trả
- Lập phiếu mượn nhiều sách trong một lần, dùng **giao dịch (transaction)** đảm bảo nhất quán
- Tự động **trừ / cộng số lượng tồn** khi mượn và trả
- **Tự tính tiền phạt** theo số ngày trễ khi trả quá hạn
- Gia hạn phiếu mượn, đặt trước sách đã hết hàng
- **Báo mất sách**: lập phiếu đền bù và điều chỉnh kho

### 💰 Xử lý phạt & Cảnh báo
- Theo dõi các khoản phạt **đã / chưa thanh toán**, thu tiền phạt
- Nhắc **sách sắp đến hạn**, in **giấy báo quá hạn**
- Tổng hợp danh sách **độc giả vi phạm**

### 📈 Thống kê & Nhật ký
- Bảng điều khiển tổng quan số liệu sách, độc giả, lượt mượn
- Thống kê sách theo thể loại, tình hình mượn trả
- Nhật ký hoạt động nghiệp vụ của nhân viên
---

## 🛠️ Công nghệ sử dụng

### Backend
```
Node.js + Express.js
├── express          – Web framework, định tuyến REST API
├── mssql            – Driver kết nối Microsoft SQL Server (connection pool, transaction)
├── jsonwebtoken     – Phát hành & xác thực JWT
├── bcryptjs         – Mã hóa (hash) mật khẩu
├── cors             – Cho phép gọi API khác origin
└── dotenv           – Quản lý biến môi trường
```

### Frontend
```
HTML5 + CSS3 + JavaScript (thuần — không framework)
├── Fetch API        – Gọi REST API bất đồng bộ (AJAX)
├── localStorage     – Lưu token & phiên đăng nhập
└── Google Fonts     – Cinzel, Cormorant Garamond, Inter
```

### Database
```
Microsoft SQL Server – 19 bảng, ràng buộc khóa ngoại & CHECK, giao dịch ACID
```

---

## 📂 Cấu trúc Source Code

```
bibliotheca-app/
│
├── config/
│   └── db.js                     # Kết nối SQL Server (mssql connection pool)
│
├── middleware/
│   └── auth.js                   # xacThuc (JWT) + phanQuyen (phân quyền theo vai trò)
│
├── controllers/
│   ├── authController.js         # Đăng nhập, phát hành JWT
│   ├── bookController.js         # Quản lý sách, lịch sử mượn, thống kê
│   ├── readerController.js       # Quản lý độc giả, gia hạn, khóa thẻ, vi phạm
│   ├── staffController.js        # Quản lý nhân viên
│   ├── catalogController.js      # Thể loại, tác giả, NXB, kệ sách, ngôn ngữ
│   ├── borrowController.js       # Mượn, trả, gia hạn, quá hạn, đặt trước
│   ├── fineController.js         # Xử lý phạt, báo mất sách
│   └── historyController.js      # Nhật ký & thống kê theo nhân viên
│
├── routes/
│   └── index.js                  # Khai báo toàn bộ điểm cuối API
│
├── public/                       # Giao diện (HTML/CSS/JS thuần)
│   ├── index.html                # Trang chủ công khai
│   ├── book-detail.html          # Chi tiết sách (mượn / đặt trước)
│   ├── login.html                # Đăng nhập
│   ├── profile.html              # Hồ sơ độc giả
│   ├── css/                      # style.css, base.css, home.css
│   ├── js/
│   │   └── api.js                # Hàm gọi API, quản lý token, tiện ích chung
│   └── admin/                    # Khu vực quản trị
│       ├── _layout.js            # Bố cục dùng chung (sidebar + topbar)
│       ├── dashboard.html        # Bảng điều khiển
│       ├── books.html            # Quản lý sách
│       ├── readers.html          # Quản lý độc giả
│       ├── staff.html            # Quản lý nhân viên
│       ├── borrow.html           # Mượn – Trả sách
│       ├── duesoon.html          # Sắp đến hạn / Quá hạn
│       ├── fines.html            # Xử lý phạt & sách mất
│       ├── violators.html        # Độc giả vi phạm
│       ├── catalog.html          # Quản lý danh mục
│       ├── history.html          # Lịch sử hoạt động
│       └── stats.html            # Thống kê
│
├── .env                          # DB_SERVER, DB_PORT, DB_NAME, JWT_SECRET, PORT...
└── server.js                     # Khởi động máy chủ Express
```

---

## 🚀 Hướng dẫn Cài đặt & Chạy

### Yêu cầu hệ thống
- Node.js 18+
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

### Các bước thực hiện

**1. Clone repository**
```bash
git clone <repository-url>
cd bibliotheca-app
```

**2. Cài đặt thư viện**
```bash
npm install
```

**3. Tạo cơ sở dữ liệu**

Mở SSMS, chạy file script khởi tạo schema `bibliotheca_sqlserver.sql` để tạo database `bibliotheca` và 19 bảng.

**4. Cấu hình file `.env`**
```env
DB_SERVER=localhost
DB_PORT=1433
DB_NAME=bibliotheca
DB_USER=sa
DB_PASSWORD=your_password
JWT_SECRET=your_secret_key
PORT=3000
```

**5. Khởi động máy chủ**
```bash
npm run dev
```

**6. Truy cập ứng dụng**
```
http://localhost:3000
```

---

## 🔑 Luồng sử dụng chính

```
Đăng nhập (phân quyền theo vai trò)
        ↓
┌─────────────────┬─────────────────────────────┐
│   ĐỘC GIẢ       │      THỦ THƯ / QUẢN TRỊ       │
├─────────────────┼─────────────────────────────┤
│ Tra cứu sách    │ Quản lý sách & độc giả        │
│ Xem chi tiết    │ Lập phiếu mượn (trừ tồn kho)  │
│ Mượn / Đặt trước│ Trả sách (tự tính phạt nếu trễ)│
│ Xem hồ sơ       │ Báo mất · Xử lý phạt          │
│                 │ Thống kê · Nhắc hạn · Báo cáo  │
└─────────────────┴─────────────────────────────┘
```

---

## 👨‍💻 Tác giả

Dự án được phát triển bởi **Huỳnh Đức Nghĩa** — Sinh viên Khoa Công nghệ Thông tin, Trường Đại học Nha Trang (NTU).

---

*Made with 📖 · BIBLIOTHECA — Nơi tri thức được gìn giữ và lan tỏa.* hangmein
