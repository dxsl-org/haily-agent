<p align="center">
  <img src="https://haily.dxsl.org/favicon.png" alt="Haily" width="96">
</p>

<h1 align="center">Haily</h1>

<p align="center">
  Trợ lý AI riêng, chạy ngay trên máy tính của bạn.<br>
  <em>Your own AI assistant, living on your computer.</em>
</p>

<p align="center">
  <a href="https://api.dxsl.org/haily/latest/windows-x86_64">Tải cho Windows</a> ·
  <a href="https://api.dxsl.org/haily/latest/linux-x86_64-deb">Linux .deb</a> ·
  <a href="https://api.dxsl.org/haily/latest/linux-x86_64-rpm">Linux .rpm</a> ·
  <a href="https://haily.dxsl.org">haily.dxsl.org</a>
</p>

---

Repo này chỉ chứa **bộ cài** Haily (mục [Releases](https://github.com/dxsl-org/haily-agent/releases)).
Mã nguồn của Haily không công khai. Haily miễn phí cho cá nhân, theo [giấy phép](LICENSE).

[English below](#english)

## Haily làm được gì

**Riêng tư, dữ liệu ở trên máy bạn**
- Hội thoại, trí nhớ, tài liệu và lịch sử lưu trong thư mục dữ liệu trên máy của bạn, không trên máy chủ của chúng tôi.
- Dùng mô hình chạy trên máy (Ollama, LM Studio, llama-server) thì không có gì phải rời khỏi máy.
- Haily không gửi số đếm sử dụng hay mã định danh máy về cho chúng tôi; kiểm tra bản mới chỉ là đọc một bản kê cập nhật đã ký.

**Hỏi trước khi làm, hoàn tác được**
- Trước khi gửi, đăng, xoá hay chạy lệnh, Haily hỏi bạn; bạn chọn mức tự động: hỏi mọi việc, tự sửa tệp, hoặc tự làm hết.
- Mọi thao tác được ghi lại. Thay đổi trên tệp có điểm khôi phục, quay về được một lượt hoặc cả cuộc trò chuyện.

**Trí nhớ và tri thức của riêng bạn**
- Nhớ điều quan trọng với bạn qua các cuộc trò chuyện; bạn xem, sửa hoặc xoá được mọi thứ nó đã nhớ.
- Thư viện: thả tài liệu (PDF, Office, ảnh, ghi chú) vào và hỏi xuyên suốt, câu trả lời dẫn về đúng trang nguồn.
- Từ điển khái niệm và lĩnh vực tri thức: dạy Haily nghĩa bạn dùng cho một từ, gắn lĩnh vực cho từng thư mục.
- Kỹ năng: Haily tự rút kỹ năng từ những việc đã làm tốt; bạn nhập, sửa hoặc tắt kỹ năng trong cửa sổ "Tri thức".

**Làm việc thay bạn**
- Lịch trình: bản tin buổi sáng, báo cáo định kỳ, theo dõi thư mục hay trang web, nối tiếp "A xong → B".
- Làm việc trên web: tra cứu, so sánh, điền biểu mẫu; xem trực tiếp và giành lại quyền điều khiển bất cứ lúc nào.
- Lập trình: đọc, sửa và chạy mã trong thư mục dự án, dùng git và GitHub, làm trong không gian làm việc riêng rồi mới áp dụng.
- Cuộc trò chuyện con và nhóm (`/teamwork`): giao một phần việc cho cuộc trò chuyện khác mà bạn nhìn thấy, nhắn thêm hoặc dừng được.
- Kết nối MCP, SSH, hook và connector HTTP; đọc notebook, SQLite, PDF và ảnh.

**Luôn sẵn sàng**
- Chạy nền: nhắc việc và lịch trình vẫn chạy khi đã đóng cửa sổ.
- Trò chuyện từ ứng dụng máy tính, từ `haily-cli` trong terminal, từ Telegram trên điện thoại, hoặc từ trình soạn thảo qua ACP.
- Haily Robot: ứng dụng nói chuyện bằng giọng; nhận và đọc giọng nói ngay trên máy.

**Chọn bộ não**
- Mô hình trên máy, có hoặc không có card đồ hoạ.
- Tài khoản bạn đã có: gói Claude (Pro/Max), ChatGPT (Plus/Pro), GitHub Copilot, Kimi Code, Antigravity, hoặc khoá API của Anthropic, OpenAI, Gemini, OpenRouter, DeepSeek, Groq, Neuralwatt và mọi máy chủ tương thích OpenAI.
- Bảng "Mô hình theo vai trò": chọn mô hình cho trò chuyện, lập trình, suy nghĩ sâu, đọc ảnh, việc nền. Bạn trả thẳng cho nhà cung cấp phần mình dùng; tab "Chi phí" ước tính giúp bạn.

## Cài đặt

| Hệ điều hành | Bộ cài |
|---|---|
| Windows 10/11 (x64) | [`Haily_<version>_x64-setup.exe`](https://api.dxsl.org/haily/latest/windows-x86_64) |
| Ubuntu 24.04+, Debian 13+ | [`Haily_<version>_amd64.deb`](https://api.dxsl.org/haily/latest/linux-x86_64-deb): `sudo apt install ./Haily_*_amd64.deb` |
| Fedora 40+ | [`Haily-<version>-1.x86_64.rpm`](https://api.dxsl.org/haily/latest/linux-x86_64-rpm): `sudo dnf install ./Haily-*.rpm` |

- Mở Haily, làm theo hướng dẫn lần đầu: chọn mô hình, thư mục, kênh liên lạc. Hướng dẫn chi tiết: [haily.dxsl.org/vi/guide](https://haily.dxsl.org/vi/guide/).
- **Cập nhật:** Haily tự kiểm tra bản mới; mở **Giới thiệu → Cập nhật** để cài (Windows). Trên Windows có thể bật "Tự cài khi máy rảnh" trong Cài đặt › Chung.
- **Xác minh:** mọi bộ cài có trong bản kê đã ký Ed25519 [`manifest.json`](https://api.dxsl.org/haily/stable/manifest.json) kèm SHA-256; Haily kiểm tra chữ ký và mã băm trước khi cài.

## Giấy phép

Haily là phần mềm **mã nguồn đóng**, © DXSL. Bạn được dùng **miễn phí cho mục đích cá nhân**
(kể cả công việc hằng ngày của chính bạn) trên máy bạn sở hữu hoặc quản lý.
Không được bán, cho thuê, phân phối lại, cung cấp như dịch vụ, dịch ngược hay sửa đổi Haily.
Dùng cho nhóm, công ty hay tổ chức: liên hệ trước qua haily@dxsl.org.
Phần mềm được cung cấp "nguyên trạng", không bảo hành.

Haily dùng nhiều thành phần mã nguồn mở, mỗi thành phần theo giấy phép riêng: danh sách và toàn văn giấy phép ở [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), cũng được cài kèm Haily.

Toàn văn: [LICENSE](LICENSE). Điều khoản sử dụng: [haily.dxsl.org/vi/terms](https://haily.dxsl.org/vi/terms/) · Quyền riêng tư: [haily.dxsl.org/vi/privacy](https://haily.dxsl.org/vi/privacy/).

## Liên hệ

- Góp ý, báo lỗi: [Issues](https://github.com/dxsl-org/haily-agent/issues) hoặc haily@dxsl.org.
- Haily Pro (sắp có): cài đặt tận nơi, hỗ trợ ưu tiên, đào tạo cho nhóm. [haily.dxsl.org/vi/pro](https://haily.dxsl.org/vi/pro/).

---

<a id="english"></a>

## English

This repository hosts the **installers** of Haily only ([Releases](https://github.com/dxsl-org/haily-agent/releases)).
Haily's source code is not public. Haily is free for personal use under its [license](LICENSE).

### What Haily does

- **Private:** conversations, memories, documents and history stay in Haily's data folder on your computer. With a local model nothing has to leave it. Haily sends us no usage counts or machine identifiers; an update check only reads a signed manifest.
- **Asks before it acts:** sending, posting, deleting and running commands need your approval, at the level of automation you choose. Every action is recorded; file changes have restore points.
- **Your memory and knowledge:** it remembers what matters across conversations (you can see, edit or erase all of it), answers across your Library of documents with links to the source page, and learns reusable skills from work that went well.
- **Gets things done:** scheduled tasks and morning briefs, web work you can watch and take over, coding in your project folders with git and GitHub, child conversations and teams (`/teamwork`), MCP, SSH, hooks and HTTP connectors.
- **Always there:** runs in the background; talk to it from the desktop app, `haily-cli`, Telegram, an editor over ACP, or by voice in Haily Robot (speech stays on your machine).
- **Choose the brain:** local models, or the accounts you already have (Claude Pro/Max, ChatGPT Plus/Pro, GitHub Copilot, Kimi Code, Antigravity) and API keys (Anthropic, OpenAI, Gemini, OpenRouter, DeepSeek, Groq, Neuralwatt, any OpenAI-compatible server). You pay your provider directly for what you use.

### Install

Windows 10/11 x64: [setup.exe](https://api.dxsl.org/haily/latest/windows-x86_64) ·
Ubuntu 24.04+ / Debian 13+: [.deb](https://api.dxsl.org/haily/latest/linux-x86_64-deb) ·
Fedora 40+: [.rpm](https://api.dxsl.org/haily/latest/linux-x86_64-rpm).
Every installer is listed with its SHA-256 in the Ed25519-signed [manifest](https://api.dxsl.org/haily/stable/manifest.json); Haily verifies both before it installs an update.
Guide: [haily.dxsl.org/en/guide](https://haily.dxsl.org/en/guide/).

### License

Haily is **closed-source** software, © DXSL. You may use it **free of charge for personal use**
(including your own day-to-day work) on computers you own or control. You may not sell, rent,
redistribute, offer as a service, reverse-engineer or modify it. For use across a team, company
or organisation, contact haily@dxsl.org first. Provided "as is", without warranty.

Haily includes open-source components, each under its own license: see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), also installed with Haily.

Full text: [LICENSE](LICENSE). Terms of use: [haily.dxsl.org/en/terms](https://haily.dxsl.org/en/terms/) · Privacy: [haily.dxsl.org/en/privacy](https://haily.dxsl.org/en/privacy/).

### Contact

[Issues](https://github.com/dxsl-org/haily-agent/issues) or haily@dxsl.org.
