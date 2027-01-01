# 摆烂克苏鲁角色卡（GOC-CS）

Character Sheet for Goofing off Cthulhu TRPG.

在线使用：[GOC-CS](https://zdleeeeee.github.io/GOC-CS)

## 1. 项目设计

项目的全部代码位于 [index.html](index.html)，采用原生 HTML、CSS 和 JavaScript。页面可以直接在浏览器打开，也可以部署到 GitHub Pages 等静态网站托管服务，无需构建工具、第三方运行时或后端服务。

页面支持两种使用方式：

- 独立模式：个人多角色管理、头像裁切、自动保存、JSON 导入导出、打印。
- 回声岛外链模式：单角色车卡、独立草稿、Relay 提交、审卡和再编辑时的状态恢复。

HTML 定义固定界面和输入栏，CSS 负责视觉样式、响应式布局及打印版式，JavaScript 负责动态领域、表单状态、规则计算和平台接口。

## 2. 角色数据与存档

角色对象由四个部分组成。导出的 JSON 在此基础上增加 format 和 version 字段。

```json
{
  "format": "摆烂克苏鲁",
  "version": 2,
  "fields": {
    "name": "示例调查员",
    "appearance": "一名研究古代遗址的考古学家",
    "drive": "揭开古老遗址的秘密",
    "fate": "3",
    "hp": "6",
    "san": "9",
    "domain-0": "2",
    "domain-1": "3",
    "domain-2": "1",
    "domain-3": "1",
    "domain-4": "0",
    "domain-5": "2",
    "domain-6": "1",
    "domain-7": "0",
    "domain-8": "0",
    "domain-9": "0",
    "notes": ""
  },
  "traits": [
    ["古代遗物专家", "使用文化鉴宝时，检定值 +1。"]
  ],
  "negative": [],
  "portrait": ""
}
```

- `fields` 的键与 HTML 中带 ID 的输入框对应，值统一保存为字符串。数字在计算和向回声岛提交时转换为 number。
- `traits` 和 `negative` 的每项均为 [名称, 内容]，当前各显示六格。旧存档超出的部分由 `archivedTraits` 保留，导出和回声岛提交时会一并带上。
- `portrait` 存放裁切后的 JPEG Data URL，空字符串表示使用默认头像。
- `roster` 包装多名角色，其结构为 `{ active: 0, cards: [...] }`，active 为当前角色的数组下标。

### 主要数据函数

| 函数 | 职责 |
| --- | --- |
| `blankCard()` | 根据表单初始值创建空白角色 |
| `cardData()` | 读取当前表单和特征，生成角色对象 |
| `showCard(data)` | 将角色对象恢复到表单，并刷新头像和界面 |
| `updateCard()` | 计算生命上限、重绘雷达图、调整输入框高度和打印文字 |
| `saveCard()` | 将表单写入当前角色，刷新列表并持久化 |
| `loadRoster()` / `persistRoster()` | 读取和写入浏览器 localStorage |
| `validCard(data)` | 检查导入文件及回声岛恢复数据的格式、字段、领域值和头像格式 |

新增具有唯一 ID 的输入框后，`fields` 和 `defaultFields` 的自动收集机制会将它纳入读取、保存及恢复。注意当前导入校验要求所有字段存在，因此给已有版本新增字段时，应同时考虑旧数据迁移。

独立版存档的 localStorage 键为 `fate-zed-characters-v1`，同时兼容更早的单角色存档及 FATE-Zed JSON 格式。版本 2 使用 hp、san 表示剩余资源，读取旧存档时 migrateResources() 会将原 hpLoss、sanLoss 转换为上限减去损失量。回声岛模式使用独立的 `goc-cs-echois-draft-v1:` 前缀，按关联规则和创建/再编辑状态区分草稿，避免覆盖独立版角色库。

## 3. 规则与界面

主要规则集中在以下位置：

| 内容 | 代码位置 |
| --- | --- |
| 十项领域及排列顺序 | `names` |
| 领域等级 0–5 | `options`、`validCard()`、`echoisResult()` |
| 命运点初始值 3，理智值初始值及上限 9 | HTML `.numbers`、`echoisResult()` |
| 生命值上限 6／9／12，由搏斗等级决定 | `updateCard()`、`echoisResult()` |
| 特征与负面特征各六格 | `groups`、`traitSlots`、`loadTraits()` |
| 快速骰掷 4dF | `echoisResult()` 的 quickDice |

生命上限由搏斗等级决定，0–1 级为 6，2–3 级为 9，4–5 级为 12。生命值和理智值初始为满值，受到伤害或恐惧时减少。累计损失量等于上限减去当前值。修改搏斗等级时，仅当当前生命值超过新的上限时，将生命值降至该上限。修改派生属性时，界面计算与回声岛提交的数值和公式需要同步修改。

当前允许编辑已成长的角色，提交时检查各项数值范围。初始领域分配方案展示在界面上，由玩家自行遵守。

### 界面实现

- **领域雷达图**：`axisPoint()` 根据领域数量均分角度，`drawRadar()` 使用 Canvas 绘制网格和填充多边形。中心对应 −1，等级 0–5 通过 `(value + 1) / 6` 映射为半径比例。领域下拉框通过绝对定位覆盖在 Canvas 标签处。
- **头像裁切**：头像框的 CSS 变量 `--portrait-ratio` 为 2，对应 2:1。选择文件后，`drawCrop()` 使用 Canvas 根据缩放与横纵位置绘图，确认后生成宽 720 像素的 JPEG，质量参数为 0.82。
- **角色列表**：`updateCharacterList()` 根据 roster 生成按钮，使用淡化头像作背景。选中项通过 aria-current 控制高亮。
- **自动增高输入框**：`fitTextareas()` 根据 scrollHeight、边框及原始高度调整 textarea，窗口大小变化时重新计算。
- **材质和装饰**：`applyLinenTexture()` 在 Canvas 生成可平铺的麻布纹理，并供角色卡和列表共同使用。`drawBackdrop()` 绘制背景触须，遵守系统的减少动态效果偏好。
- **响应式布局**：CSS 在窄屏时将角色列表移到上方，`fitCharacterSidebar()` 根据工具栏实际高度约束列表最大高度。
- **打印**：@media print 定义 A4 横向版式，隐藏角色列表和操作按钮，将多行输入替换成可换行的 print-value 文本。雷达图使用带透明通道的 PNG，头像使用裁切结果，打印前等待两张图片完成解码。

## 4. 回声岛外链模式

回声岛通过 URL 查询参数打开已部署的页面：

| 参数 | 含义 |
| --- | --- |
| `channelId` | 角色结果回传通道，GM 审卡时省略 |
| `relay` | HTTP Relay 端点 |
| `ruleId` | 关联的规则 ID，可选 |
| `stateId` | 审卡或再编辑时的状态恢复通道，可选 |

页面只接受 echois.fun 及其子域名的 HTTPS Relay 地址，且要求 channelId 与 stateId 至少存在一个。普通访问自动使用独立模式。回声岛模式会隐藏角色列表。带 channelId 的链接可编辑和提交，仅带 stateId 的有效链接进入 GM 审卡模式，读取角色并只读展示，隐藏提交、导入和草稿清空功能。

### 提交协议

`echoisResult()` 将本地角色对象转换为回声岛的结果对象。典型结构如下，领域属性在实际提交时会完整生成。

```json
{
  "type": "echoisland-character-result",
  "version": 1,
  "name": "示例调查员",
  "attributes": {
    "命运点": {
      "value": 3,
      "min": 0,
      "pin": true,
      "color": "#b68a36",
      "category": "资源"
    },
    "生命值": {
      "value": 6,
      "min": 0,
      "max": 6,
      "maxFormula": "搏斗 < 2 ? 6 : (搏斗 < 4 ? 9 : 12)",
      "pin": true,
      "color": "#b64e49",
      "category": "资源"
    },
    "理智值": {
      "value": 9,
      "min": 0,
      "max": 9,
      "pin": true,
      "color": "#4b83bd",
      "category": "资源"
    },
    "搏斗": {
      "value": 0,
      "min": 0,
      "max": 5,
      "category": "领域"
    }
  },
  "quickDice": [
    { "name": "命运骰（4dF）", "dice": "4d3-8" }
  ],
  "scope": {
    "形象": "一名考古学家",
    "驱动力": "揭开古老遗址的秘密"
  }
}
```

实际结果额外包含完整的 `creatorState`，其结构与角色导出的 JSON 基本相同，包含字段、特征、负面特征及本地头像引用。

- `attributes` 负责可编辑的数值属性。min、max 用于取值限制，pin 控制置顶，color 控制属性颜色，category 控制分类。maxFormula 使生命值上限随搏斗变化。
- `scope` 负责形象、驱动力、其他，以及合并为文本后的特征和负面特征。
- `quickDice` 提供快捷掷骰。4d3-8 与 4dF 的概率分布等价，完整的检定逻辑可由回声岛上的自定义指令负责。
- `creatorState` 保留原始表单结构，用于审卡与再编辑。

发送请求的 HTTP 方法为 POST，Content-Type 为 application/json，请求体为：

```js
JSON.stringify({
  channelId,
  data: JSON.stringify(result)
})
```

注意 data 的值是 JSON 字符串。提交函数检查 response.ok，并在发送期间锁定按钮、在成功后防止重复提交。回声岛 Relay 收到数据后，平台仍需执行角色校验与保存。

### 草稿和再编辑

新建角色时，页面从当前规则对应的本地草稿恢复；用户每次修改都会自动保存。草稿可以手动清空。

再编辑或 GM 审卡时，`restoreEchoisCharacter()` 向 Relay 发送 GET 请求，将 stateId 作为 channelId 查询参数；验证返回的 creatorState 后，用 `showCard()` 恢复表单。服务器返回的状态优先，恢复失败时禁止提交。GM 审卡不会读取或写入本地角色草稿，也不会向 Relay 发送 POST 请求。

平台的提交包最大为 102400 个字符，scope 中单个字符串最大为 10000 个字符。当前通过 `storeEchoisPortrait()` 将 JPEG 保存在本地，再把随机生成的 portraitRef 写入 creatorState。换浏览器后仍可恢复角色文本和数值，本地保存的头像需要重新提供。当前公开模板协议没有自动将图片转为回声岛立绘差分的字段。

官方指南可用以下命令获取：

```bash
npx -y @echois/cli@latest template guide
```

## 5. 改造成其他 TRPG

复制 index.html 后，建议依次修改以下内容。

1. **规则和字段**：修改姓名之外的角色描述栏、资源栏、领域名称、等级范围、特征结构和初始值。检查字段 ID 是否与数据函数一致。
2. **数值计算**：修改 updateCard() 里的派生属性公式。生命、理智等资源若使用不同机制，需要同时调整输入框标题、上下限及默认值。雷达图等级范围变化时，调整 drawRadar() 的网格圈数、归一化公式和 options。
3. **存档兼容**：为新规则设置独立的 localStorage 键、导出 format 和 version，避免覆盖本项目数据。若字段发生变化，在 validCard() 和读取存档逻辑中考虑旧版本迁移。
4. **回声岛提交**：修改 echoisResult() 的 attributes、scope、quickDice 和 creatorState。派生属性若需要随其他属性实时变化，可使用回声岛支持的 formula 或 maxFormula。确保原始表单可以从 creatorState 无损恢复。
5. **视觉风格**：修改 CSS 中的主题颜色和版式。可以保留列表、头像裁切、输入框自动增高、打印与存档等通用功能。新规则若需要不同的头像宽高比，修改 --portrait-ratio 即可同步改变裁切比例。

## 6. 部署和验证

将 index.html 放在静态网站根目录，GitHub Pages 部署完成后，即可把实际 HTTPS 页面地址填入回声岛外链车卡模板。

每次改动规则或数据结构后，应分别检查：

- 独立访问时新建、切换、删除角色，刷新页面恢复角色和头像，并完成一次 JSON 导出再导入。
- 数值变化时雷达图和派生属性计算同步，长文本自动增高，窄屏及打印预览显示正确。
- 从回声岛打开模板，修改角色后关闭并重新打开，检查草稿恢复。
- 提交一张测试角色，核对属性、颜色、分组、公式、文本和快捷骰；随后使用回声岛的再编辑入口，确认 creatorState 恢复正确。使用 GM 审卡链接（relay、stateId、ruleId，无 channelId）验证角色可正常读取，表单只读且提交按钮隐藏。

平台模板的公开、私密及送审操作在回声岛网页中完成。
