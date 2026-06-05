# rsdata — 遥感数据猎手

给定数据类型和时空范围，自动搜索 50+ 全球及中国数据平台、数据期刊、科研仓库、GitHub、AI 平台、政府开放数据，返回可获取的公开数据集、下载入口、工具仓库。

覆盖光学/SAR/DEM/气象/海洋/大气/夜光/水文/AI 权重等全部遥感子领域。

## 快速开始

这是一个 Claude Code Skill，安装后通过 `/rsdata` 调用：

```
/rsdata 找一下江苏2010-2024年的逐日气温和降水数据
```

```
/rsdata 找一下Sentinel-1的SAR数据覆盖南京2023全年的 --quick
```

```
/rsdata 深入搜索太湖叶绿素a浓度的公开数据集
```

## 功能特性

- **13 类数据源覆盖**：卫星光学、SAR/InSAR、DEM/DEM、气象再分析、海洋、大气、夜光、水文、土地覆盖、夜间灯光、AI 模型权重、地面实测、通用仓库
- **50+ 平台同步搜索**：NASA EarthData、Copernicus、ECMWF、NOAA、中国气象数据网、资源卫星中心、国家青藏高原科学数据中心、Google Earth Engine 等
- **多智能体并行搜索**：标准/深入模式下自动启动 9 路并行 agent（官方平台、中国平台、GitHub、数据期刊、科研仓库、AI 平台、政府开放数据、非正式渠道、论文反向追踪）
- **三层搜索深度**：快速(5条/类) / 标准(10条/类) / 深入(20+条/类)
- **结构化输出**：速览 → 需求解析 → 数据集总览表 → 各数据集详情 → GitHub 工具仓库 → 使用建议
- **中文输出**：全中文报告，中国数据源与全球数据源同等重视

## 文件结构

```
rsdata/
├── SKILL.md                       # 主技能文件
├── README.md                      # 本文件
├── agent-search.md                # 子技能：多智能体并行搜索
├── brainstorming/
│   └── SKILL.md                   # 子技能：结构化需求澄清
├── references/
│   ├── data-sources.md            # A~M 共 13 类数据源矩阵
│   ├── search-flow.md             # 9 步搜索执行流程 + 输出模板
│   └── fallback-strategies.md     # 各类异常的 B 计划
└── strategies/
    ├── deep-search/               # 深度搜索策略（处理 403/JS/超时）
    ├── github-search/             # GitHub 搜索策略（被墙时的方案）
    ├── chinese-platforms/         # 中国平台搜索策略
    ├── ai-platforms/              # AI 平台搜索策略（HF/Kaggle/百度AI Studio）
    ├── paper-reverse-search/      # 论文反向追踪策略
    └── government-open-data/      # 政府开放数据搜索策略
```

## 支持的搜索维度

| 维度 | 内容 | 示例来源 |
|------|------|---------|
| `official` | 全球官方数据中心 | CDS、NOAA、ECMWF、USGS、JAXA |
| `chinese` | 中国数据平台 | data.cma.cn、resdc.cn、noda.ac.cn、cresda.com |
| `journals` | 数据期刊论文 | Scientific Data、ESSD、Geoscience Data Journal |
| `repos` | 科研数据仓库 | Zenodo、Figshare、PANGAEA、Dryad |
| `government` | 政府开放数据 | data.gov.cn、data.gov、World Bank |
| `github` | 代码工具仓库 | 数据下载脚本、处理工具、awesome 列表 |
| `ai_ml` | AI/ML 平台 | HuggingFace、Kaggle、百度 AI Studio、和鲸社区 |
| `informal` | 非正式渠道 | 百度网盘、CSDN、知乎、博客 |
| `crossref` | 论文反向追踪 | 通过论文引用的数据集追溯原始数据 |

## 外部技能联动

| 技能 | 用途 |
|------|------|
| `multi-search-engine` | 17 引擎全球搜索，中国平台用百度/搜狗 |
| `deep-research` | 多轮 fan-out 搜索 + 来源交叉验证 |
| `openalex-paper-search` | 2.5 亿篇论文数据引用链追溯 |
| `gh-code-search` | GitHub 代码搜索（GitHub 被墙时） |
| `read-github` | 绕过限制读取 GitHub 仓库内容 |

## 输出示例

```
## 速览（3 行）
- **最佳选择**: ERA5-Land — 逐小时、0.1°、1950 至今、免费
- **最快捷**: GHCN-Daily — 直接下载 CSV，无需注册
- **最完整**: CRU TS v4.08 — 覆盖全球陆地、1901-2023、多变量

## 1. 需求解析
- 变量: 日均气温、日降水量
- 空间: 南京(32.06°N, 118.79°E)
- 时间: 2010-01-01 至 2024-12-31
- 用途: 气候变化趋势分析

## 2. 数据集总览表
| # | 数据集 | 时间覆盖 | 空间分辨率 | 变量 | 获取难度 | 推荐度 |
|---|--------|---------|-----------|------|---------|--------|
| 1 | ERA5-Land | 1950-now | 0.1° | T,P,... | 免费注册 | ★★★★★ |
| 2 | ... | ... | ... | ... | ... | ... |

## 3. 各数据集详情
### 3.1 ERA5-Land
- **机构**: ECMWF
- **时间分辨率**: 逐小时
- **下载入口**: https://cds.climate.copernicus.eu/
- **获取方式**: 免费注册 CDS 账号，通过 cdsapi Python 包下载
- **注意事项**: 1950-1978 为回推扩展，质量低于后段

## 4. GitHub 工具仓库
...

## 5. 使用建议
...
```

## 核心原则

1. **只做数据发现**，不写下载代码。代码需求指向 GitHub 已有仓库
2. **全球 + 中国数据源同等重视**
3. **分层核验**，不编造核验结果，无法访问的如实说明原因
4. **不编造**数据集名称、时间范围、分辨率、⭐数量
5. **代理检测**：每次任务前自动检测代理可用性，不假设上次状态
6. **数据发现 > 数据搜索**——不只搜"哪里有"，更搜"谁用过"、"谁对比过"
7. **不因一个渠道失败就放弃整类搜索**——每个渠道都有 B 计划

## 安装

将本仓库克隆到 Claude Code 的 skills 目录：

```bash
# Claude Code skills 目录
cd ~/.claude/skills/
git clone https://github.com/liuyuan1041/remote-sening-data-fetch.git rsdata
```

或在 Claude Code 中通过 `/install-skill` 安装。

## 依赖

- Claude Code（需支持 Skill + Workflow + Agent 工具）
- 可选：网络代理（用于访问 GitHub 等境外平台）

## 许可证

MIT License

## 作者

LY — 蓝丰科技遥感工程师
