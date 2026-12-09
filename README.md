# 🌱 English Garden – Học tiếng Anh cùng bé

Web app học tiếng Anh cho học sinh tiểu học (lớp 1–5), cá nhân hoá cho từng bé: tên, lớp, sở thích, mục tiêu mỗi ngày.

## Tính năng

- **Bài học hôm nay**: thẻ từ mới cộng với bài ôn tập ngắt quãng. Từ trả lời đúng sẽ được giãn lịch ôn 1 → 2 → 4 → 7 → 14 ngày.
- **6 dạng bài**: nghe chọn hình, nhìn hình chọn từ, nghe cả câu, chọn nghĩa của câu, điền từ vào câu, đánh vần.
- **Khoảng 270 từ vựng / 30 chủ đề (có Rau củ, Côn trùng, Khu vườn, Các mùa, Một ngày của bé, Nhạc cụ, Cung hoàng đạo, Chòm sao). Lộ trình tự mở chủ đề lớp trên khi bé đã học hết**, mỗi từ có phiên âm IPA và cách tách âm tiết. Mỗi chủ đề có 3–4 mẫu câu kèm nghĩa tiếng Việt.
- **14 truyện ngắn có tranh minh hoạ động**, bé là nhân vật chính. Bé chạm vào từ để nghe và xem nghĩa, cuối truyện có câu hỏi đọc hiểu.
- **Luyện nói (Listen & Repeat)**: bé nghe mẫu rồi đọc lại từ hoặc câu. App chấm từng từ, tô xanh/đỏ, cho điểm 1–3 sao và cho bé nghe lại giọng mình. Trong truyện cũng có nút “🎤 Đọc theo” cho từng trang.
- **💬 Trò chuyện cùng bố mẹ**: 9 đoạn hội thoại theo một ngày đi học (thức dậy → đi ngủ). Người lớn và bé cùng đóng vai trên một màn hình, bé chọn câu trả lời, được chấm phát âm; có nút Đổi vai để bé tập hỏi.
- **🌻 Khu vườn của bé**: mỗi từ đã học là một cây; thuộc từ thì cây nở hoa, nhớ chắc thì thành cây to, đến hạn ôn thì cây khát nước – bấm “Tưới cây” để ôn.
- **🫧 Bắn bong bóng**: trò chơi 60 giây, nghe từ rồi chạm đúng bong bóng, có combo và kỷ lục.
- **Trò chơi lật thẻ, sao, sticker, chuỗi ngày học.**
- **Góc phụ huynh** (có câu hỏi phép nhân để bé không tự vào): thống kê, từ bé hay nhầm, gợi ý, sao lưu / khôi phục tiến độ.

## Cách chạy trên máy tính

### Cách 1 – Mở nhanh (không cần cài gì)
Mở file `index.html` bằng Chrome hoặc Edge. App chạy được ngay, nhưng cách này không cài được thành ứng dụng.

### Cách 2 – Chạy như một ứng dụng (khuyên dùng)
- **Windows**: bấm đúp `Mo English Garden (Windows).bat`. App mở trong một cửa sổ riêng, không có thanh địa chỉ.
- **macOS / Linux**: bấm đúp `Mo English Garden (Mac-Linux).command`. Lần đầu trên Mac, nếu máy chặn thì bấm chuột phải vào file → Open. Máy cần có `python3`.

Giữ cửa sổ dòng lệnh mở trong lúc bé học, đóng cửa sổ đó để tắt app.

**Cài thành ứng dụng có biểu tượng riêng:** khi app đang mở theo Cách 2 (hoặc qua link GitHub Pages), trong Chrome/Edge bấm biểu tượng **Cài đặt** ở thanh địa chỉ, hoặc mở menu ⋮ → *Cài đặt English Garden*. Sau khi cài, app có biểu tượng trên màn hình và chạy được cả khi mất mạng.

### Cách 3 – Đăng lên mạng bằng GitHub Pages
Vào repo trên GitHub → **Settings → Pages** → mục *Source* chọn **Deploy from a branch**, chọn nhánh `main`, thư mục `/ (root)` → **Save**. Sau khoảng 1 phút, app có địa chỉ dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`. Mở địa chỉ này trên máy tính, máy tính bảng hoặc điện thoại rồi cài như ở trên.

## Lưu ý về dữ liệu
Tiến độ học được lưu trong trình duyệt và tính riêng cho từng cách mở: mở file trực tiếp, mở qua localhost, hay mở qua GitHub Pages là ba nơi lưu khác nhau. Muốn chuyển tiến độ sang cách mở khác hoặc máy khác, vào **Góc phụ huynh → Sao lưu & khôi phục**.

Phát âm dùng giọng đọc tiếng Anh có sẵn của máy. Chrome, Edge và Safari cho giọng tốt nhất.

## Luyện nói – điều kiện để chấm điểm
- Dùng **Chrome hoặc Edge**, mở bằng **Cách 2** (file .bat / .command) và **cho phép micro** khi trình duyệt hỏi.
- Cần **có mạng**: Chrome/Edge gửi giọng nói tới dịch vụ nhận dạng của Google/Microsoft để chuyển thành chữ. App không lưu bản ghi âm; bản ghi chỉ nằm tạm trên máy để bé nghe lại.
- Firefox chưa hỗ trợ: app chuyển sang chế độ tự luyện (nghe mẫu rồi nói theo, không chấm điểm).
- Bản xem trong Claude không cho dùng micro, nên phần luyện nói chỉ chạy ở bản cài trên máy.

## Chấm phát âm chuyên sâu (tuỳ chọn – Azure)
Chấm đến từng âm vị (ví dụ /θ/ trong "three"), có điểm Phát âm – Trôi chảy – Đầy đủ – Ngữ điệu và mẹo sửa lỗi hay gặp của người Việt.
1. Tạo tài nguyên **Speech services** trên portal.azure.com, gói **Free F0**, vùng **Southeast Asia** (miễn phí 5 giờ âm thanh/tháng).
2. Vào **Keys and Endpoint**, sao chép **KEY 1**.
3. Trong app: **Góc phụ huynh → Chấm phát âm chuyên sâu**: dán khoá, chọn đúng vùng, bấm **Lưu & kiểm tra**.

Khoá chỉ lưu trong trình duyệt của máy đó (không nằm trong mã sao lưu). Đừng chia sẻ thư mục app cho người khác sau khi đã nhập khoá trên máy của họ. Không có khoá hoặc mất mạng thì app tự dùng chấm cơ bản. Thư viện Microsoft Speech SDK nằm sẵn trong `vendor/`.

## Cấu trúc
```
index.html              Toàn bộ app (HTML + CSS + JS, không cần build)
manifest.webmanifest    Khai báo ứng dụng cài được (PWA)
sw.js                   Service worker – chạy offline
icons/                  Biểu tượng app
vendor/                 Microsoft Speech SDK (chấm phát âm Azure) + giấy phép
server.ps1, *.bat       Máy chủ local cho Windows (PowerShell, không cần cài thêm)
*.command               Máy chủ local cho macOS / Linux (python3)
```
