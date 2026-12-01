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

> Đi đủ chuỗi Solution → Evidence. Giả thuyết phải cụ thể và **có thể bị bác bỏ**. Pain không được chứa tên feature.

| Bước | Nội dung |
|---|---|
| Solution (ý tưởng ban đầu) | |
| Actor (ai cụ thể) | |
| Situation (khi nào, ở đâu, trong hoàn cảnh nào) | |
| Pain (khó khăn, không nhắc feature) | |
| Current workaround (hiện họ đang xử lý ra sao) | |
| Problem hypothesis (câu giả thuyết hoàn chỉnh) | |
| JTBD hypothesis (Khi … tôi muốn … để …) | |
| Evidence (dấu hiệu nào xác nhận / bác bỏ) | Xác nhận: … · Bác bỏ: … |

> Kết quả buổi này **chưa phải validated**: chỉ là vài cuộc phỏng vấn thực hành.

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
| | | | |

## Phụ lục: Solution Parking Lot

> Ý tưởng solution nảy ra trong lúc làm (không đem vào phỏng vấn). Là đầu vào cho lab ngày 19.

- …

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
