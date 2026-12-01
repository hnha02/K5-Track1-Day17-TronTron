# K5-Track1-Day17 · Nhóm TronTron

Danh sách thành viên: xem [TEAM.md](TEAM.md).

 Bản ghi, transcript và notes phỏng vấn nằm trong [interview/](interview/).

| Interviewer | Người tham gia | Notes | Bản ghi | Transcript |
|---|---|---|---|---|
| Hoàng Minh Diệp | P1 | [notes](interview/2A202603764-notes.md) | [m4a](interview/2A202603764-recording.m4a) | [md](interview/2A202603764-transcript.md) |
| Phùng Thị Nhài | P2 | [notes](interview/2A202603725-notes.md) | [m4a](interview/2A202603725-recording.m4a) | [md](interview/2A202603725-transcript.md) |
| Trần Thị Hà Anh | P3 | [notes](interview/MaHV-HaAnh-notes.md) | [m4a](interview/MaHV-HaAnh-recording.m4a) | [md](interview/MaHV-HaAnh-transcript.md) |

---

## 1. Case đã chọn

**Case 3 — Ví điện tử: Chuyển tiền bằng một câu.**

> Trên ví điện tử có ô “Nói hoặc gõ”. Người dùng gõ hoặc nói một câu, ví dụ “chuyển 200 nghìn cho Lan tiền cơm hôm qua”. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để nhận ra người nhận, điền số tiền và lời nhắn, hiện màn xác nhận đã điền sẵn và chuyển tiền khi người dùng xác nhận bằng PIN hoặc vân tay.

Người phù hợp để phỏng vấn: trong 7 ngày gần đây đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng.

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

**Capability trung tính:** giúp người dùng đi từ ý định “trả tiền cho người này, khoản này” đến một lệnh chuyển đúng người, đúng số tiền, có lý do rõ ràng, với ít công sức và ít sai sót hơn hiện tại; người dùng vẫn giữ quyền quyết định cuối cùng.

**Chuỗi thay đổi kỳ vọng:** Solution → user dùng câu lệnh thay cho luồng chuyển tiền cũ → lệnh được tạo nhanh hơn, ít nhầm người hơn → user chuyển ngay lúc phát sinh, ít phải sửa/tra soát → Outcome. Mắt xích yếu nhất: user phải đổi thói quen và tin máy chọn đúng người.

**Actor điều tra trước:** người chuyển tiền (trả lại tiền cho bạn bè, người thân). Nhánh giữ lại: người ứng tiền trước (phải nhắc, phải đối soát).

**JTBD:** Khi tôi vừa được người khác trả hộ một khoản nhỏ, tôi muốn trả lại đúng người, đúng số tiền ngay lúc đó mà không mất công, để không phải nhớ khoản nợ và giữ quan hệ sòng phẳng.

**Pain Hypothesis A (chọn điều tra trước):** khi cần trả lại một khoản nhỏ cho người quen, người chuyển tiền gặp khó trong việc tạo lệnh chuyển nhanh và đúng vì phải qua nhiều bước để xác định người nhận (tìm STK, chọn ngân hàng, phân biệt người trùng tên) và tự gõ số tiền, nội dung, dẫn đến mất thời gian, đôi khi chuyển nhầm, hoặc ngại thao tác nên để sau.

**Pain Hypothesis B (cạnh tranh):** barrier nằm ở thông tin và thời điểm: không biết chính xác phần mình bao nhiêu, lúc phát sinh thì đang bận nên không chuyển ngay, dẫn đến quên trả và người ứng tiền phải nhắc.

**Điều làm A sai:** user chọn người nhận trong “chuyển gần đây” hoặc quét QR, xong trong vài giây; lý do trễ là chưa biết số tiền hoặc bận (→ B); pain lớn nhất nằm ở người ứng tiền (→ đổi actor).

---

## 3. Conversation Guide


**Recruitment check:** “Trong tuần vừa rồi bạn có chuyển tiền cho bạn bè hay người thân qua app không? Lần đó là chuyển cho ai, khoản gì?”

**Lời mở đầu:** “Nhóm mình đang tìm hiểu xem mọi người trả tiền qua lại với bạn bè, người thân hằng ngày như thế nào. Không có câu trả lời đúng sai, mình chỉ muốn nghe lại những chuyện đã thật sự xảy ra, càng chi tiết càng tốt.” (Không nhắc AI, giọng nói, “gõ một câu”.)

**Story opener:** “Kể mình nghe về lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân, từ lúc bạn biết mình cần chuyển cho đến lúc chuyển xong?”

| # | Điều cần học | Câu hỏi |
|---|---|---|
| 1 ⚠️ | Chỗ vướng thật nằm ở đâu (A hay B) | “Lúc biết là phải trả, bạn đã biết chính xác số tiền chưa? Biết bằng cách nào?” · “Bạn chuyển ngay hay để sau? Vì sao?” · “Mở app lên bạn làm những bước nào? Có bước nào phải dừng lại, mở chỗ khác hoặc hỏi ai không?” |
| 2 | Pain có gây hậu quả thật không | “Đã có lần nào bạn chuyển nhầm người, nhầm tài khoản hoặc nhầm số tiền chưa? Lần gần nhất, sau đó xử lý thế nào?” · “Có lần nào bạn quên trả hoặc bị nhắc chưa? Kể mình nghe lần đó.” |
| 3 | Pattern có lặp, workaround hiện tại | “Tuần vừa rồi bạn đã chuyển cho những ai? Có ai lần đầu chuyển không?” · “Lần chuyển cho người mới gần nhất, bạn lấy STK thế nào?” · “Với người hay chuyển, bạn có làm gì cho nhanh không?” |

**Probe:** “Rồi sao nữa?” · “Vì sao bạn làm vậy?” · “Phần nào khó nhất?” · “Mất khoảng bao lâu?” · “Việc đó kéo theo chuyện gì?” · “Lần trước đó là khi nào?”

**Phản xạ khi data lệch:** lời khen → *Deflect*; câu chung chung / hứa tương lai → *Anchor* (“Lần gần nhất là khi nào?”); feature request → *Dig* (“Hiện tại bạn xử lý ra sao?”).

---

## 4. Insight Summary

Bản đầy đủ, gồm phần đối chiếu 4 câu và các hành vi lặp lại: [chang4_case3.md](chang4_case3.md).

### Bảng gom insight

| | P1 | P2 | P3 |
|---|---|---|---|
| Đúng tiêu chí? | Có — trả bạn cùng phòng tiền cơm hôm qua | Không — 7 ngày qua chỉ chuyển cho shipper | Một phần — có chuyển P2P nhưng chưa kể được một lần cụ thể |
| Vướng ở đâu | A: lưu mã/nhập thông tin người nhận tốn thời gian hơn nhập số tiền | A, chỉ với người nhận mới (shipper) | A khi người nhận mới · B khi chia tiền nhóm |
| Hậu quả cụ thể | Nhập dư một số 0, phải chụp lịch sử gửi bạn xử lý | Chuyển nhầm tiền học sang STK bạn đã lưu | Suýt nhầm người tên giống; quên trả bị nhắc (chưa có chi tiết) |
| Người nhận | Bạn cùng phòng (quen); ví dụ người mới là người bán | Shipper mới mỗi lần; bạn bè/người thân đã lưu | Cả hai |
| Workaround | Lưu tài khoản người hay chuyển; tải ảnh QR để quét | Danh sách “Người nhận” | Danh sách gần đây, lịch sử; copy STK từ Zalo/Messenger; kiểm tra tên |

### Insight 1 — Với người nhận quen, bước “tìm người nhận” gần như đã được giải

Cả 3 đều đã có workaround cho người hay chuyển (lưu tài khoản, danh sách người nhận, chuyển gần đây).

> P2: *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”*
> P3: *“Mình thường chọn từ danh sách người nhận gần đây hoặc lịch sử giao dịch để không phải nhập lại số tài khoản.”*

### Insight 2 — Pain thao tác có thật nhưng nằm ở **người nhận mới**, không phải người trong danh bạ/lịch sử

Cả 3 đều kể việc lấy STK hoặc ảnh QR từ tin nhắn rồi chuyển sang app ngân hàng. Tuy nhiên ví dụ của P1 và P2 là người bán/shipper (không phải P2P), và directive dựa vào danh bạ + lịch sử nên không giúp được trường hợp này.

> P2: *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”*
> P3: *“Đặc biệt khi chuyển cho người chưa từng giao dịch, mình phải tìm lại thông tin tài khoản từ tin nhắn hoặc hỏi người nhận.”*

### Insight 3 — Sai sót có hậu quả thật, và một ca nhầm xảy ra **chính vì app tự lấy người nhận đã lưu**

> P1: *“mình nhập dư 1 số không”* (transcript tự động, 02:45–02:48)
> P2: *“mình điền tài khoản của trung tâm vào nhưng mà khi mà chuyển khoản thì nó lại nhảy sang tài khoản của bạn mình và lúc đấy mình lại không biết.”*

Đây là cảnh báo cho cách “AI tự chọn người nhận”: nếu tự động hoá việc chọn người, rủi ro chuyển nhầm có thể tăng chứ không giảm.

### Trạng thái giả thuyết

| Giả thuyết | Trạng thái | Căn cứ |
|---|---|---|
| **A** — vướng ở bước xác định người nhận, nhập thông tin (với người quen) | **Bị làm yếu / bác bỏ một phần** | Người quen đã có danh sách lưu sẵn; P2 nói “chưa thấy gặp vấn đề gì” |
| **A’** — vướng ở nhập thông tin khi người nhận **mới** | **Được ủng hộ** | Cả 3 kể; nhưng 2/3 ví dụ là người bán/shipper, ngoài phạm vi P2P |
| **B** — không biết số tiền / bận rồi quên | **Chưa rõ** | P1, P3 có nhắc quên và bị nhắc nhưng không kể được một lần cụ thể; số tiền thường biết trước |
| Sai sót nhập liệu có hậu quả | **Được ủng hộ** | Cả 3 có ca nhầm/suýt nhầm |

### Ẩn số còn lại

- Chỉ có 3 người, 1 người lệch tiêu chí, 1 người chưa có sự kiện cụ thể → chưa đủ để kết luận.
- Chưa biết P2P cho **người mới** (bạn mới quen, đồng nghiệp mới, chia tiền nhóm) xảy ra thường xuyên đến đâu.
- Chưa có một câu chuyện cụ thể về **quên trả / bị nhắc** để kiểm tra B; chưa nghe phía **người ứng tiền**.
- Chưa rõ thời gian/chi phí xử lý các vụ chuyển nhầm (đã lấy lại tiền chưa, mất bao lâu).
- Chưa kiểm chứng user có thoải mái nói số tiền, tên người nhận thành tiếng nơi công cộng hay tin AI chọn người không.

---

## 5. Reflection

> Mỗi thành viên tự trả lời ba câu hỏi của Chặng 4 bằng lời của mình.

### Hoàng Minh Diệp · 2A202603764

1. **Tôi học được gì từ cuộc phỏng vấn?** Tôi đã xác nhận được một lần chuyển tiền P2P có thật trong tuần: P1 trả tiền cơm cho bạn cùng phòng. P1 nói việc nhập thông tin người nhận hoặc quét mã tốn công hơn nhập số tiền; với người thường chuyển, tính năng lưu tài khoản giúp thao tác nhanh hơn. Điều này khiến tôi nhìn lại giả thuyết ban đầu: pain có thể không nằm ở người quen đã lưu sẵn. Tuy vậy, tôi chưa hỏi rõ lần chuyển tiền hôm qua đã dùng cách nào, nên không thể khẳng định các bước chung P1 kể chính là những gì đã làm trong lần đó.
2. **Điều gì làm tôi bất ngờ, và điều gì vẫn chưa biết?** Tôi bất ngờ khi P1 kể đã nhập dư một số 0 và phải gửi ảnh giao dịch cho bạn để xử lý; đây là hậu quả thực tế của sai sót nhập liệu, nhưng chưa cho biết đã lấy lại tiền hay mất bao lâu. P1 cũng nhắc việc quên chuyển sau khi app ngân hàng hoặc Wi-Fi gặp trục trặc, song chưa kể một sự kiện đủ cụ thể để kiểm chứng giả thuyết B. Ví dụ người nhận mới lại là người bán đồ ăn, không phải bạn bè/người thân. Vì vậy, cuộc phỏng vấn gợi ra hướng cần tìm hiểu tiếp chứ chưa đủ để kết luận về người nhận mới trong P2P.
3. **Tôi sẽ làm gì khác lần sau?** Bản ghi chỉ khoảng 5 phút 16 giây, ngắn hơn lượt phỏng vấn 15 phút dự kiến; lần sau tôi sẽ dành thêm thời gian để đào sâu thay vì chuyển câu hỏi quá nhanh. Tôi cũng sẽ hỏi ít câu gợi ý lựa chọn hơn. Thay vì hỏi người tham gia mất thời gian ở bước tìm người nhận hay nhập tiền/nội dung, tôi sẽ để họ kể quy trình trước rồi hỏi lần lượt: “Sau đó bạn làm gì?”, “Bạn dùng cách nào trong lần hôm qua?” và “Chuyện gì xảy ra sau khi gửi ảnh giao dịch cho bạn?”. Tôi sẽ hỏi rõ thời điểm, cách biết số tiền, chuyển ngay hay để sau, kết quả xử lý giao dịch nhầm và mức độ lặp lại. Cuối cùng, tôi sẽ phân biệt rõ lời kể về một sự kiện cụ thể với thói quen nói chung, ghi riêng điều chưa biết, và kiểm tra transcript với bản ghi trước khi trích dẫn.

### Phùng Thị Nhài · 2A202603725

1. …
2. …
3. …

### Trần Thị Hà Anh · *(mã học viên)*

1. …
2. …
3. …

---

## 6. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Chuyển giọng nói thành chữ cho 3 bản ghi (Whisper / faster-whisper) | Cả nhóm | Nhận dạng sai nhiều từ tiếng Việt (vd. “chuyển tiền” → “chuyên”, “mã” → “mả”), không tách người nói | Giữ nguyên transcript, không sửa ý; khi trích quote thì nghe lại bản ghi và ghi rõ “transcript tự động” |
| Soạn Conversation Guide Chặng 2 | Các thành viên | Có câu hỏi dạng chọn sẵn đáp án có thể dẫn dắt | Rà soát theo checklist: không lộ solution, không hỏi ý kiến/tương lai, neo “lần gần nhất” |
| Tóm tắt transcript thành Interview Record P1 | Hoàng Minh Diệp | AI có xu hướng điền thông tin không có trong transcript | Chỉ giữ những gì có trong transcript kèm mốc thời gian; ghi rõ phần “chưa rõ”, “cần xác minh” |
| Rà soát Interview Record P3 | Trần Thị Hà Anh | Phần câu hỏi D lộ solution và hỏi ý kiến | Đánh dấu phần đó **không tính là evidence** |
| Soạn bản nháp Chặng 1–4 (capability, Pain A/B, Big 3, kịch bản phỏng vấn, bảng tổng hợp, insight) và format các file đề | Trần Thị Hà Anh (Claude Code) | Đề yêu cầu 15 phút đầu tự suy luận không dùng AI, nên bản nháp chỉ dùng để đối chiếu. AI gợi ý “đi theo cặp, một người hỏi một người ghi”, mâu thuẫn với cách tổ chức Chặng 3 | Sửa phân công: mỗi người tự hỏi, dùng ghi âm thay người ghi chép |
| Gộp Interview Record của cả nhóm vào một file | Trần Thị Hà Anh (Claude Code) | AI chép nhầm câu chuyện shipper của Nhài vào mục P1 | Đối chiếu với bản của Diệp và Nhài trên repo, đặt lại đúng P1, P2, P3 |

> Các ô *(ghi tên)* / *(bổ sung)*: nhóm điền đúng người đã dùng và điều đã sửa thực tế.
