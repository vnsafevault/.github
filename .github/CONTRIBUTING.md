# 📘 Quy Trình Làm Việc Nhóm — VNSafeVault

> Tài liệu nội bộ dành cho tất cả repo trong organization VNSafeVault.

---

## Mô hình Branch

```
main   ──────●──────────────●──── (production, chỉ admin merge)
              ↑              ↑
stage  ──●────●────●────●────●──── (testing, ai cũng merge được)
          ↑        ↑
feature/ ─●────●   ●────●         (branch phát triển)
```

| Branch | Mục đích | Ai merge | Tạo từ |
|--------|---------|----------|--------|
| `main` | Production | Chỉ admin | — |
| `stage` | Testing | Tất cả | — |
| `feature/*` | Tính năng mới | → `stage` | `stage` |
| `fix/*` | Sửa bug | → `stage` | `stage` |
| `hotfix/*` | Bug khẩn cấp production | → `main` + sync `stage` | `main` |

---

## Quy trình nhanh

### Phát triển bình thường

```bash
# 1. Tạo branch từ stage
git checkout stage && git pull origin stage
git checkout -b feature/ten-tinh-nang

# 2. Code → Commit (Conventional Commits)
git add . && git commit -m "feat: mô tả"

# 3. Push → Tạo PR vào stage
git push origin feature/ten-tinh-nang
gh pr create --title "feat: mô tả" --base stage

# 4. Sau khi test OK → Admin merge stage → main
```

### Hotfix khẩn cấp

```bash
# 1. Tạo từ main
git checkout main && git pull origin main
git checkout -b hotfix/mo-ta

# 2. Sửa → PR vào main (cần admin approve)
git push origin hotfix/mo-ta
gh pr create --title "hotfix: mô tả" --base main

# 3. Sau khi merge → Sync hotfix vào stage
git checkout stage && git merge origin/main && git push origin stage
```

---

## Commit Message

Format: `<type>: <mô tả ngắn gọn>`

| Type | Khi nào dùng |
|------|-------------|
| `feat` | Tính năng mới |
| `fix` | Sửa bug |
| `docs` | Tài liệu |
| `refactor` | Đổi cấu trúc code |
| `perf` | Hiệu năng |
| `security` | Bảo mật |
| `chore` | Build, config |
| `test` | Test |

---

## Branch Protection

| Quy tắc | `main` | `stage` |
|---------|--------|---------|
| Require PR | ✅ | ✅ |
| Require approval | ✅ 1 approval | ❌ |
| Enforce admins | ✅ | ❌ |
| Force push | ❌ | ❌ |

---

## Quy tắc vàng

> 🏆 **KHÔNG push trực tiếp vào `main` hoặc `stage`**
>
> 🏆 **LUÔN tạo PR** — mặc định vào `stage`
>
> 🏆 **Commit message rõ ràng**, theo Conventional Commits
>
> 🏆 **Review code** trước khi approve

---

📋 Tài liệu chi tiết: xem `docs/CONTRIBUTING.md` trong từng repo.
