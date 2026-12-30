<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Hermes Inbox Organizer: Phân loại Gmail mới vào tám nhãn và để Hermes soạn nháp thư cần trả lời"></p>

# Hermes Inbox Organizer

[English](README.md) · **Tiếng Việt**

Plugin cho [Hermes Agent](https://github.com/NousResearch/hermes-agent), theo dõi một hoặc nhiều tài khoản Gmail. Mỗi thư mới được phân loại và gắn nhãn đánh số; thư cần trả lời có thêm **bản nháp** do Hermes soạn. Plugin không bao giờ tự gửi thư. Bạn cần bản Hermes tự triển khai và một Google Cloud project.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hermes-inbox-organizer-vi.pptx), [PDF](docs/presentation/hermes-inbox-organizer-vi.pdf)

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Báo thư mới → Kéo về → Phân loại → Gắn nhãn → Soạn nháp"></p>

## Các nhãn

| Nhãn | Ở lại hộp thư đến |
|---|---|
| `1: To Respond` | Có, và Hermes chuẩn bị bản nháp |
| `2: FYI` | Có |
| `3: Comment`, `4: Notification`, `5: Meeting Update`, `8: Marketing` | Không, được lưu trữ |
| `6: Awaiting Reply` | Không, bạn đã gửi và đang chờ trả lời |
| `7: Actioned` | Không, bạn đã trả lời |

Đặt `INBOX_LABELS_ENABLED=0` để tắt việc gắn nhãn và lưu trữ. Phân loại và soạn nháp vẫn chạy.

## Kiến trúc

- **Nạp**: `register(ctx)` đăng ký các agent tool + hook nudge `pre_llm_call` và khởi
  động daemon. Hook `gateway:startup` khởi động daemon ngay khi boot (không phải chờ
  lượt chat đầu tiên).
- **Đồng bộ**: Gmail `watch()` → Pub/Sub **streaming pull** (kết nối đi ra - không
  webhook/tunnel) → drain lịch sử từ con trỏ đã lưu → phân loại + gắn nhãn → đánh
  thức Hermes soạn thảo. Một **polling reconciler** drain lại theo chu kỳ đề phòng
  push bị bỏ lỡ.
- **Trạng thái**: SQLite (`state.db`) trong volume dữ liệu của Hermes - con trỏ lịch
  sử, chống trùng lặp bản nháp, thư đã phân loại, trạng thái chủ đề, kết quả bản nháp
  + bài học đã học (schema v3, tự migrate khi triển khai). Token OAuth được mã hoá
  AES-256-GCM khi lưu trữ.
- **Chi phí**: pre-classifier cục bộ giá rẻ xử lý phần lớn thư; LLM dự phòng (một
  model OpenRouter nhỏ) chỉ chạy khi cần, nên chi phí mỗi thư chỉ là vài phần xu.

**Bố cục thư mục**:

- **`hermes_inbox_organizer/`**: package plugin (module), gồm `dashboard/` web-UI
  kèm theo; cùng `tests/`, `deploy/` (hook boot `gateway:startup`) và `pyproject.toml`
  ở gốc repo.
- **`oauth-callback/`**: trang tĩnh OAuth callback (Cloudflare Pages) dùng cho
  onboarding qua chat.
- **`docs/`**: ghi chú về cài đặt, Google Cloud, OAuth, đồng bộ, bảo mật và dashboard.

## Tính năng

- **Gmail đa tài khoản**: kết nối/ngắt bằng cách **chat với Hermes**, hoặc từ **tab
  web dashboard** - [docs/dashboard.md](docs/dashboard.md)
- **Phân loại lai**: luật header/sender deterministic + LLM dự phòng
- **Bản nháp trả lời do Hermes soạn** cho `1: To Respond`
- **Xử lý thư đã gửi** (`Actioned` / `Awaiting Reply`)
- **Vòng học tăng cường bản nháp**: học từ chênh lệch draft→sent: chắt lọc ghi chú
  giọng văn theo người gửi + bài học toàn cục nên/không nên + ví dụ trả lời mẫu vào
  một lớp riêng có thể kiểm toán, cung cấp cho brief soạn thảo sau này
  (in-context learning-from-edits; không fine-tune model)
- **Công cụ rollup thư chưa đọc** theo yêu cầu ("điều gì cần tôi across các hộp thư?")
- **Agent tools**: `inbox_create_draft`, `inbox_list_accounts`, `inbox_list_emails`,
  `inbox_get_email`, `inbox_get_thread`, `inbox_unread_rollup`,
  `inbox_connect_account` / `inbox_complete_connection` / `inbox_disconnect_account`,
  `inbox_draft_feedback_status`, `inbox_forget_lesson`, `inbox_clear_learned_notes`

## Cài đặt

Bạn cần một **triển khai Hermes bạn tự kiểm soát** và một **Google Cloud project**
(thiết lập một lần trong trình duyệt). Xem [Cấu hình](#cấu-hình) cho phần config +
secrets, và [Sử dụng](#sử-dụng) để kết nối hộp thư.

```sh
# 1) Cài đặt (pip — plugin này cần các phụ thuộc Gmail/Pub/Sub)
pip install "hermes-inbox-organizer[live]"
hermes plugins enable inbox_organizer

# 2) Thiết lập Google Cloud một lần (OAuth client + Pub/Sub)
#    → docs/google-bootstrap.md  (~10 phút, trong trình duyệt)

# 3) Cấu hình — wizard ghi các file config + khoá
#    (tự sinh khoá mã hoá; không bao giờ in ra secrets)
hermes-inbox-organizer setup
hermes-inbox-organizer status      # những gì đã cấu hình + khả năng

# 4) Khởi động lại Hermes, rồi trong chat: "connect a Gmail account"
```

Đã chạy sẵn một agent Hermes? Đưa cho nó
[`HERMES_SELF_INSTALL.md`](HERMES_SELF_INSTALL.md) và nó sẽ tự làm tất cả những việc
trên. Chi tiết đầy đủ và cách cấu hình thủ công nằm dưới đây.

Đây là **plugin Hermes kiểu pip / entry-point** - nó ship entry point
`hermes_agent.plugins` và agent Hermes nạp nó trong tiến trình. Nó **không** được cài
bằng `hermes plugins install <repo>`: lệnh đó git-clone một plugin kiểu *thư mục* và
không cài dependency Python, mà plugin này cần (Gmail, Pub/Sub, OpenRouter). Hãy dùng
`pip`. Mô hình discovery/enable xem
[tài liệu plugin của Hermes](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins).

### 1. Google Cloud

Plugin theo dõi Gmail qua Pub/Sub bằng **streaming pull đi ra** (không webhook, không
endpoint công khai), nên cần một Google Cloud project có Gmail + Pub/Sub APIs, một
OAuth client, và một topic + pull subscription.

1. **Project**: [console.cloud.google.com](https://console.cloud.google.com/) →
   project selector → **New Project** (ví dụ `hermes-inbox`).
2. **Bật APIs**: APIs & Services → Library → bật **Gmail API**
   (`gmail.googleapis.com`) và **Cloud Pub/Sub API** (`pubsub.googleapis.com`).
3. **OAuth consent screen**: APIs & Services → OAuth consent screen →
   **External**. Thêm scopes `gmail.modify`, `gmail.send`, `userinfo.email`,
   `userinfo.profile`; thêm Gmail của bạn làm **Test User**; rồi **Publish App**
   (Production audience) để tránh refresh-token hết hạn sau 7 ngày
   ([docs/oauth-modes.md](docs/oauth-modes.md)).
4. **OAuth client**: Credentials → Create Credentials → OAuth client ID →
   **Web application**. Với **Authorized redirect URI**, dùng một trang tĩnh chỉ
   hiện mã để bạn dán lại - tự host thư mục
   `oauth-callback/`. Trang này không giữ bí mật, và OAuth client phải là **của bạn**. Lưu lại client id/secret cho bước 3.
5. **Pub/Sub**: Pub/Sub → Topics → **Create Topic** (ví dụ `gmail-notifications`);
   trên topic đó, **Create Subscription** với loại giao hàng **Pull** (ví dụ
   `gmail-inbox-organizer-pull`).
6. **Cho phép Gmail publish**: trên topic → Permissions → **Add Principal**
   `gmail-api-push@system.gserviceaccount.com`, role **Pub/Sub Publisher**.
7. **Subscriber key**: IAM & Admin → Service Accounts → tạo một tài khoản (ví dụ
   `hermes-inbox-pubsub`), cấp **`roles/pubsub.subscriber`** *trên subscription*
   (không cấp toàn project), và tải về một JSON key.

(Hình ảnh và chi tiết: [docs/google-bootstrap.md](docs/google-bootstrap.md).)

### 2. Cài plugin

Cài vào **cùng môi trường Python** với CLI `hermes` của bạn:

```sh
pip install "hermes-inbox-organizer[live]"
# hoặc từ nguồn: pip install "hermes-inbox-organizer[live] @ git+https://github.com/hitechcloudvn/hermes-inbox-organizer"
```

`[live]` kéo theo các phụ thuộc Gmail/Pub/Sub/OpenRouter. Hermes tự tìm plugin qua
entry point; **bật** plugin lên (plugin pip là opt-in):

```sh
hermes plugins enable inbox_organizer    # hoặc thêm `inbox_organizer` vào plugins.enabled trong ~/.hermes/config.yaml
```

### Cập nhật

```sh
pip install --upgrade "hermes-inbox-organizer[live]"
```

Rồi khởi động lại Hermes (hoặc `/reset` trong phiên CLI) để các tool + schema mới
được nạp lại. Schema SQLite tự migrate khi nạp, nên con trỏ, token và trạng thái soạn
thảo đã học được giữ nguyên; chạy `hermes-inbox-organizer status` để xác nhận.

## Cấu hình

Plugin đọc secrets dạng **file** từ một thư mục config (`INBOX_CONFIG_DIR`, mặc định
`/opt/data/config`) và ghi SQLite DB + token đã mã hoá vào thư mục dữ liệu
(`INBOX_DATA_DIR`, mặc định `/opt/data/inbox-organizer`). Đặt cả hai biến môi trường
này vào đường dẫn thực nếu mặc định không phù hợp với máy của bạn.

**Dễ nhất - wizard cài đặt.** Wizard hỏi các giá trị từ bước 1, sinh khoá mã hoá và
ghi mọi thứ vào `INBOX_CONFIG_DIR` (mode `0600`):

```sh
hermes-inbox-organizer setup     # hoặc: python -m hermes_inbox_organizer setup
hermes-inbox-organizer status    # kiểm tra những gì đã cấu hình + khả năng
```

Wizard ghi các giá trị chỉ dùng qua env (API key + endpoint của classifier, tuỳ chọn
`HERMES_API_URL`) vào `INBOX_CONFIG_DIR/inbox.env` để bạn đưa vào môi trường Hermes
(ví dụ `env_file:` của compose).

**Hoặc cấu hình thủ công** - cài các file này vào `INBOX_CONFIG_DIR`:

| File | Nội dung |
|---|---|
| `inbox-oauth-client.json` | `{ "client_id", "client_secret", "redirect_uri", "owner_matrix_ids": ["@you:your-homeserver"] }` (từ bước 1.4) |
| `inbox-pubsub.json` | `{ "project", "topic": "projects/<id>/topics/<topic>", "subscription" }` (từ bước 1.5) |
| `inbox-pubsub-sa.json` | service-account key `pubsub.subscriber` (bước 1.7) |
| `inbox-encryption-key` | 32 hex bytes - `openssl rand -hex 32` (AES-GCM cho token khi lưu trữ) |

`owner_matrix_ids` là **danh sách cho phép chủ sở hữu** cho các tool kết nối/ngắt -
là gateway sender id, **không** chỉ dành riêng cho Matrix dù tên là vậy (dùng bất kỳ
`source.user_id` nào kênh của bạn báo về). Bạn cũng có thể đặt qua
`INBOX_OWNER_MATRIX_IDS` (phân tách bằng dấu phẩy), biến này được ưu tiên. Cổng này
fail-closed: khi không đặt gì, kể cả chủ sở hữu cũng không thể kết nối hộp thư. Các
module chủ động (2FA, shipping) gửi về kênh `/sethome` home channel trên nền tảng
bạn đang dùng.

Và trong môi trường Hermes:

- **Classifier LLM**: classifier nói giao thức OpenAI API, nên chạy được với
  **bất kỳ endpoint tương thích nào**. Mặc định dùng OpenRouter qua
  `OPENROUTER_API_KEY` ([openrouter.ai/keys](https://openrouter.ai/keys); hầu hết
  thiết lập Hermes đã có sẵn). Với endpoint khác - server vLLM/Ollama/LM Studio cục
  bộ, hoặc gateway khác - đặt `INBOX_CLASSIFIER_API_KEY` và
  `INBOX_CLASSIFIER_BASE_URL`, và tuỳ chọn `INBOX_CLASSIFIER_MODEL`
  (mặc định `google/gemini-2.5-flash-lite`). `INBOX_CLASSIFIER_API_KEY` được ưu tiên
  hơn `OPENROUTER_API_KEY`.
- `HERMES_API_URL` *(tuỳ chọn)* - endpoint OpenAI-compatible của Hermes, chỉ cần cho
  bản nháp trả lời; phân loại + gắn nhãn chạy được không cần nó.

Khởi động lại Hermes. Để daemon khởi động ngay khi boot (thay vì chờ lượt agent đầu
tiên), copy hook `gateway:startup` từ
[`deploy/hooks/inbox-organizer-boot/`](deploy/hooks/inbox-organizer-boot) vào
`~/.hermes/hooks/inbox-organizer-boot/`.

## Sử dụng

### Kết nối tài khoản Gmail

Hai cách - cùng một luồng OAuth copy-paste:

- **Chat với Hermes**: *"Connect a Gmail account."* Agent trả về link consent của
  Google; bạn duyệt nó, dán mã từ trang callback trở lại, và tài khoản được thêm
  nóng (có cổng theo chủ sở hữu). Lặp lại cho các hộp thư khác.
- **Tab dashboard**: mở dashboard web của Hermes và dùng tab **Inbox Organizer**
  để kết nối/gỡ tài khoản bằng nút bấm thay cho tool. Nếu tab chưa có, chạy
  `hermes inbox-organizer install-dashboard` một lần và khởi động lại
  `hermes dashboard`. Xem [docs/dashboard.md](docs/dashboard.md).

### Kiểm tra

```sh
hermes-inbox-organizer status                # config + khả năng trong một cái nhìn
hermes plugins list                          # inbox_organizer → enabled
HERMES_PLUGINS_DEBUG=1 hermes plugins list   # discovery chi tiết nếu plugin không hiện
```

Trong phiên đang chạy, `/plugins` liệt kê plugin đã được nạp. Nhờ agent chạy
`inbox_list_accounts`, rồi gửi cho chính bạn một thư thử, thư sẽ nhận nhãn đánh số
trong vài giây (push) hoặc vài phút (polling reconciler).

> **Triển khai vào image container dựng sẵn** (daemon chạy ngay khi boot, secrets
> trong mount chỉ-đọc)? Đó là cách stack của repo này chạy - xem
> [docs/setup.md](docs/setup.md) để biết Dockerfile + entrypoint.

## Kiểm thử

```sh
uv venv && uv pip install -e ".[dev]"
.venv/bin/python -m pytest -q     # test chạy hoàn toàn offline (mạng, Google và agent đều được thay bằng bản giả)
ruff check .                      # lint
mypy                              # type-check
```

Plugin này tuân theo [Hermes Plugin Standard](HERMES_PLUGIN_STANDARD.md) chung
(các quy ước packaging, tooling, CI, release và bảo mật dùng chung cho các plugin
Hermes của chúng tôi). Xem [CONTRIBUTING.md](CONTRIBUTING.md) trước khi mở PR.

## Giấy phép

MIT, xem [LICENSE](LICENSE).

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/hermes-inbox-organizer/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-inbox-organizer/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-inbox-organizer/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-inbox-organizer/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-inbox-organizer>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-inbox-organizer>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
