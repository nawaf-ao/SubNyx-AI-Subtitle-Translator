<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-vi-mobile.png"><img src="../assets/nyx/banner-vi.png" width="1400" alt="SubNyx — Phần mềm dịch phụ đề bằng AI"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <a href="README.fr.md" lang="fr">Français</a> · <strong>Tiếng Việt</strong> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <a href="README.da.md" lang="da">Dansk</a> · <a href="README.es.md" lang="es">Español</a> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Tải SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Cài đặt](#install) · [Tính năng](#features) · [Xem thử Rà soát trực tiếp](#live-review) · [Cách hoạt động](#how-a-subtitle-becomes-a-translation) · [Hướng dẫn cho tác nhân AI](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Phần mềm dịch phụ đề bằng AI

**Dịch phụ đề phim lẻ, phim bộ và anime trên Windows, macOS và Linux.** SubNyx là phần mềm mã nguồn mở miễn phí. Bạn có thể bắt đầu với tệp SRT, ASS hoặc WebVTT, một luồng phụ đề trong video hay cả mùa phim.

Chế độ Thông minh cung cấp lời thoại lân cận cho trình dịch. Dùng lại [danh sách nhân vật và thuật ngữ đã duyệt](#how-do-i-keep-character-names-consistent-across-a-season) giữa các tập phim. SubNyx giữ nguyên thời gian hiển thị, kiểu chữ và [vị trí chữ trên màn hình](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Thấy lỗi khi xem phim? Dùng [Rà soát trực tiếp](#live-review) để sửa ngay. [Dịch vụ trực tuyến có thể tính phí dịch](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Tính năng

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-vi-mobile.png"><img src="../assets/nyx/feature-map-vi.png" width="1400" alt="Bộ công cụ SubNyx. Khám phá 149 mô tả tính năng thuộc 17 nhóm, từ ngữ cảnh và nhân vật đến rà soát, khôi phục và tự động hóa."></picture></p>

- **Cốt truyện** · [Tóm tắt phim](#give-the-translator-the-story-behind-the-dialogue) · [Ngữ cảnh Thông minh](#how-smart-context-works) · [Siêu dữ liệu NFO](#read-a-synopsis-from-a-local-media-file) · [Tóm tắt theo diễn biến](#carry-the-story-across-batches)
- **Giữa các tập** · [Nhân vật và tên gọi khác](#cast-lists-and-speaker-labels) · [Bộ nhớ phim bộ](#how-do-i-keep-character-names-consistent-across-a-season) · [Kiểm tra cả mùa](#check-a-season-for-inconsistencies)
- **Trên màn hình** · [Rà soát trực tiếp](#live-review) · [Thời gian hiển thị](#how-a-subtitle-becomes-a-translation) · [Vị trí chữ](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR phụ đề](#choose-a-track-and-read-picture-subtitles)
- **Chất lượng** · [Bốn chế độ](#fast-balanced-refined-and-best-quality) · [So sánh trình dịch](#compare-translators-and-choose-backups) · [Khôi phục câu bị thiếu](#when-a-reply-skips-a-line)

Mở từng mục để xem **17 nhóm** với **149 mô tả tính năng**. Nhấn vào liên kết để đọc hướng dẫn tương ứng.

<details>
<summary><strong>Ngữ cảnh, nhân vật và bộ nhớ phim bộ · 35</strong></summary>

**Ngữ cảnh và người nói**

- **[Chọn lượng lời thoại đi kèm](#how-smart-context-works)** · Lân cận thêm tối đa ba đoạn phụ đề mỗi bên. Toàn bộ mở rộng Thông minh nếu còn chỗ. Không có vẫn cho phép dùng ghi chú, thuật ngữ và gợi ý về người nói.
- **[Giới hạn và mức sử dụng ngữ cảnh](#how-smart-context-works)** · Dành khoảng 100–20.000 token mỗi yêu cầu cho ngữ cảnh. Ưu tiên thuật ngữ trùng khớp. Xem số bản dịch trước đó được đưa vào hoặc bỏ qua.
- **[Tên người nói trong tệp phụ đề](#cast-lists-and-speaker-labels)** · SubNyx đọc tên từ trường Name hoặc Actor trong tệp ASS và SSA cũng như thẻ giọng nói trong WebVTT.
- **[Người nói đã biết trong SRT](#cast-lists-and-speaker-labels)** · Xác nhận tên trong ngoặc vuông cần tách khỏi đầu lời thoại của một người, hoặc để trống trường này để giữ tên.
- **[Lượt thoại trong một đoạn](#who-speaks-and-who-is-listening)** · SubNyx đếm các dòng bắt đầu bằng dấu gạch ngang để báo cho mô hình tương thích số lượt thoại có thể có trong đoạn.
- **[Manh mối về người nghe](#who-speaks-and-who-is-listening)** · Với một số câu đáp dịch từ tiếng Anh sang tiếng Ả Rập, việc đổi người nói và dùng danh xưng để gọi trực tiếp có thể giúp xác định người nghe.

**Nhân vật và dự án**

- **[Lập danh sách nhân vật trên máy](#build-a-cast-list-from-subtitles)** · Thu thập các tên viết hoa xuất hiện nhiều lần trong tệp phụ đề trên máy. Giới tính từng nhân vật vẫn ở trạng thái chưa rõ cho đến khi bạn chỉ định.
- **[AI gợi ý về nhân vật](#build-a-cast-list-from-subtitles)** · Đặt mức chi tối đa và cho phép SubNyx gửi các dòng đã chọn tới OpenRouter để nhận gợi ý về giới tính của từng nhân vật. Kiểm tra trước khi dùng.
- **[Xem trước thay đổi danh sách nhân vật](#cast-lists-and-speaker-labels)** · Kiểm tra mục thêm, sửa, xóa và tên gọi chung của nhiều nhân vật trước khi thay danh sách của dự án.
- **[Gợi ý giới tính theo dòng](#cast-lists-and-speaker-labels)** · Với ngôn ngữ đích được hỗ trợ, tên hoặc biệt danh trùng khớp có thể cho mô hình biết giới tính của người nói hoặc người được nhắc đến.
- **[Nhân vật trong cảnh hiện tại](#cast-lists-and-speaker-labels)** · Đưa vào các nhân vật đã biết có lời thoại hoặc được nhắc đến trong lô hiện tại hay trong hai đoạn liền trước và liền sau.
- **[Dự án phim bộ dễ di chuyển](#keep-a-series-consistent)** · Lưu thuật ngữ, ghi chú và lịch sử các tập trong thư mục `.nyx-project`. Đổi ngôn ngữ, văn phong hoặc đầu ra cho một tác vụ mà vẫn giữ mặc định của dự án.
- **[Quản lý thư mục dự án](#manage-and-recover-a-project)** · Nhân bản, di chuyển, lưu trữ hoặc khôi phục dự án. Khi đánh dấu dự án là đã xóa, các tệp đa phương tiện và bản dịch vẫn ở nguyên vị trí.
- **[Kiểm tra và khôi phục dự án](#manage-and-recover-a-project)** · Project Doctor tìm tệp bị thiếu và cơ sở dữ liệu bị hỏng. SubNyx có thể khôi phục tệp cài đặt, nhân vật hoặc thuật ngữ không đọc được từ bản sao lưu hợp lệ.

**Bảng thuật ngữ và cách dùng từ**

- **[Bản dịch ưu tiên](#glossary-series-memory-and-translation-memory)** · Đính kèm bảng thuật ngữ JSON hoặc duyệt thuật ngữ dự án để hướng dẫn trình dịch và phát hiện cách dịch bị bỏ sót khi rà soát.
- **[Tìm thuật ngữ lặp lại trên máy](#glossary-series-memory-and-translation-memory)** · Quét một tệp phụ đề để tìm tên và từ lặp lại, kèm số lần xuất hiện và một vài ID đoạn cho mỗi gợi ý.
- **[AI gợi ý thuật ngữ](#glossary-series-memory-and-translation-memory)** · Yêu cầu phân tích riêng theo ngôn ngữ đích hoặc cho phép mô hình có hỗ trợ đề xuất thuật ngữ khi dịch, tốn thêm token đầu ra nhưng không cần yêu cầu riêng. Ở phiên bản 0.22.0, đề xuất chờ bạn xem sau tác vụ và không dùng để hướng dẫn các lô sau.
- **[Nghĩa theo cảnh](#choose-where-a-term-applies)** · Khi một từ có nhiều nghĩa, dùng bảng thuật ngữ JSON để giới hạn một cách dịch cho dải đoạn, tệp và ngôn ngữ đích cụ thể.
- **[Thuật ngữ theo vùng](#choose-where-a-term-applies)** · Đặt cách dịch ưu tiên theo cặp ngôn ngữ. Trong cùng phạm vi, mục khớp với vùng được ưu tiên hơn mục chung.
- **[Biến thể chính tả và chữ hoa](#choose-where-a-term-applies)** · Gom các tên gọi khác nhau vào một bản dịch đã duyệt và tìm các phê duyệt mâu thuẫn. Viết hoa tên riêng trong bảng để tránh khớp với từ thường viết thường.
- **[Thuật ngữ dự án](#choose-where-a-term-applies)** · Tìm mục trong bảng thuật ngữ và bộ nhớ theo nội dung hoặc trạng thái, sửa bản dịch và ghi chú, rồi duyệt, từ chối hoặc xóa.
- **[Gộp mục thuật ngữ](#choose-where-a-term-applies)** · Gộp các mục tương thích không có tên gọi khác, giữ lại bản dịch được chọn đầu tiên, toàn bộ ghi chú và điểm tin cậy cao nhất.
- **[Trao đổi bảng thuật ngữ và bộ nhớ dịch](#choose-where-a-term-applies)** · Xuất mục dự án sang CSV, JSON hoặc TMX, hoặc xem trước khi nhập rồi chọn bỏ qua hay thay thế các mục xung đột.

**Bộ nhớ dịch và kiểm tra cả mùa**

- **[Dùng lại lời thoại đã duyệt](#reuse-a-line-or-compare-similar-wording)** · SubNyx có thể tự dùng lại bản dịch đã duyệt khi nguyên văn sau chuẩn hóa, cặp ngôn ngữ và ngữ cảnh xung quanh đều khớp.
- **[Lời thoại lặp trong cảnh](#reuse-a-line-or-compare-similar-wording)** · SubNyx có thể chỉ dịch một lần nếu lời thoại xung quanh, người nói và các manh mối khác đều khớp.
- **[So sánh cụm từ gần giống](#reuse-a-line-or-compare-similar-wording)** · Xem điểm tương đồng cùng khác biệt về số, chữ hoa hoặc dạng phủ định tiếng Anh trước khi sao chép bản dịch đã duyệt.
- **[Bộ nhớ dịch cục bộ](#reuse-a-line-or-compare-similar-wording)** · Chọn tệp SQLite mới hoặc có sẵn rồi xem lại các bản dịch SubNyx lưu dưới dạng đề xuất trước khi duyệt để dùng lại.
- **[Sửa bản dịch đã lưu](#reuse-a-line-or-compare-similar-wording)** · Sửa bản dịch vẫn giữ được ngữ cảnh. Khi thay đổi nguyên văn hoặc cặp ngôn ngữ, mục này chỉ còn dùng làm gợi ý.
- **[Tìm kiếm bộ nhớ nhanh hơn](#reuse-a-line-or-compare-similar-wording)** · Tạo hoặc cập nhật chỉ mục cục bộ để tăng tốc tìm kiếm trong bộ nhớ dịch lớn mà vẫn giữ nguyên các mục đã duyệt.
- **[Lập bảng thuật ngữ cho cả mùa](#check-a-season-for-inconsistencies)** · Đặt số tập tối thiểu có chứa tên và cụm từ lặp lại. Dịch các thuật ngữ đã chọn rồi lưu vào bộ nhớ phim bộ hoặc xuất bản nháp sang JSON.
- **[Cài đặt riêng cho một tập](#how-do-i-keep-character-names-consistent-across-a-season)** · Chọn tệp bộ nhớ riêng hoặc ưu tiên mục thuật ngữ của tác vụ hơn mục tương ứng của phim bộ.
- **[Cập nhật nhân vật phim bộ](#how-do-i-keep-character-names-consistent-across-a-season)** · Xem số tên sẽ được thêm hoặc sửa trước khi gộp danh sách nhân vật dự án. Nhập hoặc xuất danh sách dạng JSON hay CSV.
- **[Tệp thuật ngữ phim bộ](#how-do-i-keep-character-names-consistent-across-a-season)** · Xem trước số thuật ngữ mới và đã sửa trước khi nhập, hoặc xuất thuật ngữ đã duyệt theo cặp ngôn ngữ sang JSON.
- **[Thuật ngữ phim bộ cũ](#how-do-i-keep-character-names-consistent-across-a-season)** · Sao chép thuật ngữ đã lưu thiếu nhãn ngôn ngữ vào cặp ngôn ngữ đã chọn, giữ nguyên các mục đã duyệt ở đó.
- **[Xử lý cảnh báo trong mùa phim](#check-a-season-for-inconsistencies)** · Tìm theo tập, đoạn hoặc nội dung. Chấp nhận biến thể, bỏ qua cảnh báo hoặc sửa trên bản sao riêng sau khi SubNyx xác nhận các tệp chưa thay đổi.

</details>

<details>
<summary><strong>Tệp, định dạng và dịch vụ dịch · 40</strong></summary>

**Tệp, luồng trong video và OCR**

- **[Kiểm tra đầu vào](#start-with-a-file-or-a-season)** · SubNyx đánh dấu ký tự bị lỗi và văn bản thừa, đồng thời dừng trước khi dịch nếu thấy khoảng thời gian không hợp lệ.
- **[Xem trước bảng mã](#choose-a-track-and-read-picture-subtitles)** · So sánh tối đa ba mẫu văn bản bị lỗi hiển thị trước khi chọn bảng mã như Windows-1256 cho tiếng Ả Rập.
- **[Kiểm tra ngôn ngữ nguồn](#start-with-a-file-or-a-season)** · So sánh nhãn luồng với mẫu lời thoại trên máy và sửa nếu nhận diện nhầm ngôn ngữ.
- **[Tìm luồng lời thoại](#choose-a-track-and-read-picture-subtitles)** · Xem lý do SubNyx ưu tiên luồng hội thoại đầy đủ hơn luồng chỉ có chữ trên màn hình, kiểm tra ngôn ngữ và định dạng hoặc chọn luồng theo số.
- **[Luồng văn bản MP4 và MOV](#protect-existing-subtitles)** · Trích xuất SRT có mốc thời gian từ luồng `mov_text` mà vẫn giữ nguyên video.
- **[OCR ảnh khó đọc](#choose-a-track-and-read-picture-subtitles)** · Chọn trong 13 ngôn ngữ và hệ chữ OCR, gồm tiếng Ả Rập và cả hai dạng chữ Hán. SubNyx có thể thử đọc lại ảnh mờ với độ tương phản và bố cục khác.
- **[Đối chiếu OCR với hình ảnh](#choose-a-track-and-read-picture-subtitles)** · Chuyển tới chỗ nhận dạng chưa chắc chắn khi phát video. Đối chiếu ảnh gốc và sửa dòng trống hoặc mốc kết thúc bị thiếu trong SRT.
- **[Dùng lại văn bản đã nhận dạng](#choose-a-track-and-read-picture-subtitles)** · SubNyx lưu riêng kết quả OCR để dùng lại khi dịch sang ngôn ngữ khác.

**Mùa phim, ngôn ngữ và đầu ra**

- **[Chọn một nguồn mỗi tập](#folder-filters-and-multilingual-output)** · Quét cả thư mục con, kể cả tệp TS và M2TS. Kiểm tra luồng hoặc tệp phụ đề từng tập rồi chọn các tập đã sẵn sàng dịch.
- **[Bỏ qua tập đã dịch](#folder-filters-and-multilingual-output)** · Chỉ bỏ qua đầu ra SubNyx đã xác minh, bỏ qua mọi phụ đề khớp và hợp lệ hoặc dịch lại.
- **[Nhiều ngôn ngữ đích](#folder-filters-and-multilingual-output)** · Dịch riêng và tạo một tệp cho mỗi ngôn ngữ, kể cả mã ngôn ngữ được hỗ trợ nhưng chưa có trên trình đơn.
- **[Phụ đề song ngữ](#folder-filters-and-multilingual-output)** · Hiển thị câu gốc phía trên bản dịch trong cùng tệp phụ đề mà không cần thêm yêu cầu dịch.
- **[Không ghi đè](#protect-existing-subtitles)** · Giữ nguyên bản gốc và lưu bản sao có đánh số bên cạnh nếu tên tệp theo ngôn ngữ đã được dùng.

**Định dạng, tên và ngôn ngữ**

- **[Bảo vệ thẻ và dấu xuống dòng](#how-subnyx-protects-subtitle-formatting)** · SubNyx dùng ký hiệu tạm thay cho thẻ và dấu xuống dòng cần bảo vệ, rồi kiểm tra thứ tự khi dựng lại từng đoạn.
- **[Giữ cấu trúc WebVTT](#how-subnyx-protects-subtitle-formatting)** · Dịch nội dung hiển thị, giữ nguyên mã đoạn, cài đặt thời gian, thẻ giọng nói, khối định kiểu và ghi chú.
- **[Hình vẽ ASS](#how-subnyx-protects-subtitle-formatting)** · SubNyx giữ nguyên hình vẽ véc-tơ. Nếu một sự kiện chứa cả lệnh vẽ và lời thoại, SubNyx để nguyên, không dịch và đưa ra cảnh báo.
- **[Nhấn mạnh trong dòng](#italics-and-other-inline-styles)** · Mặc định, SubNyx bỏ định dạng đậm, nghiêng, gạch chân và gạch ngang khi an toàn. Bạn có thể giữ chúng hoặc để SubNyx quyết định theo hệ chữ.
- **[Đặt phần nhấn mạnh đúng chỗ](#italics-and-other-inline-styles)** · Mô hình tương thích có thể dịch trọn câu nếu đủ điều kiện. SubNyx khôi phục định dạng nhấn mạnh khi xác định chắc chắn cụm từ tương ứng.
- **[Định dạng tên nhân vật](#names-text-direction-and-credits)** · Đặt tên đã duyệt hoặc do AI nhận diện trong ngoặc kép, ngoặc đơn hoặc để nguyên. Mặc định, mô hình tương thích dùng ngoặc đơn, dịch máy trực tiếp để nguyên.
- **[Giọng điệu và cách xưng hô](#tone-formality-and-arabic-agreement)** · Chọn Tự nhiên, Trang trọng, Anime hoặc Sát nghĩa. Nếu được hỗ trợ, yêu cầu cách xưng hô trang trọng, thân mật hoặc để mô hình xét từng cảnh.
- **[Cấu hình ngôn ngữ](#tone-formality-and-arabic-agreement)** · Dùng hướng dẫn tự động cho tiếng Ả Rập, Đức, Pháp, Tây Ban Nha, Nga hoặc Do Thái, hoặc chọn cấu hình Universal.
- **[Hòa hợp giống trong tiếng Ả Rập](#tone-formality-and-arabic-agreement)** · Khi dịch từ tiếng Anh sang tiếng Ả Rập bằng mô hình tương thích, dùng ngữ cảnh, yêu cầu kiểm tra lại câu còn nghi vấn hoặc ưu tiên giống đực nếu thiếu căn cứ.
- **[Chữ từ phải sang trái và dấu ẩn](#names-text-direction-and-credits)** · SubNyx loại bỏ lệnh ép hướng, giữ ký tự điều khiển nối chữ và thêm dấu chỉ hướng cho văn bản từ phải sang trái. Trình phát ASS tương thích có thể chọn hướng theo dòng.
- **[Dấu câu tiếng Ả Rập, Ba Tư và Urdu](#names-text-direction-and-credits)** · SubNyx điều chỉnh dấu câu trong các ngôn ngữ này, giữ nguyên dấu phân cách số và dòng chỉ có tiếng Anh.
- **[Dòng ghi công SubNyx](#names-text-direction-and-credits)** · Thêm tên bạn bên dưới dòng ghi công cố định của SubNyx cho một bản dịch.

**Dịch vụ và mô hình dịch**

- **[Mô hình AI và điểm cuối tùy chỉnh](#choose-a-translation-service)** · Dùng OpenAI, Gemini, OpenRouter hoặc máy chủ tương thích. Nếu được hỗ trợ, duyệt danh sách mô hình có thể dùng để dịch và rà soát.
- **[Dịch vụ dịch trực tiếp](#choose-a-translation-service)** · Kết nối DeepL, Google Cloud Translation, Azure hoặc LibreTranslate. Ngôn ngữ hỗ trợ và tùy chọn ngữ cảnh tùy theo dịch vụ.
- **[Dịch trực tuyến không cần khóa](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Dùng Google Translate không chính thức với MyMemory dự phòng nếu có, hoặc chỉ định một dịch vụ.
- **[Dịch ngoại tuyến](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Dùng cặp ngôn ngữ Argos đã cài, Ollama hoặc máy chủ cục bộ. Kiểm tra để cả trình rà soát và dịch vụ dự phòng tùy chọn cũng chạy trên máy.
- **[Dịch qua phiên tác nhân](#use-subnyx-with-an-ai-agent)** · Phiên Codex, Hermes hoặc Claude Code đã đăng nhập dịch từng lô bằng hạn mức riêng, còn SubNyx kiểm tra và dựng lại tệp.
- **[Kiểm tra nhà cung cấp trước khi dịch cả tập](#check-a-provider-before-translating)** · Phân biệt cài đặt đã lưu, kết nối hiện tại và lần dịch thử trước. Dịch thử ba đoạn là tùy chọn và có thể tốn hạn mức.
- **[Lưu thông tin xác thực](#check-a-provider-before-translating)** · Giữ khóa cho một phiên SubNyx hoặc lưu trong kho thông tin xác thực của hệ điều hành nếu có.
- **[Chọn máy chủ OpenRouter](#check-a-provider-before-translating)** · Sắp thứ tự máy chủ, cho phép hoặc chặn chuyển máy chủ và ưu tiên giá, thời gian phản hồi hoặc tốc độ xuất kết quả.
- **[Mức suy luận](#check-a-provider-before-translating)** · Chọn mức suy luận cho mô hình OpenRouter có hỗ trợ và tính đến thời gian cùng lượng token bổ sung.

**Chi phí, quyền riêng tư và tốc độ**

- **[Xem bên nhận và dữ liệu gửi đi](#estimate-costs-and-see-what-leaves-your-computer)** · Kiểm tra dịch vụ nào có thể nhận lời thoại, ghi chú, thông tin nhân vật, siêu dữ liệu và bản nháp cho từng ngôn ngữ đích.
- **[Ước tính trước khi gửi](#estimate-costs-and-see-what-leaves-your-computer)** · Xem trước số lô, yêu cầu và token trên máy, kể cả với luồng văn bản nhúng. Thêm đơn giá đầu vào và đầu ra nếu chưa rõ chi phí.
- **[Mức dùng ước tính và thực tế](#estimate-costs-and-see-what-leaves-your-computer)** · So sánh ước tính của tác vụ với mức dùng được báo cáo, gồm cả lần thử lại, sửa lỗi và yêu cầu rà soát thêm nếu có dữ liệu.
- **[Chia lô theo cảnh](#batch-size-scene-boundaries-and-speed)** · Tách ở khoảng lặng, đưa thêm dòng vào mỗi yêu cầu hoặc chia lô cố định mà vẫn giữ nguyên mốc thời gian.
- **[Lô đồng thời và khoảng chờ](#batch-size-scene-boundaries-and-speed)** · Đặt số lô chạy cùng lúc mỗi tệp và khoảng chờ giữa các yêu cầu. Cài đặt ngữ cảnh và nhà cung cấp có thể hạ giới hạn này.
- **[Giới hạn token toàn yêu cầu](#limit-the-complete-request)** · Tính cả hướng dẫn, ngữ cảnh, lời thoại, chỗ cho phản hồi và phần dự phòng khi lập kế hoạch gọi mô hình.

</details>

<details>
<summary><strong>Rà soát trực tiếp, chỉnh sửa và kiểm tra chất lượng · 42</strong></summary>

**Rà soát trực tiếp**

- **[So sánh luồng theo thời gian](#video-playback-and-track-matching)** · Nhấn vào một trong hai bên của cặp đã căn thời gian để tạm dừng ở cảnh đó. Bản gốc chỉ được đọc, dấu gạch ngang cho biết chưa ghép chắc chắn.
- **[Tìm luồng phụ đề](#video-playback-and-track-matching)** · Liệt kê luồng nhúng và tệp khớp nằm cạnh video, đưa ngôn ngữ ưu tiên lên đầu hoặc thêm tệp riêng.
- **[Phụ đề có định dạng và chồng thời gian](#video-playback-and-track-matching)** · Xem trước hiệu ứng ASS và SSA bằng libass. Các dòng SRT hoặc WebVTT hiện cùng lúc xếp chồng dưới dạng văn bản thuần, đoạn mới nhất được tô sáng.
- **[Tìm cảnh báo khi phát](#follow-playback-or-jump-to-a-line)** · Xem lần lượt cảnh báo về kiểu trình bày hoặc độ dễ đọc. Khi bạn tìm kiếm, cuộn hoặc sửa, tính năng tự cuộn tạm dừng để giữ nguyên dòng đang xem.
- **[Khôi phục bản nháp rà soát](#recover-a-review-draft)** · Mở lại cùng video và luồng, chọn bản nháp phù hợp rồi so sánh các chỉnh sửa bị đánh dấu với bản gốc trước khi xác nhận.
- **[Lịch sử chỉnh sửa theo luồng](#apply-an-edit-and-save-a-copy)** · Khôi phục dòng gốc hoặc hoàn tác và làm lại riêng cho từng luồng. Ngoài ô nhập văn bản, dùng Ctrl+Z và Ctrl+Y.
- **[Lưu bản đã rà soát](#apply-an-edit-and-save-a-copy)** · Lưu một luồng bằng Ctrl+S hoặc lưu mọi luồng đã sửa cùng lúc. SubNyx giữ nguyên phụ đề gốc và video.
- **[Phát trong trình duyệt](#video-playback-and-track-matching)** · Nếu trình duyệt không phát trực tiếp được video, SubNyx có thể tạo bản sao tạm trên máy. Bạn có thể hủy quá trình này.

**Chỉnh sửa văn bản và chính tả**

- **[Rà soát không cần video](#review-two-files-without-video)** · Sửa bản dịch cạnh nguyên văn, mở rộng đoạn để xem lời thoại xung quanh, người nói và thuật ngữ đã duyệt, rồi lưu bản sao riêng.
- **[Dùng lại quy tắc sửa hàng loạt](#fix-repeated-wording-and-check-spelling)** · Xem trước các phép thay thế theo thứ tự trên đoạn đã chọn, kết quả đã lọc hoặc cả tệp. Hoàn tác cùng lúc hoặc lưu tối đa 50 quy tắc dưới dạng JSON.
- **[Lọc và bỏ qua cảnh báo](#review-two-files-without-video)** · Tìm ở cả hai văn bản và lọc theo mức độ nghiêm trọng hoặc độ dễ đọc. Cảnh báo đã bỏ qua vẫn ẩn ở lần chạy sau nếu văn bản không đổi.
- **[Tốc độ đọc và độ dài dòng](#check-the-translation-before-delivery)** · Cả hai trình sửa đều so sánh số ký tự mỗi giây, dòng dài nhất và số dòng với giới hạn của bạn.
- **[Kiểm tra chính tả trên máy](#fix-repeated-wording-and-check-spelling)** · Kiểm tra tối đa 100 đoạn bằng từ điển tiếng Anh Mỹ có sẵn hoặc từ điển Hunspell của bạn. SubNyx bỏ qua từ đã duyệt trong bảng thuật ngữ và tên bạn loại trừ.
- **[Tìm biến thể từ](#fix-repeated-wording-and-check-spelling)** · Với 12 ngôn ngữ nguồn, SubNyx gợi ý các dạng có thể có của thuật ngữ đã duyệt để bạn xác minh.
- **[Duyệt thuật ngữ khi sửa](#glossary-series-memory-and-translation-memory)** · So sánh tên và thuật ngữ đề xuất với bản dịch rồi duyệt hoặc từ chối từng gợi ý trong trình sửa.
- **[Sửa thẻ phụ đề](#review-two-files-without-video)** · Dùng Chỉ văn bản để chỉnh vị trí ASS hoặc chú âm ruby. Rà soát trực tiếp bảo vệ định dạng ẩn trong lúc bạn sửa.
- **[Trang rà soát độc lập](#review-two-files-without-video)** · Mở trình sửa cục bộ từ dòng lệnh với bản gốc, bản dịch và tệp CSV rà soát nếu có.

**Kiểm tra chất lượng và độ dễ đọc**

- **[Mức độ kiểm tra](#check-the-translation-before-delivery)** · Chọn Nới lỏng, Bình thường hoặc Chuyên nghiệp để kiểm tra trên máy độc lập với chế độ chất lượng bản dịch.
- **[Số và lượt thoại](#check-the-translation-before-delivery)** · Kiểm tra cục bộ đánh dấu số thay đổi, dấu ngoặc thiếu cặp và đoạn hội thoại có thể đã gộp lời hai người thành một.
- **[Đoạn chưa dịch](#check-the-translation-before-delivery)** · Phát hiện từ có thể vẫn ở ngôn ngữ nguồn và hệ chữ bất thường trong bản dịch.
- **[Phản hồi bất thường của mô hình](#check-the-translation-before-delivery)** · SubNyx tìm lời bình của trợ lý, thông báo lỗi, JSON lẫn vào văn bản và bản dịch giống hệt nhau một cách đáng ngờ cho các câu khác nhau.
- **[Giới hạn đọc và cân đối dòng](#check-the-translation-before-delivery)** · Đặt giới hạn tốc độ đọc, thời lượng và dòng, đánh dấu dòng lệch nhau hoặc bản dịch quá dài so với bản gốc.
- **[Cân đối ngắt dòng](#check-the-translation-before-delivery)** · Cho SubNyx phân bố lại từ trên hai dòng khi an toàn, giữ nguyên thời gian và định dạng đoạn.
- **[Ngắt dòng sai chỗ](#check-the-translation-before-delivery)** · SubNyx đánh dấu dòng trống hoặc chỉ có dấu câu và có thể sửa ngắt dòng sai trong lời thoại SRT hai dòng đơn giản.
- **[Kiểm tra Netflix Arabic](#check-arabic-dialogue-in-context)** · Đánh dấu lời thoại vượt giới hạn đọc hoặc sai quy tắc dấu câu và định dạng người nói. SubNyx bỏ qua chữ trên màn hình, bài hát và tiêu đề đã nhận diện.
- **[Rút gọn lời thoại tiếng Ả Rập](#check-arabic-dialogue-in-context)** · Khi bật kiểm tra Netflix Arabic, yêu cầu một bản ngắn hơn cho mỗi đoạn dài. SubNyx kiểm tra tên, số, phủ định và cách xưng hô trước khi chấp nhận.
- **[Tên và cách xưng hô tiếng Ả Rập](#check-arabic-dialogue-in-context)** · Khi dịch Anh sang Ả Rập, kiểm tra cục bộ đánh dấu tên có thể bị thiếu và mâu thuẫn về danh xưng, giống hoặc dạng số đôi, giữ nguyên bản nháp.
- **[Kiểm tra phụ đề lần cuối](#how-subnyx-protects-subtitle-formatting)** · SubNyx kiểm tra lại văn bản và cấu trúc đoạn sau thay đổi như định dạng tên hoặc thêm dòng ghi công.

**Hiệu đính và ý kiến thứ hai**

- **[Hiệu đính có chọn lọc](#choose-a-reviewer-or-check-an-existing-draft)** · Trau chuốt và Chất lượng tốt nhất có thể tự sửa dòng bị đánh dấu trước khi lưu. SubNyx giữ bản nháp nếu bản sửa làm mất chi tiết được bảo vệ.
- **[Trình rà soát riêng](#choose-a-reviewer-or-check-an-existing-draft)** · Chọn dịch vụ hoặc mô hình khác để hiệu đính có chọn lọc. SubNyx cần bạn đồng ý rõ ràng trước khi gửi bản gốc và bản nháp cho bên đó.
- **[Giới hạn hiệu đính có chọn lọc](#choose-a-reviewer-or-check-an-existing-draft)** · Đặt mức trần cho tổng lượt kiểm tra đoạn, kể cả lần kiểm tra lại nghiêm ngặt hơn. SubNyx ghi nhớ mức dùng khi bạn tiếp tục.
- **[Ý kiến thứ hai với Chất lượng tốt nhất](#fast-balanced-refined-and-best-quality)** · Sau khi lưu, chế độ thử nghiệm Chất lượng tốt nhất gửi đoạn có rủi ro cao hơn tới OpenRouter để rà soát có phí. Nếu không xác định được ngôn ngữ nguồn, SubNyx gửi mọi đoạn đủ điều kiện.
- **[Rà soát toàn bộ](#fast-balanced-refined-and-best-quality)** · Với mọi chế độ, bạn có thể trả phí để OpenRouter nhận xét mọi đoạn đủ điều kiện. Với Chất lượng tốt nhất, bạn nhận một lượt rà soát nâng cao.
- **[Mô hình cho ý kiến thứ hai](#fast-balanced-refined-and-best-quality)** · Chọn mô hình rà soát OpenRouter cho Chất lượng tốt nhất hoặc Rà soát toàn bộ. Với Chất lượng tốt nhất, bạn còn có thể đặt mức suy luận trong tệp cấu hình.
- **[Rà soát bản nháp có sẵn](#choose-a-reviewer-or-check-an-existing-draft)** · Gửi đoạn đã đánh dấu, một dải đoạn hoặc mọi đoạn đủ điều kiện tới OpenRouter kèm lời thoại gốc lân cận để rà soát có phí.
- **[Ngân sách và mức dùng khi rà soát](#choose-a-reviewer-or-check-an-existing-draft)** · Đặt giới hạn yêu cầu và lượng token ước tính cho mỗi cặp tệp. Mức dùng được cộng dồn qua các phiên. Có thể dừng sau yêu cầu hiện tại.
- **[Tiếp tục lượt rà soát bị chặn](#choose-a-reviewer-or-check-an-existing-draft)** · Kiểm tra lại phản hồi đã lưu trên máy hoặc xóa trạng thái bị từ chối sau khi xử lý vấn đề số dư, đăng nhập hoặc giới hạn tần suất. Cả hai thao tác đều không gửi lại văn bản.
- **[Rà soát bằng tác nhân riêng](#decide-which-suggestions-to-keep)** · Sao chép tối đa mười đoạn gốc cùng bản dịch cho tác nhân của bạn rồi dán phản hồi JSON vào SubNyx để kiểm tra.
- **[Xem gợi ý khi phát](#decide-which-suggestions-to-keep)** · Tạm dừng để so sánh gợi ý với cảnh phim, chuyển tới đoạn chưa xử lý tiếp theo hoặc xem trước bản đã duyệt.
- **[Chỉnh sửa liên quan](#decide-which-suggestions-to-keep)** · Khi gợi ý chuyển từ giữa các đoạn, chấp nhận hoặc từ chối các thay đổi liên quan cùng lúc để tránh mất hoặc lặp cụm từ.
- **[Gợi ý chưa chắc chắn](#decide-which-suggestions-to-keep)** · Xem các đoạn mà trình rà soát chưa có đủ căn cứ xác nhận lỗi. SubNyx giữ bản nháp ở các đoạn này.
- **[Lưu quyết định rà soát](#decide-which-suggestions-to-keep)** · Đọc từng giải thích rồi chấp nhận hoặc từ chối đề xuất sửa. Mở lại cùng các tệp để tiếp tục và lưu thay đổi đã chấp nhận vào tệp phụ đề riêng.

</details>

<details>
<summary><strong>Khôi phục, tự động hóa và thiết lập · 32</strong></summary>

**Kiểm tra phản hồi, thử lại và trình dịch dự phòng**

- **[Từ chối ID đoạn lạ](#when-a-reply-skips-a-line)** · Nếu phản hồi có ID không xác định, SubNyx có thể phát hiện trước khi dựng lại tệp để tránh gán văn bản theo vị trí.
- **[Khôi phục lô bị lỗi](#when-a-reply-skips-a-line)** · SubNyx có thể giải thích lỗi khi thử lại hoặc chia nhỏ yêu cầu thất bại. Dòng chưa xử lý được có thể giữ nguyên văn kèm cảnh báo.
- **[Tự giảm tần suất](#when-a-job-goes-wrong)** · Khi dịch vụ có hỗ trợ giới hạn yêu cầu, SubNyx chờ, giảm số yêu cầu đồng thời rồi tăng dần khi các yêu cầu thành công.
- **[Trình dịch dự phòng](#compare-translators-and-choose-backups)** · Xếp thứ tự dịch vụ dự phòng và kiểm tra nhà cung cấp nào thực sự nhận lời thoại nếu dịch vụ đầu tiên gặp lỗi.

**Tác vụ và khôi phục**

- **[Xem trước bản nháp](#job-history-reports-and-benchmarks)** · Xem các dòng gốc gần nhất cạnh bản dịch nháp khi mỗi lô hoàn tất, trước bước kiểm tra cuối.
- **[Dừng an toàn hoặc buộc dừng](#job-history-reports-and-benchmarks)** · Tạm dừng và tiếp tục tác vụ, chờ yêu cầu hiện tại hoàn tất rồi dừng hoặc buộc dừng nếu bị treo.
- **[Số lần thử lại](#when-a-reply-skips-a-line)** · Xem riêng số lần thử lại do mạng, chạy lại lô và chia nhỏ lô trong chi tiết tác vụ nếu có.
- **[Tìm kết quả trước](#job-history-reports-and-benchmarks)** · Tìm tác vụ theo tên tệp hoặc trạng thái, xem đường dẫn đầu ra từng tập, lưu trữ hoặc khôi phục tác vụ đã xong.
- **[Kiểm tra tác vụ gián đoạn khi khởi động lại](#resume-a-season-or-retry-selected-files)** · Khi mở lại, SubNyx tìm kết quả đã lưu mà không tự gửi lại yêu cầu dịch.
- **[Tiếp tục theo ngôn ngữ](#when-a-job-goes-wrong)** · Khi bật điểm lưu, tiếp tục từng ngôn ngữ đích từ tiến độ tương thích đã lưu cho cùng đầu vào và cài đặt.
- **[Thử lại tác vụ gián đoạn](#resume-a-season-or-retry-selected-files)** · Khi bạn chọn Thử lại, SubNyx kiểm tra bản dịch đã xong nào có thể dùng lại an toàn trước khi gửi thêm.
- **[Tiếp tục cả mùa hoặc thử lại tệp đã chọn](#resume-a-season-or-retry-selected-files)** · Dùng ID lần chạy trước cho tập chưa xong hoặc chỉ thử lại các tệp đã chọn bị lỗi hay cần OCR.
- **[Lặp lại tác vụ đã xong](#resume-a-season-or-retry-selected-files)** · Bắt đầu bản dịch riêng với cài đặt đầu ra ban đầu của tác vụ đã hoàn tất.
- **[Khôi phục sau lỗi lưu](#when-a-job-goes-wrong)** · Khi lưu một tệp bị lỗi, đối chiếu bản khôi phục với tập phim và luồng trước khi lưu mà không cần dịch lại.

**Báo cáo, tác nhân và tự động hóa**

- **[Báo cáo đoạn và tác vụ](#job-history-reports-and-benchmarks)** · Xuất thời gian, nguyên văn, bản dịch và mức cảnh báo theo đoạn sang CSV hoặc lưu tóm tắt tác vụ dạng JSON kèm đường dẫn và ngôn ngữ.
- **[Báo cáo thư mục](#job-history-reports-and-benchmarks)** · Lọc báo cáo HTML theo trạng thái hoặc mở tệp CSV tác vụ đi kèm để so sánh kết quả giữa các tệp.
- **[Thư mục báo cáo và tiến độ](#job-history-reports-and-benchmarks)** · Chọn vị trí riêng cho báo cáo và tệp tiến độ, giữ bản dịch cạnh bản gốc.
- **[Trình đơn dòng lệnh và tập lệnh](#use-subnyx-with-an-ai-agent)** · Dùng lựa chọn đánh số cho một tệp hoặc luồng trong video, hoặc viết tập lệnh CLI để dịch lặp lại qua nhiều thư mục.
- **[Tự động hóa JSON và MCP](#use-subnyx-with-an-ai-agent)** · Cho tác nhân kiểm tra tệp, ước tính, bắt đầu tác vụ, theo dõi tiến độ và lấy báo cáo qua lệnh có cấu trúc hoặc 23 công cụ MCP.
- **[Theo dõi tác vụ tự động](#reconnect-to-an-automated-job)** · Dùng lại khóa gửi cho yêu cầu khởi chạy giống hệt và kết nối lại theo ID tác vụ nếu mất kết nối.
- **[Xem trước chỉnh sửa của tác nhân](#reconnect-to-an-automated-job)** · Kiểm tra các kết quả khớp rồi dùng ID bản xem trước được trả về để áp dụng thay đổi cho tệp riêng.
- **[Đánh giá theo bản sửa đã lưu](#job-history-reports-and-benchmarks)** · So sánh kết quả với hồ sơ chỉnh sửa của bạn bằng CLI đánh giá và dùng lại nhận xét đã lưu trong bộ nhớ đệm.

**Giao diện, thiết lập và hỗ trợ**

- **[Mười ngôn ngữ giao diện](#more-help)** · Đổi ngôn ngữ mà vẫn giữ cài đặt dịch, với bố cục từ phải sang trái cho tiếng Ả Rập và Ba Tư.
- **[Điều hướng bằng bàn phím](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Chuyển thẳng đến nội dung chính, di chuyển giữa các điều khiển bằng bàn phím và đọc bản tóm tắt lỗi dạng văn bản.
- **[Tìm kiếm trợ giúp](#more-help)** · Tìm tính năng trong Trợ giúp và chuyển đến điều khiển tương ứng khi có sẵn.
- **[Cài đặt và sửa chữa trên Windows](#install)** · Cài Python, công cụ đa phương tiện và OCR tiếng Anh cùng lúc. Chạy lại bộ cài để sửa hoặc gỡ SubNyx. Mặc định, tùy chọn và lịch sử được giữ lại.
- **[Kiểm tra và sửa thành phần phụ thuộc](#settings-tools-and-support)** · Tìm công cụ còn thiếu như FFmpeg hay MKVToolNix, cài nếu được hỗ trợ hoặc xem lệnh cho hệ thống của bạn.
- **[Chuẩn bị OCR ngoại tuyến](#settings-tools-and-support)** · Tải tệp ngôn ngữ đã xác minh trước khi ngắt mạng. Quản lý riêng bản cài OCR trên Windows.
- **[Chuyển cài đặt mặc định](#settings-tools-and-support)** · Ghi đè tùy chọn cho một tác vụ hoặc chuyển sang máy khác bằng JSON mà không chuyển hay thay thế khóa đã lưu.
- **[Khôi phục cài đặt](#settings-tools-and-support)** · SubNyx có thể nâng cấp cài đặt cũ và khôi phục bản sao lưu hợp lệ khi không đọc được tệp hiện tại.
- **[Dọn bộ nhớ và lịch sử](#settings-tools-and-support)** · Xem dung lượng đĩa đã dùng, xóa bộ nhớ đệm đủ điều kiện, nhật ký cũ và tệp tạm, rút gọn lịch sử tác vụ mà vẫn giữ phụ đề đã hoàn thành.
- **[Truy nguyên lỗi mà không gửi lời thoại](#trace-a-failed-job)** · Dùng ID hỗ trợ để tìm mục trong nhật ký cục bộ. Xem trước tệp ZIP hỗ trợ đã loại văn bản phụ đề và khóa.

</details>

[Xem Rà soát trực tiếp hoạt động](#live-review) · [Tra cứu tính năng và lệnh](FEATURES.md) · [Hướng dẫn cho tác nhân AI](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Rà soát trực tiếp

**Xem cảnh phim và sửa ngay câu thoại.** Bật **Tự cuộn** để theo dõi dòng hiện tại khi phát video. Nhấn vào một dòng để chuyển đến đúng lúc đó và tạm dừng. So sánh nguyên văn với bản dịch rồi chọn **Áp dụng chỉnh sửa** để thấy ngay thay đổi. **Lưu phụ đề** lưu một bản sao riêng.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Tải video Rà soát trực tiếp (MP4, 14,8 giây)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Phát, chỉnh sửa và khôi phục](#video-playback-and-track-matching)

**Tự thử với cảnh Beacon.** Mở [Beacon.mp4](../examples/beacon/Beacon.mp4), chọn [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) (bản dịch tiếng Ả Rập) để sửa và [Beacon.en.srt](../examples/beacon/Beacon.en.srt) để so sánh. Sửa đoạn 2 rồi lưu bản sao. Để so sánh vị trí chữ, phát cảnh với [Beacon.en.ass](../examples/beacon/Beacon.en.ass) rồi với [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Rà soát trực tiếp.** Đoạn phim ngắn này hiển thị phụ đề tiếng Anh bên cạnh bản dịch tiếng Việt có thể chỉnh sửa.

![Ran trong trình phát, câu tiếng Anh, bản dịch tiếng Việt và dòng đang được chọn](../assets/nyx/live-review-vi.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## SubNyx dịch phụ đề như thế nào?

Trong tập 1223 của *Thám tử Conan*, Ran nhận ra mình để quên điện thoại trong phòng. Cùng theo dõi đoạn **312** từ luồng tiếng Anh đến khi lưu thành phụ đề tiếng Việt. **“Ôi không! Mình để quên điện thoại trong phòng rồi!”**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-vi-mobile.png"><img src="../assets/nyx/cue-timeline-vi.png" width="1400" alt="Đoạn 312. Ran nói “Oh, no! I left my phone in the room!” Bản dịch “Ôi không! Mình để quên điện thoại trong phòng rồi!” giữ nguyên thời lượng 3,75 giây và kiểu DCMain."></picture></p>

Tác nhân nhận lời thoại của Ran, nhãn người nói và ID `312`. SubNyx dùng ID này để đặt bản dịch tiếng Việt vào đúng sự kiện với thời gian và kiểu `DCMain` ban đầu. Khi bật **Thông minh**, yêu cầu còn có thể kèm lời thoại lân cận. Một số đoạn cần ký hiệu bảo vệ định dạng.

<details>
<summary>Xem cách yêu cầu trình bày câu thoại này</summary>

SubNyx 0.22.0 đã chuẩn bị phần lời thoại này ngay trên máy. Yêu cầu đầy đủ còn có các chỉ dẫn. Trong ví dụ này, tác nhân Codex cung cấp bản dịch qua SubNyx. [Tìm hiểu nội dung lời nhắc](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Theo dõi toàn bộ quy trình và xem sự kiện ASS</strong></summary>

![SubNyx đọc phụ đề, tách lời thoại, dịch theo lô, kiểm tra phản hồi, dựng lại tệp rồi mở để rà soát](../assets/nyx/workflow-vi.png)

![Câu “Oh, no! I left my phone in the room!” của Ran được dịch thành “Ôi không! Mình để quên điện thoại trong phòng rồi!” với thời gian và kiểu ASS giữ nguyên.](../assets/nyx/parse-vi.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Làm sao dịch phụ đề ASS của anime mà vẫn giữ đúng vị trí chữ trên màn hình?

Mở tệp ASS hoặc chọn luồng ASS trong video. SubNyx dịch văn bản và lưu tệp ASS với thời gian, kiểu và vị trí ban đầu. Ở **00:42.60** trong tập 1223 của *Thám tử Conan*, ba nhãn vẫn nằm trên lá thư trong khi lời thoại của Ran hiện ở dưới màn hình.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-vi-mobile.png"><img src="../assets/nyx/sign-comparison-vi.png" width="1400" alt="Luồng tiếng Anh và tiếng Việt trên cùng khung hình. ATTORNEY và LUẬT SƯ nằm cạnh chữ Nhật. Tên đã dịch vẫn giữ góc nghiêng bên dưới chữ ký."></picture></p>

Hãy nhìn **ATTORNEY** và **LUẬT SƯ**. Cả hai kết thúc tại cùng một điểm cạnh chữ Nhật. Tên dưới chữ ký vẫn giữ màu xanh lam và góc nghiêng. SubNyx giữ riêng vị trí và kiểu của từng nhãn, độc lập với lời thoại.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Cách SubNyx bảo vệ định dạng phụ đề

SubNyx giữ cấu trúc tệp trên máy. Chẳng hạn, luồng WebVTT có thể chứa mã đoạn, thẻ giọng nói, kiểu và ghi chú. Trình dịch xử lý lời thoại. Khi thẻ hoặc dấu xuống dòng phải đi cùng câu, SubNyx có thể thay bằng ký hiệu rồi kiểm tra vị trí trong phản hồi. Thiếu ký hiệu là lỗi định dạng dù câu dịch đọc vẫn tự nhiên.

Hình vẽ ASS có thể chứa tọa độ thay cho từ ngữ. SubNyx giữ nguyên hình và cảnh báo về sự kiện hỗn hợp có thể còn lời thoại chưa dịch. Kiểm tra kết quả cuối bằng trình phát có đúng phông chữ cần dùng.

<a name="italics-and-other-inline-styles"></a>

### Chữ nghiêng và các kiểu khác trong dòng

Trong **Cài đặt nâng cao → Văn phong và từ ngữ**, **Xóa** là mặc định cho mọi ngôn ngữ khi cài mới. Tùy chọn này bỏ định dạng đậm, nghiêng, gạch chân và gạch ngang trong lời thoại khi an toàn. **Giữ** giữ quy trình xử lý định dạng. **Tự động** xét hệ chữ đích và nguy cơ ngắt giữa từ. Các lựa chọn này độc lập với chất lượng và ngữ cảnh Thông minh. Kiểu cơ sở vẫn có thể là chữ nghiêng và hiệu ứng phức tạp vẫn được bảo vệ.

<a name="names-text-direction-and-credits"></a>

### Tên, hướng chữ và ghi công

Trong **Văn phong và từ ngữ**, chọn cách hiển thị tên nhân vật. Yêu cầu mô hình tương thích dùng ngoặc đơn hoặc ngoặc kép, chỉ định dạng tên đã duyệt trên máy hoặc tắt dấu bao quanh tên. Với phụ đề từ phải sang trái, kiểm tra hướng tự động của ASS và dấu câu trong trình phát. Bản dịch mới mở đầu bằng `Translated by SubNyx` trong ba giây. Thêm người đóng góp cho tác vụ để hiện tên bên dưới trong cùng đoạn. Ví dụ, `--translator-note-text "Alex"` thêm `Contributor — Alex`. Chỉ khi dịch trực tiếp bằng CLI với `--translator-note off` thì dòng ghi công mới ẩn trong lần chạy đó.

ASS, SSA và WebVTT cũng có mã nhận diện SubNyx trong chú thích. SRT dùng các đoạn có thời gian thông thường. Trình sửa hoặc thao tác chuyển định dạng có thể xóa thông tin ghi công. Nhãn tùy chỉnh cũ và cài đặt từng ẩn ghi công không còn chi phối bản xuất mới.

Với ASS/SSA, SubNyx chỉ đặt cỡ chữ của dòng ghi công mở đầu mới bằng 70% cỡ chữ kiểu `Default`. Các kiểu dùng chung giữ nguyên. Trong WebVTT, dòng ghi công hiện ở 70% cỡ thường trên trình phát hỗ trợ định kiểu đoạn. Kiểu ghi công SRT không đổi.

<a name="how-smart-context-works"></a>

## Cách hoạt động của ngữ cảnh Thông minh

Mở **Cài đặt nâng cao → Ngữ cảnh và bộ nhớ → Ngữ cảnh trình dịch thấy**. Trong tập 15 của *Let This Grieving Soul Retire!*, Krai nói “I didn’t know sand rabbits could get that big.” Có hai sự kiện `Top` chen giữa trước khi Sitri đáp “Well, they are monsters.” Để hiểu “they” chỉ gì, cần xem câu cách đó ba đoạn, ngay cả khi câu đáp mở đầu lô mới.

| Cài đặt | Nội dung có thể đi kèm lô | Số lô đồng thời tối đa mỗi tệp |
| --- | --- | ---: |
| **Không có** | Không tự thêm lời thoại lân cận hoặc lịch sử dịch. Vẫn có thể dùng ghi chú chỉ định, mục thuật ngữ và gợi ý về người nói. | 4 |
| **Lân cận lines** | Lời thoại gốc cách tối đa ba đoạn mỗi bên cùng nhãn người nói nếu có. Hữu ích cho đối thoại ngắn. | 2 |
| **Thông minh** | Lời thoại lân cận cùng các dòng gốc gần đây ghép với bản dịch lượt đầu đã được chấp nhận trong tệp này. | 1 |
| **Toàn bộ** | Thông minh kèm phạm vi nguyên văn rộng hơn nếu còn chỗ. Thử khi câu trả lời nhắc lại nội dung cách đó vài dòng. | 1 |

Cài đặt nhà cung cấp và tác vụ có thể hạ các giới hạn này. Free chỉ gửi lời thoại. DeepL có tùy chọn Lân cận riêng cho lời thoại gốc liền kề. Cả hai đều không dùng lịch sử Thông minh hay hướng dẫn về nhân vật.

**Cách Thông minh đưa ngữ cảnh vào yêu cầu.** Lô đầu tiên chưa có bản dịch trước đó. Khi chấp nhận lần lượt từng lô, SubNyx giữ các cặp gần đây, ưu tiên lần xuất hiện mới nhất của dòng gốc lặp lại. Đây vẫn là bản nháp có thể cần người sửa.

1. SubNyx đưa các thuật ngữ đã duyệt trùng khớp vào trước, sau đó tính đến văn phong, tên phim và ghi chú. Đặt thông tin thiết yếu ở đầu **Ghi chú cho trình dịch** hoặc tệp văn bản. Ghi chú dài có thể bị rút ngắn. Nếu riêng thuật ngữ trùng khớp đã vượt giới hạn, tăng **Giới hạn ngữ cảnh** hoặc giảm kích thước lô.
2. SubNyx dành chỗ cho cặp mới nhất còn vừa, rồi thêm đoạn gốc lân cận từ gần đến xa. Khi giới hạn **từ 200 token trở xuống**, một đoạn lân cận được ưu tiên nếu vừa.
3. Nếu bật tóm tắt, tối đa ba bản tóm tắt gần nhất được ưu tiên trước các cặp cũ. Toàn bộ thử thêm một lớp lời thoại gốc trước các cặp cũ rồi mở rộng tiếp nếu còn chỗ.

Mức ngữ cảnh ban đầu là **khoảng 800 token mỗi yêu cầu**, có thể đặt từ 100 đến 20.000. Mức lớn có thể khiến nhiều văn bản lặp lại giữa các yêu cầu. Kiểm tra **Nội dung gửi đi → Chi tiết truyền dữ liệu** trước khi bắt đầu, nhất là khi bật lấy tên phim, thể loại và cốt truyện từ tệp `.nfo` bên cạnh video.

Báo cáo sử dụng ngữ cảnh cho biết lượng lời thoại đã đưa vào và các cặp gần đây bị bỏ qua. Hãy xem trước khi tăng giới hạn.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Cung cấp bối cảnh câu chuyện cho trình dịch

Ngay cảnh đầu, một nhân vật gọi ai đó là “Thuyền trưởng”. Có thể chưa có lời thoại nào giải thích đó là ai. Trong **Dịch → Cài đặt nâng cao → Ngữ cảnh và bộ nhớ**, nhập **One Piece** vào **Tên phim bộ hoặc phim lẻ**. Ở **Ghi chú cho trình dịch**, bạn có thể viết như sau.

> Luffy dẫn đầu băng hải tặc Mũ Rơm. Khi các thành viên gọi cậu là “Thuyền trưởng”, họ đang nói đến chức vụ của cậu trên tàu. Dùng tên các thành viên nhất quán.

Bạn là người cung cấp thông tin này. Chỉ nhập tên phim sẽ không tự tải tóm tắt. Nhập ghi chú, mở tệp văn bản hoặc Markdown, hay lưu bối cảnh thường dùng trong **Ngữ cảnh dự án**. Đặt chi tiết quan trọng nhất lên trước. Mô hình tương thích có thể dùng ngay từ lô đầu, kể cả khi tắt lịch sử lời thoại tự động.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Đọc tóm tắt từ tệp đa phương tiện trên máy

Nếu Kodi hoặc Jellyfin đã lưu tệp `.nfo` cạnh video, bật **Đọc tên, thể loại và cốt truyện** để dùng tệp đó. Tùy chọn này mặc định tắt. SubNyx đọc tệp trên máy. Các chi tiết đã chọn sau đó có thể được gửi làm ngữ cảnh cho dịch vụ dịch. Kiểm tra **Nội dung gửi đi → Chi tiết truyền dữ liệu** trước khi bắt đầu.

<a name="carry-the-story-across-batches"></a>

### Giữ mạch truyện giữa các lô

Với **Thông minh** hoặc **Toàn bộ**, bật **Tóm tắt diễn biến** để mô hình có hỗ trợ trả về tóm tắt ngắn cùng lô đã dịch. Theo diễn biến tập phim, SubNyx có thể đưa vào tối đa ba bản tóm tắt gần nhất nếu còn chỗ. Việc này diễn ra trong lúc dịch và tốn thêm token. Tóm tắt sai có thể ảnh hưởng đến các câu sau. Hãy đưa thông tin đã xác nhận vào ghi chú.

<a name="keep-a-series-consistent"></a>

## Giữ nhất quán cho phim bộ

Trong **Dự án**, tạo dự án hoặc mở thư mục `.nyx-project`. Đặt ngôn ngữ, tùy chọn mặc định và ngữ cảnh chung, rồi chọn **Dùng trong Vùng làm việc**. Bạn có thể điều chỉnh tác vụ hiện tại mà vẫn giữ mặc định của dự án.

<a name="manage-and-recover-a-project"></a>

### Quản lý và khôi phục dự án

Nhân bản dự án trước khi thử bộ mặc định khác. Lưu trữ dự án đã xong để đưa ra khỏi danh sách đang làm. Nếu không mở được dự án, dùng **Project Doctor** để kiểm tra tệp và cơ sở dữ liệu. Bản sao lưu hợp lệ có thể khôi phục tệp cài đặt, nhân vật hoặc thuật ngữ bị hỏng. Giữ một bản sao lưu riêng trước khi di chuyển dự án.

<a name="cast-lists-and-speaker-labels"></a>

### Danh sách nhân vật và nhãn người nói

Trong **Tên và nhân vật → Danh sách nhân vật dự án**, nhập tên cùng tên gọi khác hoặc tải tệp JSON nhân vật. Dùng `unknown` khi chưa chắc. **Xem trước thay đổi** hiển thị mục thêm và xóa. **Áp dụng cho dự án này** thay thế danh sách đã lưu. Với một tệp, dùng **Ngữ cảnh và bộ nhớ → Danh sách nhân vật** hoặc tải JSON hay CSV tại đó.

![Ngữ cảnh Thông minh, tên phim bộ và ba nhân vật nhập thủ công cho tập 15](../assets/nyx/context-vi.png)

*Chúng tôi nhập thủ công Krai, Tino và Liz cho tệp này. Với thông tin chưa chắc chắn, hãy để trạng thái chưa rõ.*

SubNyx đọc được tên người nói từ ASS và WebVTT. Với SRT, chỉ nhập tên đã xác nhận vào **Người nói đã biết trong SRT này**. SubNyx có thể tách nhãn người nói đã xác nhận ở đầu lời thoại. Trong cảnh điện thoại, `RAN` cho biết ai nói. Muốn biết ai nghe cần thêm căn cứ. Để trống trường SRT nếu muốn giữ nhãn trong lời thoại.

Với [ngôn ngữ đích được hỗ trợ](PROJECT_CAST.md), tên khớp trong danh sách nhân vật có thể cung cấp thông tin giới tính của người được nhắc đến hoặc người nói. Mục chưa rõ không cung cấp gợi ý giới tính. Danh sách cảnh tùy chọn gồm những người khớp có lời thoại hoặc được nhắc đến trong lô hay trong phạm vi hai đoạn hai bên.

<a name="build-a-cast-list-from-subtitles"></a>

### Lập danh sách nhân vật từ phụ đề

Bắt đầu với bản nháp trên máy gồm các tên viết hoa lặp lại. Kiểm tra từng tên và gộp tên gọi khác của cùng một người. Ban đầu giới tính là chưa rõ. Nếu yêu cầu AI gợi ý, trước tiên hãy đặt mức chi tối đa và xem những trích đoạn phụ đề nào có thể rời máy. Tự kiểm tra đề xuất. Xem trước thay đổi trước khi thay danh sách dự án.

<a name="who-speaks-and-who-is-listening"></a>

### Ai nói và ai nghe

Hai dòng bắt đầu bằng dấu gạch ngang trong một đoạn có thể là lời của hai người. SubNyx có thể báo cho mô hình tương thích số lượt thoại tìm được. Với một số hội thoại dịch từ tiếng Anh sang tiếng Ả Rập, cách gọi ngay trước khi đổi người nói cũng gợi ý về người nghe. Chỉ khớp danh sách nhân vật thì chưa đủ để xác định người được gọi.

<a name="glossary-series-memory-and-translation-memory"></a>

### Bảng thuật ngữ, bộ nhớ phim bộ và bộ nhớ dịch

Khi nhập bộ nhớ dịch, kiểm tra dự án và cặp ngôn ngữ trong bản xem trước. Tệp hai cột dùng ngôn ngữ nguồn và một ngôn ngữ đích duy nhất của dự án. Nếu có nhiều đích, thêm cột `target_language` và điền cho từng hàng.

- **Thuật ngữ → Bảng thuật ngữ → Thêm mục**. Nhập nguyên văn, bản dịch ưu tiên và cặp ngôn ngữ. Chọn **Đã duyệt** rồi lưu. Mục trùng khớp hướng dẫn mô hình và các bước kiểm tra. Bạn có thể [giới hạn mục trong một dải đoạn](SOURCE_EVIDENCE.md) nếu chỉ áp dụng cho một cảnh.
- **Gợi ý thuật ngữ sau tác vụ**. **Trên máy này** tìm thuật ngữ lặp lại trên máy. **Dùng AI** thêm một yêu cầu phân tích cho mỗi ngôn ngữ đích. Mô hình có hỗ trợ còn có thể đề xuất thuật ngữ trong lô dịch với chi phí thêm token đầu ra. Xem lại đề xuất trước khi duyệt.
- **Kiểm tra cách viết theo ngữ cảnh**. Mở bản gốc và bản dịch trong **Rà soát trực tiếp → Chỉ văn bản**. Chọn bảng thuật ngữ phù hợp nếu có nhiều bảng. Kiểm tra ví dụ và mã ngôn ngữ, rồi sửa và duyệt cách viết hoặc từ chối đề xuất. Chọn bảng đó cho tác vụ sau. Việc duyệt giữ nguyên phụ đề hiện tại.
- **Bộ nhớ dịch**. Duyệt cả câu dịch để dùng lại khi nguyên văn đã chuẩn hóa, cặp ngôn ngữ và ngữ cảnh xung quanh khớp nhau. Mục thiếu ngữ cảnh chỉ dùng làm gợi ý. Với nhiều tác vụ trong cùng mùa, bật **Bộ nhớ bộ phim** và dùng cùng tên phim để chia sẻ nhân vật, thuật ngữ đã duyệt và bộ nhớ trên máy. Bản dịch thuật ngữ vẫn riêng cho từng cặp ngôn ngữ.

<a name="choose-where-a-term-applies"></a>

### Chọn phạm vi áp dụng thuật ngữ

Một từ có thể là tên riêng ở cảnh này và danh từ chung ở cảnh sau. Trong JSON thuật ngữ, giới hạn cách dịch đó vào dải đoạn liên quan. Với bản dịch theo vùng, kiểm tra cả cặp ngôn ngữ. Xem lại các tên gọi khác trước khi duyệt những mục có cùng cách viết.

Dùng mục thuật ngữ dự án để xem trước khi nhập CSV, JSON hoặc TMX và quyết định bỏ qua hay thay thế các mục xung đột. Chỉ gộp được các mục tương thích không có tên gọi khác. Bản dịch được chọn đầu tiên sẽ được giữ lại, nên hãy kiểm tra thứ tự.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Dùng lại câu dịch hoặc so sánh cách diễn đạt gần giống

Một câu đáp ngắn có thể mang nghĩa khác nhau trong hai cảnh. Muốn tự dùng lại bộ nhớ, mục phải được duyệt và khớp nguyên văn sau chuẩn hóa, cặp ngôn ngữ cùng ngữ cảnh xung quanh. Trong một cảnh, SubNyx còn có thể tránh dịch hai lần cùng một đoạn đối thoại khi các manh mối liên quan trùng khớp.

Với kết quả gần khớp, kiểm tra khác biệt về số, chữ hoa hoặc phủ định trước khi sao chép. Chỉ mục tìm kiếm giúp tra cứu nhanh hơn trong bộ nhớ SQLite lớn trên máy. Nếu đổi nguyên văn hoặc ngôn ngữ của mục đã lưu, mục đó chỉ còn dùng làm gợi ý.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Làm sao giữ tên nhân vật nhất quán suốt mùa phim?

Dùng cùng tên phim cho mọi tập và bật **Bộ nhớ bộ phim**. Thêm nhân vật vào danh sách. Ở phiên bản 0.22.0, gợi ý thuật ngữ chờ bạn xem sau từng tác vụ. Duyệt cách viết mong muốn rồi chọn bảng thuật ngữ đó cho tập tiếp theo.

Xem trước cập nhật nhân vật và nhập hoặc xuất thuật ngữ đã duyệt theo cặp ngôn ngữ. Với thuật ngữ cũ thiếu nhãn ngôn ngữ, chọn cặp trước khi sao chép. Các mục đã duyệt được giữ nguyên. Tệp bộ nhớ chọn riêng cho tác vụ được ưu tiên hơn bộ nhớ phim bộ, và mục thuật ngữ trùng khớp của tác vụ được ưu tiên hơn thuật ngữ chung.

<a name="check-a-season-for-inconsistencies"></a>

### Tìm chỗ thiếu nhất quán trong mùa phim

Chạy bước tìm thuật ngữ cả mùa trên máy để thu thập tên lặp lại và duyệt cách viết bạn muốn. Sau khi dịch, kiểm tra tính nhất quán của dự án để tìm thuật ngữ bị bỏ sót hoặc câu chưa dịch. Xem lời thoại xung quanh trước khi áp dụng bản sửa vào các bản sao riêng.

Lọc theo tệp hoặc nội dung. Nếu cố ý dùng hai cách viết, ghi nhận biến thể được chấp nhận hoặc bỏ qua cảnh báo. Nếu đúng là lỗi, kiểm tra đoạn bị đánh dấu. SubNyx xác minh các tệp đã kiểm tra trước khi ghi bản sao đã sửa.

<a name="fast-balanced-refined-and-best-quality"></a>

## Nhanh, Cân bằng, Trau chuốt và Chất lượng tốt nhất

Với một tập phim, hãy bắt đầu bằng **Dịch → Chất lượng → Cân bằng**. Nếu cần bản nháp nhanh để tìm lời thoại bị thiếu sau OCR, thử **Nhanh**. Các chế độ thay đổi cách SubNyx chia lô lời thoại, thông tin trình dịch AI tương thích nhận được và cách SubNyx kiểm tra bản nháp.

| Chế độ | Token mỗi lô¹ | Ngữ cảnh | Kiểm tra trên máy | Khi nào nên dùng |
| --- | ---: | --- | --- | --- |
| **Nhanh** | 1.500 | Không có | Nới lỏng | Đọc lướt tệp dài lần đầu. Lô lớn có thể giảm số yêu cầu và số lần lặp hướng dẫn. |
| **Cân bằng** | 900 | Thông minh | Bình thường | Hội thoại hằng ngày. Câu đáp đầu lô vẫn có thể dựa vào câu hỏi ngay trước đó. |
| **Trau chuốt** | 600 | Thông minh | Chuyên nghiệp | Kiểm tra kỹ trước khi biên tập. SubNyx có thể yêu cầu sửa đoạn bị đánh dấu và tự giữ bản sửa đạt yêu cầu. Lô nhỏ và lần thử lại có thể tốn thêm phí. |
| **Chất lượng tốt nhất (thử nghiệm)** | 600 | Thông minh | Chuyên nghiệp | Khi muốn cân nhắc ý kiến thứ hai. Sau Trau chuốt, SubNyx lưu phụ đề và gửi nguyên văn cùng bản nháp của những đoạn có rủi ro cao hơn đã chọn tới mô hình rà soát OpenRouter. |

¹ Lượng token ước tính cho lời thoại. Hướng dẫn, ngữ cảnh và phản hồi cũng tính vào mức dùng. Bảng hiển thị mặc định của các chế độ cho mô hình nhận hướng dẫn. Kiểm tra giá trị thực khi dùng dự án hoặc cài đặt đã lưu.

**Nên để trình rà soát đọc bao nhiêu?** Chất lượng tốt nhất mở rộng sang mọi đoạn đủ điều kiện nếu SubNyx không xác định được ngôn ngữ nguồn. **Kiểm tra chất lượng → Rà soát toàn bộ** cũng chọn mọi đoạn đủ điều kiện. Với Chất lượng tốt nhất, bạn nhận một lượt rà soát nâng cao cho các đoạn đó. Các chế độ khác cho một lượt tiêu chuẩn. Cả hai tùy chọn đều cần khóa OpenRouter và có thể phát sinh phí dù dùng trình dịch cục bộ. Chọn mô hình rà soát hoặc để trống để dùng mô hình đã cấu hình. Mở **Rà soát** để chấp nhận hoặc từ chối gợi ý và lưu bản sao riêng. Rà soát thêm vẫn có thể bỏ sót chỗ đổi người nói hoặc câu đùa.

![Từ tiếng Anh sang tiếng Việt · OpenRouter · Cân bằng](../assets/nyx/quality-vi.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Kích thước lô, ranh giới cảnh và tốc độ

Trong **Cài đặt nâng cao**, bạn có thể chỉnh độc lập kích thước lô, ngữ cảnh và mức độ kiểm tra. Khi đổi chế độ, các tùy chọn bạn đã chỉnh vẫn được giữ.

- **Trình dịch, tốc độ và chi phí** → **Lô**. **Theo cảnh** tách ở khoảng lặng bạn chọn. Với phỏng vấn có khoảng lặng dài giữa các câu trả lời ngắn, thử **Gộp** để gom thêm lời thoại mà vẫn ngắt ở khoảng cách dài. **Kích thước cố định** bỏ qua khoảng lặng. Cả ba đều giữ mốc thời gian gốc. So sánh kế hoạch chia lô và chi phí ước tính trước khi bắt đầu. Thử lại, sửa lỗi và thêm ngôn ngữ đích có thể làm tăng tổng phí.
- **Kiểm tra chất lượng**. Chọn **Giới hạn tùy chỉnh** trong **Quy tắc tốc độ đọc** để đánh dấu dòng vượt giới hạn ký tự hoặc tốc độ đọc. Kiểm tra trên máy không dùng token của nhà cung cấp. Với hiệu đính có chọn lọc, bạn còn có thể giới hạn lượt kiểm tra đoạn hoặc cho phép trình rà soát riêng. Giới hạn này chỉ áp dụng cho hiệu đính có chọn lọc.

Đặt số lô đồng thời và khoảng chờ giữa các yêu cầu riêng với số tệp đang xử lý. Thông minh và Toàn bộ xử lý lần lượt các lô trong từng tệp để dùng được bản dịch trước đó.

<a name="limit-the-complete-request"></a>

### Giới hạn toàn bộ yêu cầu

Đặt `--request-token-limit` để tính chung hướng dẫn, ngữ cảnh, lời thoại, chỗ cho phản hồi và phần dự phòng. So sánh kế hoạch chia lô trước khi dịch. Giới hạn token mỗi yêu cầu không giới hạn hóa đơn cho cả tập.

<a name="tone-formality-and-arabic-agreement"></a>

### Giọng điệu, mức trang trọng và hòa hợp ngữ pháp tiếng Ả Rập

**Văn phong và từ ngữ**. Chọn Tự nhiên, Trang trọng, Anime hoặc Sát nghĩa để định hướng cách diễn đạt. Khi dịch Anh sang Ả Rập bằng trình dịch AI tương thích, **Tiêu chuẩn** dùng ngữ cảnh, **Kiểm tra thông minh** có thể yêu cầu mô hình kiểm tra lại chỗ hòa hợp chưa chắc chắn, còn **Nghiêm ngặt** thêm hướng dẫn theo đoạn và mặc định dùng giống đực khi chưa xác định được giới tính của người được nói đến. Nghiêm ngặt có thể tăng đáng kể token đầu vào.

<a name="check-the-translation-before-delivery"></a>

## Kiểm tra bản dịch trước khi bàn giao

Tìm văn bản bị thiếu và thẻ định dạng hỏng trước. Tiếp theo, lọc theo tốc độ đọc và dòng dài. Cuối cùng, đọc liền các đoạn kề nhau. Một câu có thể qua mọi kiểm tra cấu trúc mà vẫn gọi nhầm người.

- **Độ dễ đọc** đo số ký tự mỗi giây (CPS), số ký tự mỗi dòng (CPL) và số dòng. Điều chỉnh giới hạn theo đối tượng xem. Dòng dài có thể cần ngắt hợp lý hơn hoặc bớt từ.
- **Tính nhất quán** giúp tìm tên được viết nhiều cách giữa các tập. Kiểm tra người nói, bảng thuật ngữ đã duyệt và ngữ cảnh trước khi thay hàng loạt.
- **Ý kiến thứ hai** có thể phát hiện bản nháp chưa tốt hoặc đề xuất bản sửa làm đổi nghĩa. So sánh cả hai với nguyên văn, chấp nhận hoặc từ chối gợi ý và lưu quyết định.
- **Tệp bàn giao** có thể gồm phụ đề đích, bản song ngữ và báo cáo rà soát. Dùng CSV theo đoạn để tìm từng cảnh báo, HTML để đọc và JSON để tự động hóa. Giữ kín báo cáo có chứa văn bản phụ đề.

Đặt giới hạn riêng cho độ dài dòng, tốc độ đọc và thời lượng. Xem cảnh báo về số thay đổi, đoạn chưa dịch và lượt thoại bị mất. Với dòng đủ điều kiện, tính năng dàn lại dòng có thể chuyển điểm ngắt giữa các từ mà vẫn giữ mốc thời gian.

<a name="check-arabic-dialogue-in-context"></a>

### Kiểm tra lời thoại tiếng Ả Rập theo ngữ cảnh

Khi dịch từ tiếng Anh sang tiếng Ả Rập, xem người nói và đoạn đối thoại trước khi kết luận danh xưng, giống hoặc dạng số đôi bị sai. Cảnh báo thiếu tên nhắc bạn đọc lại câu và giữ nguyên bản nháp.

Các kiểm tra tùy chọn **Netflix Arabic** dựa trên hướng dẫn công khai Arabic Timed Text Style Guide. Chúng cảnh báo về dòng dài, dấu câu và định dạng người nói trong hội thoại. Khi bật rút gọn, bạn có thể yêu cầu phiên bản súc tích hơn cho câu dài. Kiểm tra nghĩa ngay cả khi bản thay thế đạt yêu cầu về tên, số, phủ định và cách xưng hô.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Chọn trình rà soát hoặc kiểm tra bản nháp có sẵn

Để hiệu đính có chọn lọc, chọn trình rà soát và giới hạn số đoạn được kiểm tra. Trình rà soát riêng có thể nhận cả nguyên văn và bản nháp. Với bản dịch có sẵn, so sánh hai tệp trong phần rà soát rồi chọn dòng bị đánh dấu, một dải đoạn hoặc cả tệp. Kiểm tra nơi nhận, giới hạn yêu cầu và lượng token ước tính trước khi cho phép rà soát trực tuyến. Chấp nhận hoặc từ chối từng gợi ý.

Với bản nháp có sẵn, mức dùng khi rà soát có thể cộng dồn qua các phiên. Kiểm tra số yêu cầu còn lại và lượng token dự kiến. Bạn có thể xem mức dùng trước đây hoặc kiểm tra lại phản hồi đã lưu mà không tạo yêu cầu trả phí mới.

<a name="decide-which-suggestions-to-keep"></a>

### Chọn gợi ý muốn giữ

Khi trình rà soát chuyển từ giữa hai đoạn liền kề, chỉ chấp nhận một nửa bản sửa có thể khiến cụm từ lặp lại hoặc biến mất. Xem các thay đổi liên quan cùng nhau. Tạm dừng cảnh để so sánh bản nháp, gợi ý và lý do. Bạn có thể để câu chưa chắc chắn lại sau, mở lại cùng các tệp và lưu thay đổi đã chấp nhận vào phụ đề mới.

Để hỏi tác nhân riêng, sao chép một nhóm tối đa mười dòng gốc cùng bản dịch. Kiểm tra nơi gửi. Dán phản hồi JSON trở lại SubNyx để xác thực trước khi quyết định giữ nội dung nào.

<a name="video-playback-and-track-matching"></a>

### Phát video và ghép luồng

Chọn luồng nhúng hoặc phụ đề khớp nằm cạnh video, hoặc dùng **Thêm phụ đề** để mở tệp riêng. Nếu một luồng tách câu thành hai dòng, số thứ tự đoạn có thể lệch so với luồng kia. SubNyx ghép hai bên theo thời gian. Dấu gạch ngang nghĩa là chưa tìm được cặp đáng tin cậy. Kiểm tra luồng và mốc thời gian trước khi sửa.

SubNyx có thể tạo bản sao tạm trên máy để phát khi trình duyệt cần. ASS và SSA dùng libass để hiển thị văn bản có định dạng. Thiếu phông chữ có thể làm thay đổi hình thức. Các dòng SRT và WebVTT trùng thời gian xếp chồng dưới dạng văn bản thuần.

<a name="follow-playback-or-jump-to-a-line"></a>

### Theo dõi lúc phát hoặc chuyển tới một dòng

Khi bật **Tự cuộn**, danh sách cuộn theo video và luôn hiển thị đoạn hiện tại. Nhấn vào một trong hai bên của hàng để chuyển đến thời điểm đó và tạm dừng. Khi bạn chỉnh sửa, tìm kiếm hoặc cuộn, tính năng tự cuộn tạm dừng để giữ nguyên vị trí dòng. Bật lại Tự cuộn để tiếp tục theo dõi video.

<a name="apply-an-edit-and-save-a-copy"></a>

### Áp dụng chỉnh sửa và lưu bản sao

Sửa bản dịch rồi nhấn **Áp dụng chỉnh sửa**. Trình phát hiển thị thay đổi ngay và SubNyx lưu bản nháp khôi phục trên máy. Phát lại câu đó hoặc dùng **Hoàn tác** và **Làm lại**. Chọn **Lưu phụ đề** để ghi tệp `.reviewed` riêng, hoặc **Lưu tất cả luồng đã sửa** cho nhiều luồng. Phụ đề gốc và video vẫn nguyên vẹn.

<a name="recover-a-review-draft"></a>

### Khôi phục bản nháp rà soát

Mở lại cùng video và luồng. Nếu có nhiều bản nháp trên máy trùng khớp, kiểm tra phiên bản bạn muốn khôi phục. So sánh dòng bị đánh dấu trong bản nháp cũ với bản gốc hiện tại trước khi xác nhận. Thay đổi nằm trong bản nháp cho đến khi bạn lưu bản đã rà soát.

<a name="review-two-files-without-video"></a>

### Rà soát hai tệp không cần video

Mở **Chỉ văn bản**, tải bản gốc và bản dịch, rồi lọc theo cảnh báo hoặc tìm kiếm ở cả hai bên. Mở rộng một dòng để xem lời thoại xung quanh, thông tin người nói và thuật ngữ đã duyệt. Trình sửa này cũng cho phép xem các thẻ quy định vị trí ASS hoặc chú âm ruby. Kiểm tra lại dòng hiển thị sau khi sửa thẻ. [Điều khiển và phím tắt khi rà soát](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Sửa cách diễn đạt lặp lại và kiểm tra chính tả

Trong **Chỉ văn bản**, chọn một số đoạn, kết quả đã lọc hoặc toàn bộ đoạn. Nhập nội dung thay thế hoặc tải bộ quy tắc JSON. Quy tắc chạy từ trên xuống dưới. Chọn **Xem trước thay đổi**, kiểm tra kết quả khớp rồi chọn **Áp dụng bản xem trước**. Hoàn tác cả nhóm nếu cần. Lưu bộ quy tắc để dùng cho các tập sau.

Kiểm tra chính tả trên máy cho tối đa 100 đoạn mỗi lần. Từ điển tiếng Anh Mỹ có sẵn. Với ngôn ngữ khác, chọn tệp Hunspell `.aff` nằm cạnh tệp `.dic` tương ứng rồi xác nhận ngôn ngữ. Tải bảng thuật ngữ đã duyệt và nhập ID đoạn gốc để tìm các dạng từ có thể có.

<a name="start-with-a-file-or-a-season"></a>

## Bắt đầu với một tệp hoặc cả mùa phim

1. Trong **Dịch**, chọn **Tệp phụ đề**, **Phụ đề trong video** hoặc **Thư mục chứa tệp**. Chọn nguồn rồi nhấn **Kiểm tra**. Với một tập phim, xác minh luồng đã chọn có đầy đủ lời thoại. Luồng có nhãn forced có thể chỉ chứa chữ trên màn hình.
2. Đặt ngôn ngữ nguồn và đích. Nếu luồng bị gắn nhãn sai, hãy chọn trực tiếp. Với phụ đề dạng ảnh, kiểm tra OCR trên máy và dữ liệu ngôn ngữ trước. Tên bị đọc sai có thể ảnh hưởng đến mọi bước sau.
3. Chọn trình dịch và chế độ chất lượng. Xem kế hoạch chia lô cùng thông tin có thể rời máy. Nếu chỉ muốn lập kế hoạch, chọn **Chỉ ước tính chi phí, không dịch**. Để dịch, bỏ chọn tùy chọn đó và bắt đầu sau khi kiểm tra nơi nhận và chi phí.
4. Với cả mùa, xem lại tệp đã chọn, phụ đề hiện có và lý do bỏ qua. Tác vụ thư mục luôn giữ lại tệp hiện có. Chọn **Dịch tất cả** để tạo bản sao mới. Theo dõi từng tập trong **Tác vụ**. Sau đó mở đường dẫn đầu ra SubNyx báo, nhất là khi cần tạo bản sao có đánh số.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Chọn luồng và đọc phụ đề dạng ảnh

Đặt **Từ** trước khi chọn luồng trong video. **Tự động** tìm nhãn ngôn ngữ trùng khớp trước rồi xét các luồng thiếu nhãn. Tự chọn số luồng nếu nhãn sai. Nếu văn bản bị lỗi hiển thị, so sánh mẫu bảng mã trên máy trước khi dịch.

Với PGS hoặc SUP, chọn ngôn ngữ nhìn thấy trong ảnh. Trong **Rà soát trực tiếp → Kèm video**, chọn luồng ảnh rồi chọn **Chạy OCR**. Dùng **Vấn đề OCR tiếp** và **Xem ảnh bitmap gốc** để kiểm tra từ chưa chắc chắn. Điền các đoạn trống, lưu SRT đã sửa và dùng làm nguồn dịch.

Với ảnh khó đọc, SubNyx có thể thử lại bằng cài đặt độ tương phản và bố cục khác. Chọn ngôn ngữ hiển thị trên màn hình, kể cả đúng dạng chữ Hán. Dùng lại kết quả OCR đã lưu cho bản dịch khác hoặc dùng SRT đã sửa để tránh lặp lỗi nhận dạng.

<a name="folder-filters-and-multilingual-output"></a>

### Bộ lọc thư mục và đầu ra đa ngôn ngữ

Chọn có quét thư mục con hay không và khi nào bỏ qua bản dịch sẵn có. Sau khi quét, lọc theo trạng thái để xem lý do SubNyx bỏ qua một tập. Tệp đã chọn vẫn được chọn khi ẩn. Trở về **Mọi trạng thái** để kiểm tra toàn bộ lựa chọn.

Đặt **Số tệp cùng lúc** từ 1–4. OCR, bộ nhớ dịch dùng chung và một số nhà cung cấp yêu cầu xử lý tuần tự. Nhập mã như `fr, ja` trong **Thêm ngôn ngữ đích**. Mỗi ngôn ngữ thêm một lượt dịch và một tệp riêng. Trong **Văn phong và từ ngữ**, hiển thị nguyên văn trên mỗi câu dịch mà không gửi thêm yêu cầu cho nhà cung cấp.

<a name="protect-existing-subtitles"></a>

### Bảo vệ phụ đề hiện có

SubNyx thường ghi phụ đề UTF-8 cạnh tệp nguồn với ngôn ngữ đích trong tên tệp. Phụ đề văn bản giữ định dạng gốc. Phụ đề ảnh và mov_text được trích xuất dùng SRT. Với tác vụ thư mục, tìm bản sao có đánh số nếu tên tệp dự kiến đã được dùng. Kiểm tra đường dẫn hiển thị cho từng ngôn ngữ đích trước khi mở.

<a name="choose-a-translation-service"></a>

## Chọn dịch vụ dịch

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Có thể dịch tệp SRT sang tiếng Việt miễn phí hoặc ngoại tuyến không?

Mở tệp SRT, chọn **Tiếng Việt** làm ngôn ngữ đích rồi chọn dịch vụ. Một số dịch vụ AI trực tuyến tính phí theo mức sử dụng.

- **Free** gửi lời thoại tới trình dịch trực tuyến mà không cần khóa API.
- Để **dịch ngoại tuyến**, cài gói Argos cho cặp ngôn ngữ của bạn hoặc dùng mô hình hỗ trợ cả hai ngôn ngữ qua Ollama hay máy chủ cục bộ. Tải trước những gì cần dùng. Chỉ dùng trình rà soát và dịch vụ dự phòng trên máy hoặc tắt chúng.

<a name="which-service-fits-your-project"></a>

### Dịch vụ nào phù hợp với dự án của bạn?

| Nếu bạn muốn… | Hãy chọn | Kiểm tra trước |
| --- | --- | --- |
| Dịch nhanh không cần khóa | Free | Lời thoại được gửi trực tuyến tới Google Translate không chính thức và có thể tới MyMemory. Không dùng được hướng dẫn trong lời nhắc. |
| Kiểm soát mô hình và hướng dẫn | OpenAI, OpenRouter, Gemini hoặc điểm cuối tương thích | Mô hình, giá, tuyến máy chủ và dịch vụ dự phòng tùy chọn. |
| Dùng API dịch trực tiếp | DeepL, Google Cloud, Azure hoặc LibreTranslate | Cặp ngôn ngữ hỗ trợ, gói tài khoản, giới hạn và trạng thái kiểm thử hiện tại của tuyến dịch. |
| Dùng phiên tác nhân có sẵn | Codex, Hermes hoặc Claude Code | Trạng thái đăng nhập, hạn mức và dữ liệu dịch vụ tác nhân có thể nhận. |
| Dịch ngay trên máy | Cặp Argos đã cài hoặc máy chủ mô hình cục bộ | Xác minh điểm cuối và tắt dịch vụ dự phòng bên ngoài, phân tích AI và rà soát trực tuyến. Việc cài mô hình có thể cần Internet. |

<a name="check-a-provider-before-translating"></a>

### Kiểm tra nhà cung cấp trước khi dịch

Trong **Nhà cung cấp**, kiểm tra ngôn ngữ hỗ trợ rồi chọn điểm cuối và mô hình. Giữ khóa cho phiên này hoặc dùng kho thông tin xác thực hệ thống nếu được hỗ trợ. Khóa đã lưu, kết nối thành công và lần dịch thử trước cho biết những thông tin khác nhau. Tùy chọn dịch thử ba đoạn gửi mẫu cho nhà cung cấp và có thể trừ vào hạn mức của bạn.

Với OpenRouter, kiểm tra thứ tự máy chủ và liệu máy chủ khác có được phép tiếp quản hay không. Nếu được hỗ trợ, tăng mức suy luận có thể tăng thời gian chờ và mức dùng tính phí. Kiểm tra lại giá sau khi đổi mô hình.

<a name="compare-translators-and-choose-backups"></a>

### So sánh trình dịch và chọn dịch vụ dự phòng

Mở dự án rồi chọn **So sánh trình dịch**. Chọn một phụ đề văn bản, một ngôn ngữ đích và ít nhất hai nhà cung cấp đã cấu hình. Xem ước tính trước khi xác nhận. Mỗi nhà cung cấp nhận cùng 3–20 đoạn đầu và có thể tính phí mẫu này. Chấm điểm kết quả rồi chọn trình dịch mặc định cho dự án.

Trong **Trình dịch, tốc độ và chi phí**, nhập danh sách **Trình dịch dự phòng** phân cách bằng dấu phẩy. Trình dịch dự phòng có thể nhận lời thoại nếu dịch vụ chính gặp lỗi. **Định tuyến OpenRouter** kiểm soát máy chủ nào phục vụ cùng một mô hình. Đặt thứ tự máy chủ hoặc ưu tiên giá thấp hơn hay phản hồi nhanh hơn.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Ước tính chi phí và xem dữ liệu gửi ra khỏi máy

**Ước tính thực tế cho 522 đoạn.** Với tiếng Anh → tiếng Ả Rập, OpenRouter, Cân bằng và Thông minh, SubNyx ước tính **35 lô ở lượt dịch đầu** cho tập 15 của *Let This Grieving Soul Retire!*. Do chưa nhập giá, SubNyx để chi phí ở trạng thái chưa rõ. Ảnh màn hình này được chụp trước khi gửi. Đổi mô hình, ngữ cảnh, thêm ngôn ngữ đích hoặc thử lại có thể làm thay đổi tổng số.

![Ước tính trên máy là 35 lô cho 522 đoạn. Chưa rõ giá và tùy chọn chỉ ước tính đang bật.](../assets/nyx/estimate-vi.png)

Mở **Nội dung gửi đi → Chi tiết truyền dữ liệu** cho từng ngôn ngữ đích. Lời thoại, ID, ký hiệu định dạng, siêu dữ liệu đã chọn và ngữ cảnh liên quan có thể được gửi tới dịch vụ đã cấu hình. Bước rà soát có thể gửi cả nguyên văn và bản nháp. Video vẫn trên máy. So sánh mức dùng được báo sau khi chạy với hồ sơ tính phí của nhà cung cấp. [Mức sẵn sàng và giới hạn của nhà cung cấp](PROVIDER_STATUS.md)

Với giá tùy chỉnh, nhập đơn giá riêng cho mỗi triệu token đầu vào và đầu ra. Sau khi dịch, đối chiếu mức dùng đã ghi với ước tính và hóa đơn của nhà cung cấp. Thiếu dữ liệu sử dụng có thể khiến một phần chi phí vẫn chưa rõ.

<a name="when-a-job-goes-wrong"></a>

## Khi tác vụ gặp sự cố

| Sự cố | Cách SubNyx xử lý | Cần kiểm tra tiếp |
| --- | --- | --- |
| Đã lưu phụ đề khi chưa rà soát xong | SubNyx giữ bản dịch hợp lệ và chỉnh sửa đã chấp nhận. Lượt rà soát tùy chọn đã dừng. | Mở tệp đã lưu. Nếu mất phản hồi, kiểm tra mức dùng ở nhà cung cấp trước khi yêu cầu rà soát lại. |
| Tệp đã xong lại xuất hiện trong hàng đợi thư mục | Văn bản ngắn có thể khó nhận diện. Quét song ngữ còn cần khớp dòng gốc và không xác minh được luồng nhúng hay phụ đề ảnh. | Kiểm tra tệp đã lưu và bỏ chọn đầu vào đã xong trước khi bắt đầu để tránh trả phí hai lần. |
| Thiếu một câu dịch | Giữ câu trả lời hợp lệ khi có thể và nhắm tới ID bị thiếu. Lô lỗi có thể được chia nhỏ. | Kiểm tra đoạn chưa xử lý và số lần thử lại. Gọi nhiều lần có thể tốn phí. |
| Dịch vụ giới hạn tần suất yêu cầu | Các tuyến được hỗ trợ tuân thủ thời gian chờ thử lại và giảm số yêu cầu đồng thời. | Kiểm tra hạn mức và dịch vụ dự phòng đang bật trước khi thử lại. Bên dự phòng có thể là một nơi nhận khác. |
| Mất kết nối sau khi gửi | Nhà cung cấp có thể vẫn đã xử lý yêu cầu. | Kiểm tra hoạt động của nhà cung cấp trước khi gửi lại. Chưa nhận xác nhận vẫn có thể bị tính phí. |
| Bạn dừng giữa chừng | Điểm lưu tương thích giữ phần đã hoàn thành theo ngôn ngữ đích. | Tiếp tục với cùng đầu vào và cài đặt. Giữ tiến độ không tương thích và kiểm tra chi phí trước khi làm lại từ đầu. |
| Dịch xong nhưng không truy cập được nơi lưu | Tác vụ một tệp bị lỗi có thể có bản khôi phục đã xác minh. | Trong **Tác vụ**, dùng **Tìm bản khôi phục** và **Lưu bản khôi phục** trước **Thử lại**. Giữ tệp khôi phục nếu xác minh thất bại. |
| Một câu nghe không ổn | Kiểm tra cục bộ có thể đánh dấu hoặc để nguyên. | Đối chiếu nguyên văn, OCR, người nói, thuật ngữ, bản nháp và văn bản đã lưu. Sửa câu trong phần rà soát. Chỉ sửa thông tin dùng lại của dự án khi có căn cứ. |

[Khôi phục và quay lại phiên bản trước](ADVANCED_USAGE.md) · [Giới hạn đã biết](../KNOWN_LIMITATIONS.md) · [Chẩn đoán và hỗ trợ](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Khi phản hồi bỏ sót một dòng

Nếu kết quả một lô bị thiếu dòng, các câu trả lời còn lại vẫn có ID riêng. SubNyx có thể giữ câu trả lời hợp lệ, yêu cầu dịch ID bị thiếu và chia yêu cầu lỗi thành nhóm nhỏ hơn. SubNyx cũng kiểm tra ID bất thường, ký hiệu hỏng và lời bình của mô hình lẫn vào văn bản. Xem các dòng chưa xử lý để tìm nguyên văn còn cần dịch.

Kiểm tra số lần thử lại của tác vụ. Thử lại do mạng sẽ lặp yêu cầu, thử lại do xác thực sẽ yêu cầu câu trả lời dùng được, còn chia lô sẽ tạo yêu cầu nhỏ hơn. Cả ba đều có thể ảnh hưởng đến hóa đơn.

<a name="resume-a-season-or-retry-selected-files"></a>

### Tiếp tục mùa phim hoặc thử lại tệp đã chọn

Sau khi khởi động lại, kiểm tra tệp đã xong và bản khôi phục trước. Với tác vụ thư mục bị gián đoạn, dùng ID lần chạy trước và giữ cùng đầu vào, cài đặt. SubNyx kiểm tra tiến độ đã lưu trước khi tiếp tục. Nếu chỉ vài tập lỗi, chọn các tệp đó sau khi xử lý vấn đề như thiếu dữ liệu OCR. Chạy lại tác vụ đã hoàn thành sẽ bắt đầu một bản dịch riêng.

<a name="job-history-reports-and-benchmarks"></a>

### Lịch sử tác vụ, báo cáo và đánh giá

Trong lúc dịch, mở tác vụ để xem trước bản nháp và kiểm tra tiến độ từng tệp. Bạn có thể tạm dừng, tiếp tục hoặc dừng tác vụ. Kiểm tra tệp nào đã xong trước khi chỉ thử lại các tệp lỗi.

Với một đầu vào, tỷ lệ phần trăm tính theo số đoạn được chấp nhận trên mọi ngôn ngữ đích. Thử lại không bị tính hai lần. Tiến độ dưới 100% trong lúc kiểm tra chất lượng và lưu, chỉ đạt 100% sau khi lưu mọi đầu ra và không còn đoạn chưa xử lý. Tác vụ thư mục hiển thị số tệp.

Nếu trình duyệt mất liên lạc, chọn **Kết nối lại** để kiểm tra cùng tác vụ. Nếu chưa nhận được phản hồi khi gửi, mở **Tác vụ** và tìm tác vụ gốc trước khi thử lại. Bỏ qua cảnh báo vẫn để tác vụ chạy trên máy chủ nếu đã bắt đầu. Gửi lại tệp có thể khiến bạn trả phí hai lần.

Tìm trong **Tác vụ** theo tên tệp hoặc lọc theo trạng thái. Mở rộng tác vụ để xem tệp và chi phí. Trước khi dịch, chọn báo cáo CSV, JSON hoặc HTML nếu có trong **Tệp đầu ra**. Trong dự án, **So sánh trình dịch → Bảng đo hiệu năng nhà cung cấp** hiển thị yêu cầu, token và chi phí đã ghi theo nhà cung cấp. Mức dùng chưa rõ vẫn có thể phát sinh phí.

Với [bộ đánh giá riêng](BENCHMARK.md) xây dựng từ hồ sơ chỉnh sửa, chạy `subnyx benchmark verify --data FOLDER` trước khi so sánh điểm. Mặc định, quá trình chấm điểm dùng nhận xét trong bộ nhớ đệm. Giá trị `--max-usd` dương cho phép gửi yêu cầu có phí tới OpenRouter.

<a name="install"></a>

## Cài đặt

[Điểm mới trong 0.22.0](../CHANGELOG.md) · **Tên cũ là Nyx AI Translator.** [Xem thay đổi trong 0.21.0](MIGRATION_V0.21.0.md).

Chọn `SubNyx-0.22.0-Public-Source.zip` từ [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), đối chiếu SHA-256 với `SHA256-DOWNLOADS.txt` trên trang đó rồi giải nén vào thư mục có quyền ghi. Quá trình cài đặt cần Internet để tải các thành phần phụ thuộc. [Đang nâng cấp? Hãy sao lưu trước.](#upgrade-an-existing-python-installation)

**Windows** · Nhấp đúp `1 - Install SubNyx.cmd`. Chương trình cài thành phần phụ thuộc rồi mở giao diện web cục bộ. Lần sau, dùng `2 - Open SubNyx Web GUI.cmd` hoặc `3 - Open SubNyx CLI Menu.cmd`. Xem [hướng dẫn nhanh cho Windows](../WINDOWS_QUICK_START.md).

**macOS và Linux** · Dùng CPython 3.11–3.13 với `venv`. Trên macOS có Homebrew, dùng `brew install python@3.12` và thay `python3` bên dưới bằng `python3.12`. Trên Debian có Python được hỗ trợ, cài `python3-venv`. Chạy từ thư mục đã giải nén.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Với video và luồng nhúng, thêm FFmpeg và FFprobe. MKVToolNix là tùy chọn. Phụ đề ảnh PGS/SUP cần Tesseract và dữ liệu ngôn ngữ tương ứng để OCR sang SRT trên máy. Bộ cài đầy đủ trên Windows gồm các công cụ này và OCR tiếng Anh. Xem [công cụ hệ thống](ADVANCED_USAGE.md#native-media-tools) và [giới hạn nền tảng](../KNOWN_LIMITATIONS.md).

Với gói Python, chọn `nyx_ai_translator-0.22.0-py3-none-any.whl` hoặc bản phân phối mã nguồn `nyx_ai_translator-0.22.0.tar.gz`. Cài [tệp wheel cục bộ](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) trong môi trường ảo. Tải ZIP đầy đủ nếu cần các trình khởi chạy Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Nâng cấp bản cài bằng Python hiện có

Các lệnh mới `subnyx`, `subnyx-gui` và `subnyx-mcp` hoạt động song song với `nyx-translator`, `nyx-translator-gui` và `nyx-translator-mcp`. Trình khởi chạy, hồ sơ, dự án và lịch sử hiện có vẫn ở nguyên vị trí. Giữ tên gói Python `nyx-ai-translator` và tên thư mục hiện tại.

**Muốn quay lại 0.20.4?** Trình đọc cũ có thể bỏ sót dòng ghi công SRT mới, nhất là sau khi chuyển máy. Giữ chế độ ghi đè ở trạng thái tắt, loại trừ tệp đã xong và xem trước lô trước khi gửi bất kỳ nội dung nào. Xem [chuyển đổi và quay lại phiên bản trước](MIGRATION_V0.21.0.md) để tránh bị tính phí lặp.

Lưu bản nháp, dừng SubNyx và sao lưu riêng tư hồ sơ, dự án, phụ đề cùng tiến độ. Giữ bộ cài trước. Làm theo [hướng dẫn nâng cấp, sửa chữa và quay lại phiên bản trước](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) rồi kiểm tra tùy chọn đã lưu trước khi tiếp tục. Xem [chuyển từ phiên bản cũ](MIGRATION_V0.3.1.md) và [ghi chú phát hành](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Cài đặt, công cụ và hỗ trợ

Trong **Cài đặt**, lưu mặc định cho tác vụ sau. Điều chỉnh một tác vụ trong **Dịch**. Để chuyển tùy chọn, xuất sang tệp JSON mới. Tệp chứa điểm cuối và mô hình của nhà cung cấp nhưng không chứa khóa. Kiểm tra dung lượng lưu trữ trước khi xóa bộ nhớ đệm đủ điều kiện.

Mở **Trợ giúp → Công cụ tùy chọn** để kiểm tra công cụ đa phương tiện và tải ngôn ngữ OCR trước khi ngắt mạng. Trong **Trợ giúp → Kiểm tra hệ thống**, chạy chẩn đoán và xem nội dung sẽ có trong ZIP hỗ trợ. Chọn nơi lưu rồi chọn **Xuất gói hỗ trợ**. ZIP không chứa văn bản phụ đề và khóa.

<a name="trace-a-failed-job"></a>

### Truy nguyên tác vụ bị lỗi

Sao chép ID hỗ trợ hiển thị cho tác vụ lỗi để tìm sự kiện tương ứng trong nhật ký cục bộ. Kiểm tra gói hỗ trợ trước khi chia sẻ. Giữ riêng báo cáo dịch vì chúng có thể chứa lời thoại và đường dẫn tệp.

<a name="use-subnyx-with-an-ai-agent"></a>

## Dùng SubNyx với tác nhân AI

Chọn để tác nhân quản lý tác vụ hoặc kiêm cả dịch lời thoại. Khi dùng phiên Claude Code, Codex hoặc Hermes đã đăng nhập làm trình dịch, tác nhân nhận lô nhỏ và trả câu trả lời theo ID. SubNyx xác thực rồi dựng lại phụ đề. Phiên dùng hạn mức và tuân theo chính sách dữ liệu của dịch vụ.

Đưa cho tác nhân **[hướng dẫn vận hành SubNyx dành cho tác nhân AI](AGENT_INTEGRATION.md)**. Tài liệu bao quát CLI cho máy, tùy chọn JSON, cả 23 công cụ MCP, kiểm tra chi phí và quyền riêng tư, tác vụ, khôi phục và cách xác minh đầu ra. Tác nhân có thể điều khiển SubNyx ngay cả khi dịch vụ khác dịch lời thoại.

> Kiểm tra các luồng phụ đề trong thư mục này. Ước tính chi phí dịch lời thoại tiếng Anh sang tiếng Việt. Cho biết tập nào sẽ bị bỏ qua, dịch vụ nào có thể nhận văn bản, khoản phí nào chưa chắc chắn và các tệp đầu ra dự kiến. Dừng trước khi gửi lời thoại hoặc bắt đầu dịch.

Để mở trình đơn dòng lệnh, chạy `subnyx`. Để tìm hiểu tính năng ở định dạng máy đọc được, dùng `subnyx agent capabilities`. Xem [tra cứu lệnh](../examples/COMMANDS.md), [kỹ năng tác nhân](../agent-skills/nyx-translate-subtitles/SKILL.md) và [lược đồ](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Kết nối lại với tác vụ tự động

Lưu khóa gửi và ID tác vụ. Nếu mất kết nối, truy vấn tác vụ trước khi gửi lại bất cứ thứ gì. Chỉ dùng lại cùng khóa cho yêu cầu khởi chạy giống hệt. Khi sửa hàng loạt, xem trước các kết quả khớp rồi dùng ID bản xem trước được trả về để áp dụng thay đổi đã thống nhất lên bản sao riêng. [Lệnh và ví dụ cho tác nhân](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Trợ giúp thêm

Giao diện web có đầy đủ chức năng dịch, rà soát và quản lý dự án cho người dùng thông thường. Mở **Trợ giúp → Mọi tính năng** để tìm điều khiển, xem lệnh nào cung cấp chức năng đó và tìm hiểu các kiểm tra độ tin cậy tự động chạy nền. Giao diện có tiếng Anh, Ả Rập, Ba Tư, Indonesia, Pháp, Việt, Bồ Đào Nha Brazil, Đan Mạch, Tây Ban Nha và Ý. Ngôn ngữ phụ đề được hỗ trợ tùy thuộc vào trình dịch bạn chọn.

[Hướng dẫn giao diện web](WEB_GUI_GUIDE.md) · [Cách dùng nâng cao](ADVANCED_USAGE.md) · [Ghi chú phát hành](../CHANGELOG.md) · [Bảo mật](../SECURITY.md) · [Giấy phép MIT](../LICENSE) · [Thông báo của bên thứ ba](../THIRD_PARTY_NOTICES.md)
