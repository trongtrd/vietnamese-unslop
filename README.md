<p align="center">
  <img src="assets/vietnamese-unslop.png" alt="Trước: thông báo của thư viện mở bằng “Nhằm mục đích nâng cao chất lượng phục vụ…”. Sau: “Thư viện tạm ngừng phục vụ từ ngày 6/7 đến hết ngày 12/7 để kiểm kê và vệ sinh kho sách định kỳ.”" width="100%">
</p>

# Vietnamese Unslop

**Giúp AI viết tiếng Việt cho tự nhiên, tránh kiểu viết máy móc và sống sượng như robot.**

[![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-0.4.0-blue)](CHANGELOG.md) [![Giấy phép MIT](https://img.shields.io/badge/gi%E1%BA%A5y_ph%C3%A9p-MIT-green)](LICENSE)

AI viết tiếng Việt đã khá trôi chảy, nhưng đọc lên vẫn hay lộ là máy viết: câu sáo, câu dịch từ tiếng Anh, dấu sao dán vào Zalo thành ký hiệu lạ. Có khi AI còn hứa thay bạn những điều bạn chưa hề nói.

Vietnamese Unslop là skill cho AI agent, giúp viết mới, sửa và dịch cho tự nhiên mà vẫn giữ ý và giọng của bạn. Bạn dùng được cho email, tin nhắn, thông báo, báo cáo, bài đăng và bản dịch.

[Trước và sau](#trước-và-sau) · [Khác gì hỏi thẳng AI](#khác-gì-hỏi-thẳng-ai) · [Skill làm gì](#skill-làm-gì) · [Cài đặt](#cài-đặt) · [Cách dùng](#cách-dùng)

## Trước và sau

**Ví dụ 1: sửa thông báo của thư viện**

**Lời nhờ:** *"Sửa thông báo này cho gọn và dễ hiểu, giữ nguyên các mốc."*

**Trước**

> **Nhằm mục đích** nâng cao chất lượng phục vụ bạn đọc **cũng như đảm bảo** công tác bảo quản tài liệu **được thực hiện một cách tốt nhất**, thư viện **xin trân trọng thông báo đến toàn thể** quý bạn đọc về việc thư viện sẽ **tiến hành** tạm ngừng hoạt động phục vụ trong khoảng thời gian từ ngày 6/7 đến hết ngày 12/7 để **thực hiện công tác** kiểm kê và vệ sinh kho sách định kỳ. Trong thời gian nêu trên, quý bạn đọc vẫn có thể **thực hiện việc** trả sách thông qua hộp trả sách tự động được đặt tại sảnh tầng 1. **Đối với** những tài liệu có hạn trả rơi vào khoảng thời gian thư viện tạm ngừng hoạt động, thư viện sẽ **tiến hành** tự động gia hạn đến ngày 15/7 mà không tính phí quá hạn. Thư viện sẽ mở cửa phục vụ trở lại bình thường kể từ ngày 13/7. Rất mong nhận được sự thông cảm của quý bạn đọc.

**Sau**

> THÔNG BÁO TẠM NGỪNG PHỤC VỤ
>
> Thư viện tạm ngừng phục vụ từ ngày 6/7 đến hết ngày 12/7 để kiểm kê và vệ sinh kho sách định kỳ. Ngày 13/7, thư viện mở cửa trở lại bình thường.
>
> Trong những ngày này:
>
> - Quý bạn đọc vẫn trả sách được qua hộp trả sách tự động ở sảnh tầng 1.
> - Sách có hạn trả từ ngày 6/7 đến ngày 12/7 được tự động gia hạn đến ngày 15/7, không tính phí quá hạn.
>
> Rất mong quý bạn đọc thông cảm.
>
> Thư viện [tên]

Bốn mốc ngày và câu mong bạn đọc thông cảm vẫn còn đủ. Phần cắt đi toàn là chữ thừa.

<details>
<summary><b>Ví dụ 2: dịch email gửi khách quen</b></summary>

**Lời nhờ:** *"Dịch email này sang tiếng Việt, tôi gửi anh Phong, khách hàng đã làm với công ty tôi năm năm, lớn hơn tôi vài tuổi."*

**Bản gốc**

> Hi Phong, hope you had a good break. Quick heads-up: we need to push Thursday's review to next Tuesday. Two of the test results came back later than expected, and I'd rather show you the full picture than half of it. Same time, 2 pm, works on our side. Does that work for you? Sorry for the shuffle, and thanks for bearing with us.

**Bản dịch**

> Chào anh Phong,
>
> Mong anh vừa có mấy ngày nghỉ thật thoải mái.
>
> Em xin phép dời buổi họp đánh giá từ thứ Năm này sang thứ Ba tuần sau ạ. Có hai kết quả kiểm tra về chậm hơn dự kiến, mà em muốn trình anh xem đầy đủ một lần, hơn là mới có một nửa.
>
> Bên em vẫn thu xếp được giờ cũ, 2 giờ chiều. Anh xem giờ đó có tiện cho anh không ạ?
>
> Em xin lỗi anh vì phải đổi lịch, và cảm ơn anh đã thông cảm cho bên em.
>
> [Tên]

"I" và "you" thành "em" và "anh" vì người nhận lớn tuổi hơn. "The full picture" cũng không bị dịch từng chữ thành "bức tranh đầy đủ".

</details>

<details>
<summary><b>Ví dụ 3: viết tin nhắn nhờ hàng xóm</b></summary>

**Lời nhờ:** *"Nhắn Zalo cho cô Sáu hàng xóm xin gửi nhờ chiếc xe máy trong sân nhà cô ba ngày, từ thứ Hai đến thứ Tư, vì nhà cháu lát lại sân."*

> Cô Sáu ơi, nhà cháu sắp lát lại sân nên không có chỗ để xe. Cô cho cháu gửi nhờ chiếc xe máy trong sân nhà cô ba ngày, từ thứ Hai đến thứ Tư, được không ạ?
>
> Cháu cảm ơn cô nhiều ạ.

Nhắn cho hàng xóm thì viết như nói chuyện bình thường, không mở đầu hay ký tên như thư.

</details>

<sub>Bản "Sau", bản dịch và tin nhắn ở trên do AI viết khi dùng skill, chép nguyên văn phần gửi đi. Chỗ in đậm trong bản "Trước" được thêm vào cho dễ theo dõi. Mọi tình huống và tên người đều tự đặt.</sub>

## Khác gì hỏi thẳng AI

Khác rõ nhất là khi có skill, AI bớt tự thêm những điều bạn chưa nói. Những câu thêm ấy thường nghe hợp lý nên rất dễ lọt, mà gửi đi rồi thì người đứng tên phải chịu.

Bảng dưới lấy từ hai báo cáo tháng viết cho quản lý một phòng khám nha khoa. Cùng một AI, cùng một danh sách số liệu, một bản hỏi thẳng, một bản có skill:

| Số liệu được đưa | Hỏi thẳng | Có skill |
| --- | --- | --- |
| Ghế số 3 hỏng máy hút bốn ngày | "Máy hút đã được sửa xong." Không ai nói vậy. | "Tôi chưa có số liệu để nói việc này ảnh hưởng bao nhiêu đến tháng 5." |
| Lượt khách tăng nhanh hơn doanh thu | "…cho thấy chi phí dành cho mỗi lượt khách có thể đã tăng." Suy luận sai. | "…doanh thu bình quân mỗi lượt giảm từ khoảng 1,24 triệu xuống khoảng 1,18 triệu đồng (tự tính). Dữ kiện chưa cho biết vì sao." |
| Khách bỏ hẹn nhiều ở ca tối thứ Sáu | Đề nghị gọi nhắc lịch, viết thẳng vào báo cáo đứng tên người quản lý | Để đề xuất ra ngoài báo cáo, kèm câu mẫu để người quản lý tự quyết |

## Skill làm gì

| Lỗi hay gặp khi AI viết tiếng Việt | Skill làm gì |
| --- | --- |
| **Bịa thêm** lời hứa, lý do, kỷ niệm | Chỉ dùng thông tin bạn đưa và những gì suy ra chắc chắn. Có gợi ý thêm thì để ngoài bài, kèm câu mẫu. |
| **Cụt, thiếu lễ** | Có đủ lời chào, xin phép, cảm ơn, xin lỗi, đúng với quan hệ hai bên. |
| **Xưng hô lệch vai** | Chọn một cặp xưng hô theo người nhận và giữ đến hết bài, không mặc định "tôi" và "bạn". |
| **Câu dịch từ tiếng Anh:** "được duyệt bởi", "một cách dễ dàng" | Viết lại theo cách người Việt vẫn nói. |
| **Câu sáo:** "đóng vai trò quan trọng", "trong bối cảnh" | Thay bằng thông tin cụ thể. Không có thì bỏ, hoặc hỏi lại bạn. |
| **Dấu sao, bảng, tiêu đề** trong email và tin nhắn | Trình bày theo nơi gửi, nơi đăng. Email, Zalo thì không dùng ký hiệu định dạng, nhiều mục thì xuống dòng cho dễ lướt. |
| **Sửa quá tay** | Sửa đúng mức bạn nhờ. "Nha", "má tôi", câu nói đùa là giọng của bạn nên giữ nguyên. Đoạn đã ổn thì trả nguyên văn. |

Skill không có danh sách từ cấm, vì từ nào cũng có lúc dùng đúng. Quy tắc nào lệch với giọng của bạn thì skill theo bạn. Xem đầy đủ quy tắc ở [SKILL.md](skills/vietnamese-unslop/SKILL.md).

## Cài đặt

### Claude trên web và máy tính

1. Tải [vietnamese-unslop.zip](https://github.com/trongtrd/vietnamese-unslop/raw/main/dist/vietnamese-unslop.zip), không cần giải nén.
2. Vào **Settings → Capabilities**, bật **Code execution and file creation** (có tài khoản hiện là **Create and edit files**).
3. Mở mục **Plugins** ở thanh bên, bấm **Add**, chọn **Upload plugin** rồi chọn tệp ZIP. Nếu thanh bên của bạn vẫn là **Customize**, mở [Customize → Skills](https://claude.ai/customize/skills), bấm **+**, chọn **Create skill** rồi **Upload a skill**.

Nếu giao diện đã đổi, bạn xem [hướng dẫn của Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code, Codex, Antigravity

Máy cần có Node.js. Lệnh dưới đây cài cho cả ba agent. Không dùng agent nào thì xóa tên agent ấy trước khi chạy:

```bash
npx skills add trongtrd/vietnamese-unslop --global --copy --agent claude-code codex antigravity
```

<details>
<summary><b>Cài thủ công</b></summary>

Tải [vietnamese-unslop.zip](https://github.com/trongtrd/vietnamese-unslop/raw/main/dist/vietnamese-unslop.zip), giải nén, rồi chép thư mục `vietnamese-unslop` vào thư mục skill của agent:

| Agent | Thư mục skill cá nhân |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

`~` là thư mục người dùng của bạn. Trên Windows, gõ `%USERPROFILE%` vào thanh địa chỉ của File Explorer để mở. Đường dẫn cần kết thúc bằng `skills/vietnamese-unslop/SKILL.md`.

</details>

## Cách dùng

Mở cuộc trò chuyện mới rồi nhờ như bình thường, agent tự nhận ra lúc cần dùng skill. Muốn chắc thì gọi tên: `/vietnamese-unslop` trong Claude Code, `$vietnamese-unslop` trong Codex.

| Bạn muốn | Câu nhờ mẫu |
| --- | --- |
| **Viết mới** | "Viết email xin lỗi khách vì giao hàng trễ 3 ngày, từ 10/3 sang 13/3, do kho kiểm kê." |
| **Sửa bài** | "Sửa bài này cho tự nhiên hơn, giữ giọng của tôi." |
| **Sửa nhẹ** | "Chỉ soát chính tả và dấu câu, đừng đổi câu chữ." |
| **Dịch** | "Dịch email này sang tiếng Việt, tôi gửi chị Lan, khách hàng mới, lớn tuổi hơn tôi." |

Muốn bài sát ý hơn:

- **Nói rõ gửi cho ai**, quan hệ thế nào và đăng ở đâu. Skill dựa vào đó để chọn xưng hô và cách trình bày.
- **Đưa đủ ngày, số, lý do.** Skill không bịa thêm, nên bạn đưa thiếu gì thì bài thiếu nấy.
- **Dán một bài bạn từng viết** nếu muốn AI viết theo giọng của bạn.

Bài còn chỗ cần điền hay nên thêm gì thì AI nhắn riêng cho bạn ở cuối, dưới vạch `---`. Đừng chép phần đó khi gửi bài.

Cần viết lại đoạn phân tích số liệu trong báo cáo thì dùng [Insight-First Writing](https://github.com/trongtrd/insight-first-writing) hợp hơn.

## Góp ý

Gặp câu nào nghe vẫn như máy, bạn mở [issue](https://github.com/trongtrd/vietnamese-unslop/issues) rồi gửi ba thứ: lời nhờ, câu AI viết, cách bạn sẽ viết. Issue thì ai cũng đọc được, nên bạn nhớ đổi tên người, tên cơ quan trước khi gửi.

## Phiên bản và giấy phép

Các thay đổi của từng phiên bản ghi ở [CHANGELOG](CHANGELOG.md).

[MIT](LICENSE) © 2026 Trương Đức Trọng
