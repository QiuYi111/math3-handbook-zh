---
title: 本章小结
---

- 我们计数不含禁用模式的集合。这些模式是超图的边，而这些集合是它的独立集（@def:hcon-independent）。
- 一张包含$[n]$上所有无三角形图的列表，若其中的图都无三角形，则至少需要$2^{n^2/8}$个成员（@prop:hcon-many-maximal）。而三角形较少的图，可以列成很短的列表。
- Kleitman 和 Winston 的算法在图 (@alg:hcon-graph-container) 中找到一个独立集 $I$ 的小部分 $S$。$I$ 的容器仅依赖于 $S$ (@lem:hcon-graph-container)。
- 在$[n]$上，无 4 圈的图至多有$2^{C n^{3/2}}$个（@thm:hcon-c4-free）。
- 容器引理需要一个边分布均匀的超图：即码度最大值满足界限@eq:hcon-condition。于是每个独立集都有一个至多含$(k-1) b$个元素的指纹，并有一个至少缺$\delta r$个顶点的容器（@lem:hcon-container）。
- 证明至多进行$k$轮。每一轮要么排除许多顶点，要么得到一个边更小、但边数仍然很多的超图（@lem:hcon-round）。
- 我们反复使用这个引理，直到容器只有很少的边（@cor:hcon-iterate）。对于不含$H$的图，指纹至多有$C n^{2 - 1/m_2(H)}$条边，容器中$H$的拷贝数少于$\varepsilon n^{v(H)}$个（@thm:hcon-containers）。由超饱和性，容器也只有很少的边（@cor:hcon-few-edges）。
- 在$[n]$上不含$H$的图有$2^{\operatorname{ex}(n, H) + o(n^2)}$个（@thm:hcon-count）。几乎所有的无三角形图，删除至多$\varepsilon n^2$条边后都会变成二部图（@thm:hcon-typical）。
- 当$p \ge C n^{-1/m_2(H)}$时，$G(n, p)$中不含$H$的最大子图通常至多有$(\pi(H) + \varepsilon) p \binom n2$条边（@thm:hcon-random-turan）。当$p = c\, n^{-1/m_2(H)}$且$c > 0$较小时，这不对（@prop:hcon-sharp）。
- 集合$[n]$有$2^{n/2 + o(n)}$个和自由子集（@thm:hcon-sum-free）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F_n(H)$ | $[n]$上不含$H$的图的个数 | @sec:hcon-counting |
| $S(I)$ | 独立集$I$的指纹 | @sec:hcon-graphs |
| $A(I)$ | 算法停止时仍处于开放状态的顶点 | @sec:hcon-graphs |
| $R$ | 算法停止时尚开放的顶点数 | @sec:hcon-graphs |
| $f(S)$ | 指纹$S$对应的容器 | @sec:hcon-lemma |
| $V(\mathcal{H})$, $e(\mathcal{H})$ | 超图$\mathcal{H}$的顶点集和边数 | @sec:hcon-lemma |
| $\mathcal{H}[U]$ | $\mathcal{H}$在$U$中的边构成的超图 | @sec:hcon-lemma |
| $d_{\mathcal{H}}(T)$ | $\mathcal{H}$中含集合$T$的边数 | @sec:hcon-lemma |
| $\Delta_\ell(\mathcal{H})$ | 包含一组$\ell$个顶点的边数最大值 | @sec:hcon-lemma |
| $\mathcal{T}_n$ | $K_n$中三角形构成的超图；它的顶点是$[n]$中的对 | @sec:hcon-lemma |
| $b$, $r$ | 容器引理条件中的两个数 | @sec:hcon-lemma |
| $\delta$ | 容器引理的常数 $2^{-k(k+1)}$ | @sec:hcon-lemma |
| $D_\ell^{(i)}$ | 第$i$轮证明中度数的上界 | @sec:hcon-proof |
| $m_2(H)$ | 图$H$的 2-密度 | @sec:hcon-main |
| $\pi(H)$ | $H$ 的 Turán 密度 | @sec:hcon-main |
| $V_p$ | $V$的随机子集，其中每个元素以概率$p$被包含 | @sec:hcon-random-turan |
