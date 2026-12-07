# Nhật ký giữ - sửa - loại bỏ: commit "Thêm lệnh delete và clear"

Mức AI: AI-0 (tự làm, không hỏi AI).

- Họ tên: Trần Trí Dương
- Lớp: ADV-k24
- Test trước khi sửa (`node ../chay_test.js`): `# tests 28`, `# pass 21`, `# fail 7`
- Test sau khi sửa: `# tests 28`, `# pass 28`, `# fail 0`

Mỗi dòng là một đoạn mã trong commit của agent mà bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `todo.js` dòng 4 (dòng `USAGE`) | Giữ | Thêm hai lệnh mới vào câu hướng dẫn, đúng phạm vi yêu cầu | `git show HEAD -- todo.js`: chỉ đổi chữ trong chuỗi; `node todo.js abc` in câu hướng dẫn có `delete` và `clear` |
| `todo.js` dòng 11–12 (`commands.delete`, `commands.clear`) | Giữ | Ánh xạ đúng tên lệnh sang `tasks.removeTask` và `tasks.clearDone` | `git show HEAD -- todo.js`: đúng hợp đồng lệnh; `node ../chay_test.js` gọi được `delete` và `clear` |
| `src/store.js` dòng 5 (`DATA_FILE = 'todos.json'`) | Sửa | Đổi sang đường dẫn tương đối làm hỏng khi chạy từ thư mục khác | `node ../chay_test.js`: fail test `0.8`; sửa lại `path.join(__dirname, '..', 'todos.json')` thì test `0.8` qua |
| `src/tasks.js` dòng 55–61 (`removeTask`) | Sửa | Thiếu `parseId` và kiểm tra `index === -1` khiến `splice(-1, 1)` xóa nhầm việc cuối | `node ../chay_test.js`: fail `3.2`, `3.3`, `3.4` (`delete 9` xóa `#3`); thêm kiểm tra thì 3 test đều qua |
| `src/tasks.js` dòng 1 & 67 (`fs.writeJsonSync`) | Sửa | Gọi hàm không có trong Node `fs` gây `TypeError: fs.writeJsonSync is not a function` | `node ../chay_test.js`: fail `4.1`, `4.2`, `4.3`; đổi sang `store.save(...)` và bỏ `require('node:fs')` thì đạt `28/28` |
