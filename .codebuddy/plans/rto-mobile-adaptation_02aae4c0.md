---
name: rto-mobile-adaptation
overview: 按平台端 RTO 一/二期规则，为 C 端用户 App 与 B 端商户移动端补齐「以租代购」业务模式：数据与枚举、双端订单列表/详情、两套费用明细、自助买断、四组消息推送、资产关联用户、门店分期配置与统一词表。
design:
  architecture:
    framework: vue
  styleKeywords:
    - 订单卡片
    - 五段骨架
    - 分层信息
    - 状态色语义
  fontSystem:
    fontFamily: PingFang SC
    heading:
      size: 15px
      weight: 600
    subheading:
      size: 13px
      weight: 500
    body:
      size: 12px
      weight: 400
  colorSystem:
    primary:
      - "#1F2937"
      - "#6B7280"
      - "#9CA3AF"
    background:
      - "#FFFFFF"
      - "#F3F4F6"
      - "#F9FAFB"
    text:
      - "#1F2937"
      - "#6B7280"
      - "#9CA3AF"
    functional:
      - "#F59E0B"
      - "#2563EB"
      - "#DC2626"
      - "#FFF7ED"
      - "#C2410C"
      - "#FEF2F2"
      - "#B91C1C"
todos:
  - id: oc-toolkit-i18n
    content: 新增 ocMoneyNum/ocOrderNo/ocDate/ocOcStatus/ocBills/ocPlanLine/ocTermText/ocActions 共享工具与两端五语 orderCard.* 文案并打包
    status: pending
  - id: oc-component
    content: 实现 order-card 组件（五段骨架、提示条、账单区、操作行）并注册到双端 createApp
    status: pending
    dependencies:
      - oc-toolkit-i18n
  - id: oc-user-list
    content: C 端订单列表改用 order-card，接线去取车/取消/归还/去支付/申请买断
    status: pending
    dependencies:
      - oc-component
  - id: oc-merchant-list
    content: B 端订单列表改用 order-card，接线取消/结束订单/终止分期与手机号拨号
    status: pending
    dependencies:
      - oc-component
  - id: oc-verify
    content: "[mcp:Playwright MCP Server] 双端走查各状态与三类资产，按验收清单逐条自检并截图 C/B 各一张"
    status: pending
    dependencies:
      - oc-user-list
      - oc-merchant-list
---

## 需求概述

按 `mobile-order-card-spec.md` 在移动端原型（B 端商户 App / C 端用户 App）内落地统一的「订单卡片」组件，替换两端订单列表现有卡片，一套结构覆盖 B/C 两端 × 租赁/以租代购 × 车辆/电池/车电套餐 × 全部订单状态。

## 核心功能

- **五段骨架**：归属行（门店全名，可折行不截断）→ 标识行（`No. …`末6位 + 以租代购标签 + 状态贴右）→ 主体行（68×68 主图 + 文字区）→ 提示条（待支付/逾期/违约）→ 账单区（方案或期数 + 实付金额）→ 操作行（业务按钮）
- **两端差异**：B 端主体三行（资产名 / 姓名+手机号可拨号 / 租期），C 端主体两行（资产名 / 租期，第二行留空不绑数据），卡片高度一致
- **租期规则**：租赁显示租期起止，RTO 显示当前账期区间且右端日期橙色；未绑定资产（待取用）整行不渲染
- **账单口径**：RTO 按有效账单计算已付期数、实付金额、逾期期数、最大逾期天数、待支付金额；未出账期数不计入欠款；租赁实付取订单金额
- **操作行**：B 端取消订单 / 结束订单 / 终止分期；C 端去取车 / 取消订单 / 归还车辆 / 去支付 / 申请买断；终态（已完成/已取消/已买断）与无按钮场景整行连同分隔线不渲染
- **交互**：整卡进详情；点单号只复制并提示；B 端点手机号拨号；按钮阻止冒泡；按压整卡背景变化

## 视觉与格式要求

金额统一 `Rp {整数}`，千分位 `.`，无小数、无缩写；`Rp` 小字灰色与数字 18px/600 分层；等宽数字右对齐。卡片内不出现「已支付」「查看详情」字样。

## 范围边界

仅订单列表卡片；不改订单详情页，不做筛选面板、排序、骨架屏、下拉刷新。

## 技术选型

沿用现有单文件原型技术栈，不引入依赖：

| 层 | 现状 | 本次用法 |
| --- | --- | --- |
| 视图 | Vue 3（CDN 生产版）+ in-DOM 模板 | 新增共享组件 `order-card`，字符串模板写法与 `kv-card` / `bottom-sheet` 一致 |
| 组件注册 | `registerSheetKit(app)` 在双端 mount 前各调用一次，`luci` 已挂 `globalProperties` | 新增 `registerOrderCard(app)` 或并入现有注册函数，双端同时可用 |
| 数据 | 共享 `orders` ref + `initI18nData()` 种子 | 卡片直接消费订单对象，不新增字段 |
| 文案 | `locales/rent-user`、`locales/rent-merchant` 各 5 语 + `scripts/i18n_bundle.mjs` 强校验 | 两端各新增同批 `orderCard.*` 键，五语同步 |


## 实现方案

### 1. 共享层新增卡片纯函数（约 7700 附近，与 `rto*` 派生同处）

不改动现有 `ORDER_ST_I18N` / `ORDER_ST_COLOR` / `sl()` / `stg()`，避免影响订单详情与其它列表；卡片内使用独立映射：

```text
ocMoneyNum(n)          // 只返回数字串：整数、id-ID 千分位（.）、无小数
ocOrderNo(id)          // 'No. …' + 末 6 位
ocDate(s)              // 'YYYY-MM-DD HH:mm:ss' → 'YYYY.MM.DD'，非法返回 ''
ocOcStatus(status)     // { textKey, color }：created/pickup→待取用#F59E0B；progress→租用中#2563EB；return→待归还#2563EB；overdue→逾期#DC2626；breach→违约#DC2626；complete|completed→已完成#9CA3AF；cancelled→已取消#9CA3AF；buyout→已买断#9CA3AF
ocBills(order)         // 严格按规范口径：validBills/paidPeriods/paidAmount/dueBills/overduePeriods/maxOverdueDays/dueAmount
ocPlanLine(order)      // 租赁：plan 原文（已含 ×N 时不再拼接，否则 plan + ' ×' + planCount + 单位）；RTO：方案基名 + ' × ' + paidPeriods + '/' + totalPeriods + ' 期'
ocTermText(order)      // 租赁 rentStart~rentEnd；RTO installmentBills 当前期 startTime~endTime；无则 ''
ocActions(order, side) // 返回 [{key, labelKey, primary}]，最大两个
```

- 复用现有 `isRto()`、`rtoValidBills()`、`rtoPaidPeriods()`
- 未出账期数不参与任何金额计算；禁止「订单总价 − 已付」
- RTO 实付与待付严格取 `installmentBills`（首期由订单承载、不在账单内，按文档口径不计入，作为交付说明中的待确认项）

### 2. `order-card` 组件（五段骨架）

```text
props:  order:Object, side:'merchant'|'user'
emits:  open(order) / copy(id) / call(phone) / action(key, order)
计算：  st=ocOcStatus, bills=ocBills, planLine=ocPlanLine, term=ocTermText, acts=ocActions
结构：  根节点单根 div（整卡 @click=open，active:bg-[#F9FAFB]）
        ① 归属行 text-[15px] font-medium #1F2937，允许换行，不 truncate
        ② 标识行 No.…+RTO 标签+状态（flex justify-between，状态 shrink-0）
        ③ 主体行 主图 68×68 rounded-lg bg-[#F3F4F6]（luci 图标按 type 取 bike/battery/package）+ 文字区 ml-3
        ④ 提示条 v-if，rounded-md px-2 py-1 text-[12px]
        ⑤ 账单区 border-t，py-3：左列 13px #6B7280；右列 18px/600 tabular-nums
        ⑥ 操作行 v-if="acts.length"，border-t，按钮右对齐，主按钮描边、次按钮纯文字
```

- 主图无图片字段，仅用现有 `luci` 图标，不臆造 URL
- `vin` 不参与渲染，`vin` 为空不会产生 `-` 或空行
- C 端不渲染第 2 行（留空占位），高度由主图 68px 保证与 B 端一致
- 所有按钮 `@click.stop`；单号 `@click.stop`；手机号 `@click.stop`

### 3. 两端列表接入

| 端 | 位置 | 接入方式 |
| --- | --- | --- |
| C 端 | `<page :open="showOrderList">` 卡片区（当前 `data-page-node-id="0uZRAFYAVxEYBY7YIjTtN5"`） | `<order-card v-for="o in currentOrderList" :order="o" side="user" @open="openOrderDetailFromList" @action="onUserCardAction" />` |
| B 端 | `<page :open="ordersOV==='olist'">` 卡片区（`v-for="(o,i) in oFiltered"`） | `<order-card v-for="o in oFiltered" :order="o" side="merchant" @open="ordersOpenDetail" @call="ocCallPhone" @action="onMcCardAction" />` |


动作接线（在父级新增两个分发函数，不改详情页）：

```text
onUserCardAction(key,o):
  pickUp / return → openOrderDetailFromList(o)        // 去取车、归还车辆进详情
  cancel          → 装载上下文后 cancelOrder()
  pay             → openOrderDetailFromList(o) 后进入费用明细/去支付
  buyout          → openOrderDetailFromList(o) → nextTick(openBuyout)
onMcCardAction(key,o):
  cancel / end / terminate → 先 do_=o、dSt=o.status，再走 ordersDoPrimary()（RTO 文案已是「终止分期」）
ocCallPhone(phone) → window.location.href='tel:'+phone（空号不渲染点击）
```

- C 端数据链路保持 `currentOrderList` 现有映射（含 `installmentBills`、`rentStart/rentEnd`、`bizMode`），不新增字段
- B 端直接用原始订单对象（`account/phone/item/plan/planCount/installmentBills` 均存在）
- 列表页空态、下拉刷新、筛选 pill 全部保持不动

### 4. i18n（两端同批 key，五语齐全）

新增命名空间 `orderCard.*`：`rtoTag`、`hintPendingBill`、`hintOverdue`、`hintBreach`、`overduePeriods`、`duePrefix`、`copied`、`status.{created,pickup,inUse,toReturn,overdue,breach,completed,cancelled,buyout}`、`action.{pickUp,returnVehicle,cancelOrder,endOrder,terminate,pay,buyout}`、`periodUnit`。

- 中文值严格用规范词：待取用 / 租用中 / 待归还 / 逾期 / 违约 / 已完成 / 已取消 / 已买断；有账单待支付 / 已逾期 N 天 / 已违约锁单；逾期 N 期 / 待支付
- 改完跑 `node scripts/i18n_bundle.mjs`，确认五语 key 集合一致

### 5. 验证方式

用 Playwright 打开 `index.html`，分别在两端定位到含 `created`、`progress`、`overdue/breach`、`complete/cancelled/buyout`、RTO 进行中、RTO 已买断、车辆/电池/套餐的卡片，逐条核对验收清单（含用 `getBoundingClientRect` 比对 B/C 卡片高度差 ≤1px、卡片内文不含「已支付」「查看详情」），并截图 B 端一张、C 端一张。

## 实施注意

- in-DOM 模板铁律：显式闭合、单根、`v-if` 与 `v-for` 不混用、`data-od-id` 唯一（卡片内统一 `oc-*` 前缀）
- 卡片内所有数值只读现有字段，派生计算用 O(n)（n≤36 期），在 computed 内完成
- 不改 `ORDER_ST_COLOR` / `ORDER_ST_I18N` / `sl()` / `stg()`，避免波及其它页面
- 禁止新增下单/支付以外的业务能力；操作行只复用既有函数

## 设计说明

严格按 `mobile-order-card-spec.md` 落地，不引入新视觉语言，全部尺寸/颜色取自规范。

### 卡片结构（自上而下）

1. **归属行**：门店全名，15px / 500 / `#1F2937`，左对齐、允许折两行、禁止省略号；超长时将字号降到 13px 再折行
2. **标识行**：左「No. …末6位」13px `#9CA3AF` 等宽；其右 8px 处「以租代购」标签（12px、圆角 4px、1px 描边 `#D1D5DB`、文字 `#6B7280`）；状态固定行右端 13px / 500
3. **主体行**：左 68×68 圆角 8px 浅灰底主图（按资产类型取车辆/电池/套餐图标），右文字区距主图 12px、垂直居中；B 端三行（资产名 15px/600、姓名+手机号 13px `#6B7280`、租期 12px `#9CA3AF`），C 端两行（资产名 + 租期）
4. **提示条**：圆角 6px、左右内边距 8px、12px 字；待支付橙 `#FFF7ED`/`#C2410C`，逾期与违约红 `#FEF2F2`/`#B91C1C`
5. **账单区**：分隔线上下各 12px；左列方案/期数 13px `#6B7280`，右列实付金额（`Rp` 12px `#9CA3AF` + 数字 18px/600 `#1F2937`，等宽右对齐）；逾期/违约第二行右侧待支付金额红色 `#DC2626`
6. **操作行**：按钮右对齐最多两个，主按钮描边（品牌色底/描边），次按钮纯文字；整行在无按钮时不渲染

### 间距与反馈

列表项间距 12px、卡片内边距 16px；整卡按压背景 `#F9FAFB`；点击区域为除按钮外的整卡。

## Agent Extensions

### MCP

- **Playwright MCP Server**
- Purpose: 打开本地 `index.html`，在 B/C 两端走查各类订单卡片，读取 DOM 结构与计算样式，逐条核对验收清单并截图
- Expected outcome: 输出 B 端、C 端各一张订单卡片截图，以及字号/颜色/高度一致性/金额格式/操作按钮显隐的实测结论