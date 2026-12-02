# K5-Track1-Day17 · Nhóm TronTron

Danh sách thành viên: xem [TEAM.md](TEAM.md).

 Bản ghi, transcript và notes phỏng vấn nằm trong [interview/](interview/).

| Interviewer | Người tham gia | Notes | Bản ghi | Transcript |
|---|---|---|---|---|
| Hoàng Minh Diệp | P1 | [notes](interview/2A202603764-notes.md) | [m4a](interview/2A202603764-recording.m4a) | [md](interview/2A202603764-transcript.md) |
| Phùng Thị Nhài | P2 | [notes](interview/2A202603725-notes.md) | [m4a](interview/2A202603725-recording.m4a) | [md](interview/2A202603725-transcript.md) |
| Trần Thị Hà Anh | P3 | [notes](interview/2A202603887-notes.md) | [m4a](interview/2A202603887-recording.m4a) | [md](interview/2A202603887-transcript.md) |

---

## 1. Case đã chọn

Trên ví điện tử có ô **“Nói hoặc gõ”**. Người dùng gõ hoặc nói một câu, ví dụ *“chuyển 200 nghìn cho Lan tiền cơm hôm qua”*. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để:

1. Nhận ra người nhận.
2. Điền số tiền và lời nhắn.
3. Hiện màn xác nhận đã điền sẵn.
4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

### Mô tả solution

| Thành phần | Solution đã mô tả |
|---|---|
| **Trigger** | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| **Input** | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| **AI action** | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| **Output** | Lệnh chuyển tiền đã điền sẵn |
| **User control** | Người dùng xem lại và xác nhận trước khi chuyển |

### Người phù hợp để phỏng vấn

Trong **bảy ngày gần đây** đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng.

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

### 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case 3 — Ví điện tử: Chuyển tiền bằng một câu

**Solution directive (nguyên văn):**

> Trên ví điện tử có ô “Nói hoặc gõ”. Người dùng gõ hoặc nói một câu, ví dụ “chuyển 200 nghìn cho Lan tiền cơm hôm qua”. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

**Phần đang mô tả giao diện / feature / công nghệ:**

- Ô “Nói hoặc gõ” là giao diện.
- Nhận giọng nói và hiểu câu tự nhiên là công nghệ.
- Dùng danh bạ và lịch sử để đoán người nhận là cách AI làm.
- Màn xác nhận điền sẵn, PIN hoặc vân tay là luồng UI và bảo mật.

**Capability trung tính:**

> Giúp người dùng đi từ ý định “trả tiền cho người này, khoản này” đến một lệnh chuyển **đúng người, đúng số tiền, có lý do rõ ràng**, với ít công sức và ít sai sót hơn hiện tại. Người dùng vẫn giữ quyền quyết định cuối cùng.

**Cách triển khai được giao không phải cách duy nhất.** Cùng capability đó có thể đạt bằng danh sách người hay chuyển, yêu cầu thanh toán từ phía người nhận, chia hoá đơn nhóm, hoặc QR (xem mục Parking Lot).

---

### 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

> **Solution** → User **chọn gõ hoặc nói một câu** thay vì đi luồng chuyển tiền cũ → Lệnh được tạo **nhanh hơn, ít nhầm người hơn, có lời nhắn rõ hơn** → User **chuyển ngay lúc phát sinh**, không để sau, ít phải sửa hay tra soát → **Outcome**

**Các thay đổi được kỳ vọng:**

1. **Hành vi:** user tin máy đoán đúng người nhận, và chủ động dùng câu lệnh thay cho thao tác tìm người nhận, nhập số tiền, gõ nội dung. *Đây là mắt xích yếu nhất: nếu user không đổi thói quen thì không có gì xảy ra tiếp.*
2. **Kết quả trực tiếp:** thời gian từ lúc có ý định đến lúc chuyển xong giảm; tỉ lệ chọn nhầm người nhận (trùng tên, nhiều tài khoản) giảm; lời nhắn được điền đầy đủ hơn.
3. **Trạng thái về sau:** khoản nợ nhỏ được trả ngay và đúng, người nhận đối soát dễ hơn. Với ví thì giao dịch P2P tăng, khiếu nại chuyển nhầm giảm.

**Output và outcome:**

- **Output** (team tạo ra được): lệnh chuyển tiền đã điền sẵn.
- **Outcome** (team chỉ ảnh hưởng được): user chuyển nhanh hơn, đúng hơn, thường xuyên hơn trên ví.
- Nếu user vẫn quen bấm “Chuyển gần đây” hoặc quét QR thì solution không tạo ra outcome.

---

### 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người chuyển tiền** (user ví, trả lại tiền cho bạn bè, người thân) | Mở app, tìm người nhận hoặc STK, nhập số tiền, nội dung, xác thực | Mất thời gian tìm người nhận, nhầm người trùng tên, không biết phải trả bao nhiêu, để sau rồi quên | Chuyển nhanh, đúng, không phải nghĩ nhiều |
| **Người nhận / người ứng tiền trước** (ví dụ “Lan” trả hộ cả bàn) | Chờ tiền, theo dõi ai đã trả, nhắc người chưa trả | Ngại đòi tiền, nhận tiền không có nội dung nên không biết của ai, sổ sách lộn xộn | Được trả đúng và đủ mà không phải nhắc |
| **Công ty ví** | Xử lý giao dịch, hỗ trợ tra soát chuyển nhầm | Chi phí CSKH khi chuyển nhầm; user chuyển sang app ngân hàng để chuyển P2P | Tăng giao dịch P2P, giữ chân user, giảm khiếu nại |
| **Người ít rành công nghệ** (người lớn tuổi) | Nhờ con cháu chuyển hộ, hoặc đọc STK cho người khác nhập | Phụ thuộc người khác, sợ bấm sai | Tự chuyển được bằng lời nói |

**Actor nhóm chọn để điều tra trước:** Người chuyển tiền: user ví đã chuyển tiền P2P cho bạn bè hoặc người thân trong 7 ngày qua.

**Vì sao chọn nhánh này:** đây là người trực tiếp dùng solution và là người *phải đổi hành vi* để outcome xảy ra. Tiêu chí phỏng vấn của đề bài cũng nhắm đúng nhóm này.

**Nhánh giữ lại để kiểm chứng sau:** có thể pain chính lại nằm ở **người ứng tiền trước** (phải nhắc, phải đối soát), chứ không ở người chuyển. Khi phỏng vấn, nếu user kể nhiều về việc *bị nhắc* hoặc *phải đi đòi* thì cần quay lại nhánh này.

---

### 4. Situation & Job — User đang cố làm gì trong tình huống nào?

| Bước | Mô tả |
|---|---|
| **Tình huống bắt đầu** | Vừa ăn trưa với đồng nghiệp, một người trả hết. Mọi người cần trả lại phần của mình. |
| **→ User muốn hoàn thành việc gì** | Trả lại đúng người, đúng số tiền, càng sớm càng tốt để không nợ và không bị nhắc |
| **→ Hiện tại họ làm như thế nào** | Hỏi lại “mình bao nhiêu?”. Mở app ngân hàng hoặc ví, tìm người nhận trong danh sách gần đây, nếu không có thì xin STK hoặc QR. Nhập số tiền, gõ hoặc để mặc định nội dung, xác thực bằng vân tay. |
| **→ Điểm bắt đầu gặp vướng mắc** | Chưa có STK của người nhận; danh bạ có nhiều “Lan”; không nhớ chính xác số tiền; đang bận nên “tí về chuyển”, rồi quên. |

**Mô tả Situation & Job:**

> Khi **vừa được bạn bè hoặc đồng nghiệp trả hộ một khoản chi chung** (tiền cơm, tiền taxi, tiền quà), **người chuyển tiền** đang cố **trả lại đúng người, đúng số tiền, sớm nhất có thể** bằng cách **mở app ngân hàng hoặc ví, tìm người nhận, tự nhập số tiền và nội dung, rồi xác thực**.

**JTBD Hypothesis:**

> Khi **tôi vừa được người khác trả hộ một khoản nhỏ**, tôi muốn **trả lại đúng người, đúng số tiền ngay lúc đó mà không mất công**, để có thể **không phải nhớ khoản nợ và giữ quan hệ sòng phẳng**.

*Kiểm tra:* job này vẫn tồn tại khi bỏ AI và ví điện tử, vì trước đây người ta trả tiền mặt cũng để làm đúng việc này.

---

### 5. Pain — Viết các cách giải thích cạnh tranh

**Pain Hypothesis A: barrier nằm ở thao tác tạo lệnh**

> Khi **cần trả lại một khoản nhỏ cho người quen**, **người chuyển tiền** gặp khó khăn trong việc **tạo lệnh chuyển nhanh và đúng** vì **phải đi qua nhiều bước để xác định người nhận (tìm STK, chọn ngân hàng, phân biệt người trùng tên) và tự gõ số tiền, nội dung**, dẫn đến **mất thời gian, đôi khi chuyển nhầm người, hoặc ngại thao tác nên để sau**.

**Pain Hypothesis B: barrier nằm ở thông tin và thời điểm, không phải thao tác**

> Khi **cần trả lại một khoản chi chung**, **người chuyển tiền** gặp khó khăn trong việc **trả đúng và đúng lúc** vì **không biết chính xác phần mình là bao nhiêu và lúc phát sinh khoản nợ thì đang bận nên không chuyển ngay**, dẫn đến **quên trả, người ứng tiền phải nhắc, cả hai bên đều ngại**.

*Vì sao B cạnh tranh với A:* nếu B đúng, việc nhập lệnh vốn đã nhanh, ví dụ chỉ mất khoảng 15 giây nhờ danh sách “chuyển gần đây”. Khi đó một ô nhập bằng câu nói gần như không giải quyết được gì. Thứ user cần sẽ là cách chốt số tiền và nhắc đúng lúc, chẳng hạn chia hoá đơn hoặc yêu cầu thanh toán.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:**

- A là giả định ngầm mà solution directive đang đặt cược vào. Nếu A sai, directive mất nền tảng, nên cần kiểm tra A trước.
- A dễ bác bỏ bằng evidence cụ thể: chỉ cần hỏi user về lần chuyển gần nhất xem họ mất bao lâu, vướng ở bước nào.
- Cùng một buổi phỏng vấn về lần chuyển gần nhất cũng sẽ lộ ra evidence cho B. Nhóm sẽ ghi lại cả hai.

---

### 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một lần cụ thể trong 7 ngày qua: chuyển cho ai, khoản gì, lúc nào, ở đâu | Không nhớ lần nào cụ thể; chuyển P2P rất hiếm; chủ yếu trả tiền mặt |
| **Pain có ý nghĩa** | User kể đã mất công ở bước tìm người nhận hoặc STK (phải nhắn xin STK, lướt danh bạ, chọn nhầm ngân hàng); có cảm xúc rõ (bực, sợ nhầm) | Người nhận luôn có sẵn trong “gần đây”, bấm vài cái là xong; user mô tả việc chuyển là “bình thường, nhanh mà” |
| **Workaround tồn tại** | Chụp lại QR hoặc STK của bạn bè, lưu danh bạ thụ hưởng, nhờ người nhận gửi QR, copy STK từ tin nhắn | Không cần workaround nào; luồng hiện tại đã đủ |
| **Consequence tồn tại** | Đã từng chuyển nhầm người hoặc tài khoản, phải tra soát; đã từng hoãn chuyển vì ngại thao tác rồi quên | Chưa từng nhầm; khi trì hoãn thì lý do là chưa biết số tiền hoặc quên (nghiêng về B) chứ không phải ngại thao tác |
| **Pattern có lặp** | Chuyển P2P nhiều lần mỗi tuần; nhiều người nhận khác nhau, có người mới | Chỉ chuyển cho 1–2 người cố định (bố mẹ, người yêu), vốn đã ghim sẵn |

---

### Chốt Problem Hypothesis và park solution

**Problem Hypothesis nhóm mang sang Chặng 2:**

> Người dùng ví thường xuyên phải trả lại các khoản nhỏ cho bạn bè hoặc người thân (tiền cơm, tiền góp chung). Họ tốn công và dễ sai nhất ở **bước xác định người nhận và nhập thông tin chuyển tiền**, đặc biệt khi người nhận chưa có trong danh sách gần đây hoặc trùng tên. Hậu quả là họ trì hoãn, đôi khi chuyển nhầm, hoặc phải nhắn hỏi lại.

**Điều gì phải đúng để giả thuyết đứng vững:**

- Tình huống chuyển P2P khoản nhỏ xảy ra **vài lần mỗi tuần**, và người nhận **không cố định**.
- Trong toàn bộ quá trình, **bước tìm người nhận và nhập thông tin** là chỗ tốn công hoặc gây lo lắng nhất, hơn việc chốt số tiền hay nhớ phải trả.
- Có **hậu quả thật đã xảy ra**: từng chuyển nhầm, từng hoãn chuyển vì ngại thao tác, từng phải xin STK.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**

- Đa số user nói chuyển cho người quen chỉ mất vài giây nhờ “chuyển gần đây” hoặc QR, và không kể được lần nào bị vướng. **Bác bỏ A.**
- Lý do chuyển trễ hoặc quên chủ yếu là *chưa biết phải trả bao nhiêu* hoặc *lúc đó bận*. **Chuyển sang B**, và solution nên đi về hướng chia hoá đơn hoặc nhắc trả.
- Pain lớn nhất được kể từ phía **người ứng tiền** (phải đòi, phải đối soát). **Đổi actor.**
- User ngại nói số tiền và tên người nhận thành tiếng nơi công cộng, hoặc không tin AI chọn đúng người. Pain có thể có thật, nhưng hình thức nhập bằng câu không phù hợp.

#### Solution Parking Lot

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Ô “Nói hoặc gõ”: hiểu câu tự nhiên, tự điền người nhận, số tiền, lời nhắn (directive gốc) | AI |
| 2 | Gợi ý người nhận và số tiền theo ngữ cảnh: giờ trưa gợi ý người hay ăn cùng, kèm số tiền thường chuyển | AI |
| 3 | Chia hoá đơn nhóm: người trả chụp hoá đơn, app tách phần từng người và gửi yêu cầu thanh toán | AI (đọc hoá đơn) hoặc không AI (nhập tay) |
| 4 | **Yêu cầu thanh toán** từ người nhận: Lan gửi link hoặc QR có sẵn số tiền và nội dung, người trả chỉ cần bấm xác nhận | Không sử dụng AI |
| 5 | Hiện ảnh đại diện, 4 số cuối STK và “lần chuyển gần nhất” để phân biệt người trùng tên trước khi xác nhận | Không sử dụng AI |
| 6 | Nhắc trả tiền: đặt lời nhắn “trả Lan 200k” khi chưa chuyển được ngay, đến giờ bấm một chạm là chuyển | Không sử dụng AI |

---

> ### ✅ Tự kiểm CHECKPOINT 1
>
> - [x] Đủ chuỗi **Solution → Change → Actor → Situation & Job → Pain → Evidence**
> - [x] Có **hai cách giải thích cạnh tranh** (A: thao tác tạo lệnh; B: thông tin và thời điểm)
> - [x] Nói rõ **điều gì làm giả thuyết A sai** (chuyển gần đây đã đủ nhanh; lý do trì hoãn nằm ở số tiền hoặc thời điểm; pain nằm ở người ứng tiền)

---

## 3. Conversation Guide (Chặng 2)

### 1. Chốt Big 3

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 ⚠️ **Câu “đáng sợ”** | Trong lần chuyển gần nhất, **chỗ vướng thật sự nằm ở đâu**: tìm người nhận và nhập thông tin (A), hay chốt số tiền và nhớ để trả (B)? | Trình tự cụ thể từ lúc phát sinh khoản nợ đến lúc tiền đi; bước nào user phải dừng lại, mở app khác, nhắn hỏi; mất khoảng bao lâu | User chọn người nhận trong “chuyển gần đây” hoặc quét QR, xong trong vài giây; chỗ vướng là *“chưa biết phần mình bao nhiêu”* hoặc *“để tối về chuyển”*. **Chuyển sang B.** |
| 2 | Pain có **gây hậu quả thật** không, hay chỉ là bất tiện nhỏ? | Lần cụ thể đã chuyển nhầm người hoặc tài khoản, phải tra soát; lần phải nhắn xin STK; lần hoãn chuyển rồi quên và bị nhắc | Không kể được lần nào nhầm hay trễ; user nói “cũng bình thường, quen rồi”. **Pain quá nhỏ để giải.** |
| 3 | Tình huống có **lặp lại với người nhận mới hoặc đa dạng** không, và user đang **tự xoay xở** thế nào? | Số lần chuyển P2P trong tuần; có người nhận lần đầu không; workaround: chụp lưu QR, lưu danh bạ thụ hưởng, copy STK từ tin nhắn | Chỉ chuyển cho 1–2 người cố định (bố mẹ, người yêu) đã ghim sẵn; không có workaround nào. **Pain không lặp, A yếu.** |

---

### 2. Conversation Guide

#### Tiêu chí tuyển người

> Chúng tôi cần nói chuyện với người đã **chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng** trong vòng **7** ngày gần đây.

Ưu tiên người có chuyển cho **người ngoài gia đình** (bạn bè, đồng nghiệp) và đã từng **góp hoặc trả lại một khoản chi chung**.

#### Recruitment check

> “Trong tuần vừa rồi bạn có chuyển tiền cho bạn bè hay người thân qua app không? Lần đó là chuyển cho ai, khoản gì?”

*Đạt khi* user kể được một lần cụ thể (người nhận và khoản tiền) trong 7 ngày. *Không đạt* nếu chỉ thanh toán cửa hàng, trả hoá đơn hoặc nhận lương.

#### Lời mở đầu

> “Chào bạn, cảm ơn bạn dành khoảng 15 phút. Nhóm mình đang tìm hiểu xem mọi người trả tiền qua lại với bạn bè, người thân trong cuộc sống hằng ngày như thế nào. Không có câu trả lời đúng sai, mình chỉ muốn nghe lại những chuyện đã thật sự xảy ra, càng chi tiết càng tốt. Mình ghi chú lại nhé? Mình sẽ không ghi tên hay số tài khoản của bạn.”

*Không nhắc tới:* AI, giọng nói, “gõ một câu”, tính năng mới, hay tên ví cụ thể.

#### Story opener

> “Kể mình nghe về **lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân**, từ lúc bạn biết mình cần chuyển cho đến lúc chuyển xong?”

Để user kể hết, không cắt ngang. Ghi lại: **ai, khoản gì, lúc nào, đang ở đâu, chuyển ngay hay để sau**.

#### Big 3 Questions

| # | Điều cần học | Câu hỏi sẽ dùng |
|---|---|---|
| 1 | Chỗ vướng thật nằm ở đâu (A hay B) | **a.** “Lúc biết là phải trả, bạn đã biết chính xác số tiền chưa? Bạn biết bằng cách nào?” <br> **b.** “Bạn chuyển ngay lúc đó hay để sau? Vì sao?” <br> **c.** “Bạn mở app lên rồi làm những bước nào? Có bước nào bạn phải dừng lại, mở chỗ khác hoặc hỏi ai không?” |
| 2 | Pain có gây hậu quả thật không | **a.** “Đã có lần nào bạn chuyển nhầm người, nhầm tài khoản hoặc nhầm số tiền chưa? Lần gần nhất là khi nào, sau đó bạn xử lý thế nào?” <br> **b.** “Có lần nào bạn quên trả, hoặc bị người ta nhắc chưa? Kể mình nghe lần đó.” |
| 3 | Pattern có lặp và workaround hiện tại | **a.** “Trong tuần vừa rồi bạn đã chuyển cho những ai? Có ai là lần đầu bạn chuyển không?” <br> **b.** “Lần chuyển cho người mới gần nhất, bạn lấy số tài khoản của họ thế nào?” <br> **c.** “Với những người hay chuyển, bạn có làm gì để chuyển cho nhanh không?” |

#### Probe bank

Chỉ dùng khi cần đào sâu câu chuyện.

**Chung:**

- “Lúc đó chuyện gì xảy ra tiếp theo?”
- “Bạn đã làm gì?”
- “Vì sao bạn chọn cách đó?”
- “Phần nào khó nhất?”
- “Bạn đã thử cách nào khác chưa?”
- “Việc đó kéo theo hậu quả gì?”
- “Lần gần nhất trước đó là khi nào?”

**Riêng cho case này:**

- *Hành vi:* “Lúc đó bạn đang ở đâu, đang làm gì?” · “Từ lúc mở app đến lúc xong mất khoảng bao lâu?” · “Bạn có cho mình xem lại giao dịch đó trong app không?” (chỉ xem tên người nhận và nội dung, không xem số dư)
- *Workaround:* “Bạn lấy số tài khoản từ đâu: tin nhắn, ảnh QR hay hỏi trực tiếp?” · “Bạn có lưu lại thông tin đó không? Lưu ở đâu?”
- *Hậu quả:* “Người nhận có nói gì không?” · “Bạn mất bao lâu để xử lý vụ nhầm đó?” · “Chuyện đó có làm bạn ngại hay khó xử không?”
- *Phân biệt A và B:* “Nếu lúc đó bạn đã biết chính xác số tiền, bạn có chuyển ngay không?”

#### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence (ví dụ cho case này) |
|---|---|---|
| Lời khen: *“Ý tưởng tìm hiểu này hay đấy”* | **Deflect** | “Cảm ơn bạn! Quay lại lần chuyển cho [tên] hôm đó, sau khi mở app thì bạn làm gì?” |
| Câu chung chung hoặc lời hứa tương lai: *“Mình hay quên lắm”*, *“Có app nhanh hơn thì chắc mình dùng”* | **Anchor** | “Lần gần nhất bạn quên là khi nào? Khoản gì, cho ai?” |
| Ý tưởng hoặc feature request: *“Giá mà nói một câu là app tự chuyển”* | **Dig** | “Nếu được vậy thì bạn làm được gì mà giờ chưa làm được? Hiện tại bạn đang xử lý chuyện đó ra sao?” |

#### Ghi chép sau mỗi buổi

| Mục | Ghi chú |
|---|---|
| Sự kiện được kể (ai, khoản gì, khi nào) | |
| Các bước thực tế và chỗ dừng lại | |
| Workaround đang dùng | |
| Hậu quả đã xảy ra | |
| Nghiêng về **A** / **B** / khác? Trích nguyên văn câu làm căn cứ | |
| Điều bất ngờ | |

---

### 3. Tự rà soát và phân công

- [x] **Không lộ solution:** lời mở đầu và câu hỏi không nhắc tới AI, giọng nói, “gõ một câu” hay màn xác nhận điền sẵn.
- [x] **Không hỏi ý kiến hay dự đoán tương lai:** mọi câu hỏi đều hỏi về chuyện đã xảy ra (“lần gần nhất”, “tuần vừa rồi”). Không có câu nào dạng “bạn có muốn…”, “bạn có dùng…”.
- [x] **Story opener neo vào “lần gần nhất”.**
- [x] **Big 3 Questions nối 1–1 với ba điều cần học.**
- [x] **Có câu có thể làm giả thuyết yếu đi:** 1a và 1b kiểm tra trực tiếp B; 3a có thể cho thấy người nhận cố định nên A yếu.
- [ ] **Interviewee đáp ứng tiêu chí tuyển:** xác nhận bằng recruitment check trước khi phỏng vấn.
- [ ] **Mỗi thành viên biết mình phỏng vấn ai:** điền bảng dưới.

| Thành viên | Interviewee | Đạt recruitment check? | Thời gian / hình thức | Vai trò (hỏi / ghi chép) |
|---|---|---|---|---|
| Hoàng Minh Diệp | P1 (người ngoài nhóm) | Có | 1–1, ghi âm | Tự hỏi, ghi âm thay người ghi chép |
| Phùng ThịNhài | P2 (người ngoài nhóm) | Không: chỉ chuyển cho shipper | 1–1, ghi âm | Tự hỏi, ghi âm thay người ghi chép |
| Trần Thị Hà Anh | P3 (người ngoài nhóm) | Có, một phần | 1–1, ghi âm | Tự hỏi, ghi âm thay người ghi chép |

*Cập nhật theo Chặng 3:* mỗi thành viên ghép riêng với một người ngoài nhóm và tự hỏi một mình, dùng ghi âm thay cho người ghi chép. Cố gắng có ít nhất một interviewee chủ yếu chuyển cho **người nhà cố định**, và một interviewee hay **góp tiền với bạn bè hoặc đồng nghiệp**, để thấy cả hai phía của câu hỏi 3.

---

> ### ✅ Tự kiểm CHECKPOINT 2
>
> - [x] Bắt đầu từ **một sự kiện gần đây** (lần chuyển gần nhất, trong 7 ngày)
> - [x] Ba câu hỏi chính **nối trực tiếp với Big 3**
> - [x] Probe bank đào được **hành vi – workaround – hậu quả**, có thêm probe để phân biệt A và B
> - [x] **Không để lộ** solution directive

---

### Cách tổ chức phỏng vấn (Chặng 3)

#### 1. Lịch 45 phút

| Phút | Việc |
|---|---|
| 0–5 | Mỗi thành viên ghép cặp với **một người ngoài nhóm**. Hỏi nhanh recruitment check. Mở sẵn app ghi âm trên điện thoại và bảng ghi chép |
| 5–20 | **Lượt 1:** bạn làm interviewer, phỏng vấn người kia về case của mình |
| 20–35 | **Lượt 2:** đổi vai, bạn trả lời phỏng vấn cho case của họ |
| 35–45 | Hoàn thiện Interview Record (thư mục `interview/`), quay lại nhóm, điền bảng tổng hợp (mục 4) |

Thứ tự hai lượt có thể đảo, miễn là mỗi người làm interviewer đủ 15 phút.

**Phân công:**

| Thành viên | Mã người tham gia | Đạt tiêu chí? |
|---|---|---|
| Thành viên 1: Hoàng Minh Diệp | P1 | Có — chuyển cho bạn cùng phòng trong 7 ngày qua |
| Thành viên 2: Phùng Thị Nhài | P2 | Không (chỉ chuyển cho shipper) |
| Thành viên 3: Trần Thị Hà Anh | P3 | Có, một phần (chưa có sự kiện cụ thể) |

> Không ghi tên thật của người được phỏng vấn vào file, chỉ dùng mã P1, P2, P3.

---

#### 2. Quy tắc cả nhóm phải nhớ

1. **Không cho người được ghép xem đề bài** hay bất kỳ file nào trong repo này.
2. **Không nhắc tới** AI, giọng nói, “gõ một câu là chuyển”, màn xác nhận điền sẵn.
3. **Không hỏi** “bạn có muốn…”, “bạn có dùng…”, “bạn thấy ý tưởng này thế nào”.
4. **Nói ít, nghe nhiều.** Bạn chỉ nên nói khoảng 20% thời gian. Im lặng 3 giây sau khi user trả lời, họ thường sẽ kể thêm.
5. Mỗi người **đi một mình** với người được ghép. Bản ghi âm thay cho người ghi chép, nên lúc hỏi chỉ cần ghi nhanh vài từ khoá và mốc thời gian.
6. **Khi trả lời cho người kia:** kể thật chuyện của mình, đừng đoán xem họ muốn nghe gì.

---

## 4. Insight Summary (Chặng 4)

### 1. Gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm |
|---|---|---|---|
| **Hoàng Minh Diệp** (P1) | **Làm:** khoảng một tháng trước chuyển nhầm cho bạn vì nhập thừa một số 0, phải vào lịch sử giao dịch chụp màn hình gửi bạn để xử lý (02:36–03:07). **Nói:** *“mình nhập dư 1 số không”* (02:45–02:48). **Làm:** đặt đồ ăn qua Zalo, người bán gửi ảnh mã, P1 tải ảnh rồi mở app ngân hàng để quét (03:38–04:01). | Sai sót nằm ở **số tiền**, không chỉ ở người nhận. Bước tốn công với người mới là **đưa ảnh QR từ app nhắn tin sang app ngân hàng**, và người mới đó là **người bán**. | **Chưa rõ.** Ủng hộ phần “dễ sai khi nhập”, nhưng sai ở số tiền chứ không ở người nhận; ví dụ người mới không phải bạn bè. |
| **Phùng Thị Nhài** (P2) | **Nói:** *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”* **Nói:** *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”* **Làm:** định chuyển tiền học cho trung tâm, giao dịch lại đi sang STK một người bạn đã lưu: *“nó lại nhảy sang tài khoản của bạn mình và lúc đấy mình lại không biết.”* | Với người nhận quen, việc chuyển đã đủ nhanh nhờ danh sách đã lưu. Công sức dồn vào **người nhận mới mỗi lần** (shipper). Danh sách người nhận đã lưu **có thể gây chuyển nhầm** khi người dùng vội. | **Bác bỏ** A ở nhóm người nhận quen. **Ủng hộ** A ở nhóm người nhận mới, nhưng ngoài bối cảnh P2P. **B không thấy** (số tiền luôn biết trước). |
| **Trần Thị Hà Anh** (P3) | **Nói:** *“…mình cũng hay sử dụng các cái [app ngân] hàng để thực hiện [chuyển] khoảng 2-3 lần một ngày.”* (00:32–00:43) · *“Mình thấy trong việc chuyển tiền thì mất thời gian nhất có lẽ là việc nhập số tài khoản và số tiền.”* (01:42–01:48) · *“…mình thường chọn những [người] mà mình hay chuyển từ danh sách gần đây thì việc đấy mình cảm thấy có tiện lợi hơn.”* (04:31–04:43) · *“…đến khi các bạn đã nhắc thì mình mới nhớ ra là phải chuyển lại.”* (03:33–03:37) | Chuyển cho bạn bè rất thường xuyên khi chia tiền ăn. Lặp lại pattern của P2: người quen thì chọn từ danh sách gần đây, người mới thì phải tìm thông tin tài khoản trong tin nhắn. Có tín hiệu B khi chia tiền nhóm. *Tất cả là mô tả chung, chưa có một lần cụ thể.* | **Chưa rõ.** Ủng hộ A với người nhận mới, bác bỏ A với người quen, có tín hiệu B. Độ tin cậy thấp. |

---

### 2. Đối chiếu với giả thuyết

**1. Điều gì lặp lại ở 2 người trở lên?**

| Hành vi hoặc tình huống | P1 | P2 | P3 |
|---|---|---|---|
| Người nhận quen đã được lưu sẵn hoặc chọn từ danh sách gần đây | ✓ | ✓ | ✓ |
| Với người nhận mới: lấy STK hoặc ảnh QR từ tin nhắn rồi chuyển sang app ngân hàng | ✓ (người bán, Zalo) | ✓ (shipper) | ✓ (bạn gửi mã hoặc STK qua tin nhắn) |
| Đã chuyển nhầm hoặc suýt nhầm | ✓ nhầm số tiền | ✓ nhầm người nhận | ✓ suýt nhầm người, suýt nhầm số tiền |
| Quên chuyển và được người kia nhắc | ✓ (gắn với app, Wi-Fi) | | ✓ (chia tiền nhóm) |

**2. Giả thuyết nào có bằng chứng ủng hộ, giả thuyết nào bị bác bỏ?**

- **A với người nhận quen** (phần lớn các lần chuyển cho bạn bè, người thân): **bị bác bỏ**. Cả 3 người đều đã có danh sách lưu sẵn, P2 nói thẳng là chưa gặp vấn đề gì.
- **A với người nhận mới:** **có bằng chứng ủng hộ** ở cả 3 người. Nhưng ở P1 và P2, người nhận mới là **người bán, shipper**, nằm ngoài situation “trả tiền cho bạn bè, người thân” mà nhóm đặt ra.
- **“Dễ sai” trong A:** **có bằng chứng ủng hộ**. Cả 3 đều đã nhầm hoặc suýt nhầm. Nhưng 2 trong 3 lần là **nhầm số tiền**, chứ không phải nhầm người nhận như giả thuyết nhấn mạnh.
- **B (quên, chưa biết số tiền):** **chưa rõ**. P1 và P3 có nhắc chuyện quên và bị nhắc nhưng chưa ai kể được một lần cụ thể. Phần “không biết phải trả bao nhiêu” **không ai nhắc tới**; P2 còn nói số tiền luôn biết trước.

**3. Điều bất ngờ, nằm ngoài giả thuyết ban đầu**

- Pain về người nhận mới xuất hiện rõ nhất khi **trả tiền cho người bán, shipper** qua ảnh QR hoặc STK gửi trong tin nhắn, không phải khi trả tiền cho bạn bè.
- **Danh sách người nhận đã lưu là một nguồn gây nhầm** (P2). Đây là cảnh báo trực tiếp cho solution directive, vốn dựa vào danh bạ và lịch sử để tự chọn người nhận.
- P1 nhắc tới chuyện **app ngân hàng hoặc Wi-Fi không ổn định** làm chuyển trễ. Đây là một barrier nhóm chưa hề nghĩ tới.

**4. Điều vẫn chỉ là giả định, cần kiểm ở ngày 19**

- Tỉ lệ các lần chuyển cho **người nhận mới** so với **người nhận quen** trong một tuần là bao nhiêu? Có thể đếm từ lịch sử giao dịch của người dùng.
- B có thật không, nếu hỏi kỹ **một lần quên cụ thể** (khoản gì, trễ bao lâu, bị nhắc mấy lần)?
- Với tình huống chia tiền nhóm, pain có nằm ở **người ứng tiền trước** (phải nhắc, phải đối soát) hơn là ở người chuyển không?
- Người dùng mất bao lâu, thực tế đo được, để đưa ảnh QR hoặc STK từ app nhắn tin sang app ngân hàng?

---

### Bảng so sánh P1, P2, P3

| | P1 | P2 | P3 |
|---|---|---|---|
| Đúng tiêu chí? | Có — trả bạn cùng phòng tiền cơm hôm qua | Không — 7 ngày qua chỉ chuyển cho shipper | Một phần — chuyển cho bạn bè 2–3 lần/ngày khi chia tiền ăn, nhưng chưa kể được một lần cụ thể |
| Vướng ở đâu | A: lưu mã/nhập thông tin người nhận tốn thời gian hơn nhập số tiền | A, chỉ với người nhận mới (shipper) | A khi người nhận mới · B khi chia tiền nhóm |
| Hậu quả cụ thể | Nhập dư một số 0, phải chụp lịch sử gửi bạn xử lý | Chuyển nhầm tiền học sang STK bạn đã lưu | Suýt nhầm người tên giống; quên trả bị nhắc (chưa có chi tiết) |
| Người nhận | Bạn cùng phòng (quen); ví dụ người mới là người bán | Shipper mới mỗi lần; bạn bè/người thân đã lưu | Cả hai |
| Workaround | Lưu tài khoản người hay chuyển; tải ảnh QR để quét | Danh sách “Người nhận” | Chọn từ danh sách gần đây; lấy mã hoặc STK từ tin nhắn; kiểm tra lại tên và số tiền trước khi xác nhận |

### Insight 1 — Với người nhận quen, bước “tìm người nhận” gần như đã được giải

Cả 3 đều đã có workaround cho người hay chuyển (lưu tài khoản, danh sách người nhận, chuyển gần đây).

> P2: *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”*
> P3: *“…mình thường chọn những [người] mà mình hay chuyển từ danh sách gần đây thì việc đấy mình cảm thấy có tiện lợi hơn.”* (transcript tự động, 04:31–04:43)

### Insight 2 — Pain thao tác có thật nhưng nằm ở **người nhận mới**, không phải người trong danh bạ/lịch sử

Cả 3 đều kể việc lấy STK hoặc ảnh QR từ tin nhắn rồi chuyển sang app ngân hàng. Tuy nhiên ví dụ của P1 và P2 là người bán/shipper (không phải P2P), và directive dựa vào danh bạ + lịch sử nên không giúp được trường hợp này.

> P2: *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”*
> P3: *“Đặc biệt là khi mình chưa từng [giao] dịch cho tài khoản đó thì mình cũng phải tìm lại thông tin… chính xác.”* (transcript tự động, 01:48–01:56)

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

### Giới hạn của dữ liệu

| Record | Giới hạn | Cách nhóm xử lý |
|---|---|---|
| P1 | Bản ghi chỉ khoảng 5 phút 16 giây, ngắn hơn lượt 15 phút đề yêu cầu. Nhiều chi tiết của lần trả tiền cơm chưa được hỏi (số tiền, chuyển ngay hay để sau) | Chỉ dùng những gì có trong bản ghi, kèm mốc thời gian. Không tự suy thêm |
| P2 | Không đúng tiêu chí tuyển: 7 ngày qua chỉ chuyển cho shipper, không chuyển cho bạn bè hay người thân | Giữ làm **evidence biên**: cho thấy pain ở người nhận mới, và cho thấy người nhận quen không có vấn đề. Không dùng để kết luận về hành vi chuyển P2P |
| P3 | Bản ghi chỉ khoảng 6 phút 33 giây. Câu hỏi dạng “bạn thường…”, chưa neo vào một lần cụ thể; có câu gợi ý sẵn (Messenger/Zalo, “không tiện thao tác”). Từ 04:46 interviewer nhắc thẳng solution | Mức tin cậy thấp. Phần từ 04:46 không tính là evidence về pain. Không dùng các chi tiết do câu hỏi gợi ý làm bằng chứng |

Nếu phỏng vấn thêm, nên ưu tiên người **đúng tiêu chí** và hỏi kỹ **một lần chuyển cụ thể** để bù các giới hạn trên.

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

### Trần Thị Hà Anh · 2A202603887

1. **Điều mới nhìn ra:** người mình phỏng vấn chuyển tiền cho bạn bè rất thường xuyên, khoảng 2–3 lần một ngày khi chia tiền ăn. Mình tưởng việc chọn người nhận là chỗ khó, nhưng với bạn bè quen thì họ chọn từ danh sách gần đây và thấy tiện. Chỗ tốn công thật là khi chuyển cho tài khoản chưa từng giao dịch: phải tìm thông tin trong tin nhắn, qua lại giữa hai app, mất 3–5 phút thay vì 1–2 phút. Họ cũng kể chuyện quên chuyển sau bữa ăn nhóm đến khi bạn nhắc, tức là giả thuyết B (quên, bận) có thể đúng ở tình huống chia tiền nhóm.
2. **Câu giúp kể cụ thể và chỗ dẫn dắt hoặc bỏ lỡ:** câu hỏi đã từng chuyển nhầm chưa (02:50) và có khi nào quên chuyển chưa (03:20) giúp người dùng nhớ ra lần suýt nhầm người giống tên, lần nhập nhầm số tiền và lần quên sau bữa ăn nhóm. Nhưng mình hỏi chủ yếu dạng “bạn thường…”, nên chỉ nhận được mô tả chung. Mình đã gợi ý sẵn câu trả lời ở hai chỗ: tự đưa ví dụ “messenger hoặc là Zalo” (02:07) và hỏi “có khi nào muốn chuyển ngay nhưng không tiện thao tác” (02:27). Từ 04:46 mình nói thẳng ý tưởng “nói một câu lệnh để chuyển tiền” và hỏi người dùng lo gì, muốn gì, tức là đã lộ solution. Mình cũng bỏ lỡ tín hiệu khi họ kể chuyện quên chuyển: chưa hỏi tiếp lần đó là khi nào, khoản bao nhiêu, bạn nhắc thế nào, có ngại không. Bản ghi chỉ khoảng 6 phút rưỡi, ngắn hơn nhiều so với 15 phút.
3. **Nếu phỏng vấn lại:** mở đầu bằng “kể mình nghe về lần gần nhất bạn chuyển tiền cho bạn bè…” và bám vào đúng lần đó, hỏi “rồi sao nữa?” thay vì chuyển sang câu tiếp theo trong danh sách. Không đưa ví dụ hay gợi ý vào câu hỏi. Bỏ hẳn phần hỏi về hệ thống giọng nói. Nhờ người dùng mở lịch sử giao dịch để neo vào một giao dịch thật, và đào sâu vào lần quên chuyển sau bữa ăn nhóm. Dùng đủ 15 phút để đi hết câu chuyện.

---

## 6. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Chuyển giọng nói thành chữ cho 3 bản ghi (Whisper / faster-whisper) | Cả nhóm | Nhận dạng sai nhiều từ tiếng Việt (vd. “chuyển tiền” → “chuyên”, “mã” → “mả”), không tách người nói | Giữ nguyên transcript, không sửa ý; khi trích quote thì nghe lại bản ghi và ghi rõ “transcript tự động” |
| Soạn Conversation Guide Chặng 2 | Các thành viên | Có câu hỏi dạng chọn sẵn đáp án có thể dẫn dắt | Rà soát theo checklist: không lộ solution, không hỏi ý kiến/tương lai, neo “lần gần nhất” |
| Tóm tắt transcript thành Interview Record P1 | Hoàng Minh Diệp | AI có xu hướng điền thông tin không có trong transcript | Chỉ giữ những gì có trong transcript kèm mốc thời gian; ghi rõ phần “chưa rõ”, “cần xác minh” |
| Rà soát Interview Record P3, đối chiếu với transcript | Trần Thị Hà Anh (Claude Code) | Bản đầu của record dùng câu trích lấy từ script đã viết gọn, không phải lời nguyên văn; chưa thấy các câu hỏi gợi ý sẵn (Messenger/Zalo) | Thay toàn bộ trích dẫn bằng lời trong transcript kèm mốc thời gian; đánh dấu câu gợi ý và phần từ 04:46 (lộ solution) **không tính là evidence** |
| Soạn bản nháp Chặng 1–4 (capability, Pain A/B, Big 3, kịch bản phỏng vấn, bảng tổng hợp, insight) và format các file đề | Trần Thị Hà Anh (Claude Code) | Đề yêu cầu 15 phút đầu tự suy luận không dùng AI, nên bản nháp chỉ dùng để đối chiếu. AI gợi ý “đi theo cặp, một người hỏi một người ghi”, mâu thuẫn với cách tổ chức Chặng 3 | Sửa phân công: mỗi người tự hỏi, dùng ghi âm thay người ghi chép |
| Gộp Interview Record của cả nhóm vào một file; soạn nháp reflection của Hà Anh | Trần Thị Hà Anh (Claude Code) | AI chép nhầm câu chuyện shipper của Nhài vào mục P1. Bản nháp reflection ban đầu dựa trên script, chưa khớp transcript | Đối chiếu với bản của Diệp và Nhài trên repo, đặt lại đúng P1, P2, P3. Viết lại reflection theo transcript, kèm mốc thời gian |

> Các ô *(ghi tên)* / *(bổ sung)*: nhóm điền đúng người đã dùng và điều đã sửa thực tế.
