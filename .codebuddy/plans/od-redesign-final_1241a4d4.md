---
name: od-redesign-final
overview: 按 order-detail-redesign.md v3 完整落地：首卡改回状态头卡、车辆段与电池段合并为租赁物卡、pickup 扫码主色强化、二级页逐条卡重做为紧凑卡，业务逻辑零改动。
todos:
  - id: hero-card
    content: C/B 端首卡改为状态头卡：门店+状态、单号可复制、缩略图+商品+租期+进度、方案与金额、终态时间
    status: completed
  - id: asset-merge
    content: 合并车辆段与电池段为「租赁物」卡，段间淡线，pickup 扫码改主色描边按钮并保留原 scanCtx/权限条件
    status: completed
    dependencies:
      - hero-card
  - id: c-subpage-cards
    content: 重做 C 端账期明细与续租记录为紧凑卡（标题+状态标签、金额行、元信息行、操作行、作废置灰）
    status: completed
    dependencies:
      - asset-merge
  - id: b-subpage-cards
    content: 重做 B 端账期明细与续租记录为紧凑卡，操作按 orderPerm 裁剪且不出现买断
    status: completed
    dependencies:
      - c-subpage-cards
  - id: verify
    content: Use [mcp:Playwright MCP Server] 全状态截图核对并跑 i18n bundle/check 与语法自检，输出改动与截图汇报
    status: completed
    dependencies:
      - b-subpage-cards
---

## 用户需求

依据 `order-detail-redesign.md`（v3 定稿）把双端订单详情页的剩余部分完整落地。

## 已确认范围

1. **首卡改回状态头卡**（替代当前原版基础信息卡），并保留上一轮已确认的可读性标准：门店名清晰可辨、订单编号清晰可辨、租期完整显示不省略。
2. **租赁物合并卡**：车辆段与电池段合并为一张卡，段间用淡线分隔，两段各自的扫码/绑定动作保持在段右上。
3. **pickup 状态强化**：扫码/绑定动作从右上角小图标改为带主色描边的按钮。
4. **二级页卡片重做**：续租记录页与账期明细页的逐条卡片，从长表单式列表改为紧凑卡片（标题与状态标签、关键信息行、分隔线、金额行、操作行）。

## 核心功能

- 首卡：第一行门店与状态（状态在右、状态色），第二行订单编号（可复制），主体为缩略图、商品名、租期，RTO 额外显示进度；分隔线以下显示方案与金额；终态按状态显示完成/买断/取消时间。
- 租赁物卡：一张卡内分车辆段与电池段，任一类型订单只显示对应段；pickup 时右上显示描边按钮，点击进入扫码/绑定流程。
- 续租记录页：顶部资金汇总，逐单紧凑卡显示单据标题与支付状态标签、方案与租期、租金（可展开明细）、押金、合计、渠道与状态与时间、取消续租与立即支付操作。
- 账期明细页：顶部完整八项进度摘要（进度、应收、已收、待收、尾款常驻且为零时显示 Rp 0.00、付款日、逾期期数与天数、逾期未收），逐期紧凑卡显示期次或尾款与履约标签、账期区间与付款日、租金与押金（押金仅首期）与合计、渠道与状态与时间、立即支付与退款记录；作废期整卡置灰并标注不可支付。
- 两端行为一致：商户端不出现买断入口，操作按钮按权限裁剪；底部操作栏保持原有显隐规则。

## 技术栈

- 单文件 in-DOM Vue 3（`index.html`，CDN 生产构建）+ UnoCSS 运行时 + vue-i18n
- 共享组件：`kv-card` / `kv-row` / `page` / `nav-bar` / `empty-state`
- 文案：`locales/rent-user`、`locales/rent-merchant`（各 5 语），打包脚本 `scripts/i18n_bundle.mjs`，校验脚本 `scripts/i18n_check.mjs`

## 实施策略

纯模板与样式重构，业务逻辑零改动。所有数据继续取自现有 computed 与动作函数，不新增资金口径、不重算金额。

### 1. 首卡（沿用 2.2 结构 + 已确认排版）

- 复用已存在的类：`.order-hero-store`（13px / 500 / #333 / 可换行）、`.order-hero-no`（13px / #666 / 等宽）、`.order-hero-status`（14px / 600 / 状态色）、`.hero-amount-row`（顶部淡线 + 12px 上内距）
- 数据：C 端 `orderInfo.*`，B 端 `do_.*` / `dSt` / `stg(dSt)` / `sl(dSt, do_.businessMode)` / `orderStoreNameOf(do_)` / `rentEndOf(do_)`
- RTO 标签沿用既有 `data-od-id="user-detail-rto-tag"` / `mc-detail-rto-tag`（随卡整体搬迁，不复制）
- 方案行：RTO 用「月租 × k/N 期」（`$t('common.label.planMonth')` + `rtoPaidPeriods` + `totalPeriods` + `$t('common.rto.periodUnit')`），租赁用 `planText(orderInfo)` / `r.plan`
- 金额：C 端 `feeStatAgg.total`，B 端 `feeStatAgg.total`
- 条件行：完成/买断/取消时间按状态显示，标签用 `common.orders.finishTime` / `common.rto.buyoutTime` / `common.orders.cancelTime`

### 2. 租赁物合并卡

- 新卡：C 端 `data-od-id="od-asset"`、B 端 `data-od-id="mc-od-asset"`，标题 `$t('common.orders.assetTitle')`
- 车辆段条件：C 端 `orderInfo.category==='车辆租赁'||orderInfo.category==='车电套餐'`；B 端 `do_.type!=='battery'`
- 电池段条件：C 端 `category==='电池租赁'||'车电套餐'`；B 端 `do_.type!=='vehicle'`
- 段间：`<div class="h-px bg-[#F0F0F0] my-3"></div>`，两侧均渲染时才插入（用 `v-if` 同时判断两种段可见性）
- 扫码动作原样搬运：C 端 `scanCtx='vehicle';navOpen('scan')`、`scanCtx='battery';scanFromOrder=true;navOpen('scan')`；B 端 `openOrderPick('assignVehicle'|'changeVehicle'|'assignBattery'|'changeBattery')`
- 段右上按钮：pickup 用描边按钮（`common.action.bind`），progress/return/overdue/breach 用图标按钮（沿用 `refresh-cw`）

### 3. 二级页紧凑卡

新增 CSS（双端同口径）：

```
.od-card{background:#fff;border:1px solid #E5E5E5;border-radius:16px;padding:14px;box-shadow:0 1px 3px rgba(0,0,0,.04)}
.od-card.is-voided{opacity:.6}
.od-card-head{display:flex;justify-content:space-between;align-items:center;gap:8px}
.od-card-title{font-size:15px;font-weight:600;color:#111}
.od-tag{font-size:11px;font-weight:600;padding:2px 6px;border-radius:6px}
.od-card-sub{font-size:12px;color:#999;margin-top:4px;line-height:1.5}
.od-card-div{height:1px;background:#F2F3F5;margin:10px 0}
.od-amt-row{display:flex;justify-content:space-between;font-size:13px;color:#333;padding:2px 0}
.od-amt-row .od-amt-val{font-variant-numeric:tabular-nums}
.od-card-meta{font-size:12px;color:#999;line-height:1.6}
.od-card-acts{display:flex;gap:8px;margin-top:10px}
.od-btn{flex:1;padding:8px 0;border-radius:10px;font-size:13px;font-weight:600;text-align:center}
.od-btn.ghost{border:1px solid var(--link);color:var(--link)}
.od-btn.primary{background:var(--accent);color:#fff}
.od-btn.danger{border:1px solid var(--accent);color:var(--accent)}
```

- 期次卡结构：head（期次/尾款 + 履约 tag，颜色取 `r.perfColor`）→ sub（账期区间 · 付款日）→ div → 金额行（租金 / 押金仅首期 / 合计）→ meta（渠道 · 支付状态 · 支付时间）→ 作废提示或操作行
- 续租卡结构：head（`r.kindLabel` + 支付状态 tag）→ sub（`planText(r)` · 租期）→ div → 金额行（租金可展开 / 押金 / 合计）→ meta → 操作行
- 租金可展开沿用 `feeRowRentItems(r)` / `feeRowRentSum(r)` / `toggleFeeRent(r)` / `feeRentOpenMap[feeRentKey(r)]`
- 操作按钮沿用原函数：`payRtoPeriod(r)` / `openRtoRefund(r)` / `requestCancelRenew(r.no)` / `payRenewDirect(r.no)`；B 端 `mcFeePayPeriod(r)` / `mcFeeRefundPeriod(r)` / `openRowMore(r)`，全部加 `orderPerm` 裁剪
- 资金汇总卡与进度摘要卡保留在顶部，改为 `od-card` 风格或继续用 `kv-card`（保留 kv-row 不影响）

### 4. 样式一致性

- 沿用 token：`--accent:#2B3F5F`、`--accent-2:#FF6A00`、`--link:#2F6FEB`、`--border:#E5E5E5`；状态色取 `statusColor` / `stg(dSt)` / `r.perfColor`，不新造色值
- 卡片圆角 16px 与 kv-card 的 16px 对齐；阴影沿用 `0 1px 3px rgba(0,0,0,.04)`

## 实施要点

1. **先备份锚点**：所有替换按 `data-od-id` / `oid` 定位，禁止按行号
2. **段间分隔线**：仅当两个段都渲染时插入，避免单段卡出现尾部横线
3. **可点元素**：一律 `data-cp`；新卡 `data-od-id` 采用 `od-asset`、`od-card-*`、`mc-od-asset`、`mc-card-*` 语义命名
4. **模板铁律**：组件 kebab-case、显式闭合、单根节点、单引号字符串内引号转义
5. **i18n**：不新增 key（`assetTitle` / `periodList` / `renewRecords` / `action.bind` / `rto.perfNormal` / `perfOverdue` / `voided` / `notPayable` 均已存在）；改完执行 bundle 并确认 `i18n_check` 的 MISSING / ORPHAN / PLACEHOLDER / SUFFIX 全为 0
6. **性能**：紧凑卡逐条渲染，避免在模板内调用 `fmtRp` 之外的复杂计算；`feeRowRentItems(r)` 在同一卡内调用多次，改为在 `v-for` 内先声明 `v-if` 判断一次或接受现有开销（数据量 ≤ 20 条）

## 目录结构

```
e:/test/prototype-app-yadea-rental/
├── index.html                              # [MODIFY] 唯一改动文件
│   ├── <style> 订单详情区                    # [MODIFY] 新增 od-card / od-tag / od-amt-row / od-btn 等类
│   ├── C 端详情页 oid="order-detail-page"    # [MODIFY] od-goods → 状态头卡；od-vehicle + od-battery → od-asset
│   ├── C 端 oid="fee-detail-page"           # [MODIFY] 逐期卡改紧凑卡
│   ├── C 端 oid="renew-records-page"        # [MODIFY] 续租卡改紧凑卡
│   ├── B 端详情页 ordersOV==='detail'        # [MODIFY] 首卡 → 状态头卡；两张资产卡 → mc-od-asset
│   ├── B 端 oid="order-fee-detail"          # [MODIFY] 逐期卡改紧凑卡
│   └── B 端 oid="order-renew-records"       # [MODIFY] 续租卡改紧凑卡
├── locales/rent-user/*.json / i18n.*.js      # [UNCHANGED] 不新增 key，仅必要时重新打包
└── locales/rent-merchant/*.json / i18n.*.js  # [UNCHANGED] 同上
```

## Agent Extensions

### MCP

- **Playwright MCP Server**
- Purpose: 实机验证双端详情页与两个二级页在 created / pickup / progress 租赁 / progress RTO / overdue RTO / buyout / cancelled 状态下的渲染，检查控制台无报错、返回正常
- Expected outcome: 每种状态一张截图，控制台 0 error，`navBack` 可正常返回详情页，卡片顺序与文档 2.2/2.3/2.4 一致