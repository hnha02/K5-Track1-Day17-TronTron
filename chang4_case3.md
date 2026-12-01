# Chặng 4 — Tổng hợp insight · Case 3: Chuyển tiền bằng một câu

> Nguồn: Interview Record P1, P2, P3 trong [chang3_case3.md](chang3_case3.md).
>
> **Giả thuyết mang vào phỏng vấn (A):** người dùng ví thường xuyên trả lại các khoản nhỏ cho bạn bè, người thân. Họ tốn công và dễ sai nhất ở **bước xác định người nhận và nhập thông tin chuyển tiền**, dẫn đến trì hoãn, chuyển nhầm hoặc phải nhắn hỏi lại.
>
> **Giải thích cạnh tranh (B):** barrier thật là **không biết phải trả bao nhiêu**, hoặc **lúc đó bận nên quên**.

---

## 1. Gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm |
|---|---|---|---|
| **Hoàng Minh Diệp** (P1) | **Làm:** khoảng một tháng trước chuyển nhầm cho bạn vì nhập thừa một số 0, phải vào lịch sử giao dịch chụp màn hình gửi bạn để xử lý (02:36–03:07). **Nói:** *“mình nhập dư 1 số không”* (02:45–02:48). **Làm:** đặt đồ ăn qua Zalo, người bán gửi ảnh mã, P1 tải ảnh rồi mở app ngân hàng để quét (03:38–04:01). | Sai sót nằm ở **số tiền**, không chỉ ở người nhận. Bước tốn công với người mới là **đưa ảnh QR từ app nhắn tin sang app ngân hàng**, và người mới đó là **người bán**. | **Chưa rõ.** Ủng hộ phần “dễ sai khi nhập”, nhưng sai ở số tiền chứ không ở người nhận; ví dụ người mới không phải bạn bè. |
| **Phùng Thị Nhài** (P2) | **Nói:** *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”* **Nói:** *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”* **Làm:** định chuyển tiền học cho trung tâm, giao dịch lại đi sang STK một người bạn đã lưu: *“nó lại nhảy sang tài khoản của bạn mình và lúc đấy mình lại không biết.”* | Với người nhận quen, việc chuyển đã đủ nhanh nhờ danh sách đã lưu. Công sức dồn vào **người nhận mới mỗi lần** (shipper). Danh sách người nhận đã lưu **có thể gây chuyển nhầm** khi người dùng vội. | **Bác bỏ** A ở nhóm người nhận quen. **Ủng hộ** A ở nhóm người nhận mới, nhưng ngoài bối cảnh P2P. **B không thấy** (số tiền luôn biết trước). |
| **Trần Thị Hà Anh** (P3) | **Nói:** *“Mình thấy mất thời gian nhất là nhập số tài khoản và số tiền. Đặc biệt khi chuyển cho người chưa từng giao dịch, mình phải tìm lại thông tin tài khoản từ tin nhắn hoặc hỏi người nhận.”* · *“Mình thường chọn từ danh sách người nhận gần đây hoặc lịch sử giao dịch để không phải nhập lại số tài khoản.”* · *“Đôi khi đi ăn nhóm xong mọi người chia tiền, mình định chuyển sau nhưng lại quên. Đến khi bạn nhắn tin nhắc thì mình mới nhớ ra.”* | Lặp lại pattern của P2: người quen thì dùng danh sách gần đây, người mới thì phải tìm STK trong tin nhắn. Có tín hiệu B ở tình huống chia tiền nhóm. *Tất cả là mô tả “thường thì”, chưa có một lần cụ thể.* | **Chưa rõ.** Ủng hộ A với người nhận mới, bác bỏ A với người quen, có tín hiệu B. Độ tin cậy thấp. |

---

## 2. Đối chiếu với giả thuyết

**1. Điều gì lặp lại ở 2 người trở lên?**

| Hành vi hoặc tình huống | P1 | P2 | P3 |
|---|---|---|---|
| Người nhận quen đã được lưu sẵn hoặc chọn từ danh sách gần đây | ✓ | ✓ | ✓ |
| Với người nhận mới: lấy STK hoặc ảnh QR từ tin nhắn rồi chuyển sang app ngân hàng | ✓ (người bán, Zalo) | ✓ (shipper) | ✓ (Zalo, Messenger) |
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

## 3. Insight Summary

**Insight 1. Với người nhận quen, chuyển tiền đã đủ nhanh; người dùng không thấy đây là vấn đề.**

> P2: *“về người thân hay bạn bè thì mình cũng… hiện tại mình chưa thấy gặp vấn đề gì.”*
> P3: *“Mình thường chọn từ danh sách người nhận gần đây hoặc lịch sử giao dịch để không phải nhập lại số tài khoản.”*

**Insight 2. Công sức thật nằm ở việc đưa thông tin của người nhận mới (STK, ảnh QR nhận qua tin nhắn) sang app ngân hàng, và người nhận mới thường là người bán hoặc shipper.**

> P2: *“shipper mà, có thể là hôm nay anh này, có thể là hôm nay anh khác… mình hơi bị lười trong cái việc mà lưu số tài khoản và vào ngân hàng paste lại rồi mình dán rồi mình điền số tiền.”*
> P3: *“…khi chuyển cho người chưa từng giao dịch, mình phải tìm lại thông tin tài khoản từ tin nhắn hoặc hỏi người nhận.”*
> P1 (hành vi): người bán gửi ảnh mã qua Zalo, P1 tải ảnh rồi mở app ngân hàng để quét (03:38–04:01).

**Insight 3. Nhập sai gây hậu quả thật, và danh sách người nhận đã lưu cũng có thể là nguồn gây nhầm.**

> P1: *“mình nhập dư 1 số không”*, sau đó phải chụp màn hình giao dịch gửi bạn để xử lý.
> P2: *“mình điền tài khoản của trung tâm vào nhưng mà khi mà chuyển khoản thì nó lại nhảy sang tài khoản của bạn mình và lúc đấy mình lại không biết.”*

**Giả thuyết của nhóm: bị bác bỏ một phần, phần còn lại chưa đủ bằng chứng.**

Với người nhận quen, tức phần lớn các lần trả tiền cho bạn bè, người thân, bước xác định người nhận không phải barrier. Pain chỉ còn ở người nhận mới, nhưng chủ yếu là người bán, shipper, nằm ngoài situation nhóm đặt ra. Ba cuộc phỏng vấn, trong đó P2 không đúng tiêu chí tuyển và P3 chưa neo được sự kiện cụ thể, **chưa đủ để kết luận** điều gì chắc chắn.

**Ẩn số còn lại:**

- Tỉ lệ người nhận mới so với người nhận quen trong các lần chuyển thực tế.
- Giải thích B (quên, bị nhắc) có thật không khi hỏi kỹ một lần cụ thể.
- Pain của người ứng tiền trước trong tình huống chia tiền nhóm.
- Nếu đổi situation sang “trả tiền cho người bán, shipper qua ảnh QR hoặc STK nhận trong tin nhắn”, pain có đủ lớn và đủ thường xuyên không.

---

## 4. Reflection

> Mỗi người tự viết phần của mình. Phần của Hà Anh là **bản nháp** dựa trên script phỏng vấn, Hà Anh cần đọc lại và sửa theo trải nghiệm thật.

### Trần Thị Hà Anh · Mã học viên: ………

1. **Điều mới nhìn ra:** mình tưởng chuyển tiền cho bạn bè là chỗ khó, nhưng người được phỏng vấn đã quen chọn từ danh sách gần đây nên thấy nhanh. Chỗ khó thật là khi chuyển cho người mới (phải tìm STK trong Zalo, Messenger) và khi nhập sai, như lần suýt chuyển nhầm cho người có tên gần giống.
2. **Câu giúp kể cụ thể và chỗ dẫn dắt hoặc bỏ lỡ:** câu hỏi về chuyển nhầm và về quên trả giúp người dùng nhớ ra lần suýt nhầm người và lần quên sau bữa ăn nhóm. Nhưng mình hỏi nhiều câu dạng “bạn thường…” nên chỉ nhận được mô tả chung. Câu 5 (“có khi nào muốn chuyển ngay nhưng không tiện…”) gợi sẵn câu trả lời. Phần D nói thẳng “Chuyển cho Lan 200 nghìn” và hỏi người dùng muốn gì, tức là đã lộ solution. Mình cũng bỏ lỡ tín hiệu khi họ kể chuyện quên trả: chưa hỏi tiếp lần đó là khi nào, khoản bao nhiêu, bạn nhắc thế nào.
3. **Nếu phỏng vấn lại:** mở đầu bằng “kể về lần gần nhất…” và bám vào đúng lần đó; bỏ hẳn phần D; nhờ người dùng mở lịch sử giao dịch để neo vào một giao dịch thật; ưu tiên người hay góp tiền nhóm với bạn bè, đồng nghiệp.

### Hoàng Minh Diệp · Mã học viên: ………

1. ………
2. ………
3. ………

### Phùng Thị Nhài · Mã học viên: 2A202603725

1. ………
2. ………
3. ………
