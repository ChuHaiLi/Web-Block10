# Kịch bản thuyết trình — Photo Gallery

Thời lượng dự kiến khoảng **15 phút**: 2 phút giới thiệu, 8 phút demo trực tiếp, 4 phút trình bày bằng chứng và code, 1 phút tổng kết. Phần hỏi đáp ở cuối file. Mọi link đều Ctrl + Click được. Bảng tra bằng chứng đầy đủ nằm ở [NGHIEM-THU.md](NGHIEM-THU.md).

---

## 0. Chuẩn bị trước khi lên trình bày

Mở sẵn 2 cửa sổ PowerShell:

```powershell
# Cửa sổ 1: kho ảnh và server
npm run storage:up
npm run dev
```

```powershell
# Cửa sổ 2: để chạy lệnh trong lúc demo
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
npm run fixtures
```

Checklist:

- [ ] Trình duyệt: tab `http://localhost:3000` đã đăng nhập, tab ẩn danh chưa đăng nhập, tab filer `http://localhost:8888/buckets/photo-gallery/`.
- [ ] DevTools mở sẵn tab Network, tick **Disable cache**.
- [ ] VS Code mở sẵn [NGHIEM-THU.md](NGHIEM-THU.md) và thư mục `evidence/`.
- [ ] Thư mục `test/fixtures/` mở trong File Explorer để kéo thả ảnh.
- [ ] Phóng to chữ terminal và trình duyệt (Ctrl + `+`) cho người ngồi xa đọc được.

---

## 1. Giới thiệu (≈ 2 phút)

> Em xin trình bày bài Photo Gallery: một ứng dụng web cho phép tải ảnh lên, kiểm tra và xử lý ảnh, lưu trữ rồi phân phối ảnh cho người xem.
>
> Về công nghệ: server viết bằng Node.js và Express, giao diện render bằng EJS. Metadata lưu trong PostgreSQL qua Prisma. Ảnh được xử lý bằng thư viện sharp và lưu trong SeaweedFS, một kho object tương thích S3, chạy bằng Docker. Code cũng hỗ trợ lưu trên ổ đĩa cục bộ bằng driver `local`.
>
> Ứng dụng có hai luồng chính. **Luồng ghi**: người dùng gửi tối đa 5 ảnh trong một request multipart, server kiểm tra từng file, chuẩn hóa ảnh, sinh các bản WebP rồi mới công bố. **Luồng đọc**: trình duyệt tự chọn bản ảnh vừa với khung hiển thị qua `srcset` và `sizes`, và server trả ảnh kèm header cache dài hạn.

Ý chính cần nhấn mạnh:

- File và metadata nằm ở **hai hệ thống khác nhau**. Transaction của DB không hoàn tác được file đã ghi, nên em phải tự dọn file khi có lỗi. Đây là phần em đầu tư nhiều nhất.
- DB chỉ lưu **storage key** (ví dụ `photos/<id>/v1/320.webp`), không lưu đường dẫn tuyệt đối hay nội dung ảnh.

---

## 2. Demo trực tiếp (≈ 8 phút)

### 2.1. Upload nhiều ảnh trong một request (1,5 phút)

**Làm:** vào `/upload`, kéo thả `exif-rotated.jpg` và `photo.png`, điền mô tả (alt), bấm Tải lên. Trong DevTools, chọn request `POST /api/uploads`.

> Hai file được gửi trong **một request** `multipart/form-data`, cùng tên trường `photos`. Trình duyệt tự tạo boundary vì em dùng `FormData` và không tự đặt Content-Type.
>
> Response trả **một kết quả cho mỗi file**, gắn với `index` của file trong request. Nhờ vậy giao diện biết chính xác file nào thành công, file nào lỗi.

Code nếu được hỏi: [src/public/upload.js:124](src/public/upload.js#L124), [src/routes/api.js:44](src/routes/api.js#L44).

### 2.2. Chuẩn hóa ảnh: xoay theo EXIF và xóa GPS (1 phút)

**Làm:** mở ảnh `exif-rotated.jpg` vừa upload trong gallery. Ảnh hiện đúng chiều dọc.

> Pixel của ảnh này thực chất nằm ngang, còn chiều hiển thị đúng được ghi trong thẻ EXIF Orientation. Ảnh này cũng có tọa độ GPS giả lập. Server xoay pixel theo EXIF **trước**, rồi mới bỏ toàn bộ EXIF. Nếu bỏ EXIF trước thì ảnh sẽ bị hiện nằm ngang.

**Làm:** mở [05-exif-before.txt dòng 21](evidence/05-exif-before.txt#L21) và [05-exif-after.txt dòng 14](evidence/05-exif-after.txt#L14).

> Trước: Orientation 6, có GPS. Sau: cả hai là `null`. Em kiểm tra bằng script đọc metadata chứ không chỉ nhìn bằng mắt.

Code: [src/upload/processImage.js:18](src/upload/processImage.js#L18).

### 2.3. File không hợp lệ chỉ bị từ chối riêng (1,5 phút)

**Làm:** upload trong cùng một lần `photo.jpg`, `fake.jpg`, `truncated.jpg`.

> `fake.jpg` thực chất là file văn bản đổi đuôi, nên server báo **không phải JPEG hay PNG**. Server nhận dạng file bằng chữ ký ở đầu file, không tin vào đuôi file hay MIME do trình duyệt gửi.
>
> `truncated.jpg` có chữ ký JPEG đúng nhưng bị cắt mất phần cuối, nên server báo **không đọc được ảnh** ở bước giải mã.
>
> Còn `photo.jpg` hợp lệ vẫn được lưu. Lỗi ở cấp file chỉ loại file đó.

Phân biệt với lỗi ở cấp request (nói, không cần demo):

> Nếu gửi 6 file hoặc tổng request vượt 55 MiB thì **cả request** bị từ chối, trả 400 hoặc 413 và không ảnh nào được lưu. Bằng chứng ở [09-request-limits.txt](evidence/09-request-limits.txt#L1): số Photo trước và sau bằng nhau.

Bảng giới hạn: 1–5 file, 10 MiB mỗi file, 55 MiB mỗi request, 40 triệu pixel. Code: [src/upload/validateImage.js:12](src/upload/validateImage.js#L12) – [38](src/upload/validateImage.js#L38).

> Với giới hạn pixel, em chỉ đọc **header** để lấy kích thước rồi so sánh, chưa giải mã toàn bộ ảnh. Như vậy một ảnh "bom pixel" không làm server cạn bộ nhớ.

### 2.4. Ảnh responsive: trình duyệt chọn đúng bản (1,5 phút)

**Làm:** bật Device Toolbar (Ctrl + Shift + M), đặt viewport 300 px, tải lại trang gallery. Chạy trong Console:

```js
const img = document.querySelector('img[srcset*="1600w"]');
({ viewport: innerWidth, devicePixelRatio, currentSrc: img.currentSrc })
```

Đổi sang 1400 px rồi tải lại và chạy lại lệnh.

> Mỗi ảnh có tối đa 3 bản WebP: 320, 960 và 1600 px. Ở viewport 300 px trình duyệt chọn bản 320, ở 1400 px chọn bản 960. Trình duyệt **không** mặc định tải bản lớn nhất.
>
> Ở trang chi tiết với màn hình DPR 2, khung ảnh rộng khoảng 916 px nên cần khoảng 1832 điểm ảnh, và trình duyệt chọn bản 1600.

**Làm:** tab Elements, chọn thẻ `<img class="photo-image">`.

> Thẻ có đủ `srcset`, `sizes`, `width`, `height` (để giữ chỗ, tránh trang bị nhảy khi ảnh tải xong), `loading="lazy"` ở gallery và `eager` ở trang chi tiết, và `alt` do người dùng nhập.
>
> Ảnh nhỏ hơn 1600 px thì em không phóng to. Bản lớn nhất lấy đúng chiều rộng gốc, và descriptor `w` luôn khớp với chiều rộng thật của file.

Code: [src/upload/variantPlan.js:7](src/upload/variantPlan.js#L7), [src/views/photo-image.ejs:1](src/views/photo-image.ejs#L1).

### 2.5. Header của media (0,5 phút)

**Làm:** trong cửa sổ 2:

```powershell
curl.exe -s -D - -o NUL "http://localhost:3000/media/photos/<photoId>/v1/320.webp"
```

> `Content-Type: image/webp` và `Cache-Control: public, max-age=31536000, immutable`. Cache được một năm là an toàn vì nội dung của một URL không bao giờ đổi: khi ảnh được chỉnh sửa thì URL đổi sang `v2`.

### 2.6. Xóa ảnh (1 phút)

**Làm:** ở trang chi tiết bấm **Xóa**, xác nhận, rồi chạy lại lệnh curl ở trên → `404`.

> Xóa gồm ba bước theo đúng thứ tự. Một: đổi trạng thái sang `DELETING`, nên ảnh biến mất khỏi gallery ngay. Hai: xóa mọi variant và bản gốc trong kho. Ba: chỉ khi xóa file thành công hết mới đánh dấu `PURGED`.
>
> Nếu em xóa metadata trước thì sẽ mất danh sách key cần dọn. Nếu bước hai lỗi giữa chừng thì ảnh vẫn ở trạng thái `DELETING` và cleanup định kỳ sẽ làm lại.

Bằng chứng: [12-delete.txt dòng 50](evidence/12-delete.txt#L50) – [62](evidence/12-delete.txt#L62). Code: [src/cleanup/purgePhoto.js:22](src/cleanup/purgePhoto.js#L22).

### 2.7. Restart (0,5 phút)

**Làm:** Ctrl + C ở cửa sổ 1, chạy lại `npm run dev`, tải lại gallery.

> Ảnh vẫn còn vì kho nằm trong Docker volume và DB, không nằm trong bộ nhớ hay thư mục code. Em cũng đã thử restart cả SeaweedFS: [11-restart.txt](evidence/11-restart.txt#L27).

---

## 3. Bằng chứng và điểm kỹ thuật chính (≈ 4 phút)

Mở [NGHIEM-THU.md](NGHIEM-THU.md) và đi theo mục lục.

### 3.1. Cùng một photoId xuyên suốt (1 phút)

> Mọi bằng chứng lấy từ cùng một lần chạy. Ảnh `PhqMCFNBVva8` xuất hiện trong response upload ([02-upload-response.json:8](evidence/02-upload-response.json#L8)), trong bảng Photo ([03-db.txt:12](evidence/03-db.txt#L12)), trong PhotoVariant với storage key ([03-db.txt:27](evidence/03-db.txt#L27)), trong danh sách object của bucket ([03-db.txt:50](evidence/03-db.txt#L50)) và trong GET media.

Mở nhanh [15-seaweedfs-filer.png](evidence/15-seaweedfs-filer.png) để cho thấy object nằm thật trong bucket.

### 3.2. DB lỗi sau khi đã ghi file (1,5 phút)

Đây là điểm khó nhất, nên dành thời gian giải thích.

> Thứ tự ghi của em là: ghi đủ file vào kho, **sau đó** mới ghi metadata trong một transaction. Như vậy gallery không bao giờ thấy một bản ghi thiếu file.
>
> Nhưng nếu transaction lỗi thì file đã nằm trong kho. Em ghi lại từng key **trước khi** ghi file, và khi lỗi thì xóa toàn bộ các key đó. Nếu việc xóa cũng lỗi, ví dụ kho đang mất kết nối, key được lưu vào hàng đợi trên đĩa để cleanup xóa lại sau.

**Làm:** mở [10-db-fault.txt](evidence/10-db-fault.txt#L1).

> Em giả lập lỗi bằng biến `FAULT_INJECT=db-after-write`, biến này chỉ có tác dụng ở môi trường test. Response trả `STORAGE_ERROR` ([dòng 29](evidence/10-db-fault.txt#L29)), và bucket test vẫn trống cả trước lẫn sau cleanup ([dòng 69](evidence/10-db-fault.txt#L69), [91](evidence/10-db-fault.txt#L91)). Thư mục file tạm cũng trống ([dòng 94](evidence/10-db-fault.txt#L94)).

Code: [src/upload/savePhoto.js:28](src/upload/savePhoto.js#L28) – [38](src/upload/savePhoto.js#L38), [src/cleanup/queue.js:32](src/cleanup/queue.js#L32).

### 3.3. Test tự động (0,5 phút)

> Ngoài bằng chứng chạy tay, mỗi yêu cầu đều có test tự động chạy trên DB và bucket riêng cho test. Các test này kiểm tra trạng thái thật trong DB và trong kho chứ không chỉ kiểm tra response.

Nếu còn thời gian, chạy `npm test` ở cửa sổ 2. Nếu không thì chỉ cần nhắc tới.

### 3.4. Cấu hình không lộ thông tin xác thực (0,5 phút)

> Repo chỉ có file mẫu [.env.example](.env.example#L1) và [seaweedfs/s3.example.json](seaweedfs/s3.example.json#L1) với giá trị giả. File thật nằm trong `.gitignore`. Thông báo lỗi S3 cũng được lọc bỏ access key trước khi ghi log.

---

## 4. Bonus: chỉnh sửa ảnh (≈ 1 phút, nếu còn thời gian)

**Làm:** mở một ảnh, bấm **Chỉnh sửa**, xoay 90°, lưu. Mở lại trang chi tiết và chỉ vào URL ảnh, giờ là `v2`.

> Mỗi lần chỉnh sửa luôn render lại từ **bản gốc đã chuẩn hóa**, không cắt từ bản WebP đã nén, nên chất lượng không giảm dần. Bộ file mới ghi vào `v2`, em không ghi đè `v1` vì trình duyệt có thể đang cache URL cũ.
>
> Nếu hai tab cùng lưu từ một phiên bản thì tab lưu sau nhận `409` ([14-bonus-ui-409.png](evidence/14-bonus-ui-409.png)). Phiên bản cũ được giữ `VERSION_RETENTION_HOURS` giờ (mặc định 24) rồi cleanup mới xóa ([14-bonus-cleanup.txt:41](evidence/14-bonus-cleanup.txt#L41)).

---

## 5. Tổng kết (≈ 1 phút)

> Tóm lại, ứng dụng đáp ứng đủ các yêu cầu nghiệm thu:
> - Upload 1–5 ảnh trong một request, kết quả riêng cho từng file.
> - Ảnh được kiểm tra theo nội dung, xoay đúng chiều, bỏ EXIF và GPS, sinh tối đa 3 bản WebP.
> - DB chỉ lưu storage key, ảnh nằm trong kho bền vững và còn nguyên sau khi restart.
> - Gallery responsive, trình duyệt tự chọn bản vừa đủ, media có cache dài hạn.
> - Xóa và lỗi giữa chừng đều được dọn sạch, có hàng đợi để dọn lại.
>
> Ngoài ra em làm thêm phần chỉnh sửa ảnh có phiên bản, chạy nhiều web server dùng chung kho, đăng nhập và phân quyền, và tải ảnh theo kích thước. Toàn bộ bằng chứng và vị trí code nằm trong file NGHIEM-THU.md. Em xin cảm ơn thầy và các bạn đã lắng nghe.

---

## 6. Câu hỏi có thể gặp

**Vì sao không tin đuôi file hay Content-Type do trình duyệt gửi?**
Cả hai đều do client tự khai và có thể giả. Em đọc chữ ký ở đầu file ([validateImage.js:19](src/upload/validateImage.js#L19)), sau đó giải mã thật để bắt cả file có chữ ký đúng nhưng bị hỏng.

**Vì sao ghi file trước rồi mới ghi DB?**
Nếu ghi DB trước thì gallery có thể thấy bản ghi trong lúc file chưa có, và người xem sẽ gặp ảnh lỗi. Ghi file trước thì cái giá là có thể còn file mồ côi khi DB lỗi, và em xử lý việc đó bằng cách xóa ngay hoặc đưa vào hàng đợi dọn.

**Nếu server bị tắt đột ngột giữa lúc upload thì sao?**
File tạm và object chưa có bản ghi trong DB sẽ thành file mồ côi. Cleanup định kỳ xóa các file đó khi chúng cũ hơn 1 giờ ([runCleanup.js:192](src/cleanup/runCleanup.js#L192), [245](src/cleanup/runCleanup.js#L245)). Em chờ 1 giờ để không xóa nhầm file của một upload đang chạy.

**Ảnh nhỏ hơn 1600 px thì sinh những bản nào?**
Không phóng to. Ví dụ ảnh rộng 800 px chỉ có bản 320 và 800, và descriptor ghi đúng `800w` ([variantPlan.js:7](src/upload/variantPlan.js#L7)).

**Cache một năm thì khi xóa ảnh, trình duyệt vẫn còn bản cũ?**
Đúng. Xóa ở server không xóa được bản đã nằm trong cache của trình duyệt. Server sẽ trả 404 cho mọi request mới. Nếu sau này dùng CDN thì cần purge thêm trên CDN.

**Kiểm tra 40 triệu pixel như thế nào để không tốn RAM?**
Em đọc metadata từ header để lấy rộng × cao rồi so sánh trước khi giải mã ([validateImage.js:31](src/upload/validateImage.js#L31) – [38](src/upload/validateImage.js#L38)). Khi giải mã thật em vẫn đặt `limitInputPixels` để chặn thêm một lớp.

**Hai web server thì dùng chung được gì?**
DB, bucket và session (lưu trong DB, cùng `SESSION_SECRET`). Thư mục file tạm và hàng đợi dọn là riêng của từng server. Bằng chứng: [16-two-servers.txt](evidence/16-two-servers.txt#L1).

**Vì sao chọn SeaweedFS thay vì lưu trên đĩa?**
Lưu trên đĩa chỉ đủ khi có một web server. Với kho S3 thì nhiều server cùng thấy một bộ ảnh. Code vẫn hỗ trợ driver `local` qua biến `STORAGE_DRIVER`, và cả hai driver dùng chung một bộ test ([storage.contract.test.js:16](test/storage.contract.test.js#L16)).
