> For English version, see [English](README.md)

# Custom Stack Cards

[![Release](https://img.shields.io/github/v/release/PraxiGEN/custom-stack-cards)](https://github.com/PraxiGEN/custom-stack-cards/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/PraxiGEN/custom-stack-cards/blob/main/LICENSE)
[![Marketplace](https://img.shields.io/badge/Marketplace-Available-blue.svg)](https://www.hacs.xyz/docs/marketplace/)

**Custom Stack Cards** 是 Home Assistant 的自定义卡片库，提供**垂直**、**水平**、**网格**三种堆叠卡片。它把多张卡片合并进同一张 `<ha-card>`，自动去除子卡的边框与阴影，支持自定义样式并保留原生 UI 编辑器，让仪表盘更简洁。

## 🖼️ 效果预览

<a href="img/AdGuardHome.jpeg"><img src="img/AdGuardHome.jpeg" alt="AdGuardHome 预设示例" width="420"></a> <a href="img/Portainer.jpeg"><img src="img/Portainer.jpeg" alt="Portainer 预设示例" width="420"></a>

## ✨ 核心特性

- **三种堆叠模式**：垂直 `custom:vertical-stack-in-card`、水平 `custom:horizontal-stack-in-card`、网格 `custom:grid-stack-in-card`
- **子卡尺寸控制**：子卡通过 `grid_options` 控制宽 / 高占比或跨轨（自 `v1.1.x` 起）
- **自定义样式**：`styles.card` 支持任意 CSS 属性（仅 YAML，见注意事项）
- **原生编辑器兼容**：保留卡片的可视化编辑器，可直接在 UI 中添加与配置子卡
- **简洁外观**：去除子卡默认的边框、阴影与背景
- **Sections 视图支持**：内置 `getGridOptions`，默认适配 Sections 视图
- **双语界面**：卡片选择器名称与空状态提示随 Home Assistant 语言显示中文 / 英文

## 📦 安装

### 通过 HACS 安装（推荐）

卡片已在 HACS 默认市场中；点击下方按钮一键打开，或手动搜索安装：

[![在 Home Assistant 社区商店中打开 Custom Stack Cards。](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=PraxiGEN&repository=custom-stack-cards&category=plugin)

手动操作：打开 Home Assistant → **HACS** → 搜索 **Custom Stack Cards** → 点击**下载**。

### 手动安装

1. 从 [Release](https://github.com/PraxiGEN/custom-stack-cards/releases) 下载 `custom-stack-cards.js`，或使用最新构建产物。
2. 将文件复制到 Home Assistant 配置目录（`<config>`）下的 `www/` 文件夹；若不存在请先创建。
3. [添加资源引用](https://my.home-assistant.io/redirect/lovelace_resources/)：进入 **设置 → 仪表盘 → ⋮ → 资源**，点击 **+ 添加资源**，URL 填 `/local/custom-stack-cards.js?v=1.1.4`，资源类型选 **JavaScript Module**。
4. 刷新浏览器缓存；若仍未生效，重启 Home Assistant。

### 添加卡片

在 Lovelace 仪表盘添加卡片，选择**垂直堆叠卡片** / **水平堆叠卡片** / **网格堆叠卡片**（`custom:vertical-stack-in-card`、`custom:horizontal-stack-in-card`、`custom:grid-stack-in-card`），然后通过编辑器添加子卡。

## ⚙️ 配置

```yaml
type: custom:vertical-stack-in-card
title: 客厅
cards:
  - type: sensor
    entity: sensor.temperature
  - type: sensor
    entity: sensor.humidity
```

| 配置项 | 类型 | 适用 | 说明 |
| --- | --- | --- | --- |
| `type` | string | 全部 | `custom:vertical-stack-in-card`、`custom:horizontal-stack-in-card` 或 `custom:grid-stack-in-card` |
| `title` | string | 全部 | 卡片标题（可选） |
| `cards` | array | 全部 | 子卡列表（必填） |
| `columns` | number | 仅网格 | 网格轨道数，默认 `1`；子卡跨轨数不超过该值 |
| `square` | boolean | 仅网格 | 行高相等（`grid-auto-rows: 1fr`） |
| `grid_options` | object | 全部 | 父卡自身的网格尺寸声明，支持 `rows`（如 `rows: 4`） |
| `styles` | object | 全部 | 自定义样式，仅 `styles.card` 生效；键名下划线转连字符；仅 YAML 配置 |

## 📐 子卡尺寸控制

> 自 `v1.1.x` 起支持，灵感来自 [`nested-lovelace-card`](https://github.com/Liquidmasl/nested-lovelace-card#child-card-sizing-with-grid_options)。

在**子卡自己的配置**里写 `grid_options`，可控制该子卡在父卡内占用的宽度、高度或跨轨数。字段名对齐 HA Sections 视图的 `grid_options`，但 `columns` / `rows` 的含义随堆叠模式不同：

| 模式 | 子卡 `grid_options` | 效果 |
| --- | --- | --- |
| 垂直 | `rows` | 最小高度为 `rows` 行（行高 `--row-height` 默认 56 px，行距 `--row-gap` 默认 8 px）；未设置按内容高度 |
| 水平 | `columns` | 取 1–12，占 12 份宽度中的对应份数（已扣除列间距）；未设置时与其他未设置子卡均分 |
| 网格 | `columns` / `rows` | 跨轨数（`grid-column: span N` / `grid-row: span N`），默认 `1`；`columns` 不超过父卡 `columns` 轨道数 |

> 垂直模式下，子卡 `rows` 只设定最小高度、不会按比例拉伸；父卡默认按所有子卡 `rows` 之和给出最小高度，也可在**父卡**写 `grid_options.rows` 固定整张卡片的高度。

### 垂直堆叠 — `rows`

```yaml
type: custom:vertical-stack-in-card
cards:
  - type: entities
    entities: [...]
    grid_options:
      rows: 2        # 最少占两行高度
  - type: gauge
    entity: sensor.temperature
    grid_options:
      rows: 1
```

### 水平堆叠 — `columns`

```yaml
type: custom:horizontal-stack-in-card
cards:
  - type: weather-forecast
    entity: weather.home
    grid_options:
      columns: 8     # 占 12 份宽中的 8 份（2/3）
  - type: custom:mini-graph-card
    # 未设置 columns → 与其余未设置子卡均分剩余宽度
```

### 网格堆叠 — `columns` / `rows`

```yaml
type: custom:grid-stack-in-card
columns: 12          # 网格轨道数（默认 1）
square: true         # 可选：行高相等
cards:
  - type: entities
    entities: [...]
    grid_options:
      columns: 6     # 横跨 6 条轨道（半宽）
  - type: gauge
    entity: sensor.temperature
    grid_options:
      columns: 6
```

## ⚠️ 注意事项

- `styles` 仅作用于根卡片，且只读取 `styles.card`；子卡片样式请使用 `card_mod` / `uix`。
- `styles` 仅支持 YAML 配置，可视化编辑器中不保留。
- 网格模式下子卡 `grid_options.columns` 超过父卡 `columns` 时会按轨道数截断。
- 容器内尚无子卡时会显示双语空状态提示；添加子卡后自动消失。

## 🔗 更多


- **原始项目：** [ofekashery/vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card)，感谢原作者 [ofekasher](https://github.com/ofekasher) 的开源贡献。
- **贡献：** 欢迎提交 Issues 或 Pull Requests，参与前请阅读 [CONTRIBUTING.md](https://github.com/PraxiGEN/.github/blob/main/CONTRIBUTING.md)。
- **AI 协作：** 在 AI 编码助手协助下完成开发。
- **许可：** [MIT](LICENSE)

## ⭐ 支持

如果它帮到了您，欢迎点个 Star，也欢迎分享给需要的朋友。