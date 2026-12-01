# 选择门店 · 筛选交互规范

> 范围：用户端「选择门店」页（`#root-user` → `store` 页）的筛选栏与筛选面板。
> 钱包选店（`walletStorePick === true`）**不使用**本规范的结构，仍为旧版列表 + 整卡选店。
> 最后更新：2026-11-24

---

## 1. 设计目标

| 目标 | 落地方式 |
| --- | --- |
| 高频筛选一眼可见 | 外层只放 4 个高频维度，横排在搜索框下方 |
| 低频筛选不占首屏 | 商品类型 / 有车可租 收进右侧漏斗面板 |
| 状态可见 | chip 未筛选显示维度名，已筛选显示具体值 |
| 少一次点击 | 面板贴着筛选栏向下展开，不用底部弹窗 |
| 不打断列表 | 遮罩只盖列表区，搜索框与筛选栏保持可操作（颜色不变） |

---

## 2. 页面结构

```
┌──────────────────────────────────────────────┐
│ ← 选择门店                                     │  导航栏
├──────────────────────────────────────────────┤
│ 🔍 搜索门店名称                         [×]   │  搜索行（胶囊输入框）
├──────────────────────────────────────────────┤
│ 综合 ▾   距离 ▾   业务 ▾   方案 ▾   │   ⚙    │  筛选栏：左侧可横滑 / 右侧固定
├──────────────────────────────────────────────┤
│ （筛选面板展开时覆盖在此，不含搜索行与筛选栏）    │
│                                              │
│  门店卡片 1                                    │  列表（遮罩 8% 压暗）
│  门店卡片 2                                    │
└──────────────────────────────────────────────┘
```

- 筛选栏左区 `store-filter-scroll`：`flex-1 min-w-0 overflow-x-auto`，chip 文字过长时可横滑。
- 筛选栏右区 `store-filter-actions`：`shrink-0` + 1×16px 竖分隔线，**漏斗永远贴右、不随 chip 滚动**。

---

## 3. 筛选维度定义

| 维度 | chip 位置 | 状态变量 | 取值 | 默认 | 多选 | 作用对象 |
| --- | --- | --- | --- | --- | --- | --- |
| 综合（排序） | 外层 | `storeSortMode` | `near` / `far` | `near` | 单选 | 门店排序 |
| 距离 | 外层 | `storeDistLimit` | `1 / 3 / 5 / 10 / 20 / 0`（0 = 不限） | `20` | 单选 | 门店过滤 |
| 业务 | 外层 | `storeBizFilter` | 子集 `['lease','rentToOwn']` | 两项全选 | **多选** | 门店过滤 |
| 方案 | 外层 | `storePlanSel` | `[]` / 子集 `['hour','day','week','month']` | 全部 4 项 | **多选** | 商品过滤 |
| 商品类型 | 漏斗 | `storeTypeFilter` | `[]` / 子集 `['vehicle','battery','package']` | 全部 3 项 | **多选** | 商品过滤 |
| 有车可租 | 漏斗 | `storeStockOnly` | `true / false` | `false` | 单项开关 | 门店过滤 |

### 3.1 「空数组」与「全选」等价

- `storeBizFilter = []` 或 `= ['lease','rentToOwn']` → 不过滤业务（默认两项全选）
- `storeTypeFilter = []` 或 `= ['vehicle','battery','package']` → 商品全部通过
- `storePlanSel = []` 或 `= 四项全选` → 商品全部通过

> 之所以允许「全选」和「空」两种表示都成立，是因为**进店时会按上一页的选择展开成全选**（见 §5），用户随后逐个点掉即可，不必先"清空"。

---

## 4. 交互规则

### 4.1 chip（外层 4 个）

| 操作 | 结果 |
| --- | --- |
| 点未展开的 chip | 展开对应面板 |
| 点已展开的 chip | **收起**（toggle） |
| 点另一个 chip | 直接切到该 chip 的面板，不经过收起再展开 |

### 4.2 面板内选项

| 面板 | 形态 | 点击行为 | 是否自动关闭 |
| --- | --- | --- | --- |
| 综合 | 单列列表 + 右侧对勾 | 选中即生效 | **是** |
| 距离 | 单列列表 + 右侧对勾 | 选中即生效 | **是** |
| 业务 | 多选 chips + 底部「重置 / 确定」 | 点选叠加，再点移出 | **否**（点确定/遮罩关闭） |
| 方案 | 多选 chips + 底部「重置 / 确定」 | 同上 | **否** |
| 漏斗（商品类型 + 有车可租） | 左右双栏，左栏切维度 | 点选叠加，再点移出 | **否** |

### 4.3 多选的「再点取消」

```js
function toggleStoreSel(refArr, v){
  const a = refArr.value.slice();
  const i = a.indexOf(v);
  i >= 0 ? a.splice(i, 1) : a.push(v);
  refArr.value = a;
}
```

- 全部取消 → 回到不过滤状态，chip 恢复显示维度名
- 「有车可租」是单项，点一次开、再点关

### 4.4 关闭方式（4 条路径）

1. 再点同一个 chip
2. 点面板底部「确定」
3. 点列表区遮罩
4. 任何切换页面 / 返回上一页（见 §6）

---

## 5. 进店初始化：方案沿用上一页，商品类型不复用

进入门店页时（`openStore()`），只把商品列表页的「租赁方案」转换成本页多选；商品类型不跨页复用，进店默认全选（选择方案页再按 `rentTypeIdx` 过滤）。

| 上一页状态 | 门店页结果 |
| --- | --- |
| 商品类型（任意） | 不复用 → `storeTypeFilter = ['package','vehicle','battery']`（全选） |
| 方案 = 全部（`rentPlanIdx === 0`） | `storePlanSel = ['hour','day','week','month']`（全选） |
| 方案 = 周租（`rentPlanIdx === 3`） | `storePlanSel = ['week']` |
| 业务 | 上一页无此筛选 → `storeBizFilter = ['lease','rentToOwn']`（两项全选） |
| 有车可租 | 重置为 `false` |
| 排序 / 距离 | 保持上次进店的值 |

```js
const STORE_TYPE_KEYS = ['package','vehicle','battery'];
function openStore(){
  storeTypeFilter.value = STORE_TYPE_KEYS.slice();   // 商品类型默认全选
  const pi = Number(rentPlanIdx.value) || 0;
  storePlanSel.value = pi === 0 ? C_PERIOD_KEYS.slice() : [C_PERIOD_KEYS[pi-1]];
  storeBizFilter.value = ['lease','rentToOwn'];
  storeStockOnly.value = false;
  rentPlanIdx.value = 0;            // 门店页方案筛选独立，商品池取全量
  storeFilterSheet.value = '';      // 收起面板
  storeFilterDim.value = 'type';
  navOpen('store');
}
```

> **为什么不复用 `rentPlanIdx`**：列表页的方案筛选是单选且会影响 `vehicleList` 商品池；门店页需要多选且不限制商品池，故独立成 `storePlanSel`，并用 `rentPlanIdx = 0` 解耦。

---

## 6. 状态清理

| 时机 | 动作 |
| --- | --- |
| 离开门店页（`NAV_SCREENS.store.close`） | `storeFilterSheet = ''`、`storeFilterDim = 'type'`、`walletStorePick = false` |
| 进入门店页（`openStore`） | 同上 + 按 §5 初始化 |

> 曾出现「返回后筛选面板还开着」的问题：面板状态是页面级 ref，不清理会跨次残留。

---

## 7. 外层 chip 的文案规则

| 状态 | 综合 | 距离 | 业务 | 方案 |
| --- | --- | --- | --- | --- |
| 未筛选 | 综合 | 距离 | 业务 | 方案 |
| 单选 | 距离最远 | 5km 内 / 不限 | 租赁 / 以租代购 | 周租 |
| 多选 | — | — | —（业务最多两项，单选即具体值，两项即默认） | 方案·3 |
| 恢复默认 | 综合 | 距离（20km） | 业务（两项全选） | 方案（四项全选） |

- 未筛选与「全选」都显示维度名，不显示值
- 多选统一用 `维度名·数量`
- 激活态 = 主色 `#2B3F5F` + `font-weight:600`

### 7.1 漏斗角标

只统计**漏斗内部**的维度数量（商品类型非全选 +1、有车可租开启 +1），业务/方案已在外层 chip 自显状态，不重复计数。

---

## 8. 视觉规格

| 元素 | 规格 |
| --- | --- |
| 筛选栏高度 | `py-2.5`（约 40px） |
| chip 字号 | 13px，未选 `#333333`，选中主色 + 600 |
| chip 间距 | `gap-5` |
| 搜索框 | 高 38px、圆角 19px、`1px #EDEDED`、有值时显示清除按钮 |
| 面板 | `absolute`、`top:100%`、白底、`box-shadow: 0 3px 10px rgba(0,0,0,.06)`、`max-height:62vh` |
| 遮罩 | `absolute`、`top:100%`、`height:160vh`、`rgba(0,0,0,.08)`、`z-20`（面板 `z-30`） |
| 遮罩范围 | **只覆盖门店列表**；搜索行与筛选栏不变暗、仍可点击 |

---

## 9. 数据与计算

### 9.1 门店距离（模拟）

原型无经纬度，按店名 hash 生成稳定值：

```js
function storeDistOf(name){ /* hash → 1.2 ~ 15.6 km，保留 1 位小数 */ }
```

同一门店每次进入距离一致，便于演示排序与阈值筛选。

### 9.2 有车可租（模拟）

```js
function storeHasStock(name){ /* hash % 2 === 0 → 有车 */ }
```

约一半门店「无车」，用于演示该筛选项的效果。真实接入时应替换为门店库存查询。

### 9.3 过滤与排序顺序

```js
const storeFiltered = computed(() => {
  // 1. 关键词（店名 / 地址）
  // 2. 业务（门店 biz 与选中集合有交集）
  // 3. 有车可租
  // 4. 距离阈值
  // 5. 排序：near 升序 / far 降序
});
```

### 9.4 门店内商品

```js
function storeGoods(s){
  // 1. 取 vehicleList（已按上一页价格/类型粗筛）
  // 2. 按 storeTypeFilter 过滤
  // 3. 按 storePlanSel 过滤 basePeriod
  // 4. 未展开时只返回前 2 条
}
```

---

## 10. 空态

| 场景 | 表现 |
| --- | --- |
| 无匹配门店 | 列表区显示「暂无门店」空态图标 + 文案 |
| 门店无匹配商品 | 门店卡片内商品区为空，仍显示门店信息 |
| 全部条件为默认 | 显示全部门店，按距离升序 |

---

## 11. 代码索引

### 11.1 状态与计算（`index.html` · 用户端 setup）

| 名称 | 作用 |
| --- | --- |
| `storeSearch` / `searchStore()` | 搜索关键词 |
| `storeSortMode` | 排序：near / far |
| `storeDistLimit` | 距离阈值（0 = 不限） |
| `storeBizFilter` | 业务多选 |
| `storeTypeFilter` | 商品类型多选 |
| `storePlanSel` | 方案多选（独立于列表页） |
| `storeStockOnly` | 有车可租 |
| `storeFilterSheet` | 当前展开的面板：`'' / sort / dist / biz / plan / more` |
| `storeFilterDim` | 双栏左栏当前维度：`type / stock` |
| `storeFiltered` | 过滤 + 排序后的门店列表 |
| `storeFilterTags` | ~~已移除~~（改由 chip 自显状态） |
| `storeFilterMoreCount` | 漏斗角标数量 |
| `storeChipSort` / `storeChipDist` / `storeChipBizText` / `storeChipPlanText` | 4 个 chip 的显示文案 |
| `storeBizChips` / `storeTypeChips` / `storePlanChips` / `storeStockChips` | 各维度的选项数组 |
| `resetStoreFilters()` | 恢复默认（业务两项全选、商品类型/方案全选、有车关闭） |
| `toggleStoreSel(refArr, v)` | 多选切换通用函数 |
| `openStore()` / `NAV_SCREENS.store.close` | 进入 / 离开门店页的状态初始化与清理 |

### 11.2 DOM 节点（`data-od-id`）

| 节点 | 说明 |
| --- | --- |
| `store-filter-bar` | 筛选栏整体 |
| `store-filter-scroll` | 左侧可滚动 chips 区 |
| `store-filter-actions` | 右侧固定漏斗区 |
| `store-chip-sort` / `store-chip-dist` / `store-chip-biz` / `store-chip-plan` / `store-chip-more` | 5 个入口 |
| `store-search-bar` / `store-search-clear` | 搜索框 / 清除 |
| `store-filter-mask` / `store-filter-panel` | 遮罩 / 面板容器 |
| `store-filter-opt-{i}` | 单列面板选项（综合、距离） |
| `store-biz-{lease\|rentToOwn}` / `store-plan-{hour\|day\|week\|month}` | 多选 chips |
| `store-biz-apply` | 「确定（N 家门店）」 |
| `store-filter-dims` / `store-dim-type` / `store-dim-stock` / `store-filter-options` | 双栏左栏 / 右栏 |
| `store-card` / `store-goods-row` / `store-goods-more` | 门店卡片 / 商品行 / 查看更多 |

### 11.3 多语言 key（`locales/rent-user/*` → `user.store.*`）

| key | zh-CN | 用途 |
| --- | --- | --- |
| `filterSort` | 综合 | 排序 chip 名 |
| `filterDist` | 距离 | 距离 chip 名 |
| `filterBiz` | 业务 | 业务 chip 名 |
| `filterType` | 商品类型 | 商品类型维度名 |
| `filterPlan` | 方案 | 方案 chip 名 |
| `filterMore` | 筛选 | 漏斗无障碍标签（可选） |
| `sortNear` / `sortFar` | 距离最近 / 距离最远 | 排序选项 |
| `distWithin` | `{n}km 内` | 距离选项（外语仅 `{n} km`） |
| `distUnlimited` | 不限 | 距离选项 |
| `stockOnly` | 有车可租 | 维度名 / 选项 |
| `reset` | 重置 | 面板底部 |
| `resultCount` | `{n} 家门店` | 确定按钮 |
| `viewMore` / `collapse` | 查看更多 / 收起 | 门店卡片商品列表 |

---

## 12. 已知取舍

| 取舍 | 原因 |
| --- | --- |
| 门店商品是全局商品池的前 2 条（可展开全部），非门店独立库存 | 原型无「门店-商品」映射数据；接真实数据时替换 `storeGoods()` 数据源即可 |
| 距离与有车状态为 hash 模拟 | 无定位与库存接口，需保证演示稳定性 |
| 外层只放 4 个 chip，商品类型留给漏斗 | 460px 宽度下 5 个 chip 会挤压，多语言文案偏长时更明显 |
| 激活态只用颜色 + 加粗，无下划线/色块 | 保持与订单卡、资金卡等模块的克制风格一致 |
| 面板内的「重置」恢复为全选而非清空 | 与进店初始化语义一致，避免用户误以为"筛掉了全部" |
| 移除已选条件 tag 行 | 与 chip 自显值功能重复，且占一行高度 |

---

## 13. 变更记录

| 日期 | 变更 |
| --- | --- |
| 2026-12-01 | 业务筛选默认两项全选（租赁 / 以租代购），chip 显示维度名、不计入激活态；重置恢复两项全选 |
| 2026-12-01 | 漏斗维度「产品」更名「商品类型」；商品类型枚举同步为车辆（含电池）/ 仅车辆 / 仅电池；进店时商品类型固定全选（不沿用列表页筛选） |
| 2026-11-24 | 筛选重构：4 个外层 chip + 漏斗双栏面板；chip 显示具体值；漏斗固定右侧；多选规则与进店初始化定稿；遮罩只盖列表（8%） |
| 2026-11-24 | 业务 / 方案从漏斗面板提到外层；双栏只剩「产品 / 有车可租」 |
| 2026-11-24 | 移除价格排序（门店无差异化价格，排序无效） |
| 2026-11-24 | 移除已选条件 tag 行与「全部」选项 |
| 2026-11-24 | 门店列表按距离升序（租赁与钱包选店同源） |
