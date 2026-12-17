# Happy 小狗宠物店 · 经营工作台 — 项目交接文档

> 交接对象：接手维护的下一位程序员
> 版本：v2（2026-12-17，新增顾客自助预约）
> 建议先读「第 2 章 技术架构」和「第 6 章 业务规则」，这两处最容易踩坑。

---

## 1. 项目速览

一套给宠物店用的**手机端经营管理工具**：员工开单记账，老板看营收/提成/库存/保本，顾客可以**自己在线预约**。

| 项目 | 说明 |
|---|---|
| 产品名 | Happy 小狗宠物店 · 经营工作台 |
| 形态 | 3 个静态 HTML 文件，内联全部 CSS 与 JS，无构建流程 |
| 用户 | 老板 1 人、员工 2~3 人、**顾客（匿名，仅预约）** |
| 终端 | 手机为主（竖屏），电脑可用 |
| 数据 | 云端 Supabase（唯一数据源），localStorage 只做缓存 |

**三个文件的分工：**

| 文件 | 谁用 | 作用 |
|---|---|---|
| `pet.html` | 老板 + 员工 | 主应用：开单、流水、库存、提成、参数设置 |
| `book.html` | **顾客** | 在线预约页，只写不读，看不到任何经营数据 |
| `boss.html` | 老板 | 纯跳转页，跳到 `pet.html?boss=1`（老板入口） |

**核心特点：没有构建流程。** 改完文件直接上传就是最新版。

---

## 2. 技术架构

### 2.1 运行时构成

```
pet.html
 ├─ <style>  自定义 CSS（约 300 条规则，含动画）
 ├─ Tailwind CDN（工具类，不参与构建）
 ├─ 内联 SVG（logo、宠物图标、员工头像、服务图标）
 └─ <script> 单段主脚本（约 236 KB），无框架、无模块化

book.html
 ├─ 纯原生 CSS（不依赖任何 CDN，弱网也能打开）
 └─ <script> 约 9 KB，只做表单 + 一次 INSERT
```

- **没有 React/Vue**，全部原生 DOM + `innerHTML` 字符串模板。
- **没有打包器**，没有 `node_modules` 依赖。
- `pet.html` 唯一外部依赖：`https://cdn.tailwindcss.com`（离线时样式部分失效，内联 CSS 保证核心可用）。
- `book.html` **零外部依赖**，故意不用 CDN，保证顾客在弱网/老手机上也能秒开。

### 2.2 数据流

```
【工作台 pet.html】
用户操作 → 修改内存状态 S → changed() 标记变更
   ├─ saveLocal()   写 localStorage['pet_calc_v2']（离线兜底）
   └─ queueSave()   450ms 防抖 → doSave() → 写 Supabase
                              ↓
                    其他设备 12 秒轮询 / 窗口 focus 时拉取

【顾客预约 book.html】
顾客填表 → 一次 POST INSERT 到 Supabase（不读任何数据）
                              ↓
        工作台每 45 秒 syncBookings() 拉取 → 自动建档客户/宠物/预约
                              ↓
                    回写该行 imported=true（防重复导入）
```

- **内存状态 `S`**：全店数据的唯一内存副本，详见第 4 章。
- **多端合并**：`mergeStates()` + `_fieldTs`（字段级时间戳）解决两台设备同时改数据的冲突。
- **资金/库存操作走 `transact()`**：读云端 → 校验 → 写回，最多重试 4 次，保证不重复扣库存、不重复记账。

### 2.3 云端配置

`pet.html`（第 549–551 行）：

```js
const SB_URL = 'https://aofcpsdmdzvzsfdvisxu.supabase.co';
const SB_KEY = 'sb_publishable_fPeWq7ZPmMAGhNtEIgKqAg_l4oiZK7Y'; // 前端公开 anon key
const WS = 'ajie-pet', TABLE = 'workbench_data', LKEY = 'pet_calc_v2';
```

`book.html`（脚本开头 `SHOP` 对象）：同样的 URL 与 key，外加 `wsPrefix: 'ajie-pet-book-'`。

**数据表 `workbench_data`**（三个字段）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `workspace_id` | text（主键） | 工作台固定 `ajie-pet`；每条顾客预约为 `ajie-pet-book-<时间戳>-<随机>` |
| `data` | jsonb | 工作台存整份状态；预约行存单条预约 |
| `updated_at` | timestamptz | 工作台的乐观锁版本号 |

**这条 key 是公开 anon key**，前端必然暴露。真正的安全边界在 Supabase 的 RLS 策略，**接手后建议检查/收紧 RLS**。

---

## 3. 线上地址与发布

### 3.1 地址

| 用途 | 地址 |
|---|---|
| 工作台（Trae 静态托管） | https://37pjlmqvjy9tj4zasb1.traesite.cn/ |
| 顾客预约页（Trae） | https://37pjlmqvjy9tj4zasb1.traesite.cn/book.html |
| 备用站（GitHub Pages） | https://xiaosong2011.github.io/ajie-workbench/pet.html |
| 预约页备用 | https://xiaosong2011.github.io/ajie-workbench/book.html |
| 源码仓库 | https://github.com/xiaosong2011/ajie-workbench （main，Pages 源 = main/root） |

- 主站根路径 `/` 等于 `pet.html` 内容（部署时重命名为 `index.html`）。
- **三个文件必须同时部署**，否则出现「工作台更新了但预约页没更新」这类不一致。

### 3.2 发布流程 A：Trae 静态站

```bash
TD=/data/user/plugins/trae-remote-official/deployment/0.0.58/skills/deployment/scripts/trae-deploy

# 1) 准备目录：必须包含 public/ 子目录
dir=$(mktemp -d)/trae-deploy && mkdir -p "$dir/public"
cp pet.html  "$dir/public/index.html"    # 注意重命名为 index.html
cp boss.html "$dir/public/boss.html"
cp book.html "$dir/public/book.html"
printf '{}' > "$dir/exec-config.json"

# 2) 创建部署
sh "$TD" deployments create \
  --site-id 37pjlmqvjy9tj4zasb1 \
  --title "本次改动一句话" \
  --description "来源 /workspace。本次变更：……。静态站，入口 public/index.html。" \
  --type static-web \
  --source-dir "$dir" \
  --execution-config "$dir/exec-config.json" \
  --app-tags 123,134

# 3) 等待完成（status=9、progress=100 即成功）
sh "$TD" deployments wait --deployment-id <上一步返回的 deployment_id>
```

**已知坑：**
- 脚本没有可执行权限，必须用 `sh` 调用。
- 参数是 `--source-dir`（不是 `--dir`），且必须传 `--execution-config` 和 `--app-tags 123,134`。
- 源目录里必须有 `public/` 子目录。
- 返回 JSON 前面会混入进度文本（`validating...`），解析时先找第一个 `{`。

### 3.3 发布流程 B：GitHub Pages

```bash
export GH_CONFIG_DIR=/workspace/.gh     # 沙箱会重置 /root，凭据放持久目录
git clone https://github.com/xiaosong2011/ajie-workbench /tmp/wb
cd /tmp/wb
gh auth setup-git                        # 每轮沙箱重置后必须执行
cp /workspace/pet.html /workspace/boss.html /workspace/book.html ./
git add -A && git commit -m "说明" && git push origin HEAD
```

**已知坑：**
- 每轮沙箱重置后要 `gh auth setup-git`，否则 push 报 `could not read Username`。
- Pages 构建有 **1~2 分钟延迟**。先查 `raw.githubusercontent.com`（几乎即时）再轮询 Pages。
- `raw.githubusercontent.com` 有 CDN 缓存，必要时加 `?t=$(date +%s)` 破缓存。

---

## 4. 数据模型（工作台内存状态 `S`）

`defaultState()`（第 691 行）定义完整结构：

```js
S = {
  schemaVersion: 2,
  orders: [], flows: [], customers: [], pets: [], careEvents: [],
  appointments: [], serviceCatalog: [], products: [], stockMoves: [],
  memberTxns: [], memberCards: [], cardTxns: [], commissions: [],
  ledger: {},          // 月度台账
  params: { rent, water, salaryMM, salaryStaff, otherFixed, fixedCustom,
            priceSmall, priceLarge, priceBoard, priceGoods,
            ratioWash, ratioBoard, ratioGoods, days },
  manualMargin: '',
  staffList:   ['妹妹','洗护师'],   // 线上实际为 ['超','凯','美容师']
  staffSalaries: {}, staffRoles: {}, staffRates: {},
  _fieldTs: { ... }    // 多端合并用字段级时间戳，勿手动改
}
```

**约定：**
- 所有记录**软删除** —— 置 `_del: true`，不要直接 splice；读取统一走 `active('orders')` 这类过滤函数。
- 每条记录由 `makeRec()` 生成，自带 `id`、`_ts`、`_del:false`。

### 4.1 订单对象

```js
{
  id, orderNo, date, createdAt, status:'已完成',
  customerId, petId, weight,
  items: [{ lineId, kind:'service'|'product', refId, name, category,
            qty, price, cost, discount, commissionRate, staff, included }],
  payments: [{ method, amount, cardId, uses }],
  total, discount, payMethod, note, recorder,
  externalPay, externalStaff   // 外聘美容师分成，见 6.3
}
```

### 4.2 顾客预约行（book.html 写入）

```js
// workspace_id: 'ajie-pet-book-' + Date.now() + '-' + random
{
  type: 'booking',              // 固定标识
  status: '待确认',
  source: '顾客自助',
  service: '基础洗护', serviceId: 'wash',
  date: '2026-12-17', time: '15:00',
  name: '王女士', phone: '13900001111',
  petName: '豆豆', petType: '泰迪 小型', note: '怕水，别剃太短',
  createdAt: '2026-12-17T08:21:37.508Z',
  imported: true,               // 工作台导入后回写
  importedAt: '2026-12-17T08:22:10.000Z'
}
```

### 4.3 导入后生成的预约记录（写进 `S.appointments`）

```js
{
  id, _ts, _del:false,
  customerId,        // 按手机号匹配，没有则新建客户
  petId,             // 按「客户 + 宠物名」匹配，没有则新建宠物
  staff: '',         // 未指派，需人工安排
  start: '2026-12-17T15:00',
  end:   '2026-12-17T16:00',
  service: '基础洗护',
  note: '来源：顾客自助预约；品种/体型：泰迪 小型；顾客备注：怕水，别剃太短',
  status: '待到店'
}
```

---

## 5. 代码结构地图

`pet.html` 主脚本按区块组织，搜索函数名即可定位：

| 区块 | 关键函数 |
|---|---|
| 路由与导航 | `TABS`、`SECTIONS`、`go(t)`、`applyRole()`、`render()` |
| 状态与存储 | `defaultState()`、`saveLocal()`、`loadLocal()`、`changed()`、`makeRec()` |
| 云端同步 | `sbFetch()`、`readRemote()`、`writeRemote()`、`doSave()`、`transact()`、`ensureCloud()`、`startSync()`、`mergeStates()` |
| **顾客预约接入** | `syncBookings()`、`plusHourStr()`、`BOOK_WS` |
| 老板模式 | `IS_BOSS_URL`、`openPwd()`、`tryLogin()`、`logout()`、`changePwd()` |
| 今日工作台 | `renderToday()` |
| 经营总览 | `renderOverview()` |
| 开单收银 | `renderPos()`、`renderPosModal()`、`submitOrder()`、`validateAndBuildSale()`、`validateAndBuildEdit()` |
| 分步开单向导 | `startOrderWizard()`、`renderWizardResults/Items/Staff/Payment()`、`openWizardComplete()`、`cheerConfettiHtml()`、`pickCheer()` |
| 订单卡片 | `orderCardHtml()`、`orderFlowAmounts()`、`orderItemNet()`、`orderGross()` |
| 员工与提成 | `staffAvatar()`、`avatarMarkup()`、`isExternalBeautician()`、`staffWashRate()`、`renderCommissions()` |
| 外聘美容师 | `wizardGroomCandidates()`、`wizardGroomSpecialty()`、`externalGroomPay()`、`syncIncludedWash()` |
| 每日流水 | `renderFlow()`、`flowsOn()`、`flowTotals()` |
| 库存 | `renderInventory()`、`stockQty()`、`submitStock()` |
| 参数与备份 | `renderParams()`、导入/导出 JSON |

`book.html` 结构更简单：

| 区块 | 说明 |
|---|---|
| `SHOP` 配置对象 | Supabase 地址、key、可预约时段、workspace 前缀 |
| `SERVICES` 数组 | 服务项目（图标、名称、说明），改这里就改顾客看到的选择项 |
| `ICONS` 对象 | 内联 SVG 图标，避免 emoji 在老手机上显示成方框 |
| `openSheet/pick*/nextStep` | 三步弹窗流程 |
| `submitBooking()` | 校验 + INSERT 到 Supabase |
| `confetti()` | 成功页撒花 |

---

## 6. 业务规则（最重要，改代码前必读）

### 6.1 员工角色体系

角色定义 `STAFF_ROLES`（第 1703 行）：`老板 / 店长 / 洗护师 / 洗护兼美容 / 美容师 / 前台 / 助理 / 其他`。

| 角色 | 洗护 | 美容 | 提成 |
|---|---|---|---|
| 洗护师（超、凯） | ✅ | ❌ | 洗护金额 × 15% |
| 洗护兼美容 | ✅ | ✅ | 洗护 15%；美容按项目设定 |
| 美容师（外聘） | ❌ | ✅ | **不提成，钱直接给本人** |

- 默认洗护提成率：`WASH_COMMISSION_RATE = 0.15`（第 570 行）。
- `staffWashRate(name)`：优先取 `staffRates[name]`，没配就按角色决定（美容师 = 0）。

### 6.2 分步开单向导（4 步）

```
① 找客户（搜名字/手机，或新建客户+宠物）
② 选项目（洗护 / 美容 / 其他服务 / 商品；按体重过滤档位）
③ 选员工（洗护师只做洗护；美容可选美容师或"洗护兼美容"）
④ 收款（微信/支付宝/现金/银行卡/美团/其他 + 余额 + 次卡，可组合）
       ↓
   完成页：撒花 + 对勾 + 随机鼓励语
```

### 6.3 外聘美容师结算（**最容易算错**）

规则：**美容师报的价已经包含洗护钱**，客户只按美容价付一次。

```
客户付：美容价（例如 ¥198）
      ├─ 洗护部分（本店收入）= 洗护项目价，未选洗护则按体重档位自动取基础洗护价
      └─ 美容师拿走 = 美容价 − 洗护钱（记为 order.externalPay）
```

实现要点：
- `syncIncludedWash(items)`：检测到外聘美容师时，把洗护行标记 `included = true`（不计入合计，金额已含在美容价里）。
- `orderFlowAmounts(o)`：每日流水**只记本店洗护那部分**。
- 提成：洗护师按「洗护金额 × 15%」拿；美容师那条线提成为 0。
- **凯是自家人**（角色=洗护师），做美容**不扣减**，全额算店内收入；他有专属项目「阿凯美容 ¥100」，选凯做美容会自动替换成该项目。

### 6.4 金额口径

| 函数 | 含义 |
|---|---|
| `orderItemNet(it)` | 单行实收；`it.included` 时返回 0 |
| `orderGross(o)` | 原始合计，自动跳过 `included` 行 |
| `orderFlowAmounts(o)` | 写入流水的金额（只算本店那份） |
| `posTotal()` | 向导草稿的应收合计 |

### 6.5 顾客自助预约的规则

1. **顾客端只写不读** —— 打开页面、提交表单都只做一次 INSERT，**不 GET 任何数据**。这是故意的：anon key 能读整张表，若顾客端做读取，客户名单、营业额就全暴露了。
2. **不显示价格** —— 顾客只能看到服务名称和说明，价格一律"到店确认"，避免定价泄露与价格不同步。
3. **导入去重**：
   - 客户按**手机号**匹配（老客户不会重复建档）；
   - 宠物按「客户 + 宠物名」匹配；
   - 同一客户同一时间点已有预约则跳过。
4. **防重复导入**：导入成功后 `PATCH` 该行 `data.imported = true`，工作台后续拉取会跳过。
5. **自动判断猫狗**：顾客填的「品种/体型」文本含「猫」则建猫咪档案，否则建狗狗档案；文本原样存入 `breed`。
6. **触发时机**：启动后 2 秒拉一次，之后每 **45 秒**拉一次；也受 `cloudOk` 约束（离线不拉）。
7. **顾客提交的预约状态是「待到店」**，员工需手动指派美容师/洗护师。

### 6.6 工作台首页顺序

`renderToday()` 的区块顺序老板明确要求过：

1. **快速开始**（开单按钮，置顶）
2. KPI 数字（营收/预约/完成率/洗护单数/护理提醒）
3. 每日一句激励语
4. 今日流水明细
5. 预约、支付方式、员工洗护量、时段分布
6. 护理提醒、库存预警

**不要擅自把「快速开始」往下挪。**

### 6.7 员工头像

三位员工是手绘 SVG，不是 emoji：

```js
KAI_SVG   // 凯：帅气清爽小伙，蓝衣
CHAO_SVG  // 超：戴圆眼镜的男孩，绿衣
MEI_SVG   // 美容师：长发小姐姐，粉衣
STAFF_AVATAR_MAP = { '凯':{...}, '超':{...}, '美容师':{...} }
avatarMarkup(name, size)
```

新员工没有专属 SVG 时，`staffAvatar()` 按索引回退到 emoji。头像出现在：向导选员工按钮、员工名单、订单卡片、工资/提成页。

### 6.8 动效与体验（老板明确要求）

- **开单完成页**：撒花彩纸 + 对勾光环 + 随机鼓励语（`CHEER_LINES`，10 条，避免连续重复）。
- **已选项目**：项目卡片与「已选项目」清单都有**跑马灯流光边框**（`.wizard-item-card.selected`、`.wiz-sel-row`，共用 `wizSpin` + `wizGlow`）。
- **全局**：背景漂移光斑、标题流光、导航选中扫光、卡片依次浮入。
- 全部动画遵循 `prefers-reduced-motion`。
- **顾客预约页**：底部滑出弹窗、三步进度点、日期横滑、成功撒花；同样支持减少动效。

---

## 7. 权限与登录

| 能力 | 员工 | 老板 |
|---|---|---|
| 今日工作、开单、预约、客户、流水、价格表 | ✅ | ✅ |
| 经营总览、月度台账、保本测算、会员账务、库存、提成工资、参数 | ❌ | ✅ |

- 老板入口：`?boss=1`（`boss.html` 跳到这里），点 logo 弹密码框。
- 老板密码**由老板在交接时单独提供**（存于 `localStorage['pet_boss_pwd']`，可在参数页修改；不要写进公开仓库或文档）。
- 登录态：`localStorage['pet_boss'] = '1'`。
- 删除订单另有独立密码：`localStorage['pet_delete_pwd']`。
- **注意**：这是「防误操作」级别的权限，不是安全认证；真正的数据保护靠 Supabase RLS。
- **顾客预约页无需登录**，任何人都能提交预约（这是产品设计，不是漏洞）。

---

## 8. 同步与离线机制（排查「保存不了」先看这里）

### 8.1 三个状态量

| 变量 | 含义 |
|---|---|
| `firstSync` | 是否已完成首次云端读取 |
| `cloudOk` | 最近一次云端请求是否成功 |
| `lastSyncError` | 最近一次错误信息（点右上角红色角标可看详情） |

### 8.2 关键行为

- `startSync()`：页面加载时执行；失败进入离线模式，**每 12 秒自动重试**，`online` 事件触发时立即重连，另有 15 秒兜底。
- `ensureCloud()`：**保存前实时探测云端**。过去只看旧的 `cloudOk` 和 `navigator.onLine`，手机网络抖一下就会一直卡在"离线"，导致无法开单；现已改为实际请求一次再决定。
- `transact()`：订单/库存/余额等资金操作必须走这里，内部「读云端 → 校验 → 写回」，失败给可读提示且不丢草稿。
- `doSave()`：普通编辑走这里，450ms 防抖；离线只存本地，恢复后补传。
- `syncBookings()`：独立于工作台数据，单独拉取预约行，见 6.5。

### 8.3 常见报错

| 提示 | 原因 | 处理 |
|---|---|---|
| 连不上云端：请检查手机网络… | 真的连不上，或云端 15 秒超时 | 检查网络，切 Wi-Fi/流量重试；数据不会丢 |
| 云端请求 401/403 | key 失效或 RLS 变更 | 检查 Supabase 项目与 RLS |
| 云端版本持续冲突 | 两台设备高频改同一条数据 | 刷新后重试 |
| 右上角「离线模式」 | 首次同步失败 | 12 秒内自动恢复，或刷新 |
| 预约提交失败 | 顾客网络异常 | 页面会提示重试，不会写脏数据 |

---

## 9. 本地开发与测试（无构建，靠 jsdom）

```bash
npm i jsdom
```

```js
const fs = require('fs');
const { JSDOM } = require('jsdom');
const html = fs.readFileSync('pet.html', 'utf8');

// 1) 抽出主脚本（排除带 src 的外链脚本）
const re = /<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/gi;
let m, scripts = [];
while ((m = re.exec(html))) scripts.push(m[1]);
const main = scripts.filter(s => s.includes('function renderToday')).pop();

// 2) 建 DOM 并补 polyfill
const dom = new JSDOM(html, { runScripts: 'outside-only', pretendToBeVisual: true, url: 'http://localhost/' });
const w = dom.window;
w.fetch = () => Promise.reject(new TypeError('offline'));
w.matchMedia = w.matchMedia || (() => ({ matches:false, addListener(){}, removeListener(){}, addEventListener(){}, removeEventListener(){} }));

// 3) 关键：主脚本里的 let/const 不挂 window，跨 eval 访问不到。
//    要验证内部状态（S / posDraft 等），把测试代码拼在 main 后面同一次 eval 执行。
w.eval(main + testCode);
```

**mock 云端时要注意：** `writeRemote()` 需要返回带 `updated_at` 的行（`Prefer: return=representation`），否则 `transact()` 会判定写入失败并回滚。

**已有测试覆盖（可复现）：**
- 员工头像渲染（4 例）
- 已选项目高亮 / 跑马灯标记（10 例）
- 开单完成页撒花与鼓励语（12 例）
- 离线→在线自动恢复提交（5 例）
- **顾客预约导入：建档客户/宠物/预约、去重、回写标记（15 例）**

**改完必做：**
```bash
node --check /tmp/main.js     # 先抽出来再检查语法
```
CSS 改动可用 postcss 解析校验，避免少一个括号导致整段样式失效。

---

## 10. 修改指引

### 加一个菜单页（pet.html）
1. `TABS` 数组加一项：`['key','显示名', 是否老板专属(0/1), '分组名']`
2. 页面加 `<section id="sec-key" class="hidden">…</section>`
3. 写 `renderKey()`
4. 在 `render()` 的映射表注册 `{ ..., key: renderKey }`
5. 分组名会自动变成菜单里的小徽章

### 改顾客预约页的服务项目
改 `book.html` 里的 `SERVICES` 数组：

```js
{id:'wash', name:'基础洗护', desc:'洗澡 + 吹干 + 梳毛'}
```
`id` 要与 `ICONS` 的键对应，否则回退到默认爪印图标。图标是内联 SVG，不依赖 emoji。

### 改可预约时段 / 营业时间
`book.html` 的 `SHOP.openTime` / `SHOP.closeTime`（小时），页面底部文案在 `.shop` 区块。

### 改开单完成鼓励语
`CHEER_LINES`（第 829 行附近），自动随机、避免连续重复。

### 改首页激励语
老板可在「参数与备份」页编辑（`localStorage['pet_motivations']`），默认值在 `DEFAULT_MOTIVATIONS`。

### 改配色
CSS 变量在样式表开头：`--brand1`、`--brand2`、`--good`、`--grad`。

### 备份与恢复
「参数与备份」页可导出/导入完整 JSON。**每次大改前先导出一次。**

---

## 11. 风险与注意事项

1. **单文件 3000+ 行**，改动先搜索定位、小步修改，改完立刻 `node --check`。
2. **`innerHTML` 拼接**为主，新增字段记得 `esc()` 转义。
3. **不要手工改云端 `data`**，结构由 `defaultState()` + `mergeStates()` 决定。
4. **软删除**：用 `_del:true`，不要真删数组元素。
5. **三站要同步**，Pages 有 1~2 分钟延迟。
6. **Supabase 免费额度**：长期无访问可能暂停，表现是所有请求超时。
7. **移动端优先**：375px 宽度先验证，点击区不小于 44px。
8. **RLS 限制（重要）**：当前 anon key **不能 DELETE** 表里的行（DELETE 返回 204 或空数组，但实际 0 行被删），只能 INSERT / SELECT / UPDATE。清理测试数据只能 `PATCH` 改写内容，删不掉。若需要真删除，得用 Supabase 控制台或 service_role key。

---

## 12. 顾客预约功能的实现细节（接手重点）

### 12.1 为什么预约单独存行，而不是塞进工作台那份 JSON

工作台的 `data` 是一整份 JSON，改它必须「先读整份 → 改 → 写回」。如果让顾客端这么做：

- 顾客端必须先 GET 整份数据 → **营业额、客户手机号、员工工资全暴露给任何打开页面的人**；
- 多个顾客同时提交会互相覆盖。

所以改成：**每条预约独立一行，`workspace_id` 用前缀 + 时间戳 + 随机串，顾客端只 INSERT。** 代价是工作台要多一步拉取和导入。

### 12.2 导入流程（`syncBookings`）

```
GET /rest/v1/workbench_data?workspace_id=like.ajie-pet-book-*&select=*
   ↓ 过滤 data.type==='booking' && data.imported !== true
对每一条：
   transact(() => {
     按手机号找客户 → 没有就新建
     按「客户+宠物名」找宠物 → 没有就新建（含猫/狗判断）
     同一客户同一时间已有预约 → 跳过
     否则 push 一条 status='待到店' 的预约
   })
   ↓
PATCH 该行 data.imported = true
```

- `transact()` 保证「客户建档 + 宠物建档 + 预约」是一个原子提交，不会出现只建了一半的情况。
- 并发安全：多台设备同时导入时，`transact` 的版本比对会让其中一台重试，`imported` 标记最终一致；即便偶发重复，6.5 的去重规则也会拦住同客户同时间的重复预约。

### 12.3 已知限制（可以后续优化）

1. **预约行只增不删**（受 RLS 限制），表会缓慢增长。当前量级（每天几条）无影响；若将来量大，可在查询里加过滤条件减少传输，或改用独立表 + service_role 清理。
2. **拉取是全量的**（每次拉所有 `ajie-pet-book-*` 行再前端过滤）。预约超过几百条后建议改成只拉未导入的。
3. **顾客端不校验档期余量**，理论上多人可约同一时段；靠电话确认兜底。若要精确控位，需增加「查询已约时段」的只读接口（会引入隐私设计问题，需单独评估）。
4. **预约页服务项目与工作台价格表不联动**，改价需两边分别维护。

---

## 13. 近期改动记录

| 日期 | 改动 |
|---|---|
| 2026-12-17 | **新增顾客自助在线预约页 `book.html`**；工作台新增 `syncBookings` 自动接入预约、建档客户与宠物 |
| 2026-12-16 | 修复保存误报「需要联网」：保存前实时探测云端，恢复网络后自动重连 |
| 2026-12-16 | 已选项目（卡片 + 已选清单）加跑马灯流光边框 |
| 2026-12-16 | 顶部菜单重设计：毛玻璃分段卡片、组名徽章、手机端横滑 |
| 2026-12-16 | 开单完成页加撒花动画 + 10 条随机鼓励语 |
| 2026-12-16 | 分步开单已选项目加深色高亮 + 「✓ 已选」角标 |
| 2026-12-16 | 「快速开始」开单卡片移到工作台最顶部 |
| 2026-12-16 | 员工专属 SVG 头像（凯 / 超 / 美容师） |
| 更早 | 外聘美容师分成、员工分工、分步开单向导、订单卡片式 UI |

---

## 14. 交接清单

- [ ] Supabase 项目控制台权限（`aofcpsdmdzvzsfdvisxu`）
- [ ] Trae 站点权限（site-id `37pjlmqvjy9tj4zasb1`）
- [ ] GitHub 仓库 `xiaosong2011/ajie-workbench` 写权限
- [ ] 老板密码与删除订单密码（请老板单独提供，勿写入文档）
- [ ] 确认顾客预约链接已对外发布（门店二维码 / 朋友圈）
- [ ] 上线前从「参数与备份」导出一份最新数据 JSON 留档

有问题先查第 6 章（业务规则）和第 8 章（同步机制），90% 的疑问都在里面。
