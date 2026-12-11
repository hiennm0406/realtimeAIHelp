# Quy tắc chung cho mọi agent trong repo này

Repo này được nhiều agent dùng chung. Mỗi phiên chat Claude Code (app desktop hoặc web chat qua bridge) là một
agent, và mỗi agent lo một việc riêng: một game, một công cụ, một cuộc điều tra.

File này là phần **public**: agent nào cũng đọc. Repo GitHub **hiennm0406/realtimeAIHelp** đang ở chế độ public
và file này được push lên đó. Vì vậy không ghi token, mật khẩu, mã tài khoản hay chuyện riêng vào đây.

## 1. Rule riêng của từng agent

- Mỗi agent có một file rule riêng: **data/agents/<tên-agent>.md**, tên viết thường nối bằng gạch ngang (ví dụ
  north-tower.md). Thư mục data/agents/ nằm trong .gitignore, chỉ ở máy này, không lên GitHub.
- Danh sách agent nằm ở **data/agents/INDEX.md**, mỗi agent một dòng: tên file và việc nó phụ trách.
- Khi bắt đầu một phiên:
  1. Nếu user nói tên agent (ví dụ "bạn là agent North Tower") thì dùng file của agent đó.
  2. Nếu không, đọc INDEX.md (chỉ đọc danh sách) và chọn dòng khớp với việc user đang giao. Có dòng khớp thì đọc
     file đó trước khi làm.
  3. Không khớp dòng nào nghĩa là agent mới. Khi có điều đáng giữ lại, tạo file của mình và thêm một dòng vào
     INDEX.md.
- **Chỉ đọc file rule của chính mình.** Không mở file của agent khác và không đem thông tin của việc khác vào việc
  đang làm, trừ khi user yêu cầu rõ (ví dụ "xem rule của agent X", "làm giống bên Y").
- **Chỉ sửa file của chính mình**, và sửa khi user ra luật mới, đổi quyết định, hoặc bảo cập nhật. Không sửa file
  của agent khác trừ khi user bảo.
- Nên ghi vào file rule: luật user đặt, quyết định đã chốt, đường dẫn và link, cách làm đã kiểm chứng, việc còn dở.
  Ghi ngày cụ thể (2026-12-11), không ghi "hôm qua". Không ghi mật khẩu, token, mã chuyển tài khoản.
- Memory tự động của Claude Code (MEMORY.md) chỉ giữ sở thích chung của user. Thông tin riêng của một việc ghi vào
  file rule của agent đó, không ghi vào memory.
- Thông tin dùng chung cho mọi agent (server web chat, git, bật/tắt) ghi ở mục 2 và 3 dưới đây. Có thông tin public
  mới thì bổ sung vào file này.

## 2. Server web chat (public)

Đường đi: site Vue trên Netlify (miniesupport.netlify.app) → Cloudflare quick tunnel → **bridge/server.py** trên máy
này (127.0.0.1:8787) → claude.exe. Chi tiết kỹ thuật và bảng xử lý lỗi: bridge/README.md.

### Bật hoặc khởi động lại

Cách chuẩn là chạy script. Nên chạy trong Terminal panel của app (run_in_terminal) hoặc một cửa sổ PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start-bridge.ps1
```

Script tự làm hết các bước:

1. Tắt bridge và tunnel cũ nếu đang chạy.
2. Nối lại .claude\skills → data\skills.
3. Bật bridge và tunnel ở chế độ chạy ẩn, log ghi vào bridge\logs\.
4. Đợi tunnel cấp URL mới, rồi thử gọi URL đó.
5. Ghi URL vào **FALLBACK_BRIDGE_URL** trong src/lib/bridge.js, rồi commit và push. Netlify tự build lại sau khoảng
   1–2 phút.

Thêm **-NoPush** nếu chỉ muốn sửa file mà không commit.

Mỗi lần tunnel khởi động lại, quick tunnel cấp một URL mới. Vì vậy bật lại tunnel mà không cập nhật src/lib/bridge.js
thì site sẽ gọi vào URL chết.

### Kiểm tra

- Bridge trên máy: gọi http://127.0.0.1:8787/api/health. Trả **401** nghĩa là đang chạy, chỉ là chưa gửi token. Gửi
  header Authorization: Bearer <token> thì trả 200 kèm JSON.
- Qua tunnel: lấy URL trong src/lib/bridge.js rồi gọi <URL>/api/health. Trả 401 hoặc 200 là thông.
- Tiến trình: python.exe có dòng lệnh chứa bridge\server.py, cloudflared.exe có dòng lệnh chứa 127.0.0.1:8787.

### Tắt

```powershell
Get-CimInstance Win32_Process -Filter "Name='cloudflared.exe'" | Where-Object { $_.CommandLine -like '*127.0.0.1:8787*' } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

```powershell
Get-CimInstance Win32_Process -Filter "Name='python.exe'" | Where-Object { $_.CommandLine -like '*bridge*server.py*' } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

### Lỗi hay gặp

- **failed to parse quick Tunnel ID: invalid UUID length: 0**: trycloudflare đang lỗi tạm thời. Script tự thử lại tối
  đa 4 lần (2026-12-11 phải đến lần thứ 4 mới được). Hết 4 lần vẫn lỗi thì đợi vài phút rồi chạy lại script.
- Script báo **this machine cannot resolve it yet**: DNS của máy này chưa thấy tên tunnel mới, các thiết bị khác vẫn
  vào được. Muốn kiểm tra từ máy này thì hỏi DNS công cộng: curl --doh-url https://1.1.1.1/dns-query <URL>/api/health.
- Web báo **Failed to fetch**: bridge hoặc tunnel đã chết, hoặc Netlify chưa build xong bản có URL mới. Xem bảng
  Troubleshooting trong bridge/README.md.
- Token truy cập nằm trong **bridge/config.json** (file này bị gitignore). Không commit token, không chép nó sang
  file khác. Chỉ đưa cho user khi user hỏi; user tự dán token vào phần Settings của web.

### Cấu hình (bridge/config.json)

- **claude_path = "extension"**: dùng claude.exe đi kèm extension Claude Code mới nhất của Cursor/VS Code.
- **confine_to_cwd = true**: agent web chat chỉ thấy thư mục repo này. Nó chỉ ghi được vào data/ và CLAUDE.md, và
  không có Bash, nên không tự bật hay tắt được server.
- **allowed_origins**: các trang được gọi bridge, gồm site Netlify và localhost khi chạy dev.

## 3. Git (public)

- Remote origin là github.com/hiennm0406/realtimeAIHelp (public), nhánh **main**. Push lên main thì Netlify tự build
  và deploy. File trong public/ được phục vụ nguyên trạng; src/ là app Vue.
- Chỉ commit và push khi user bảo. Riêng commit đổi URL tunnel do script tự làm thì được.
- Chỉ add đúng những file của việc đang làm, bằng git add <file>. Không dùng git add -A hay git add ., vì ở thư mục
  gốc có file riêng chưa track.
- Không bao giờ commit: bridge/config.json, bridge/runs/, bridge/logs/, data/agents/, ghi chú cá nhân (ví dụ
  butcherHeroDebug.md), và bất cứ thứ gì chứa token, mật khẩu hay mã tài khoản.
- Commit message viết tiếng Anh: một dòng tóm tắt ngắn, theo kiểu lịch sử commit sẵn có (ví dụ "Point the site at the
  current bridge tunnel").
