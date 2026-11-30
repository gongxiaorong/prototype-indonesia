# 界面文案命名与翻译规范 v0.1

> 适用：`index.html` 两端（用户端 `#root-user` / 商户端 `#root-merchant`）的菜单、入口项、页标题与详情页标题。
> 范围：**只约束标签类文案**（导航、入口、页标题）。按钮、空态、提示语、正文不适用本规范。
> 落地方式：只改文案值（JSON 的 value），**不改键名**；改完执行 `node scripts/i18n_bundle.mjs`。
> 交付格式：沿用 `docs/rent-localization-handoff.md` 的五语对照表（展示场景 / 调整前 / 最终 / 繁 / 英 / 印尼 / 泰）。

## 1. 层级定义

| 层级 | 定义 | 示例 |
|---|---|---|
| L1 模块入口 | 首页 / 我的 页的功能块标题、菜单分组名 | 订单管理、设备管理、型号管理、产品管理 |
| L2 入口项 | 卡片、宫格、菜单项（点击进入一个列表） | 租赁、以租代购、充值、车型、电池型号、门店 |
| L3 列表页标题 | L2 点进去后的页标题（与 L2 同名，复用同一个键） | 租赁、充值、车型 |
| L4 详情页标题 | 单条记录的详情页 | 订单详情、商品详情、车型详情、电池型号详情 |

## 2. 命名规则

| 编号 | 规则 | 反例 → 正例 |
|---|---|---|
| R1 | L2 入口项**不带**「管理 / 列表 / 订单 / 信息」后缀 | 租赁订单 → 租赁；充值订单 → 充值；车型管理 → 车型；门店列表 → 门店 |
| R2 | **入口可省略，标题必须完整**：L2 入口受卡片宽度限制可短写，L3 页标题保留完整名（「管理」等后缀保留）；两者**拆键**，不共用 | 入口「用户 / 车型」，页标题「用户管理 / 车型管理」 |
| R3 | L4 详情页**保留**「详情」 | 订单详情、商品详情、车型详情、电池型号详情 |
| R4 | 去后缀后与同端另一个入口重名时，**保留限定词**；当前原型暂无冲突，规则备用 | 若恢复订单类型列表，则资产「车辆」与「车辆订单」并存，后者保留限定词 |
| R5 | L1 模块名**保留**「管理」或分组词 | 订单管理、设备管理、型号管理 |
| R6 | 按钮 / 空态 / 提示语不受本规范约束 | 取消订单、暂无订单、结束订单、查看详情 |
| R7 | 一个概念只用一个词，禁止同义并存 | 商品（不写套餐）；车型（不写车辆）；电池型号（不写电池型） |
| R8 | 标签不加「的 / 所有 / 全部」前缀，不加结尾标点 | 「门店」，不是「所有门店」「门店。」 |
| R9 | 数量与单位统一「共 N 家 / N 台 / N 个」，变量用 `{n}` | 共 {n} 家门店 |
| R10 | 同一含义在两端保持同一中文（端差异仅限人称与语气） | 商户端也是「租赁」，不写「租赁单」 |

**R1 / R4 判定流程**：去掉后缀 → 在同端入口清单里查重 → 无重复按 R1 短写；有重复按 R4 加限定词。

## 3. 术语表（五语基准，权威为 zh-CN）

| 概念 | zh-CN | zh-HK | en | id | th |
|---|---|---|---|---|---|
| 租赁 | 租赁 | 租賃 | Rental | Sewa | เช่า |
| 以租代购 | 以租代购 | 以租代購 | Rent to Own | Sewa Beli | เช่าซื้อ |
| 充值 | 充值 | 增值 | Top-up | Isi Ulang | เติมเงิน |
| 充电 | 充电 | 充電 | Charging | Pengisian | การชาร์จ |
| 商品 | 商品 | 商品 | Product | Produk | สินค้า |
| 定价 | 定价 | 定價 | Pricing | Harga | ราคา |
| 车型 | 车型 | 車型 | Vehicle Model | Model Kendaraan | รุ่นรถ |
| 电池型号 | 电池型号 | 電池型號 | Battery Model | Model Baterai | รุ่นแบตเตอรี่ |
| 车辆 | 车辆 | 車輛 | Vehicle | Kendaraan | ยานพาหนะ |
| 电池 | 电池 | 電池 | Battery | Baterai | แบตเตอรี่ |
| 门店 | 门店 | 門店 | Store | Toko | ร้านค้า |
| 订单 | 订单 | 訂單 | Order | Pesanan | คำสั่งซื้อ |
| 用户 | 用户 | 用戶 | User | Pengguna | ผู้ใช้ |

硬性约束：
- 界面文案不出现缩写 `RTO`（英文用 `Rent to Own`）。
- 「充电」与「充值」不得混用；「商品」与「套餐」不得混用。

## 4. 长度 / 大小写 / 标点

| 项 | 规范 |
|---|---|
| 中文 L2 / L3 | ≤ 4 字（「电池型号」按术语放宽至 4 字） |
| 中文 L4 | ≤ 8 字 |
| 英文 L2 / L3 | ≤ 3 词，Title Case，单数（`Rental` 而非 `Rentals`） |
| 英文 L4 | Title Case，保留 `Details`（`Order Details`） |
| 印尼 / 泰文 | L2 / L3 不加 `Daftar` / `รายการ` 前缀 |
| 标点 | 标签结尾不加标点；中文并列用顿号「、」，英文用逗号 + 空格 |

## 5. 键与值

- **键不改名**，只改 value；已有键保持不动，新增短名请加 `…Entry` 后缀（如 `menuModel` = 页标题「车型管理」，`menuModelEntry` = 入口「车型」）。
- L2 入口与 L3 页标题**不共用键**：入口读 `…Entry`，页标题读原键（完整名）。
- 页标题必须走 `$t()`，禁止硬编码中文（权限面板等内部调试文案除外，但取值需与规范一致）。
- 五语 key 集合必须一致；生成物 `locales/*/i18n.*.js` 只能由脚本重建。

**订单类同样拆键**：「我的订单」宫格入口用短名（租赁 / 以租代购 / 充值），点进去的列表页标题用完整名（租赁订单 / 以租代购订单 / 充值订单）。

## 6. 存量清单

### A 类 · 本轮必改

| 键（两端同名则同时改） | 现 zh-CN | 目标 zh-CN | 目标 zh-HK / en / id / th |
|---|---|---|---|
**订单 / 充值类 · 入口短名 / 标题全名（拆键，标题值不变）**

| 页标题键（值保持完整） | 新增入口键 | 入口 zh-CN | 入口 zh-HK / en / id / th |
|---|---|---|---|
| `user.orders.leaseOrders` = 租赁订单 | `user.orders.leaseOrdersEntry` | 租赁 | 租賃 / Rental / Sewa / เช่า |
| `user.orders.rtoOrders` = 以租代购订单 | `user.orders.rtoOrdersEntry` | 以租代购 | 以租代購 / Rent to Own / Sewa Beli / เช่าซื้อ |
| `common.label.rechargeOrder` = 充值订单 | `common.label.rechargeEntry` | 充值 | 增值 / Top-up / Isi Ulang / เติมเงิน |

**管理类 · 入口短名 / 标题全名（拆键，标题值不变）**

| 页标题键（值保持完整） | 新增入口键 | 入口 zh-CN | 入口 zh-HK / en / id / th |
|---|---|---|---|
| `merchant.profile.menuModel` = 车型管理 | `merchant.profile.menuModelEntry` | 车型 | 車型 / Vehicle Model / Model Kendaraan / รุ่นรถ |
| `merchant.vehicles.batteryModelManage` = 电池型号管理 | `merchant.profile.menuBattEntry` | 电池型号 | 電池型號 / Battery Model / Model Baterai / รุ่นแบตเตอรี่ |
| `merchant.profile.userManage` = 用户管理 | `merchant.profile.menuUserEntry` | 用户 | 用戶 / User / Pengguna / ผู้ใช้ |
| `merchant.profile.menuAccount` = 账号管理 | `merchant.profile.menuAccountEntry` | 账号 | 賬號 / Account / Akun / บัญชี |
| `merchant.profile.menuPosition` = 职位管理 | `merchant.profile.menuPositionEntry` | 职位 | 職位 / Position / Jabatan / ตำแหน่ง |

### B 类 · 按 R2 保留完整名（不改）

它们是**页面标题或模块分组名**，按「标题必须完整」保留原值：`merchant.profile.storeList`（门店列表）、`merchant.vehicle.list`（车辆列表）、`merchant.battery.list`（电池列表）、`common.profile.passwordManage`（密码管理）、`merchant.package.manage`（商品管理）。

若后续这些模块新增独立入口卡片，再按「拆键」方式补 `…Entry` 短名，标题保持完整。

### C 类 · 按 R4 保留（L1 模块名）

`merchant.perm.permOrderManage`（订单管理）、`merchant.profile.menuModelGroup`（型号管理）、`merchant.home.deviceManagement`（设备管理）。

### E 类 · 废弃键（页面已不存在，仅权限面板残留）

以下 5 个键**不再作为任何页面标题**，仅为权限面板的权限项名称（`index.html:12057`）保留：

| 键 | 现值 zh-CN | 说明 |
|---|---|---|
| `merchant.orders.listVehicleTitle` | 车辆订单列表 | 车辆订单列表页/入口已移除 |
| `merchant.orders.listBatteryTitle` | 电池订单列表 | 同上 |
| `merchant.orders.listPackageTitle` | 商品订单列表 | 同上 |
| `merchant.orders.listChargeTitle` | 充电订单列表 | 充电订单入口已隐藏 |
| `merchant.orders.listRechargeTitle` | 充值列表 | 充值列表页标题改用 `common.label.rechargeOrder` |

处置口径：
- 文案值不再参与命名规范（不做短化），保持现状即可；
- 后续若收敛权限项（建议合并为「订单」「充值」两项），这 5 个键可整批删除，五语同步清理；
- 在此之前**不得**把它们当作页面标题复用。

### D 类 · 按 R6 不动

`common.orders.detail`（订单详情）、`common.orders.cancelOrder`、`common.orders.noOrders`、`common.action.viewDetails`、`merchant.orders.endOrder`、`merchant.goods.detailTitle` 等。

## 7. 验收清单

1. 目标键的五语值全部更新，`i18n_bundle` 重建且五语 key 集合一致。
2. 实机检查：
   - 用户端：我的订单宫格为「租赁 / 以租代购 / 充值」；点进去的列表标题为「租赁订单 / 以租代购订单 / 充值订单」；
   - 商户端：菜单入口「用户 / 车型 / 电池型号 / 账号 / 职位」为短名，页标题为「用户管理 / 车型管理 / 电池型号管理 / 账号管理 / 职位管理」；首页订单入口「租赁 / 以租代购 / 充值」，列表标题为完整名。
3. 全仓 grep 目标后缀（`管理$`、`列表$`、`订单$`），确认仅 C 类（L1 模块名）与 E 类（废弃键、仅权限面板）命中。
4. 同名冲突复检：同端入口列表内无重复名称。
5. 无新增硬编码中文标题。

## 8. 变更记录

- 2026-11-30 v0.1：建立规范（层级 / R1–R10 / 术语表 / 长度 / 键值规则 / 存量 A–D / 验收）。默认结论：R4 保留限定词、L4 保留「详情」、英文 L2/L3 用 Title Case 单数。
- 2026-11-30 v0.2：按实际模块收敛存量分类——C 类只保留 L1 模块名（订单管理 / 型号管理 / 设备管理）；新增 E 类「废弃键」，把车辆 / 电池 / 商品 / 充电 / 充值订单列表 5 个键从 C 类移出（页面已不存在，仅权限面板残留）；R4 改为备用规则并更新示例。
- 2026-11-30 v0.3：R2 改为「**入口可省略、标题必须完整**」并改为拆键：管理类入口新增 `…Entry` 短名键（用户 / 车型 / 电池型号 / 账号 / 职位），页标题键恢复完整名（用户管理 / 车型管理 / 电池型号管理 / 账号管理 / 职位管理）；原 B 类（门店 / 车辆 / 电池 / 密码 / 商品）改为按 R2 保留完整名。
- 2026-11-30 v0.4：取消「订单类例外」，订单 / 充值同样拆键——标题 `leaseOrders` / `rtoOrders` / `rechargeOrder` 恢复「…订单」，新增入口短名 `leaseOrdersEntry` / `rtoOrdersEntry` / `rechargeEntry`（五语，两端同步）。
