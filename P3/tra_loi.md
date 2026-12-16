# Báo cáo phân tích thẻ ngữ nghĩa và Cây trợ năng – "Tuần phim hoạt hình"

## 1 \& 2. Bảng tổng hợp dự đoán, đo lường và kiểm tra

|Bản|Dự đoán số vùng|Vùng đo được|Trình kiểm: lỗi, cảnh báo|Hình ở 390 px so với bản B|
|-|-|-|-|-|
|A|0, vì toàn div|0 vùng|0 lỗi, 0 cảnh báo|Giống bản B về bố cục văn bản mặc định|
|B|5 : `banner`, `navigation`, `main`, `complementary`, `contentinfo`|5 vùng: `<header>` -> `banner`, `<nav>` -> `navigation`, `<main>` -> `main`, `<aside>` -> `complementary`, `<footer>` -> `contentinfo` |0 lỗi, 0 cảnh báo|Gốc để so|
|C|3 vùng : `banner`, `navigation`, `main`; `<aside>` và `<footer>` bị hạ vai trò do lồng bên trong|3 vùng: `<header>` -> `banner`, `<nav>` -> `navigation`, `<main>` -> `main` |0 lỗi, 0 cảnh báo|Giống bản , không có CSS riêng làm đổi luồng khối|

\---

## 3\. Giải thích vì sao bản C ít vùng hơn bản B và vì sao trình kiểm không giúp chọn

### Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ?

Trong đặc tả ánh xạ trợ năng của html, vai trò vùng điều hướng (landmark) của một số thẻ phụ thuộc vào vị trí lồng ghép trong cây:

* **`<footer>`:** Chỉ tự động trở thành vùng `contentinfo` khi là con trực tiếp của `<body>`.Ở bản C, `<footer>` nằm trong `<main>` nên chỉ được coi là phần chân của nội dung chính, mất vai trò vùng.
* **`<aside>`:** Chỉ tự động trở thành vùng `complementary` khi nằm ngoài các vùng nội dung chính. Ở bản C, `<aside>` bị lồng vào bên trong `<article>`, nên trình duyệt coi đây là phần ghi chú phụ thuộc bài viết thay vì thanh bên bổ trợ của trang, làm mất vai trò vùng `complementary`.

### Vì sao trình kiểm không giúp chọn?

Trình kiểm tra cú pháp W3C chỉ kiểm tra tính đúng cú pháp và quy tắc lồng thẻ hợp lệ theo đặc tả html, không kiểm tra ý nghĩa phục vụ trình đọc màn hình hay mục đích phân vùng của lập trình viên. Cả bản A, bản B và bản C đều hợp lệ về cú pháp html nên đều báo 0 lỗi, 0 cảnh báo, dù khả năng điều hướng qua vùng trợ năng khác nhau rõ rệt.

\---

## 4\. Chọn bản giữ lại và sửa bản C thành ban-c-da-sua.html

* **Bản chọn giữ lại:** **Bản B**, vì hiển thị tương đương ở 390 px nhưng có đầy đủ 5 vùng landmark chuẩn: banner, navigation, main, complementary, contentinfo, giúp thành viên dùng trình đọc màn hình nhảy nhanh tới từng khu vực.
* **Cách sửa bản C thành `ban-c-da-sua.html`:** Chuyển `<aside>`...`</aside>` ra ngoài `<article>` và `<main>`, đồng thời chuyển `<footer>`...`</footer>` ra ngoài `<main>`, đặt sau `</main>` và `</aside>` làm con trực tiếp của `<body>`, giữ nguyên toàn bộ chữ và nội dung bên trong.

