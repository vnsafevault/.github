---
description: Quy trình phát triển tính năng mới - tự động tạo branch, commit, push, và PR theo chuẩn nhóm VNSafeVault
---

# Workflow: Phát triển tính năng mới

Khi người dùng yêu cầu phát triển, sửa lỗi, hoặc thay đổi code, **BẮT BUỘC** tuân theo quy trình này.

## Mô hình Branch

```
main   ──────●──────────────●──────── (production, chỉ admin merge)
              ↑              ↑
stage  ──●────●────●────●────●──────── (testing, ai cũng merge được)
          ↑        ↑
feature/ ─●────●   ●────●             (branch phát triển)
fix/      ─────●                       (branch sửa bug)
```

- **`main`**: Production, ổn định, **chỉ admin merge từ `stage`**
- **`stage`**: Môi trường test, **ai cũng có thể merge vào**
- **Feature/fix branches**: Branch tạm để phát triển, merge vào `stage`

## Quy tắc chung

- **KHÔNG BAO GIỜ** push trực tiếp vào `main` hoặc `stage`.
- **LUÔN** làm việc trên branch riêng.
- **LUÔN** tạo PR với mô tả rõ ràng.
- PR mặc định merge vào **`stage`** (không phải `main`).
- Chỉ **admin** mới được tạo PR từ `stage` → `main`.
- Commit message theo chuẩn **Conventional Commits**.

---

## Các bước thực hiện

### Bước 1: Xác định loại thay đổi và đặt tên branch

Dựa vào nội dung thay đổi, chọn prefix phù hợp:

| Loại              | Prefix        | Ví dụ                          |
|--------------------|---------------|--------------------------------|
| Tính năng mới      | `feature/`    | `feature/aes-encryption`       |
| Sửa bug            | `fix/`        | `fix/crash-on-decrypt`         |
| Cải thiện hiệu năng| `perf/`       | `perf/optimize-file-read`      |
| Refactor           | `refactor/`   | `refactor/crypto-module`       |
| Tài liệu           | `docs/`       | `docs/api-guide`               |
| Hotfix khẩn cấp    | `hotfix/`     | `hotfix/security-patch`        |
| Bảo mật            | `security/`   | `security/fix-xss-vuln`        |

Tên branch: chữ thường, dùng dấu gạch ngang `-`, không dấu tiếng Việt, mô tả ngắn gọn.

### Bước 2: Cập nhật `stage` và tạo branch mới

**QUAN TRỌNG**: Tạo branch từ `stage`, KHÔNG phải từ `main`.

```bash
git checkout stage
git pull origin stage
git checkout -b <branch-name>
```

// turbo-all

### Bước 3: Thực hiện thay đổi code

Viết code theo yêu cầu của người dùng. Đảm bảo:
- Code chạy được, không có lỗi compile
- Không commit file binary, log, .env, hoặc file không cần thiết
- Kiểm tra `.gitignore` trước khi commit
- Chạy `git status` và `git diff` để verify thay đổi

### Bước 4: Commit với message chuẩn

Sử dụng Conventional Commits format: `<type>: <mô tả ngắn gọn>`

Các type phổ biến:
- `feat`: Tính năng mới
- `fix`: Sửa bug
- `docs`: Thay đổi tài liệu
- `refactor`: Đổi cấu trúc code
- `perf`: Cải thiện hiệu năng
- `security`: Liên quan bảo mật
- `chore`: Build, config, dependencies
- `test`: Thêm/sửa test

```bash
git add .
git commit -m "<type>: <mô tả>"
```

Nếu có nhiều thay đổi logic khác nhau, tách thành nhiều commit riêng biệt.

### Bước 5: Push branch lên GitHub

```bash
git push origin <branch-name>
```

### Bước 6: Tạo Pull Request vào `stage`

Sử dụng GitHub CLI để tạo PR. **Base branch là `stage`**, không phải `main`.

```bash
gh pr create \
  --title "<type>: <mô tả ngắn>" \
  --body "## Mô tả thay đổi
<mô tả chi tiết>

## Loại thay đổi
- [x] <loại phù hợp>

## Checklist
- [x] Base branch đúng (stage)
- [x] Code chạy được, không có lỗi compile
- [x] Đã test thủ công trên local
- [x] Commit message theo chuẩn Conventional Commits
- [x] Không commit file thừa (binary, log, .env)
- [x] Không ảnh hưởng đến tính năng bảo mật hiện tại" \
  --base stage
```

### Bước 7: Thông báo cho người dùng

Sau khi tạo PR, thông báo cho người dùng:
- Link đến PR
- Tóm tắt các thay đổi đã thực hiện
- PR target vào **`stage`** — ai cũng có thể merge
- Sau khi test OK trên `stage`, admin sẽ tạo PR riêng để merge `stage` → `main`

### Bước 8: Xử lý feedback (nếu có)

Nếu reviewer yêu cầu thay đổi:
1. Sửa code trên cùng branch
2. Commit thêm với message mô tả sửa đổi
3. Push lại: `git push origin <branch-name>`
4. PR sẽ tự cập nhật

### Bước 9: Sau khi PR được merge vào `stage`

```bash
git checkout stage
git pull origin stage
git branch -d <branch-name>
```

### Bước 10: Merge `stage` → `main` (CHỈ ADMIN)

Khi người dùng yêu cầu release hoặc deploy lên production:

```bash
# Tạo PR từ stage vào main
gh pr create \
  --title "release: merge stage vào main" \
  --body "## Release
Merge các thay đổi đã test trên stage vào main (production).

## Các thay đổi bao gồm
<liệt kê các tính năng/fix đã test>" \
  --base main \
  --head stage
```

**KHÔNG tự merge PR vào main.** Cần admin approve.

---

## Quy trình Hotfix (khẩn cấp)

Khi có bug nghiêm trọng trên **production** (`main`) cần sửa NGAY, sử dụng quy trình đặc biệt — **bypass `stage`**:

```
main   ──●─────────●──── (bug ở đây)
           \       ↑
hotfix/xxx ─●──●───  (sửa trực tiếp)
                    ↓
stage  ────────────●──── (sync hotfix sau)
```

### Các bước hotfix

```bash
# 1. Tạo branch từ MAIN (không phải stage!)
git checkout main
git pull origin main
git checkout -b hotfix/<mô-tả-bug>

# 2. Sửa bug, commit
git add .
git commit -m "hotfix: <mô tả>"

# 3. Push
git push origin hotfix/<mô-tả-bug>

# 4. Tạo PR vào MAIN (cần admin approve)
gh pr create \
  --title "hotfix: <mô tả>" \
  --body "⚠️ HOTFIX — sửa bug nghiêm trọng trên production.

## Mô tả
<mô tả bug và cách sửa>

## Checklist
- [x] Base branch đúng (main)
- [x] Bug đã được sửa và test" \
  --base main
```

### Sau khi hotfix được merge vào `main`

**QUAN TRỌNG**: Phải sync hotfix vào `stage` để tránh mất fix:

```bash
# Sync main → stage
git checkout stage
git pull origin stage
git merge origin/main
# Resolve conflict nếu có
git push origin stage
```

Nếu không sync, `stage` sẽ thiếu hotfix và bug có thể tái xuất khi release tiếp.

---

## Cherry-pick (chọn commit cụ thể)

Trong một số trường hợp, bạn cần lấy **một commit cụ thể** từ branch khác mà không merge toàn bộ:

```bash
# Lấy commit hash cần cherry-pick
git log --oneline stage -10

# Cherry-pick vào branch hiện tại
git cherry-pick <commit-hash>

# Nếu có conflict, resolve rồi:
git cherry-pick --continue
```

**Khi nào dùng:**
- Cần lấy 1 fix từ `stage` vào `main` mà không muốn merge hết
- Cần backport 1 feature từ branch này sang branch khác

---

## Ví dụ hoàn chỉnh

Giả sử người dùng yêu cầu: "Thêm tính năng mã hóa ChaCha20"

```bash
# 1. Cập nhật stage
git checkout stage
git pull origin stage

# 2. Tạo branch
git checkout -b feature/chacha20-encryption

# 3. [Code thay đổi...]

# 4. Commit
git add .
git commit -m "feat: thêm mã hóa ChaCha20 cho vault"

# 5. Push
git push origin feature/chacha20-encryption

# 6. Tạo PR vào STAGE (không phải main!)
gh pr create \
  --title "feat: thêm mã hóa ChaCha20" \
  --body "..." \
  --base stage

# 7. Thông báo → team merge vào stage → test
# 8. Sau khi test OK → admin tạo PR stage → main
```

---

## Branch Protection Rules

| Branch | Ai merge được | Require PR | Require Approval | Force Push |
|--------|--------------|------------|------------------|------------|
| `main` | Chỉ admin    | ✅ Bắt buộc | ✅ 1 approval     | ❌ Cấm     |
| `stage`| Tất cả       | ✅ Bắt buộc | ❌ Không cần      | ❌ Cấm     |

## Lưu ý quan trọng

- **Tạo branch từ `stage`**, không phải từ `main` (trừ hotfix)
- **PR mặc định vào `stage`**, không phải `main`
- **Không force push** vào `main` hoặc `stage`
- **Sau hotfix**: LUÔN sync `stage` với `main` (`git merge origin/main`)
- **Nếu có conflict**: Rebase branch với `stage` mới nhất
  ```bash
  git checkout stage
  git pull origin stage
  git checkout <branch-name>
  git rebase stage
  git push origin <branch-name> --force-with-lease
  ```
- **Repo**: https://github.com/vnsafevault/golang-app
