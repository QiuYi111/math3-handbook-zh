---
title: 本章小结
---

- 一个模$M$平坦，当且仅当对每个有限生成理想$I$，映射$I \otimes_A M \to M$都是单射（@thm:flt-ideal-criterion）；也当且仅当$M$中的每个关系$\sum_i a_i x_i = 0$都是平凡的（@thm:flt-equational）。
- 在主理想整环或戴德金整环上，平坦意味着无挠（@prop:flt-pid，@prop:flt-dedekind）。在$k[x, y]$上，理想$(x, y)$是无挠的但不是平坦的。
- 平坦性是局部的（@prop:flt-local）。平坦模的直接极限和局部化仍平坦（@prop:flt-limits）。
- 局部环上有限生成的平坦模是自由的（@thm:flt-local-free）。对有限呈示模，平坦、投射、局部自由三者相同，Fitting 理想给出秩（@prop:flt-projective）。
- 平坦性由基变换和复合保持（@prop:flt-base-change）。一个平坦映射当且仅当在谱上是满射时，才是忠实平坦的（@thm:flt-faithful）。平坦局部同态是忠实平坦的（@cor:flt-local-faithful）。
- 平坦映射具有下降性质（@thm:flt-going-down）。对诺特局部环，这给出$\dim B = \dim A + \dim B/\mathfrak{m}B$（@prop:flt-dimension-formula）。
- 诺特环的$I$-进完备化是平坦的；当且仅当$I$位于雅各布森根中（@prop:flt-completion）时，它是忠实平坦的。
- 族$xy = t$在任意特征下都关于$t$-直线平坦。吹胀图$y \mapsto xu$不平坦，尽管它是无挠的（@ex:flt-dimension，@ex:flt-families）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_I$ | 兰兰、本、小金的映射 $I \otimes_A M \to M$、$a \otimes m \mapsto am$，对于理想 $I$ | @sec:flt-ideal-criterion |
| $M^+$ | $M$的字符模 | @sec:flt-ideal-criterion |
| $M_{\mathfrak{p}}$ | 在素理想 $\mathfrak{p}$ 处对 $M$ 的局部化 | @sec:flt-local |
| $\operatorname{Fitt}_j(M)$ | 第$j$个拟理想 of $M$，其中 $\operatorname{Fitt}_{-1}(M) = 0$ | @sec:flt-local |
| $k(\mathfrak{p})$ | 在$\mathfrak{p}$处的余域 | @sec:flt-local |
| $\hat{A}$ | $I$的$A$-进完成环 | @sec:flt-completion |
| $P_{\mathfrak{p}}$ | 光滑纤维在素数处的希尔伯特多项式 $\mathfrak{p}$ | @sec:flt-families |
