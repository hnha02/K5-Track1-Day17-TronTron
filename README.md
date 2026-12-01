# K5-Track1-Day17-TronTron

Lab ngày 17 · Problem Interview. Danh sách thành viên xem ở [TEAM.md](TEAM.md).

---

## 1. Case đã chọn

**Case 3 — Ví điện tử: Chuyển tiền bằng một câu.** Đề bài đầy đủ: [debai.md](debai.md).

> Người dùng gõ hoặc nói một câu như *“chuyển 200 nghìn cho Lan tiền cơm hôm qua”*. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để nhận ra người nhận, điền số tiền và lời nhắn, hiện màn xác nhận, rồi chuyển khi người dùng xác nhận bằng PIN hoặc vân tay.

---

## 2. Problem Hypothesis Brief

Bản đầy đủ: [chang1_case3.md](chang1_case3.md).

**Capability trung tính:** giúp người dùng đi từ ý định “trả tiền cho người này, khoản này” đến một lệnh chuyển đúng người, đúng số tiền, có lý do rõ ràng, với ít công sức và ít sai sót hơn hiện tại. Người dùng vẫn giữ quyền quyết định cuối cùng.

**Actor điều tra trước:** người chuyển tiền, tức user ví đã chuyển tiền cho bạn bè hoặc người thân trong 7 ngày qua. Nhánh dự phòng: người ứng tiền trước.

**JTBD:** Khi tôi vừa được người khác trả hộ một khoản nhỏ, tôi muốn trả lại đúng người, đúng số tiền ngay lúc đó mà không mất công, để không phải nhớ khoản nợ và giữ quan hệ sòng phẳng.

**Pain Hypothesis A (điều tra trước):** khi cần trả lại một khoản nhỏ cho người quen, người chuyển gặp khó trong việc tạo lệnh chuyển nhanh và đúng vì phải qua nhiều bước để xác định người nhận (tìm STK, chọn ngân hàng, phân biệt người trùng tên) và tự gõ số tiền, nội dung. Hậu quả là mất thời gian, đôi khi chuyển nhầm, hoặc ngại thao tác nên để sau.

**Pain Hypothesis B (cạnh tranh):** barrier thật là không biết chính xác phần mình bao nhiêu, và lúc phát sinh khoản nợ thì đang bận nên không chuyển ngay. Hậu quả là quên trả, người ứng tiền phải nhắc.

**Điều có thể bác bỏ A:** người dùng chuyển cho người quen chỉ mất vài giây nhờ danh sách gần đây hoặc QR; lý do trì hoãn nằm ở số tiền hoặc thời điểm; pain lớn nhất nằm ở người ứng tiền.

---

## 3. Conversation Guide

Bản đầy đủ: [chang2_case3.md](chang2_case3.md). Kịch bản 15 phút dùng khi phỏng vấn: [chang3_case3.md](chang3_case3.md#3-kịch-bản-15-phút).

**Big 3:**

1. ⚠️ *(câu “đáng sợ”)* Trong lần chuyển gần nhất, chỗ vướng thật nằm ở bước tìm người nhận và nhập thông tin (A), hay ở việc chốt số tiền và nhớ để trả (B)?
2. Pain có gây hậu quả thật không, hay chỉ là bất tiện nhỏ?
3. Tình huống có lặp lại với người nhận mới hoặc đa dạng không, và người dùng đang tự xoay xở thế nào?

**Tiêu chí tuyển:** người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong 7 ngày gần đây.

**Story opener:** *“Kể mình nghe về lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân, từ lúc bạn biết mình cần chuyển cho đến lúc chuyển xong?”*

---

## 4. Insight Summary

Bản đầy đủ, gồm bảng gom insight và phần đối chiếu: [chang4_case3.md](chang4_case3.md). Interview Record của từng người: [chang3_case3.md](chang3_case3.md#5-interview-record--mỗi-người-điền-một-bản).

**Insight 1. Với người nhận quen, chuyển tiền đã đủ nhanh; người dùng không thấy đây là vấn đề.**

> P2: *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”*
> P3: *“Mình thường chọn từ danh sách người nhận gần đây hoặc lịch sử giao dịch để không phải nhập lại số tài khoản.”*

**Insight 2. Công sức thật nằm ở việc đưa thông tin người nhận mới (STK, ảnh QR nhận qua tin nhắn) sang app ngân hàng, và người nhận mới thường là người bán hoặc shipper.**

> P2: *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”*
> P1 (hành vi): người bán gửi ảnh mã qua Zalo, P1 tải ảnh rồi mở app ngân hàng để quét.

**Insight 3. Nhập sai gây hậu quả thật, và danh sách người nhận đã lưu cũng có thể là nguồn gây nhầm.**

> P1: *“mình nhập dư 1 số không”*, sau đó phải chụp màn hình giao dịch gửi bạn để xử lý.
> P2: *“mình điền tài khoản của trung tâm vào nhưng mà khi mà chuyển khoản thì nó lại nhảy sang tài khoản của bạn mình và lúc đấy mình lại không biết.”*

**Giả thuyết của nhóm: bị bác bỏ một phần, phần còn lại chưa đủ bằng chứng.** Với người nhận quen, bước xác định người nhận không phải barrier. Pain chỉ còn ở người nhận mới, nhưng chủ yếu là người bán, shipper, nằm ngoài situation nhóm đặt ra. Ba cuộc phỏng vấn chưa đủ để kết luận chắc chắn.

**Ẩn số còn lại:** tỉ lệ người nhận mới so với người nhận quen; giải thích B có thật không khi hỏi kỹ một lần quên cụ thể; pain của người ứng tiền trước khi chia tiền nhóm; pain khi trả người bán, shipper có đủ lớn và thường xuyên không.

**Giới hạn dữ liệu:** bản ghi P1 chỉ khoảng 5 phút; P2 không đúng tiêu chí tuyển (chỉ chuyển cho shipper); P3 hỏi dạng “bạn thường…” và phần cuối nhắc thẳng solution, nên câu trả lời phần đó không tính là evidence.

---

## 5. Reflection

Xem [chang4_case3.md](chang4_case3.md#4-reflection). Mỗi thành viên có ba câu, ghi họ tên và mã học viên ở đầu phần của mình.

---

## 6. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai hoặc hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Format các file đề (round1–4) sang Markdown | Trần Thị Hà Anh (Claude Code) | Không đáng kể | Giữ nguyên nội dung đề |
| Soạn bản nháp Chặng 1: capability, chuỗi change, actor, JTBD, Pain A/B, evidence map, parking lot | Trần Thị Hà Anh (Claude Code) | Đề yêu cầu 15 phút đầu tự suy luận không dùng AI; bản nháp AI cần được đối chiếu với suy luận của từng người. AI chọn A vì đó là giả định của directive, nhưng tự ghi nhận rủi ro là app ngân hàng đã có “chuyển gần đây” | Dùng bản nháp làm khung đối chiếu; phỏng vấn sau đó đúng là cho thấy A yếu với người nhận quen |
| Soạn Big 3, Conversation Guide, probe bank, kịch bản 15 phút | Trần Thị Hà Anh (Claude Code) | AI gợi ý “đi theo cặp, một người hỏi một người ghi”, mâu thuẫn với cách tổ chức của Chặng 3 (mỗi người ghép riêng với một người ngoài nhóm) | Sửa lại phần phân công: mỗi người tự hỏi, dùng ghi âm thay người ghi chép |
| Điền Interview Record từ script phỏng vấn, gom bảng tổng hợp | Trần Thị Hà Anh (Claude Code) | AI chép nhầm câu chuyện shipper của Nhài vào mục P1 | Đối chiếu với bản của Diệp và Nhài trên repo, đặt lại đúng P1 (Diệp), P2 (Nhài), P3 (Hà Anh) |
| Chỉ ra điểm yếu trong script phỏng vấn P3 | Trần Thị Hà Anh (Claude Code) | — | Đánh dấu phần câu hỏi nhắc thẳng solution là không tính evidence; ghi vào giới hạn dữ liệu |
| Soạn bản nháp Insight Summary và README | Trần Thị Hà Anh (Claude Code) | Bản nháp reflection của Hà Anh do AI viết dựa trên script, có thể không đúng trải nghiệm thật | Hà Anh đọc lại và tự sửa reflection |
| ……… | Hoàng Minh Diệp | ……… | ……… |
| ……… | Phùng Nhài | ……… | ……… |
