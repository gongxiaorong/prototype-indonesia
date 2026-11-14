---
name: rto-mobile-adaptation
overview: 按平台端 RTO 一/二期规则，为 C 端用户 App 与 B 端商户移动端补齐「以租代购」业务模式：数据与枚举、双端订单列表/详情、两套费用明细、自助买断、四组消息推送、资产关联用户、门店分期配置与统一词表。
todos:
  - id: rto-core
    content: 扩展共享数据模型：businessMode、totalPeriods、periodRent、installmentBills、buyout 状态与派生函数，新增 2 条 RTO 演示订单
    status: completed
  - id: rto-i18n
    content: 补齐两端五语文案：业务模式、已买断、账期表头、履约状态、买断流程、四组消息事件，并重新打包
    status: completed
    dependencies:
      - rto-core
  - id: user-plan-list
    content: C 端方案页与确认页按业务模式切换价格，RTO 展示每期租金/押金/总期数；订单列表加业务模式标签
    status: completed
    dependencies:
      - rto-core
      - rto-i18n
  - id: user-detail-buyout
    content: C 端订单详情：已租 x/N、下期应付、履约状态、买断时间、隐藏续租，实现自助买断弹窗与作废流程
    status: completed
    dependencies:
      - user-plan-list
  - id: user-fee
    content: C 端费用明细按 RTO 切换两套列，资金汇总/明细分段，作废账期灰化且不可支付，退款按单期展示
    status: completed
    dependencies:
      - user-detail-buyout
  - id: mc-order
    content: B 端订单列表与详情：业务模式、已买断、用户信息列名、终止分期按钮、隐藏自动续租、RTO 费用卡
    status: completed
    dependencies:
      - rto-core
      - rto-i18n
  - id: mc-fee-assets
    content: B 端费用明细两套列与账期改价/退款入口；资产列表与详情补关联用户两行链接、关联订单、已买断状态
    status: completed
    dependencies:
      - mc-order
  - id: mc-notify-config
    content: 消息推送改四组 10 事件并校验分组渠道，订单配置新增以租代购分期配置，用户端消息分组同步四组
    status: completed
    dependencies:
      - rto-core
      - rto-i18n
  - id: verify-doc
    content: Playwright 双端走查 RTO 全链路，同步 notify-events-timing.md 与词表，输出改动文件/已对齐项/待确认项三清单
    status: completed
    dependencies:
      - user-fee
      - mc-fee-assets
      - mc-notify-config
---

## 产品概述

按平台端 RTO（以租代购）一期 `a526bdf` 与二期 `3193706` 的规则，为租车移动端（C 端用户 App + B 端商户移动端）补齐以租代购业务模式：方案展示、订单列表/详情、两套费用明细、自助买断、四组消息推送、资产关联用户与门店分期配置。术语严格遵循交接文档第 4 节统一词表，不新增仅后台具备的能力。

## 核心功能

- **以租代购方案展示**：方案/商品页与确认页区分 `租赁` / `以租代购`，RTO 展示每期租金、押金、总期数 N，期租金不得显示为租赁单价
- **订单列表与详情**：展示业务模式标签；完整支持 `已买断` 状态；RTO 显示 `已租 x / N 期`、下期应付金额与到期日、逾期标记、履约状态（正常/逾期）
- **账期明细**：RTO 费用明细按期展示 `第 k/N 期`、账期区间、应付金额、支付状态、履约状态；卡片分「资金汇总」「资金明细」两段；退款入口落在单个账期、不跨期混排
- **自助买断（仅 C 端）**：入口按门店「允许用户自助买断」显隐；弹窗展示买断价（剩余未出账期数 × 期租金）；确认后订单转「已买断」，剩余账期置「已作废 / 不可支付」
- **续租边界**：RTO 订单不出现续租入口、自动续租开关与续租页签；续租能力只保留在纯租赁
- **B 端终止分期**：RTO 订单操作按钮由「结束订单」改为「终止分期」，复用同一弹窗与流程
- **消息推送四组**：`订单状态` / `订单续租` / `订单账期` / `费用与退款` 共 10 个事件，支持分组级渠道设置
- **资产与配置**：资产列表「关联用户」为账号 + 手机号两行可点链接；资产详情仅「租用中」显示「关联订单」；已买断资产运营状态为「已买断」；门店订单配置新增以租代购分期配置

## 视觉与交互要点

沿用现有设计体系（`kv-card` / `kv-row` / `form-field` / `confirm-dialog` / `od-*` 卡片），不引入新风格。业务模式用胶囊标签区分（租赁中性色、以租代购金色系）；`已买断` 与 `逾期` 分别用金色、红色状态文字；作废账期整行降饱和并附「已作废」标记，操作按钮不可点。

## 技术选型

沿用现有单文件原型技术栈，不引入新依赖：

| 层 | 现状 | 本次用法 |
| --- | --- | --- |
| 视图 | Vue 3（CDN 生产版）+ in-DOM 模板 | 继续在 `index.html` 内扩展，遵守模板铁律（kebab-case、显式闭合、单根、指令值必须是函数） |
| 样式 | UnoCSS 运行时 + `layer-*` 静态 token | 复用 `.kv-*` / `.ff-*` / `.od-*` / `.conf-*`，RTO 标签沿用现有胶囊类 |
| 数据 | 单份 `orders` ref（双端共享）+ `initI18nData()` 生成 | 在共享层扩展字段，两端共用同一套派生逻辑 |
| 文案 | `locales/rent-user`、`locales/rent-merchant` 各 5 语 + `scripts/i18n_bundle.mjs` | 先改 `zh-CN` 再同步 `zh-HK/en/id/th`，脚本打包并校验五语 key 集合一致 |


## 实现方案

### 1. 数据模型（兼容式扩展，不改存量订单）

在共享作用域定义 RTO 常量与工具，订单对象按需带字段；老订单无 `businessMode` 一律视为 `lease`，因此现有 60 条演示订单与全部既有筛选/统计不受影响。

- 订单新增：`businessMode('lease'|'rentToOwn')`、`totalPeriods`、`periodRent`、`buyoutTime`
- 账期新增：`installmentBills[]`，每条含 `billNo / periodNo / periodCount / startTime / endTime / dueDate / rentAmount / payStatus('待支付'|'已支付') / performanceStatus('正常'|'逾期') / overdueDays / payTime / payChannel / voided`
- 第 1 期由订单自身承载（`amount` 为期租金、`deposit` 为首期押金），`installmentBills` 只存第 2..N 期，避免双份数据；`第 k/N 期` 文案由 `periodNo/periodCount` 生成
- 状态新增 `buyout`，并同步三处映射：`ORDER_ST_COLOR`、`ORDER_ST_I18N`、双端 `statusRank`（顺序 created→pickup→progress→return→overdue→breach→complete→buyout→cancelled）
- 颜色：`buyout` 用金色 `#B8860B`（与后台 gold 语义一致，移动端按现有 13px 状态文字承载）

派生函数（共享，纯函数、无副作用）：

- `isRto(o)`：业务模式判断，缺省 false
- `rtoBills(o)`：有效账期（排除 `voided`）用于聚合与「下期应付」
- `rtoPaidPeriods(o)`：已支付期数（含第 1 期），供 `已租 x / N 期`
- `rtoNextDue(o)`：下一条待支付账期（含到期日与金额），无则返回 null
- `rtoUnbilledCount(o)`：剩余未出账期数 = `totalPeriods - (已出账期数)`
- `rtoBuyoutPrice(o)`：买断价 = `rtoUnbilledCount(o) × periodRent`，并校验「已出账未付账期需先结清」才允许发起
- `rtoAggOf(o)`：RTO 的租金/押金/合计聚合（订单第 1 期 + 有效账期），与租赁 `feeStatAgg` 分流

### 2. 费用明细两套结构（按 businessMode 分流，不改同一套列）

现有 `feeRows` 是「主订单 + 续租单」扁平映射，本次不推翻，而是改为**数据同源、渲染分流**：

- 数据层：`feeRowsOf(o)` 对 RTO 返回账期行（`kindLabel` 为 `第 k/N 期`，携带 `periodNo/periodCount/periodRange/payStatusLabel/perfStatus/perfColor/voided/billNo`），对租赁返回现有结果（`kindLabel` 为订单类型 + 续租单）
- 渲染层：同一 `kv-card` 容器内用 `v-if="isRto"` 切换两套 `kv-row` 序列，避免复制整页；标题区先渲染「资金汇总」「资金明细」两个小标题（用 `.kv-head` 同款间距 token）
- 账期行的「操作」：待支付且未作废时显示「去支付」（C 端）与更多操作（B 端：改价 / 退款）；作废行灰化、无按钮
- 退款记录入口按 `billNo` 过滤单期记录，列表页顶部文案带期次，不做跨期合并

### 3. C 端买断流程（唯一新增资金动作，仅 C 端）

入口在订单详情基础信息卡下方，条件：`isRto && status 属于 progress/return/overdue/breach && 门店配置允许自助买断 && 存在可买断期数`。点击弹 `confirm-dialog`（B 型不必，居中弹窗即可），正文展示买断价与「买断后剩余账期作废」。确认后：

1. 写 `status='buyout'`、`buyoutTime=now()`
2. `installmentBills` 全部置 `voided=true`（保留展示、不可支付），`payStatus` 不变
3. 释放绑定设备（复用现有结束订单的设备释放函数），toast 提示买断成功
4. 详情页状态与时间标签即时切换为「已买断 / 买断时间」

### 4. B 端终止分期

复用现有「结束订单」动作链路（`ordersDoPrimary` / `primaryLabel` / 弹窗），仅把 RTO 下的按钮与弹窗标题改为「终止分期」，流程与字段不变；不新增后端概念。

### 5. 消息推送四组（覆盖现有 2 组 7 条）

`msgCatOpts` 改为四组：`orderStatus` / `orderRenew` / `installment` / `feeRefund`；`msgEventOpts` 扩到 10 条并按 `cat` 归组：

| 分组 | 事件 key |
| --- | --- |
| 订单状态 | `orderExpiring` / `orderOverdue` / `orderBreach` |
| 订单续租 | `renewSuccess` / `renewFailed` |
| 订单账期 | `installmentPaid` / `installmentFailed` / `installmentOverdue` |
| 费用与退款 | `orderRefunding` / `orderRefunded` |


分组级渠道沿用现有 `msgCfg.channel[cat]`（已是分组维度），补充「分组开启时至少选一个渠道」的保存校验与提示；账号级通知偏好（`notifyPrefs.cats` / `mcNotifyPrefs.cats`）同步扩到四组，避免缺键导致开关失效。用户端消息中心与系统通知页的分类列表同样扩到四组。

### 6. 门店分期配置（B 端「订单配置」页新增分组）

沿用 `.od-card` + `.od-sec` + `.od-indent` + `.ff-box.mini` 现有控件形态，新增「以租代购」卡：预到期提醒（时/分）、累计逾期次数、逾期自动锁车辆/锁电池、扣款重试（时/天）、扣款失败阈值、允许用户自助买断开关；`cfg` 增加对应字段与 `cfgErr` 范围校验，保存走现有 `saveCfg`。

### 7. 资产关联用户

- 列表：车辆/电池卡新增「关联用户」行，两行 12px 蓝色链接（账号 / 手机号），整段可点跳用户详情；无绑定时显示 `-`
- 详情：现有 `veh-detail-user-card` 的文案改为「关联用户」，账号与手机号分别可点；`租用中` 时下方追加「关联订单」行并可跳订单详情
- 追加单，不改动绑定/解绑动作名

## 实施注意

- **in-DOM 模板约束**：新增节点必须显式闭合、`v-if` 与 `v-for` 不混用、`data-od-id` 唯一（历史出现过重复 id 导致选择器命中错误元素，本次新增节点统一加 `rto-` 前缀区分）
- **i18n 一致性**：两端同义文案中文值必须逐字一致（`租赁`/`以租代购`/`已买断`/`终止分期`/`期次`/`账期`/`履约状态`/`用户信息`/`关联用户`），数字后缀 key 一律不建；改完跑 `node scripts/i18n_bundle.mjs` 并确认五语 key 集合一致
- **性能**：账期最多 N≤36 行，派生函数均为 O(n) 且只在 `computed` 内调用，不做逐行重复 `t()` 之外的遍历；列表页聚合口径与详情保持同源，避免两端金额不一致
- **兼容性**：所有新字段可选、老数据默认 `lease`；现有筛选 pill、状态排序、统计卡片行为不变
- **范围红线**：不加后台买断入口、不做账期级退款、不做 RTO 续租；C 端不加终止分期入口
- **验证分档**：结构性改动（新增页面区块、状态与流程）必须走 Playwright 双端实机 + 截图；纯文案改动只做静态断言