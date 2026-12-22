## 1. Vị trí và điểm tựa

- **Phần đầu trang (`header`)**:
  - `position`: `sticky` (kèm `top: 0`, `z-index: 10`).
  - Điểm tựa: Dính theo **khung nhìn** khi cuộn (trong phạm vi vùng chứa cha gần nhất của nó là `body`).
- **Nhãn "Món mới" (`.new-tag`)**:
  - `position`: `absolute` (kèm `top: 0.75rem`, `right: 0.75rem`, `margin: 0`).
  - Điểm tựa: Phần tử cha gần nhất được định vị (`position` khác `static`), ở đây là thẻ món **`.menu-item`** (đã đặt `position: relative`).
- **Nút "Gọi đặt bàn" (`.call-button`)**:
  - `position`: `fixed` (kèm `right: 1rem`, `bottom: 1rem`, `z-index: 20`).
  - Điểm tựa: **Khung nhìn (viewport)** của trình duyệt.

## 2. Vì sao bỏ `z-index` của nút thì nút bị thẻ món đè dù là `fixed`?

- Khi hai phần tử đều được định vị (`position` khác `static` — nút `.call-button` là `fixed`, thẻ món `.menu-item` là `relative`) và đều không khai báo `z-index` (hoặc đều để `auto`), trình duyệt sẽ xếp chồng chúng theo **thứ tự xuất hiện trong mã HTML**. Phần tử nào đứng sau sẽ nằm đè lên phần tử đứng trước.

- Trong tệp `index.html`, thẻ `<a class="call-button">` đứng **trước** `<main>` (nơi chứa các thẻ `<article class="menu-item">`). Vì vậy, nếu bỏ `z-index` của nút, các thẻ `.menu-item` xuất hiện sau sẽ được vẽ đè lên nút khi cuộn qua. Việc đặt `z-index: 20` cho `.call-button` giúp nút luôn nằm trên các thẻ món và thanh `header`.