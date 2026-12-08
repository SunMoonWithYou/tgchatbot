<p align="center">
  <img src="banner.png" width="100%" alt="vnStat 流量统计 & Telegram 日报管理工具">
</p>

# Telegram 双向私聊客服机器人（Cloudflare Worker）

把 Telegram 私聊变成工单系统：用户私聊机器人，消息自动进入超级群组里的专属话题；管理员在话题里回复，消息自动转回用户私聊。

**零服务器、零数据库、零 Durable Object**——一个 Worker + 一个 KV 命名空间即可运行，免费额度足够中小规模使用。

---

## 特性

| 能力         | 说明                                             |
| ---------- | ---------------------------------------------- |
| 双向转发       | 用户私聊 ↔ 超级群组话题，支持文本、图片、视频、文件、语音等全类型             |
| 人机验证       | Cloudflare Turnstile，Mini App 内弹窗完成，验证有效期 30 天 |
| 话题自动管理     | 每个用户自动创建专属话题，话题被手动删除后自动重建                      |
| 通知卡片       | 新消息在「📬 新消息」汇总话题里生成提醒卡片，支持一键跳转、忽略、结案           |
| 消息编辑同步     | 任一方编辑消息，对方侧对应消息原地更新并标注「已编辑」                    |
| 媒体组聚合      | 相册按 `media_group_id` 聚合后一次性发送，不拆散、不乱序          |
| AI 广告过滤    | 可选接入 Workers AI，自动拦截明显广告（保守判定 + 失败放行）          |
| 管理指令       | `/ban` `/unban` `/close` `/delete`，在话题内直接发送    |
| Webhook 安全 | 校验 `secret_token` 请求头，防止伪造 update 触发管理指令       |

---

## 架构

```
用户私聊  ⇄  Cloudflare Worker  ⇄  超级群组（每用户一个话题）
                    ⇅
              KV (TOPIC_MAP)
                    ⇅
        Turnstile（人机验证） / Workers AI（可选）
```

**为什么不用 Durable Object**：为控制成本。并发一致性靠「内存锁 + KV 占位 + 双读对账」三层兜底，代价是跨边缘节点时存在极短的最终一致窗口（详见[并发处理](#并发处理)）。

---

## 快速开始

### 1. 前置准备

- Cloudflare 账号（免费版即可）
- 一个 Telegram 超级群组，**必须开启「话题 / Topics」功能**
- Node.js 18+ 与 `wrangler` CLI（`npm i -g wrangler`）

### 2. 创建机器人

在 Telegram 找 [@BotFather](https://t.me/BotFather)：

1. `/newbot` 创建机器人，拿到 **Bot Token**
2. `/setprivacy` → 选择该机器人 → **Disable**  
   （必须关闭隐私模式，否则机器人收不到群组里的普通消息，管理员回复就转不回去）
3. 把机器人拉进超级群组，设为**管理员**，勾选：
   - 删除消息
   - 管理话题（创建/删除话题必需）

### 3. 获取超级群组 ID

把机器人拉进群后，在群里发一条消息，然后访问：

```
https://api.telegram.org/bot<你的BOT_TOKEN>/getUpdates
```

在返回的 JSON 里找 `chat.id`，形如 `-1001234567890`（`-100` 开头）。

也可以把 [@RawDataBot](https://t.me/RawDataBot) 拉进群，直接看 `chat.id`。

### 4. 创建 KV 命名空间

```bash
wrangler kv namespace create TOPIC_MAP
```

记下输出里的 `id`。

### 5. 配置 wrangler.toml

```toml
name = "telegram-relay"
main = "telegram-relay-worker.js"
compatibility_date = "2026-01-01"

[[kv_namespaces]]
binding = "TOPIC_MAP"
id = "<上一步拿到的 KV id>"

# 可选：AI 广告过滤。不需要就删掉这两行，代码会自动跳过
[ai]
binding = "AI"
```

### 6. 写入密钥

敏感值不要写进 `wrangler.toml`，用 secret 写入：

```bash
wrangler secret put BOT_TOKEN
wrangler secret put SUPERGROUP_ID
wrangler secret put TURNSTILE_SITE_KEY
wrangler secret put TURNSTILE_SECRET_KEY
wrangler secret put VERIFY_SECRET        # openssl rand -hex 32
wrangler secret put WEBHOOK_SECRET       # openssl rand -hex 32
wrangler secret put REGISTER_SECRET      # openssl rand -hex 32
# 可选
wrangler secret put ADMIN_ID
```

### 7. 部署

```bash
wrangler deploy
```

### 8. 注册 Webhook（必做一次）

部署后浏览器访问：

```
https://<你的域名>/registerWebhook?key=<REGISTER_SECRET 的值>
```

看到 `Webhook & Commands Updated - Bot is Active` 即成功。

> **更换域名、修改 `WEBHOOK_SECRET` 后必须重新访问一次。** 否则 Telegram 不会带上新的校验头，所有回调都会被拒。

### 9. 验证

私聊机器人发 `/start`，应弹出人机验证按钮；验证通过后发任意消息，群里会自动出现对应话题。

---

## 环境变量

| 变量                     | 必填 | 说明                                               |
| ---------------------- | -- | ------------------------------------------------ |
| `BOT_TOKEN`            | 是  | BotFather 提供的 Token                              |
| `SUPERGROUP_ID`        | 是  | 超级群组 ID，`-100` 开头，需开启话题                          |
| `TOPIC_MAP`            | 是  | KV 命名空间绑定（在 `wrangler.toml` 里配置，不是 secret）       |
| `TURNSTILE_SITE_KEY`   | 是  | Turnstile 公开 Site Key                            |
| `TURNSTILE_SECRET_KEY` | 是  | Turnstile 私密 Secret Key                          |
| `VERIFY_SECRET`        | 是  | 验证链接 HMAC 签名密钥，自拟长随机串                            |
| `WEBHOOK_SECRET`       | 是  | Webhook 校验密钥。**未配置会导致所有回调 401**（fail-closed）     |
| `REGISTER_SECRET`      | 是  | `/registerWebhook` 的访问密钥。代码在未配置时直接 401，因此实际必填    |
| `AI`                   | 否  | Workers AI 绑定（Bindings，变量名必须为 `AI`）。不绑定则广告过滤自动关闭 |
| `ADMIN_ID`             | 否  | 管理员 Telegram 用户 ID。不设则**群内所有人**都能执行管理指令          |

生成随机密钥：

```bash
openssl rand -hex 32
```

---

## 管理员指令

在对应话题内直接发送：

| 指令        | 作用                                    |
| --------- | ------------------------------------- |
| `/start`  | 用户侧指令：激活机器人 / 重新开始咨询                  |
| `/ban`    | 封禁当前话题对应的用户，之后其消息一律拒绝                 |
| `/unban`  | 解除封禁                                  |
| `/close`  | 结案：话题标题加「[已结案]」前缀，清理状态，用户需重新 `/start` |
| `/delete` | 彻底删除话题及相关 KV 记录                       |

指令会通过 `setMyCommands` 注册到机器人的命令菜单（用户侧仅 `/start`）。

---

## 关键设计

### 并发处理

不用 Durable Object 的前提下，靠三层机制保证一致性：

1. **内存锁**（`withLocalLock`）：同一 isolate 内同一用户的消息串行处理
2. **KV 占位 + 二次确认**：创建话题前先写 15 秒占位标记，创建后二次读 KV 确认没有别的请求抢先
3. **双读对账**：写入后重读一次，发现被覆盖则回滚本次写入

已知边界：内存锁只在单个 isolate 内有效，跨边缘节点时依赖 KV 的二次确认兜底，存在极短的最终一致窗口。

### 话题生命周期

- 用户状态存在 `us:{userId}`，含 `thread_id`、`sessionId`、`verifiedUntil`、`ban`、`card_id`
- 话题被手动删除时，Telegram **不会**推送任何事件；机器人只能在用户下次发消息、发送失败时通过错误码识别，然后清理状态并重建话题
- `sessionId` 用于 `/close` 后作废旧会话，拒绝迟到的消息

### 通知卡片

- 卡片发在「📬 新消息」汇总话题（全局唯一，topic id 存在 `sys:todo_id`）
- 8 秒节流：同一用户 8 秒内的多条消息合并为一次卡片更新
- 卡片上带「跳转话题」「忽略卡片」按钮
- 按钮的 `callback_data` 里携带卡片自己的 message_id，即使 KV 记录丢失也能精确定位

### 媒体组

Telegram 把一个相册拆成多条独立消息推送。代码按 `media_group_id` 在 600ms 防抖窗口内聚合，用 `sendMediaGroup` 一次性发出，保证组内顺序与不被拆散。

聚合缓冲在内存中，跨节点时同组消息可能落到不同 isolate 而无法聚合，此时退化为逐条发送（不丢消息）。

### AI 广告过滤

- 触发点：用户通过验证后、创建话题**之前**，命中广告则不建话题、不转发
- 送检范围：只处理**有文本且非媒体组**的消息，纯图片 / 贴纸 / 语音 / 相册不送检
- 模型：`@cf/meta/llama-3.1-8b-instruct-fp8-fast`，`temperature: 0`、`max_tokens: 8`
- 判定方式：把「判断标准 + 用户原文」交给模型，模型只输出 `AD` 或 `OK`
- 解析：只有输出**明确以 `AD` 开头**才拦截，其余（`OK`、中文解释、乱码、空）一律放行
- 失败放行（fail-open）：未绑定 AI、超时（3 秒）、报错、额度耗尽，全部放行

判定力度可在 `AD_SYSTEM_PROMPT` 常量里调整，无需改动其他逻辑。

**成本**：Workers AI 每天 10,000 Neurons 免费，两种计划都有。按本实现每次约 3 Neurons 估算，免费额度约可判定 3,000 条/天。超出后 Free 计划会报错（但代码 fail-open 放行，不影响机器人运行），需升级 Workers Paid（$5/月起）才能继续使用。

---

## 常见问题

### 访问 `/registerWebhook` 返回 `Unauthorized`

1. `REGISTER_SECRET` 没配置
2. 配在了「预览环境」而不是「生产环境」——两个环境都要加
3. 变量加了但**没有重新部署**，运行的还是旧版本
4. URL 里的 key 与配置值不一致（注意复制时首尾空格）

### 机器人完全没反应

99% 是 `WEBHOOK_SECRET` 的问题。入口对 Webhook 校验是 **fail-closed** 的：`WEBHOOK_SECRET` 未配置、或与 `setWebhook` 时的 `secret_token` 不一致，所有回调直接 401。

检查顺序：变量是否已加 → 是否重新部署 → 是否重新访问过 `/registerWebhook`。

### 用户发消息没反应，但管理员回复正常

BotFather 里没关闭 privacy mode。执行 `/setprivacy` → Disable，然后把机器人移出群再重新拉入（权限变更需要重新入群生效）。

### 「忽略卡片」点了但卡片没消失

- 确认机器人有**删除消息**权限
- 若群组是「频道 + 关联讨论组」结构，卡片在讨论组里有一条影子消息；本实现已按「真实位置优先」删除，并会回显 Telegram 的原始报错
- 超过 48 小时的历史消息，机器人可能无权限删除

### AI 广告过滤全部放行

1. `AI` 绑定没生效（检查变量名是否叫 `AI`、是否在生产环境、是否重新部署）
2. 测试用的消息本身不算广告——保守规则下，只有「一眼能确定是广告」才拦
3. 模型输出格式异常导致解析失败（解析层只认 `AD` 开头的输出）

### 话题里出现两个重复话题

话题创建有并发保护，但极端情况下（API 极慢）仍可能重复。代码会在发现他人已创建时删掉本次创建的，浪费一次 API 调用但不会留下重复话题。

---

## 项目结构

单文件实现，约 2300 行，按功能分节：

| 章节   | 内容                           |
| ---- | ---------------------------- |
| 1    | 用户可见文案（`MSG`）                |
| 2    | KV 键名生成（`KEY`）               |
| 3    | 时间与阈值常量                      |
| 3.1  | AI 广告过滤配置（`AD_*`）            |
| 4    | 通用工具（内存锁、转义、签名、话题错误判断、删卡片）   |
| 5    | 用户状态读写（KV）                   |
| 6    | Worker 主入口与路由                |
| 7    | 用户私聊消息处理                     |
| 7.05 | 媒体组（相册）聚合发送                  |
| 7.1  | 「已发送」提示更新                    |
| 8–10 | 人机验证：按钮下发 / 页面 GET / 提交 POST |
| 11   | 确保用户话题存在（含并发保护）              |
| 12   | 用户资料卡片（话题首条消息）               |
| 13   | 确保「📬 新消息」汇总话题存在             |
| 14   | 触发新消息通知卡片                    |
| 14.5 | 双方消息编辑同步                     |
| 15   | 管理员在话题中的回复                   |
| 16   | 通用消息转发（支持多媒体类型）              |
| 17   | 回调查询（按钮点击）                   |
| 18   | 消息预览                         |
| 19   | 注册 Webhook 与命令菜单             |
| 20   | Telegram Bot API 调用封装        |

---

## 许可

MIT

