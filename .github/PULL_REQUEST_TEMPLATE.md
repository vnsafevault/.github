> ⚠️ **Kiểm tra base branch**: PR phải merge vào **`stage`** (không phải `main`), trừ khi đây là hotfix hoặc release.

## Mô tả thay đổi
<!-- Mô tả ngắn gọn thay đổi trong PR này -->


## Loại thay đổi
<!-- Đánh dấu [x] vào ô phù hợp -->

- [ ] 🐛 Bug fix (sửa lỗi, không thay đổi tính năng)
- [ ] ✨ Feature (thêm tính năng mới)
- [ ] 🔒 Security (liên quan đến bảo mật)
- [ ] ♻️ Refactor (thay đổi code nhưng không đổi behavior)
- [ ] 📝 Docs (thay đổi tài liệu)
- [ ] ⚡ Performance (cải thiện hiệu năng)
- [ ] 🧪 Test (thêm hoặc sửa test)
- [ ] 🚑 Hotfix (sửa bug khẩn cấp trên production → base: `main`)

## Issue liên quan
<!-- Ví dụ: Closes #123 -->

Closes #

## Checklist
<!-- Đánh dấu [x] vào các mục đã hoàn thành -->

- [ ] Base branch đúng (`stage` cho feature/fix, `main` cho hotfix/release)
- [ ] Code chạy được, không có lỗi compile
- [ ] Đã test thủ công trên local
- [ ] Commit message theo chuẩn Conventional Commits
- [ ] Không commit file thừa (binary, log, .env)
- [ ] Đã rebase với branch mới nhất
- [ ] Không ảnh hưởng đến tính năng bảo mật hiện tại

## Screenshots (nếu có thay đổi UI)
<!-- Dán ảnh chụp màn hình -->

## Ghi chú cho Reviewer
<!-- Những điểm cần lưu ý khi review -->

