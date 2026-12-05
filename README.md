# Home Assistant QQ 机器人通知集成（ha-qqbot-notify）

> 通过 **QQ 开放平台机器人 API**，把 Home Assistant 的告警与通知直接推送到 QQ **单聊**或**群聊**，支持 **Markdown 富文本**。
>
> 支持群聊发送、Markdown 自动识别、token 失效自动重试与错误码排查提示。

---

## ✨ 特性

- 📱 **单聊 + 群聊**：同一套代码同时支持 C2C（单聊）与群聊消息发送。
- 📝 **Markdown 自动识别**：消息内容含 Markdown 特征时自动以富文本（`msg_type=2`）发送，无需手动声明；也支持显式指定。
- 🔁 **access_token 自动管理**：缓存 token 并提前刷新；token 被判失效时自动丢弃缓存并重试一次。
- 🛡️ **错误码友好提示**：把 QQ 开放平台的 `code` / `err_code` 翻译成中文排查建议，配置失败/发送失败一眼定位原因。
- 🔔 **两种调用方式**：既可作为标准 `notify` 实体使用，也提供 `qqbot_notify.send` 动作做更精细控制（指定接收者、群/单聊、被动回复 `msg_id`）。
- 🧩 **配置流程内联校验**：添加集成时即校验 AppID / AppSecret 能否换取 token，凭证错误当场报错。

---
## 前置要求
- Home Assistant 2025.1.0 及以上（已在 2026.7 上实测推送成功）
- 已在 QQ 开放平台创建机器人，拿到 AppID、AppSecret，并且机器人已上线
- 已获得接收者的 user_openid（群聊为 group_openid）

## 📦 安装

### 方式一：手动安装

1. 下载本仓库。
2. 把 `custom_components/qqbot_notify` 整个目录复制到 Home Assistant 配置目录下的 `custom_components/`：

   ```text
   config/
   └── custom_components/
       └── qqbot_notify/
           ├── manifest.json
           ├── __init__.py
           ├── config_flow.py
           ├── const.py
           ├── api.py
           ├── data.py
           ├── notify.py
           └── services.py
   ```

3. **重启 Home Assistant**。

### 方式二：HACS（若已配置自定义仓库）

在 HACS → 集成 → 添加自定义仓库，填入本仓库地址【https://github.com/Mango-lei/ha-qqbot-notify】，搜索并安装 `QQ Bot Notify`，然后重启。

---

## 🔑 前置准备：在 QQ 开放平台创建机器人

1. 前往 [QQ 开放平台 - 机器人](https://bot.q.qq.com/) 创建 **群机器人 / 消息能力机器人**。
2. 记录 **AppID** 与 **AppSecret（App 密钥 / clientSecret）**。
3. 在机器人的 **「消息能力 / 接口权限」** 中按需开通：
   - **单聊（C2C）消息**：被动回复 + 主动消息（按需，主动消息需要单聊主动消息权限）。
   - **群聊消息**：被动回复 + 主动消息。
   - **Markdown 消息能力**：当前对单聊、群聊场景的自定义 Markdown 已开放，频道场景才需内邀。
4. 机器人需处于 **已上线** 状态，否则发消息会返回 `11244`。

---

## ⚙️ 配置集成

进入 **设置 → 设备与服务 → 添加集成**，搜索 **QQ Bot Notify**，填写：

| 配置项 | 说明 |
| --- | --- |
| **AppID** | 机器人的 AppID |
| **AppSecret** | 机器人的 App 密钥（clientSecret） |
| **默认接收者 (Default Target)** | 默认推送目标的 `openid`（单聊 `user_openid` 或群聊 `group_openid`）。**留空则只能通过 `qqbot_notify.send` 动作发送。** |

> 配置流程会立即用 AppID / AppSecret 换取一次 `access_token`，凭证错误会在界面上直接提示。

### 如何获取 openid / group_openid

`openid` 是「用户/群相对该机器人」的唯一标识，无法凭 QQ 号直接拼出。常见做法：

- 先给机器人 **发一条消息**（单聊）或在群里 **@ 机器人**，在 HA 的调试日志里抓取本次会话的 `openid` 或 `group_openid`；
- 或在机器人后台的事件回调 / 调试日志中查看。

抓取后填入「默认接收者」，或在动作里通过 `target` 临时指定。

---

## 🚀 使用

### 1. 作为通知实体（notify.send_message）

集成会创建一个 `notify.<集成标题>` 实体，把消息推送到 **默认接收者**：

```yaml
service: notify.send_message
data:
  entity_id: notify.my_qq_bot
  title: "🔋 门锁电量提醒"      # 标题可选，会拼到正文第一行
  message: >-
    门锁干电池剩余电量：🟠 **8%**

    ⚠️ 电量偏低，请及时充电！
```

### 2. 动作方式（qqbot_notify.send）

需要指定接收者、群/单聊、或做被动回复时使用动作：

```yaml
service: qqbot_notify.send
data:
  target: "YOUR_openid_OR_group_openid"   # 接收者 openid
  message: "**告警**\n> 客厅烟雾传感器触发"
  is_group: false                          # true = 群聊，false = 单聊
  # ---- 以下用于「被动回复」，可选 ----
  msg_id: "RECENT_EVENT_MSG_ID"            # 最近一次收到消息的 msg_id
  msg_seq: 1                               # 同一 msg_id 多轮回复时递增
```

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `target` | 是 | 接收者 `user_openid` 或 `group_openid` |
| `message` | 是 | 消息正文 |
| `is_group` | 否（默认 `false`） | 是否发到群聊 |
| `msg_id` | 否 | 传入则按「被动回复」发送；不传为「主动消息」 |
| `msg_seq` | 否（默认 `1`） | 被动回复的消息序号，同一 `msg_id` 多轮回复时递增 |

> **主动 vs 被动**：`msg_id` 有效期有限（被动回复窗口内有效），超时返回 `40034005`。定时/自动化推送一般用主动消息（不传 `msg_id`）。

---

## 📝 Markdown 支持范围

集成在消息内容含以下任一特征时自动按 Markdown（`msg_type=2`）发送：

```python
_MD_HINTS = ("**", "###", "# ", "> ", "\n- ")
```

QQ 机器人 Markdown 是一个 **受限子集**：

| 语法 | 写法 | 支持 |
| --- | --- | --- |
| 加粗 | `**文本**` | ✅ |
| 斜体 | `*文本*` | ✅ |
| 标题 | `# ~ ######` | ✅ |
| 引用 | `> 文本` | ✅ |
| 无序列表 | `- 文本` | ✅ |
| 分割线 | `---` | ✅ |
| 链接 | `[文本](url)` | ✅ |
| 图片 | `![alt](url)` | ✅ |
| 行内代码 | `` `代码` `` | ✅ |
| 字体颜色 | `<font color="...">` | ❌ 不识别，会原样显示 |
| 字号 | `<font size="...">` | ❌ 不识别，会原样显示 |

> ⚠️ **关键约束**：QQ 接口规定 `content` 与 `markdown` **互斥**——`msg_type=2` 时 `content` 必须为空，否则单聊接口报参数错误。本集成已按规范分别构造 payload。

### 用 emoji 替代颜色分级

既然 `<font>` 不生效，用圆点 emoji 表达严重程度最稳定：

```jinja2
{% set bat = states('sensor.door_lock_battery') | float(default=0) %}
{% set icon = '🔴' if bat <= 10 else ('🟠' if bat <= 30 else '🟢') %}
{{ '**🔋 门锁电量提醒**\n\n> 门锁干电池剩余电量：' ~ icon ~ ' **' ~ bat | round(0) ~ '%**\n\n⚠️ 电量偏低，请及时充电！' }}
```

净水器 TDS 提醒同理：

```jinja2
{% set tds = states('sensor.water_purifier_tds') | float(default=0) %}
{% set icon = '🔴' if tds > 50 else '🟠' %}
{{ '**🚰 净水器出水 TDS 偏高提醒**\n\n> 当前出水 TDS：' ~ icon ~ ' **' ~ tds | round(0) ~ '**，请注意更换滤芯！' }}
```

---

## ⏱️ 平台限制（发送失败先对照这里）

| 项目 | 说明 |
| --- | --- |
| **主动消息频控** | 单聊主动消息受 Bot 维度与「单关系」维度双重频控，触发返回 `40034100`。多条自动化同时触发易撞限，需降频或合并。 |
| **msg_id 有效期** | 被动回复窗口内有效，超时返回 `40034005`。 |
| **主动消息授权** | 用户可在客户端关闭「允许机器人主动发送」，此时返回 `40034105`。 |
| **好友/会话关系** | 无好友关系返回 `40054004`，用户拒收返回 `40054013`，openid 无效/未建立会话返回 `22009`。 |

---

## 🩺 错误码排查

发送失败时日志会附带中文建议，对照表：

| 错误码 | 含义 / 建议 |
| --- | --- |
| `11242` | 鉴权头必须是 `QQBot <access_token>`，并确认 AppID/AppSecret 与机器人一致 |
| `11244` | 机器人未上线，或没有该接口的权限 |
| `11253` | token 已失效，等待自动刷新后重试 |
| `22009` | openid 无效，或该用户尚未与机器人建立会话 |
| `40054` | openid 或请求参数不正确 |
| `304103` / `40034005` | 回复的 `msg_id` 已过期 |
| `40034100` | 触发主动消息频控，请降低发送频率 |
| `40034105` | 无主动消息权限，用户可能关闭了「允许主动发送」 |
| `40054004` | 无好友关系，需要先添加机器人或先发一条消息 |
| `40054013` | 用户已拒收机器人消息 |
| `100007` | AppID 无效，或机器人状态异常（被封禁 / 已删除） |
| `100016` | AppID 或 AppSecret 不正确 |

### 开启调试日志

在 `configuration.yaml` 中临时加入，可看到实际请求 URL、payload 与响应体：

```yaml
logger:
  default: warning
  logs:
    custom_components.qqbot_notify.api: debug
```

关注两行：
- `QQBot send: url=... payload=...` —— 确认 URL 是 `/v2/users/...` 还是 `/v2/groups/...`、`msg_type` 是否为 `2`；
- `QQBot send resp: status=... body=...` —— 查看返回的 `code`。

---

## ❓ 常见问题（FAQ）

**Q：群聊能渲染 Markdown，私聊报错 / 不渲染？**
先确认是否走了主动消息（不传 `msg_id`），以及单聊主动消息能力是否开通。若群好私坏且 payload 一致，多为单聊侧主动消息 / Markdown 能力未授权，去机器人后台对应条目开通。

**Q：`<font color>` 颜色怎么不生效？**
QQ Markdown 不支持 HTML 标签，`<font>` 会被原样显示。改用 emoji（🔴 🟠 🟢）做分级。

**Q：模板里 `{% set %}` 变量渲染成空？**
确保变量定义与输出在同一段 Jinja2 模板里；Jinja 对未定义变量静默渲染为空串。

**Q：notify 实体发不出去？**
notify 实体只推送到「默认接收者」。未填该字段时请改用 `qqbot_notify.send` 动作并用 `target` 指定。

---

## 🙏 致谢


- QQ 开放平台机器人 API 文档

## 📄 License

遵循上游项目许可证。使用前请确认你的 AppID/AppSecret 使用符合 QQ 开放平台服务条款。

---

内容由 AI 生成
