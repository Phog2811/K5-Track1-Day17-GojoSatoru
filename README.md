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
> Ghép từ nháp cá nhân: [Phong](drafts/04090-chang1.md) · [Huy](drafts/03924-chang1.md).

### 2.1 Solution: gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):** Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm những câu có dạng việc cần làm, đoán hạn chót nếu ghi chú có nhắc ngày giờ, gom thành danh sách việc cần làm xếp theo hạn, và đặt nhắc việc cho từng mục.

**Capability trung tính:** Giúp người đang có nhiều việc có hạn **nắm được mình đang nợ những việc gì và khi nào phải xong**, mà không phải lục lại từng chỗ đã ghi vội.

Mỗi bước của directive đang ngầm giả định một rắc rối:

| Bước trong directive | Rắc rối của user (giả định) |
|---|---|
| 1. Tìm câu dạng việc cần làm | Việc cần làm bị lẫn giữa các ghi chú khác, ghi xong không nhìn lại |
| 2. Đoán hạn | (a) không biết hoặc không nhớ hạn · (b) biết hạn nhưng đánh giá thấp thời gian cần làm |
| 3. Gom & xếp theo hạn | Mỗi việc một hạn, không biết ưu tiên việc nào trước |
| 4. Nhắc việc | Quá bận nên quên việc dù đã biết hạn |

> Directive chỉ xử lý được (a). Nếu pain thật là (b), solution không cứu được user (xem Pain C).

### 2.2 Change: chuỗi thay đổi được kỳ vọng

Solution → user **biết** mình đang nợ những việc gì và hạn từng việc, ở một chỗ → user **bỏ thói quen lục lại** từng ghi chú, ảnh, tin tự gửi, và bắt tay làm việc kịp lúc → **Outcome:** ít việc bị trôi tới sát hạn hoặc quá hạn.

Các thay đổi được kỳ vọng:
1. **Biết:** user thấy toàn bộ việc đang có và hạn của từng việc, thay vì rải rác ở app ghi chú, Zalo tự gửi, thư viện ảnh, ghi âm.
2. **Làm:** user không còn phải tự lục lại ghi chú, và bắt đầu việc trước khi sát hạn.
3. **Kết quả:** ít việc bị quên, trễ hạn hay phải làm gấp.

- **Output** (team kiểm soát): danh sách việc có hạn, kèm nhắc.
- **Outcome** (team chỉ ảnh hưởng được): việc được làm đúng hạn.
- **Hai mắt xích yếu:**
  - Nếu ghi chú chỉ để "xả não" (Pain B), user sẽ lờ danh sách đi, chuỗi đứt ở bước "Làm".
  - Nếu user đã biết hạn mà vẫn bắt đầu muộn (Pain C), "Biết" không dẫn tới "Làm".

### 2.3 Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Người đang có nhiều việc có hạn, hay ghi vội việc vào nhiều chỗ (sinh viên, người đi làm) | Ghi vội đầu việc lúc đang học, họp, di chuyển: gõ note, tự nhắn Zalo, chụp ảnh bảng/màn hình, ghi âm | Phải lục lại; sót việc; dồn gấp sát hạn; trễ hạn | Biết chắc mình nợ việc gì, đỡ công tìm lại |
| Người giao việc (giảng viên, quản lý, trưởng nhóm) | Giao việc nhanh khi họp, nhắn tin, dặn miệng | Nhận việc trễ hoặc kém, phải nhắc đi nhắc lại | Việc xong đúng hạn mà không phải đôn đốc |
| Đồng đội làm bước sau | Chờ đầu ra của người trước | Bị trễ dây chuyền | Nhận đầu vào đúng hạn |
| Người được nhờ nhắc (bạn thân) | Làm "bộ nhắc" hộ | Tốn công nhớ việc của người khác | Không phải nhắc nữa |

**Actor nhóm chọn để điều tra trước:** người đang có nhiều việc có hạn, hay ghi vội việc vào nhiều chỗ.
**Vì sao:** đây là người vừa tạo ra ghi chú rải rác, vừa trực tiếp chịu hậu quả khi việc bị trôi, và là người phải đổi hành vi thì outcome mới xảy ra. Nhóm gộp cả sinh viên và người đi làm để phỏng vấn được ngay trong lớp.

### 2.4 Situation & Job

Tình huống bắt đầu: đang bận (học, họp, di chuyển) thì phát sinh một việc mới có hạn
→ User muốn: giữ lại việc đó để không quên, và làm xong đúng hạn
→ Hiện tại: ghi vội vào chỗ nào tiện tay (note, tự nhắn, ảnh, ghi âm); sau đó tự lục lại, có người chép sang to-do hoặc lịch, có người ghi giấy hoặc nhờ bạn nhắc
→ Bắt đầu vướng: khi phải **tìm lại** việc đã ghi và **quyết định làm việc nào trước**

**Situation & Job:** Khi đang bận mà phát sinh một việc mới có hạn, người đang ôm nhiều việc cố giữ lại việc đó để không quên bằng cách ghi vội vào chỗ tiện tay nhất, rồi sau đó tự lục lại để biết mình còn nợ những gì.

**JTBD Hypothesis:** Khi kết thúc một ngày bận với nhiều việc được ghi vội ở nhiều chỗ, tôi muốn biết chắc mình đang nợ những việc gì và việc nào phải làm trước, để không việc nào bị trôi tới sát hạn.

### 2.5 Pain: các cách giải thích cạnh tranh

> Pain là barrier + consequence, **không phải** sự vắng mặt của feature.

**Pain Hypothesis A (chính, từ Huy):** Khi cuối ngày hoặc lúc chuẩn bị làm việc, người đang ôm nhiều việc gặp khó khăn trong việc xác định mình đang nợ những việc gì và việc nào gấp nhất, vì việc được ghi vội rải rác ở nhiều chỗ và nhiều định dạng (chữ, ảnh, thoại) nên ngại mở từng cái ra đọc lại, dẫn đến việc bị trôi mất cho tới khi sát hạn hoặc quá hạn mới nhớ ra.

**Pain Hypothesis B (cạnh tranh, từ Huy):** Khi xem lại ghi chú trong ngày, người đang ôm nhiều việc gặp khó khăn trong việc bắt tay xử lý vì lúc ghi vội chỉ có vài từ khoá thiếu ngữ cảnh, hoặc họ ghi chỉ để "xả não" cho yên tâm chứ không định làm, dẫn đến việc dù có ai gom lại thì họ vẫn lờ đi.

**Pain Hypothesis C (cạnh tranh, từ Phong):** Khi đang ôm nhiều việc có hạn khác nhau, người đi làm gặp khó khăn trong việc hoàn thành từng việc đúng hạn vì **đã biết hạn** nhưng đánh giá thấp thời gian cần cho việc còn xa hạn và cứ làm việc gần hạn nhất trước, dẫn đến việc dồn lại sát hạn, làm gấp, chất lượng giảm hoặc trễ hạn.

**Giả thuyết nhóm chọn để điều tra trước:** A.
**Lý do:** A là giả định mà directive đang dựa vào và khớp đúng tiêu chí tuyển người của case ("đã ghi lại một việc rồi phải tìm lại"). B và C là hai cách có thể bác bỏ A: B cho thấy pain không đáng kể, C cho thấy pain nằm ở chỗ directive không chạm tới. Guide sẽ hỏi để phân biệt cả ba.

### 2.6 Evidence: điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ / bác bỏ |
|---|---|---|
| Situation có thật | Trong 7 ngày qua đã phải cuộn lại tin tự gửi, mở thư viện ảnh hay lục app note để tìm một việc đã ghi | Việc quan trọng được đưa thẳng vào lịch hoặc to-do ngay từ đầu; không nhớ lần nào phải tìm lại |
| Pain có ý nghĩa | Từng trễ hoặc quên một việc (nộp form, nhắn lại, in tài liệu) dù đã ghi ở đâu đó | Tìm lại mất vài giây, không có gì đáng kể |
| Workaround tồn tại | Ghi giấy danh sách trong ngày, nhờ bạn nhắc, tối chép tay sang to-do hoặc lịch, và có bỏ công duy trì | Không làm gì, chấp nhận để vậy |
| Consequence tồn tại | Hậu quả cụ thể: bị nhắc nhở, mất điểm, làm chậm người khác, phải làm đêm | Không ai để ý, không ảnh hưởng gì |
| Pattern có lặp | Xảy ra ≥2 lần trong tháng gần đây | Chỉ một lần, do sự cố bất thường |
| A, B hay C | **A:** việc bị trôi vì không biết hoặc quên là mình còn nợ · **B:** phần lớn ghi chú là "lưu cho biết", không định làm · **C:** đã biết hạn từ sớm mà vẫn bắt đầu muộn | |

### 2.7 Chốt Problem Hypothesis

**Problem Hypothesis mang sang Chặng 2:** Pain A.

**Điều gì phải đúng để giả thuyết đứng vững:**
1. Actor thường ghi vội việc có hạn vào nhiều chỗ khác nhau.
2. Họ thực sự phải lục lại, và có lúc không tìm được hoặc nhớ ra quá muộn.
3. Việc bị trôi là vì **không biết hoặc quên** mình còn nợ việc đó, không phải vì đã biết mà vẫn trì hoãn.
4. Hậu quả đủ đau để họ đã tự nghĩ ra workaround.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Phần lớn ghi chú là "xả não", trôi cũng không sao: chuyển sang B, pain nhỏ.
- User đã biết hạn từ sớm mà vẫn trễ: chuyển sang C, directive không giải được.
- Việc quan trọng họ đã đưa thẳng vào lịch hoặc to-do: A sai, ghi chú rải rác không phải nơi chứa việc quan trọng.

> Kết quả buổi này **chưa phải validated**: chỉ là vài cuộc phỏng vấn thực hành.

### 2.8 Solution Parking Lot

> Không đem vào phỏng vấn. Là đầu vào cho lab ngày 19.

| # | Hướng giải quyết có thể có | AI / Không AI |
|---|---|---|
| 1 | Gom việc từ ghi chú thành danh sách có hạn và nhắc việc (directive gốc) | AI |
| 2 | Ước lượng mỗi việc mất bao lâu từ các việc tương tự, gợi ý ngày nên bắt đầu | AI |
| 3 | Đẩy một việc nhỏ vào đúng khoảng trống 15–30 phút trong lịch, thay vì nhắc dồn buổi tối | AI |
| 4 | Với việc liên quan người khác ("hỏi A về file báo cáo"), soạn sẵn tin nhắn để gửi nhanh | AI |
| 5 | Dọn note cuối ngày 1 phút: quẹt phải = đưa sang to-do, quẹt trái = lưu trữ | Không AI |
| 6 | Cú pháp gõ tắt `#todo @ngày` lúc ghi, bộ lọc rule cứng tách thành danh sách | Không AI |
| 7 | Tự đặt "hạn giả" sớm hơn hạn thật 2–3 ngày | Không AI |
| 8 | Bạn đồng hành: hai người nhắc và hỏi tiến độ của nhau | Không AI |

## 3. Conversation Guide (bản nhóm đã dùng để phỏng vấn)

> Hỏi về **quá khứ**, hành vi cụ thể. Không hỏi "bạn có muốn / có dùng không". Không nhắc AI, app, danh sách việc, nhắc việc.

### 3.1 Big 3: ba điều quan trọng nhất cần học

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 | Việc có hạn có thật sự bị ghi rải rác và phải lục lại không? | Một lần cụ thể trong 7 ngày: ghi ở đâu, tìm lại bằng cách nào, mất bao lâu, có tìm được không | Việc quan trọng đã nằm sẵn trong lịch hoặc to-do; tìm lại mất vài giây |
| 2 | ⚠️ **(Đáng sợ)** Khi một việc bị gấp hoặc trễ, là vì **không biết hoặc quên** (A) hay **đã biết mà vẫn bắt đầu muộn** (C)? | Thời điểm biết hạn so với thời điểm bắt đầu làm; chuyện gì xảy ra ở giữa | Đã biết hạn từ sớm mà vẫn trễ: A yếu, C mạnh, directive không chạm tới pain |
| 3 | ⚠️ **(Đáng sợ)** Những gì ghi vội có phải việc họ định làm không, và khi bị trôi thì hậu quả có đáng kể không? | Ghi chú nào cuối cùng không làm, vì sao; hậu quả cụ thể; workaround họ bỏ công duy trì | Phần lớn là "lưu cho biết", trôi cũng không sao: B mạnh, pain chỉ là bất tiện nhỏ |

### 3.2 Tuyển người

**Tiêu chí:** Chúng tôi cần nói chuyện với người đã **ghi lại một việc cần làm có hạn (bằng ghi chú, ảnh chụp, ghi âm hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại**, trong vòng **7** ngày gần đây. Là học viên ngoài nhóm.

**Recruitment check** (chỉ để tuyển, không tính là evidence):
> "Trong 7 ngày qua, có lần nào bạn ghi vội một việc cần làm ở đâu đó rồi sau đó phải lục lại để tìm không?"
> Không → cảm ơn, đổi người khác.

### 3.3 Lời mở đầu & xin consent

> "Chào bạn, mình là … Nhóm mình đang tìm hiểu cách mọi người xoay xở khi có nhiều việc phải làm cùng lúc. Không có câu trả lời đúng sai, mình chỉ muốn nghe những chuyện đã thật sự xảy ra với bạn, khoảng 10–15 phút.
> Mình xin phép ghi âm để nghe lại cho chính xác. Bản ghi chỉ dùng cho bài lab, chỉ nhóm và giảng viên/TA nghe được. Bạn đồng ý không?"

*(Bắt đầu ghi âm, rồi hỏi lại câu consent để có trong bản ghi.)*

### 3.4 Story opener

> "Kể mình nghe về **lần gần nhất** bạn phải tìm lại một việc cần làm mà bạn đã ghi lại ở đâu đó?"

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Ghi rải rác & phải lục lại | "Lúc đó bạn đã ghi việc ấy ở đâu? Rồi bạn tìm lại nó thế nào, tìm ở đâu trước, mất bao lâu?" · "Tuần đó bạn còn ghi việc ở những chỗ nào khác?" |
| 2. Không biết/quên (A) hay biết mà bắt đầu muộn (C) | "Bạn biết hạn của việc đó từ khi nào? Bạn bắt đầu làm nó lúc nào? Từ lúc biết tới lúc bắt đầu, chuyện gì đã xảy ra?" |
| 3. Ghi chú có phải việc thật & hậu quả | "Trong những thứ bạn ghi vội tuần đó, có cái nào cuối cùng bạn không làm không? Chuyện gì xảy ra với nó?" · "Lần gần nhất một việc bị trôi tới sát hạn, nó kéo theo chuyện gì?" |

### 3.6 Probe bank: chỉ dùng khi cần đào sâu

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa? Giờ còn dùng không? Vì sao bỏ?" *(workaround)*
- "Việc đó kéo theo hậu quả gì? Có ai bị ảnh hưởng không?" *(hậu quả)*
- "Lúc đó bạn đang phải lo cùng lúc những việc gì khác?"
- "Lần gần nhất trước đó là khi nào?" *(pattern lặp)*

### 3.7 Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence (ví dụ cho case này) |
|---|---|---|
| Lời khen ("Ý hay đấy, có cái đó chắc mình dùng") | **Deflect** | "Cảm ơn bạn! Quay lại lần đó, sau khi tìm được thì bạn làm gì tiếp?" |
| Câu chung chung / lời hứa tương lai ("Thường thì mình nhớ hết", "Chắc mình sẽ…") | **Anchor** | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request ("Giá mà có cái tự nhắc") | **Dig** | "Nếu được nhắc thì bạn làm được gì? Lần gần nhất bạn xử lý thế nào?" |

### 3.8 Kết thúc

- "Có điều gì về chuyện này mà mình chưa hỏi nhưng bạn nghĩ mình nên biết không?"
- "Buổi sau mình có thể liên hệ bạn để hỏi thêm không? Bạn cho mình xin cách liên lạc nhé." *(cần cho lab ngày 19)*
- Cảm ơn. **Không** giới thiệu solution, kể cả khi user hỏi "nhóm định làm gì?": trả lời "nhóm mình còn đang tìm hiểu".

### 3.9 Tự rà soát & phân công

- [x] Không câu nào làm lộ solution (không nhắc AI, app, danh sách việc tự động, nhắc việc)
- [x] Không câu nào hỏi ý kiến hoặc dự đoán tương lai
- [x] Story opener neo vào "lần gần nhất"
- [x] Ba câu hỏi chính nối với Big 3
- [x] Có câu có thể làm giả thuyết yếu đi (Big 3 #2 và #3)
- [x] Phân công:

| Interviewer | Phỏng vấn ai (người ngoài nhóm) |
|---|---|
| Đinh Hoàng Phong (04090) | Nguyễn Công Hoàn |
| Trịnh Gia Huy (03924) | Nguyễn Văn Tâm; 1 người không nêu tên |

## 4. Insight Summary

### 4.1 Bảng gom insight

> Cột "nói hoặc làm" chỉ ghi điều **đã xảy ra** (nguyên văn). Cột "hiểu" mới là suy đoán của nhóm.

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết A: ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| Đinh Hoàng Phong (phỏng vấn Nguyễn Công Hoàn) | Sáng nay phải tìm lại các task mentor giao tuần trước để chia cho team: "mình đã phải lục cả Discord, Zalo [?]…", rồi tổng hợp vào một sheet theo dõi [?]. Về một task chưa xong: "Mình cứ ghi vội ở đấy thôi". | Việc cần làm nằm rải rác ở nhiều kênh chat của **nhóm** chứ không phải ghi chú cá nhân. User tự gom lại thủ công. Hạn đã biết trước nhờ lịch họp cố định. | **Ủng hộ một phần:** có lục nhiều chỗ, nhưng chưa thấy việc bị trôi hay trễ. Không có tín hiệu cho C (biết hạn mà vẫn bắt đầu muộn). |
| Trịnh Gia Huy (phỏng vấn Nguyễn Văn Tâm) | Ghi ở nhiều chỗ: "Mình take note ở lên giấy, mình có take note cả trên máy tính và cả trong Excel nữa". Ghi cả "những thứ mà mình được hướng dẫn giao cho làm". Tìm lại: "mình cũng mất khoảng 10-15 phút mình xem là mình lưu cái đấy ở đâu, cái ý tưởng đấy mình để ở đâu, phải đi tìm lại." | Ghi chú cá nhân rải rác ở nhiều chỗ thật, và tìm lại tốn thời gian. Nhưng thứ phải tìm là **ý tưởng**, không phải việc có hạn. Không có một lần cụ thể, không có việc nào bị trễ. | **Ủng hộ một phần:** có rải rác và có chi phí tìm lại, chưa thấy việc bị trôi. Có tín hiệu cho B (nhiều ghi chú là ý tưởng, thông tin hay). |
| Trịnh Gia Huy (phỏng vấn 1 người không nêu tên) | Ghi một chỗ (app note điện thoại), "mỗi ngày mình để theo một trang note riêng", tự thấy "dễ theo dõi". Việc có giờ thì đặt vào ứng dụng lịch [?]: "Mình có track lại và nó cũng có thông báo cho mình luôn". Note họp thiếu, lệch: "mình và bạn mình note thì cũng có sự sai lệch khác nhau", "bạn mình cũng nhắc lại mình phải làm … [?] thiếu của mình". Daily stand up: "cũng có note lại nhưng mà … có một số hôm bị bỏ lỡ". | Việc có giờ đã nằm trong lịch nên không phải lục lại. Rắc rối user kể là **ghi thiếu, ghi lệch** lúc họp, phải nhờ bạn nhắc, không phải tìm lại. | **Làm yếu:** việc quan trọng đã nằm sẵn trong lịch. Ngoại lệ chưa rõ: daily stand up có hôm bị lỡ dù đã note. |

### 4.2 Đối chiếu với giả thuyết

1. **Tình huống, hành vi, workaround nào lặp lại ở 2 người trở lên?**
   - **Lưu ở nhiều chỗ, rồi tự lục lại bằng tay:** Hoàn (Discord, Zalo, rồi gom vào sheet) và Tâm (giấy, máy tính, Excel, mất 10–15 phút tìm lại).
   - **Việc có hạn hoặc có giờ thường đã biết trước nhờ lịch:** Hoàn (lịch gặp mentor cố định thứ Tư, thứ Bảy [?]) và người 2 của Huy (đặt vào ứng dụng lịch, có thông báo trước).
   - **Việc đến từ người khác qua họp, mentor, nhóm:** Hoàn (task mentor giao cho team), Tâm ("được hướng dẫn giao cho làm"), người 2 (họp, mentor [?], daily stand up).
2. **Giả thuyết nào có bằng chứng ủng hộ (gồm cả B, C)? Giả thuyết nào bị bác bỏ hoặc không ai nhắc tới?**
   - **A:** ủng hộ một phần ở 2/3 người (Hoàn, Tâm): có lục lại nhiều chỗ và tốn công. Bị làm yếu ở 1/3 (người 2): việc có giờ đã nằm trong lịch. Chưa ai kể một việc có hạn **bị trôi tới sát hạn hoặc quá hạn** vì không tìm thấy.
   - **B:** có tín hiệu nhỏ: Tâm ghi cả ý tưởng và thông tin hay; người 2 ghi chủ yếu lời giảng viên để học. Một phần lớn ghi chú không phải việc cần làm.
   - **C:** không ai nhắc tới. Không ai kể chuyện đã biết hạn mà vẫn bắt đầu muộn (nhưng nhóm cũng không hỏi câu Big 3 #2 ở cả 3 cuộc).
3. **Điều gì bất ngờ, nằm ngoài giả thuyết ban đầu?**
   - Chỗ rải rác của Hoàn là **kênh chat của nhóm**, không phải ghi chú cá nhân.
   - Thứ Tâm phải tìm lại là **ý tưởng**, không phải việc có hạn.
   - Người 2 không vướng ở khâu tìm lại mà ở khâu **ghi**: note họp bị thiếu, lệch so với bạn, dẫn tới làm thiếu, phải nhờ bạn nhắc.
4. **Điều gì vẫn chỉ là giả định, cần hỏi thêm hoặc thử ở ngày 19?**
   - Có lần nào một **việc có hạn** (không phải ý tưởng) bị trễ hay quên vì nằm rải rác không? Hậu quả cụ thể là gì?
   - 10–15 phút tìm lại xảy ra bao lâu một lần? Có đáng để user đổi thói quen không?
   - Việc bị trôi là vì không biết/quên (A) hay biết mà bắt đầu muộn (C)? Chưa hỏi được.
   - Daily stand up "bị bỏ lỡ" là quên tham gia, quên nội dung hay quên việc phải làm sau đó?

### 4.3 Insight Summary

- **Insight 1:** Người dùng có lưu việc và thông tin ở nhiều chỗ, và tìm lại là tốn công thật, nhưng thứ họ kể phải tìm lại thường là task nhóm hoặc ý tưởng, chưa phải việc cá nhân có hạn bị trôi. — *Bằng chứng:* "mình đã phải lục cả Discord, Zalo [?]…" (Hoàn); "mình cũng mất khoảng 10-15 phút mình xem là mình lưu cái đấy ở đâu, cái ý tưởng đấy mình để ở đâu" (Tâm)
- **Insight 2:** Với việc có giờ hoặc có hạn rõ, người dùng đã có chỗ đáng tin (lịch cố định, ứng dụng lịch có thông báo), nên "đoán hạn và nhắc" có thể không chạm vào chỗ họ vướng. — *Bằng chứng:* "Mình có track lại và nó cũng có thông báo cho mình luôn" (người 2 của Huy); hạn build theo lịch gặp cố định thứ Tư, thứ Bảy [?] (Hoàn)
- **Insight 3:** Một phần rắc rối nằm ở lúc ghi, không phải lúc tìm lại: ghi vội trong họp bị thiếu, lệch so với người khác, rồi phải dựa vào bạn nhắc. — *Bằng chứng:* "mình và bạn mình note thì cũng có sự sai lệch khác nhau", "bạn mình cũng nhắc lại mình phải làm … [?] thiếu của mình" (người 2 của Huy)

**Giả thuyết A của nhóm:** chưa đủ bằng chứng. **Lý do:** có bằng chứng cho nửa đầu của A (ghi rải rác, phải lục lại, tốn 10–15 phút), nhưng chưa ai kể được một việc có hạn bị trôi tới sát hạn hoặc quá hạn vì lý do đó; một người đã đưa việc có giờ vào lịch và không vướng.

**Ẩn số còn lại:** việc bị trôi có xảy ra thật không và hậu quả lớn cỡ nào; A hay C (cả 3 cuộc đều chưa hỏi thời điểm biết hạn so với lúc bắt đầu làm); "rải rác" là ở ghi chú cá nhân hay ở kênh chat nhóm, vì hai trường hợp này cần actor khác nhau.

> Không kết luận "validated": nhóm mới có 3 cuộc phỏng vấn thực hành ngắn (mỗi cuộc 2–4 phút).

## 5. Reflection

### Đinh Hoàng Phong — 04090
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?** Mình không bất ngờ khi Hoàn phải lục lại task trong Discord, Zalo, vì chính mình cũng thường làm vậy. Mình thấy mỗi người có cách ghi và tìm lại việc khác nhau, nhưng vẫn có một số người làm giống nhau, và điều đó phù hợp với giả thuyết của nhóm.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu "Kể mình nghe về lần gần nhất bạn phải tìm lại một việc cần làm…" giúp Hoàn kể ngay chuyện xảy ra sáng nay. Chỗ mình làm chưa tốt: không hỏi tiếp hậu quả và chi phí (lục mất bao lâu, có task nào bị sót không); bình luận "khá là chi tiết" thay vì hỏi tiếp; xin phép ghi âm nhưng vào thẳng câu hỏi mà không đợi Hoàn trả lời.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** Nếu phỏng vấn lại, mình sẽ hỏi lại Hoàn lâu hơn và thêm vài câu về thói quen ghi và tìm lại việc của Hoàn.

### Trịnh Gia Huy — 03924
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?** Anh Tâm đúng là ghi rải rác (giấy, máy tính, Excel) và mất 10–15 phút để tìm lại, nhưng thứ anh tìm là ý tưởng chứ không phải việc có hạn. Người thứ hai lại thấy dễ theo dõi vì ghi theo trang từng ngày và đưa việc có giờ vào lịch; cái bạn ấy vướng là ghi thiếu, ghi lệch trong họp. Vì vậy giả thuyết A của nhóm mới đúng một nửa: có rải rác và có tốn công tìm, nhưng mình chưa nghe được việc nào bị trôi vì chuyện đó.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu hỏi anh Tâm "có lần nào… đã note nhưng mà khó track" giúp ra được con số 10–15 phút. Chỗ làm chưa tốt: mình mở đầu bằng "đề tài Take note AI", tức là đã lộ solution; chỉ xin phép phỏng vấn mà quên xin phép ghi âm trong bản ghi; không dùng câu "lần gần nhất" nên cả hai người đều kể chung chung; hỏi gợi ý sẵn ("có bị rải rác… hay không?", ví dụ "hiểu sai ý leader"); khi anh Tâm nói 10–15 phút và người thứ hai nói "có hôm bị bỏ lỡ" thì mình không hỏi tiếp lần đó là khi nào, chuyện gì xảy ra.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** Không nhắc AI hay take note AI. Xin phép ghi âm rõ ràng và hỏi tên. Mở bằng "kể mình nghe lần gần nhất bạn phải tìm lại một việc cần làm đã ghi", rồi hỏi tiếp lần đó: tìm ở đâu, có kịp hạn không, biết hạn từ khi nào. Hỏi lại người thứ hai về lần gần nhất bị lỡ daily stand up.

## 6. AI Support Log

| Ai dùng | Dùng AI để làm gì | Điểm sai / hời hợt của AI | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Đinh Hoàng Phong | Dựng khung repo và template trống (Claude Code) | Không tạo nội dung bài. | n/a |
| Đinh Hoàng Phong | Chặng 1: AI đặt câu hỏi gợi mở cho Bước 1 (Phong tự trả lời), sau đó soạn nháp Bước 2–6 và Parking lot theo yêu cầu của Phong, dựa trên actor, nhánh pain và workaround Phong đã chọn | AI ráp câu capability v2 và ghi nhầm "đã xác nhận" khi Phong chưa xác nhận | Đã sửa nhãn. Phong cần tự rà lại nháp Bước 2–6 trước khi đưa ra nhóm |
| Đinh Hoàng Phong | Ghép nháp Chặng 1 của Phong và Huy vào README phần 2; soạn Conversation Guide v1 (phần 3) theo khung Chặng 2 | Nháp của Huy có JTBD chứa solution ("tự động gom… extension Google Calendar") và một evidence hỏi về phản ứng với thông báo (là solution) | Khi ghép đã bỏ phần solution khỏi JTBD và evidence. Nhóm cần tự rà lại guide trước khi phỏng vấn |
| Đinh Hoàng Phong | Chặng 3: chạy Whisper offline để chép lời bản ghi, rồi điền Interview Record (facts, diễn giải, các quan sát về cách hỏi) | Transcript tiếng Việt nhận sai nhiều chữ (ví dụ "lần lớn nhất" thay cho "lần gần nhất", tên kênh và tên team bị méo) | Đánh dấu [?] những chỗ không chắc, chỉ giữ quote rõ; Phong nghe lại bản ghi để sửa |
| Đinh Hoàng Phong | Chặng 4: cập nhật README theo đề mới (6 phần), lưu transcript Whisper của Phong, điền dòng của Phong trong bảng gom insight từ Interview Record | Transcript máy có nhiều chữ sai; không tách được ai nói câu nào | Ghi chú rõ đầu file transcript; Phong nghe lại để sửa chữ nghe sai (không sửa ý) |
| Đinh Hoàng Phong | Reflection: Phong tự trả lời ngắn cả 3 câu và tự chọn các điểm ở câu 2 trong danh sách quan sát từ bản ghi; AI chỉ viết lại cho gọn | Bản nháp đầu của Phong viết "giả thuyết là đúng", dễ thành kết luận validated | Đổi thành "phù hợp với giả thuyết" |
| Trịnh Gia Huy | Chạy Whisper `large-v3` offline để chép lời 2 bản ghi của Huy; từ transcript, AI điền Interview Record của Huy, dòng của Huy trong bảng gom insight, phần 4.2–4.3 và nháp Reflection của Huy | Lượt chép đầu bỏ mất ~20 giây cuối bản ghi của Tâm (Whisper tự sinh ra một câu không có trong bản ghi) và làm vỡ câu ở 02:04–02:55 bản ghi 2; nhiều chữ nghe sai ("thách nốt", "mental beauty") | Cắt riêng các đoạn đó và chép lại; đánh dấu [?] những chỗ không chắc, ghi chú rõ đầu transcript. Huy nghe lại bản ghi để sửa chữ và tự viết lại Reflection theo ý mình |
| | | | |

---

## Checklist trước khi nộp (hạn 23:59 ngày 1/12)

- [x] Repo đúng tên `K5-Track1-Day17-GojoSatoru`
- [x] TEAM.md đủ họ tên + mã học viên cả nhóm
- [x] README.md đủ 6 phần, có nội dung
- [x] Mỗi thành viên có `interview/<MãHV>-notes.md` (Phong ✅ · Huy ✅)
- [x] Bản ghi `interview/<MãHV>-recording.*` hoặc `-recording-link.md`, mở được với GV/TA, không để công khai (Phong ✅ · Huy ✅ 2 file `-recording-1.aac`, `-recording-2.aac`)
- [x] Mỗi bản ghi có `interview/<MãHV>-transcript.md` (Phong ✅ · Huy ✅ `-transcript-1.md`, `-transcript-2.md`)
- [ ] Người được phỏng vấn đã đồng ý ghi lại (Phong ✅ · Huy ⚠️ cả 2 bản ghi chỉ có câu xin phép phỏng vấn, chưa có câu xin phép ghi âm; Huy cần xác nhận)
- [x] Insight Summary có bằng chứng nguyên văn, ghi rõ giả thuyết được ủng hộ / bác bỏ / chưa rõ
- [ ] Mỗi thành viên dán link repo vào bài Lab Submission
