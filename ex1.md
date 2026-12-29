# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Lê Thanh Tùng
Lớp: HN-KS24-CNTT3

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Error: Cannot find module '../src/utils/text'` | giữ nguyên | Quên đổi về chữ thường, quên bỏ dấu hoặc quên đổi đ thành d (test 1); ô rỗng trả `null` hay ném lỗi thay vì `""` (test 2) |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` (dòng 7) | Thêm dấu `)` còn thiếu ở cuối `assert.equal` của test 1 | Chỉ dùng `normalize('NFD')` mà không đổi riêng đ thành d (cả hai test); chỉ đổi `đ` mà quên `Đ` khi chưa hạ chữ thường (test 1) |
| c-real-titles | Đỏ sai lý do | `Error: Cannot find module '../data/task.json'` | Sửa đường dẫn `../data/task.json` thành `../data/tasks.json` | Không bỏ dấu, không hạ chữ thường hoặc không đổi đ thành d trên tên việc thật: việc #1 không ra `duyet giao dien man hinh dang nhap`, việc #4 không ra `dat phong hop tang 3` |
| d-spaces | Xanh khi chưa có code | `pass 2`, `fail 0` khi chưa có `src/utils/text.js`, vì test gọi `cleanTitle` là hàm đã có sẵn | Require và gọi `foldText` thay cho `cleanTitle`; kết quả mong đợi đổi thành `'dang nhap'` (tiêu chí 5) và `''` (tiêu chí 6) | Không gộp khoảng trắng ở giữa hoặc chỉ `trim()` hai đầu (test 1); chuỗi chỉ có khoảng trắng trả `null`, ném lỗi hoặc giữ nguyên khoảng trắng thay vì `""` (test 2) |
| e-no-diacritics | Đỏ đúng lý do | `Error: Cannot find module '../src/utils/text'` | Thay `console.log` và `assert.ok` bằng `assert.equal` với giá trị viết tay `'sua loi dang nhap'` và `'viet huong dan'` | Không bỏ dấu hoặc không hạ chữ thường (cả hai test); không đổi đ thành d (test 1) |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì nó đỏ chỉ do thiếu tệp code; khi có `src/utils/text.js` rồi thì test 1 không có assert nên luôn xanh miễn hàm không ném lỗi, còn `assert.ok` ở test 2 xanh với mọi chuỗi khác rỗng, kể cả khi `foldText` trả nguyên chữ có dấu, nên test không bắt được code sai.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
