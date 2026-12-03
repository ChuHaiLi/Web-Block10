# Bằng chứng nghiệm thu — Photo Gallery

Đối chiếu từng yêu cầu trong [deck bài tập](https://pub.nndkhoa9.win/web/week9/block10-photo-gallery-deck.html) (slide 32–41) với file bằng chứng trong `evidence/`, đoạn code thực hiện và test tự động. Mọi đường dẫn đều mở được bằng Ctrl + Click, link có `#L<số>` nhảy thẳng tới dòng đó.

Tất cả bằng chứng lấy từ cùng một lần chạy (27/11/2026, bucket `photo-gallery`). Ảnh dùng xuyên suốt:

| Ảnh | photoId | Dùng cho |
|---|---|---|
| `exif-rotated.jpg` | `PhqMCFNBVva8` | Upload, DB, bucket, GET media, EXIF |
| `photo.jpg` | `VZ5SR5hGdKSa` | `srcset` / `currentSrc`, DOM, tải ảnh |

Cách chụp lại từng bằng chứng: [evidence/README.md](evidence/README.md#L25).

---

## 1. Sản phẩm cần hoàn thành (slide 32)

### 1.1. Form upload nhận 1 đến 5 ảnh trong một request

| Loại | Vị trí |
|---|---|
| Bằng chứng | [01a-network-upload-headers.png](evidence/01a-network-upload-headers.png) (header `multipart/form-data; boundary=…`), [01b-network-upload-payload.png](evidence/01b-network-upload-payload.png) (2 file chung trường `photos`), [01c-network-upload-response.png](evidence/01c-network-upload-response.png) |
| Bằng chứng | [09-request-limits.txt dòng 2](evidence/09-request-limits.txt#L2): 6 file → `400 TOO_MANY_FILES` |
| Code | Form `enctype="multipart/form-data"`: [src/views/upload.ejs:2](src/views/upload.ejs#L2), input `multiple`: [src/views/upload.ejs:9](src/views/upload.ejs#L9) |
| Code | Gửi bằng `FormData`, mọi file chung tên `photos`: [src/public/upload.js:124](src/public/upload.js#L124) – [130](src/public/upload.js#L130), `fetch`: [140](src/public/upload.js#L140) |
| Code | Giới hạn 5 file ở server: [src/upload/parseMultipart.js:7](src/upload/parseMultipart.js#L7), sự kiện `filesLimit`: [120](src/upload/parseMultipart.js#L120) |
| Test | [test/upload.request.test.js:92](test/upload.request.test.js#L92) (đủ 5 file), [104](test/upload.request.test.js#L104) (file thứ 6) |

### 1.2. Server sinh variant và lưu metadata theo từng file

| Loại | Vị trí |
|---|---|
| Bằng chứng | [02-upload-response.json dòng 8](evidence/02-upload-response.json#L8) (`PhqMCFNBVva8`) và [dòng 30](evidence/02-upload-response.json#L30) (`VZ5SR5hGdKSa`) |
| Bằng chứng | [03-db.txt dòng 12](evidence/03-db.txt#L12) (Photo), [dòng 27](evidence/03-db.txt#L27) – 28 (PhotoVariant) |
| Code | Xử lý lần lượt từng file: [src/routes/api.js:132](src/routes/api.js#L132) |
| Code | Sinh variant: [src/upload/processImage.js:31](src/upload/processImage.js#L31) – [39](src/upload/processImage.js#L39) |
| Code | Ghi `Photo`, `PhotoVersion`, `PhotoVariant` trong một transaction: [src/upload/savePhoto.js:15](src/upload/savePhoto.js#L15) – [29](src/upload/savePhoto.js#L29) |
| Test | [test/upload.happy.test.js:11](test/upload.happy.test.js#L11), [80](test/upload.happy.test.js#L80) |

### 1.3. Gallery responsive, có trang chi tiết và thao tác xóa

| Loại | Vị trí |
|---|---|
| Bằng chứng | [06-currentsrc-300.png](evidence/06-currentsrc-300.png), [06-currentsrc-1400.png](evidence/06-currentsrc-1400.png), [06-currentsrc-1400-dpr2.png](evidence/06-currentsrc-1400-dpr2.png), [07-dom.png](evidence/07-dom.png) |
| Bằng chứng | [12-delete.txt](evidence/12-delete.txt#L1) (xóa ảnh, xem mục 2.5) |
| Code | Route gallery `/`: [src/routes/pages.js:48](src/routes/pages.js#L48), trang chi tiết: [51](src/routes/pages.js#L51), xóa: [133](src/routes/pages.js#L133) |
| Code | Ảnh gallery: [src/views/gallery.ejs:24](src/views/gallery.ejs#L24), ảnh trang chi tiết: [src/views/detail.ejs:4](src/views/detail.ejs#L4), nút Xóa: [src/views/detail.ejs:29](src/views/detail.ejs#L29) |
| Test | [test/pages.test.js:31](test/pages.test.js#L31), [66](test/pages.test.js#L66) |

### 1.4. File vẫn còn sau khi restart web server

| Loại | Vị trí |
|---|---|
| Bằng chứng | [11-restart.txt](evidence/11-restart.txt#L3): `200` trước restart ([dòng 4](evidence/11-restart.txt#L4)), sau restart web server ([dòng 16](evidence/11-restart.txt#L16)), sau restart SeaweedFS ([dòng 28](evidence/11-restart.txt#L28)) |
| Bằng chứng | [11-restart.png](evidence/11-restart.png) |
| Code | Volume bền vững cho SeaweedFS: [docker-compose.yml:10](docker-compose.yml#L10), [19](docker-compose.yml#L19) |
| Code | `UPLOAD_ROOT` bắt buộc nằm ngoài `src/` và `public/`: [src/config.js:81](src/config.js#L81) – [88](src/config.js#L88) |
| Test | [test/restart.test.js:27](test/restart.test.js#L27) |

---

## 2. Yêu cầu cốt lõi (slide 34)

### 2.1. Response trả kết quả riêng cho từng file

| Loại | Vị trí |
|---|---|
| Bằng chứng | [08a-invalid-files.json](evidence/08a-invalid-files.json#L6): file 0 `ok: true`, file 1 `NOT_IMAGE` ([dòng 35](evidence/08a-invalid-files.json#L35)), file 2 `CORRUPT` ([dòng 44](evidence/08a-invalid-files.json#L44)) |
| Code | Kết quả gắn `index` của file trong request: [src/routes/api.js:44](src/routes/api.js#L44) (thành công), [59](src/routes/api.js#L59) (lỗi) |
| Code | Giao diện gán kết quả về đúng file theo `index`: [src/public/upload.js:71](src/public/upload.js#L71) |
| Test | [test/upload.mixed.test.js:6](test/upload.mixed.test.js#L6) |

### 2.2. Ảnh hợp lệ được chuẩn hóa và sinh tối đa 3 variant

| Loại | Vị trí |
|---|---|
| Bằng chứng | [05-exif-before.txt dòng 21](evidence/05-exif-before.txt#L21) (`Orientation: 6`, có `GPS`) → [05-exif-after.txt dòng 14](evidence/05-exif-after.txt#L14) (`Orientation: null`, `GPS: null`) |
| Bằng chứng | Ảnh xoay đúng chiều dọc 320×480: [05-exif-after.txt dòng 5](evidence/05-exif-after.txt#L5) |
| Bằng chứng | 3 variant 320/960/1600 của `photo.jpg`: [02-upload-response.json dòng 35](evidence/02-upload-response.json#L35), 40, 45 |
| Code | Xoay pixel theo EXIF rồi ghi PNG không metadata: [src/upload/processImage.js:18](src/upload/processImage.js#L18) – [21](src/upload/processImage.js#L21) |
| Code | Chọn tối đa 3 chiều rộng, không phóng to ảnh nhỏ: [src/upload/variantPlan.js:7](src/upload/variantPlan.js#L7) – [8](src/upload/variantPlan.js#L8) |
| Code | Variant WebP giữ tỉ lệ: [src/upload/processImage.js:34](src/upload/processImage.js#L34) |
| Code | Script đọc EXIF: [scripts/evidence-exif.js:14](scripts/evidence-exif.js#L14) |
| Test | [test/exif.test.js:36](test/exif.test.js#L36) |

### 2.3. DB lưu storage key, không lưu đường dẫn tuyệt đối

| Loại | Vị trí |
|---|---|
| Bằng chứng | [03-db.txt dòng 27](evidence/03-db.txt#L27): `photos/PhqMCFNBVva8/v1/320.webp` |
| Code | Cột `storageKey`: [prisma/schema.prisma:85](prisma/schema.prisma#L85), `originalKey`: [46](prisma/schema.prisma#L46) |
| Code | Tạo key: [src/upload/processImage.js:14](src/upload/processImage.js#L14), [33](src/upload/processImage.js#L33) |
| Code | Kiểm tra định dạng key: [src/storage/objectStore.js:1](src/storage/objectStore.js#L1) – [3](src/storage/objectStore.js#L3) |
| Code | URL media dựng từ key: [src/routes/pages.js:18](src/routes/pages.js#L18) |

### 2.4. Gallery dùng `srcset`, `sizes`, `width`, `height`, `loading`, `alt`

| Loại | Vị trí |
|---|---|
| Bằng chứng | [07-dom.png](evidence/07-dom.png) |
| Code | Thẻ `<img>` dùng chung: [src/views/photo-image.ejs:1](src/views/photo-image.ejs#L1) – [6](src/views/photo-image.ejs#L6) |
| Code | Dựng `srcset` theo chiều rộng thật: [src/routes/pages.js:22](src/routes/pages.js#L22) |
| Code | `sizes` và `loading="lazy"` ở gallery: [src/views/gallery.ejs:26](src/views/gallery.ejs#L26) – [27](src/views/gallery.ejs#L27) |
| Code | `sizes` và `loading="eager"` ở trang chi tiết: [src/views/detail.ejs:4](src/views/detail.ejs#L4) |
| Code | Bắt buộc nhập alt: [src/routes/api.js:26](src/routes/api.js#L26) |
| Test | [test/pages.test.js:202](test/pages.test.js#L202) |

### 2.5. Xóa ảnh: ẩn khỏi gallery, dọn file, rồi đánh dấu đã dọn

| Loại | Vị trí |
|---|---|
| Bằng chứng | Trước xóa `PUBLISHED`: [12-delete.txt dòng 11](evidence/12-delete.txt#L11), GET `200`: [dòng 30](evidence/12-delete.txt#L30) |
| Bằng chứng | Sau xóa `PURGED`: [dòng 50](evidence/12-delete.txt#L50), kho `(trống)`: [dòng 61](evidence/12-delete.txt#L61), GET `404`: [dòng 62](evidence/12-delete.txt#L62) |
| Code | Bước 1, đổi trạng thái `DELETING`: [src/routes/pages.js:138](src/routes/pages.js#L138) |
| Code | Bước 2, xóa mọi variant và bản gốc: [src/cleanup/purgePhoto.js:22](src/cleanup/purgePhoto.js#L22) – [35](src/cleanup/purgePhoto.js#L35) |
| Code | Bước 3, chỉ đánh dấu `PURGED` khi đã xóa hết file: [src/cleanup/purgePhoto.js:37](src/cleanup/purgePhoto.js#L37) – [49](src/cleanup/purgePhoto.js#L49) |
| Code | Cleanup làm lại ảnh còn kẹt ở `DELETING`: [src/cleanup/runCleanup.js:106](src/cleanup/runCleanup.js#L106) |
| Test | [test/delete.test.js:49](test/delete.test.js#L49), [110](test/delete.test.js#L110) |

### 2.6. Giới hạn tài nguyên và kiểm tra ảnh (slide 11–12)

| Giới hạn | Bằng chứng | Code |
|---|---|---|
| 1 đến 5 file | [09-request-limits.txt dòng 2](evidence/09-request-limits.txt#L2) – [8](evidence/09-request-limits.txt#L8) | [src/upload/parseMultipart.js:7](src/upload/parseMultipart.js#L7) |
| 10 MiB mỗi file | [08b-invalid-files.json dòng 30](evidence/08b-invalid-files.json#L30) `TOO_LARGE` | [src/upload/parseMultipart.js:8](src/upload/parseMultipart.js#L8), [src/upload/validateImage.js:12](src/upload/validateImage.js#L12) |
| 55 MiB mỗi request → `413` | [09-request-limits.txt dòng 14](evidence/09-request-limits.txt#L14) – [20](evidence/09-request-limits.txt#L20) | [src/upload/parseMultipart.js:17](src/upload/parseMultipart.js#L17) (Content-Length), [62](src/upload/parseMultipart.js#L62) (chunked), [src/routes/api.js:16](src/routes/api.js#L16) |
| 40 triệu pixel | [08b-invalid-files.json dòng 39](evidence/08b-invalid-files.json#L39) `TOO_MANY_PIXELS` | Đọc header, chưa giải mã: [src/upload/validateImage.js:31](src/upload/validateImage.js#L31), so sánh: [38](src/upload/validateImage.js#L38) |
| Nhận dạng theo chữ ký file | [08a-invalid-files.json dòng 35](evidence/08a-invalid-files.json#L35) `NOT_IMAGE` | [src/upload/validateImage.js:19](src/upload/validateImage.js#L19) – [21](src/upload/validateImage.js#L21) |
| Giải mã, từ chối ảnh hỏng | [08a-invalid-files.json dòng 44](evidence/08a-invalid-files.json#L44) `CORRUPT` | [src/upload/processImage.js:18](src/upload/processImage.js#L18) (`failOn: 'warning'`) |

Các giới hạn này được ghi trong [README.md:137](README.md#L137). Test: [test/upload.limits.test.js:8](test/upload.limits.test.js#L8), [test/upload.request.test.js:154](test/upload.request.test.js#L154), [165](test/upload.request.test.js#L165).

---

## 3. Dữ liệu kiểm thử (slide 33)

Tạo bằng `npm run fixtures`, mô tả trong [README.md:226](README.md#L226).

| Yêu cầu | File fixture | Code tạo |
|---|---|---|
| JPEG | `photo.jpg` | [scripts/make-fixtures.js:73](scripts/make-fixtures.js#L73) – [74](scripts/make-fixtures.js#L74) |
| PNG | `photo.png`, `small.png` | [scripts/make-fixtures.js:78](scripts/make-fixtures.js#L78) – [80](scripts/make-fixtures.js#L80) |
| EXIF orientation và GPS giả lập | `exif-rotated.jpg` (Orientation 6, tọa độ 10°46'N 106°42'E) | [scripts/make-fixtures.js:90](scripts/make-fixtures.js#L90) – [99](scripts/make-fixtures.js#L99) |
| File text đổi đuôi ảnh | `fake.jpg` | [scripts/make-fixtures.js:75](scripts/make-fixtures.js#L75) |
| Ảnh thiếu bytes ở cuối | `truncated.jpg` (giữ 70% đầu) | [scripts/make-fixtures.js:76](scripts/make-fixtures.js#L76) |
| Vượt ngưỡng byte | `over-10mib.png` (và `exactly-10mib.png` để thử biên) | [scripts/make-fixtures.js:36](scripts/make-fixtures.js#L36) |
| Vượt ngưỡng pixel | `too-many-pixels.png` 8000×5001 (và `max-pixels.png` 8000×5000) | [scripts/make-fixtures.js:81](scripts/make-fixtures.js#L81) – [82](scripts/make-fixtures.js#L82) |

---

## 4. Nghiệm thu upload (slide 35)

| Thao tác | Kết quả cần thấy | Bằng chứng | Code / Test |
|---|---|---|---|
| Upload JPEG và PNG | Có Photo và PhotoVariant tương ứng | JPEG: [03-db.txt dòng 12](evidence/03-db.txt#L12), [27](evidence/03-db.txt#L27). PNG: [08b-db.txt dòng 10](evidence/08b-db.txt#L10), object: [23](evidence/08b-db.txt#L23) | [test/upload.happy.test.js:80](test/upload.happy.test.js#L80) |
| Trộn file hợp lệ và file giả | Chỉ file hợp lệ được lưu | [08a-invalid-files.json](evidence/08a-invalid-files.json#L6), DB chỉ có ảnh hợp lệ: [08a-db.txt dòng 10](evidence/08a-db.txt#L10), object: [20](evidence/08a-db.txt#L20) | [test/upload.mixed.test.js:6](test/upload.mixed.test.js#L6) |
| Vượt ngưỡng byte hoặc pixel | Không có bản ghi hay file của ảnh bị từ chối | [08b-invalid-files.json dòng 30](evidence/08b-invalid-files.json#L30), [39](evidence/08b-invalid-files.json#L39). DB chỉ có ảnh hợp lệ `photo.png` (`3nHcQ40_essG`): [08b-db.txt dòng 10](evidence/08b-db.txt#L10). Số Photo trước/sau bằng nhau: [09-request-limits.txt dòng 3](evidence/09-request-limits.txt#L3) – 4, [15](evidence/09-request-limits.txt#L15) – 16 | [test/upload.limits.test.js:8](test/upload.limits.test.js#L8) |
| DB lỗi sau khi ghi file | Xóa file mới hoặc lưu key để dọn lại | Response `STORAGE_ERROR`: [10-db-fault.txt dòng 27](evidence/10-db-fault.txt#L27) – 29, log: [36](evidence/10-db-fault.txt#L36), bucket test vẫn trống sau lỗi: [69](evidence/10-db-fault.txt#L69), sau cleanup: [91](evidence/10-db-fault.txt#L91), kho nháp `tmp/` trống: [94](evidence/10-db-fault.txt#L94) | Xem bảng dưới |
| Restart web server | Gallery và URL media vẫn hoạt động | [11-restart.txt dòng 15](evidence/11-restart.txt#L15) – 16, [11-restart.png](evidence/11-restart.png) | [test/restart.test.js:27](test/restart.test.js#L27) |

Code xử lý lỗi ở từng bước (slide 23):

| Điểm lỗi | Code |
|---|---|
| Kiểm tra hoặc giải mã lỗi → xóa file tạm | [src/routes/api.js:135](src/routes/api.js#L135), [144](src/routes/api.js#L144) |
| Ghi dở multipart → xóa file tạm đang ghi | [src/upload/parseMultipart.js:143](src/upload/parseMultipart.js#L143) – [146](src/upload/parseMultipart.js#L146) |
| Ghi variant hoặc transaction DB lỗi → xóa mọi key đã ghi | Ghi nhận key trước khi `put`: [src/upload/processImage.js:27](src/upload/processImage.js#L27), [36](src/upload/processImage.js#L36). Xóa: [src/upload/savePhoto.js:33](src/upload/savePhoto.js#L33) – [38](src/upload/savePhoto.js#L38) |
| Xóa vẫn lỗi → lưu key vào hàng đợi để dọn lại | [src/cleanup/queue.js:13](src/cleanup/queue.js#L13), [32](src/cleanup/queue.js#L32). Cleanup đọc hàng đợi: [src/cleanup/runCleanup.js:59](src/cleanup/runCleanup.js#L59) |
| Chèn lỗi giả lập `FAULT_INJECT=db-after-write` | [src/upload/savePhoto.js:28](src/upload/savePhoto.js#L28), chỉ bật ở môi trường test: [src/config.js:114](src/config.js#L114) |
| Test | [test/upload.fault.test.js:44](test/upload.fault.test.js#L44), [75](test/upload.fault.test.js#L75), [111](test/upload.fault.test.js#L111) |

---

## 5. Nghiệm thu hiển thị (slide 36)

### 5.1. Network cho thấy gallery tải variant phù hợp, không mặc định tải file lớn nhất

| Cấu hình | Bằng chứng | `currentSrc` |
|---|---|---|
| Viewport 300 px, DPR 1, gallery | [06-currentsrc-300.png](evidence/06-currentsrc-300.png) | `320.webp` |
| Viewport 1400 px, DPR 1, gallery | [06-currentsrc-1400.png](evidence/06-currentsrc-1400.png) | `960.webp` |
| Viewport 1400 px, DPR 2, trang chi tiết | [06-currentsrc-1400-dpr2.png](evidence/06-currentsrc-1400-dpr2.png) | `1600.webp` |

Code: `src` mặc định là variant ≤ 960 px, không phải bản lớn nhất: [src/routes/pages.js:19](src/routes/pages.js#L19).

### 5.2. Response media có đúng Content-Type và Cache-Control

| Loại | Vị trí |
|---|---|
| Bằng chứng | [04-media-get.png](evidence/04-media-get.png), [04-media-get.txt dòng 1](evidence/04-media-get.txt#L1) (`200`), [3](evidence/04-media-get.txt#L3) (`image/webp`), [5](evidence/04-media-get.txt#L5) (`public, max-age=31536000, immutable`) |
| Code | [src/routes/media.js:17](src/routes/media.js#L17) – [22](src/routes/media.js#L22) |
| Code | Chỉ phục vụ key có trong DB và ảnh `PUBLISHED`: [src/routes/media.js:61](src/routes/media.js#L61) – [64](src/routes/media.js#L64) |
| Test | [test/media.test.js:8](test/media.test.js#L8), [48](test/media.test.js#L48) |

### 5.3. DOM có `srcset`, `sizes`, `width`, `height`, `loading`, `alt`

Bằng chứng [07-dom.png](evidence/07-dom.png). Code xem mục [2.4](#24-gallery-dùng-srcset-sizes-width-height-loading-alt).

### 5.4. Ảnh hiển thị đúng hướng và không còn tọa độ GPS trong EXIF

Bằng chứng [05-exif-before.txt dòng 21](evidence/05-exif-before.txt#L21) – [22](evidence/05-exif-before.txt#L22) và [05-exif-after.txt dòng 14](evidence/05-exif-after.txt#L14) – [15](evidence/05-exif-after.txt#L15). Code xem mục [2.2](#22-ảnh-hợp-lệ-được-chuẩn-hóa-và-sinh-tối-đa-3-variant).

### 5.5. Dọn xong thì kho không còn file, DB đánh dấu đã dọn

Bằng chứng [12-delete.txt dòng 50](evidence/12-delete.txt#L50) (`PURGED`) và [61](evidence/12-delete.txt#L61) (`(trống)`). Code xem mục [2.5](#25-xóa-ảnh-ẩn-khỏi-gallery-dọn-file-rồi-đánh-dấu-đã-dọn).

---

## 6. Bằng chứng nộp (slide 37)

| Yêu cầu | File bằng chứng |
|---|---|
| Network của request multipart, response từng file và GET media | [01a](evidence/01a-network-upload-headers.png), [01b](evidence/01b-network-upload-payload.png), [01c](evidence/01c-network-upload-response.png), [02-upload-response.json](evidence/02-upload-response.json#L1), [04-media-get.png](evidence/04-media-get.png), [04-media-get.txt](evidence/04-media-get.txt#L1) |
| Truy vấn Photo, PhotoVariant và danh sách key tương ứng | [03-db.txt](evidence/03-db.txt#L1): Photo [dòng 6](evidence/03-db.txt#L6), PhotoVariant [dòng 15](evidence/03-db.txt#L15), object trong bucket [dòng 33](evidence/03-db.txt#L33). Script: [scripts/evidence-db.js:51](scripts/evidence-db.js#L51) |
| Kết quả kiểm tra file giả, ảnh thiếu bytes, ảnh vượt giới hạn | [08a-invalid-files.json](evidence/08a-invalid-files.json#L1), [08a-db.txt](evidence/08a-db.txt#L1), [08b-invalid-files.json](evidence/08b-invalid-files.json#L1), [08b-db.txt](evidence/08b-db.txt#L1), [09-request-limits.txt](evidence/09-request-limits.txt#L1). Script: [scripts/evidence-requests.js](scripts/evidence-requests.js#L1) |
| Kết quả sau restart và sau cleanup khi lỗi lưu trữ | [11-restart.txt](evidence/11-restart.txt#L1), [11-restart.png](evidence/11-restart.png), [10-db-fault.txt](evidence/10-db-fault.txt#L1) |
| Cấu hình mẫu cho kho ảnh, không có thông tin xác thực thật | [13-env-example.txt](evidence/13-env-example.txt#L1), nguồn: [.env.example](.env.example#L1), [seaweedfs/s3.example.json](seaweedfs/s3.example.json#L1) |
| Nhóm dùng SeaweedFS: ảnh chụp hoặc log object trong bucket | [15-bucket-objects.txt](evidence/15-bucket-objects.txt#L1) (`bucket: 'photo-gallery'` ở [dòng 4](evidence/15-bucket-objects.txt#L4), object của `PhqMCFNBVva8` ở [dòng 73](evidence/15-bucket-objects.txt#L73)), [15-seaweedfs-filer.png](evidence/15-seaweedfs-filer.png) |

README phải ghi rõ giới hạn và cách dọn dẹp (speaker note slide 34): [README.md:137](README.md#L137) (Giới hạn upload), [README.md:165](README.md#L165) (Xóa và dọn dẹp).

---

## 7. Bonus: chỉnh sửa ảnh (slide 38–41)

| Yêu cầu | Bằng chứng | Code |
|---|---|---|
| Crop, xoay 0/90/180/270, lật ngang, khôi phục | [14-bonus-ui-before.png](evidence/14-bonus-ui-before.png), [14-bonus-ui-edit.png](evidence/14-bonus-ui-edit.png), [14-bonus-ui-after.png](evidence/14-bonus-ui-after.png) | Kiểm tra tham số: [src/edit/validateEdits.js:10](src/edit/validateEdits.js#L10) – [11](src/edit/validateEdits.js#L11), crop trong biên: [17](src/edit/validateEdits.js#L17) – [22](src/edit/validateEdits.js#L22). Render: [src/edit/renderEdits.js](src/edit/renderEdits.js#L1) |
| Chỉnh từ bản gốc đã chuẩn hóa, không từ variant nén | | [src/edit/saveVersion.js:47](src/edit/saveVersion.js#L47) |
| Ghi bộ file mới `photos/<id>/v2/`, URL đổi từ `v1` sang `v2` | [14-bonus-edit.txt dòng 9](evidence/14-bonus-edit.txt#L9), [16](evidence/14-bonus-edit.txt#L16), [42](evidence/14-bonus-edit.txt#L42) | [src/edit/saveVersion.js:52](src/edit/saveVersion.js#L52) |
| Đổi `currentVersion` trong transaction, có điều kiện theo phiên bản gốc | | [src/edit/saveVersion.js:61](src/edit/saveVersion.js#L61) – [78](src/edit/saveVersion.js#L78) |
| Lưu đồng thời trả `409` | [14-bonus-edit.txt dòng 31](evidence/14-bonus-edit.txt#L31) – [34](evidence/14-bonus-edit.txt#L34), [14-bonus-ui-409.png](evidence/14-bonus-ui-409.png), [14-bonus-ui.txt dòng 35](evidence/14-bonus-ui.txt#L35) | [src/edit/saveVersion.js:96](src/edit/saveVersion.js#L96), [src/routes/api.js:89](src/routes/api.js#L89) |
| Transaction lỗi → xóa file mới, giữ bản cũ | | [src/edit/saveVersion.js:90](src/edit/saveVersion.js#L90) |
| Dọn bản cũ theo thời hạn ghi trong README | `supersededVersionFilesRemoved: 6`: [14-bonus-cleanup.txt dòng 41](evidence/14-bonus-cleanup.txt#L41), v1 `404` / v2 `200`: [75](evidence/14-bonus-cleanup.txt#L75) – [76](evidence/14-bonus-cleanup.txt#L76), `purgedAt`: [78](evidence/14-bonus-cleanup.txt#L78) | [src/cleanup/runCleanup.js:117](src/cleanup/runCleanup.js#L117), thời hạn `VERSION_RETENTION_HOURS`: [src/config.js:112](src/config.js#L112), [README.md:168](README.md#L168) |

Test: [test/edit.version.test.js:17](test/edit.version.test.js#L17), [test/edit.concurrent.test.js:35](test/edit.concurrent.test.js#L35), [test/edit.fault.test.js:28](test/edit.fault.test.js#L28), [test/cleanup.test.js:72](test/cleanup.test.js#L72).

---

## 8. Các tính năng khác đã làm

| Tính năng | Bằng chứng | Code / Test |
|---|---|---|
| Hai web server dùng chung DB và bucket, kho nháp riêng | [16-two-servers.txt](evidence/16-two-servers.txt#L3): thấy ảnh ở cả hai cổng ([dòng 5](evidence/16-two-servers.txt#L5), [16](evidence/16-two-servers.txt#L16)), kho nháp riêng ([27](evidence/16-two-servers.txt#L27)), xóa ở 3001 thì 3000 trả `404` ([53](evidence/16-two-servers.txt#L53)). [16-two-servers.png](evidence/16-two-servers.png) | [README.md:177](README.md#L177), [test/auth.test.js:98](test/auth.test.js#L98) |
| Đăng nhập và phân quyền | [17-auth-access.txt](evidence/17-auth-access.txt#L1) (401, 303, 403, 200), [18-auth-ui.png](evidence/18-auth-ui.png) | Chặn khách upload: [src/routes/api.js:105](src/routes/api.js#L105). Chặn người khác xóa: [src/routes/pages.js:133](src/routes/pages.js#L133). [test/auth.access.test.js:52](test/auth.access.test.js#L52), [test/auth.lockout.test.js:16](test/auth.lockout.test.js#L16) |
| Tải bản gốc và kích thước khác | [19-download.txt](evidence/19-download.txt#L1): header [dòng 4](evidence/19-download.txt#L4) – 6, 1920×1080 [dòng 50](evidence/19-download.txt#L50), không EXIF [61](evidence/19-download.txt#L61) – 62, object `dl/` [69](evidence/19-download.txt#L69) – 70. [19-download.png](evidence/19-download.png) | Nút tải: [src/views/detail.ejs:8](src/views/detail.ejs#L8). [src/routes/download.js](src/routes/download.js#L1), [test/download.original.test.js:8](test/download.original.test.js#L8) |
