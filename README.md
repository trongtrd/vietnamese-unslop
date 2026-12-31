<p align="center">
  <img src="assets/vietnamese-unslop.png" alt="Trước: thông báo của thư viện mở bằng “Nhằm mục đích nâng cao chất lượng phục vụ…”. Sau: “Thư viện tạm ngừng phục vụ từ ngày 6/7 đến hết ngày 12/7 để kiểm kê và vệ sinh kho sách định kỳ.”" width="100%">
</p>

# Vietnamese Unslop

**Giúp AI viết tiếng Việt cho tự nhiên, tránh kiểu viết máy móc và sống sượng như robot.**

[![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-0.4.2-blue)](CHANGELOG.md) [![Giấy phép CC BY-NC-SA 4.0](https://img.shields.io/badge/gi%E1%BA%A5y_ph%C3%A9p-CC_BY--NC--SA_4.0-green)](LICENSE)

AI viết tiếng Việt đã khá trôi chảy, nhưng đọc lên vẫn hay lộ là máy viết: câu sáo, câu dịch từ tiếng Anh, dấu sao dán vào Zalo thành ký hiệu lạ. Có khi AI còn hứa thay bạn những điều bạn chưa hề nói.

Vietnamese Unslop là skill cho AI agent, giúp viết mới, sửa và dịch cho tự nhiên mà vẫn giữ ý và giọng của bạn. Bạn dùng được cho email, tin nhắn, thông báo, báo cáo, bài đăng và bản dịch.

- [Ví dụ trước và sau khi dùng skill](#ví-dụ-trước-và-sau-khi-dùng-skill)
- [Khác biệt giữa bản AI viết không dùng skill và có dùng skill](#khác-biệt-giữa-bản-ai-viết-không-dùng-skill-và-có-dùng-skill)
- [Những vấn đề mà skill này khắc phục](#những-vấn-đề-mà-skill-này-khắc-phục)
- [Cách cài đặt](#cách-cài-đặt)
- [Cách sử dụng](#cách-sử-dụng)

## Ví dụ trước và sau khi dùng skill

**Ví dụ 1: sửa thông báo của thư viện**

**Bạn nhờ AI:** *"Sửa thông báo này cho gọn và dễ hiểu, giữ nguyên các mốc."*

**Trước khi sửa**

> **Nhằm mục đích** nâng cao chất lượng phục vụ bạn đọc **cũng như đảm bảo** công tác bảo quản tài liệu **được thực hiện một cách tốt nhất**, thư viện **xin trân trọng thông báo đến toàn thể** quý bạn đọc về việc thư viện sẽ **tiến hành** tạm ngừng hoạt động phục vụ trong khoảng thời gian từ ngày 6/7 đến hết ngày 12/7 để **thực hiện công tác** kiểm kê và vệ sinh kho sách định kỳ. Trong thời gian nêu trên, quý bạn đọc vẫn có thể **thực hiện việc** trả sách thông qua hộp trả sách tự động được đặt tại sảnh tầng 1. **Đối với** những tài liệu có hạn trả rơi vào khoảng thời gian thư viện tạm ngừng hoạt động, thư viện sẽ **tiến hành** tự động gia hạn đến ngày 15/7 mà không tính phí quá hạn. Thư viện sẽ mở cửa phục vụ trở lại bình thường kể từ ngày 13/7. Rất mong nhận được sự thông cảm của quý bạn đọc.

**Sau khi sửa bằng skill**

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

**Bạn nhờ AI:** *"Dịch email này sang tiếng Việt, tôi gửi anh Phong, khách hàng đã làm với công ty tôi năm năm, lớn hơn tôi vài tuổi."*

**Bản gốc tiếng Anh**

> Hi Phong, hope you had a good break. Quick heads-up: we need to push Thursday's review to next Tuesday. Two of the test results came back later than expected, and I'd rather show you the full picture than half of it. Same time, 2 pm, works on our side. Does that work for you? Sorry for the shuffle, and thanks for bearing with us.

**Bản dịch khi dùng skill**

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

"I" và "you" được dịch thành "em" và "anh" vì người nhận lớn tuổi hơn người viết. "The full picture" cũng không bị dịch từng chữ thành "bức tranh đầy đủ".

</details>

<details>
<summary><b>Ví dụ 3: viết tin nhắn nhờ hàng xóm</b></summary>

**Bạn nhờ AI:** *"Nhắn Zalo cho cô Sáu hàng xóm xin gửi nhờ chiếc xe máy trong sân nhà cô ba ngày, từ thứ Hai đến thứ Tư, vì nhà cháu lát lại sân."*

> Cô Sáu ơi, nhà cháu sắp lát lại sân nên không có chỗ để xe. Cô cho cháu gửi nhờ chiếc xe máy trong sân nhà cô ba ngày, từ thứ Hai đến thứ Tư, được không ạ?
>
> Cháu cảm ơn cô nhiều ạ.

Nhắn cho hàng xóm thì viết như nói chuyện bình thường, không mở đầu hay ký tên như thư.

</details>

<sub>Bản sau khi sửa, bản dịch và tin nhắn ở trên do AI viết khi dùng skill, chép nguyên văn phần gửi đi. Chỗ in đậm trong bản trước khi sửa được thêm vào cho dễ theo dõi. Mọi tình huống và tên người đều tự đặt.</sub>

## Khác biệt giữa bản AI viết không dùng skill và có dùng skill

AI (không dùng skill vietnamese-unslop) đôi khi tự thêm những thông tin bạn không hề cung cấp. Nguy hiểm ở chỗ chúng nghe rất có lý và đọc qua "có vẻ hay" nên dễ khiến người viết tưởng là viết đúng. Đến lúc gửi nội dung viết đi, người chịu trách nhiệm về những thông tin ấy vẫn là bạn nếu có sự cố xảy ra.

Thử so sánh tình huống xảy ra với hai bản báo cáo tháng mà quản lý một phòng khám nha khoa gửi cho chủ phòng khám (xem ví dụ dưới đây). Cùng một AI, cùng số liệu đầu vào, chỉ khác là một bản dùng skill, một bản không dùng:

| Dữ liệu được đưa ra | AI không dùng skill | AI có dùng skill | Bản dùng skill cải thiện ở đâu |
| --- | --- | --- | --- |
| Ghế số 3 hỏng máy hút bốn ngày, phải dồn khách sang hai ghế còn lại | "Việc này có thể đã làm chậm lịch hẹn và ảnh hưởng đến trải nghiệm khách. Máy hút đã được sửa xong." | "Tôi chưa có số liệu để nói việc này ảnh hưởng bao nhiêu đến tháng 5." | Không tự viết rằng máy đã sửa xong, vì dữ liệu không hề nói vậy. Chỗ nào chưa có số liệu thì nói rõ là chưa có. |
| 412 lượt khách, tháng 4 là 368; doanh thu 486 triệu đồng, tháng 4 là 455 triệu | "Mức tăng doanh thu thấp hơn mức tăng lượt khách, cho thấy chi phí dành cho mỗi lượt khách có thể đã tăng." | "Lượt khách tăng 12% nhưng doanh thu chỉ tăng 7%, nên doanh thu bình quân mỗi lượt giảm từ khoảng 1,24 triệu xuống khoảng 1,18 triệu đồng (tự tính). Dữ kiện chưa cho biết vì sao." | Không đoán là chi phí tăng khi dữ liệu không có số nào về chi phí. Chỉ tính từ các số đã có và nói rõ là chưa biết nguyên nhân. |
| Tỷ lệ khách hủy hoặc không đến hẹn 14%, tháng 4 là 9%, phần lớn rơi vào ca tối thứ Sáu | "Phần lớn các trường hợp này rơi vào ca tối thứ Sáu, nên đề nghị cân nhắc gọi nhắc lịch trước một ngày cho ca này." | Trong báo cáo: "…phần lớn rơi vào ca tối thứ Sáu."<br><br>Ngoài báo cáo: "…nếu muốn đề xuất, bạn có thể thêm một mục riêng, ví dụ: 'Đề nghị nhắc lịch hẹn qua tin nhắn cho khách đặt ca tối thứ Sáu.'" | Không tự đưa đề xuất vào báo cáo đứng tên người quản lý. Đề xuất được để riêng bên ngoài, kèm câu viết sẵn, để người quản lý tự quyết định có dùng hay không. |

<sub>Các câu trong ngoặc kép được chép nguyên văn từ hai bản báo cáo. Dấu "…" là chỗ lược bớt.</sub>

## Những vấn đề mà skill này khắc phục

| Lỗi hay gặp khi AI viết tiếng Việt | Skill khắc phục thế nào |
| --- | --- |
| **Tự bịa thêm** lời hứa, lý do, kỷ niệm | Chỉ dùng thông tin bạn đưa và những gì suy ra chắc chắn. Có gợi ý thêm thì để ngoài bài, kèm câu mẫu. |
| **Cụt ngủn, thiếu lễ phép** | Viết đủ lời chào, xin phép, cảm ơn, xin lỗi, phù hợp với quan hệ giữa hai bên. |
| **Xưng hô không đúng vai vế** | Chọn một cặp xưng hô theo người nhận và giữ đến hết bài, không mặc định "tôi" và "bạn". |
| **Câu dịch từ tiếng Anh:** "được duyệt bởi", "một cách dễ dàng" | Viết lại theo cách chủ động hơn và giống với kiểu người Việt hay viết hơn. |
| **Câu chữ sáo rỗng:** "đóng vai trò quan trọng", "trong bối cảnh" | Thay bằng thông tin cụ thể. Không có thông tin để thay thì bỏ câu đó, hoặc hỏi lại bạn. |
| **Lạm dụng dấu sao, bảng, tiêu đề** trong email và tin nhắn | Trình bày cho hợp với nơi bạn gửi hoặc đăng bài. Email và Zalo thì không dùng ký hiệu định dạng, bài có nhiều mục thì xuống dòng cho dễ đọc lướt. |
| **Sửa quá tay, làm mất giọng của người viết** | Chỉ sửa đúng mức bạn nhờ. Những chữ như "nha", "má tôi" hay câu nói đùa là giọng của bạn nên được giữ nguyên. Đoạn nào đã ổn thì để nguyên văn. |

Skill không có danh sách từ cấm, vì từ nào cũng có lúc dùng đúng. Quy tắc nào lệch với giọng của bạn thì skill theo bạn. Xem đầy đủ quy tắc ở [SKILL.md](skills/vietnamese-unslop/SKILL.md).

## Cách cài đặt

### Cài qua marketplace trên claude.ai

Đây là cách tiện nhất nếu bạn dùng Claude trên web, Claude Desktop hoặc Claude Code chạy trên cloud. Bạn chỉ cần cài một lần cho tài khoản Claude của mình:

1. Vào **Settings → Capabilities**, bật **Code execution and file creation** (có tài khoản hiện là **Create and edit files**).
2. Mở trang [Plugins](https://claude.ai/customize/plugins), bấm **Add**, chọn **Add marketplace** rồi **Add from a repository**.
3. Nhập `trongtrd/vietnamese-unslop`.
4. Tìm **Vietnamese Unslop** trong danh sách plugin rồi bấm **Add**.

Cài xong, bạn mở cuộc trò chuyện hoặc phiên làm việc mới để bắt đầu dùng. Nếu giao diện đã đổi, bạn xem [hướng dẫn dùng plugin của Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

<details>
<summary><b>Không thêm được marketplace? Tải tệp ZIP lên</b></summary>

1. Bật **Code execution and file creation** như bước 1 ở trên.
2. Tải [vietnamese-unslop.zip](https://github.com/trongtrd/vietnamese-unslop/raw/main/dist/vietnamese-unslop.zip), không cần giải nén.
3. Mở mục **Plugins** ở thanh bên, bấm **Add**, chọn **Upload plugin** rồi chọn tệp ZIP. Nếu thanh bên của bạn vẫn là **Customize**, mở [Customize → Skills](https://claude.ai/customize/skills), bấm **+**, chọn **Create skill** rồi **Upload a skill**.

Xem thêm [hướng dẫn dùng skill của Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

</details>

### Nhờ AI tự cài trong Codex, Antigravity hoặc Claude Code

Mở agent bạn đang dùng rồi dán nguyên đoạn này:

```text
Cài skill này cho tôi để dùng được trong mọi dự án:
https://github.com/trongtrd/vietnamese-unslop/tree/main/skills/vietnamese-unslop

Chép cả thư mục, gồm cả thư mục con, vào thư mục skill cá nhân của bạn. Cài xong, báo cho tôi biết skill nằm ở đâu.
```

AI sẽ tự tải skill và chép vào đúng chỗ. Nếu AI xin phép tải tệp hoặc chạy lệnh, bạn xem qua rồi đồng ý. Cài xong, bạn mở cuộc trò chuyện mới để bắt đầu dùng. Nếu bạn dùng nhiều agent, hãy dán đoạn này vào từng agent.

### Những cách cài khác

<details>
<summary><b>Cài qua marketplace trong Claude Code trên máy tính</b></summary>

Mở Claude Code rồi chạy lần lượt hai lệnh:

```text
/plugin marketplace add trongtrd/vietnamese-unslop
/plugin install vietnamese-unslop@vietnamese-unslop
```

</details>

<details>
<summary><b>Cài cho nhiều agent cùng lúc bằng một lệnh</b></summary>

Máy cần có Node.js. Bạn xóa tên những agent không dùng trước khi chạy. Nếu đã cài cho Claude Code bằng cách khác thì xóa cả `claude-code` để khỏi cài hai lần:

```bash
npx skills add trongtrd/vietnamese-unslop --global --copy --agent claude-code codex antigravity
```

</details>

<details>
<summary><b>Tự chép thư mục skill vào máy</b></summary>

Tải [vietnamese-unslop.zip](https://github.com/trongtrd/vietnamese-unslop/raw/main/dist/vietnamese-unslop.zip), giải nén, rồi chép thư mục `vietnamese-unslop` vào thư mục skill của agent:

| Agent | Thư mục skill cá nhân |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

`~` là thư mục người dùng của bạn. Trên Windows, gõ `%USERPROFILE%` vào thanh địa chỉ của File Explorer để mở. Đường dẫn cần kết thúc bằng `skills/vietnamese-unslop/SKILL.md`.

</details>

## Cách sử dụng

Mở cuộc trò chuyện mới rồi nhờ như bình thường, agent tự nhận ra lúc cần dùng skill. Muốn chắc thì gọi tên skill. Trong Claude Code, gõ `/vietnamese-unslop` rồi chọn skill trong danh sách hiện ra. Trong Codex, gõ `$vietnamese-unslop`. Ở các ứng dụng khác, bạn viết thêm "dùng skill vietnamese-unslop" vào câu nhờ.

| Việc bạn cần làm | Ví dụ câu nhờ AI |
| --- | --- |
| **Viết bài mới** | "Viết email xin lỗi khách vì giao hàng trễ 3 ngày, từ 10/3 sang 13/3, do kho kiểm kê." |
| **Sửa bài đã có** | "Sửa bài này cho tự nhiên hơn, giữ giọng của tôi." |
| **Chỉ soát lỗi** | "Chỉ soát chính tả và dấu câu, đừng đổi câu chữ." |
| **Dịch sang tiếng Việt** | "Dịch email này sang tiếng Việt, tôi gửi chị Lan, khách hàng mới, lớn tuổi hơn tôi." |

Để bài viết sát ý bạn hơn, khi nhờ AI, bạn nên:

- **Nói rõ bài gửi cho ai**, hai bên quan hệ thế nào, gửi hoặc đăng ở đâu. Skill dựa vào đó để chọn xưng hô và cách trình bày.
- **Đưa đủ ngày tháng, con số, lý do.** Skill không bịa thêm, nên bạn đưa thiếu gì thì bài sẽ thiếu nấy.
- **Dán một bài bạn từng viết** nếu muốn AI viết theo giọng của bạn.

Bài còn chỗ cần điền hay nên thêm gì thì AI nhắn riêng cho bạn ở cuối, dưới vạch `---`. Đừng chép phần đó khi gửi bài.

Cần viết lại đoạn phân tích số liệu trong báo cáo thì dùng [Insight-First Writing](https://github.com/trongtrd/insight-first-writing) hợp hơn.

## Góp ý để cải thiện skill

Gặp câu nào nghe vẫn như máy, bạn mở [issue](https://github.com/trongtrd/vietnamese-unslop/issues) rồi gửi ba thứ: câu bạn nhờ AI, câu AI viết ra, và cách bạn sẽ viết. Issue thì ai cũng đọc được, nên bạn nhớ đổi tên người, tên cơ quan trước khi gửi.

## Phiên bản và giấy phép

Các thay đổi của từng phiên bản ghi ở [CHANGELOG](CHANGELOG.md).

Skill này theo giấy phép [CC BY-NC-SA 4.0](LICENSE). Bạn được dùng, chép, sửa và chia sẻ lại, với ba điều kiện:

- **Ghi tên tác giả** là Trương Đức Trọng, kèm đường dẫn về repo này, và nói rõ nếu bạn đã sửa.
- **Không dùng vào mục đích thương mại.**
- **Giữ nguyên giấy phép này** khi chia sẻ bản bạn đã sửa.

© 2026 Trương Đức Trọng
