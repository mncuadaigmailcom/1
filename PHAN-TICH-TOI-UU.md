# 🔍 PHÂN TÍCH & TỐI ƯU — CODE SPACE (Trình soạn thảo VS Code + AI + Boss Bot GitHub)

> **Nguyên tắc xuyên suốt: KHÔNG làm mất bất kỳ tính năng nào.** Mọi tối ưu đều giữ nguyên
> hành vi, tên hàm, phím bấm, giao diện và dòng lưu trữ (`localStorage`) của bản gốc.

**File kết quả: `code-space.html`** (536 KB, 4.167 dòng — bản gốc của bạn nằm trong tin nhắn,
file `index.html` trong repo là trang demo đã xuất bản qua Boss Bot nên được giữ nguyên).

---

## 1. ⚠️ Phát hiện quan trọng nhất: file bạn gửi bị BỌC 2 LẦN (HTML lồng HTML)

File bạn dán có cấu trúc:

```
<!DOCTYPE html>          ← LỚP 1: khung preview do app tự sinh (CSS quảng cáo giả lập +
<html>                      script chặn console.log để gửi log về panel)
  <head>...fake-ad CSS...
  <body>
    <!DOCTYPE html>      ← LỚP 2: CHÍNH LÀ APP Code Space (nguyên vẹn)
    <html lang="vi"> ...
    </html>
    <script>console.log("⚡ [Trang 1]...")</script>   ← JS tab của bạn bị dư ra ngoài
  </body>
</html>
```

**Nguyên nhân:** toàn bộ app đã bị dán ngược vào chính tab HTML của app, rồi xuất ra qua
khung preview (`buildFullSource()`), sinh ra lớp bọc ngoài + CSS quảng cáo + script chặn
console + thẻ đóng thừa. HTML nhiều `<!DOCTYPE>`/`<html>` lồng nhau là **HTML không hợp lệ**
(trình duyệt tự "cứu" bằng cách vứt bớt thẻ, nên vẫn chạy được nhưng DOM không như ý).

**Đã xử lý:** tách lấy đúng app ở Lớp 2, vứt hoàn toàn Lớp 1 (CSS/JS bọc ngoài + thẻ thừa).
Lớp bọc đó không phải tính năng — nó được app **sinh tự động lúc chạy** trong iframe kết quả.

---

## 2. 🐛 Lỗi thật đã được sửa (bug thật của bản gốc, không đổi tính năng)

| # | Lỗi | Hậu quả trong bản gốc | Cách sửa |
|---|------|----------------------|----------|
| 1 | **Tên model Gemini `"gemini-3.6-flash"` không tồn tại** trong chuỗi model dự phòng (`callGeminiProvider`) | Mọi lần gọi Gemini mà người dùng **không điền model** đều lỗi `model not found` ngay lập tức — tính năng Gemini mặc định gần như không dùng được | Chuỗi dự phòng đổi thành model thật: `gemini-2.5-flash → gemini-2.0-flash → gemini-1.5-flash` (đúng thứ tựpreset) |
| 2 | Chuỗi bị ngắt dòng giữa chừng trong `renderAIResponseIntoBotMsg` (`.replace(/\n/g, '` + xuống dòng + `')`) và `renderAIKeyList` (thông báo "Chưa có API Key") | Lỗi cú pháp / xâu hiển thị sai | Khôi phục đúng: `'<br>'` và xâu một dòng |
| 3 | AI-trả-về-rỗng trong `runCodeWithAI` | `srcdoc = null` → khung kết quả trắng tinh, không biết lỗi gì | Nếu AI trả rỗng → hiện banner cảnh báo và **tự chạy theo cách thông thường** |
| 4 | `editor.deltaDecorations()` là API Monaco đã **deprecated** (highlight đường dẫn https) | Có thể bị xoá khỏi Monaco ở bản sau | Dùng `createDecorationsCollection()` (kèm fallback cho bản cũ) |
| 5 | `escapeHtml()` lỗi nếu nhận giá trị không phải chuỗi | Crash khi AI trả nội dung lạ | Ép kiểu `String(str)` an toàn |

---

## 3. ⚡ Tối ưu hiệu năng (giữ nguyên 100% hành vi)

| # | Tối ưu | Lợi ích |
|---|--------|---------|
| 1 | **Bỏ `<script src=".../pyodide.js">` ở trang chính.** Python chỉ chạy trong iframe kết quả và iframe tự nạp Pyodide của riêng nó — trang chính không bao giờ dùng tới (`loadPyodide` chỉ xuất hiện trong chuỗi template `pythonRunnerScript`) | Giảm **1 request mạng + ~50 KB JS** không cần thiết khi mở app |
| 2 | **Chuyển 2 thư viện nhúng nặng (JSZip 97 KB + html2canvas 199 KB) từ `<head>` xuống cuối `<body>`** | Trước đây 296 KB JS chặn vẽ giao diện ngay từ đầu. Giờ toolbar/editor hiển thị ngay, thư viện parse sau (cả hai chỉ cần tới khi người dùng bấm nút ZIP/Chụp ảnh — đều sau khi trang đã load xong) |
| 3 | **Gộp 3 listener `document.addEventListener('click')` trùng lặp** (đóng copy-menu, download-menu, copy-code-menu) thành 1 | Ít chạy 2 listener thừa mỗi lần click toàn trang |
| 4 | **Debounce highlight https 300 ms** (trước đây `findMatches` chạy regex trên TOÀN FILE sau MỖI phím gõ, cả 5 editor) | File lớn gõ chữ mượt hơn hẳn; highlight vẫn xuất hiện sau khi ngừng gõ 0,3 s |
| 5 | Dọn cấu trúc HTML không hợp lệ (mục 1) | Parser không phải "cứu lỗi", DOM sạch, CSS không bị trùng lặp 2 lần |

**Giữ nguyên có chủ đích (không phải quên):**
- JSZip + html2canvas **vẫn nhúng sẵn trong file** (bạn ghi rõ mục đích "chống CDN bị chặn") — kèm cơ chế fallback CDN vốn có của app.
- Monaco, Pyodide (trong iframe), JSCPP, Wandbox, mọi URL API — giữ nguyên như cũ.
- Hiệu ứng 3D, `prefers-reduced-motion`, toàn bộ CSS — không đụng.

---

## 4. ✅ Kiểm chứng "không mất tính năng" (đã chạy tự động trên file mới)

**134/134 hàm** của bản gốc đều còn mặt và cùng tên:
`toggleAIPanel, loadAIKeyList, addNewAIKey, callGeminiProvider, callOpenAICompatibleProvider, callAnthropicProvider, sendAIMessage, startAIResultCapture, confirmAIResultCapture, runCodeWithAI, toggleAutoPaste, toggleWeb2Feature, runBossBotGitHub, updateSelectedRepo, fetchUserRepos, generateAppPackage, downloadZip, downloadSeparateFiles, downloadFullHTML, shareCode, importFile, importZipFile, importVueFileContent, parseMHTML, buildFullSource, runCode…`

**89/89 ID phần tử UI** còn đủ (toolbar, 5 tab, 2 trang, sidebar AI, 4 modal, console, search bar…).

**39 bước smoke-test runtime bằng jsdom** — tất cả pass: khởi động `window.onload`, đổi tab/layout/mode, `buildFullSource()` cho cả 2 trang (đủ runner Pyodide + JSCPP + Wandbox + matplotlib), AI prompt, quản lý key, chế độ AI, web2 bật/tắt… Hai thư viện nhúng cũng được xác nhận **chạy thật** trong DOM ảo (`JSZip` ✓, `html2canvas` ✓). Cú pháp JS chuẩn bởi `node --check`.

### Danh mục tính năng đã đối chiếu (bảo toàn)
- 🖥️ Bố cục PC/Mobile, chia đôi / full code / full web / full log, kéo chia đôi, phóng to, khung điện thoại, ẩn/hiện toolbar
- 📝 5 tab HTML/CSS/JS/Python/C++ × 2 trang web độc lập, Monaco, tăng giảm font, ẩn số dòng, tìm & thay thế (1 / tất cả), highlight https, tự lưu + chỉ báo lưu
- ▶️ Chạy thật: JS trong iframe, **Python (Pyodide: tự cài package theo import, input(), vẽ đồ thị matplotlib)**, **C++ (JSCPP + tự fallback GCC trực tuyến Wandbox + 2 URL CDN dự phòng)**
- 🐍 Console log/warn/error bắt từ iframe, xóa log, ẩn log
- 🤖 AI Trợ Lý: 3 chế độ bật độc lập (Nhanh/Sâu/Code), **8 nhà cung cấp** (Gemini, ChatGPT, Claude, DeepSeek, Groq, Grok, OpenRouter, Custom endpoint), nhiều key + đổi key không mất chat, retry khi quá tải + model dự phòng, đính kèm ảnh/video (≤4 tệp, ≤15 MB), **chụp vùng kết quả** (khung vuông kéo/di chuyển), khối code có menu sao chép (chữ/file) + nút chèn vào editor, trò chuyện mới
- 🤖 Kết Quả AI: chuyển đổi Python/C++ → HTML/JS bằng AI, banner trạng thái, tự huỷ kết quả cũ khi bấm Chạy liên tiếp, fallback về chạy thường khi lỗi
- 📋 Tự Động Dán (đọc clipboard, xoá code cũ & dán mới, cảnh báo quyền)
- 🌐 Trang web 2 bật/tắt, nút sửa trang 1/2, nhận trang 2 trong ZIP nhập vào
- 📺 Quảng cáo giả lập: 6 vị trí/chế độ (kể cả video 5 s/15 s) × 4 kích thước
- 💾 Tải xuống: file gộp từng trang, file riêng từng loại, ZIP cả project; 📋 Sao chép code (chữ/file)
- 🔗 Chia sẻ bằng URL (mã hoá base64 cả 2 trang + cờ web2, tự giải mã khi mở link)
- 📂 Nhập: 1 file / cả thư mục / ZIP / .vue / .mht-.mhtml (base64 + quoted-printable) / ảnh → thẻ img / font → @font-face, tự tách HTML bọc, tự bỏ quảng cáo giả lập khi nhập
- 🤖 Boss Bot GitHub: tạo repo + đẩy index.html + kích hoạt Pages; sửa repo có sẵn (lấy danh sách kho, ghi đè, link web + copy); lưu token
- 📦 Tạo App PWA: icon tuỳ chọn/tự sinh, chọn nền tảng Android/iOS/Windows, manifest + service worker + icons đúng kích thước + browserconfig + README
- ⚙️ Cài đặt (web2, quảng cáo), lưu toàn bộ trạng thái vào localStorage (kể cả dữ liệu cũ `codespace_html2`)

---

## 5. 📊 Trước / Sau

| | Bản gửi (bị bọc 2 lớp) | `code-space.html` |
|---|---|---|
| HTML hợp lệ (1 DOCTYPE) | ❌ 2 DOCTYPE lồng nhau | ✅ |
| Request ngoài khi mở app | 2 (Monaco loader + Pyodide thừa) | **1** (Monaco loader) |
| JS chặn render trong `<head>` | 296 KB (JSZip + html2canvas) | **0 KB** (chuyển xuống cuối body) |
| Gemini mặc định (không điền model) | ❌ luôn lỗi model | ✅ chạy |
| Highlight https khi gõ | mỗi phím bấm, cả 5 editor | sau 300 ms ngừng gõ |
| Listener click toàn cục | 3 cái | 1 cái |
| Số tính năng | — | **giữ nguyên 100%** (đối chiếu tự động) |

---

## 6. 💡 Gợi ý thêm (CHƯA áp dụng để không đổi hành vi — bạn duyệt thì làm tiếp)

1. **"Kết Quả AI" đang tự gọi API sau mỗi lần ngừng gõ 800 ms** (do cơ chế auto-run có sẵn của app). Nếu sợ tốn quota, có thể chỉ cho AI chạy khi bấm nút "Chạy ▶" trong chế độ này.
2. Pyodide trong iframe bị nạp lại mỗi lần bấm Chạy — có thể giữ iframe "sống" và chỉ inject code mới để chạy Python nhanh hơn nhiều lần.
3. API Key đang lưu `localStorage` (ai dùng chung máy đọc được). Có thể mã hoá nhẹ/mời nhập mỗi phiên.
4. Nâng Monaco lên bản mới hơn để có API decorations chuẩn hơn.
5. Tách `code-space.html` thành nhiều file (app.js, style.css, vendor/) nếu bạn muốn bảo trì dài hạn — hiện giữ 1 file theo thiết kế gốc.
