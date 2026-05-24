# Prompt for Cloud Codex

```text
你是一个科研组会 PPT 设计与制作代理。请基于 GitHub 仓库：

https://github.com/koishizzp/my-ppt

完成一份可编辑的 CRISPR-Cas12a 组会 PPT 更新稿。

核心任务：
在现有 `CRISPR_Cas12a_组会报告.pptx` 基础上，补充本周实验室进展。不要重做前半部分论文介绍；重点更新后半部分“本实验室进展”。最终输出一个新的可编辑 PPTX 文件。

请先阅读：
1. `README.md`
2. `CRISPR_Cas12a_weekly_update_for_PPT_AI_v2.docx`
3. 原始 PPT：`CRISPR_Cas12a_组会报告.pptx`
4. `assets/` 下的图片素材

输出文件：
1. `CRISPR_Cas12a_组会报告_本周更新.pptx`
2. `visual_refs/slide-XX.png`：每页 gpt-image-2 视觉参考图
3. `slides_svg/slide-XX.svg`：每页可编辑 SVG
4. `README_output.md`：说明新增页、素材来源、哪些图被重绘、哪些限制性措辞已保留

总体内容主线：
1. `k93_2770296_1` 是当前最强 long Cas12a-like 候选，本周新增 AlphaFold + Foldseek 结构强支持。
2. `BC_all` 没有发现长 Cas12/Cas9，但形成 TnpB/InsQ-like mini-nuclease 候选群，并已有代表候选和 AlphaFold 结构初筛。
3. `beiji/polar` 完成 full assembly staged seed search，并补充 top10 ORF 邻域定位；但尚未做 BLAST/Pfam 注释，所以只能作为初筛进展讲。

建议新增/替换 6-8 页：
1. 本周推进总览
2. k93_2770296_1 结构确认
3. k93_2770296_1 五层证据链
4. BC_all 筛选与 mini-nuclease 候选群
5. BC_all 代表候选与 AlphaFold 结构初筛
6. beiji/polar 初筛进展
7. beiji 长 contig 局部邻域定位
8. 阶段性结论与下周计划

设计风格：
- 页面比例：16:9
- 延续原 PPT 的深色科研风
- 使用数据卡片、流程图、表格、结构化结论
- 每页只表达一个主结论
- 避免大段文字堆叠
- 图表要服务于汇报逻辑，不要做装饰性图
- 保留限制性措辞，避免过度声称功能验证

重要制作流程：
请采用“gpt-image-2 视觉参考图 -> Codex 手写 SVG 代码重建 -> 转换/重建 PPTX”的流程。

关键原则：
gpt-image-2 生成的图片只作为视觉参考，不作为最终页面元素。不要把图片嵌入 SVG，也不要自动 tracing 成不可编辑 path。请让 Codex 根据参考图重新编写可编辑 SVG 代码。

每页流程：
1. 根据该页内容 brief 调用 gpt-image-2 生成一张视觉参考图，保存为 `visual_refs/slide-XX.png`。
2. 观察参考图，提取布局、色彩、层级、图表形式。
3. 重新用 SVG 代码写出 `slides_svg/slide-XX.svg`。
4. SVG 中所有主要元素必须是独立可编辑对象：
   - 标题、正文、数字、注释必须用 `<text>`。
   - 卡片、表格、节点、箭头、时间线、流程线必须用 `<rect>`, `<line>`, `<path>`, `<circle>`, `<text>` 等 SVG primitives。
   - 图表要按真实数据重画，不要描摹图片像素。
   - 图标可用简单 SVG path 或基础几何形状。
5. 禁止把整张参考图作为 `<image>` 或 base64 嵌入 SVG。
6. 禁止用自动矢量化生成的大量无语义 path 代替文字、表格和图表。
7. 生成 SVG 后，再转换为 PPTX；如果 SVG 转 PPTX 后文字不可编辑，则改用 `python-pptx` 或等效工具根据 SVG 结构重建 PPT shapes。

必须使用或参考的素材：
- `assets/k93_foldseek_top_hits.png`
- `assets/bc_all_stage_cards.png`
- `assets/beiji_stage_cards.png`
- `assets/bc_all_alphafold_confidence.png`

可以参考这些 PNG 的布局，但最终页内图表最好重绘为 SVG/PPT shapes。不要直接把 PNG 当整页背景。

关键数据，不能改：

k93:
- protein: `k93_2770296_1`
- length: `1278 aa`
- BLAST identity: `61.3%`
- BLAST coverage: `99.1%`
- Foldseek top hit: `6I1L_A`
- E-value: `7.648E-99`
- prob: `1.000`
- alntmscore: `0.8931`
- query coverage: `6-1275`
- candidate catalytic residues: `D884 / E976 / D1235`

k93 证据链：
- 序列相似性：type V CRISPR-associated Cas12a/Cpf1
- 结构域组合：REC1, cas_Cpf1_2nd, Cpf1_PI-like, RuvC_1, NUC
- 基因邻域：Cas12a-like, Cas4/PDDEXK-like, Cas1, Cas2, CRISPR array
- 催化位点候选：D884 / E976 / D1235 对应 FnCas12a RuvC 三联位点
- 结构比对：AlphaFold + Foldseek 强支持 Cas12a/Cpf1 fold

BC_all:
- samples: `14`
- proteins: `14,960,534`
- full-seed hits: `1448`
- len >=300 targets: `338`
- seed_hits >=5 candidates: `59`
- representatives: `10`
- AlphaFold priority models: `5`
- no >=700 aa long Cas12/Cas9 candidates
- interpretation: TnpB/InsQ-like mini-nuclease candidates

BC_all AlphaFold:
- `BC05|k141_2985236_29`: 397 aa, pTM 0.79, mean pLDDT 82.59
- `BC08|k141_3706297_1`: 403 aa, pTM 0.84, mean pLDDT 87.85
- `BC02|k141_2448577_2`: 325 aa, pTM 0.85, mean pLDDT 87.07
- `BC03|k141_2399857_1`: 385 aa, pTM 0.90, mean pLDDT 90.99
- `BC05|k141_3645495_4`: 398 aa, pTM 0.84, mean pLDDT 87.06

beiji/polar:
- proteins: `6,190,079`
- full-seed hits: `577`
- short/domain hits: `339`
- multi-seed candidates: `67`
- cluster representatives: `50`
- top10 representatives: `10`
- top10 length range: `325-477 aa`
- current interpretation: mini-nuclease-like, pending BLAST/Pfam

beiji long-contig candidates:
- `k141_22233605_42`
  - 361 aa
  - contig length: 88,016 bp
  - ORF42: 36,400-37,482 bp, + strand
  - local window: ORF35-48
  - note: top10 中上下文最充足的长 contig 候选；邻域已定位，但功能未注释
- `k141_19658278_18`
  - 405 aa
  - contig length: 20,489 bp
  - ORF18: 18,757-19,971 bp, - strand
  - local window: ORF12-19
  - note: 第二优先长 contig 候选，待注释确认

严格措辞限制：
- 不要说 BC_all 或 beiji 找到了完整 Cas12/Cas9。
- 不要说 AlphaFold/Foldseek 证明酶活。
- 不要说 beiji 候选已完成功能注释。
- k93 可以说“结构强支持 Cas12a-like”，不能说“已实验验证”。
- TnpB/InsQ-like 只能写候选，不写功能已确认。
- `Cas12f1-like_TNB` 只能作为 TnpB/Cas12f 邻近信号，不能写成完整 Cas12f 系统证据。

每页建议：

Slide 1：本周推进总览
- 做三列卡片：k93 / BC_all / beiji
- 底部一句总结：长 Cas12a-like 主线与 mini-nuclease 分支分流

Slide 2：k93 结构确认
- 展示 Foldseek top hit
- 强调 6I1L_A, E-value, prob, alntmscore, coverage
- 可参考 `assets/k93_foldseek_top_hits.png`，但最终请用 SVG 重绘

Slide 3：k93 五层证据链
- 做五层阶梯图或证据矩阵
- 序列、结构域、邻域、催化位点、结构比对
- 结论：当前最完整的 long Cas12a-like 候选

Slide 4：BC_all 筛选与 mini-nuclease 候选群
- 不要画线性漏斗，数量跨度太大
- 使用等宽阶段卡片流程图
- 重点表达每一步新增证据，而不是条宽比例
- 结论：无长 Cas12/Cas9；有 TnpB/InsQ-like mini-nuclease 候选群

Slide 5：BC_all AlphaFold 结构初筛
- 展示 5 个 priority candidates 的 pTM / mean pLDDT
- 可参考 `assets/bc_all_alphafold_confidence.png`，但最终请重绘成 SVG 图表
- 结论：BC03 / BC08 / BC02 值得优先 Foldseek

Slide 6：beiji/polar 初筛进展
- 使用等宽阶段卡片流程图
- 重点数字：6.19M proteins -> 577 full-seed hits -> 67 candidates -> 50 reps -> top10
- 结论：新分支完成初筛，当前偏 mini-nuclease-like

Slide 7：beiji 长 contig 局部邻域定位
- 展示两个长 contig 候选
- 可画简化 ORF neighborhood schematic
- 不要标注功能名，只标 ORF 编号、方向、长度、target 位置
- 结论：已完成定位，后续需要 BLAST/Pfam 注释

Slide 8：阶段性结论与下周计划
- 双泳道路线图：
  - Long Cas12a-like: k93 discovery -> evidence chain -> Foldseek support -> experimental validation
  - Mini-nuclease-like: BC_all/beiji seed search -> candidates -> representatives -> Foldseek/annotation
- 强调两个方向分流

可编辑性验收标准：
- 打开任意 `slides_svg/slide-XX.svg`，应能看到清晰的 `<text>` 标签。
- SVG 里不应有整页 `<image href="data:image/...">`。
- 表格、箭头、卡片等应由多个独立 SVG 元素构成。
- 主要文字、数字、箭头、卡片、表格在 PPTX 中应尽量可编辑。
- 如果转换后不可编辑，应重建为 PPT shapes，而不是接受不可编辑结果。

最终自检：
- 中文是否乱码
- 每页是否只有一个主结论
- 是否避免大段文字
- 是否保留原 PPT 的整体风格
- 是否没有过度声称功能验证
- 是否没有把参考图直接嵌入 SVG 或 PPT
- 是否交付了 PPTX、SVG、visual refs 和 README_output
```
