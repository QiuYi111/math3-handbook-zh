---
title: 本章小结
---

- 映射$f \colon X \to Y$连续是指每个开集的原像都是开集（@def:tmap-continuous）。这恰好在每个闭集的原像都是闭集时成立，也恰好在$f$在每一点都连续时成立，以及在基的每个元素的原像都是开集时成立（@thm:tmap-equivalent-forms）。对于度量空间，这等价于N3中的连续性。
- 常值映射、恒等映射以及连续映射的复合都是连续的（@prop:tmap-composition），限制也是连续的。在有限个闭集或开集上分别连续、且在集合相交处取值一致的映射，可以粘合成一个连续映射（@thm:tmap-pasting）。只需检验子基（@prop:tmap-subbasis-test）。
- 同胚是连续双射且其逆映射也连续，而$X \cong Y$表示这样的映射存在（@def:tmap-homeomorphism）。区间$(0, 1)$与$\mathbb{R}$同胚，圆去掉一个点后也通过立体投影与之同胚（@prop:tmap-stereographic）。将$[0, 1)$缠绕到圆周上的映射是连续双射，但不是同胚（@ex:tmap-wrap）。嵌入是同胚到其像上的映射（@def:tmap-embedding）。
- 开映射将开集映为开集，闭映射将闭集映为闭集（@def:tmap-open-map，@def:tmap-closed-map）。连续双射是同胚当且仅当它是开映射，当且仅当它是闭映射（@prop:tmap-open-bijection）。平面到直线的投影是开映射但不是闭映射（@ex:tmap-projection）。
- 映射族$f_i \colon X \to Y_i$的初始拓扑是使这些映射都连续的最粗拓扑；映入它的一个映射连续，当且仅当它与每个$f_i$的复合都连续（@thm:tmap-initial-universal）。映射族$g_i \colon X_i \to Y$的最终拓扑是使这些映射都连续的最细拓扑；从它出发的一个映射连续，当且仅当它与每个$g_i$的复合都连续（@thm:tmap-final-universal）。
- 连续映射保持序列的极限（@prop:tmap-sequential）。从余可数直线到离散直线的恒等映射保持极限，但不连续（@ex:tmap-cocountable）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X \cong Y$ | $X$与$Y$是同胚的 | @sec:tmap-homeomorphisms |
| $f^{-1}(V)$ | $V$在$f$下的原像，即把$f$映射到$V$的点 | @sec:tmap-continuity |
