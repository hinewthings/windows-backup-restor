# windows-backup-restore — Skill backup/restore Windows cho AI Agent

> Reusable DSH/Claude skill: sao lưu & khôi phục source code, secret, database và coding context trước khi cài lại Windows, nâng cấp Docker Desktop, đổi ổ đĩa hoặc chuyển máy — **không hardcode phiên bản**, mọi thông số được kiểm tra từ chính project.

## 📦 Skill này là gì?

Đây là một **skill** (bộ hướng dẫn tái sử dụng) cho AI coding agent (DeepSeek Harness / DSH, Claude-style skills) đóng gói từ runbook thực tế của dự án BHD AFF PRO. Skill hướng dẫn agent thực hiện đầy đủ quy trình:

- ✅ **Preflight**: kiểm tra project thật (không đoán, không hardcode)
- ✅ **Backup**: git state, source, .env/secret, PostgreSQL dump, Redis snapshot, IDE extensions, AI handoff
- ✅ **Restore**: toolchain tương thích, khôi phục quyền ACL, restore DB, cài dependency, khởi động đúng chế độ dữ liệu
- ✅ **Nghiệm thu**: checklist kiểm tra sau restore + bảng lỗi thường gặp + lịch backup tối thiểu

Khác với một runbook thông thường (ghi cứng đường dẫn/phiên bản cho một máy), skill này **tự kiểm tra môi trường** mỗi lần chạy: đọc package.json, docker compose config, git remote -v… nên dùng lại được cho **nhiều dự án** và **nhiều máy** mà không cần sửa code.

## ✨ Tính năng nổi bật

| Tính năng | Mô tả |
|---|---|
| Không hardcode | Node major, package manager, tên service Docker, port… đều được **đọc từ project** tại thời điểm chạy |
| Preflight bắt buộc | Mục 1 của skill yêu cầu thu thập fact trước khi thực thi; thiếu thông tin thì dừng lại và đọc cấu hình |
| Đa dạng stack | Node/Python/Go/Rust… — tự nhận diện file khai báo project & task runner tương đương |
| Docker-aware | Đọc docker compose config để lấy tên service, image, port thật; bỏ qua phần DB/Redis nếu không dùng Docker |
| Secret an toàn | .env backup riêng vào nơi mã hóa, không commit, không ghi plaintext vào handoff |
| Phục hồi ACL | Xử lý quyền ổ đĩa sau cài Windows (takeown/icacls) đúng phạm vi, an toàn |
| Kèm reference | Bản runbook gốc (BHD-specific) giữ nguyên trong reference/ để tra cứu |

## 🚀 Cài đặt

### Cách 1 — User-level skill (dùng cho mọi dự án, khuyên dùng)

Clone repo rồi copy vào thư mục skill của DSH:

```powershell
git clone https://github.com/hinewthings/windows-backup-restor.git
Copy-Item -Recurse -Force .\windows-backup-restor "$env:USERPROFILE\.dsh\skills\windows-backup-restore"
```

DSH quét ~/.dsh/skills/ cho **mọi workspace**, nên skill có sẵn ở mọi dự án. Mở session mới (hoặc chờ watcher) để catalog nhận skill mới.

### Cách 2 — Project-level skill

Chỉ dùng cho một dự án — copy vào project root:

```powershell
Copy-Item -Recurse -Force .\windows-backup-restor "<project-root>\.dsh\skills\windows-backup-restore"
```

### Cách 3 — Custom skill dir

Nếu đã cấu hình customSkillDirs cho @deepseek-ai/dsh-skill-filesystem, trỏ thêm đường dẫn clone:

```yaml
# trong config của skill-filesystem service
customSkillDirs:
  - C:\path\to\windows-backup-restor
```

## 🧠 Cách dùng (với AI agent)

Khi cần backup/restore, chỉ cần yêu cầu agent bằng tiếng Việt, ví dụ:

> "Sắp cài lại Windows, giúp mình backup toàn bộ project theo skill nhé."

> "Mình vừa cài lại Windows, restore lại project từ ổ E theo skill."

Agent sẽ tự động:

1. **Load skill** windows-backup-restore từ catalog.
2. **Preflight**: đọc project thật — package.json (engines, packageManager, scripts), docker compose config --services, git remote -v, lockfile…
3. Hỏi/điền các biến: <PROJECT_ROOT>, <BACKUP_ROOT> (ổ ngoài mã hóa), tên service DB/Redis thật.
4. Chạy backup/restore theo đúng quy trình, kết thúc bằng checklist nghiệm thu.

> 💡 Nếu agent chưa thấy skill, hãy nhắc tên skill: *"dùng skill windows-backup-restore"*.

## 📁 Cấu trúc repo

```
windows-backup-restor/
├── SKILL.md                          # Skill chính (frontmatter DSH + nội dung quy trình)
└── reference/
    └── windows-backup-restore-bhd-specific.md   # Runbook gốc BHD AFF PRO (tham chiếu)
```

- SKILL.md — bắt buộc có: frontmatter YAML gồm name, description, whenToUse (theo format @deepseek-ai/dsh-skill-filesystem).
- reference/ — tài liệu gốc giữ nguyên, skill trỏ tới khi cần chi tiết BHD-specific.

## ⚙️ Yêu cầu hệ thống

- Windows 10/11 (quy trình ACL dành cho Windows).
- PowerShell 5.1+ (mọi lệnh mẫu đều là PowerShell, không dùng %ROOT% CMD).
- Git (backup git state, clone/push).
- Docker Desktop + WSL2 backend (nếu project dùng Docker Compose cho DB/Redis).
- Node.js + Corepack (nếu project Node — corepack tự tải đúng version package manager).

## 🔄 Quy trình tổng quan (tóm tắt)

```mermaid
flowchart LR
    A[Preflight: đọc project thật] --> B[Backup]
    B --> B1[git state + source]
    B --> B2[.env / secrets]
    B --> B3[PostgreSQL dump]
    B --> B4[Redis snapshot]
    B --> B5[IDE extensions + AI handoff]
    C[Cài lại Windows] --> D[Restore]
    D --> D1[Toolchain tương thích]
    D --> D2[ACL quyền ổ đĩa]
    D --> D3[Restore DB + .env]
    D --> D4[Install dependency + migrate check]
    D --> D5[Checklist nghiệm thu]
    B5 --> C
    D5 --> E[✅ Hoàn tất]
```

Chi tiết từng bước + bảng lỗi thường gặp + lịch backup tối thiểu: xem trong SKILL.md.

## 🧩 Tùy biến cho project riêng

Skill hoạt động generic, nhưng bạn có thể thêm "bản địa hóa" cho từng dự án:

1. Tạo file reference/<project>-specific.md mô tả đường dẫn, script, port, lưu ý riêng (mẫu: windows-backup-restore-bhd-specific.md).
2. Trong SKILL.md, thêm mục Tham chiếu trỏ tới file đó (như mục 7 hiện tại).
3. Khi làm việc trong project đó, agent sẽ ưu tiên runbook cụ thể; project khác vẫn dùng quy trình chung.

## 🤝 Đóng góp

Mở issue / pull request trên GitHub nếu bạn muốn:

- Thêm hỗ trợ stack mới (PHP/Laravel, Java/Maven, Python venv…).
- Cải tiến preflight hoặc thêm test restore tự động.
- Bản dịch tiếng Anh cho skill.

## 📄 Giấy phép

Chưa có license — xin phép chủ repo trước khi dùng cho mục đích thương mại. (Liên hệ: hinewthings).
