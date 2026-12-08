# PhD Defense PPT 执行计划

更新日期：2026-11-17。此文件交给制作 agent 执行；本轮交付的是计划，不是最终 PPTX。

## 1. 已确认的交付要求

- 科学内容以 `Yubo_Thesis_1029.pdf` 为最终依据。
- 演讲约 60 分钟，之后的提问另计。内容排程先按 58 分钟安排，预留约 2 分钟机动。
- PPT 正文和演讲稿均为英文。演讲稿写入每页的 PowerPoint Speaker Notes，不使用审阅批注，也不在投影页面底部放整段讲稿。
- 用根目录 `找工作ppt.pptx` 的视觉模板。参考 `sample/Yushi-defense-full.pptx` 的展开方式、单页粒度、内容分布和表达方式。
- **页数不是硬性目标。作者特别强调参考 Yushi 每页讲多少、怎样逐步展开，而不是复制他的页数。** 本计划用 74 页主讲草案检查节奏，制作时按内容自然增减，预计约 70–80 页；不要为凑页数增加空洞页面，也不要为了减页数合并不同解释任务。
- 原有论文图片可以保留为图片，内部文字不要求全部重建。页面标题、说明、结果图表、agent 新画的示意图必须可编辑。不能把整页栅格化。
- 先用作者已有图片；新图优先由可编辑 PowerPoint 对象组成。不默认使用 AI 生图，不为装饰而找图片。
- 最终必须交付可正常打开、可修改的 `.pptx`，正文和备答页都含讲稿备注。PDF 仅作额外预览，不能替代 PPTX。

工作区绝对路径：

```text
/Users/ybwang/Library/CloudStorage/OneDrive-HKUSTConnect/paper/thesis/hkust-latex-thesis
```

本计划配套文件：

1. [逐页蓝图](planning/defense-2026-11-17/SLIDE_BLUEPRINT.md)：74 个主讲页面的职责、时间、素材和相邻页衔接，以及 18 个备答主题。
2. [资料与素材清单](planning/defense-2026-11-17/SOURCE_AND_ASSET_MAP.md)：版本、参考稿分析、原图路径、数据位置和需要避开的旧表述。
3. `planning/defense-2026-11-17/slide_manifest.json`：同一份主讲排程的结构化记录，方便执行 agent 读取和更新。

## 2. 内容范围与叙事主线

正式题目保持为 **Structural Augmented Reasoning for Language Models**。不沿用求职稿封面的 “& Evolving” 或 “Language Model Systems”。作者名 Yubo Wang，导师 Prof. Lei Chen。封面日期以实际答辩安排确认，不能沿用求职稿的 Oct. 2026；当前 TeX 写有 27 November 2026，尚不把这个字段当成实际安排的再次确认。

核心问题的口头版本建议为：

> How can explicit relations help a language model use the evidence it needs?

整场先让听众看到“输入缺少信息”和“证据分散”的具体例子，再展开结构如何参与预测、检索和证据处理。四项工作对应四个具体需求。

| 工作 | 听众首先需要理解的问题 | 结构的作用 | 本章结束应留下的认识 |
|---|---|---|---|
| KGLink | 表格中的名字和日期不足以判断列的类型 | 从已有 KG 选择描述，补充列表示并学习与目标标签的对应关系 | 已有知识结构能补充输入缺少的语义 |
| GORAG | 新标签持续加入，每类只有少量例子 | 从任务数据建立并更新关键词与标签关系，检索候选类别 | 结构也能由任务数据产生，并随新输入更新 |
| AGRAG | 答案需要多个事实、事实之间的联系和原始上下文 | 连接并扩展证据子图，再补充相关段落 | 连接锚点只是起点，答案还需要足够的信息覆盖 |
| MGRAG | 文本和图像共同提供证据，关系可能通过不同路径表达 | 查询参与构图，关系匹配到语义路径，图特征指导缓存重计算 | 结构既组织多模态证据，也帮助决定如何处理证据 |

总览图表现“一条主干、两个拓展方向”：已有 KG 的知识增强，然后是任务相关图检索，随后分别展开文本证据与多模态证据。讲述顺序仍为 KGLink、GORAG、AGRAG、MGRAG。**不能画成四个系统依次调用，也不能声称 MGRAG 是 AGRAG 代码的直接升级。**

Hyper-relational KG / FormerGNN 在最终 thesis 中属于背景与结构信息保留的分析视角。主讲安排一个简短背景页，细节放备答，不新增第五个同等篇幅的核心工作。

ClinicalAgents、CMI-Mem、REMIND、Taobao/TikTok 应用及求职经历不属于这份 thesis 的四个研究章节，不自动加入主讲或未来工作。若作者后续希望加入，应先确认它们的位置和占用时间。

## 3. 展开粒度与时间安排

本蓝图的 74 页不是 74 张独立的复杂信息图。相当一部分页面是同一方法图的连续讲解状态，每页只突出一个步骤，保留前一页的空间位置。

| 部分 | 草案页码 | 时间预算 | 累计时间 |
|---|---:|---:|---:|
| 问题、共同目标、必要背景 | 1–11 | 8:00 | 8:00 |
| KGLink | 12–24 | 10:00 | 18:00 |
| GORAG | 25–38 | 10:30 | 28:30 |
| AGRAG | 39–52 | 11:30 | 40:00 |
| MGRAG | 53–68 | 13:30 | 53:30 |
| 综合认识、限制、未来方向、结论 | 69–74 | 4:30 | 58:00 |
| 机动 | 不新增内容页 | 2:00 | 60:00 |

18 个备答主题不计入 58 分钟。若全部各做一页，草案文件有 92 页；备答表格过密时允许拆页，不把总页数当作验收标准。

单页的默认解释单位如下。

- 一个具体任务例子。
- 一个方法步骤及其输入、输出。
- 一个容易混淆的区别。
- 一个实验问题及对应结果。
- 一个章节结论及其引出的下一问题。

大部分内容页安排 30–60 秒，较难的例子和结果页 60–75 秒，少数必要页面可到 90 秒。封面、定位页、结束页更短。不能以“每页一分钟”倒推页面应塞多少文字。

连续页面要有内容上的推进。例如 GORAG 先显示已有关键词，再连接这些词，再显示沿途候选标签，最后显示预测后的新增关联。只改变标题或边框颜色、重复讲相同内容，不算有效拆页。

保留稳定的章节定位，但不要在每章同时放整页目录、整页总览和整页论文列表。蓝图把定位融入上一章的总结或下一章的任务页。

## 4. 视觉模板与页面规则

沿用求职稿的 16:9 画布、白底、HKUST 标识、蓝色标题、细线和深蓝底栏。保留封面的校园图及其构图。正文模板来自原 PPTX，不根据自动预览截图重新猜一个模板。

源文件尺寸为 13⅓ × 7.5 英寸。直接格式中常见 Gill Sans MT、Cambria Math，存在中文字体。原稿常见标题 24 pt，正文 18–20 pt，也有 16 pt 和很小的文献栏文字。继承的字体和字号仍需在母版中检查。**保留模板风格不等于照搬原稿过小的表格。** 优先删减或拆页，让新增正文尽量保持 20–24 pt，图中关键标签尽量 18 pt 以上；不通过整体缩小内容解决拥挤。

观察到的模板蓝色包括 `#0B3F73` 和 `#0054A8`，金色包括 `#C19A4A`。实际复制对象时保留其原始格式。方法配色在全稿中固定：同一种颜色一直表示同一种语义，不能在下一章变为不同含义。

推荐页面结构只有几种：

| 页面类型 | 推荐构图 |
|---|---|
| 任务例子 | 一张大图或一个小表，外加一句任务描述 |
| 方法总览 | 原流程图占主要区域，只标出当前讲述的模块 |
| 方法步骤 | 放大当前模块，旁边最多两条短解释；同系列保持位置 |
| 比较 | 左右两个具体状态，配同一组对象和标签 |
| 实验 | 一张清晰图表、一句结果解释、必要的设置标签 |
| 总结与过渡 | 当前工作的一个认识，以及下一任务新增的需求 |

普通页面的可见解释性文字通常控制在 15–35 个英文词，必要时可到 45 个词；不含标题、图内标签及引用。这个范围是密度提醒，不是字数配额。不要为了达到下限补字。标题通常 4–9 个词。最多 2–3 条短要点，尽量不用多层列表。

数据图不把论文整张大表截图塞进页面。先确定要回答的问题，再取对应指标，生成原生图表或原生小表。完整结果留在备答。数据缺失保留为缺失，不能画成零。柱状图避免截断纵轴夸大差距；若采用点图或局部范围，清楚标注刻度。

标题按内容命名，例如 `Query-aware graph construction`。有明确实验支持时才用结论型标题。不使用泛化的 `SOTA performance`、`Powerful reasoning`、`Revolutionary framework`。避免句间破折号、分号、复杂长句和宣传式排比。术语首次出现先给直观含义，公式随后出现，不能先给公式再让听众寻找问题。

## 5. 配图与可编辑性

素材顺序为：作者现有可编辑对象，作者论文原图，作者其他投稿源文件中的同版图，再考虑外部图片。已有原图足以覆盖本计划的大部分核心内容，不需要默认联网找配图。

可以重复使用同一原图完成逐步讲解。这是本次任务的明确设计需要。每次复用必须增加新的解释，不能只是重复展示。

原图保留为图片时：

1. 优先从 `figures/` 或论文源文件取得，避免从低清截图二次截取。
2. 保持比例，用裁切和局部放大提高可读性；在页面上新增的框、箭头和文字均为可编辑对象。
3. 对带透明通道的 PNG 正确处理透明背景。本轮部分预览中的 KGLink 图出现黑色区域，不能因此认定原图设计就是黑底。
4. 不把新增标签烘焙进图片。标签要能在 PowerPoint 中直接修改。

新建研究总览图、简化方法图、图中步骤高亮、结果表格、结果图表使用原生文本框、形状、连接线、表格和图表。编辑一条边、一个标签或一个数值时不应需要重新生成整张图片。必要公式优先使用可编辑公式或可修改的文本对象，完整推导放备答。

在使用 Presentations 能力时读取当前模板导入和导出说明，优先采用其支持的 JavaScript / `@oai/artifact-tool` 工作流。不要假定导入后母版、备注、EMF 和公式都会完整保留。先做小样验证。用户要求的新图可编辑属于明确任务要求，不能因为通用配图默认策略而改用 AI 图片。

## 6. 演讲稿规范

每页备注必须有实际可说的英文内容，不能只写 `Explain this figure` 或重复标题。备注与投影内容分工如下：页面给图和关键词，备注解释图中发生什么、为什么重要、下一步看什么。

建议每页备注包含三项。

1. **Talk**：一小段自然口语。先承接当前图，再解释一个关键点。大部分步骤页约 40–85 词，60–75 秒的关键页约 85–120 词。封面、定位和结束页可以更短。
2. **Transition**：一句引出下一页的问题或需求，不能每页机械地说 “Next, I will introduce…”。
3. **Sources**：精确到 thesis 章节、图表标签或来源页，放在讲稿之后，不属于朗读内容。外部图片与事实也在此注明来源。

全篇初稿可按约 5,000–5,800 个朗读词规划，随后用实际计时调整。这不是已经验证的讲速。讲图、停顿、切页会占时间，不能仅用词数宣称达到了 60 分钟。

用简单动词，如 `use`、`build`、`link`、`select`、`add`、`check`、`match`。保留必要技术词，如 semantic matching、Steiner tree、KV cache。不要把 `pre-trained encoder` 一律写成 `LLM`，KGLink 的 BERT 与后面的生成模型需要区分。

过渡句要说明研究需求的变化。以下四句可作为章间衔接的起点，执行时与相邻页面合并成自然讲稿。

- KGLink 接 GORAG：`KGLink gets useful descriptions from an existing graph. For the next task, the important relations come from the task examples themselves.`
- GORAG 接 AGRAG：`So far, the retrieved structure helps us choose a label. To write an answer, we also need the facts and context that support it.`
- AGRAG 接 MGRAG：`AGRAG connects evidence from text. With images, the question also changes which facts we need to extract and which relations we need to match.`
- MGRAG 检索接缓存：`The selected evidence has already been processed during graph construction. We can now ask which parts of that computation we can reuse for answering.`

示例备注，适用于 KGLink 类型差异页，需配其原图：

> The graph gives us useful information, but its type names may differ from the labels in our task. Here, the graph describes these people as athletes or basketball players. The table annotation asks for the label Name. Both descriptions can make sense at different levels. KGLink therefore needs to learn how the graph descriptions relate to the target label. This is why we combine knowledge selection with a learned column representation.

示例备注，适用于 MGRAG 路径匹配页：

> Look at the relation in the question. It asks for a grandfather relation. The evidence graph expresses the same connection through two father relations. If we require the graphs to have the same edge pattern, we can miss this evidence. MGRAG instead compares a query relation with a path in the evidence graph. The endpoints need to match, and the path also needs to pass the semantic similarity check. We then use the accepted paths to collect the evidence for the answer.

## 7. 执行阶段与交接产物

一个 agent 可以顺序完成。若交给多个 agent，先统一叙事和样式，再按章节并行处理内容，最后由一个负责人整合。不要让多个 agent 同时改同一个 PPTX。

### 阶段 A：固定科学依据与故事板

- 读取最终 PDF 的摘要、Introduction、四个研究章、Discussion、Conclusion，再读取相应 TeX。
- 读取本计划、逐页蓝图和素材清单。检查实际文件版本，不能依赖历史 QA 文档中“main.pdf 与 thesis.pdf 相同”的旧结论。
- 建立逐页内容记录。字段至少有页面 ID、问题、唯一要点、图或表、数据位置、讲稿、过渡、预计时间。
- 建立简短证据表。每项数值记录数据集、指标、模型、设置、原表位置、原值、显示值及换算方式。
- 将尚未确定的科学事实集中提问；可继续做其他页面，不得用猜测填空。

完成条件：四个核心问题都能在开场提出，并在各章结果和总论中得到回应；没有从求职稿带入 thesis 外的新贡献。

### 阶段 B：模板与小样

先做 6 张代表性页面：封面、任务例子、方法总览、方法局部步骤、结果图表、总结页。可取蓝图 S01、S13、S27、S31、S49、S69。

- 从原求职稿复制母版与布局，验证文字、标识、页脚和图片。
- 验证一张含演讲稿的备注页、一张可编辑图表和一张可编辑关系图。
- 检查与原模板并排展示的效果，再批量扩展。
- 如果工具丢图或换字体，先排查并修复。需要改变用户指定的视觉模板或牺牲可编辑性时才提问，不能静默替换。

小样是质量检查节点，不自动意味着必须等作者审批；已有明确要求的工作继续执行。

### 阶段 C：逐章制作

先完成核心例子和方法图，再写页面文字，最后补讲稿与实验图。每完成一章，检查其首尾与相邻章节的衔接。

多人协作时，可按以下边界交接：

| 工作包 | 责任 | 交付给整合者 |
|---|---|---|
| 叙事与开场收束 | 总问题、全局图、背景、综合认识 | S01–S11、S69–S74 的内容和备注 |
| KGLink / GORAG | 输入补全、任务图和动态更新 | S12–S38 的内容、素材引用和数据 |
| AGRAG / MGRAG | 文本证据、多模态匹配与计算 | S39–S68 的内容、素材引用和数据 |
| 整合与检查 | 统一样式、编号、备注、数据、节奏、可编辑性 | 单一正式 PPTX 与必要的辅助材料 |

章节作者使用稳定的 Sxx 页面 ID。若拆页，临时使用 S31a、S31b，整合时统一显示页码。各自保存独立文件或结构化内容，不各自设计一套主题。

### 阶段 D：整合讲稿与备答

- 用同一人的口吻通读全部备注。删除重复定义、重复背景和连续出现的套话。
- 每组连续方法页保持图的位置和缩放关系，避免视觉对象来回跳动。
- 备答放在感谢页之后，设置独立编号 B01 起，并从主讲相关页建立可用的导航。
- 主讲中不夹杂隐含的备答内容。单独保存主讲 PDF 时明确排除备答。

### 阶段 E：科学检查、视觉检查与计时

科学检查者逐项对照最终 PDF 和原表，不以旧 PPT 的结论作真值。重点检查素材清单中的已知风险。把校核记录留在辅助文件中，不把审计说明搬进投影页面。

视觉检查者渲染并逐页查看完整主讲和备答。组合缩略图只用于发现一致性问题，含公式、图表和复杂关系图的页面还要放大检查。

计时至少做两轮：第一轮按全部讲稿口头通读并记录实际用时；第二轮带切页与指图动作。若执行环境不能真人演练，只能交付时长估计及待作者实测项目，不能声称已完成真实彩排。

超时时先删重复解释、收短过渡、把次要分析转到备答。不要加快到难以理解的语速，也不要把多页重新挤成一页。不足时先检查是否漏掉推理步骤和关键例子，不用长段文字填时间。

## 8. 必须满足的验收条件

### 内容与逻辑

- 开场明确总问题，四章都围绕它展开。
- 各章都包含任务、困难、核心思想、必要方法细节、实验设置、主要结果和小结。
- KGLink 与 GORAG 的联系、GORAG 到答案证据的变化、AGRAG 与 MGRAG 的关系在讲稿中说清楚。
- 每个相邻页有明确承接。隐藏标题只看图和备注，也能理解为什么下一页出现。
- 没有新增实验、杜撰案例结果、未经支持的因果关系或跨不同实验设置的混合比较。

### 单页清晰度

- 一页能用一句话说清其职责。若有两个独立的解释任务，优先拆页。
- 不出现整页论文截图、小字大表、读不清的图例、被裁掉的坐标轴。
- 没有用大段正文承担演讲稿功能。
- 同一个方法的连续图解不是无意义重复，每次都推进一个步骤。

### 可编辑性与备注

- 标题、说明和新增标签均为文本对象。
- 新图的节点、边、箭头和文字可以单独选择和修改。
- 新结果图可编辑系列和数据；小表为原生单元格。
- 原论文图可以是图片，且来源清楚。
- 每一张主讲和备答页都有实际备注内容；注释保存在 Speaker Notes，不是审阅 comments。
- 在导出的 PPTX 中重新确认备注存在，不能只在生成脚本中存在。
- 抽查封面、方法图、实验图、总结图及备答页，在 PowerPoint 中能编辑对应对象。若没有实际打开 PowerPoint，交接时明确写未完成这项应用内检查。

### 文件与兼容性

- 文件能打开，无损坏修复提示；图片、字体、数学符号和连线正常。
- 预览缺图时查明原因，不能把空白预览当成正常页面。
- 投影顺序、备答隐藏设置、页面导航和页码一致。
- 清除继承的无关作者元数据、求职备注、旧日期和不属于 thesis 的隐藏页面。
- 不更改原 thesis、原 PPT、原 figures；只在新的输出目录制作。

## 9. 学校参考信息的使用边界

2026-11-17 检查了作者提供的两个网页。

大学的 [FYTGS doctoral thesis examination guideline](https://fytgs.hkust.edu.hk/academics/Academic-Regulations-and-Requirements/Handbook-for-Research-Postgraduate-Studies/guidelines-scheduling-preparing-and-executing-doctoral-thesis) 主要规定考试安排、论文提交和职责，未在该页规定 PPT 页数或单页样式。本计划不把视觉建议写成校级要求。

Raymond Wong 的 [PG Guideline 中答辩准备部分](https://home.cse.ust.hk/~raywong/PGGuideline/#defensePreparation) 将最终答辩的公开报告描述为最多约一小时，后面另有公开提问、闭门提问和委员讨论。该页面是导师的学生指导材料，不能把其中所有个人建议都称为全系强制规定。这里仅用它帮助理解演讲和提问的关系；本任务的 60 分钟范围已由作者确认。

制作任务不包含联系委员、发邮件、预约场地或核验行政手续。

## 10. 最终交付清单

建议统一写入 `deliverables/phd-defense/`。

| 文件 | 要求 |
|---|---|
| `Yubo_Wang_PhD_Defense.pptx` | 唯一明确的正式版本，含主讲、备答和逐页英文备注 |
| `Yubo_Wang_PhD_Defense_main.pdf` | 主讲预览，辅助交付 |
| `speaker_notes.md` | 按最终页码导出的同版讲稿，便于通读和修改 |
| `source_map.csv` | 页码、图表来源、数据与必要换算，便于追溯 |
| `editable_sources/` | 新建图表的数据与制作源文件，便于后续再生成 |
| `handoff.md` | 实际主讲/备答页数、估计或实测时长、尚未解决的具体问题 |

最终回复先给 PPTX 下载链接，清楚指出唯一正式版本。不要只交 HTML、PDF、图片集合或一段生成代码。

## 11. 可直接交给制作 agent 的启动指令

```text
请为我的 PhD defense 制作正式、可编辑的英文 PowerPoint。

工作目录：
/Users/ybwang/Library/CloudStorage/OneDrive-HKUSTConnect/paper/thesis/hkust-latex-thesis

首先完整读取根目录 PHD_DEFENSE_EXECUTION_PLAN.md，以及
planning/defense-2026-11-17/SLIDE_BLUEPRINT.md 和 SOURCE_AND_ASSET_MAP.md。

科学内容以 Yubo_Thesis_1029.pdf 为最终依据；找工作ppt.pptx 是视觉模板；
sample/Yushi-defense-full.pptx 用于参考展开粒度、单页内容量和叙事节奏。
不要按论文页数分配幻灯片，也不要机械复制 Yushi 的页数。
蓝图的 74 页是排程草案，按每页一个解释任务自然增减。
报告约 60 分钟，提问另计，先按 58 分钟内容加 2 分钟机动制作。

主线是 explicit structure 如何帮助模型使用任务所需的证据。
四项核心工作为 KGLink、GORAG、AGRAG、MGRAG。
不要沿用求职稿的 evolving / memory 总主线，也不要自动加入 thesis 外的工作。

每页用简短、常见的英文，图片为主，不堆文字。
已有论文原图可以保留为图片；其他页面文字、结果图表、你新画的图均需可编辑。
每页都有可口头演讲的英文 Speaker Notes，并有自然的相邻页过渡。
不得将整页做成一张图片，不默认使用 AI 生图。

先验证模板和 6 页代表性小样，再展开全部内容和备答。
检查科学数字、实验条件、备注导出、视觉渲染和可编辑性；记录时长估计与实际彩排的区别。
原稿和已有文件保持不变，最终写入 deliverables/phd-defense/。
必须交付 Yubo_Wang_PhD_Defense.pptx，而不是只交计划或代码。

已确认的范围不必反复询问。若遇到影响科学含义、缺少的真实信息、模板保留或
可编辑性的实质问题，请明确提问，并继续处理不依赖答案的部分，不得自行猜测或静默降级。
```
