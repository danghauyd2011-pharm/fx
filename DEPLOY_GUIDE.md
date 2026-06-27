# DEPLOY GUIDE — Phase 6
Hướng dẫn triển khai toàn bộ hệ thống lên VPS Windows (đã có MT5 terminal đăng nhập sẵn).

## Cấu trúc thư mục cần có trên VPS
```
dca-xauusd-bot/
├── mql5/
│   └── DCA_Zones_EA.mq5        -> copy vào MQL5/Experts/ trong thư mục data của MT5
├── backend/
│   ├── main.py
│   └── requirements.txt
└── frontend/
    └── index.html
```
(`main.py` đã tự động serve `frontend/index.html` ở đường dẫn `/`, miễn 2 thư mục `backend` và `frontend` nằm CÙNG CẤP như cấu trúc trên.)

---

## BƯỚC 1 — Cài Python & thư viện (trên VPS)
```
1. Cài Python 3.10+ từ python.org (tick "Add to PATH" khi cài)
2. Mở PowerShell, cd vào thư mục backend/
3. pip install -r requirements.txt
```

## BƯỚC 2 — Đổi cấu hình
- Trong `backend/main.py`: đổi `API_TOKEN` thành 1 chuỗi bí mật riêng (VD: 32 ký tự ngẫu nhiên), đổi `SYMBOL` cho đúng tên vàng theo broker bạn (kiểm tra trong MT5 Market Watch).
- Trong `mql5/DCA_Zones_EA.mq5`: khi gắn EA vào chart, điền `TelegramBotToken` + `TelegramChatID` ở phần Inputs.

## BƯỚC 3 — Cài EA vào MT5
1. Mở MT5 → File → Open Data Folder → vào `MQL5/Experts/` → copy `DCA_Zones_EA.mq5` vào đây
2. Mở MetaEditor (F4 trong MT5) → mở file → bấm Compile (F7) → sửa lỗi nếu có (báo lại cho mình nếu gặp lỗi)
3. Quay lại MT5 → Tools → Options → Expert Advisors → tick "Allow WebRequest for listed URL" → thêm dòng: `https://api.telegram.org`
4. Kéo EA từ Navigator vào chart XAUUSD → điền Token/ChatID → OK

## BƯỚC 4 — Chạy Backend nền (không tắt khi đóng PowerShell)
Cách đơn giản nhất — dùng **NSSM** (Non-Sucking Service Manager, miễn phí) để biến script Python thành Windows Service:
```
1. Tải NSSM: https://nssm.cc/download -> giải nén vào C:\nssm
2. Mở PowerShell (Run as Administrator):
   C:\nssm\nssm.exe install DCAZonesBackend
3. Trong cửa sổ hiện ra:
   - Path: C:\Python3x\python.exe
   - Startup directory: đường dẫn tới thư mục backend\
   - Arguments: -m uvicorn main:app --host 0.0.0.0 --port 8000
4. Bấm Install service
5. Khởi động: nssm start DCAZonesBackend
```
Service này sẽ tự chạy lại mỗi khi VPS khởi động lại.

## BƯỚC 5 — Mở port trên Windows Firewall
```
PowerShell (Administrator):
New-NetFirewallRule -DisplayName "DCA Backend" -Direction Inbound -Protocol TCP -LocalPort 8000 -Action Allow
```
Nếu VPS có firewall riêng của nhà cung cấp (Security Group), cũng cần mở port 8000 (hoặc 443 nếu dùng HTTPS ở Bước 6) ở đó.

## BƯỚC 6 (khuyến nghị) — HTTPS miễn phí qua DuckDNS + Caddy
Vì port 8000 mặc định chỉ là HTTP (không mã hoá), nên thêm lớp này để có link `https://` an toàn:

1. Vào https://www.duckdns.org → đăng nhập (qua Google/GitHub) → tạo subdomain miễn phí, VD: `myxauzones.duckdns.org` → trỏ về IP public của VPS
2. Tải Caddy (miễn phí): https://caddyserver.com/download → giải nén vào VPS
3. Tạo file `Caddyfile` cùng thư mục Caddy:
   ```
   myxauzones.duckdns.org {
       reverse_proxy localhost:8000
   }
   ```
4. Chạy `caddy run` (hoặc cài Caddy làm Windows Service tương tự Bước 4 bằng NSSM)
5. Caddy sẽ TỰ ĐỘNG lấy chứng chỉ HTTPS từ Let's Encrypt — không cần làm gì thêm
6. Giờ bạn truy cập: `https://myxauzones.duckdns.org` — đây là link mở trên điện thoại

## BƯỚC 7 — Mở trên điện thoại
1. Mở Safari/Chrome → vào link ở Bước 6 (hoặc `http://VPS_IP:8000` nếu chưa làm HTTPS)
2. Bấm "Cài đặt" → điền:
   - Backend URL: `https://myxauzones.duckdns.org` (hoặc `http://VPS_IP:8000`)
   - Token: đúng API_TOKEN đã đổi ở Bước 2
3. Bấm Kết nối

**Mẹo:** trên iPhone/Android, có thể "Add to Home Screen" link này để mở như 1 app riêng, không cần mở browser gõ lại link mỗi lần.

---

## Checklist bảo mật trước khi dùng thật
- [ ] Đã đổi `API_TOKEN` thành chuỗi riêng (không dùng "CHANGE_ME_TOKEN")
- [ ] Đã giới hạn firewall chỉ mở đúng port cần thiết
- [ ] Không chia sẻ link + token cho người khác
- [ ] Đã test trên tài khoản DEMO trước khi gắn EA vào tài khoản thật
- [ ] Đã kiểm tra `MaxTotalLotWarning` / `MaxDriftPips` trong EA phù hợp với vốn thực tế của bạn
