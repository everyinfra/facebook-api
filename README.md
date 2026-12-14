# Facebook API

[English](#english) · [中文](#中文)

## English

This repo reads public Facebook data with Python or curl. You can read a public page's profile and posts, and read a single post and its comments. You need one EveryInfra API key. You do not need a Facebook account or cookie. The same API also works as an MCP tool in Claude and Cursor. Billing is per call: these 4 capabilities cost $0.56 to $2.78 per 1,000 calls. Failed calls and empty results are not charged. The EveryInfra Facebook API has 18 capabilities, all listed on the platform page: <https://everyinfra.com/en/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/facebook-api.git
cd facebook-api
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py page "https://www.facebook.com/NASA" --out page.json
python main.py posts "https://www.facebook.com/NASA" --out posts.csv
python main.py post "<post url>" --out post.json
python main.py comments "<post url>" --out comments.csv
```

- For `page` and `posts`, pass a public page link, for example https://www.facebook.com/<page name>.
- For `post` and `comments`, pass the `url` from a `posts` result.
- `page`, `posts` and `comments` are slow, so the API first answers HTTP 202 with a `poll_url`. `main.py` polls it until the result is ready. With curl, GET `https://api.everyinfra.com` + `poll_url` to read the result. Polling is not charged.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"facebook","action":"profile","params":{"url":"https://www.facebook.com/NASA"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `user_posts`, `post`, and `comments` are in [examples/curl.sh](examples/curl.sh).

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_mcp>

### Price

| `action` | Per 1,000 calls |
|---|---|
| `profile` | $0.56 |
| `user_posts` | $2.78 |
| `post` | $1.39 |
| `comments` | $2.78 |

- Billing is per call, about $0.00056 to $0.0028 each. Failed calls, empty results, parameter errors, and authentication failures are not charged.
- A new account gets a $1 trial allowance, valid for 24 hours. No credit card is needed. How to claim it: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_pricing>
- Prices for the other 14 Facebook capabilities are on the platform page: <https://everyinfra.com/en/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_pricing>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `bio` | Profile bio written by the account; may contain line breaks and emoji. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `email` | Contact email address, passed through as is. |
| `website` | External website entered by the account or business. |
| `avatar_url` | Avatar image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/facebook-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_fields_profile>

#### `user_posts` (user content)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_id` | Numeric user id of the comment or post author (stable identifier for cross-request deduplication). |
| `author_url` | Profile link of the comment or post author. |
| `author_avatar_url` | Link to the author's avatar image (signed and expiring on most platforms). |
| `media` | Images / videos of the post: type, url (image or video cover), width, height, link (the address opened on click). |
| `reactions` | Count per reaction type: like, love, care, haha, wow, sad, angry. |
| `link` | External link attached to the post. |
| `is_paid_partnership` | Whether the post is a paid partnership. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `view_count` | Views or plays. null means not disclosed, not 0. |

All parameters and fields: <https://everyinfra.com/en/facebook-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_fields_user_posts>

#### `post` (post details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_id` | Numeric user id of the comment or post author (stable identifier for cross-request deduplication). |
| `author_avatar_url` | Link to the author's avatar image (signed and expiring on most platforms). |
| `media` | Images / videos of the post: type, url (image or video cover), width, height, link (the address opened on click). |
| `reactions` | Count per reaction type: like, love, care, haha, wow, sad, angry. |
| `link` | External link attached to the post. |
| `is_paid_partnership` | Whether the post is a paid partnership. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `share_count` | Shares. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/facebook-api/post?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_fields_post>

#### `comments` (comments)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `depth` | Comment level: 0 is a top-level comment, 1 is a reply to it, 2 is a reply to a reply. |
| `comment_url` | Permanent link to this comment; on reply rows the link carries a reply_comment_id parameter pointing at the commented row. |
| `author_id` | Numeric user id of the comment or post author (stable identifier for cross-request deduplication). |
| `author_url` | Profile link of the comment or post author. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `reply_count` | Replies, usually replies to a comment. null means not disclosed. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `reply_to_id` | Id of the comment this row replies to (present only at depth >= 1; always null at depth 0). |

All parameters and fields: <https://everyinfra.com/en/facebook-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_fields_comments>

### FAQ

**Do I need a Facebook account or cookie to call the API?**

No. Send the `Authorization: Bearer` header with your API key. The request body holds `platform`, `action`, and the capability parameters. You do not scan a QR code, keep a login session, or open a browser.

**How much does it cost? Are failed calls charged? Is there a free allowance?**

Billing is per call, from $0.56 per 1,000 calls. Failed calls, empty results, parameter errors, and authentication failures are not charged. When `urls` holds several links, each link counts as one call. A new account gets a $1 trial allowance, valid for 24 hours. No credit card is needed. How to claim it: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_faq>

**Can I connect the Facebook API to Claude or Cursor?**

Yes. The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. You install no local program. Setup for Claude, Cursor, ChatGPT, and Claude Code: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_faq>. An agent can then search Facebook content, read comments, and look up accounts by itself.

**What legal points apply when I use Facebook data?**

The EveryInfra Terms of Service require you to make sure your use of the data follows applicable law and the terms of the relevant platform. Do not use the data for anything illegal or anything that violates privacy or intellectual property rights. Do not use bulk scraping for harassment, fraud, or other abuse. When you use personal information such as nicknames and avatars, keep only the fields your business needs.

**Which Facebook data can I get?**

The EveryInfra Facebook API has 18 capabilities:

- keyword search
- profile or object details
- user content
- profiles in bulk
- posts in bulk
- post details
- comments
- followers
- ads
- group posts
- marketplace
- reviews
- advertiser search
- ad details
- event search
- marketplace listing details
- page events
- video post transcripts

Parameters and return fields for each capability are on the platform page: <https://everyinfra.com/en/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=en_faq>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py page "https://www.facebook.com/NASA" --out page.json` | 2026-11-25 12:24 | 1 | $0.000556 |
| `python main.py posts "https://www.facebook.com/NASA" --out posts.csv` | 2026-11-25 12:24 | 10 | $0.002778 |
| `python main.py post "<post url>" --out post.json` | 2026-11-25 12:25 | 1 | $0.001389 |
| `python main.py comments "<post url>" --out comments.csv` | 2026-11-25 12:25 | 12 | $0.002778 |

## 中文

本仓库用 Python 或 curl 读 Facebook 公开数据：读公开主页资料和主页帖子，读单条帖子和帖子评论。只需一把 EveryInfra API Key，不用 Facebook 账号和 Cookie，也能作为 MCP 工具接进 Claude、Cursor。按调用次数计费，这 4 个能力每千次 $0.56 到 $2.78，失败和空结果不收费。Facebook 共 18 个能力：<https://everyinfra.com/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/facebook-api.git
cd facebook-api
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py page "https://www.facebook.com/NASA" --out page.json
python main.py posts "https://www.facebook.com/NASA" --out posts.csv
python main.py post "<帖子链接>" --out post.json
python main.py comments "<帖子链接>" --out comments.csv
```

- `page` 和 `posts` 传公开主页链接，形如 https://www.facebook.com/<主页名>。
- `post` 和 `comments` 传 `posts` 结果里的 `url`。
- `page`、`posts`、`comments` 比较慢，接口先回 HTTP 202 和 `poll_url`，`main.py` 会自己轮询到出结果；用 curl 时再 GET 一次 `https://api.everyinfra.com` + `poll_url` 取结果，轮询不另收费。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"facebook","action":"profile","params":{"url":"https://www.facebook.com/NASA"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`user_posts`、`post`、`comments` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_mcp>

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 主页或对象详情 | `profile` | $0.56 |
| 用户内容 | `user_posts` | $2.78 |
| 单条内容 | `post` | $1.39 |
| 评论 | `comments` | $2.78 |

- 按调用次数计费，每次约 $0.00056 到 $0.0028；失败、空结果、参数错误和鉴权失败都不收费。
- 新账号有 $1 试用额度，24 小时内有效，不用信用卡，领取方式见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_pricing>
- Facebook 其他 14 个能力的单价见平台页 <https://everyinfra.com/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_pricing>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `bio` | 个人简介，账号自己填写的文本。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `like_count` | 点赞数。 |
| `follower_count` | 粉丝数。 |
| `email` | 邮箱（主页公开信息）。 |
| `website` | 账号或商家填写的外链网址。 |
| `avatar_url` | 头像图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/facebook-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_fields_profile>

#### `user_posts`（用户内容）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_id` | 评论或帖子作者的数字用户 ID（稳定标识，可用于跨请求去重）。 |
| `author_url` | 评论或帖子作者的主页链接。 |
| `author_avatar_url` | 作者头像图片链接（多数平台带签名、会过期）。 |
| `media` | 帖子的图片 / 视频：type、url（图片或视频封面）、width、height、link（点开的地址）。 |
| `reactions` | 分表情计数：like、love、care、haha、wow、sad、angry。 |
| `link` | 帖子附带的外链。 |
| `is_paid_partnership` | 是否付费合作帖。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `view_count` | 浏览/播放数。 |

完整参数和字段：<https://everyinfra.com/facebook-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_fields_user_posts>

#### `post`（单条内容）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_id` | 评论或帖子作者的数字用户 ID（稳定标识，可用于跨请求去重）。 |
| `author_avatar_url` | 作者头像图片链接（多数平台带签名、会过期）。 |
| `media` | 帖子的图片 / 视频：type、url（图片或视频封面）、width、height、link（点开的地址）。 |
| `reactions` | 分表情计数：like、love、care、haha、wow、sad、angry。 |
| `link` | 帖子附带的外链。 |
| `is_paid_partnership` | 是否付费合作帖。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `share_count` | 分享/转发数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/facebook-api/post?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_fields_post>

#### `comments`（评论）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `depth` | 评论层级：0 是顶层评论（一级），1 是对顶层评论的回复（二级），2 是对回复的再回复（三级）。 |
| `comment_url` | 该条评论的永久链接；深度行的链接带 reply_comment_id 参数指向被回复的评论。 |
| `author_id` | 评论或帖子作者的数字用户 ID（稳定标识，可用于跨请求去重）。 |
| `author_url` | 评论或帖子作者的主页链接。 |
| `like_count` | 点赞数。 |
| `reply_count` | 回复数，通常用于评论的子回复。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `reply_to_id` | 被回复评论的 ID（depth>=1 才有；depth=0 恒为空）。 |

完整参数和字段：<https://everyinfra.com/facebook-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_fields_comments>

### 常见问题

**调用时要不要提供 Facebook 账号或 Cookie？**

不用，请求头带 `Authorization: Bearer` 和 API Key 就能调，请求体写 `platform`、`action` 和能力参数。不用扫码、维护登录状态，也不用开浏览器。

**怎么收费？失败了收不收钱？有免费额度吗？**

按调用次数计费，每千次 $0.56 起。失败、空结果、参数错误和鉴权失败都不收费；`urls` 传多个链接时每个算一次。新账号有 $1 试用额度，24 小时内有效，不用信用卡，领取方式见定价页 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_faq>

**能把 Facebook 接口接进 Claude、Cursor 吗？**

能，远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key，不用装本地程序。Claude、Cursor、ChatGPT、Claude Code 配置见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_faq>。Agent 能自己搜 Facebook 内容、读评论、查账号。

**用 Facebook 数据要注意哪些合规问题？**

EveryInfra 服务条款要求你自行确保数据用法符合适用法律和相关平台条款，禁止用于违法、侵犯隐私或知识产权，或批量抓取用于骚扰、欺诈等恶意用途。用到昵称、头像等个人信息时，只留业务用得上的字段。

**可以拿到 Facebook 的哪些数据？**

Facebook 有 18 个能力：关键词搜索、主页或对象详情、用户内容、批量查主页、批量查帖子、单条内容、评论、粉丝数量、广告素材、群组帖子、市集商品、评价、广告主搜索、广告详情、活动搜索、市集商品详情、主页活动、视频帖文稿。每个能力的参数和返回字段见平台页 <https://everyinfra.com/facebook-api?utm_source=github&utm_medium=example_repo&utm_campaign=facebook-api&utm_content=zh_faq>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py page "https://www.facebook.com/NASA" --out page.json` | 2026-11-25 12:24 | 1 | $0.000556 |
| `python main.py posts "https://www.facebook.com/NASA" --out posts.csv` | 2026-11-25 12:24 | 10 | $0.002778 |
| `python main.py post "<帖子链接>" --out post.json` | 2026-11-25 12:25 | 1 | $0.001389 |
| `python main.py comments "<帖子链接>" --out comments.csv` | 2026-11-25 12:25 | 12 | $0.002778 |

`post` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "1685704526258250",
  "text": "Tethys and Dione showed up for the group photo!\n \nIn additio…",
  "like_count": 4260,
  "comment_count": 177,
  "share_count": 445,
  "posted_at": "2026-11-12T20:16:47+00:00"
}
```

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->

## License

MIT
