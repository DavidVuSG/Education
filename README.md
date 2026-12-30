# Education

Kho ghi chú Vật lý THPT (bộ "Kết nối tri thức với cuộc sống") dạng Markdown, để giáo viên và AI cùng dùng.

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `lop10/`, `lop11/`, `lop12/` | Tổng hợp kiến thức, mỗi chương một file: `L10-C5-dong-luong.md` |
| `bai-tap/` | Bài tập soạn từ ghi chú: `L10-C5-bai-tap-01.md` |
| `ghi-chu/` | Ghi chú giảng dạy |
| `hoa/lop10/` | Hóa học, mỗi chương một file: `H10-C1-cau-tao-nguyen-tu.md` |

Tên file không dấu, nối bằng gạch ngang.

## Mẫu file chương

```markdown
---
lop: 10
chuong: 5
bai: []
da_kiem_tra: false
---
# Tên chương
## Bài ...: tên
### Khái niệm và định luật
### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
### Hiện tượng, ứng dụng thực tế
### Dạng bài tập và cách giải
### Lỗi học sinh hay mắc
### Chỗ đọc không rõ, cần kiểm tra lại
```

Công thức viết LaTeX giữa `$...$`.

## Quy tắc cho AI

- Đọc file chương liên quan trước khi soạn bài tập hoặc ghi chú.
- `da_kiem_tra: false` nghĩa là chưa đối chiếu với SGK: báo cho người dùng khi dùng file đó.
- Bài tự soạn gắn nhãn `[Tự soạn]`, đáp án và lời giải để cuối file. Kiến thức ngoài ghi chú gắn nhãn `[Ngoài SGK]`.
- Không đưa file PDF sách giáo khoa lên kho.
- File "Toàn Tập" ở thư mục gốc là bản xuất thô (còn thừa dấu `\`): đọc file chương trong `lop10/` thay cho nó.

## Thêm ghi chú mới

1. Đặt file xuất từ NotebookLM, mỗi chương một file (`L11-C1.md`), vào `_moi/` trên máy (không đưa lên GitHub).
2. AI xử lý khi được bảo "push": bỏ dấu `\` thừa, đổi tên đầy đủ, thêm phần đầu file theo mẫu, kiểm tra thiếu bài, chuyển vào `lopXX/`, commit và push.
3. File thô đã xử lý chuyển vào `_moi/da-xong/`, không xóa.
- Được tham khảo sách nước ngoài (ưu tiên OpenStax) để giảng lý thuyết: diễn đạt lại, ghi nguồn bằng nhãn `[Tham khảo: tên sách, chương]`; khác với SGK thì theo SGK.
