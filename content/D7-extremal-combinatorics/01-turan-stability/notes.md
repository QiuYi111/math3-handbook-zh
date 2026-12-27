---
title: 补充阅读
---

## 历史

H. Rademacher于1941年证明了@thm:tstb-rademacher，但没有发表。P. Erdős给出了一个简短证明，并进一步研究了边数比$\frac{n^2}{4}$多几条的图 [@erdos1962]。J. W. Moon和L. Moser于1962年发表了他们的不等式 [@moonmoser1962]。L. Lovász和M. Simonovits求出了边数略多于Turán图边数的图中完全子图的最少个数 [@lovaszsimonovits1983]。

@sec:tstb-majorization的构造属于Erdős。Erdős和Simonovits在1966年前后发现极值图的稳定性，Simonovits把它变成一种寻找精确极值图的方法 [@simonovits1968]。Z. Füredi于2015年发表了@sec:tstb-furedi的简短证明 [@furedi2015]。B. Andrásfai、P. Erdős和V. T. Sós于1974年证明了关于最小度的定理 [@andrasfai1974]。@sec:tstb-minimum-degree中的证明沿用S. Brandt的做法 [@brandt2003]。A. E. Brouwer在一份关于彩票号码的报告中，求出了是$K_{r+1}$-自由但不是$r$-部图的图的最大边数 [@brouwer1981]。

Erdős问：一个无三角形图能离二部图有多远？他猜想$\frac{n^2}{25}$。1988年，他与R. Faudree、J. Pach和J. Spencer证明了@sec:tstb-bipartite-distance的界 [@erdosfaudree1988]。J. Balogh、F. C. Clemen和B. Lidický于2021年证明了$\frac{n^2}{23.5}$ [@balogh2021]。关于@exr:tstb-pentagon-map的结果属于R. Häggkvist [@haggkvist1982]。关于@exr:tstb-large-cut的界属于C. S. Edwards [@edwards1973]。

## 后续内容

第2章从完全图走向所有禁止子图。它证明了每个禁止子图和超图都有超饱和现象，并证明了Erdős-Stone-Simonovits定理。第5章利用@thm:tstb-stability和移除引理，推出所有禁止子图的稳定性定理。第10章介绍旗代数方法，用它得到了@sec:tstb-bipartite-distance中最好的界。第11章用图的极限再次证明稳定性。第12章用@lem:tstb-far说明几乎所有无三角形图都接近二部图。

## 其他书籍

[@bondy2008, Chapter 12]在研究稳定集和团的成果中讨论了Turán定理；[@zhao2023, Chapter 1]从最初的问题讲起，一直讲到当前的研究。Füredi的论文 [@furedi2015] 篇幅短，是很好上手的首篇研究论文。

Mathlib 包含 Turán 定理的等号情形，`SimpleGraph.isTuranMaximal_iff_nonempty_iso_turanGraph`，该定理需要 $0 < r$，并给出边数的上界，`SimpleGraph.CliqueFree.card_edgeFinset_le`[@mathlib2026]。Andrásfai-Erdős-Sós 定理是 `SimpleGraph.colorable_of_cliqueFree_lt_minDegree`。其证明使用了名为 `SimpleGraph.IsFiveWheelLike` 的 @sec:tstb-minimum-degree 配置。Füredi 及 Erdős 与 Simonovits 关于稳定性的定理未包含在 Mathlib 中。
