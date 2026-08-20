# Microsoft Teams 與 Discord 功能對齊需求規劃

- **狀態：** PR 0–PR 4、opt-in reaction preview及PR 5–PR 10已有implementation
  branches；reaction preview Personal baseline／stall mapping、PR 5 Personal／rolling
  compatibility、PR 6 Personal成功／reaction coexistence、PR 7 Personal progressive與
  ambiguity子矩陣、PR 8 Personal inline-image子矩陣、PR 9 Personal formatting／ordered
  overflow／ACK-loss子矩陣，以及PR 10 Personal canonical commands／compatibility
  forms／in-flight cancel／buffered cancel-all／supported-backend `/usage`已通過live
  驗證。PR 10 manifest menu、structured mention、GroupChat及Team channel因環境不可用
  維持`SKIPPED`。PR 11 trusted persistent conversation registry已有frozen `PR11-RC0`
  contract及automated implementation，尚待separately authorized restart-persistence live
  acceptance；各PR完整上線前仍須依其frozen contract處理其餘Microsoft 365 gate
- **文件角色：** Teams 整合的設計、需求與驗收參考；不取代原始碼、ADR 或 Microsoft 官方文件
- **適用時機：** 修改 Teams ingress、Gateway protocol、Unified／Standalone delivery、Teams status／streaming／attachments／proactive messaging 前
- **程式碼基準：** `main @ 3ace7de`
- **前版需求基準：** Revision 3，`main @ 53061d6`
- **觀察日期：** 2026-08-06
- **M0 決策確認：** Neo 於 2026-08-06 採用第 2 節建議基準

相關文件：

- [Microsoft Teams Setup (Self-Hosted)](msteams-selfhosted.md)
- [Microsoft Teams Enterprise Deployment](msteams-enterprise.md)
- [Teams platform capability schema](platforms/schema/teams.toml)
- [Custom Gateway ADR](adr/custom-gateway.md)
- [Gateway capabilities and delivery semantics ADR](adr/gateway-capabilities-and-delivery-semantics.md)
- [Teams ephemeral ingress route and duplicate suppression ADR](adr/teams-ephemeral-ingress-state.md)
- [Teams trusted persistent conversation registry ADR](adr/teams-trusted-persistent-conversation-registry.md)
- [Teams real send acknowledgement and reply correlation ADR](adr/teams-real-send-acknowledgement.md)
- [Teams bot-owned message mutations ADR](adr/teams-owned-message-mutations.md)
- [Teams public-preview message reactions ADR](adr/teams-message-reactions-preview.md)
- [Teams typed scope and mention routing ADR](adr/teams-typed-scope-and-mention-routing.md)
- [Teams processing-message indicator ADR](adr/teams-processing-indicator.md)
- [Teams metadata-first attachment ingress ADR](adr/teams-attachment-ingress.md)
- [Multi-platform adapters ADR](adr/multi-platform-adapters.md)
- [Review Contract](review-contract.md)

## 1. 摘要

本規劃將 Teams 工作拆成兩條 roadmap：

1. **Bot-only parity：** 不要求 Microsoft Graph 或 RSC，完成可靠收送、正確 conversation routing、狀態、progressive response、附件、命令及 proactive messaging。
2. **Enterprise add-ons：** ambient reading、歷史訊息與 Selected files 分別以明確 opt-in 的 manifest profile、ADR 及 consent runbook 交付。

「功能對齊」指使用者結果在合理的平台差異下接近 Discord，不代表 Teams 與 Discord 的協定、thread model 或 interaction protocol 相同。

M0 不以 exactly-once 為目標，也不把 Graph、RSC、durable queue 或多 replica HA 隱含納入基本 Teams bot。

## 2. 已確認的實作決策

Neo 於 2026-08-06 採用下列基準。PR 0 應將它們寫入 ADR 或 protocol contract；D3 是 PR 3 的外部驗收閘門，不再是待選的產品方向。

| ID | 決策 | 已確認基準 | 實作影響 |
| --- | --- | --- | --- |
| D1 | Ingress reliability 與部署拓撲 | M0 採單 replica、單 Standalone OAB consumer；本機 enqueue 後為 best-effort，無 crash replay。多 consumer 先警告並標示 unsupported；直接拒絕留待 breaking release | route、dedupe、delivery claim |
| D2 | Standalone rolling upgrade | 新增 capability handshake；未宣告 ACK 能力的 gateway 維持 legacy fire-and-forget | required write ACK |
| D3 | Teams reply-chain 語意 | `event_id` 永不傳給 Bot Connector 當 activity ID；`[UNVERIFIED]` channel root／reply、personal、groupChat 的 activity target 仍須 live tenant 驗證 | normal reply correlation |
| D4 | Microsoft cloud profile | M0 僅支援 Microsoft commercial public cloud；sovereign cloud 另列 profile | service URL／issuer allowlist |
| D5 | Status 與 streaming placeholder | M1 第一版使用兩個獨立 lifecycle；status 不與 streaming placeholder 共用 | status、streaming |

### 2.1 可先開始的工作

下列工作不依賴 D1–D5 的平台決策：

- Fail-closed Teams command dispatch。
- Bot Connector HTTP mock 測試骨架。
- URL path segment encoding。
- HTTP timeout、redirect policy、error body 上限與敏感資料遮罩。
- OAuth token／OpenID metadata／JWKS single-flight。
- 補齊 Activity DTO，但不先固定尚未驗證的 reply 行為。

## 3. `3ace7de` 基準實作

截至 2026-08-06，Teams adapter 已具備：

- Bot Framework JWT 驗證。
- `aud`、issuer、expiry、channel endorsement 與 `serviceUrl` claim 驗證。
- Tenant allowlist。
- 基本文字 `message` activity ingress。
- Conversation → service URL 暫存。
- Bot Connector send 與 update activity HTTP method。
- Unified 與 Standalone 兩條啟動路徑。
- Core shared L2／L3 trust gate。

已確認的缺口：

1. `GatewayReply.reply_to` 在一般 send 代表 OpenAB `event_id`，但 Teams `handle_reply()` 將它直接傳成 Bot Connector `replyToId`。
2. `quote_message_id` 已存在於 Core 與 Gateway schema，也已由 `send_message_with_reply()` 填入；Teams handler 尚未使用它。
3. Command path 仍重載 `reply_to`：reaction／edit／delete 以它攜帶 target message ID。
4. Unified send 回傳假的 `unified_<timestamp>` ID。
5. Standalone 非 streaming send 不產生 `request_id`，並 fallback 成 `"gw_sent"`。
6. `edit_message`、`delete_message`、`create_topic` 與 unknown command 可能落入普通 send。
7. `update_activity()` 未接線，delete activity 未實作。
8. Unified capability methods 不知道實際 channel platform；Teams streaming 會受到 Telegram 設定影響。
9. `event_tx` 是 bounded broadcast，沒有 durable inbox、Core ingress ACK 或 replay。
10. Standalone 多個 `/ws` consumer 會各自收到同一 event。
11. 沒有 inbound dedupe；`event_tx.send()` 的結果被忽略。
12. Teams route cache 只以 conversation ID 為 key，未區分 tenant／activity，且未設定容量上限。
13. `Activity.replyToId`、`recipient`、mention entities、attachments、Team ID 與 channel ID 尚未完整建模。
14. Gateway trust gate以 conversation ID 當 L2 scope，並固定以 `is_dm = false` 評估。
15. Teams HTTP client 缺少完整 timeout、redirect、single-flight 與 response body 上限策略。
16. `service_url` 會以 info log 完整記錄。
17. Unified 固定使用 per-message dispatcher；Standalone 才能透過 `[gateway]` 選擇 processing mode。

## 4. 目標範圍

### 4.1 Bot-only parity

可信使用者應可：

- 在 personal、group chat 或 team channel 透過平台允許的 trigger 呼叫 bot。
- 在正確 conversation／channel reply chain 中收到答案。
- 取得真實 outbound activity ID。
- 正確 reply、edit 及 delete bot-own message。
- 選配 processing indicator。
- 選配 edit-based progressive response。
- 傳入 inline image，以及 personal chat 中的文字／圖片檔案。
- 使用核心文字命令。
- 對已知 conversation 發送 operator-authored cron 訊息。

上述能力預設不要求 Microsoft Graph 或 RSC。

### 4.2 明確不對齊

以下能力不宣稱為 Discord 原生對等：

- Discord child thread 建立與 rename。
- Discord slash interaction protocol。
- 真正 token streaming。
- 刪除使用者訊息。
- Bot-to-bot Teams conversation。
- Discord role mention 語意。
- 未安裝 app 的 proactive send。

### 4.3 Enterprise add-ons

下列能力不得混入 bot-only manifest：

- Team channel ambient reading。
- Group／meeting chat ambient reading。
- Graph／RSC history export。
- SharePoint channel files。
- OneDrive group-chat files。
- Proactive app installation。

## 5. Reliability 與部署拓撲

### 5.1 M0 delivery claim

在 D1 建議基準下，M0 只承諾：

- 通過 JWT 與 tenant 驗證的 webhook，在成功放入本機 ingress queue 後回 HTTP 200。
- 同一 process、同一 dedupe window 內抑制相同 Bot Framework activity。
- 已知沒有 consumer 或 enqueue 失敗時回可重試的非 2xx。
- Gateway write 能回報 delivered、rejected 或 outcome unknown。

M0 不承諾：

- Exactly-once。
- Gateway／Core crash 後 replay。
- Broadcast lag 後復原。
- 多 replica 共用 dedupe 或 route state。
- Standalone 多 active consumer 的 work distribution。

若產品要求上述能力，必須先新增 durable inbox／outbox、Core ingress ACK、replay 與共享 idempotency store，不得僅靠 TTL map 宣稱 at-least-once。

### 5.2 Webhook response contract

| 情況 | HTTP 結果 | 是否寫入 dedupe accepted state |
| --- | --- | --- |
| Invalid JSON／缺 required routing field | `400` | 否 |
| Missing／invalid Bot Framework JWT | `401` | 否 |
| Tenant 不允許 | `403` | 否 |
| Body 超限 | `413` | 否 |
| 非 `message` activity | `200` | 否 |
| 已 accepted 的 duplicate | `200` | 不重複 publish |
| 沒有 event consumer／local enqueue 失敗 | `503` | 否 |
| 成功 local enqueue | `200` | 是 |

Webhook 不等待 ACP turn 或 outbound response 完成，避免超過 Bot Framework ingress timeout。

### 5.3 拓撲限制

在沒有 durable queue 前：

- Standalone gateway 每個 platform 只支援一個 active OAB consumer。
- 為維持向後相容，M0 偵測第二個 consumer 時先送出 high-severity warning／metric並標示該拓撲 unsupported；不得宣稱 duplicate-safe。
- 直接拒絕第二個 consumer屬於 breaking behavior，須依 breaking-change流程另案上線。
- Unified deployment 文件與 Helm values 應限制 `replicas = 1`。
- 若部署偵測到不支援的 HA 拓撲，應 startup warning，不得靜默宣稱 HA。

## 6. Gateway capability 與滾動升級

### 6.1 統一 capability model

新增 platform-aware capability contract，至少描述：

```rust
struct AdapterCapabilities {
    send_ack: bool,
    edit_ack: bool,
    delete_ack: bool,
    supports_target_message_id: bool,
    can_edit: bool,
    can_delete: bool,
    streaming_mode: StreamingMode,
    show_streaming_placeholder: bool,
    message_limit: MessageLimit,
    status_backend: StatusBackend,
}
```

需求：

- Unified 依 `ChannelRef.platform` 取得 capability，不能由 Telegram 全域設定決定 Teams 行為。
- Standalone 在 `/ws` connect 時交換 optional hello／capabilities。
- 未收到 hello 的 peer 視為 legacy，不強制等待 write ACK。
- 新增 capability 時預設不得改變其他 gateway platform 的行為；`supports_target_message_id` 預設 `false`。
- 以 capability 取代 `EDIT_RESPONSE_PLATFORMS`、`NON_EDITABLE_PLATFORMS` 等平台名稱 hardcode。

### 6.2 Rolling upgrade contract

必須驗證：

| Core | Gateway | 預期行為 |
| --- | --- | --- |
| old | old | 保持原行為 |
| old | new | New gateway 接受缺少 capability／target fields 的 reply |
| new | old | New core 使用 legacy mode，不把缺 ACK 當 delivery failure |
| new | new | 啟用真實 IDs、required ACK 與 structured outcome |

Standalone 發布順序建議為 Gateway first、Core second，但 protocol 仍需支援任一側先升級。

## 7. Delivery outcome 與 write acknowledgement

### 7.1 Internal result

Gateway 內部應使用可區分不確定性的 result：

```rust
enum WriteOutcome {
    Delivered {
        message_id: Option<String>,
    },
    Rejected {
        code: String,
        message: String,
        retry_after_ms: Option<u64>,
    },
    Unknown {
        code: String,
        message: String,
    },
}
```

規則：

- Create/send 成功時 `message_id` 必須非空。
- Edit／delete 成功不要求 response 再帶 message ID。
- POST 在 request timeout 或連線結果不明時回 `Unknown`，不得自動重送。
- PUT edit 可在明確可重試狀態下 bounded retry。
- DELETE 視為 idempotent；`404` 是否視為已刪除須由 Bot Connector contract test 固定。
- `429` 應尊重 `Retry-After`，且不得無限重試。

### 7.2 Standalone mapping

保留 `openab.gateway.response.v1` 的既有欄位，使用 additive optional fields 表達：

- `outcome`
- `error_code`
- `retry_after_ms`

舊 peer 可忽略新欄位。新 Core 只在 gateway capability 宣告對應 operation ACK 時要求 response。

### 7.3 Timeout budget

`connector_request_timeout` 必須小於 `gateway_ack_timeout`，兩者都必須小於 ACP turn hard timeout。

M0 已確認預設值：

- Bot Connector request timeout：10 秒。
- Gateway ACK timeout：12 秒。
- Edit flush interval：沿用 Core 1.5 秒，但單一 conversation write 必須序列化。

以上數值保持可設定；live tenant latency 若提供新證據，須經 review 後明確調整，不得靜默改變預設。

### 7.4 禁止假 ID

New↔new mode 下禁止：

- `unified_<timestamp>`
- `gw_sent`
- 空字串 activity ID

Legacy mode 可保留 opaque fallback 以完成 rolling upgrade，但不得把它用於 edit、delete 或 streaming target。

## 8. Route、dedupe 與 message ownership

### 8.1 Ephemeral ingress route

JWT 與 tenant 驗證成功後，可建立 bounded、短期的 gateway-local route，以支援即時回覆與 L3 deny UID echo：

```rust
struct TeamsIngressRoute {
    event_id: String,
    tenant_id: String,
    conversation_id: String,
    conversation_type: String,
    inbound_activity_id: String,
    reply_chain_root_id: Option<String>,
    service_url: url::Url,
    team_id: Option<String>,
    channel_id: Option<String>,
    created_at: Instant,
}
```

規則：

- `service_url` 只能留在 gateway-local route。
- Route 不得進入 agent prompt、GatewayEvent attachment、delivery response 或 application log。
- Route key 至少包含 app／tenant／conversation／activity，避免跨 tenant 或 conversation collision。
- Route TTL 必須涵蓋 queue wait、ACP hard timeout、final delivery 與 margin。
- Route map 必須有容量上限、TTL sweep 與可觀測 eviction。
- L3 denial 可使用 ephemeral route 發送標準 UID echo，但不得將它升級成 proactive reference。

### 8.2 Trusted persistent conversation reference

Proactive registry 與 ephemeral route 分離。只有以下條件都成立才可 promotion：

1. JWT、tenant、route fields 驗證成功。
2. Shared L2／L3 gate 回 Allow。
3. Conversation reference 可序列化且未超過儲存上限。

不要求 ACP turn 成功才 promotion；agent 暫時失敗不應取消已通過 trust 的 conversation。

Persistent reference 至少保存：

- schema version；
- bot app ID；
- tenant ID；
- Bot Framework channel ID；
- conversation ID／type；
- service URL；
- Team／channel ID（若存在）；
- last validated timestamp；
- disabled／revoked state。

### 8.3 Dedupe state machine

Dedupe key：

```text
(app_id, tenant_id, conversation_id, activity_id)
```

狀態：

```text
Vacant → Publishing → Accepted
             │
             └─ publish failure → Vacant
```

驗收：

- `Accepted` duplicate 回 200 且不再 publish。
- `Publishing` duplicate 必須等待同一 publish result 或以等價同步機制避免兩次 publish。
- Publish failure 不得留下 accepted tombstone。
- Dedupe cache 必須 bounded。
- M0 dedupe window 預設為 10 分鐘並保持可設定；live retry 測試若提供新證據，須經 review 後明確調整。
- `[VERIFIED 2026-08-07 — Personal]` `active_consumers=0`時單一 webhook進入 no-consumer 503路徑；唯一 probe隨後連線，Bot Framework在沒有第二則使用者訊息的情況下重送，Gateway接受並只發布一個 event，route-scoped reaction亦為 `Delivered`。
- 此 live evidence只關閉 failed-publish rollback與實際 Microsoft retry；post-accept／concurrent duplicate、crash replay及 durable delivery不得由此推論。

### 8.4 Message ownership

Gateway 維護 bot-own outbound activity index：

```text
(app_id, tenant_id, conversation_id, activity_id) → route + created_at
```

只有此 index 中的 activity 才可由 OpenAB edit／delete。Inbound user activity 只能作 reply／quote target，不能成為 edit／delete target。

M0 的 ownership index 為 process-local；restart 後不承諾編輯舊 bot message。Index 使用 `route_ttl_secs`，並以 `max_route_entries` 作獨立容量上限。

## 9. Reply、quote 與 Teams thread model

### 9.1 Identifier contract

- `GatewayEvent.event_id`：OpenAB correlation ID，只用於 route lookup／dedupe correlation。
- `GatewayEvent.message_id`：Inbound Teams activity ID。
- `GatewayReply.reply_to`：Origin event correlation，保留 protocol 相容性。
- `GatewayReply.quote_message_id`：既有欄位，表示平台 visual reply／quote target。
- `GatewayReply.target_message_id`：additive optional command target，供 edit／delete／reaction 使用。

`event_id` 永不得直接傳入 Bot Connector activity URL 或 `replyToId`。

### 9.2 `target_message_id` migration

`target_message_id` 採以下 migration：

- New Core 對宣告 `supports_target_message_id` 的 Gateway 同時保留 `reply_to = origin event ID` 並填入 `target_message_id`。
- Capability 未宣告 target-field support 或 hello 尚未完成時，command path 將 target 複寫到 legacy `reply_to`。
- New Gateway 優先讀 `target_message_id`，缺少時才依 command 使用 legacy `reply_to`。
- 一般 send 不得以 command fallback 規則解讀 `reply_to`。
- New-field command 必須以 live origin route 固定 app／tenant／conversation；legacy target 若跨 tenant ambiguous 則 fail closed。

### 9.3 Teams reply-chain validation

Activity DTO 必須解析：

- `activity.id`
- `activity.replyToId`
- `conversation.id`
- `conversation.conversationType`
- `channelData.team.id`
- `channelData.channel.id`
- `recipient.id`

Live tenant 狀態：

- `[VERIFIED 2026-08-07 — Personal]` 普通回答呈現 plain message；不顯示 quote UI。
- `[VERIFIED 2026-08-07 — Personal]` collection POST 加 body `replyToId` 及官方 `ReplyToActivity` endpoint 皆回傳真實 activity ID 與 `Delivered`，但測試的 commercial tenant/client 皆不呈現 visual quote。
- `[UNVERIFIED]` Channel root post 的正常 bot response 是否只靠 conversation route 即進入 reply chain。
- `[UNVERIFIED]` Channel reply 應使用 inbound `activity.id`、inbound `replyToId` 或不設定 `replyToId`。
- `[UNVERIFIED]` GroupChat 普通回答及 explicit quote 的呈現。

保守規則：

- `event_id` 只做 route lookup。
- Explicit `quote_message_id` 才表示使用者／agent 明確要求 visual quote。
- Quote target 必須屬於同 tenant、同 conversation 且為已知 inbound activity；否則 fallback plain send。

## 10. Trust、scope 與安全邊界

### 10.1 Side-effect ordering

在 L2／L3 gate 回 Allow 前不得：

- 建立 ACP session。
- 建立 processing indicator。
- 建立 streaming placeholder。
- 下載 attachment body。
- 將 conversation promotion 到 proactive registry。

例外：

- JWT／tenant 驗證後可建立 bounded ephemeral route。
- L3 `DenyIdentity` 可發送 throttled request-access UID echo。

### 10.2 Typed scope

GatewayEvent 應以 additive optional object 帶入 typed scope；`ChannelInfo.id` 繼續保存 outbound conversation route，不得改成 trust scope：

```rust
struct GatewayScope {
    tenant_id: Option<String>,
    team_id: Option<String>,
    channel_id: Option<String>,
    conversation_type: String,
    trust_scope_id: String,
    is_dm: bool,
}
```

Core gate 使用 `trust_scope_id` 與 `is_dm`，session／outbound routing 仍使用 conversation ID。

建議 scope 規則：

- `personal`：`is_dm = true`。
- `groupChat`：`is_dm = false`，scope 為 typed conversation key。
- `channel`：scope 優先使用 Team ID + channel ID。
- 缺少必要 scope field 時 fail-closed 或套用明確 documented fallback，不得混用 route ID 而不記錄。

### 10.3 Scope allowlist semantics

新增設定時固定以下語意：

- `allowed_teams` 與 `allowed_channels` 皆空：維持 L2 open。
- 任一 list 非空：Team match 或 channel match 即在 scope 內。
- `allow_personal` 與 `allow_group_chats` 分別控制 personal／groupChat；預設 `true` 以維持既有行為。
- L3 `allowed_users` 仍是安全 gate，不能被 L2 allowlist 取代。

### 10.4 Bot Connector transport hardening

所有 outbound write 必須：

- 解析 `serviceUrl` 為 URL，不以字串直接拼接未驗證資料。
- 要求 HTTPS、禁止 userinfo，並拒絕 loopback、link-local、private IP literal。
- 依 D4 cloud profile 套用允許的 issuer／service host policy。
- 對 conversation ID 與 activity ID 做 path-segment percent encoding。
- Writes 禁止自動跟隨跨 host redirect。
- 設定 connect／request timeout。
- 對 error body 設定 byte cap並做 token／URL redaction。
- 不記錄 app secret、OAuth token、完整 service URL、attachment download URL。

OAuth、OpenID metadata 與 JWKS fetch 必須使用 single-flight，避免 cache expiry 時產生 thundering herd。

## 11. Status 與 progressive response

### 11.1 Processing indicator

設定：

```toml
processing_indicator = "off" # off | message
```

要求：

- 預設 `off`。
- 使用 channel-aware `set_status()` 或語意等價的 explicit processing-status interface；不得把每一個 reaction command 直接翻成一則 Teams message。
- 每個 dispatch turn 最多一則 status message。
- Batched turn 以最後一則 inbound event 作 status anchor；不得為 batch 中每則 queued reaction 建立 placeholder。
- Status turn key 必須能區分同 conversation 的 concurrent／successive turns。
- Thinking、tool、error、timeout 與 clear 都必須有 deterministic transition。
- Clear/delete 失敗只能留下可辨識的終止狀態，不得永久顯示「處理中」。

D5 規則：M1 第一版 status message 與 streaming placeholder 分離。Final delivery 前先終止或清除 status；不承諾重用同一 activity ID。

### 11.2 Progressive edit response

設定：

```toml
streaming = false
```

要求：

- 預設 `false`。
- Teams capability 必須設定 `show_streaming_placeholder = true`。
- Placeholder create 必須回真實 activity ID。
- 同 conversation／activity 的 writes 必須序列化，避免 stale edit 覆蓋 final write。
- Edit 必須依 capability 等待 ACK，不能套用 Feishu 固定 800ms timeout。
- 連續失敗達上限後停止 cosmetic edit。
- Final edit 失敗時才 delete placeholder並 fresh send。
- POST outcome unknown 不得自動 fresh send，以免產生 duplicate。
- `429` 依 `Retry-After` bounded retry。
- Overflow chunks 依序送出，每一 chunk 都納入 delivery health。

Opt-in native Teams reaction spike已有 automated implementation，但仍受 Microsoft public-preview live-tenant gate阻擋；它不取代預設關閉的 PR 6 processing-message設計。Inbound `messageReaction` 與 typing indicator仍不屬於 M1 保證。

## 12. Attachments

### 12.1 Bot-only attachments

M1 只包含：

- Inline image。
- Personal chat `file.download.info` image。
- Personal chat UTF-8 text file。
- Attachment-only event。
- Rejected attachment metadata。

Personal file support 需使用 `supportsFiles = true` 的獨立 manifest profile。基本 manifest 在功能未啟用時維持 `supportsFiles = false`。

### 12.2 Trust-before-fetch

PR 8採用 [metadata-first attachment ingress ADR](adr/teams-attachment-ingress.md)：

- Gateway event只帶bounded metadata與process-local opaque reference。
- Core完成structural、typed L2及shared L3 Allow後，才要求Gateway materialize。
- URL、query與Microsoft credential維持Gateway-local；不複製Core trust policy。

要求：

- Download URL、Bot token、Graph token 不得送入 ACP child。
- Download 必須在完整 L1／L2／L3 allow 後開始。
- Redirect 每一跳都需重新驗證 scheme／host。
- MIME、declared size 與實際 body size都要檢查。
- Unsupported、oversized、invalid UTF-8、download failure 以 `Attachment::rejected` 表達。

### 12.3 Unified／Standalone payload transport

- Teams Unified與Standalone皆使用相同的bounded base64 materialization response。
- Teams PR 8不發出gateway-local `path`，避免跨container誤讀。
- Valid hello必須明確advertise attachment-materialization capability。
- Core與Gateway皆須拒絕超過8 MiB的materialization／WebSocket text frame。
- Existing `path`欄位只保留給其他明確colocated adapter。

### 12.4 Enterprise files

- Team channel files：獨立評估 SharePoint + `Sites.Selected`。
- Group-chat files：通常涉及 sender OneDrive，另立 Epic。
- 不得把 Selected channel files 自動擴張成 tenant-wide `Sites.Read.All`。

## 13. Message formatting 與長訊息

M0 保留 4096-character conservative split，避免在未驗證前擴大 message size。M1 新增獨立 formatting PR：

- 以 Teams 實際 UTF-16／byte budget 驗證安全上限。
- 保持 code fence、mention 與 chunk order。
- 每個 chunk 都要求 delivery outcome。
- 中間 chunk failure 必須回報 partial delivery。
- 不把 Teams 約 100 KB 限制誤寫成固定 Unicode character count。
- 驗證 Teams markdown、table 與 Adaptive Card 的差異。

Budget、formatting、rolling compatibility及partial-delivery決策草案見
[Teams budget-aware formatting and ordered long messages ADR](adr/teams-formatting-and-long-messages.md)。

## 14. Commands

### 14.1 Text command parity

第一批：

- `/models`
- `/agents`
- `/cancel`
- `/reset`
- `/cancel-all`
- `/usage`

後續分開交付：

- `/remind`
- `/auth`
- `/export`

Teams 沒有 Discord slash-interaction protocol；manifest command menu selection仍以普通 message activity 進入同一 command service。

### 14.2 Adaptive Cards

Adaptive Cards 在文字 command semantics 穩定後另開 PR。`invoke` activity 必須重新走 JWT、tenant、scope 與 identity gate，不得因為是 card callback 而繞過 trust。

## 15. Proactive messaging 與 cron

### 15.1 Trusted conversation registry

要求：

- 使用第 8.2 節的 versioned persistent reference。
- 檔案權限至少 `0600`，並防止 symlink／path traversal。
- Service URL refresh只接受新通過 JWT + trust 的 inbound activity。
- App uninstall、持續 403 或明確 revoke 將 route 設為 disabled。
- 不自動安裝 app。
- 不把 persistent route傳給 ACP child。

### 15.2 Cron authority

- Config-defined cron 視為 operator-authorized。
- User-created reminder 綁定 initiating user／scope，執行前重新驗證 route 未 disabled。
- Teams conversation 視平台語意選擇 session route，不套用 Discord child-thread create／rename。
- Cron 與 reminder 分開交付。

## 16. Enterprise Epics

各 Epic 都需獨立 ADR、manifest、consent／revoke runbook 與 audit policy：

1. `ChannelMessage.Read.Group`：Team channel ambient reading。
2. `ChatMessage.Read.Chat`：group／meeting chat ambient reading。
3. RSC history export。
4. SharePoint channel files + `Sites.Selected`。

基本 `[teams]` 不提供 `ambient` 選項。Enterprise profile 可在獨立 `[teams.rsc]` section 提供；缺少對應 manifest grant 時必須 startup error，而不是靜默無效。

Local transcript 是跨平台資料留存子系統，涉及 retention、刪除、加密與隱私，另立 ADR，不阻塞 Teams bot-only parity。

## 17. 設定草案

```toml
[teams]
app_id = "${TEAMS_APP_ID}"
app_secret = "${TEAMS_APP_SECRET}"
allowed_tenants = ["tenant-id"]
allowed_users = ["29:..."]

# L2 scope；兩者皆空時維持 open
allowed_teams = []
allowed_channels = []
allow_personal = true
allow_group_chats = true

# UX capability；預設維持停用
processing_indicator = "off" # off | message
reactions_enabled = false # opt-in Microsoft public preview
streaming = false
inbound_attachments = false

# PR 11 persistent route authority；absent = disabled
# conversation_registry_path = "teams/conversations.json" # relative to $HOME/.openab/
conversation_registry_max_entries = 1000
conversation_registry_ttl_secs = 31536000

# Bounded runtime state；M0 預設已確認但保持可設定
dedupe_ttl_secs = 600
route_ttl_secs = 3600
max_route_entries = 10000
connector_request_timeout_secs = 10
gateway_ack_timeout_secs = 12
```

不提供模糊總開關：

```toml
graph_enabled = true
```

Graph／RSC capability 必須逐項明確啟用。

Backward-compatible defaults：

- Processing indicator、reaction preview、streaming、attachments 預設停用。
- Conversation registry path缺省時不讀寫file且不advertise capability。
- Scope lists 皆空時維持 L2 open。
- Personal／group chat 維持允許。
- Legacy Standalone peer 未宣告 capability 時不強制 ACK。
- M0 對第二個 Standalone consumer只發出警告；直接拒絕須另走 breaking-change流程。
- Fail-closed unsupported command、禁止假 activity ID與 duplicate activity suppression視為 correctness／security fix；需在 release note明確列出行為修正。

## 18. PR 與 rollout 規劃

### Milestone 0 — Delivery correctness

#### PR 0 — Protocol／capability foundation

- ADR 記錄已確認的 D1–D5，並保留 D3 live-tenant acceptance gate。
- Platform-aware capabilities。
- Standalone hello／capability negotiation。
- Legacy compatibility matrix。
- Structured write outcome。
- Single-consumer／single-replica guardrails。

#### PR 1A — Fail-closed command dispatch

Command table：

| Command | M0 行為 |
| --- | --- |
| `None` | 普通 send |
| `add_reaction`／`remove_reaction` | 預設 no-op；`reactions_enabled = true` 時只對已驗證同 scope activity呼叫 Bot Connector reaction API |
| `edit_message` | 在 PR 4 前回 unsupported |
| `delete_message` | 在 PR 4 前回 unsupported |
| `create_topic` | 回 unsupported；不得模擬 Teams child thread |
| Unknown | 回 unsupported；不得 fallback send |

#### PR 1B — Bot Connector transport hardening

- URL parsing／encoding。
- Timeout／redirect policy。
- Error body cap／redaction。
- Token、metadata、JWKS single-flight。
- HTTP mock coverage。

#### PR 2 — Ephemeral route、required fields 與 dedupe

- Parse required route fields與 `replyToId`。
- Composite route／dedupe keys。
- Publishing → Accepted state machine。
- Bounded TTL／capacity。
- No-consumer `503`。
- Duplicate／concurrency tests。
- `[VERIFIED 2026-08-07 — Personal]` 首次 no-consumer 503後，Microsoft重送同一 user activity並由唯一 consumer接受一次；無第二則 user message，cleanup無殘留。

#### PR 3 — Real send／reply acknowledgement

**Automated implementation complete；release blocked by D3 live-tenant matrix.**

- Event ID只做 route lookup。
- New↔new send回真實 activity ID。
- Standalone／Unified structured outcome。
- Legacy capability fallback。
- Normal reply行為須通過 D3 live-tenant matrix。
- 決策與 compatibility matrix 見 [Teams real send acknowledgement ADR](adr/teams-real-send-acknowledgement.md)。

#### PR 4 — Edit／delete bot-own message

**Automated implementation complete；release blocked by Microsoft 365 mutation matrix.**

- `target_message_id` migration。
- Outbound ownership index。
- PUT／DELETE Bot Connector API。
- Operation-specific ACK／timeout／bounded `429` retry。
- 同 conversation write serialization。
- `[VERIFIED 2026-08-07 — Personal]` 真實 outbound activity ID可被原地 edit並從 Teams UI delete；兩者皆回 `Delivered`。
- `[VERIFIED 2026-08-07 — Personal]` delivered delete後重用 target會在 Connector transport前回 `Rejected / message_not_owned`；Gateway實際 restart後重用舊 origin／target會回 `Rejected / target_origin_not_found`。
- Group chat／channel mutation、malformed／externally deleted ID、live `429`及 uninstall／reinstall仍未驗證；Personal PASS不得視為完整 matrix PASS。
- 決策與 compatibility matrix 見 [Teams bot-owned message mutations ADR](adr/teams-owned-message-mutations.md)。

#### Opt-in reaction preview spike

**Automated implementation complete；Personal subset已驗證，完整 Microsoft public-preview matrix仍待完成。**

- `reactions_enabled = false` 維持 backward-compatible no-op default。
- 使用既有 Bot Connector token與 authenticated `serviceUrl`；不新增 Graph／RSC permission。
- PUT／DELETE `/reactions/{reactionType}`，含 Teams emoji-ID mapping、scope驗證、write serialization及 bounded `429` retry；retry warning只記錄 operation與 `retry_after_ms`。
- Standalone／Unified只在 opt-in 時 advertise `status_backend = reactions`。
- `[VERIFIED 2026-08-07 — Personal]` inbound add／remove皆為 `Delivered`且可見；完整 lifecycle保留 queued `👀`、移除暫態 `🤔`，並以 `🆗`加 mood reaction完成；`❌` error mapping亦為可見的 `Delivered`且已清除。
- `[VERIFIED 2026-08-07 — Personal]` delivered delete後對 bot-owned target加 reaction會在 transport前回 `Rejected / reaction_target_not_known`；Gateway實際 restart後對舊 origin／inbound target會回 `Rejected / target_origin_not_found`且 UI未重現 reaction。
- `[VERIFIED 2026-08-07 — Personal]` 暫時以5秒 route TTL驗證 expiry：過期前 add／remove成功，過期後 add回 `Rejected / target_origin_not_found`且無殘留；測試後原 compose依 checksum完整還原。
- `[NOT OBSERVED 2026-08-07 — Personal]` 固定3-write burst為3個 `Delivered`且無 bounded-retry warning，Microsoft端未回429；cleanup無殘留，未再增加請求量，因此 live `429 Retry-After` gate仍未通過。
- `[NEW EVIDENCE 2026-08-09 — Personal stall reactions，已關閉]` ACK-loss probe跨過10秒soft stall與30秒hard stall；部署中的舊Gateway因缺少`🥱`及`😨` mapping而依序產生4次`Rejected / unsupported_reaction`，最終UI只留下成功的`👀 + 😱`。Automated fix將兩者映射為Microsoft官方且彼此不同的`1f971_yawningface`及`fearful`，避免後續error `screamingfear` swap互相抵消。
- `[LIVE VERIFIED 2026-08-09 — Personal stall-reaction mapping]` 只替換Gateway為clean `620f323` image，Core／Tunnel不變。一個no-tool turn相對queued add依序在+6.507秒add thinking、+15.852秒add soft stall、+16.348秒remove prior state、+35.809秒add hard stall、+36.325秒remove soft stall、+42.494秒add done、+43.002秒remove hard stall，再於+43.489秒add mood；6次add及3次remove皆無`unsupported_reaction`、其他Rejected、Unknown、429、no-consumer、reconnect或error。Operator觀察到`🥱`及`😨`，完成畫面只保留`👀 + 🆗 + mood`；恰好一則`Edited` bot activity完整包含`[01]`–`[10]`與`PR7-STALL-REACTIONS-OK`，無duplicate、warning或額外placeholder。Core／Gateway維持healthy且direct consumer為1。
- Group chat／channel、cross-scope、其餘 tool mapping及 live `429 Retry-After`仍待驗證；預設TTL附近的 long-running turn仍是獨立案例。
- Inbound `messageReaction` processing仍 deferred。
- 決策與測試流程見 [Teams public-preview message reactions ADR](adr/teams-message-reactions-preview.md)。

### Milestone 1 — Discord-like daily UX

#### PR 5 — Typed scope 與 mention routing

- Team／channel／conversation typed scope。
- Correct `is_dm`。
- `recipient.id` 與 mention entities。
- 只移除 recipient bot 自己的 mention。
- Personal／groupChat／channel trigger matrix。
- 新 Teams scope欄位未設定時保留既有 conversation-ID L2 fallback；明確設定後才使用 Team-or-channel typed allowlist。
- `[IMPLEMENTED — automated]` Gateway在既有 JWT／tenant／service URL驗證後發布 additive `scope`、`recipient`及 mention entity；Core在 Standalone／Unified共用 typed L2 → L3 identity ordering，且 session／send仍使用 conversation ID。
- `[IMPLEMENTED — automated]` Personal免 mention；groupChat與 channel root／reply只接受 `mentioned.id == recipient.id`的 structured entity。Plain-text lookalike不觸發，只移除 recipient bot entity文字，其他 mention／空白保留，cleanup後 slash command仍可辨識。
- `[IMPLEMENTED — automated]` config、`TEAMS_*` fallback、Team-or-channel語意、Personal／groupChat switches、old/new wire decode、malformed scope fail-closed及 legacy conversation fallback已有 regression coverage。
- `[VERIFIED 2026-08-07 — Personal／rolling]` `cf0fe4a`的new Gateway → old Core、new Gateway → new Core及old Gateway → new Core皆以單一Personal訊息完成驗證；最後兩條分別觀察到typed event無fallback及old-wire missing-scope fallback，且每次維持`active_consumers=1`。
- `[VERIFIED 2026-08-07 — L2 → L3]` 只設定typed scope而未配置Teams身份時，Core fail closed並回request-access echo；加入authenticated sender至`[teams].allowed_users`後，mention-free Personal訊息得到指定agent回覆，無scope／identity deny、invalid event或delivery failure。
- `[SKIPPED 2026-08-07]` groupChat、Team channel root／reply缺少可用環境，仍不得列為PASS；structured mention與Team-or-channel allowlist的live矩陣保持open。
- 決策、rolling compatibility與 acceptance criteria見 [Teams typed scope and mention routing ADR](adr/teams-typed-scope-and-mention-routing.md)。

#### PR 6 — Processing indicator

- Channel-aware status backend。
- 每 turn 一則 status。
- Batched／timeout／error lifecycle。
- 預設 off。
- `[IMPLEMENTED — automated]` `[teams].processing_indicator = "off" | "message"`；`TEAMS_PROCESSING_INDICATOR` malformed時fail closed為`off`。
- `[IMPLEMENTED — automated]` Message backend只重用已協商的real send ACK與bot-owned edit／delete；能力缺失或有效hello前不得optimistic啟用。Unified與Standalone使用相同Core-facing backend語意。
- `[IMPLEMENTED — automated]` 每個turn最多一個status activity；batched turn以最後一則event的authenticated origin為anchor。Terminal PUT先於final content，完整delivery後才DELETE；初始POST ambiguous時不fresh-send。
- `[IMPLEMENTED — automated]` Additive `supports_reactions`將receipt availability與progress backend分離；reaction preview同時啟用時，每個batch event永久保留queued receipt，只有最後一則使用processing message。
- `[LIVE VERIFIED 2026-08-08 — Personal success]` Operator確認一則Personal read-only-tool prompt只建立一則visible processing activity、收到精確指定final response、完成後status清除，且queued `👀`永久保留。Gateway依序記錄1次reaction add、status POST、terminal PUT、final POST及status DELETE；無fallback、scope／identity deny、status／delivery failure、invalid token／event或multi-consumer error，最終`active_consumers = 1`。
- `[LIVE PENDING]` 本次只有1次PUT，未證明獨立tool-label update；Personal error／timeout／cleanup failure仍open。groupChat與Team channel root／reply缺環境時維持`SKIPPED`。
- 決策、failure boundaries與acceptance criteria見 [Teams processing-message indicator ADR](adr/teams-processing-indicator.md)。

#### PR 7 — Progressive response

- `[IMPLEMENTED — automated]` `[teams].streaming = false`；env fallback為`TEAMS_STREAMING`，malformed env fail closed，且不得繼承generic Gateway／Telegram streaming。
- `[IMPLEMENTED — automated]` Standalone只在有效hello明確具備send／edit／delete ACK、additive target、bot-owned edit／delete及placeholder支援後選擇`StreamingMode::Edit`；Unified使用相同語意。
- `[IMPLEMENTED — automated]` 每turn最多一個placeholder，POST ACK必須回真實activity ID；1.5秒changed-content coalescing、同內容失敗不重送、連續3次失敗停止cosmetic PUT，final前abort＋join edit task。
- `[IMPLEMENTED — automated]` Final PUT `Delivered`後才送ordered overflow；`Rejected`可進入DELETE＋單次fresh POST recovery；POST／PUT／DELETE `Unknown`不得retry、DELETE或fresh-send，且兩條router warning路徑都會抑制額外activity。
- `[IMPLEMENTED — automated]` Processing status、per-event queued receipts及content placeholder維持獨立lifecycle；explicit quote仍是刻意的新activity路徑，並只在完整quoted delivery後刪除placeholder。
- `[LIVE VERIFIED 2026-08-08 — Personal progressive success／coexistence]` Clean `31999aa` Claude Core搭配既有`e6aefb7` Gateway完成rolling驗證。一則read-only-tool prompt建立一個processing activity與一個real content placeholder；Gateway記錄1次reaction add、2次POST、18次PUT及1次status DELETE，沒有額外final POST或failure。Operator觀察到同一則標示`Edited`的content activity承載tool result、完整答案及`PR7-PERSONAL-OK`；status完成後消失且queued `👀`保留。主要content更新間隔約1.95–2.06秒。
- `[LIVE VERIFIED 2026-08-08 — Personal single overflow]` 一則long-form prompt產生一個progressive placeholder及恰好一個overflow activity；Gateway記錄1次reaction add、3次POST、53次PUT及1次status DELETE，final transport為`PUT → PUT → POST → DELETE`，無Rejected／Unknown／failure／warning／429或reaction remove。Operator確認第一則`Edited` activity依序承載`[01]`–`[15]`，第二則承載`[16]`–`[22]`及`PR7-OVERFLOW-OK`，無缺漏、重複或亂序；status清除且`👀`保留。兩次turn結束後Core／Gateway皆healthy且Core WebSocket consumer維持1。
- `[LIVE VERIFIED 2026-08-08 — Personal multiple overflow]` 一則36段long-form prompt產生一個progressive placeholder及3個sequential overflow activities；Gateway記錄1次reaction add、5次POST、110次PUT及1次status DELETE，5個real activity ID皆成功記錄，final transport為`PUT → PUT → POST → POST → POST → DELETE`，且107／109個相鄰aggregate edit interval落在1.5–3秒。無Rejected／Unknown／failure／warning／429或reaction remove。Operator明確確認恰好4則content activities依序涵蓋`[01]`–`[36]`，無缺漏、重複或亂序，最後為`PR7-MULTI-OVERFLOW-OK`；status清除、`👀`保留，Core／Gateway維持healthy且Core WebSocket consumer為1。
- `[LIVE VERIFIED 2026-08-08 — Personal Gateway restart／fresh-route recovery]` 一則streaming turn在processing POST、placeholder POST及28次PUT後刻意restart既有Gateway container。Restart後超過1分鐘沒有任何write command、新activity ID、fresh answer或warning activity；operator確認processing與停在`[14]`中途的edited placeholder按non-durable契約成為orphan，`PR7-ROUTE-EXPIRY-OK`未出現在bot response，無duplicate／warning且`👀`保留。Gateway恢復healthy且只有1個Core WebSocket consumer；compose／config hash未變。Restart後一則全新event記錄1次reaction add、2次POST、2次PUT及1次status DELETE，無failure，operator確認只收到`PR7-POST-RESTART-OK`、新status清除、新`👀`保留且舊orphans不變。此證據只關閉restart orphan、no-post-restart-write及fresh-route recovery；因restart後沒有write command，不代表Rejected／Unknown或resumed-finalization route-expiry path已驗證。
- `[LIVE VERIFIED 2026-08-08 — Personal reaction progress／streaming]` 關閉processing-message backend後，隔離的最新turn記錄7次reaction add、4次remove、1次content POST、4次content PUT及0次DELETE，無warning／error／Rejected／Unknown／delivery failure／429。Operator確認永久`👀`、暫態status reactions、`🆗`加mood，以及同一則`Edited` activity內的`REACTION-PROGRESS-OK`，且沒有`Processing…` activity。該rollout window共有2個admitted events，因此計數只歸屬後一個隔離turn。
- `[LIVE VERIFIED 2026-08-08 — Personal explicit reply]` Baseline後恰好一個新event記錄4次reaction add、1次remove、2次POST、1次placeholder PUT及1次placeholder DELETE；順序為placeholder POST → cosmetic PUT → quoted final POST → placeholder DELETE，無quote-target fallback、Rejected／Unknown／warning／delivery failure／429。Operator確認只留下`PR7-EXPLICIT-REPLY-OK`，placeholder消失，無duplicate或processing activity；Personal client仍將官方reply transport呈現為plain message而無visual quote chrome。
- `[LIVE VERIFIED 2026-08-08 — Personal route-expired Rejected recovery]` Explicit cleanup後只recreate Gateway並暫設2秒route TTL；恰好一個no-tool turn在+1.102秒建立real placeholder。Gateway於+3.039、+4.542及+6.045秒回覆cosmetic PUT `Rejected / target_origin_not_found`，並於+50.353秒對final PUT、+50.354秒對recovery DELETE回覆相同Rejected；+50.355秒的單次fresh-answer POST與+50.357秒的router-warning POST皆回`Rejected / route_not_found`。TTL後實際Microsoft write為0，無Unknown／429／no-consumer；operator確認bot側只留下`...` orphan，`PR7-ROUTE-EXPIRED-TYPED-OK`、fresh answer、duplicate、warning activity及completion reactions皆不存在。`.env`隨後byte-exact還原為預設3600秒，只recreate Gateway，Core／Tunnel不變且Core WebSocket consumer維持1。
- `[LIVE VERIFIED 2026-08-09 — Personal final-content ACK-loss Unknown]` Bridge-only WebSocket proxy在不記錄token、request ID、channel ID或content的前提下，正常轉送marker-bearing PUT並只丟棄其ACK；client／Gateway hello確認單一supported consumer。恰好一個event在+6.049秒建立placeholder並完成13次content edit；target edit於+35.956秒被觀察、Microsoft PUT於+35.959秒完成，對應`Delivered` ACK於+36.846秒被丟棄。其後proxy及Gateway皆確認content command／transport為0，沒有retry PUT、DELETE、fresh-send或warning-send，亦無content rejection／429／no-consumer／reconnect。Operator確認恰好一則`Edited` bot activity完整包含`[01]`–`[06]`及`PR7-UNKNOWN-ACK-DROP-OK`，無duplicate、fresh answer、warning activity或額外placeholder。Config隨後byte-exact還原，proxy／backup刪除，Core恢復direct connection且Core／Gateway healthy、consumer為1；同turn的4次stall `unsupported_reaction`已由後續mapping rollout live驗證關閉，且不影響content PASS。
- `[LIVE VERIFIED 2026-08-09 — Personal placeholder-POST ACK-loss Unknown]` Bridge-only WebSocket proxy只辨識Core固定placeholder payload並以process-wide claim確保最多丟棄一次ACK；不持久化token、request ID、channel ID或content，client／Gateway hello確認單一supported consumer。恰好一個no-tool event於+6.625秒送出target placeholder command，Microsoft content POST於+6.688秒完成，對應`Delivered` ACK於+7.409秒被丟棄。其後105.810秒內恰好只有該次content POST，沒有PUT、DELETE、第二次placeholder、fresh-send或warning-send；5個post-target reaction commands維持獨立，且無content／reaction rejection、429、no-consumer、reconnect或process error。Operator截圖確認bot側只有一則呈現為`...`的placeholder，指定final未出現在bot activity，無duplicate、warning或額外placeholder，暫態reaction清除後只保留`👀 + 😱`。Config隨後byte-exact還原，只recreate Core；Gateway／Tunnel不變，proxy／backup刪除，Core／Gateway healthy且direct consumer恢復為1。
- `[LIVE PENDING]` Recovery DELETE／POST、explicit reply及overflow的其他`Unknown` branches、其他cleanup failure、預設TTL附近的long-running turn及可觀察的`429 Retry-After`仍open。groupChat與Team channel root／reply缺環境時維持`SKIPPED`；未觸發429為`NOT OBSERVED`。
- 決策、rolling compatibility、ambiguity recovery及acceptance criteria見 [Teams progressive edit response ADR](adr/teams-progressive-response.md)。

#### PR 8 — Graph-free inbound attachments

- `[IMPLEMENTED — automated]` Metadata-first opaque reference、trust-before-fetch、strict manual-redirect download、bounded Standalone／Unified base64 envelope、single-consumer capability gate及mode parity已有regression coverage。
- `[LIVE VERIFIED 2026-08-10 — Personal inline image with text]` Canonical `9bf9d7f` Core與Gateway皆啟用attachment ingress；一個operator-approved Personal activity只產生1次post-gate `materialize_attachment`、1次content send及1次content edit，另有4次reaction add與1次remove。沒有attachment／write／hello／topology／reconnect／process error，180秒window後亦無late operation。Operator UI證據確認恰好一則`Edited` bot activity回覆圖片中才出現的預期碼，無duplicate／warning，且queued `👀`保留；截圖未存入repository或memory。
- `[LIVE VERIFIED 2026-08-10 — Personal attachment-only inline image]` 第二個operator-approved Personal activity只有一張pasted inline PNG，沒有text或caption；transport再次只有1次post-gate materialization、1次content send、1次content edit、4次reaction add及1次remove，且180秒window後無late operation或error。Operator UI證據確認恰好一則`Edited` bot activity回覆圖片內的預期碼，無duplicate／warning且queued `👀`保留；截圖未存入repository或memory。
- `[NOT OBSERVED 2026-08-10]` 兩個turn皆未emit Core `batch dispatched` info record；此log-only signal不取代已分離的transport與UI證據。
- `[LIVE PENDING]` Personal paperclip image／UTF-8 text須另行批准`supportsFiles = true` profile；rejected metadata及default-off仍open。GroupChat與Team channel inline image缺環境，維持`SKIPPED`。
- 決策、rolling compatibility及acceptance criteria見 [Teams metadata-first attachment ingress ADR](adr/teams-attachment-ingress.md)。

#### PR 9 — Teams formatting 與長訊息

- `[IMPLEMENTED — automated]` Standalone及可用的Unified Teams adapter改以
  Microsoft建議的80,000 UTF-16-byte text budget；old Gateway、no-hello及
  unavailable Unified仍維持4,096-character fallback。
- `[IMPLEMENTED — automated]` Exact budget-aware split保留valid UTF-8、
  grapheme、newline／whitespace preference、language-tagged code fence及chunk
  order；無法容納單一scalar時在final-content write前fail closed。
- `[IMPLEMENTED — automated]` Required-ACK send-once／reply／progressive
  overflow／recovery於第一個非Delivered outcome停止，以bounded sanitized
  count回報partial delivery；POST `Unknown`不retry、cleanup、fresh-send或
  warning-send。
- `[IMPLEMENTED — automated]` Teams維持`textFormat = markdown`；text-only
  table先套用既有code／bullets fallback再split，`off`仍是明確operator bypass；
  Adaptive Cards另案。
- `[LIVE VERIFIED 2026-08-11 — Personal table fallback]` 一個operator-approved
  Personal event只產生一則bot activity；transport為一個content POST及兩個PUT，
  無DELETE、duplicate、Rejected、Unknown或warning。Operator截圖確認Teams將
  `Name／Value`、`alpha／1`及`beta／2`依序顯示為aligned fenced-code fallback，
  而非native table；永久queued `👀`保留，截圖未存入repository或memory。
- `[LIVE VERIFIED 2026-08-11 — Personal deterministic long fenced code]`
  Temporary offline ACP fixture在canonical OpenAB binary hash不變的Core image中
  產生82,020 UTF-16-byte response。Transport依序為placeholder POST、final PUT及
  兩個overflow POST；Teams UI顯示三個平衡code-block activities，ASCII body、
  `你🙂`尾端及begin／middle／end markers順序正確，無DELETE、duplicate、
  Rejected、Unknown或delivery failure，永久`👀`保留。
- `[LIVE VERIFIED 2026-08-12 — Personal intermediate overflow ACK-loss Unknown]`
  Process-wide one-shot private-bridge proxy只匹配第二個marker-bearing overflow
  POST。Microsoft已Delivered該target chunk，但對Core的Delivered ACK被單次丟棄；
  transport只有placeholder POST、final PUT及target POST，target後content command
  為0，沒有suffix POST、retry、DELETE、cleanup或warning。Operator截圖確認UI只
  有delivered prefix及`PR9-ACK-DROP-TARGET`，`PR9-ACK-SUFFIX-MUST-NOT-APPEAR`
  與`PR9-ACK-END`均不存在，無duplicate且永久`👀`保留。其後config byte-exact
  還原、只recreate Core，Gateway／Tunnel未重建，direct consumer恢復為1且proxy
  artifacts為0。Runtime `RUST_LOG`未啟用Core info／warn，因此Unknown及
  `batch dispatched` log markers為`NOT OBSERVED`；proxy、required-ACK timeout、
  zero post-target content及UI證據共同關閉此分支。
- `[LIVE VERIFIED 2026-08-12 — Personal explicit intermediate Rejected]`
  Canonical OpenAB binary搭配offline deterministic fixture產生239,964
  UTF-16-byte ASCII／BMP／emoji response。Core先建立4個budget-compliant content
  chunks；transport為placeholder POST、final PUT、第一個overflow POST、被Microsoft
  以`message_too_large`拒絕的第二個overflow POST，以及既有單一Rejected warning
  POST。UI顯示ASCII begin／end、永久`👀`及`delivered 2 of 4 chunks; stopped at
  chunk 2` warning；BMP／emoji end markers未出現。592秒quiet window內無後續chunk、
  retry、DELETE或cleanup。這完成explicit Rejected及partial-delivery live gate。
- `[FOLLOW-UP — accepted headroom risk]` 純BMP／純emoji近80,000-byte成功送達仍未
  live證明；exact single-unit accounting已有automated coverage。Frozen contract明確
  接受80,000-byte activity仍可能413，並要求direct 413後再評估headroom，因此不把
  這兩個成功邊界擴成PR 9 blocker。GroupChat與Team channel缺環境時維持`SKIPPED`。
  兩次模型生成的long fixture被agent拒絕，均未計入acceptance。
- 決策、frozen Review Contract及acceptance criteria見
  [Teams budget-aware formatting and ordered long messages ADR](adr/teams-formatting-and-long-messages.md)。

#### PR 10 — Text command parity

- `[IMPLEMENTED — automated]` `/models`、`/agents`、`/cancel`、`/reset`、
  `/cancel-all`、`/usage`及既有`/model`／`/agent`相容形式共用platform-neutral
  parser、semantic service與bounded result；Discord保留ephemeral select／embed，
  Teams使用ordinary text activity。
- `[IMPLEMENTED — automated]` Gateway只在structural、typed L2、L3及authenticated
  recipient-mention cleanup後攔截command，且早於attachment materialization、dispatcher、
  reaction、processing與progressive lifecycle；unknown slash text仍交給ACP。
- `[IMPLEMENTED — automated]` `/usage`只允許Discord ephemeral interaction或具valid
  typed Personal privacy proof的Teams event。GroupChat、channel及old untyped event在backend
  query前fail closed；usage與option值不寫入command logs。
- `[IMPLEMENTED — automated]` Standalone reader以tracked bounded task執行command並繼續
  dispatch required ACK；response透過outcome-aware adapter單次寫入，Delivered／Rejected／
  Unknown皆不retry。Unified呼叫相同helper，wire protocol與capability不變。
- `[IMPLEMENTED — automated]` Discord六個native commands及config components先通過bot、
  DM／channel／thread、inline user allowlist及shared L3 admission，再使用相同service；
  stale／forged config ID/value在ACP mutation前拒絕。
- `[IMPLEMENTED — automated]` Offline schema-validated manifest v1.25範例使用classic
  `bots[].commandLists[]`：Personal列六項，Team／groupChat省略`/usage`；未加入targeted
  message、Graph、RSC、delegated、Adaptive Card或新permission。Tenant package仍未安裝。
- `[LIVE VERIFIED 2026-08-19 — Personal query commands／compatibility／agent bypass]`
  `/models`、`/agents`、`/model list`及`/agent list`各產生一則ordinary command
  response；UI分別顯示5個model或6個agent option且恰有一個current marker。各isolated
  window皆無content mutation、command reaction、agent spawn、session creation、
  attachment materialization、`Rejected`、`Unknown`或node-process增加。
- `[LIVE VERIFIED 2026-08-19 — typed Personal usage]` `/usage`先以canonical Claude
  backend驗證authenticated typed Personal privacy gate及bounded unsupported branch；未顯示、
  記錄或保存真實usage value，也未進入agent。之後以canonical Core binary hash不變、只含
  synthetic data的deterministic supported-backend fixture完成success branch。Setup event為
  1次content send、1次final mutation及5次reaction；content-free audit記錄initialize、
  session-new及prompt各1次。隔離的`/usage`只有1次backend query及1次ordinary content
  send，prompt／session／node delta皆為0，且無mutation、reaction、attachment
  materialization、`Rejected`或`Unknown`。UI為1則user activity及1則bot activity，包含
  usage heading、單一bounded breakdown、progress indicator及billing reset，無duplicate或
  warning；顯示值及原地檢視的screenshot未保存。Fixture測試後只recreate Core並byte-exact
  還原compose／environment／config；Gateway／Tunnel不變，health、restart 0、equal
  non-empty tokens、direct consumer 1、ACP process 0及60秒zero-event／zero-write soak通過。
- `[LIVE VERIFIED 2026-08-19 — session controls]` `/reset`移除active session並使ACP
  process由1降為0。後續two-event probe在active turn首個progress mutation後0.933秒送入
  `/cancel`；UI只保留partial response及單一cancel acknowledgement，0.500秒後完成最後
  mutation，接續30秒無write，session仍保留。
- `[LIVE VERIFIED 2026-08-19 — buffered cancel-all]` Deployed default `per-message` mode
  的buffer capacity為1。Corrected three-event probe使sentinel pending 6.158秒；
  `/cancel-all`明確回報cancel及buffer cleared，sentinel無bot response或late execution，
  後續30秒quiescence通過。先前等待sentinel `👀`的attempt因message已dequeue而標為
  `NOT EXERCISED`，不計為產品證據或failure。
- `[LIVE OBSERVABILITY 2026-08-19]` 成功probe期間service皆healthy、restart為0、direct
  Core consumer為1，且無duplicate command response。Runtime filter隱藏content-free
  `gateway command completed` marker，因此維持`NOT OBSERVED`；transport ordering、
  process count、required-ACK outcome及原地UI判定共同構成證據。截圖、message body、
  usage value及sender／conversation／activity identifier均未寫入repository或memory。
- `[SKIPPED — unavailable environment]` Personal依設計不要求mention；authenticated
  structured recipient-mention cleanup須在GroupChat或Team channel驗證。兩者環境與approved
  tenant package upgrade皆不可用，因此mention routing、command-menu discovery及Personal
  六項對Team／groupChat五項的scope separation維持`SKIPPED`，不得推論為PASS。
- `/remind`、`/auth`、`/export`、Adaptive Cards、`invoke`、targeted messages、Graph、
  RSC及delegated token皆另案。Frozen contract見
  [Teams text command parity ADR](adr/teams-text-command-parity.md)。

### Milestone 2 — Proactive messaging

#### PR 11 — Trusted persistent conversation registry

- `[FROZEN — PR11-RC0]` [ADR](adr/teams-trusted-persistent-conversation-registry.md)
  由owner於2026-08-19批准；reviewed head為`30a0f28552bc458773aa0938ea1f908e57881653`，
  contract SHA-256為`1b187356bc36d10b5f1721e17ca2bc96ab905a5100d348d08907d0675fda01b4`。
  Persistence採explicit path opt-in；Core只在structural、typed L2及L3 Allow後，以origin event
  correlation要求Gateway promotion，`serviceUrl`與persistent reference仍不離開Gateway。
- `[IMPLEMENTED — automated]` Explicit path缺省時無file access或capability。啟用後Gateway
  使用完整app／tenant／Bot Framework channel／conversation composite key、versioned bounded
  atomic JSON、16 MiB cap、active／disabled／revoked state、TTL／capacity及Unix
  `0600`／`0700`；unsafe path、symlink、corrupt／unknown／oversized store皆fail closed。
- `[IMPLEMENTED — automated]` Core只在structural、typed L2及L3 Allow後送出不含
  `serviceUrl`的correlated `register_conversation`。Standalone required response不阻塞reader，
  Unified使用相同Gateway handler；old peer、unsupported topology、expired／cross-scope route
  不寫檔且不retry。Authenticated tenant-allowed uninstall removal只revoke既有record。
- `[LIVE FAILURE → FIXED 2026-08-20 — Standalone ordering]` 第一個bounded Personal
  command probe雖建立generation-1 active record且只有1次registration與1次content write，
  但transport為content write先於registration request，因此明確判為FAIL並自動rollback。
  Fix `5daf151123176eeda547b9de6decfa06def517fd`將所有Standalone Teams event移至reader外
  的tracked processor，先await correlated registration再執行command，並reap completed task；
  blocking regression test及完整automated matrix重新通過。
- `[LIVE VERIFIED 2026-08-20 — Personal promotion／refresh／restart persistence]` Core-first
  fix rollout後，Gateway-only recreate先載回generation-1 active record。下一則獨立authenticated
  Personal command順序為trusted inbound、registration request、registry commit、content request、
  content write；refresh與content write各1，mutation、reaction、task failure、agent process、
  `Rejected`、`Unknown`及socket error皆為0。Sanitized inspection確認closed schema、完整composite
  key、active 1、generation 2、file `0600`、directory `0700`、Gateway-local endpoint valid且無
  forbidden fields。UI只有1則user activity及1則command response，無duplicate、placeholder或
  extra activity；screenshot與顯示文字只原地檢視、未保存。最後再只recreate Gateway並載回同一
  generation-2 active record；Core／Tunnel不變、restart 0、direct consumer 1、tokens一致且30秒
  zero-event／zero-write soak通過。Accepted deployment維持啟用，base compose／environment／
  config byte-identical。GroupChat／channel、uninstall及blocked-403 live cases維持`SKIPPED`。
- Proactive send、Teams cron／reminder、Graph install、durable inbox、persistent ownership及
  multi-replica store仍非PR 11 scope。

#### PR 12 — Teams operator cron

- `[IMPLEMENTED — PR12-RC0]` [ADR](adr/teams-operator-cron-delivery.md)由owner於
  2026-08-20批准；reviewed head為`a0e56f805a5b7135726fbf7fbba38d3967257917`，contract
  SHA-256為`2ddb1d5e3fe47756e3605636ef19420b87986ca539cfe034820cdf9ec3f30ae7`。只讓
  operator-owned baseline `[[cron.jobs]]`以完整tenant／conversation identity選取PR 11
  active、non-expired record；Gateway補上configured app與`msteams` channel identity，
  `serviceUrl`及stored reference不離開Gateway。
- 新的persistent-send capability與additive target必須在old peer、registry disabled、
  unsupported topology、missing／expired／disabled／revoked／mismatched route時，於HTTP、
  session及ACP之前fail closed。Standalone使用同一WebSocket的reconnect-aware adapter proxy，
  不建立第二個broadcast consumer；Unified套用相同lookup與delivery semantics。
- Teams cron不建立Discord-style child thread；第一個real-ID trigger Delivered後才啟動agent。
  Delivered清除先前單次forbidden count，只有連續兩次exact
  `MessageWritesBlocked`／`BotNotInConversationRoster`才disable；其他Rejected與Unknown不改
  registry且不得blind retry。
- Agent-writable hot-reload `cronjob.toml`在PR 12明確拒絕Teams。`/remind`與user-created
  schedule須另案綁定initiating user／scope並於執行前重新驗證，不得借用operator cron authority。
- Contract已freeze；source commit `bc2aecc15330af9194f5cce5ca2305d2757606e8`、
  Core／Gateway／Unified automated coverage及文件均已完成。
- `[LIVE VERIFIED 2026-08-20 — Personal operator cron]` Clean-context Core-first rollout先讓
  新Core與PR 11 Gateway執行1個bounded tick，缺persistent-send capability時在wire、session及
  ACP前fail closed，write與agent spawn皆為0。升級Gateway並做Gateway-only restart後，同一
  generation-20 active registry載入兩次，Core／Tunnel不重建、direct consumer維持1。
  Temporary operator job只fire 1次，依required-ACK control flow完成trigger Delivered、1次
  agent spawn／session resume及response，共2個content writes；inbound、capability rejection、
  trigger failure、cron error及blind retry皆為0。5個status reactions與1個bot-owned mutation
  未增加content activity。UI只有1個scheduled trigger及1個agent response，無duplicate、
  placeholder或extra activity；1個Edited marker及1個visible status reaction與transport一致。
  Snapshot與顯示文字只原地檢視、未保存。Temporary config已byte-exact恢復，record仍active 1、
  forbidden count 0；Core／Gateway healthy、restart 0、tokens一致、direct consumer 1且final
  20秒zero-event／zero-write soak通過。Sanitized evidence SHA-256為
  `ec78af676b187bc62d3a16c5a6d1857a6284fe3a91df5e68f2f8e0adc3e0193e`。
- Proactive install／conversation creation、Graph、catch-up、durable outbox、registry CRUD、
  media/card scheduled payload、GroupChat／channel UI、destructive uninstall、blocked-403、
  TTL-boundary及token rotation皆非本次live scope或維持`SKIPPED`。

### Enterprise rollout

每個 RSC／Graph Epic 單獨上線，不與 bot-only release綁定。不得在基本 manifest 中預先要求未使用的權限。

## 19. 舊分支移植策略

可移植：

- Event／activity dual-index correlation測試。
- Concurrent turns測試。
- URL path percent encoding。
- 成功 response缺 ID時拒絕。
- Token／JWKS single-flight。
- Bounded streamed download。
- Strict UTF-8。
- Stale quote fallback。
- Final failure不被 done status覆蓋。

不可直接沿用：

- Trust前建立 placeholder。
- Trust前下載 attachment。
- Status永遠開啟。
- Activity ID全域 dedupe。
- 單一巨型 Teams adapter。
- 只支援舊 Standalone gateway架構。
- 將 POST timeout當成可安全重送。

## 20. 驗收與測試

### 20.1 Automated tests

每個相關 PR 至少覆蓋：

- Success／rejection／unknown outcome。
- JWT、tenant、scope、identity denial。
- Duplicate與 concurrent duplicate。
- Publish failure不留下 dedupe tombstone。
- No consumer／broadcast lag observability。
- Concurrent conversations。
- Same-conversation ordering。
- Route missing／expired／evicted。
- Cross-tenant／cross-conversation target rejection。
- Bot-own edit／delete enforcement。
- Opt-in reaction add／remove、emoji-ID mapping、scope rejection與 disabled no-op。
- 4xx／5xx／429／timeout／disconnect。
- OAuth／JWKS single-flight。
- URL encoding與 SSRF regression。
- Unified／Standalone parity。
- Old／new Core-Gateway compatibility matrix。
- Config defaults與 env fallback。
- Platform schema conformance。

測試層級：

- Pure DTO／key／state-machine unit tests。
- Mock Bot Connector、OAuth、OpenID metadata與 JWKS HTTP tests。
- Gateway WebSocket protocol integration tests。
- Unified in-process contract tests。
- Trust-before-side-effect tests。
- Capability negotiation tests。

### 20.2 Live Microsoft 365 tenant matrix

M0 release前需驗證：

- Personal chat普通send與explicit quote（皆已在Personal驗證；官方explicit-reply transport仍呈現plain message）。
- Group chat普通 send與 mention。
- Team channel root post。
- Team channel reply to root／reply。
- Bot send／update／delete own activity（Personal已驗證；groupChat／channel仍待環境）。
- Opt-in bot reaction add／remove於 personal、groupChat與channel inbound activity（Personal已驗證；groupChat／channel仍待環境）。
- Bot-only attachments：Personal inline image、text-plus-attachment及attachment-only已驗證；Personal paperclip image／UTF-8 text、rejected metadata及default-off仍待驗證，groupChat／channel inline image維持`SKIPPED`。
- PR 10 text commands：Personal六個canonical commands、`/model list`、`/agent list`、in-flight `/cancel`、buffered `/cancel-all`及supported-backend `/usage`已驗證；menu／structured mention／GroupChat／Team channel維持`SKIPPED`。
- PR 11 persistent registry：Personal post-trust refresh ordering、generation-1與generation-2 Gateway-only reload、mode `0600`／`0700`及single-response UI已驗證；GroupChat／channel／uninstall／blocked-403維持`SKIPPED`。
- Reaction每秒兩次限制與 `429 Retry-After`。
- Empty或 malformed activity ID。
- Token refresh與 key rotation。
- Bounded route-expiry resumed finalization（Personal已以暫時2秒TTL驗證explicit Rejected chain；預設3600秒附近的long-running turn仍待驗證）。
- `429 Retry-After`。
- App uninstall／reinstall。
- Webhook retry與 duplicate activity ID（Personal no-consumer 503 retry已驗證；post-accept duplicate仍待 live evidence）。
- Manifest upgrade。

Enterprise Epic另外驗證 consent、RSC revoke、history boundary與 Selected permission。

### 20.3 Build verification

依 repository 規範執行：

```bash
cargo fmt --all -- --check
cargo check --workspace --all-features --all-targets
cargo clippy --workspace -- -D warnings
cargo test --workspace
```

Teams 開發迴圈可先跑：

```bash
cargo test -p openab-gateway adapters::teams
```

涉及 Helm 時另執行：

```bash
helm template test charts/openab
helm template test charts/openab --set agents.kiro.enabled=false
```

截至 2026-08-06 的 unrelated baseline blockers：

- `cargo fmt --all -- --check` 會回報 36 個既有 Rust 檔案需要重新格式化。
- macOS 上原始 `cargo test --workspace` 會因 `resolve_exec_nonzero_exit` 硬編碼 `/bin/false` 而失敗；`/usr/bin/false` 存在。
- 預設 `helm template test charts/openab` 會因預設 Kiro 啟用但沒有 `configToml` 而失敗。

Teams PR 不得隱藏或誤歸因上述結果；合併前應修復 baseline，或依 [Review Contract](review-contract.md) 明確記錄 maintainer 核准的既有例外。每個 PR 仍須附上 frozen acceptance criteria。

## 21. Source of truth 與 freshness

Action-driving code sources：

- `crates/openab-gateway/src/adapters/teams.rs`
- `crates/openab-gateway/src/schema.rs`
- `crates/openab-gateway/src/lib.rs`
- `crates/openab-core/src/gateway.rs`
- `crates/openab-core/src/adapter.rs`
- `crates/openab-core/src/dispatch.rs`
- `crates/openab-core/src/config.rs`
- `src/unified_adapter.rs`
- `src/main.rs`
- `docs/platforms/schema/teams.toml`

Microsoft protocol sources：

- [Bot Framework REST Connector API](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-connector-api-reference?view=azure-bot-service-4.0)
- [Bot Connector authentication](https://learn.microsoft.com/azure/bot-service/rest-api/bot-framework-rest-connector-authentication?view=azure-bot-service-4.0)
- [Teams channel and group conversations](https://learn.microsoft.com/microsoftteams/platform/bots/how-to/conversations/channel-and-group-conversations)
- [Update and delete bot messages](https://learn.microsoft.com/microsoftteams/platform/bots/how-to/update-and-delete-bot-messages)

文件失效條件：

- 上述程式檔、Gateway schema、Teams platform schema或相關 Microsoft API contract改變。
- Unified／Standalone deployment topology改變。
- Microsoft commercial cloud Bot Connector endpoint或 Teams app manifest能力改變。

重新驗證程序：

1. 將 `程式碼基準` 更新為檢視 commit。
2. 重新跑第 20.3 節命令。
3. 重新執行第 20.2 節受影響的 live tenant cases。
4. 更新所有 `[UNVERIFIED]` 與重新驗證時新增的 assumption。
5. 同步更新 Teams platform schema與 setup／enterprise文件。

## 22. 第一個交付

第一個 implementation batch：

1. PR 0：protocol／capability foundation。
2. PR 1A：fail-closed command dispatch。
3. PR 1B：Bot Connector transport hardening。

PR 0、PR 1A、PR 1B、PR 2、PR 3、PR 4 與 opt-in reaction preview 的 automated implementation 已建立 stacked branches。PR 3／PR 4／reaction preview 在完成與上線前仍必須通過 D3 reply-chain、send／update／delete及 reaction live-tenant matrix；自動化 mock 與 protocol tests 不得取代此 gate。
