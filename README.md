# Flutecoma — Overleaf project

## 上传方法
Overleaf → New Project → Upload Project → 选择本 ZIP（不用解压）。
Main document 选择 main.tex；Compiler 选择 pdfLaTeX，建议使用最新 TeX Live。
正文在 content.tex，参考文献在 references.bib，图片在 figures/。

## 模板版本与投稿状态
本项目使用 NIME 官方 v2026.02.22 的 nimeart.cls，未修改该类文件。
截至 2026-11-15，NIME 2027 的 submission instructions 页面尚未发布模板细则，说明将在 2026-12-04 投稿系统开放前公布。会议名称、日期和地点已改为 NIME 2027；这不是已经核准的 2027 最终模板。
官方来源：
- https://github.com/NIME-conference/NIME-template/releases/tag/v2026.02.22
- https://www.nime2027.org/call/submission-instructions
- https://www.nime2027.org/call/papers

## 已完成
- 转换全文、四张原始图片、一张表格和十八条原有参考文献。
- 正文引用与图号改为自动交叉引用。参考文献转换为 BibTeX，采用官方 ACM-Reference-Format 样式；编号随该样式自动生成，集中放在 references.bib；未虚构缺失的书目信息，也未进行逐条文献核验。
- 使用 anonymous,review 模式，隐藏作者姓名并显示审稿行号。
- 作者姓名按上传文件保留为 Jingwen Zhang / Yuan Feng，没有擅自补入单位或其他作者。
- 正文（含标题、图表文字，按空格粗略统计）约 4563 词，最终以会议计数规则为准。

## 投稿前还需处理
1. 核对正式发布的 2027 模板及匿名规则。当前隐藏了作者姓名，但正文中的 Flutecoma 项目名和原始截图仍保留，尚未完成全面去身份化审查。
2. 现行官方模板要求在 References 前加入 Ethical Standards。原稿没有独立声明；请确认资金、利益冲突、参与者/自我研究的伦理要求、录音来源与授权，以及动物声音素材的来源与采集情况后再填写。main.tex 中留有注释位置，未虚构伦理审批或授权。
3. 原稿第 5–6 节将比较实验描述为尚未开展的计划，转换后仍保持原样；排版完成不代表研究内容已达到投稿完成状态。
4. 文献条目中现有的 et al.、缺失页码等仍须核验补全。第 18 条未在正文引用，按原稿保留。
5. 录用后改为 documentclass[sigconf]{nimeart} 并确认作者单位、邮箱、版权和最终会议元数据。

全文内容未为压缩篇幅而删减，原有结论和研究状态未改写。

## 编译验证限制
本地 TeX 环境缺少必要组件，备用编译器的外部下载连接被自动审批阻止，因此本包未附已验证的 PDF。已静态检查图片路径、引用键、图号与正文段落保留情况；请在 Overleaf 点击 Recompile 完成实际编译与分页检查。
