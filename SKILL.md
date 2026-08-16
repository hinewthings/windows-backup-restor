---
name: windows-backup-restore
description: Back up and restore a project source code, secrets, databases and coding context before reinstalling Windows or migrating to a new machine, then restore them safely. Use when the user plans to reinstall Windows, upgrade Docker Desktop, change drives, move to a new machine, or restore a project from an existing backup. Discovers versions, service names and scripts from the project itself instead of assuming them.
whenToUse: Reinstalling Windows, upgrading Docker Desktop, migrating to a new machine, or restoring a project after an OS reinstall.
---

# Windows backup & restore runbook (generic)

Áp dụng quy trình này trước khi cài lại Windows hoặc chuyển máy. Bạn sẽ bảo vệ source, secret, database và coding context, sau đó dựng lại môi trường theo cùng một trạng thái.

Quy trình này **không hardcode phiên bản, đường dẫn hay tên service**: mọi thông số (Node major, package manager, dịch vụ Docker, cổng, script) phải được **kiểm tra từ chính project** trước khi thực thi. Nếu chưa xác minh được một thông số, hãy dừng lại và đọc cấu hình project thay vì đoán.

## 0. Điều cần hiểu trước

Source code không đồng nghĩa với dữ liệu local đã backup. Phân loại dữ liệu:

| Nhóm dữ liệu | Nơi lưu | Có trong Git? | Cách bảo vệ |
|---|---|---:|---|
| Source, migration, docs | Working tree | Có | Push/clone + copy sang ổ ngoài |
| .env, secret, encryption key | Root project / password manager | Không | Backup mã hóa riêng |
| PostgreSQL | Docker named volume | Không | pg_dump |
| Redis/queue state | Docker named volume | Không | Snapshot khi cần; queue có thể rebuild |
| node_modules, build output | Ổ đĩa | Không | Không backup; cài/build lại |
| AI chat/context, IDE extensions | App profile ổ C | Không | Export handoff + danh sách extension |

- Docker Desktop với WSL2 lưu named volume trong vùng Docker quản lý (thường trên ổ C), không nằm trong path repository.
- Bản backup duy nhất không được nằm trên cùng ổ C hoặc cùng Docker volume.

## 1. Preflight: kiểm tra project (không đoán, không hardcode)

Trước khi backup hoặc restore, thu thập các fact từ chính project:

### 1.1 Xác định project root

- Tìm file khai báo project: package.json (Node), composer.json (PHP), pyproject.toml/requirements.txt (Python), go.mod (Go), Cargo.toml (Rust), pom.xml (Java)... và lockfile tương ứng.
- Ghi nhận đường dẫn tuyệt đối. Không dùng %ROOT% trong PowerShell — dùng $root = '<path tuyệt đối>'.

### 1.2 Node / package manager (project Node)

```powershell
# Đọc engines + packageManager + scripts từ package.json
Get-Content "$root\package.json" | ConvertFrom-Json | Select-Object engines, packageManager
node -v
corepack --version
corepack pnpm --version    # hoặc npm -v / yarn -v tùy lockfile
```

- Node phải cùng **major** với engines.node (ví dụ >=20.9.0 → cài Node 20/22 LTS phù hợp), không cài bừa bản mới nhất.
- Package manager phải khớp packageManager (ví dụ pnpm@9.15.4); dùng corepack để đảm bảo đúng version, không dùng pnpm/npm global khác.

### 1.3 Docker services (đọc thật từ compose)

```powershell
docker compose config --services   # danh sách service thật
docker compose config              # xem image, environment, volumes thật
docker compose ps
```

- Ghi nhận **tên service database thật** (thường là postgres, db, database...) và image (ví dụ pgvector/pgvector:pg16 → PostgreSQL 16) — dùng tên thật trong mọi lệnh, không hardcode.
- Tương tự với service Redis/queue (thường redis, queue...) và service web/API để lấy port mapping.
- Nếu project không dùng Docker, bỏ qua phần DB/Redis và backup theo cách riêng (ví dụ dump native, copy data dir).

### 1.4 Git remote

```powershell
git remote -v
```

- **Chỉ** khôi phục SSH key nếu remote bắt đầu bằng git@ hoặc ssh://. Remote HTTPS không cần SSH key.

### 1.5 Scripts quan trọng

- Đọc scripts trong package.json (hoặc Makefile / task runner tương đương): ghi nhận script dựng infra (dev:infra, docker:up...), generate/validate DB (db:generate, db:validate, db:migrate...), kiểm tra version (check:node...), khởi động real-data nếu có mock mặc định.

## 2. Backup

Thay <BACKUP_ROOT> bằng ổ ngoài hoặc nơi backup đã mã hóa, dạng E:\backups\<project>-backup_yyyymmdd. Không dùng cùng ổ C hoặc cùng Docker volume làm bản backup duy nhất.

```powershell
$root = '<PROJECT_ROOT>'
$backup = '<BACKUP_ROOT>'

New-Item -ItemType Directory -Force -Path "$backup\repo","$backup\secrets","$backup\db","$backup\git","$backup\ide" | Out-Null
Set-Location -LiteralPath $root

git status --short | Out-File -Encoding utf8 "$backup\git\status.txt"
git branch --show-current | Out-File -Encoding utf8 "$backup\git\branch.txt"
git log -1 --oneline | Out-File -Encoding utf8 "$backup\git\head.txt"
git remote -v | Out-File -Encoding utf8 "$backup\git\remote.txt"
git diff | Out-File -Encoding utf8 "$backup\git\working-tree.patch"
git diff --cached | Out-File -Encoding utf8 "$backup\git\staged.patch"
```

### 2.1 Copy source

- Copy toàn bộ repo, **loại trừ** dependency/build có thể tái tạo. Exclude mặc định: node_modules, .next, .next2, dist, build, coverage, tmp*, .git (nếu muốn gọn; giữ .git nếu muốn backup cả lịch sử).
- Loại trừ secret: .env, .env.*. Điều chỉnh theo .gitignore thật của project.

```powershell
robocopy $root "$backup\repo" /E /COPY:DAT /DCOPY:DAT /R:2 /W:2 /XJ
  /XD node_modules .next .next2 dist build coverage
  /XF .env .env.*
```

### 2.2 Secrets

```powershell
# Copy secret riêng vào nơi mã hóa; không đưa vào repo hoặc Git.
Get-ChildItem -LiteralPath $root -Force -Filter '.env*' |
  Copy-Item -Destination "$backup\secrets\" -Force
```

- Nếu secret nằm trong password manager, export sang nơi mã hóa và ghi chú vị trí + tên entry.

### 2.3 PostgreSQL dump (nếu compose có service postgres)

Chạy khi container healthy. Dùng file tạm trong container để tránh làm hỏng dump nhị phân khi redirect bằng PowerShell.

```powershell
$pgService = '<TÊN_SERVICE_POSTGRES_THẬT>'
$pgContainer = (docker compose ps -q $pgService).Trim()
$pgUser = (docker compose exec -T $pgService printenv POSTGRES_USER).Trim()
$pgDb = (docker compose exec -T $pgService printenv POSTGRES_DB).Trim()

docker compose exec -T $pgService sh -lc "pg_dump -U $pgUser -d $pgDb --format=custom > /tmp/project.dump"
docker cp "${pgContainer}:/tmp/project.dump" "$backup\db\postgres.dump"

Get-FileHash "$backup\db\postgres.dump" -Algorithm SHA256
```

- Nếu container không có POSTGRES_USER/POSTGRES_DB, đọc user/db thật từ compose environment.
- File dump chứa dữ liệu nhạy cảm: lưu trên ổ ngoài mã hóa, không commit.

### 2.4 Redis snapshot (nếu cần giữ queue/cache)

```powershell
$redisService = '<TÊN_SERVICE_REDIS_THẬT>'
$redisContainer = (docker compose ps -q $redisService).Trim()
docker compose exec -T $redisService redis-cli SAVE
docker cp "${redisContainer}:/data/dump.rdb" "$backup\db\redis-dump.rdb"
Get-FileHash "$backup\db\redis-dump.rdb" -Algorithm SHA256
```

- Không dùng SAVE trên Redis production đang tải lớn; dùng snapshot riêng của môi trường đó.

### 2.5 IDE extensions

```powershell
code --list-extensions | Out-File -Encoding utf8 "$backup\ide\vscode-extensions.txt"
```

### 2.6 AI agent context (handoff)

Chat/context của AI agent không nằm trong repo. Trước khi cài Windows, ghi một handoff Markdown gồm:

- branch, commit hiện tại, git status và các patch chưa commit;
- task đang làm, quyết định kiến trúc, blocker, lệnh khởi động và URL kiểm tra;
- file .env cần khôi phục — **không ghi plaintext secret** vào handoff;
- task/plan tiếp theo và tiêu chí nghiệm thu.

## 3. Restore sau khi cài Windows

### 3.1 Toolchain: kiểm tra tương thích (không hardcode)

- Git: git --version.
- Node: cài **major đúng** với engines.node đã backup; xác nhận node -v.
- Docker Desktop bật WSL2 backend: docker --version, docker compose version, docker info (xem WSL2 backend).
- Package manager: corepack enable, corepack <pm> --version khớp packageManager (corepack tự tải đúng version từ field này).
- Editor + extension từ file đã backup.
- **Chỉ** khôi phục SSH key nếu remote thật sự dùng git@/ssh://.

### 3.2 Khôi phục quyền ổ đĩa (Windows ACL)

Mở **Administrator PowerShell**. Đây là cú pháp PowerShell; không dùng %ROOT% như CMD.

```powershell
$root = '<PROJECT_ROOT>'
$account = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$grant = '{0}:(OI)(CI)F' -f $account

takeown.exe /F $root /A /D Y
icacls.exe $root /grant:r $grant /T /C /Q
```

- Chỉ cấp quyền cho tài khoản hiện tại trong project. Không dùng Everyone:(OI)(CI)F, không chạy trên toàn bộ ổ đĩa, không dùng git config --global --add safe.directory "*".
- Nếu node_modules cũ bị ACL khóa: dừng process rồi xử lý riêng thư mục đó; không takeown /R quét toàn bộ thư mục cha vì sẽ quét cả các project khác và hàng trăm nghìn file dependency.

### 3.3 Restore source, secret, database

```powershell
Set-Location -LiteralPath $root

# Copy .env từ backup bảo mật, không commit file này.
Copy-Item -LiteralPath '<BACKUP_ROOT>\secrets\.env' -Destination "$root\.env" -Force
```

Khởi động database trước (dùng script thật của project — ví dụ dev:infra):

```powershell
corepack pnpm dev:infra        # ← thay bằng script thật của project
docker compose ps
```

Restore PostgreSQL:

```powershell
$pgService = '<TÊN_SERVICE_POSTGRES_THẬT>'
$pgContainer = (docker compose ps -q $pgService).Trim()
docker cp '<BACKUP_ROOT>\db\postgres.dump' "${pgContainer}:/tmp/project.dump"

$pgUser = (docker compose exec -T $pgService printenv POSTGRES_USER).Trim()
$pgDb = (docker compose exec -T $pgService printenv POSTGRES_DB).Trim()
docker compose exec -T $pgService pg_restore -U $pgUser -d $pgDb
  --clean --if-exists --no-owner /tmp/project.dump
```

Restore Redis (nếu có backup):

```powershell
docker compose stop $redisService
$redisContainer = (docker compose ps -aq $redisService).Trim()
docker cp '<BACKUP_ROOT>\db\redis-dump.rdb' "${redisContainer}:/data/dump.rdb"
docker compose start $redisService
```

### 3.4 Cài lại dependency

```powershell
corepack pnpm install --frozen-lockfile   # pnpm; npm dùng npm ci, yarn dùng yarn install --frozen-lockfile
```

- Không trộn package manager. Không backup/restore node_modules, build output hay store của package manager — dữ liệu tái tạo được.
- Chạy các bước generate/validate DB theo script của project (db:generate, db:validate...).
- Nếu DB đã restore từ dump: **kiểm tra migration status trước**; chỉ chạy migrate khi DB mới/thiếu migration. Không chạy seed để "khôi phục dữ liệu cũ" — seed chỉ tạo baseline/reference data.

```powershell
corepack pnpm --filter <db-package> exec prisma migrate status   # nếu dùng Prisma
```

### 3.5 Khởi động đúng chế độ dữ liệu

- Kiểm tra dev script có preload mock/fixture không (ví dụ mock-fetch-register). Nếu có và cần dữ liệu thật, chạy script real-data của project (ví dụ scripts/start-api-real-data.ps1).
- Mở từng terminal cho từng process (API/worker/web) theo script thật của project.
- Nếu build cache cũ bị ACL khóa, dùng thư mục build khác nếu project hỗ trợ (ví dụ Next.js: $env:NEXT_DIST_DIR = '.next2').

## 4. Checklist nghiệm thu sau restore

- Docker: docker compose ps — tất cả service healthy.
- Đọc port mapping thật từ compose: docker compose ps, rồi kiểm tra HTTP các endpoint chính:

```powershell
docker compose ps
Invoke-WebRequest http://localhost:<PORT_WEB> -UseBasicParsing
Invoke-WebRequest http://localhost:<PORT_API>/health -UseBasicParsing
```

(cổng lấy từ compose/config thật, không hardcode.)
- Đăng nhập bằng admin từ .env; kiểm tra System Health, queue health, error rate.
- Kiểm tra một vài record quan trọng khớp với bản backup.
- Chạy typecheck và focused tests.
- git status sạch, không có .env hoặc secret bị track.

## 5. Lỗi thường gặp

| Hiện tượng | Nguyên nhân có thể gặp | Xử lý |
|---|---|---|
| Access denied khi xóa | ACL còn SID của Windows cũ | Dừng process, mở Administrator PowerShell, xử lý đúng project/dependency |
| The system cannot find the file specified | Dùng %ROOT% trong PowerShell | Dùng $root = '<path tuyệt đối>' |
| Web/API timeout lần đầu | Build đang compile | Chờ warm-up; xem log; dùng build dir khác nếu bị khóa |
| UI có dữ liệu giả | Dev script chạy với mock preload | Chạy script real-data của project |
| Package manager sai version | Dùng global khác project | Dùng corepack <pm>, khớp packageManager |
| Database trống | Volume cũ mất sau cài Windows | Restore dump; seed không khôi phục lịch sử |
| Mất login/provider credential | .env hoặc encryption key không backup | Restore secret an toàn và giữ nguyên encryption key khi dùng DB cũ |
| corepack tải sai version | Node quá mới/cũ | Cài Node đúng major theo engines.node rồi chạy lại |

## 6. Lịch backup tối thiểu

- Trước mỗi lần cài Windows, đổi ổ, nâng cấp Docker Desktop: source + secret + DB dump.
- Trước migration lớn: DB dump và ghi rõ commit/migration.
- Hàng tuần: DB dump tự động ra ổ ngoài/cloud mã hóa.
- Giữ tối thiểu 3 bản: mới nhất, tuần trước, trước thay đổi lớn.
- Định kỳ thử restore trên DB/container tạm — backup chưa từng restore thử thì chưa được xem là backup đáng tin cậy.

## 7. Tham chiếu

- Bản gốc dành riêng cho BHD AFF PRO: reference/windows-backup-restore-bhd-specific.md trong thư mục skill này (bản copy của bhd_tiktok_affiliate_docs/69-windows-backup-restore-runbook.md).
- Khi làm việc trong repo BHD AFF PRO: làm theo runbook cụ thể đó (đường dẫn D:\Vibecode\BHD AFF PRO, script start-api-real-data.ps1, NEXT_DIST_DIR, các script dev:infra/db:generate/check:node...).
- Với project khác: dùng quy trình tổng quát ở trên và luôn chạy preflight (mục 1, 3.1) trước khi thực thi.
