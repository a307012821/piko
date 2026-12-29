<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Tiếng Việt</strong>
</p>

[![Truy cập trang chủ Piko API](../piko.svg)](https://pikoapi.com/?lang=vi)

<h1 align="center">Piko API</h1>

<p align="center">
  <strong>Tích hợp các mô hình văn bản, hình ảnh và video vào ứng dụng qua cùng một địa chỉ API.</strong><br>
  Bạn cũng có thể kết nối Piko với Codex CLI, Claude Code hoặc OpenCode để tiếp tục lập trình bằng công cụ quen thuộc.
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=vi">Trang chủ Piko ↗</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=vi">Mô hình và bảng giá</a> ·
  <a href="https://pikoapi.com/about">Tài liệu tiếng Trung</a> ·
  <a href="https://pikoapi.com/dashboard">Bảng điều khiển</a>
</p>

Trong [kho mô hình của Piko](https://pikoapi.com/pricing?lang=vi), bạn có thể lọc mô hình theo tác vụ và điểm cuối API, so sánh giá rồi sao chép yêu cầu mẫu. Bạn có thể tạo khóa API riêng cho từng môi trường phát triển, kiểm thử và vận hành thực tế, đặt hạn mức và ngày hết hạn cho từng khóa rồi kiểm tra từng yêu cầu trên [bảng điều khiển](https://pikoapi.com/dashboard).

## Dùng Piko để làm trang ra mắt sản phẩm

Một quán cà phê sắp ra mắt món cold brew vị cam. Chủ quán gửi cho bạn một tấm ảnh và vài điểm nổi bật của thức uống. Trang giới thiệu cần một tiêu đề, một ảnh bìa và một video dài 5 giây. Với Piko, bạn có thể tạo riêng từng phần khi cần.

| Công việc | Gợi ý câu lệnh | Mô hình tham khảo và hướng dẫn |
| --- | --- | --- |
| **Viết tiêu đề đầu trang** | “Cà phê ủ lạnh cùng vỏ cam, không thêm đường. Viết ba tiêu đề, mỗi tiêu đề tối đa tám từ, làm nổi bật một nét hương vị khác nhau.” | `gpt-6.2-sol-02`<br>[Hội thoại văn bản →](https://pikoapi.com/about#chat) |
| **Biến ảnh sản phẩm thành ảnh bìa** | “Giữ nguyên chiếc ly và nhãn. Đặt ly bên phải trên mặt bàn gỗ dưới ánh nắng sớm. Chừa khoảng trống bên trái để đặt tiêu đề.” | `gpt-image-2.6-sunburst-02`<br>[Tạo và chỉnh sửa ảnh →](https://pikoapi.com/about#images) |
| **Tạo video 5 giây** | “Máy quay từ từ di chuyển lên dọc thân ly. Từng giọt nước trượt xuống, vỏ cam xoay nhẹ giữa những viên đá. Dừng hình ở miệng ly.” | `bd-seedance2.5`<br>[Tạo và tải video →](https://pikoapi.com/about#videos) |

Nếu chỉ cần đổi tiêu đề, bạn chỉ việc gọi lại mô hình văn bản. Video thường mất nhiều thời gian hơn, nên bạn có thể đăng nội dung và ảnh trước rồi bổ sung video khi tác vụ hoàn tất.

**[So sánh các mô hình và mức giá →](https://pikoapi.com/pricing?lang=vi)** · [Xem các mô hình phổ biến](https://pikoapi.com/rankings)

## Nhờ trợ lý lập trình tích hợp tính năng tạo ảnh và video

Bạn đang dùng AI để viết mã? Hãy giữ mô hình hội thoại hiện tại và dùng Piko để tạo ảnh hoặc video. Ví dụ, để tích hợp tính năng chỉnh sửa ảnh, hãy tìm `gpt-image` trong [kho mô hình](https://pikoapi.com/pricing?lang=vi), rồi chọn **Chi tiết → API → Sao chép cho AI**. Nội dung sao chép gồm cách gọi API, các tham số và ví dụ cho mô hình đó.

[![Tìm mô hình tạo ảnh, mở phần chi tiết, chọn API và sao chép hướng dẫn cho trợ lý AI](./model-guide.vi.gif)](https://pikoapi.com/pricing?lang=vi)

Dán hướng dẫn vào cuộc trò chuyện với trợ lý lập trình rồi mô tả công việc cụ thể. Bạn có thể thử ngay yêu cầu sau.

> Thêm nút “Tạo ảnh bìa” vào trang ra mắt sản phẩm. Khi người dùng tải ảnh sản phẩm lên, hãy gọi API chỉnh sửa ảnh từ máy chủ. Giữ nguyên ly và nhãn, chừa chỗ bên trái để đặt tiêu đề. Chỉ tạo một ảnh xem trước. Trước khi gửi yêu cầu, hãy cho tôi biết cần những tham số nào, chi phí dự kiến và những tệp bạn sẽ sửa. Chờ tôi xác nhận rồi mới gọi API.

[Hướng dẫn tích hợp cho tác nhân AI](https://pikoapi.com/about#agent-tasks) · [Cách tính phí theo tác vụ](https://pikoapi.com/about#billing)

## Dùng Piko trong công cụ lập trình

Để trợ lý lập trình cũng dùng mô hình do Piko cung cấp, hãy [tạo khóa API riêng](https://pikoapi.com/about#keys) rồi chọn địa chỉ và giao thức phù hợp với công cụ. **Chú ý phần `/v1` ở cuối địa chỉ** vì một số công cụ sẽ tự thêm phần này.

| Công cụ | Địa chỉ API | Giao thức | Hướng dẫn |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [Cấu hình Codex](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [Cấu hình Claude Code](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [Cấu hình OpenCode](https://pikoapi.com/about#opencode) |

### Chuyển nhà cung cấp bằng CC Switch

Ví dụ dưới đây dùng Codex CLI. Hãy ghi lại tên nhà cung cấp hiện tại để có thể chuyển về khi cần.

1. Mở CC Switch, chọn **Codex → Kết nối trực tiếp → Thêm nhà cung cấp → Tất cả → Cấu hình tùy chỉnh**.
2. Đặt tên là `Piko Codex`, nhập địa chỉ `https://pikoapi.com/v1` và tắt tùy chọn **URL đầy đủ**. Chỉ dán khóa gốc vào ô **API Key**.
3. Chọn **Responses (gốc)**. Trong danh sách mô hình mà khóa được phép truy cập, chọn một mô hình văn bản hỗ trợ Responses và giữ nguyên toàn bộ ID mô hình.
4. Lưu cấu hình, chuyển sang Piko và kiểm tra trạng thái **Đang sử dụng**. Mở cửa sổ dòng lệnh mới, bắt đầu phiên Codex mới và gửi “Chỉ trả lời OK, không gọi công cụ nào.”
5. Đối chiếu thời gian gửi yêu cầu và tên mô hình trong [phần tổng quan mức sử dụng](https://pikoapi.com/dashboard) để xác nhận yêu cầu đã đi qua Piko. Yêu cầu thử nghiệm có thể phát sinh phí.

[Xem cách thiết lập CC Switch và chuyển về nhà cung cấp cũ →](https://pikoapi.com/about#cc-switch)

## Gửi yêu cầu đầu tiên từ ứng dụng

Ví dụ này dùng Python và OpenAI SDK để viết tiêu đề cho món cold brew vị cam. Nếu ứng dụng đã dùng Chat Completions, hãy đối chiếu `base_url`, khóa API và ID mô hình trong cấu hình hiện tại với ví dụ dưới đây.

<details>
<summary><strong>Xem ví dụ Python để kiểm tra danh sách mô hình rồi quyết định có tạo nội dung hay không</strong></summary>

Tạo khóa trong phần [quản lý khóa API](https://pikoapi.com/keys), sau đó chạy `python -m pip install openai` để cài SDK. Chương trình đọc biến môi trường `PIKO_API_KEY` trên máy. Nếu chưa đặt biến này, chương trình sẽ yêu cầu bạn nhập khóa trong cửa sổ dòng lệnh và ẩn các ký tự khi bạn gõ. Đừng đưa khóa thật vào mã nguồn, mã chạy trên trình duyệt hay nội dung trò chuyện.

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("Khóa API Piko: "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# Kiểm tra quyền truy cập mô hình mà chưa tạo nội dung.
available = {item.id for item in client.models.list().data}
print("Các mô hình khả dụng", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("Hãy đặt model thành ID của một mô hình văn bản hỗ trợ Chat Completions mà khóa của bạn được phép dùng.")

if input("Tạo nội dung sẽ trừ vào hạn mức. Tiếp tục? [y/N] ").strip().lower() != "y":
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "Viết ba tiêu đề, mỗi tiêu đề tối đa tám từ, cho món cold brew vị cam. Cà phê được ủ lạnh cùng vỏ cam, không thêm đường.",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

Nếu chỉ muốn kiểm tra khóa, hãy nhấn Enter khi chương trình hỏi có tiếp tục hay không.

</details>

<details>
<summary><strong>Tra cứu nhanh đường dẫn API và dữ liệu trả về</strong></summary>

Tất cả đường dẫn bên dưới đều bắt đầu từ `https://pikoapi.com`. Nếu địa chỉ trong cấu hình đã có `/v1`, hãy bỏ phần này khi nối đường dẫn.

| Tác vụ | Phương thức và đường dẫn | Cách xử lý |
| --- | --- | --- |
| Liệt kê mô hình | `GET /v1/models` | Lấy ID đầy đủ của từng mô hình trong `data`. |
| Hội thoại văn bản | `POST /v1/chat/completions` | Nếu không dùng chế độ truyền theo luồng, đọc `choices[0].message.content`. |
| Responses | `POST /v1/responses` | Đọc nội dung tin nhắn trong `output`. |
| Messages | `POST /v1/messages` | Lấy các khối văn bản trong `content`. |
| Tạo ảnh | `POST /v1/images/generations` | Lưu ảnh theo định dạng mà mô hình hỗ trợ. |
| Chỉnh sửa ảnh | `POST /v1/images/edits` | Gửi ảnh tham chiếu cùng hướng dẫn chỉnh sửa. |
| Tạo video | `POST /v1/videos` | Lưu ID tác vụ mà API trả về. |
| Kiểm tra tiến độ | `GET /v1/videos/{id}` | Chờ trạng thái chuyển thành `completed`. |
| Tải video | `GET /v1/videos/{id}/content` | Lưu dữ liệu trả về thành tệp video. |

Mỗi mô hình hỗ trợ các giao thức và tham số khác nhau. Vào [kho mô hình](https://pikoapi.com/pricing?lang=vi), mở phần chi tiết của mô hình rồi chọn thẻ **API** để xem yêu cầu cụ thể.

</details>

Bạn không dùng Python? Tài liệu cũng có [lệnh tra cứu mô hình bằng PowerShell và Bash](https://pikoapi.com/about#models) cùng [ví dụ gọi API hội thoại](https://pikoapi.com/about#chat).

## Cách xem mức sử dụng và ước tính chi phí

- **Văn bản** thường có đơn giá riêng cho đầu vào và đầu ra. Khi so sánh chi phí tóm tắt tài liệu dài và viết tiêu đề ngắn, hãy xem cả hai mức giá.
- **Hình ảnh** được tính phí theo số ảnh tạo thành công. Khi điều chỉnh câu lệnh, hãy tạo một ảnh xem trước để kiểm tra bố cục rồi mới tạo hàng loạt.
- **Video** có thể tính phí theo từng video, từng giây hoặc số token. Khi so sánh chi phí tạo một video 5 giây, hãy chọn độ phân giải rồi kiểm tra xem thời lượng video tham chiếu có được tính vào tổng thời lượng tính phí hay không.

Danh sách mô hình, giá và quyền truy cập có thể thay đổi. Các ID và hình minh họa ở trên chỉ là ví dụ. Trước khi sử dụng, hãy kiểm tra giá hiện tại của nhóm trong [kho mô hình](https://pikoapi.com/pricing?lang=vi) và quyền truy cập của khóa API.

<details>
<summary><strong>Vì sao tôi thấy mô hình trong kho nhưng không gọi được bằng khóa của mình?</strong></summary>

Kho mô hình hiển thị các mô hình có trên nền tảng. Quyền truy cập của khóa còn phụ thuộc vào nhóm và giới hạn mô hình. Hãy [tra cứu danh sách mô hình khả dụng](https://pikoapi.com/about#models), sau đó kiểm tra chữ hoa, chữ thường, hậu tố phiên bản trong ID và giao thức gọi API.

</details>

<details>
<summary><strong>Yêu cầu đã thành công, sao tôi không thấy trong bảng điều khiển?</strong></summary>

Kiểm tra nhà cung cấp và địa chỉ API đang dùng. Nếu dùng CC Switch, hãy đóng phiên cũ, khởi động lại công cụ và kiểm tra xem biến môi trường trên máy có ghi đè cấu hình mới hay không. Sau đó, đối chiếu thời gian và mô hình trong [phần tổng quan mức sử dụng](https://pikoapi.com/dashboard).

</details>

<details>
<summary><strong>Video vẫn đang được xử lý. Tôi có cần gửi lại yêu cầu không?</strong></summary>

Nếu đã nhận được ID tác vụ, hãy giữ lại và kiểm tra trạng thái sau mỗi 5 đến 10 giây. Gửi lại yêu cầu có thể tạo thêm một tác vụ tính phí. Sau khi tác vụ hoàn tất, dùng chính khóa API ban đầu để [tải video](https://pikoapi.com/about#videos).

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=vi">Trang chủ Piko →</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=vi">Chọn mô hình</a> ·
  <a href="https://pikoapi.com/about#quickstart">Hướng dẫn nhanh</a> ·
  <a href="https://pikoapi.com/about#faq">Câu hỏi thường gặp</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Tiếng Việt</strong>
</p>
