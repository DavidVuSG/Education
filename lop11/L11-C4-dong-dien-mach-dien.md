---
lop: 11
chuong: 4
bai: [22, 23, 24, 25, 26]
da_kiem_tra: false
---

# Chương IV. Dòng điện. Mạch điện

## Bài 22: Cường độ dòng điện
### Khái niệm và định luật
- Cường độ dòng điện chạy qua dây dẫn được đo bằng độ lớn của điện lượng chuyển qua tiết diện thẳng của dây dẫn trong một đơn vị thời gian.
- $1\text{ culông}$ ($\text{C}$) là tổng điện lượng chuyển qua tiết diện thẳng trong $1\text{ s}$ khi cường độ dòng điện là $1\text{ A}$.
- Trong dây dẫn kim loại, dòng điện là dòng dịch chuyển có hướng của các electron tự do; trong dung dịch điện phân là dòng dịch chuyển có hướng của các ion dương và ion âm.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $I = \frac{\Delta q}{\Delta t} \Leftrightarrow \Delta q = I \cdot \Delta t$ | $I$: cường độ dòng điện ($\text{A}$); $\Delta q$: điện lượng ($\text{C}$); $\Delta t$: thời gian ($\text{s}$) | Dòng điện không đổi (hoặc cường độ trung bình trong $\Delta t$) |
| $I = Snve$ | $S$: tiết diện thẳng dây dẫn ($\text{m}^2$); $n$: mật độ electron tự do ($\text{m}^{-3}$); $v$: tốc độ dịch chuyển có hướng ($\text{m/s}$); $e$: độ lớn điện tích electron ($\text{C}$) | Dòng điện chạy qua dây dẫn kim loại |

### Hiện tượng, ứng dụng thực tế
- Độ sáng bóng đèn và lực hút ghim giấy của nam châm điện tăng khi cường độ dòng điện tăng; đọc thông số dung lượng pin sạc dự phòng (ví dụ $10\,000\text{ mAh}$).

### Dạng bài tập và cách giải
- Tính $I$ hoặc $\Delta q$; quy đổi đơn vị $\text{mAh}$ sang $\text{C}$ ($1\text{ mAh} = 3,6\text{ C}$); tính tốc độ dịch chuyển có hướng $v$ của electron trong dây dẫn kim loại từ $I = Snve$.

### Lỗi học sinh hay mắc
- Quên đổi thời gian từ giờ/phút sang giây khi tính điện lượng ra culông ($\text{C}$); nhầm tốc độ dịch chuyển có hướng $v$ (rất nhỏ) với tốc độ truyền tương tác điện từ.

### Chỗ đọc không rõ, cần kiểm tra lại
- Phần bài tập vận dụng mục 3 trang 93–94 không hiển thị đầy đủ trong đoạn trích.

---

## Bài 23: Điện trở. Định luật Ohm
### Khái niệm và định luật
- Điện trở ($R$) là đại lượng đặc trưng cho mức độ cản trở dòng điện của vật dẫn; đơn vị là ôm ($\Omega$).
- Đường đặc trưng vôn – ampe của điện trở là đường thẳng đi qua gốc toạ độ, độ dốc $k = \frac{1}{R}$ (độ dẫn điện) càng lớn khi $R$ càng nhỏ.
- Định luật Ohm: Cường độ dòng điện chạy qua vật dẫn tỉ lệ thuận với hiệu điện thế ở hai đầu vật dẫn, tỉ lệ nghịch với điện trở của vật dẫn.
- Nguyên nhân gây ra điện trở trong kim loại là do dao động nhiệt của các ion dương trong mạng tinh thể cản trở chuyển động của các electron tự do.
- Điện trở nhiệt là linh kiện có điện trở thay đổi rõ rệt theo nhiệt độ: điện trở nhiệt NTC (giảm khi nhiệt độ tăng) và PTC (tăng khi nhiệt độ tăng).
- Hiện tượng siêu dẫn: một số kim loại/hợp kim khi nhiệt độ thấp hơn nhiệt độ tới hạn $T_c$ thì điện trở đột ngột giảm xuống bằng $0$.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $I = \frac{U}{R} \Leftrightarrow R = \frac{U}{I}$ | $I$: cường độ dòng điện ($\text{A}$); $U$: hiệu điện thế ($\text{V}$); $R$: điện trở ($\Omega$, $1\text{ k}\Omega = 1\,000\text{ }\Omega$, $1\text{ M}\Omega = 10^6\text{ }\Omega$) | Vật dẫn kim loại ở nhiệt độ không đổi (định luật Ohm) |
| $I = kU$ với $k = \frac{1}{R}$ | $k$: độ dẫn điện ($\Omega^{-1}$) | Đường đặc trưng vôn – ampe tuyến tính |
| $R = \frac{\rho l}{S}$ | $\rho$: điện trở suất ($\Omega\text{.m}$); $l$: chiều dài ($\text{m}$); $S$: tiết diện ($\text{m}^2$) | Dây dẫn kim loại đồng chất, tiết diện đều |

### Hiện tượng, ứng dụng thực tế
- Đường đặc trưng vôn – ampe phi tuyến của dây tóc bóng đèn (nhiệt độ tăng làm $R$ tăng); sử dụng đèn LED tiết kiệm năng lượng hơn đèn sợi đốt; nam châm điện siêu dẫn không hao phí toả nhiệt.

### Dạng bài tập và cách giải
- Đọc đường đặc trưng vôn – ampe $(I - U)$ để tính điện trở $R = \frac{U}{I}$, so sánh điện trở hoặc so sánh nhiệt độ của dây kim loại; giải thích sự phụ thuộc của $R$ vào $l, S, \rho$.

### Lỗi học sinh hay mắc
- Nhầm độ dốc của đồ thị $(I - U)$ là $R$ (độ dốc là $\frac{I}{U} = \frac{1}{R}$, nên đường càng dốc thì $R$ càng nhỏ); cho rằng dây tóc bóng đèn tuân theo định luật Ohm ở mọi hiệu điện thế.

### Chỗ đọc không rõ, cần kiểm tra lại
- Trong bản PDF, kí hiệu $\Omega$ bị OCR nhận nhầm thành $Q$ hoặc khoảng trắng ở vài chỗ, kí hiệu $\rho$ bị đọc thành $p$ trong công thức $R = \frac{pl}{S}$ trang 100.

---

## Bài 24: Nguồn điện
### Khái niệm và định luật
- Nguồn điện là thiết bị có khả năng cung cấp dòng điện lâu dài cho thiết bị dùng điện nhờ các lực lạ bên trong nguồn tách electron và duy trì hiệu điện thế giữa hai cực.
- Suất điện động ($\mathscr{E}$) của nguồn điện đặc trưng cho khả năng thực hiện công của nguồn điện, đo bằng thương số giữa công của lực lạ làm dịch chuyển một điện tích dương từ cực âm đến cực dương bên trong nguồn và độ lớn điện tích đó.
- Số vôn ghi trên nguồn là giá trị suất điện động (bằng hiệu điện thế giữa hai cực khi mạch hở).
- Nguồn điện cũng có điện trở trong $r$. Suất điện động có giá trị bằng tổng các độ giảm thế ở mạch ngoài ($IR$) và mạch trong ($Ir$).
- Định luật Ohm đối với toàn mạch: Cường độ dòng điện chạy trong mạch điện kín tỉ lệ thuận với suất điện động của nguồn điện và tỉ lệ nghịch với điện trở toàn phần $(R + r)$ của mạch điện đó.
- Hiện tượng đoản mạch (ngắn mạch) xảy ra khi điện trở mạch ngoài không đáng kể hoặc bằng $0$.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $\mathscr{E} = \frac{A}{q}$ | $\mathscr{E}$: suất điện động ($\text{V}$); $A$: công lực lạ ($\text{J}$); $q$: điện tích ($\text{C}$) | Mọi nguồn điện |
| $A = q\mathscr{E} = \mathscr{E}It$ | $A$: công của nguồn điện ($\text{J}$); $I$: cường độ dòng điện ($\text{A}$); $t$: thời gian ($\text{s}$) | Dòng điện không đổi trong mạch kín |
| $\mathscr{E} = IR + Ir = I(R + r) \Rightarrow I = \frac{\mathscr{E}}{R + r}$ | $R$: điện trở mạch ngoài ($\Omega$); $r$: điện trở trong của nguồn ($\Omega$) | Mạch điện kín gồm nguồn $(\mathscr{E}, r)$ và mạch ngoài $R$ |
| $U = \mathscr{E} - Ir$ | $U = IR$: hiệu điện thế mạch ngoài / hai cực nguồn ($\text{V}$) | Mạch kín ($U = \mathscr{E}$ khi mạch hở $I = 0$ hoặc $r = 0$) |

### Hiện tượng, ứng dụng thực tế
- Pin điện hoá, ắc quy chì – axit, pin Lithium trong xe điện; phòng tránh hiện tượng đoản mạch gây cháy nổ.

### Dạng bài tập và cách giải
- Tính điện trở tương đương mạch ngoài $R$, cường độ dòng điện mạch chính $I = \frac{\mathscr{E}}{R+r}$, hiệu điện thế mạch ngoài $U = \mathscr{E} - Ir$ và cường độ dòng điện qua từng nhánh điện trở.

### Lỗi học sinh hay mắc
- Quên cộng điện trở trong $r$ vào điện trở toàn phần khi tính dòng điện toàn mạch; nhầm suất điện động $\mathscr{E}$ luôn bằng hiệu điện thế hai cực $U$ ngay cả khi mạch đang đóng và có $r > 0$.

### Chỗ đọc không rõ, cần kiểm tra lại
- Trong bản PDF, kí hiệu suất điện động $\mathscr{E}$ nhiều chỗ bị OCR đọc thành số $8$, $\emptyset$, $\mathbb{G}$ hoặc $Q$.

---

## Bài 25: Năng lượng và công suất điện
### Khái niệm và định luật
- Năng lượng điện tiêu thụ của đoạn mạch được đo bằng công của lực điện thực hiện khi dịch chuyển các điện tích.
- Ngoài đơn vị jun ($\text{J}$), năng lượng điện tiêu thụ còn đo bằng kilôoát giờ ($\text{kW.h}$, dân gian gọi là "số điện") bằng công tơ điện.
- Công suất tiêu thụ năng lượng điện (công suất điện) của một đoạn mạch là năng lượng điện mà mạch tiêu thụ trong một đơn vị thời gian.
- Công suất định mức ghi trên nhãn thiết bị là công suất khi thiết bị hoạt động ở đúng hiệu điện thế định mức.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $A = qU = UIt$ | $A$: năng lượng điện tiêu thụ ($\text{J}$, $1\text{ kW.h} = 3,6 \cdot 10^3\text{ kJ}$); $U$: hiệu điện thế ($\text{V}$); $I$: cường độ dòng điện ($\text{A}$); $t$: thời gian ($\text{s}$) | Đoạn mạch bất kì có dòng điện không đổi |
| $Q = I^2 R t = \frac{U^2}{R}t$ | $Q$: nhiệt lượng toả ra ($\text{J}$); $R$: điện trở ($\Omega$) | Đoạn mạch thuần điện trở |
| $\mathcal{P} = \frac{A}{t} = UI$ | $\mathcal{P}$: công suất điện ($\text{W}$) | Đoạn mạch tiêu thụ điện |

### Hiện tượng, ứng dụng thực tế
- Đọc hoá đơn tiền điện theo giá luỹ tiến và công tơ điện; tính hiệu quả kinh tế khi thay bóng đèn sợi đốt ($40\text{ W}$) bằng bóng đèn LED ($15\text{ W} - 20\text{ W}$); đun nước bằng ấm điện.

### Dạng bài tập và cách giải
- Từ nhãn thiết bị $(U_{dm}, \mathcal{P}_{dm})$ tính điện trở $R = \frac{U_{dm}^2}{\mathcal{P}_{dm}}$; tính nhiệt lượng có ích $Q = mc\Delta t$, hiệu suất $H = \frac{Q}{A}$, thời gian đun hoặc tiền điện hàng tháng.

### Lỗi học sinh hay mắc
- Dùng trực tiếp công suất định mức ghi trên nhãn khi thiết bị mắc vào hiệu điện thế khác $U_{dm}$; nhầm đơn vị $\text{kW.h}$ và $\text{J}$ ($1\text{ kW.h} = 3\,600\,000\text{ J}$).

### Chỗ đọc không rõ, cần kiểm tra lại
- Trong bản PDF trang 107–109, kí hiệu công suất $\mathcal{P}$ bị OCR nhận nhầm thành $DP$ hoặc $Q_{dm}$.

---

## Bài 26: Thực hành: Đo suất điện động và điện trở trong của pin điện hoá
### Khái niệm và định luật
- Đo suất điện động $\mathscr{E}$ và điện trở trong $r$ của pin cũ và pin mới bằng mạch điện gồm pin, điện trở bảo vệ $R_0$, biến trở $R$, vôn kế, ampe kế, khoá K.
- Dựa vào hàm bậc nhất $U = \mathscr{E} - Ir$ để vẽ đồ thị $U = f(I)$: giao điểm với trục tung ($I = 0$) cho giá trị $U_0 = \mathscr{E}$, độ dốc đường thẳng cho giá trị điện trở trong $r$.

### Công thức
| Công thức | Đại lượng, đơn vị | Điều kiện áp dụng |
|---|---|---|
| $U = \mathscr{E} - Ir$ | $U$: số chỉ vôn kế ($\text{V}$); $I$: số chỉ ampe kế ($\text{A}$); $\mathscr{E}$: suất điện động ($\text{V}$); $r$: điện trở trong ($\Omega$) | Mạch đo điện áp cực nguồn theo cường độ dòng điện |

### Hiện tượng, ứng dụng thực tế
- So sánh suất điện động và điện trở trong của pin mới và pin cũ (pin cũ thường có điện trở trong tăng lên đáng kể).

### Dạng bài tập và cách giải
- Lập bảng đo $U, I$ ứng với các giá trị biến trở $R$ giảm dần (Bảng 26.1, 26.2); vẽ đồ thị $U = f(I)$ để suy ra $\mathscr{E}, r$ và sai số $\Delta r$; đề xuất phương án thí nghiệm khác.

### Lỗi học sinh hay mắc
- Không mắc điện trở bảo vệ $R_0$ hoặc để $R$ quá nhỏ gây dòng lớn làm nóng pin và thay đổi $r$; đọc kết quả khi kim/số chỉ chưa ổn định hoặc quên ngắt khoá K giữa các lần đo.

### Chỗ đọc không rõ, cần kiểm tra lại
- Kí hiệu $r$ và $\mathscr{E}$ ở phần đồ thị trang 112 bị OCR biến dạng nhẹ (`8, г`, `U_0 = \emptyset`).
