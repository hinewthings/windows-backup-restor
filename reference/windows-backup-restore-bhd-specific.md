---
meta:
  contentType: How-to
  title: Back up and restore the BHD project before reinstalling Windows
  goal: Back up source, secrets, database, and coding context, then restore them safely
  audience: BHD project owner and coding agent
  contentPlan: Prepare backup, reinstall Windows, restore data, rebuild dependencies, verify runtime
---

# Back up and restore the BHD project before reinstalling Windows

Áp dụng quy trình này trước khi cài lại Windows. Bạn sẽ bảo vệ source, secret, database và coding context, sau đó dựng lại môi trường theo cùng một trạng thái.

## 1. Điều cần hiểu trước

Source code ở `D:\Vibecode` không đồng nghĩa với dữ liệu local đã được backup. Với project này:

| Nhóm dữ liệu | Nơi lưu | Có nằm trong Git không? | Cách bảo vệ |
|---|---|---:|---|
| Source, migration, docs | Repository trên ổ D | Có | Push/clone và copy sang ổ ngoài |
| `.env`, secret, encryption key | Root project và password manager | Không | Backup mã hóa riêng |
| PostgreSQL | Docker named volume `postgres-data` | Không | `pg_dump` |
| Redis/queue state | Docker named volume `redis-data` | Không | Snapshot khi cần; queue có thể rebuild |
| `node_modules`, `.next` | Ổ D | Không | Không backup; cài/build lại |
| AI chat/context, IDE extensions | App profile trên ổ C | Không | Export handoff/context và danh sách extension |

Docker Desktop với WSL2 lưu named volume trong vùng lưu trữ do Docker quản lý, không nằm trong path repository. Trên máy này, vùng lưu trữ đó nằm trên ổ C.

## 2. Trước khi cài Windows

Thay `E:\BHD-backups\BHD-AFF-PRO-backup_yyyymmdd` bằng ổ ngoài hoặc nơi backup đã mã hóa. Không dùng cùng ổ C hoặc cùng một Docker volume làm bản backup duy nhất.

```powershell
$root = 'D:\Vibecode\BHD AFF PRO'
$backup = 'E:\BHD-backups\BHD-AFF-PRO-backup_yyyymmdd'

New-Item -ItemType Directory -Force -Path "$backup\repo","$backup\secrets","$backup\db","$backup\git","$backup\ide" | Out-Null
Set-Location -LiteralPath $root

git status --short | Out-File -Encoding utf8 "$backup\git\status.txt"
git branch --show-current | Out-File -Encoding utf8 "$backup\git\branch.txt"
git log -1 --oneline | Out-File -Encoding utf8 "$backup\git\head.txt"
git remote -v | Out-File -Encoding utf8 "$backup\git\remote.txt"
git diff | Out-File -Encoding utf8 "$backup\git\working-tree.patch"
git diff --cached | Out-File -Encoding utf8 "$backup\git\staged.patch"

# Copy source/history, bỏ dependency và build cache có thể tái tạo.
robocopy $root "$backup\repo" /E /COPY:DAT /DCOPY:DAT /R:2 /W:2 /XJ `
  /XD node_modules .next .next2 .tmp-dev-logs `
  /XF .env .env.*

# Copy secret riêng vào nơi được mã hóa; không đưa lại vào repo hoặc Git.
Copy-Item -LiteralPath "$root\.env" -Destination "$backup\secrets\.env" -Force

# Nếu dùng VS Code, lưu danh sách extension.
code --list-extensions | Out-File -Encoding utf8 "$backup\ide\vscode-extensions.txt"
```

### 2.1. Backup PostgreSQL

Chạy khi container đang healthy. Lệnh dùng file tạm trong container để tránh làm hỏng file dump nhị phân khi redirect bằng Windows PowerShell.

```powershell
Set-Location -LiteralPath $root
New-Item -ItemType Directory -Force -Path "$backup\db" | Out-Null

$pgContainer = (docker compose ps -q postgres).Trim()
$pgUser = (docker compose exec -T postgres printenv POSTGRES_USER).Trim()
$pgDb = (docker compose exec -T postgres printenv POSTGRES_DB).Trim()

docker compose exec -T postgres sh -lc "pg_dump -U $pgUser -d $pgDb --format=custom > /tmp/bhd-aff-pro.dump"
docker cp "${pgContainer}:/tmp/bhd-aff-pro.dump" "$backup\db\postgres.dump"

Get-FileHash "$backup\db\postgres.dump" -Algorithm SHA256
```

File dump chứa dữ liệu nhạy cảm. Lưu trên ổ ngoài được mã hóa và không commit.

### 2.2. Backup Redis khi cần giữ queue/cache

Redis lưu queue và cache. Nếu cần giữ job đang chờ, hãy snapshot trước khi tắt máy:

```powershell
$redisContainer = (docker compose ps -q redis).Trim()
docker compose exec -T redis redis-cli SAVE
docker cp "${redisContainer}:/data/dump.rdb" "$backup\db\redis-dump.rdb"
Get-FileHash "$backup\db\redis-dump.rdb" -Algorithm SHA256
```

Không dùng `SAVE` trên Redis production đang có tải lớn; dùng quy trình snapshot riêng của môi trường đó.

### 2.3. Ghi nhận context của AI Agent

Chat/context của AI Agent không tự nằm trong repository. Trước khi cài Windows, lưu một handoff Markdown gồm:

- branch, commit hiện tại, `git status` và các patch chưa commit;
- task đang làm, quyết định kiến trúc, blocker, lệnh khởi động và URL kiểm tra;
- file `.env` cần khôi phục, nhưng không ghi plaintext secret vào handoff;
- task/plan tiếp theo và tiêu chí nghiệm thu.

Dùng [67-windows-reinstall-handoff.md](67-windows-reinstall-handoff.md) làm mẫu, sau đó cập nhật ngày và commit mới nhất.

## 3. Sau khi cài Windows

### 3.1. Cài toolchain

- Git.
- Node.js cùng major với phiên bản đã ghi trong phần preflight; project yêu cầu Node `>=20.9.0`.
- Docker Desktop, bật WSL2 backend.
- Corepack/pnpm theo `packageManager` trong root `package.json` (`pnpm@9.15.4`).
- VS Code/Cursor và extension từ file đã backup.

Remote hiện tại của project dùng HTTPS. Chỉ khôi phục SSH key nếu `git remote -v` sau khi restore thực sự bắt đầu bằng `git@` hoặc `ssh://`.

### 3.2. Khôi phục quyền ổ D đúng cách

Mở **Administrator PowerShell**. Đây là cú pháp PowerShell; không dùng `%ROOT%` như CMD.

```powershell
$root = 'D:\Vibecode\BHD AFF PRO'
$account = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$grant = '{0}:(OI)(CI)F' -f $account

takeown.exe /F $root /A /D Y
icacls.exe $root /grant:r $grant /T /C /Q
```

Chỉ cấp quyền cho tài khoản hiện tại trong project. Không dùng `Everyone:(OI)(CI)F`, không chạy trên toàn bộ `D:\` nếu không có lý do rõ ràng, và không dùng `git config --global --add safe.directory "*"`.

Nếu project cũ còn `node_modules` bị ACL khóa, xử lý riêng thư mục đó hoặc xóa sau khi đã dừng Web/API/Worker. Không chạy `takeown /R` trên toàn bộ `D:\Vibecode` vì sẽ quét cả các project khác và dependency hàng trăm nghìn file.

### 3.3. Khôi phục source, secret và database

```powershell
# Khôi phục repo vào đúng path đã thống nhất.
Set-Location -LiteralPath $root

# Copy .env từ bản backup bảo mật, không commit file này.
Copy-Item -LiteralPath 'E:\BHD-backups\BHD-AFF-PRO-backup_yyyymmdd\secrets\.env' `
  -Destination "$root\.env" -Force

corepack enable
corepack prepare pnpm@9.15.4 --activate
corepack pnpm --version
```

Khởi động database trước:

```powershell
corepack pnpm dev:infra
docker compose ps
```

Khôi phục PostgreSQL dump:

```powershell
$pgContainer = (docker compose ps -q postgres).Trim()
docker cp 'E:\BHD-backups\BHD-AFF-PRO-backup_yyyymmdd\db\postgres.dump' `
  "${pgContainer}:/tmp/bhd-aff-pro.dump"

$pgUser = (docker compose exec -T postgres printenv POSTGRES_USER).Trim()
$pgDb = (docker compose exec -T postgres printenv POSTGRES_DB).Trim()
docker compose exec -T postgres pg_restore -U $pgUser -d $pgDb `
  --clean --if-exists --no-owner /tmp/bhd-aff-pro.dump
```

Nếu khôi phục Redis:

```powershell
docker compose stop redis
$redisContainer = (docker compose ps -aq redis).Trim()
docker cp 'E:\BHD-backups\BHD-AFF-PRO-backup_yyyymmdd\db\redis-dump.rdb' `
  "${redisContainer}:/data/dump.rdb"
docker compose start redis
```

### 3.4. Cài lại dependency

```powershell
Set-Location -LiteralPath $root
corepack pnpm install --frozen-lockfile
corepack pnpm check:node
corepack pnpm db:generate
corepack pnpm db:validate
```

Không dùng `npm install` riêng trong từng app. Không cần backup hoặc restore `node_modules`, `.next`, `.next2`, `dist` hay pnpm store; đây là dữ liệu sinh lại được.

Nếu PostgreSQL đã được restore từ dump, kiểm tra migration status trước. Chỉ chạy `migrate deploy` nếu database mới/thiếu migration. Không chạy `db:seed` để “khôi phục dữ liệu cũ”: seed chỉ tạo baseline/reference data, không chứa lịch sử project/video/content.

```powershell
corepack pnpm --filter @bhd-aff-pro/db exec prisma migrate status
```

## 4. Khởi động đúng chế độ dữ liệu

API package script dev cũ có preload `src/mock-fetch-register`. Chế độ đó phù hợp fixture/local mock, nhưng có thể làm UI hiển thị dữ liệu giả.

Để kiểm tra dữ liệu thật local, mở ba terminal:

```powershell
# Terminal 1: API real/provider-backed data
Set-Location -LiteralPath $root
.\scripts\start-api-real-data.ps1
```

```powershell
# Terminal 2: Worker
Set-Location -LiteralPath $root
corepack pnpm --filter @bhd-aff-pro/worker dev
```

```powershell
# Terminal 3: Web; dùng .next2 nếu .next cũ còn ACL của máy trước
Set-Location -LiteralPath $root
$env:NEXT_DIST_DIR = '.next2'
corepack pnpm --filter @bhd-aff-pro/web dev
```

## 5. Checklist nghiệm thu sau restore

```powershell
docker compose ps
Invoke-WebRequest http://localhost:3000 -UseBasicParsing
Invoke-WebRequest http://localhost:3000/bhd-admin/login -UseBasicParsing
Invoke-WebRequest http://localhost:4001/api/health -UseBasicParsing
```

Sau đó:

- đăng nhập bằng system admin từ `.env`;
- kiểm tra System Health, Provider Health, Queue Health và Raw API Errors;
- kiểm tra một project cũ, collection/video/content quan trọng;
- xác nhận dữ liệu lịch sử khớp với bản backup;
- chạy API/Web/Worker typecheck và focused tests;
- kiểm tra `git status`, không có `.env` hoặc secret bị track.

## 6. Các lỗi thường gặp

| Hiện tượng | Nguyên nhân có thể gặp | Xử lý |
|---|---|---|
| `Access denied` khi xóa | ACL còn SID của Windows cũ | Dừng process, mở Administrator PowerShell, xử lý đúng project/dependency |
| `The system cannot find the file specified` | Dùng `%ROOT%` trong PowerShell | Dùng `$root = 'D:\Vibecode\BHD AFF PRO'` |
| Web timeout lần đầu | Next đang compile route | Chờ warm-up; kiểm tra log và dùng `.next2` nếu `.next` bị khóa |
| UI có dữ liệu giả | API chạy với `mock-fetch-register` | Dùng `scripts/start-api-real-data.ps1` |
| `pnpm` sai version | Dùng pnpm global khác project | Dùng `corepack pnpm`, kiểm tra `9.15.4` |
| Database trống | Docker volume cũ mất sau khi cài Windows | Restore `postgres.dump`; seed không khôi phục lịch sử |
| Mất login/provider credential | `.env` hoặc `SECRET_ENCRYPTION_KEY` không được backup | Restore secret an toàn và giữ nguyên encryption key khi dùng DB cũ |

## 7. Lịch backup tối thiểu

- Trước mỗi lần cài lại Windows, đổi ổ đĩa hoặc nâng cấp Docker Desktop: source + `.env` + PostgreSQL dump.
- Trước migration lớn: PostgreSQL dump và ghi rõ commit/migration.
- Hàng tuần: PostgreSQL dump tự động vào ổ ngoài/cloud mã hóa.
- Giữ tối thiểu 3 bản: bản mới nhất, bản tuần trước và bản trước thay đổi lớn.
- Định kỳ thử restore trên database/container tạm; backup chưa từng restore thử thì chưa được xem là backup đáng tin cậy.
