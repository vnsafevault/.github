# 🏢 VNSafeVault — Organization Defaults

Repo này chứa **community health files mặc định** cho toàn bộ organization [VNSafeVault](https://github.com/vnsafevault).

## 📁 Cấu trúc

```
.github/
├── PULL_REQUEST_TEMPLATE.md    # Template PR mặc định cho mọi repo
├── ISSUE_TEMPLATE/
│   ├── bug_report.md           # Template báo cáo bug
│   ├── feature_request.md      # Template đề xuất tính năng
│   └── security_report.md      # Template báo cáo bảo mật
├── CONTRIBUTING.md             # Hướng dẫn đóng góp / quy trình làm việc
└── SECURITY.md                 # Chính sách bảo mật
workflow-templates/
├── develop.md                  # Workflow phát triển tính năng
└── gitignore-go.txt            # .gitignore mẫu cho Go project
```

## 🔄 Cách hoạt động

GitHub tự động áp dụng các file trong thư mục `.github/` của repo này cho **tất cả repo** trong organization `vnsafevault` nếu repo đó **chưa có** file tương ứng.

| File | Áp dụng cho |
|------|------------|
| `PULL_REQUEST_TEMPLATE.md` | Mọi PR mới trong org |
| `ISSUE_TEMPLATE/*` | Mọi Issue mới trong org |
| `CONTRIBUTING.md` | Hiển thị khi tạo Issue/PR |
| `SECURITY.md` | Tab Security trong mỗi repo |

## 📋 Sử dụng cho repo mới

Khi tạo repo mới trong org:

1. Các template PR/Issue đã có sẵn (tự động)
2. Copy `.agent/workflows/develop.md` vào repo mới nếu cần workflow tự động
3. Copy `workflow-templates/gitignore-go.txt` thành `.gitignore` nếu là Go project

## 📐 Quy trình làm việc

Xem chi tiết tại [CONTRIBUTING.md](.github/CONTRIBUTING.md).

**Tóm tắt:**
```
feature branch → stage (testing) → main (production)
```

- **`stage`**: Ai cũng merge được, dùng để test
- **`main`**: Chỉ admin merge, production-ready

## 🔗 Repos

| Repo | Mô tả |
|------|--------|
| [golang-app](https://github.com/vnsafevault/golang-app) | SecureUSB — Cross-platform encrypted USB vault |
