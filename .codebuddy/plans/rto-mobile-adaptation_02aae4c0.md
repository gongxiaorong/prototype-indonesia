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
    status: completed
  - id: oc-component
    content: 实现 order-card 组件（五段骨架、提示条、账单区、操作行）并注册到双端 createApp
    status: completed
    dependencies:
      - oc-toolkit-i18n
  - id: oc-user-list
    content: C 端订单列表改用 order-card，接线去取车/取消/归还/去支付/申请买断
    status: completed
    dependencies:
      - oc-component
  - id: oc-merchant-list
    content: B 端订单列表改用 order-card，接线取消/结束订单/终止分期与手机号拨号
    status: completed
    dependencies:
      - oc-component
  - id: oc-verify
    content: "[mcp:Playwright MCP Server] 双端走查各状态与三类资产，按验收清单逐条自检并截图 C/B 各一张"
    status: completed
    dependencies:
      - oc-user-list
      - oc-merchant-list
---

