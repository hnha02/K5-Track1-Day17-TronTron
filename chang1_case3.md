# Chặng 1 — Đặt giả thuyết · Case 3: Chuyển tiền bằng một câu

> Bản nháp để nhóm đối chiếu với phần suy luận riêng của từng người. Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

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

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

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

## 3. Actor — Xác định các nhóm người có liên quan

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

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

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

## 5. Pain — Viết các cách giải thích cạnh tranh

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

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một lần cụ thể trong 7 ngày qua: chuyển cho ai, khoản gì, lúc nào, ở đâu | Không nhớ lần nào cụ thể; chuyển P2P rất hiếm; chủ yếu trả tiền mặt |
| **Pain có ý nghĩa** | User kể đã mất công ở bước tìm người nhận hoặc STK (phải nhắn xin STK, lướt danh bạ, chọn nhầm ngân hàng); có cảm xúc rõ (bực, sợ nhầm) | Người nhận luôn có sẵn trong “gần đây”, bấm vài cái là xong; user mô tả việc chuyển là “bình thường, nhanh mà” |
| **Workaround tồn tại** | Chụp lại QR hoặc STK của bạn bè, lưu danh bạ thụ hưởng, nhờ người nhận gửi QR, copy STK từ tin nhắn | Không cần workaround nào; luồng hiện tại đã đủ |
| **Consequence tồn tại** | Đã từng chuyển nhầm người hoặc tài khoản, phải tra soát; đã từng hoãn chuyển vì ngại thao tác rồi quên | Chưa từng nhầm; khi trì hoãn thì lý do là chưa biết số tiền hoặc quên (nghiêng về B) chứ không phải ngại thao tác |
| **Pattern có lặp** | Chuyển P2P nhiều lần mỗi tuần; nhiều người nhận khác nhau, có người mới | Chỉ chuyển cho 1–2 người cố định (bố mẹ, người yêu), vốn đã ghim sẵn |

---

## Chốt Problem Hypothesis và park solution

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

### Solution Parking Lot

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
