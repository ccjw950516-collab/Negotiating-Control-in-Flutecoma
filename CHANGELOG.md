# 修改日志 · Negotiating Control in Flutecoma

这份日志记录每一轮修改：改了哪些文件、哪些章节，以及具体怎么改的。新的记录写在最上面。

- 行号指的是这一轮修改**之后**的 `content.tex` 行号。之后再改文件，行号可能会变，所以每条都同时写了章节名。
- 每条记录都附有 git 提交号。在终端运行 `git show <提交号>` 可以看到逐行对比；也可以在 GitHub 的 Commits 页面点开对应提交查看。
- 想撤回某一轮修改的话，说出对应的提交号就可以。

---

## 2026-12-01 · 第一轮全文润色

**范围**：语言和结构润色。论点、术语、研究状态（比较实验尚未进行）和引用关系都保持不变。
**涉及文件**：`main.tex`、`content.tex`、`references.bib`
**正文字数**：润色后约 4,000 词（NIME 2027 的要求是 2,000–6,000 词）

### 全文通用的改法
以下几类改动每一节都有，后面的分节记录不再重复：
- **缩短长句**：去掉 "This capacity…"、"In this sense…"、"It is important to…" 这类铺垫。
- **人称**：论文有两位作者，所以 "This paper examines" 这类写法改成了 "We examine"；"The author" 改为 "One author"，与两位作者的事实一致，也不影响匿名。
- **减少重复的免责声明**：同一个限定条件（比如"不能推广到其他演奏者"）只在必要的地方保留，其余集中到 Limitations。
- **核心术语首次出现时用斜体**，例如 *constrained uncertainty*、*system initiative*、*sonic withdrawal*、*listening forward*。

---

### ① 摘要 + Introduction · 提交 `798e4ba`
**位置**：`main.tex` 中的 abstract；`content.tex` 第 1–14 行（§1 Introduction）

| 位置 | 原文 | 修改后 | 原因 |
|---|---|---|---|
| 摘要 | …recorded-gesture replay **with** breath, whistling… | …recorded-gesture replay, **played with** breath, whistling… | 原文读起来像是"回放和呼吸声结合"，意思不对 |
| 摘要 | This paper asks how… | We ask how… | 统一人称 |
| 摘要 | …reflective analysis **without recruiting external performers**. | …reflective analysis. | 前面已经说明是第一人称研究，这句重复 |
| 摘要 | As these new comparisons have not yet been conducted… | Because these comparisons have not yet been carried out… | 措辞更顺 |
| §1 第 1 段 | …control is not exhausted by the question of which gesture produces which sound. | Control then involves more than which gesture produces which sound. | 原句太绕 |
| §1 第 3 段 | 三种 uncertainty 写在同一个长句里 | 拆成三句，每种机制的名称用斜体 | 让审稿人第一次读到就能抓住全文框架 |
| §1 第 3 段 | …not a claim that the software possesses intentions equivalent to… | …we do not claim that the software has intentions comparable to… | 更直接 |
| §1 第 4 段 | groun-ded | grounded | 修正从 Word 转换时留下的连字符 |
| §1 第 4 段 | No recruited-participant study, validated agency scale, or new comparative result is reported here. | 并入上一句：…no participant study or new comparative result is reported here. | 删掉冗余 |
| §1 第 4 段 | 贡献点 (1)(2)(3) 写在一个长句里 | 改为 `enumerate` 编号列表 | 让贡献点更醒目 |

---

### ② Related Work · 提交 `b787f98`
**位置**：`content.tex` 第 16–34 行（§2）

| 位置 | 修改内容 |
|---|---|
| §2.1 第 2 段 | `\cite{ref5}, \cite{ref6}` 合并为 `\cite{ref5,ref6}` |
| §2.2 第 1 段 | `\cite{ref3}, \cite{ref7}, \cite{ref8}` 合并为 `\cite{ref3,ref7,ref8}` |
| §2.2 第 1 段 | an author's impression of agency is not equivalent to evidence… → a designer's impression of agency does not show that… |
| §2.2 第 2 段 | 原来是两句话，合并为一句；*system initiative* 和 *experienced agency* 改用斜体，作为术语定义 |
| §2.3 第 1 段 | ambiguity as a design resource **rather than necessarily a flaw** → as a resource for design **rather than a flaw** |
| §2.3 第 2 段 | *sonic withdrawal* 改用斜体；"These are materially different operations, unified by…" 改为 "These operations differ materially, but all of them shape…" |

---

### ③ 乐器描述与三种机制 · 提交 `b356a41`
**位置**：`content.tex` 第 36–112 行（§3、§4）

| 位置 | 原文 | 修改后 | 原因 |
|---|---|---|---|
| §3.2 第 1 段 | `fluid.mlp-regressor~` | `\texttt{fluid.mlpregressor\textasciitilde{}}` | **对象名写错了**，正确写法没有连字符（第 5 节原本就写对了，两处不一致） |
| §3 全节 | record~、buffer~、fluid.dataset~、addpoint、fit、predictpoint、fluid.hpss~、delay~、mc.lores~、retune~、mc.reson~、live.gain~、ezdac~ | 全部改用 `\texttt{}` 等宽字体 | 让 Max 对象名和正文区分开 |
| §3.2 第 2 段 | Original / Musical / Experimental | 三条轨道名改用斜体 | 和正文区分开 |
| §3.2 第 1 段 | These configuration details… are not claims about model accuracy… | …we make no claims about model accuracy… | 更直接 |
| §3.3 第 1 段 | The original account describes discrete classification as too abrupt… | In the tested setup, discrete classification proved too abrupt… | 更直接 |
| §4.1 第 2 段 | The distinction will be tested by comparing… | Comparison~A (Section~\ref{sec:comparisons}) tests this by… | 加了交叉引用，连到第 5 节 |
| §4.3 第 1 段 | `mtr 2 @loop 1` | `\texttt{mtr~2~@loop~1}` | 等宽字体，并且不让它在空格处断行 |
| §4.3 第 1 段 | The existing project also describes the possibility of perturbing… it should not be described as… | The project also describes an option to perturb… it is not an evolving learned memory… | 删掉 "should not be described" 这类自我辩护的语气 |
| §4.4 标题 | What the mechanisms share---and where they differ | What the mechanisms share, and where they differ | 标题里不用破折号 |

---

### ④ 方法论与分析框架重组 · 提交 `c6eed9c`
**位置**：`content.tex` 第 114–176 行（§5、§6）。**这一轮有结构性改动。**

| 位置 | 修改内容 | 原因 |
|---|---|---|
| §6 原结尾段 | **删除** "These three subsections define analytical questions… **A final submission should replace this prospective framing with time-stamped excerpts…**" | ⚠️ 这句话读起来像是写给自己的备忘，等于告诉审稿人这是未完成稿 |
| §6.1 末尾（第 164 行） | **新增**一段过渡："Each of the three comparisons in Section~\ref{sec:comparisons} addresses an open analytical question…" | 把删掉那段里有用的部分保留下来，并连回第 5 节 |
| §5.2 标题后 | **新增** `\label{sec:comparisons}` | 供 §4.1 和 §6 交叉引用 |
| §5.2 | Condition A / B / C | *Comparison~A / B / C* | 和 §6 的叫法统一；"Condition" 应该指 on/off 这种条件，不是指一组对比 |
| §5.2 | 段首 "Three paired comparisons are proposed…" | "We propose three paired comparisons (Table~\ref{tab:contrasts})…" | 补上正文对表格的引用（原文没有引用这个表） |
| 表 1 标题 | Proposed mechanism-specific contrasts; no comparative trials are reported in **the present draft**. | Proposed mechanism-specific comparisons. Each pair isolates one source of constrained uncertainty. | 删掉 "draft" 一词；研究状态已经在 §5.1 说明过了 |
| §5.1 | The author occupies the dual role… | One author is both the instrument's designer and its performer. | 与两位作者的事实一致 |
| §5.3 | "should"、"can" 等不确定的措辞 | 改为 "will"、"writes"、"annotates" | 作为研究方案，语气更确定 |
| §5.5 标题 | Reflexivity, ethics, and limitations of the method | Reflexivity and ethics | 方法局限并入了最后一节 |
| §5.5 | **删除** "The self-study does not require treating a fictional external participant as a source of evidence." | 这句话意思费解，也没有必要 |
| §5.5 | **删除** "The analysis can support situated design claims but cannot establish population-level effects…" | 移到 §8 Limitations |
| §6 标题 | Design Insights and Comparative Analysis Framework | Design Insights and Analytical Questions | 避免和 §5 的 "Comparison design" 重复 |
| §6.1 | Three insights can be derived cautiously from… | Three insights follow from… | 减少自我限定 |
| §6.1 | a performance strategy termed listening forward | a performance strategy that we term *listening forward* | 术语用斜体 |
| §6.2–6.4 | The first / second / third prospective analysis will… | Comparison~A / B / C will… | 与 §5 对应起来 |
| §6.3 | 'taking the lead' | ``taking the lead'' | LaTeX 的标准引号写法 |

---

### ⑤ Discussion + Conclusion · 提交 `775f29a`
**位置**：`content.tex` 第 178–198 行（§7、§8）

| 位置 | 修改内容 |
|---|---|
| §7 第 3 段 | 三条设计建议原来写成 "First… Second… Third…" 的长段落，改为 `enumerate` 编号列表，每条的要点用斜体 |
| §7 第 3 段 | couple local uncertainty with… → *Pair local uncertainty with reliable macro-level controls.* |
| §7 第 2 段 | 三个并列的 "X introduces uncertainty about…" 合并为一句，后两项省略了重复的动词 |
| §8 第 1 段 | Because **the author** designed the instrument… → Because **one author** designed the instrument… |
| §8 第 1 段 | **新增** "…and findings from a single designer--performer cannot be generalized to other musicians"（从 §5.5 移过来） |
| §8 第 1 段 | the available Flutecoma **manuscript** and patch documentation → existing Flutecoma documentation and patches |
| §8 第 2 段 | processed sonic withdrawal → sonic withdrawal |

---

### ⑥ 参考文献修正 · 提交 `956a12b`
**位置**：`references.bib`。三条都对照 NIME 官方论文集核实过。

| 条目 | 问题 | 修正后 | 来源 |
|---|---|---|---|
| ref5 | **标题错误**："…MIR Explorations with FluCoMa"；作者只写了 "Xambó and others" | 标题改为 "…MIR Explorations with Personal and Crowdsourced Databases"；作者补全为 Xambó, Roma, Lerch, Barthet, Fazekas；补上 pp. 364–369、DOI 10.5281/zenodo.1302625 | [NIME 2018](https://nime.org/proc/nime2018_xambob/) |
| ref6 | 作者写成 "Roma and others" | 作者补全为 Roma, Green, Tremblay；补上 pp. 313–318、DOI 10.5281/zenodo.3672976 | [NIME 2019](https://nime.org/proc/nime2019_roma/) |
| ref3 | 漏了第二作者 | 补上 Wærstad；补上 pp. 244–250、DOI 10.5281/zenodo.11189170 | [NIME 2023](https://nime.org/proc/nime2023_35/) |

注：NIME 官网上 ref3 的标题印成了 "Co-**Creatives** Spaces"，应该是官方的笔误，这里保留了正确拼写 "Co-Creative Spaces"。

---

### 本轮没有处理的事项
- [ ] 在 Overleaf 编译检查（本地没装 LaTeX）
- [ ] Ethical Standards 一节（需要作者提供经费、利益冲突和素材来源等真实信息）
- [ ] ref18（Xenakis）正文里没有引用，靠 `\nocite` 加进去的，需要决定是否保留
- [ ] 其余参考文献（ref4、ref9、ref10 的 booktitle 不完整）还没有逐条核实
- [ ] 12 月 4 日 NIME 2027 公布模板和匿名规则后，需要再核对一遍
