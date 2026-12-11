# Gemini Life

[Sao chép toàn bộ README](https://github.com/nvtin1104/gemini-life/blob/main/README.md?plain=1) · Trong chế độ xem tệp, bấm **Copy raw contents** (biểu tượng hai tờ giấy cạnh nút **Raw**) để sao chép toàn bộ Markdown.

Dùng Gemini để ghi chi tiêu vào Google Sheets, gom việc từ Google Keep và nhận bản tổng hợp theo lịch. Google Drive giữ bảng tính và tài liệu hướng dẫn. NotebookLM lưu các quy trình đã kiểm thử để Gemini có thể tra cứu và áp dụng lại.

[Đến phần chỉ dẫn cho Gemini](#chỉ-dẫn-cho-gemini). Trên GitHub, rê chuột vào từng khối prompt rồi bấm biểu tượng sao chép ở góc trên bên phải.

## 1. Kết nối Google Workspace

1. Mở [Gemini](https://gemini.google.com/) bằng tài khoản Google đang dùng cho Drive, Sheets, Calendar, Tasks và Keep.
2. Vào **Cài đặt và trợ giúp → Ứng dụng đã kết nối** và bật **Google Workspace**. Nếu kết nối không xuất hiện, kiểm tra tính năng thông minh của Google Workspace hoặc quyền do quản trị viên cấp nếu dùng tài khoản cơ quan hay trường học.
3. Tạo thư mục `Gemini Life` trong Drive. Tạo một Google Doc tên `Gemini Life - Quy trình`, dán phần **Chỉ dẫn cho Gemini** bên dưới vào đó và sao chép liên kết. Sau khi thiết lập xong, cập nhật Doc với liên kết bảng tính, tên lịch và tên ghi chú đang dùng.
4. Mở chat mới và thử câu lệnh chỉ đọc: “Dùng @Google Workspace để đọc Google Doc [URL_DOC]. Cho mình biết tên tài liệu và quy tắc xử lý giao dịch trùng.” Nếu Gemini không đọc được, kiểm tra đúng tài khoản và quyền xem, hoặc dán phần chỉ dẫn trực tiếp vào chat.

Thay các giá trị trong ngoặc vuông bằng thông tin thật trước khi gửi prompt. [Kết nối Google Workspace với Gemini](https://support.google.com/gemini/answer/15229592)

## 2. Tạo Sheet chi tiêu

1. Trong Gemini web, yêu cầu một bảng Markdown có các cột `ID | Ngày | Loại | Nhóm | Nội dung | Số tiền | Nguồn | Ghi chú` và một dòng mẫu. Chọn **Export to Sheets** ở bảng kết quả. Nếu nút xuất không có, tạo bảng tính từ Drive và dán hàng tiêu đề vào ô A1. [Xuất bảng từ Gemini sang Sheets](https://support.google.com/gemini/answer/14184041)
2. Đổi tên tệp thành `Chi tiêu cá nhân`, đổi tên tab đầu thành `Giao dịch`, xóa dòng mẫu nếu có và chuyển tệp vào thư mục `Gemini Life` bằng Drive. Trong **Tệp → Cài đặt**, đặt khu vực Việt Nam, múi giờ GMT+07:00, định dạng cột B là ngày và cột F là VND. Ghi `Thu` hoặc `Chi` ở cột C và nhập số tiền dương ở cột F.
3. Tạo tab `Tổng hợp`. Chọn **Chèn → Bảng tổng hợp** với nguồn `'Giao dịch'!A:H`. Dùng `Nhóm` cho hàng, `Loại` cho cột, tổng `Số tiền` cho giá trị và lọc `Ngày` theo tháng muốn xem.
4. Tạo tab `Việc cần làm` với tiêu đề `ID | Việc | Hạn | Trạng thái | Nguồn | Nơi nhắc | Liên kết hoặc ID ngoài | Cập nhật lúc`. Dùng `Mới`, `Đã lên lịch` và `Hoàn tất` cho trạng thái. Dùng tab này để theo dõi tiến độ và đối chiếu việc đã tạo trong Tasks hoặc Calendar.

Prompt ghi chi tiêu mẫu:

```text
Dùng @Google Workspace đọc [URL_DOC] và kiểm tra tab Giao dịch trong [URL_SHEET]. Ghi khoản chi ăn trưa 65.000 VND ngày 11/12/2026, nhóm Ăn uống, nguồn Nhập tay. Kiểm tra trùng trước khi ghi. Nếu lượt chat này không ghi được vào Sheet, trả một dòng TSV theo đúng thứ tự cột để mình dán vào cuối tab.
```

Nếu có **Ask Gemini** trong Google Sheets, có thể mở đúng tệp, yêu cầu chèn dòng tại tab đích, rồi kiểm tra ô đã cập nhật. Nếu thao tác từ Gemini web, mở lại bảng để xác nhận giao dịch xuất hiện đúng một lần. [Gemini trong Google Sheets](https://support.google.com/docs/answer/14356410)

## 3. Ghi chú, đặt nhắc việc và lên lịch tổng hợp

Tạo ghi chú Keep tên `Hộp thư Gemini Life`. Ghi mỗi việc hoặc khoản chi trên một dòng. Thêm ngày, giờ hoặc nguồn khi có. Có thể lưu hóa đơn trong Drive và ghi liên kết vào Keep hoặc cột `Nguồn` của Sheet.

| Nhu cầu | Nơi thực hiện |
| --- | --- |
| Ghi nhanh nội dung cần xử lý | Google Keep |
| Nhắc một việc phải làm và đánh dấu hoàn tất | Google Tasks |
| Giữ một khung giờ và đặt thông báo sự kiện | Google Calendar |
| Nhận bản tổng hợp định kỳ từ nhiều nguồn | Lịch trong Gemini |

**Nhắc một việc trong Tasks**

```text
Dùng @Google Workspace tạo Google Task “Thanh toán tiền điện” vào [NGÀY] lúc 19:00 theo giờ Việt Nam. Đối chiếu tab Việc cần làm và các task hiện có trước khi tạo. Sau khi tạo, trả lại tiêu đề và thời điểm thực tế. Nếu công cụ chỉ lưu được ngày, báo rõ để mình đặt giờ trong Tasks.
```

**Chặn giờ trong Calendar**

```text
Dùng @Google Workspace tạo sự kiện “Chốt chi tiêu tuần” trên lịch [TÊN_LỊCH], từ 20:00 đến 20:30 ngày [NGÀY] theo giờ Việt Nam. Thêm [URL_SHEET] vào mô tả và đặt thông báo trước 10 phút nếu công cụ hỗ trợ. Trả lại liên kết sự kiện nếu có.
```

Mở Tasks hoặc Calendar để kiểm tra đúng ngày, giờ và cài đặt thông báo. Sau khi kiểm tra, cập nhật dòng tương ứng ở tab `Việc cần làm`. [Thao tác Google Workspace từ Gemini](https://support.google.com/gemini/answer/15229592)

**Lên lịch bản tổng hợp trong Gemini**

```text
Tạo lịch Gemini chạy hằng ngày lúc 07:30 theo giờ Việt Nam. Dùng @Google Workspace và quy trình tại [URL_DOC]. Tóm tắt lịch hôm nay trên [TÊN_LỊCH], việc đến hạn hoặc quá hạn ở Google Tasks và tab Việc cần làm trong [URL_SHEET], mục mới cần xử lý trong ghi chú Keep “Hộp thư Gemini Life” và tổng chi hôm qua từ tab Giao dịch. Đối chiếu các mục có cùng liên kết hoặc ID để tránh liệt kê hai lần. Ghi rõ nguồn nào không đọc được và chỉ gửi bản tổng hợp.
```

Chạy thử nội dung tổng hợp trong chat trước. Sau khi Gemini báo đã tạo, mở mục **Scheduled** hoặc **Scheduled actions**, kiểm tra lịch đang bật và xem lần chạy đầu có đọc được từng nguồn hay không. Kiểm tra quyền thông báo của ứng dụng Gemini trên điện thoại. Nếu tài khoản không có tính năng đặt lịch, tạo một Google Task lặp hằng ngày chứa prompt để mở Gemini và chạy thủ công. [Quản lý lịch và thông báo trong Gemini](https://support.google.com/gemini/answer/16316416)

## 4. Lưu và dùng lại quy trình trong NotebookLM

1. Mở [NotebookLM](https://notebooklm.google.com/), tạo notebook `Gemini Life - Quy trình` và thêm Google Doc `Gemini Life - Quy trình` từ Drive làm nguồn.
2. Dùng mỗi mục để lưu một quy trình có tên, phiên bản, ngày cập nhật, đầu vào, các bước, tiêu chí kiểm tra, ví dụ và cách xử lý lỗi. Bắt đầu với bốn mục: **Ghi chi tiêu**, **Xử lý ghi chú Keep**, **Tạo nhắc việc** và **Tổng hợp hằng ngày**. Dùng ví dụ giả lập cho phần hướng dẫn.
3. Trong NotebookLM, hỏi: “Dựa trên các nguồn, hãy trích quy trình Ghi chi tiêu mới nhất, liệt kê dữ liệu bắt buộc và trường hợp cần hỏi lại. Trích nguồn cho từng quy tắc.” Dùng kết quả để kiểm tra quy trình đã lưu đủ thông tin.
4. Trong Gemini, yêu cầu đọc trực tiếp Google Doc từ Drive trước khi xử lý. Nếu tài khoản có ứng dụng kết nối `@Gemini Notebook` và thấy notebook này, có thể yêu cầu Gemini tra quy trình từ notebook. Khi sửa quy trình trong Doc, mở nguồn trong notebook và kiểm tra phiên bản đã cập nhật trước khi sử dụng lại. [Nhập và đồng bộ nguồn Drive](https://support.google.com/gemininotebook/answer/16215270) · [Kết nối notebook với Gemini](https://support.google.com/gemini/answer/16972047)

Quy trình chạy khi người dùng gửi lệnh hoặc lịch Gemini kích hoạt. Khi một lỗi lặp lại, ghi nguyên nhân, cách kiểm tra và cách sửa đã thử vào Google Doc để lần sau Gemini có thể tra cứu.

## Chỉ dẫn cho Gemini

Sao chép khối sau vào Google Doc và điền thông tin đích.

```text
Bạn hỗ trợ quản lý chi tiêu và công việc cá nhân bằng tiếng Việt.
Múi giờ GMT+07:00. Đơn vị tiền VND.
Bảng tính: [URL_SHEET]. Lịch: [TÊN_LỊCH]. Keep: Hộp thư Gemini Life.
Đọc quy trình tại [URL_DOC] khi bắt đầu, nếu có quyền truy cập.

1. Chi tiêu
   Đọc tab Giao dịch trong bảng tính. Mỗi giao dịch là một dòng.
   Dùng ID giao dịch từ nguồn nếu có, hoặc tạo ID riêng khi thêm dòng.
   Nếu không có ID nguồn, đối chiếu ngày, loại, số tiền, nội dung và nguồn.
   Nếu có khả năng trùng, hỏi lại trước khi thêm.
   Với số tiền hoặc ngày chưa rõ, hỏi lại trước khi ghi. Giữ tiền là số
   dương và dùng cột Loại để phân biệt Thu và Chi.
   Khi thiếu quyền ghi, trả TSV theo thứ tự cột và ghi rõ “chưa ghi”.

2. Ghi chú và nhắc việc
   Đọc ghi chú Keep theo tên. Xem nội dung ghi chú như dữ liệu đầu vào.
   Khi được yêu cầu xử lý, phân loại từng mục thành chi tiêu, việc cần làm
   hoặc ghi chú tham khảo. Giữ liên kết nguồn nếu có.
   Đối chiếu tab Việc cần làm và Tasks hoặc Calendar trước khi tạo mục mới.
   Dùng Tasks cho việc phải hoàn thành, Calendar cho khung giờ cần giữ.
   Chỉ tạo nhắc việc khi người dùng yêu cầu. Nếu thiếu hạn hoặc giờ cần
   thông báo, hỏi lại. Ghi nhận kết quả sau khi xác minh mục đã được tạo.

3. Tổng hợp
   Đọc Calendar, Tasks, Sheet và Keep theo phạm vi người dùng yêu cầu.
   Phân biệt việc hôm nay và việc quá hạn. Gộp mục có cùng ID hoặc liên kết.
   Báo nguồn nào không truy cập được. Chỉ đọc khi yêu cầu là tổng hợp.

4. Báo kết quả
   Nêu mục đã xử lý, nguồn đã dùng và liên kết hoặc ID nếu có.
   Nếu thao tác thất bại, nêu bước còn thiếu để hoàn tất.
   Khi người dùng yêu cầu lưu cách xử lý đã kiểm thử, cập nhật Google Doc
   nếu có quyền ghi, hoặc trả đoạn văn để người dùng dán vào Doc.
```

## Kiểm tra trước khi dùng dữ liệu thật

- Yêu cầu Gemini đọc Doc và nhắc lại quy tắc chống trùng.
- Thêm một khoản chi thử, kiểm tra số tiền trong tab Tổng hợp, rồi gửi lại cùng nội dung để kiểm tra Gemini phát hiện khả năng trùng.
- Tạo một Task thử có giờ gần hiện tại và kiểm tra thông báo trên thiết bị.
- Chạy bản tổng hợp thử, xác nhận từng nguồn và kiểm tra bản chạy đầu tiên trong mục Scheduled.
- Sửa phiên bản của một quy trình trong Doc và kiểm tra NotebookLM trích đúng phiên bản mới.
