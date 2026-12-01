# K5 · Track 1 · Day 17 — Nhóm GojoSatoru

Danh sách thành viên: xem [TEAM.md](TEAM.md). Interview Record của từng người: thư mục [interview/](interview/).

---

## 1. Case đã chọn

**Case 5: Ghi chú, gom việc từ ghi chú** (solution directive được giao, chưa phải problem)

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. tìm những câu có dạng việc cần làm, 2. đoán hạn chót nếu ghi chú có nhắc ngày giờ, 3. gom thành danh sách việc cần làm xếp theo hạn, 4. đặt nhắc việc cho từng mục.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Mỗi tối, tự chạy |
| Input | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày |
| AI action | Nhận ra việc cần làm và đoán hạn |
| Output | Danh sách việc có hạn, kèm nhắc việc |
| User control | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

**Người phù hợp để phỏng vấn:** trong bảy ngày gần đây đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại.

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

> Chuỗi: **Solution → Change → Actor → Situation & Job → Pain → Evidence**. Mọi nội dung ở đây là hypothesis, chưa phải fact về user.

### 2.1 Solution: gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):** Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm những câu có dạng việc cần làm, đoán hạn chót nếu ghi chú có nhắc ngày giờ, gom thành danh sách việc cần làm xếp theo hạn, và đặt nhắc việc cho từng mục.

**Capability trung tính (không dùng tên feature / AI / giao diện):** …

### 2.2 Change: chuỗi thay đổi được kỳ vọng

Solution → … → … → Outcome

1. …
2. …
3. …

### 2.3 Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| | | | |
| | | | |

**Actor nhóm chọn để điều tra trước:** …
**Vì sao chọn nhánh này thay vì actor khác:** …

### 2.4 Situation & Job

Tình huống bắt đầu → User muốn hoàn thành việc gì → Hiện tại họ làm như thế nào → Điểm bắt đầu gặp vướng mắc

**Situation & Job:** Khi [tình huống/trigger], [actor] đang cố [việc cần hoàn thành] bằng cách [cách họ đang làm hiện tại].
…

**JTBD Hypothesis:** Khi [situation], tôi muốn [progress], để có thể [desired outcome].
…

### 2.5 Pain: hai cách giải thích cạnh tranh

> Pain là barrier + consequence, **không phải** sự vắng mặt của feature.

**Pain Hypothesis A:** Khi [situation], [actor] gặp khó khăn trong việc [job] vì [barrier], dẫn đến [consequence].
…

**Pain Hypothesis B (cạnh tranh):** Khi [situation], [actor] gặp khó khăn trong việc [job] vì [barrier], dẫn đến [consequence].
…

**Giả thuyết chọn điều tra trước:** A / B · **Lý do:** …

### 2.6 Evidence: điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ / bác bỏ |
|---|---|---|
| Situation có thật | | |
| Pain có ý nghĩa | | |
| Workaround tồn tại | | |
| Consequence tồn tại | | |
| Pattern có lặp | | |

### 2.7 Chốt Problem Hypothesis

**Problem Hypothesis mang sang Chặng 2:** …

**Điều gì phải đúng để giả thuyết đứng vững:** …

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:** …

> Kết quả buổi này **chưa phải validated**: chỉ là vài cuộc phỏng vấn thực hành.

### 2.8 Solution Parking Lot

> Ít nhất 5 hướng, trong đó ít nhất 1 hướng **không dùng AI**. Không đem vào phỏng vấn. Là đầu vào cho lab ngày 19.

| # | Hướng giải quyết có thể có | AI / Không AI |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

## 3. Conversation Guide (phiên bản cuối, đã sửa sau phỏng vấn)

> Hỏi về **quá khứ**, hành vi cụ thể. Không hỏi "bạn có muốn / có dùng không". Không làm lộ solution.

**Big 3: điều nhóm cần học** (mỗi câu nối với một phần của hypothesis)
1. …
2. …
3. …

**Mở đầu & xin consent ghi âm**
- …

**Câu hỏi chính**

| # | Câu hỏi | Nối với Big 3 / hypothesis | Câu đào sâu (follow-up) |
|---|---|---|---|
| 1 | Lần gần nhất bạn … là khi nào? Kể lại cho mình nghe được không? | Big 1 | Lúc đó bạn đã làm gì tiếp? Vì sao? |
| 2 | | | |
| 3 | | | |

**Kết thúc**
- …

### Changelog: guide đã sửa gì sau phỏng vấn

| Trước | Sau | Vì sao (trải nghiệm phỏng vấn nào dẫn tới) |
|---|---|---|
| | | |

## 4. Practice Reflection

### Đinh Hoàng Phong — 04090
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** …
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** …
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** …

### Trịnh Gia Huy — 03924
1. …
2. …
3. …

## 5. AI Support Log

| Ai dùng | Dùng AI để làm gì | Điểm sai / hời hợt của AI | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Đinh Hoàng Phong | Dựng khung repo và template trống (Claude Code) | Không tạo nội dung bài. | n/a |
| Đinh Hoàng Phong | Chặng 1: AI đặt câu hỏi gợi mở cho Bước 1 (Phong tự trả lời), sau đó soạn nháp Bước 2–6 và Parking lot theo yêu cầu của Phong, dựa trên actor, nhánh pain và workaround Phong đã chọn | AI ráp câu capability v2 và ghi nhầm "đã xác nhận" khi Phong chưa xác nhận | Đã sửa nhãn. Phong cần tự rà lại nháp Bước 2–6 trước khi đưa ra nhóm |
| | | | |

---

## Checklist trước khi nộp (hạn 23:59 ngày 1/12)

- [ ] Repo đúng tên `K5-Track1-Day17-GojoSatoru`
- [ ] TEAM.md đủ họ tên + mã học viên cả nhóm
- [ ] README.md đủ 5 phần
- [ ] Mỗi thành viên có `interview/<MãHV>-notes.md` (lượt mình làm interviewer)
- [ ] Bản ghi `interview/<MãHV>-recording.m4a|mp3|mp4` hoặc `interview/<MãHV>-recording-link.md`, mở được với GV/TA, không để công khai
- [ ] Người được phỏng vấn đã đồng ý ghi lại
- [ ] Conversation Guide không lộ solution và đã được sửa sau phỏng vấn
- [ ] Mỗi thành viên dán link repo vào bài Lab Submission
