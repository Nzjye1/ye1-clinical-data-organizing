# Ye1 临床医学数据整理

[`提交 0d2fff1`](https://github.com/Nzjye1/ye1-clinical-data-organizing/commit/0d2fff1694b2d406f36f54c21cc2ec345144bbb9) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-clinical-data-organizing/issues)

把分散在临床表格、病历和检查报告里的记录，按同一套字段定义、患者编号和观察时间整理成研究工作表。每个需要复核的值都能回到相应的原始资料核对。

[**安装**](#install) · [多表与时间窗](#linkage) · [交付文件](#files) · [相关 Skill](#related)

## 可处理的资料

| 材料 | 提取与核对 |
| --- | --- |
| 已有方案、收数表或字段说明 | 沿用研究对象、分组、暴露或治疗、结局及测量时间。没有现成收数表时，先根据已有资料拟定可获取的字段。 |
| 单表或多张临床表格 | 识别患者或样本编号、就诊记录、日期、项目名称、数值、单位和编码。按研究定义关联同一患者的不同记录。 |
| 病历与报告文本 | 区分确诊和疑似、当前和既往、肯定和否定。保留结果的时间和来源，未找到记录时标明缺失或未记录。 |
| PDF、图片与扫描件 | 先检查可读取的文字层。图片内容依赖本机可用的文字识别工具，手写、模糊或有歧义的内容留待回看。 |

<a name="linkage"></a>

## 患者、就诊和重复测量

**先确定记录的归属。** 根据可靠标识关联患者、就诊和报告。同一患者可以有多次就诊，同一次就诊也可以有多份报告。姓名相同或文件排列顺序相近，都不足以确定对应关系。

**再决定取哪次测量。** 依据方案规定的起点、时间窗和选择规则提取结果。保留必要的测量时间、原始值、单位与取值依据。没有确定选择规则时，保留候选记录并标出分歧。

**最后核对异常。** 对单位不同的数值先检查能否换算。原始记录互相冲突、编号无法关联、时间窗无法判断时，相关字段留空或标为待核，其他明确的字段继续整理。病历中未提及的事件不会自动编码为阴性。

<a name="files"></a>

## 本地交付文件

- **研究工作表**　按已确认的研究单位和字段定义新建工作文件，保留原始文件。
- **字段说明**　记录变量含义、单位、分类编码、时间点和取值规则，区分拟收字段与已提取数据。
- **来源与待核清单**　按需保留回查线索，列出覆盖的资料、未识别部分、冲突记录和需要研究者确认的定义。

已有可分析的研究表时，可以直接衔接 [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python)。需要移除指定的身份列或建立研究编号时，可使用 [Ye1 临床医学数据预处理](https://github.com/Nzjye1/ye1-clinical-research-preprocess)。

### 从研究字段回查原始资料

| 回查内容 | 保留信息 |
| --- | --- |
| 来自哪条记录 | 可核实的患者或样本编号、相应就诊、报告来源及测量时间。 |
| 为什么取这个值 | 研究规定的起点、时间窗、重复测量选择规则和实际采用的记录。 |
| 数值是否经过处理 | 必要的原值、原单位及转换依据。含义不清的编码保留待核。 |
| 哪些记录未能使用 | 未识别内容、跨表关联冲突、缺少关键日期或相互矛盾的记录及原因。 |

回查线索保留在获准的本地工作文件中，汇报时只提供允许查看的覆盖范围与待核事项。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-clinical-data-organizing
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-clinical-data-organizing
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-clinical-data-organizing/main/downloads/ye1-clinical-data-organizing-skill.zip)，解压后导入完整的 `ye1-clinical-data-organizing` 文件夹。

</details>

## 文件处理条件

本仓库提供整理与核对指引，文件读写和 OCR 由 Agent 调用数据所在电脑上的工具完成，仓库不附带识别引擎。首次使用时只需说明研究目标、获准使用的本地资料位置和已有字段要求。

病历正文、来源摘录、患者逐行数据和身份对照表仅保留在本机。对话中只反馈获准查看的汇总和文件位置。若工具会把原始记录发给模型或外部服务，Agent 会暂停处理这些记录，继续提供字段设计和整理方法。

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 临床研究方案与数据准备](https://github.com/Nzjye1/ye1-clinical-study-design) | 确定目标人群、测量时间和重复记录取值规则。 |
| [Ye1 临床医学数据预处理](https://github.com/Nzjye1/ye1-clinical-research-preprocess) | 按患者保留或建立研究编号，处理指定身份列。 |
| [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) | 按整理后的工作表和字段定义执行统计分析。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[文字指引](https://github.com/Nzjye1/ye1-clinical-data-organizing/tree/main/skills/ye1-clinical-data-organizing)位于 `skills/ye1-clinical-data-organizing/`。文件读取、表格处理和 OCR 使用 Agent 在本机能调用的工具。

- [`SKILL.md`](skills/ye1-clinical-data-organizing/SKILL.md)　多表关联、重复测量选择、报告提取、来源回查和疑点标记。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-clinical-data-organizing/commit/0d2fff1694b2d406f36f54c21cc2ec345144bbb9)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-05](https://github.com/Nzjye1/ye1-clinical-data-organizing/commit/a38c1a098bab30500a79f4bc533c1f13061dfcd4)　发布临床文章系列的独立 Skill。

[查看完整提交记录](https://github.com/Nzjye1/ye1-clinical-data-organizing/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-clinical-data-organizing/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-clinical-data-organizing/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-clinical-data-organizing/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
