# Education

Kho ghi chú Vật lý THPT (bộ "Kết nối tri thức với cuộc sống") dạng Markdown, để giáo viên và AI cùng dùng.

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `lop10/`, `lop11/`, `lop12/` | Tổng hợp kiến thức, mỗi chương một file: `L10-C5-dong-luong.md` |
| `bai-tap/` | Bài tập soạn từ ghi chú: `L10-C5-bai-tap-01.md` |
| `ghi-chu/` | Ghi chú giảng dạy |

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
