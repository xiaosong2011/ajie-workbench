# Happy 小狗宠物店 · 经营工作台 — 项目交接文档

> 交接对象：接手维护的下一位程序员
> 最后更新：2026-12-16
> 维护建议先读「第 2 章 技术架构」和「第 6 章 业务规则」，这两处最容易踩坑。

---

## 1. 项目速览

一套给宠物店用的**单页经营管理工具**，跑在手机浏览器上，员工给狗洗澡/美容时开单记账，老板看营收、提成、库存和保本。

| 项目 | 说明 |
|---|---|
| 产品名 | Happy 小狗宠物店 · 经营工作台 |
| 形态 | 单个 HTML 文件（`pet.html`，约 307 KB），内联全部 CSS 与 JS |
| 用户 | 宠物店老板 1 人 + 员工 2~3 人 |
| 终端 | 手机为主（竖屏），电脑可用 |
| 数据 | 云端 Supabase（唯一数据源），本地 localStorage 只做缓存 |
| 后端 | 无自建服务器，纯前端 + Supabase REST |

**核心特点：没有构建流程。** 改完 `pet.html` 直接上传就是最新版，不需要 npm build、不需要打包。

---

## 2. 技术架构

### 2.1 运行时构成

```
pet.html
 ├─ <style>  全部自定义 CSS（约 300 条规则，含动画）
 ├─ Tailwind CDN（class 工具类，不参与构建）
 ├─ 内联 SVG（logo、宠物图标、员工头像）
 └─ <script> 单段主脚本（约 230 KB），无框架、无模块化
```

- **没有 React/Vue**，全部是原生 DOM + 字符串模板拼接 `innerHTML`。
- **没有打包器**，没有 `node_modules` 依赖。
- 唯一外部依赖：`https://cdn.tailwindcss.com`（离线时样式部分失效，但内联 CSS 保证核心可用）。

### 2.2 数据流

```
用户操作 → 修改内存状态 S → changed() 标记变更
   ├─ saveLocal()      写 localStorage['pet_calc_v2']（离线兜底）
   └─ queueSave()      450ms 防抖 → doSave() → 写入 Supabase
                                    ↓
                          其他设备 12 秒轮询 / 窗口 focus 时拉取最新
```

- **内存状态 `S`**：全店数据的唯一内存副本，详见第 4 章。
- **多端合并**：`mergeStates()` + `_fieldTs`（字段级时间戳）解决两台设备同时改数据时的冲突。
- **资金/库存操作走 `transact()`**：读云端 → 校验 → 写回，最多重试 4 次，保证不重复扣库存、不重复记账。

### 2.3 云端配置（`pet.html` 第 549–551 行）

```js
const SB_URL = 'https://aofcpsdmdzvzsfdvisxu.supabase.co';
const SB_KEY = 'sb_publishable_fPeWq7ZPmMAGhNtEIgKqAg_l4oiZK7Y'; // 前端公开 anon key
const WS = 'ajie-pet', TABLE = 'workbench_data', LKEY = 'pet_calc_v2';
```

- 数据表 `workbench_data`，字段：`workspace_id`（值固定 `ajie-pet`）、`data`（jsonb，整份状态）、`updated_at`（乐观锁版本号）。
- 这条 key 是**公开 anon key**，前端必然暴露。真正的安全边界在 Supabase 的 RLS 策略，**接手后建议检查/收紧 RLS**。

---

## 3. 线上地址与发布

### 3.1 三个地址

| 用途 | 地址 |
|---|---|
| 主站（Trae 静态托管） | https://37pjlmqvjy9tj4zasb1.traesite.cn/ |
| 备用站（GitHub Pages） | https://xiaosong2011.github.io/ajie-workbench/pet.html |
| 源码仓库 | https://github.com/xiaosong2011/ajie-workbench （main 分支，Pages 源 = main/root） |

- 主站根路径 `/` 即 `pet.html` 内容（部署时重命名为 `index.html`）。
- `boss.html` 是一个跳转页，跳到 `pet.html?boss=1`（老板入口）。
- **两个站必须同步**，否则员工两台设备看到不同版本。

### 3.2 发布流程 A：Trae 静态站

```bash
TD=/data/user/plugins/trae-remote-official/deployment/0.0.58/skills/deployment/scripts/trae-deploy

# 1) 准备目录：必须包含 public/ 子目录
dir=$(mktemp -d)/trae-deploy && mkdir -p "$dir/public"
cp pet.html "$dir/public/index.html"      # 注意重命名为 index.html
cp boss.html "$dir/public/boss.html"
printf '{}' > "$dir/exec-config.json"

# 2) 创建部署
sh "$TD" deployments create \
  --site-id 37pjlmqvjy9tj4zasb1 \
  --title "本次改动一句话" \
  --description "来源 /workspace/pet.html。本次变更：……。StaticWeb，入口 public/index.html。" \
  --type static-web \
  --source-dir "$dir" \
  --execution-config "$dir/exec-config.json" \
  --app-tags 123,134

# 3) 等待完成（返回 status=9 / progress=100 即成功）
sh "$TD" deployments wait --deployment-id <上一步返回的 deployment_id>
```

**已知坑：**
- 脚本没有可执行权限，必须用 `sh` 调用。
- 参数是 `--source-dir`（不是 `--dir`），且必须传 `--execution-config` 和 `--app-tags 123,134`。
- 源目录里必须有 `public/` 子目录，否则校验失败。
- 部署返回的 JSON 前面会混入进度文本（`validating...`/`uploading...`），解析时先找第一个 `{`。

### 3.3 发布流程 B：GitHub Pages

```bash
export GH_CONFIG_DIR=/workspace/.gh     # 沙箱会重置 /root，凭据放持久目录
git clone https://github.com/xiaosong2011/ajie-workbench /tmp/wb
cd /tmp/wb
cp /workspace/pet.html ./pet.html && cp /workspace/boss.html ./boss.html
git add -A && git commit -m "说明" && git push origin HEAD
```

**已知坑：**
- 每轮沙箱重置后要 `gh auth setup-git`（全局 gitconfig 也会丢），否则 push 报 `could not read Username`。
- Pages 构建有 **1~2 分钟延迟**。判断是否生效：先查
  `https://raw.githubusercontent.com/xiaosong2011/ajie-workbench/main/pet.html`（几乎即时），
  再轮询 Pages 地址。
- `raw.githubusercontent.com` 有 CDN 缓存，必要时加 `?t=$(date +%s)` 破缓存。

---

## 4. 数据模型（内存状态 `S`）

`defaultState()`（第 691 行）定义了完整结构：

```js
S = {
  schemaVersion: 2,

  // 业务主数据
  orders:        [],  // 订单（含已完成/退款）
  flows:         [],  // 每日流水（每条订单拆出的收入明细）
  customers:     [],  // 客户
  pets:          [],  // 宠物
  careEvents:    [],  // 疫苗/驱虫/护理提醒
  appointments:  [],  // 预约
  serviceCatalog:[],  // 服务项目与价格
  products:      [],  // 商品
  stockMoves:    [],  // 出入库流水
  memberTxns:    [],  // 会员余额变动
  memberCards:   [],  // 次卡
  cardTxns:      [],  // 次卡核销记录
  commissions:   [],  // 提成明细
  ledger:        {},  // 月度台账

  // 经营参数
  params: {
    rent:1800, water:1200, salaryMM:4000, salaryStaff:4000, otherFixed:300,
    fixedCustom:[], priceSmall:55, priceLarge:120, priceBoard:80, priceGoods:60,
    ratioWash:.85, ratioBoard:0, ratioGoods:.15, days:30
  },
  manualMargin: '',

  // 员工
  staffList:   ['妹妹','洗护师'],  // 线上实际为 ['超','凯','美容师']
  staffSalaries:{},               // 底薪
  staffRoles:  {},                // 角色：''|'洗护师'|'洗护兼美容'|'美容师'|'老板'|'店长'|'前台'|'助理'|'其他'
  staffRates:  {},                // 自定义洗护提成比例（覆盖默认 15%）

  // 多端合并用字段级时间戳（勿手动改）
  _fieldTs: { params:{}, ledger:{}, manualMargin:0, staffList:0,
              staffSalaries:{}, staffRoles:{}, staffRates:{} }
}
```

**删除约定：** 所有记录用软删除 —— 置 `_del: true`，不要从数组里 splice 之后直接上传；读取时统一走 `active('orders')` 这类过滤函数。

**订单对象关键字段：**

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

---

## 5. 代码结构地图

`pet.html` 主脚本按区块组织，搜索注释锚点即可定位：

| 区块 | 关键函数 / 说明 |
|---|---|
| 路由与导航 | `TABS`、`SECTIONS`、`go(t)`、`applyRole()`、`render()` |
| 状态与存储 | `defaultState()`、`saveLocal()`、`loadLocal()`、`changed()` |
| 云端同步 | `sbFetch()`、`readRemote()`、`writeRemote()`、`doSave()`、`transact()`、`ensureCloud()`、`startSync()`、`mergeStates()` |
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

---

## 6. 业务规则（最重要，改代码前必读）

### 6.1 员工角色体系

角色定义 `STAFF_ROLES`（第 1703 行）：`老板 / 店长 / 洗护师 / 洗护兼美容 / 美容师 / 前台 / 助理 / 其他`。

| 角色 | 能否做洗护 | 能否做美容 | 提成 |
|---|---|---|---|
| 洗护师（如 超、凯） | ✅ | ❌ | 洗护金额 × 15% |
| 洗护兼美容 | ✅ | ✅ | 洗护 15%；美容按项目设定 |
| 美容师（外聘） | ❌ | ✅ | **不提成，钱直接给本人** |

- 洗护默认提成率：`WASH_COMMISSION_RATE = 0.15`（第 570 行）。
- `staffWashRate(name)`：优先取 `staffRates[name]`，没配就按角色决定（美容师 = 0）。
- 员工性别/形象仅用于头像展示，不影响业务。

### 6.2 分步开单向导（4 步）

```
① 找客户（搜名字/手机，或新建客户+宠物）
② 选项目（分类 chips：洗护 / 美容 / 其他服务 / 商品；按体重过滤档位）
③ 选员工（洗护师只做洗护；美容可选美容师或"洗护兼美容"）
④ 收款（微信/支付宝/现金/银行卡/美团/其他 + 余额 + 次卡，可组合）
       ↓
   完成页：撒花 + 对勾 + 随机鼓励语
```

代码入口：`startOrderWizard()` → `renderWizardResults/Items/Staff/Payment()`。

### 6.3 外聘美容师结算（**最容易算错，重点**）

规则：**美容师报的价已经包含洗护钱**，客户只按美容价付一次。

```
客户付：美容价（例如 ¥198）
      ├─ 洗护部分（本店收入）= 洗护项目价，若未选洗护则按体重档位自动取基础洗护价
      └─ 美容师拿走 = 美容价 − 洗护钱（记为 order.externalPay）
```

实现要点：
- `syncIncludedWash(items)`：检测到外聘美容师时，把洗护行标记 `included = true`（不计入订单合计，金额已含在美容价里）。
- `orderFlowAmounts(o)`：每日流水**只记本店洗护那部分**，美容师那份从营收里剔除。
- 提成：洗护师按「洗护金额 × 15%」拿；美容师那条线提成为 0。
- **凯是自家人**（角色=洗护师），做美容时**不做扣减**，全额算店内收入；他有专属项目「阿凯美容 ¥100」，选凯做美容会自动替换成该项目。

### 6.4 金额口径

| 函数 | 含义 |
|---|---|
| `orderItemNet(it)` | 单行实收；`it.included` 时返回 0 |
| `orderGross(o)` | 原始合计，自动跳过 `included` 行 |
| `orderFlowAmounts(o)` | 写入流水的金额（洗护只算本店那份） |
| `posTotal()` | 向导里当前草稿的应收合计 |

### 6.5 工作台首页顺序

今日工作台 `renderToday()` 的区块顺序**老板明确要求**过：

1. **快速开始**（开单按钮，置顶）
2. KPI 数字（营收/预约/完成率/洗护单数/护理提醒）
3. 每日一句激励语
4. 今日流水明细
5. 预约、支付方式、员工洗护量、时段分布
6. 护理提醒、库存预警

不要擅自把「快速开始」往下挪。

### 6.6 员工头像

三位员工是手绘 SVG，不是 emoji：

```js
KAI_SVG   // 凯：帅气清爽小伙，蓝衣
CHAO_SVG  // 超：戴圆眼镜的男孩，绿衣
MEI_SVG   // 美容师：长发小姐姐，粉衣
STAFF_AVATAR_MAP = { '凯':{...}, '超':{...}, '美容师':{...} }
avatarMarkup(name, size)  // 统一输出容器 + SVG
```

- 新员工没有专属 SVG 时，`staffAvatar()` 按索引回退到 emoji（`STAFF_EMOJI`）。
- 头像出现在：向导选员工按钮、员工名单、订单卡片、工资/提成页。

### 6.7 情绪价值与动效（老板明确要求的体验）

- **开单完成页**：撒花彩纸（`cheerConfettiHtml()` 生成 18 个粒子）+ 对勾光环 + 随机鼓励语（`CHEER_LINES`，10 条，避免连续重复）。
- **已选项目**：项目卡片和「已选项目」清单条目都有**跑马灯流光边框**（`.wizard-item-card.selected`、`.wiz-sel-row`，共用 `wizSpin` + `wizGlow` 动画）。
- **全局**：背景漂移光斑、标题流光、导航选中扫光、卡片依次浮入（`staggerFx()`）。
- 全部动画遵循 `prefers-reduced-motion`，用户关掉动效时自动静止。

---

## 7. 权限与登录

| 能力 | 员工 | 老板 |
|---|---|---|
| 今日工作、开单、预约、客户、流水、价格表 | ✅ | ✅ |
| 经营总览、月度台账、保本测算、会员账务、库存、提成工资、参数 | ❌ | ✅ |

- 老板入口：`?boss=1`（`boss.html` 就是跳转到这里），点 logo 弹密码框。
- 老板密码**由老板在交接时单独提供**（存于 `localStorage['pet_boss_pwd']`，可在参数页修改；不要写进公开仓库或文档）。
- 登录态：`localStorage['pet_boss'] = '1'`。
- 删除订单另有独立密码：`localStorage['pet_delete_pwd']`。
- **注意**：这是「防误操作」级别的权限，不是安全认证；真正的数据保护靠 Supabase RLS。

---

## 8. 同步与离线机制（排查「保存不了」先看这里）

### 8.1 三个状态量

| 变量 | 含义 |
|---|---|
| `firstSync` | 是否已完成首次云端读取 |
| `cloudOk` | 最近一次云端请求是否成功 |
| `lastSyncError` | 最近一次错误信息（点右上角红色角标可看详情） |

### 8.2 关键行为

- `startSync()`：页面加载时执行，成功则 `cloudOk = true`；失败则进入离线模式，**每 12 秒自动重试**，`online` 事件触发时立即重连，另有 15 秒兜底重连。
- `ensureCloud()`：**保存前实时探测云端**。这是 2026-12 修复的重点 —— 过去只看旧的 `cloudOk` 和 `navigator.onLine`，手机网络抖一下就会一直卡在"离线"，导致无法开单。现在改为实际请求一次再决定。
- `transact()`：订单/库存/余额等资金操作必须走这里，内部是「读云端 → 校验 → 写回」，失败会给出可读提示，且不会丢草稿数据。
- `doSave()`：普通编辑（改价格、改客户资料等）走这里，450ms 防抖；离线时只存本地，恢复后自动补传。

### 8.3 常见报错

| 提示 | 原因 | 处理 |
|---|---|---|
| 连不上云端：请检查手机网络… | 真的连不上，或云端 15 秒超时 | 检查网络，切 Wi-Fi/流量重试；数据不会丢 |
| 云端请求 401/403 | Supabase key 失效或 RLS 策略变更 | 检查 Supabase 项目与 RLS |
| 云端版本持续冲突 | 两台设备同时高频改同一条数据 | 刷新后重试，通常自动恢复 |
| 右上角显示「离线模式」 | 首次同步失败 | 12 秒内自动恢复，或刷新页面 |

---

## 9. 本地开发与测试（无构建，靠 jsdom）

项目没有测试框架，历史做法是用 jsdom 跑内联脚本做冒烟测试：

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

// 3) 注意：主脚本里的 let/const 不挂 window，跨 eval 访问不到。
//    想验证内部状态（S / posDraft 等），把测试代码拼到 main 后面，在同一次 eval 中运行。
w.eval(main + testCode);
```

**已有的测试样例（可复现）：**
- 员工头像渲染（4 例）
- 已选项目高亮 / 跑马灯标记（10 例）
- 开单完成页撒花与鼓励语（12 例）
- 离线→在线自动恢复提交（5 例）

**改完必做：**
```bash
node --check /tmp/main.js     # 先抽出来再检查语法
```
CSS 改动可用 postcss 解析校验，避免少一个括号导致整段样式失效。

---

## 10. 修改指引（常见需求怎么做）

### 加一个菜单页
1. `TABS` 数组加一项：`['key','显示名', 是否老板专属(0/1), '分组名']`
2. 页面 HTML 里加 `<section id="sec-key" class="hidden">…</section>`
3. 写 `renderKey()` 函数
4. 在 `render()` 的映射表里注册：`{ ..., key: renderKey }`
5. 分组名会在菜单里自动变成小徽章

### 改员工名单 / 角色
在「提成与工资」页操作（老板模式），或直接改 `S.staffList`、`S.staffRoles`。新员工没有专属头像会自动用 emoji。

### 改开单完成鼓励语
`CHEER_LINES`（第 829 行附近）数组，直接改文案即可，会自动随机、避免连续重复。

### 改首页激励语
老板可在「参数与备份」页编辑（存 `localStorage['pet_motivations']`），默认值在 `DEFAULT_MOTIVATIONS`。

### 改配色 / 主题色
CSS 变量在样式表开头：`--brand1`、`--brand2`、`--good`、`--grad` 等。改这几个就能全局换色。

### 备份与恢复数据
「参数与备份」页可导出/导入完整 JSON。**强烈建议每次大改前先导出一次。**

---

## 11. 风险与注意事项

1. **单文件 3000+ 行**，改动务必先搜索定位、小步修改，改完立刻 `node --check`。
2. **`innerHTML` 拼接**为主，新增字段记得 `esc()` 转义，避免引号截断。
3. **千万别直接改云端 `data` 字段**，结构由 `defaultState()` + `mergeStates()` 决定，手工改容易造成字段缺失。
4. **软删除**：删除记录用 `_del:true`，不要真删数组元素。
5. **两站要同步**，且 GitHub Pages 有 1~2 分钟延迟，验证别着急。
6. **Supabase 免费额度**：长期无访问可能被暂停，表现就是所有请求超时；去控制台恢复即可。
7. **移动端优先**：所有改动先在 375px 宽度检查，按钮点击区不小于 44px。

---

## 12. 近期改动记录

| 日期 | 改动 |
|---|---|
| 2026-12-16 | 修复保存误报「需要联网」：改为保存前实时探测云端，恢复网络后自动重连 |
| 2026-12-16 | 已选项目（卡片 + 已选清单）加跑马灯流光边框 |
| 2026-12-16 | 顶部菜单重设计：毛玻璃分段卡片、组名徽章、手机端横滑 |
| 2026-12-16 | 开单完成页加撒花动画 + 10 条随机鼓励语 |
| 2026-12-16 | 分步开单已选项目加深色高亮 + 「✓ 已选」角标 |
| 2026-12-16 | 「快速开始」开单卡片移到工作台最顶部 |
| 2026-12-16 | 员工专属 SVG 头像（凯 / 超 / 美容师） |
| 更早 | 外聘美容师分成、员工分工、分步开单向导、订单卡片式 UI |

---

## 13. 交接清单

- [ ] Supabase 项目控制台权限（`aofcpsdmdzvzsfdvisxu`）
- [ ] Trae 站点权限（site-id `37pjlmqvjy9tj4zasb1`）
- [ ] GitHub 仓库 `xiaosong2011/ajie-workbench` 写权限
- [ ] 老板密码与删除订单密码（请老板单独提供，勿写入文档）
- [ ] 上线前从「参数与备份」导出一份最新数据 JSON 留档

有问题先查本文档第 6 章（业务规则）和第 8 章（同步机制），90% 的疑问都在里面。
