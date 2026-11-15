# 居家血糖记录与 AI 复诊速览

面向在家做指尖血糖监测、需要定期复诊的成年 2 型糖尿病患者。「居家记录簿」把日常记录、趋势回顾和复诊准备串在一起，帮助患者核对已有资料，整理可追溯的摘要和待问问题。

**[本地原型演示](#可运行网页原型本地实现)** · [Axure 在线演示](https://23huabb.github.io/glucose-ai/) · [项目资料](#项目资料)

## 可运行网页原型（本地实现）

从同一份记录库完成 **历史记录筛选 → 分组统计与趋势回顾 → 复诊报告预览**。下面三张截图来自同一次本地运行，使用内置的 60 条虚构记录，报告中的本期要点由规则整理。点击截图可查看大图。

**复诊报告预览**
核对所选资料后，预览本期要点、关键指标和分组统计，可通过浏览器打印流程另存为 PDF。

[![本地网页原型中的复诊报告预览，包含本期要点、关键指标和分组统计](docs/screenshots/local/report-preview.png)](docs/screenshots/local/report-preview.png)

| 历史记录 | 血糖统计与趋势 |
| --- | --- |
| 按日期筛选，查看测量情境、记录状态和来源。 | 按单位和测量情境切换，查看同组指标与原始测量点。图中为早餐前的 30 条记录。 |
| [![历史记录筛选及来源入口](docs/screenshots/local/record-history.png)](docs/screenshots/local/record-history.png) | [![早餐前血糖测量点与趋势](docs/screenshots/local/glucose-trend.png)](docs/screenshots/local/glucose-trend.png) |

## Axure 交互原型

V2.2 用固定样例演示 AI 文字录入、模拟提取、对照原文核对候选及确认保存。可修改示例数值，补充测量钟点或保留未知，保存回执显示最终核对结果。[打开 Axure V2.2 在线原型](https://23huabb.github.io/glucose-ai/)

<details>
<summary>查看五张 Axure 流程截图</summary>

### Axure 原型截图

这组截图从首页进入 AI 文字录入。第一条记录从 6.8 改为 6.9 mmol/L，第二条补充测量时间 14:00，保存回执保留两项修改。

[![P01 血糖记录首页](docs/screenshots/p01-home.png)](docs/screenshots/p01-home.png)

| P05 结果核对 | P06 编辑记录 |
| --- | --- |
| [![P05 核对原文和候选记录](docs/screenshots/p05-review.png)](docs/screenshots/p05-review.png) | [![P06 编辑血糖记录弹窗](docs/screenshots/p06-edit.png)](docs/screenshots/p06-edit.png) |
| **P07 补充测量时间** | **P08 保存成功** |
| [![P07 为第二条记录填写 14:00](docs/screenshots/p07-supplement.png)](docs/screenshots/p07-supplement.png) | [![P08 第一条为 6.9 mmol/L，第二条时间为 14:00](docs/screenshots/p08-saved.png)](docs/screenshots/p08-saved.png) |

</details>

## 项目资料

| 资料 | 内容与入口 |
| --- | --- |
| 产品需求文档 PRD V1.0 | 业务流程、AI 能力边界与验收规则。[阅读 PDF](docs/project/%E5%B1%85%E5%AE%B6%E8%A1%80%E7%B3%96%E8%AE%B0%E5%BD%95%E4%B8%8E%20AI%20%E5%A4%8D%E8%AF%8A%E9%80%9F%E8%A7%88_PRD_V1.0.pdf) |
| 竞品分析报告 V1.2 | 血糖管理与复诊辅助产品对比。[阅读 PDF](docs/project/%E7%AB%9E%E5%93%81%E5%88%86%E6%9E%90%E6%8A%A5%E5%91%8A_V1.2.pdf) |
| Python 用户行为分析 | 录入与复诊准备漏斗、分类回访、行为分群及失败恢复。[查看 Notebook](analysis/居家血糖用户行为分析.ipynb) |
| 讯飞晓医产品体验报告 | 信息可信度、结果核对与持续健康管理。[阅读 PDF](docs/related/%E8%AE%AF%E9%A3%9E%E6%99%93%E5%8C%BB%E4%BA%A7%E5%93%81%E4%BD%93%E9%AA%8C%E6%8A%A5%E5%91%8A.pdf) |

### 项目数据

Notebook 使用 **400 名模拟用户、90 天、17,168 条原始操作记录**，清洗后保留 16,887 条。模拟结果用于提出草稿提示、保存重试反馈和历史入口埋点的验证假设。

<details>
<summary>查看 PRD 设计范围及与 Axure 的映射</summary>

### PRD 与 Axure 页面映射

PRD 规划手填、批量文字和固定模板 CSV 三种录入方式。文字提取结果由患者确认，缺数值、单位或归属的资料留待补充，冲突并列核对。符合条件的钟点未知记录可按日和测量类型统计，日内时点留空。记录保留原文、来源与修订，复诊资料核对后可预览并导出 PDF。

PRD 附录 B 按完整产品编排 P01–P10。Axure 按单条演示流程独立编号。Axure 的 P01–P05 是独立页面，P06 是 P05 内的弹窗，P07、P08 是 P05 中「记录流程」动态面板的状态。

| PRD 规划模块 | Axure 已展示 | Axure 未覆盖 |
| --- | --- | --- |
| P01 首页 | P01 血糖记录首页及新增入口 | 最近报告、复诊准备入口及异常状态 |
| P03 新增与资料进入 | P02 方式选择，P03 文字录入，P04 模拟提取，P05 原文与候选核对，P06 示例数值编辑，P07 钟点核对，P08 保存回执 | 完整手填、CSV 导入、冲突与部分待补、正式记录入库 |
| P02 档案、P04 历史、P05 记录详情、P06 回顾、P07 事件 | 录入时的原文和修改示例位于 Axure P05–P06 | 档案管理、历史筛选、完整来源追溯与修订、回顾统计、事件管理 |
| P08–P10 复诊资料选择、摘要与问题、预览导出与历史 | — | 复诊资料筛选、摘要、问题清单、PDF 导出及报告历史 |

</details>

<details>
<summary>复现数据分析与维护 Axure 导出</summary>

使用 Python 3.12 在仓库根目录运行分析。原有配置和固定种子会重建模拟数据、指标及交互式图表。

```bash
python -m pip install -r analysis/requirements.txt
python analysis/run_analysis.py
```

Axure 网站从 `index.html` 进入。[Axure 导出维护说明](portfolio/README.md)

</details>
