---
lop: 11
chuong: 1
bai: [1, 2, 3, 4, 5, 6, 7]
da_kiem_tra: false
---

# Chương I. Dao động

## Bài 1: Dao động điều hoà
### Khái niệm và định luật
- Dao động cơ là chuyển động qua lại quanh vị trí cân bằng.
- Dao động tuần hoàn là dao động mà sau những khoảng thời gian bằng nhau, vật trở lại vị trí cũ theo hướng cũ.
- Dao động điều hoà là dao động trong đó đồ thị li độ – thời gian của vật là một đường hình sin, được mô tả bằng phương trình hàm cosin (hay sin) của thời gian.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $x = A \cos(\omega t + \varphi)$ | $x$: li độ ($\text{m}$ hoặc $\text{cm}$); $A$: biên độ ($A > 0$); $\omega$: tần số góc ($\text{rad/s}$); $(\omega t + \varphi)$: pha dao động ở thời điểm $t$ ($\text{rad}$); $\varphi$: pha ban đầu ($\text{rad}$) | Dao động điều hoà (với con lắc đơn cần góc lệch cực đại $\alpha_0 \le 10^\circ$) |

### Hiện tượng, ứng dụng thực tế
- Dây đàn ghi ta rung động, chiếc đu đung đưa, pit-tông chuyển động lên xuống trong xilanh động cơ đốt trong, dao động của con lắc đồng hồ, cành cây đu đưa khi gió thổi (không tuần hoàn).

### Dạng bài tập và cách giải
- Xác định biên độ $A$, pha ban đầu $\varphi$, pha dao động và li độ $x$ tại thời điểm $t$ từ phương trình hoặc từ đồ thị li độ – thời gian $(x - t)$.

### Lỗi học sinh hay mắc
- Đặt máy tính ở chế độ độ (DEG) thay vì rađian (RAD) khi tính giá trị $\cos(\omega t + \varphi)$; nhầm lẫn giữa pha dao động $(\omega t + \varphi)$ và pha ban đầu $\varphi$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Trong bản PDF trang 7, kí hiệu $\omega$ và $\varphi$ ở dòng giải thích các hằng số bị mất khi trích xuất văn bản thô (đã đối chiếu xác nhận qua phần "EM ĐÃ HỌC" trang 9).

---

## Bài 2: Mô tả dao động điều hoà
### Khái niệm và định luật
- Mô tả dao động điều hoà thông qua các đại lượng đặc trưng: biên độ, chu kì, tần số, tần số góc, pha ban đầu và độ lệch pha giữa hai dao động điều hoà cùng tần số.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $\omega = 2\pi f = \frac{2\pi}{T}$ | $\omega$: tần số góc ($\text{rad/s}$); $f$: tần số ($\text{Hz}$); $T$: chu kì ($\text{s}$) | Dao động điều hoà |

### Hiện tượng, ứng dụng thực tế
- Xác định chu kì, tần số và độ lệch pha của các hệ dao động điều hoà trong đời sống (như đồng hồ quả lắc).

### Dạng bài tập và cách giải
- Đọc đồ thị $(x-t)$ để xác định biên độ $A$, chu kì $T$, tần số $f$, tần số góc $\omega$, pha ban đầu $\varphi$ và độ lệch pha giữa hai dao động.

### Lỗi học sinh hay mắc
- Nhầm lẫn giữa chu kì $T$ và tần số $f$, hoặc xác định sai dấu của pha ban đầu $\varphi$ khi đọc đồ thị tại $t = 0$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Nội dung chi tiết các trang 10–13 của Bài 2 không hiển thị đầy đủ trong đoạn trích PDF; cần đối chiếu trực tiếp trang 10–13 của SGK để lấy đầy đủ công thức độ lệch pha $\Delta\varphi$.

---

## Bài 3: Vận tốc, gia tốc trong dao động điều hoà
### Khái niệm và định luật
- Trong dao động điều hoà: vận tốc $v$ sớm pha $\frac{\pi}{2}$ so với li độ $x$ và trễ pha $\frac{\pi}{2}$ so với gia tốc $a$.
- Gia tốc $a$ ngược pha so với li độ $x$ và sớm pha $\frac{\pi}{2}$ so với vận tốc $v$.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $v = -\omega A \sin(\omega t + \varphi)$ | $v$: vận tốc tức thời ($\text{m/s}$ hoặc $\text{cm/s}$) | Vật dao động điều hoà |
| $v_{\max} = \omega A$ | $v_{\max}$: tốc độ cực đại ($\text{m/s}$ hoặc $\text{cm/s}$) | Khi vật qua vị trí cân bằng ($x = 0$) |
| $a_{\max} = \omega^2 A$ | $a_{\max}$: gia tốc cực đại ($\text{m/s}^2$ hoặc $\text{cm/s}^2$) | Khi vật ở vị trí biên ($x = \pm A$) |
| $A = \sqrt{x^2 + \frac{v^2}{\omega^2}}$ | $x$: li độ; $v$: vận tốc tại cùng thời điểm | Công thức độc lập thời gian |

### Hiện tượng, ứng dụng thực tế
- Phân tích sự thay đổi vận tốc và gia tốc của con lắc trong từng phần tư chu kì ($\frac{T}{4}$).

### Dạng bài tập và cách giải
- Tính $v_{\max}, a_{\max}$, dùng hệ thức độc lập thời gian tìm biên độ $A$ khi biết $x, v, a$ tại một thời điểm; nhận dạng đồ thị $(x-t)$, $(v-t)$, $(a-t)$.

### Lỗi học sinh hay mắc
- Không đổi đồng nhất đơn vị giữa $x, A$ ($\text{cm}$ sang $\text{m}$) và gia tốc ($\text{m/s}^2$); nhầm lẫn thứ tự sớm pha/trễ pha giữa $x, v, a$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Phần biểu thức tổng quát của gia tốc $a = -\omega^2 x = -\omega^2 A \cos(\omega t + \varphi)$ ở trang 14–15 bị cắt trong đoạn trích PDF; cần kiểm tra lại trang 14–16 của SGK.

---

## Bài 4: Bài tập về dao động điều hoà
### Khái niệm và định luật
- Hệ thống hoá cách sử dụng phương trình dao động, hệ thức độc lập thời gian và đồ thị $(x-t)$, $(v-t)$, $(a-t)$ để xác định các đại lượng đặc trưng của dao động điều hoà.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $\begin{cases} x_0 = A \cos\varphi \\ v_0 = -\omega A \sin\varphi \end{cases}$ | $x_0, v_0$: li độ và vận tốc tại $t = 0$ | Xác định $A$ và $\varphi$ từ điều kiện ban đầu |
| $\tan\varphi = -\frac{v_0}{\omega x_0}$ | $\varphi$: pha ban đầu ($\text{rad}$) | $x_0 \neq 0$, kết hợp dấu của $x_0$ và $v_0$ |

### Hiện tượng, ứng dụng thực tế
- Xác định chu kì, tần số, tần số góc và viết phương trình dao động của đồng hồ quả lắc.

### Dạng bài tập và cách giải
- Cho phương trình $x(t)$ tìm $A, \omega, T, f, \varphi$; cho $x_0, v_0, f$ tìm $A, \varphi, v_{\max}, a_{\max}$; đọc đồ thị phân biệt đường biểu diễn $x(t), v(t), a(t)$ dựa vào quan hệ pha.

### Lỗi học sinh hay mắc
- Dùng $\tan\varphi = -\frac{v_0}{\omega x_0}$ nhưng quên xét dấu của $\sin\varphi$ (từ dấu $v_0$) và $\cos\varphi$ (từ dấu $x_0$) để chọn đúng góc $\varphi$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Trong bản PDF trang 17, biểu thức $\tan\varphi = -\frac{v_0}{\omega x_0}$ bị OCR đọc nhầm $\omega$ thành $6$ (`6x_0`).

---

## Bài 5: Động năng. Thế năng. Sự chuyển hoá năng lượng trong dao động điều hoà
### Khái niệm và định luật
- Trong dao động điều hoà, có sự chuyển hoá qua lại giữa động năng và thế năng của vật; cơ năng (tổng động năng và thế năng) được bảo toàn.
- Khi vật đi từ vị trí cân bằng tới vị trí biên, động năng giảm từ cực đại về $0$ và thế năng tăng từ $0$ đến cực đại; khi đi từ biên về cân bằng thì ngược lại.
- Đồ thị $W_d(x)$ là parabol bề lõm hướng xuống; đồ thị $W_t(x)$ là parabol bề lõm hướng lên.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $W_d = \frac{1}{2}mv^2 = \frac{1}{2}m\omega^2(A^2 - x^2)$ | $W_d$: động năng ($\text{J}$); $m$: khối lượng ($\text{kg}$); $v$: vận tốc ($\text{m/s}$) | Vật dao động điều hoà |
| $W_t = \frac{1}{2}m\omega^2 x^2$ | $W_t$: thế năng ($\text{J}$); $x$: li độ ($\text{m}$) | Vật dao động điều hoà, mốc thế năng ở vị trí cân bằng |
| $W = W_d + W_t = \frac{1}{2}m\omega^2 A^2 = \text{hằng số}$ | $W$: cơ năng ($\text{J}$) | Bỏ qua ma sát |
| $T = 2\pi\sqrt{\frac{m}{k}}$ | $T$: chu kì ($\text{s}$); $m$: khối lượng ($\text{kg}$); $k$: độ cứng ($\text{N/m}$) | Con lắc lò xo dao động điều hoà |
| $T = 2\pi\sqrt{\frac{l}{g}}$ | $l$: chiều dài dây ($\text{m}$); $g$: gia tốc rơi tự do ($\text{m/s}^2$) | Con lắc đơn dao động với góc lệch nhỏ ($\alpha \le 10^\circ$) |

### Hiện tượng, ứng dụng thực tế
- Phân tích sự chuyển hoá động năng và thế năng trong dao động của con lắc lò xo, con lắc đơn, xích đu.

### Dạng bài tập và cách giải
- Tính $W_d, W_t, W$; tính chu kì con lắc lò xo, con lắc đơn; phân tích đồ thị năng lượng theo li độ $x$ hoặc thời gian $t$.

### Lỗi học sinh hay mắc
- Quên đổi $m$ từ gam sang $\text{kg}$, $x$ và $A$ từ $\text{cm}$ sang $\text{m}$, $v$ từ $\text{cm/s}$ sang $\text{m/s}$ trước khi tính năng lượng ra jun ($\text{J}$).

### Chỗ đọc không rõ, cần kiểm tra lại
- Không có lỗi đọc ở các công thức tổng kết trang 22–23.

---

## Bài 6: Dao động tắt dần. Dao động cưỡng bức. Hiện tượng cộng hưởng
### Khái niệm và định luật
- Dao động tự do là dao động của hệ với biên độ và tần số riêng ($f_0$) không đổi, chỉ phụ thuộc đặc tính của hệ.
- Dao động tắt dần là dao động có biên độ giảm dần theo thời gian; nguyên nhân do lực ma sát và lực cản của môi trường.
- Dao động cưỡng bức là dao động chịu tác dụng của ngoại lực cưỡng bức tuần hoàn; có biên độ không đổi và tần số bằng tần số của lực cưỡng bức.
- Hiện tượng cộng hưởng là hiện tượng biên độ dao động cưỡng bức tăng đến giá trị cực đại khi tần số $f$ của lực cưỡng bức tiến đến bằng tần số riêng $f_0$ của hệ dao động.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $f = f_0$ | $f$: tần số ngoại lực cưỡng bức ($\text{Hz}$); $f_0$: tần số riêng ($\text{Hz}$) | Điều kiện xảy ra cộng hưởng |

### Hiện tượng, ứng dụng thực tế
- Đẩy nhẹ định kì cho xích đu tiếp tục dao động; con lắc treo trên toa xe lửa dao động mạnh nhất khi bánh xe qua chỗ nối thanh ray với chu kì bằng chu kì riêng của con lắc; đánh giá cộng hưởng có lợi (nhạc cụ, mạch thu sóng) hay có hại (rung lắc cầu, toà nhà).

### Dạng bài tập và cách giải
- Tính phần năng lượng mất đi sau một chu kì khi biên độ giảm $p\%$ ($W \propto A^2$); tính tốc độ tàu để xảy ra cộng hưởng ($v = \frac{L}{T_0}$ với $L$ là chiều dài thanh ray).

### Lỗi học sinh hay mắc
- Cho rằng dao động cưỡng bức có tần số bằng tần số riêng $f_0$ (thực tế luôn bằng tần số ngoại lực $f$); nhầm lẫn phần trăm giảm biên độ với phần trăm giảm cơ năng.

### Chỗ đọc không rõ, cần kiểm tra lại
- Phần ví dụ chi tiết về dao động cưỡng bức và cộng hưởng có lợi/có hại ở trang 25–26 không hiển thị hết trong đoạn trích.

---

## Bài 7: Bài tập về sự chuyển hoá năng lượng trong dao động điều hoà
### Khái niệm và định luật
- Vận dụng định luật bảo toàn cơ năng $W = W_d + W_t = \text{hằng số}$ để tìm li độ, tốc độ, thế năng, động năng tại các vị trí trên quỹ đạo hoặc từ đồ thị năng lượng.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $W_t = mgl(1 - \cos\alpha) \approx mgl\frac{\alpha^2}{2}$ | $m$: khối lượng ($\text{kg}$); $l$: chiều dài dây ($\text{m}$); $\alpha$: li độ góc ($\text{rad}$) | Con lắc đơn dao động điều hoà ($\alpha_0 \le 10^\circ$) |
| $W_d \approx mgl\left(\frac{\alpha_0^2}{2} - \frac{\alpha^2}{2}\right)$ | $\alpha_0$: biên độ góc ($\text{rad}$) | Con lắc đơn dao động điều hoà |
| $W_t = W - W_d = \frac{m}{2}(\omega^2 A^2 - v^2)$ | Các đại lượng trong hệ SI | Vật dao động điều hoà |

### Hiện tượng, ứng dụng thực tế
- Nguyên tắc hoạt động của máy đo địa chấn đơn giản gồm lò xo, vật nặng gắn bút dạ ghi đồ thị lên cuộn giấy quay đều.

### Dạng bài tập và cách giải
- Tìm li độ hoặc li độ góc khi $W_d = n W_t$ (như $W_d = W_t \Rightarrow \alpha = \pm \frac{\alpha_0}{\sqrt{2}}$); đọc giá trị giao điểm $W_d = W_t$ trên đồ thị $(W - x)$ để suy ra cơ năng $W_0 = 2W_t$.

### Lỗi học sinh hay mắc
- Thay góc $\alpha$ bằng đơn vị độ thay vì rađian ($\text{rad}$) vào công thức gần đúng $\frac{\alpha^2}{2}$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Phần cuối bài tập luyện tập trang 29–30 không hiển thị đầy đủ trong đoạn trích.
