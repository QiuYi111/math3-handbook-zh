---
title: 本章小结
---

- $P(T, 2\varepsilon) \le N(T, \varepsilon) \le P(T, \varepsilon)$（@prop:rmn-packing），且单位球面有一个网，其点数至多为$(1 + 2/\varepsilon)^n$（@prop:rmn-volume）。
- 两个$\varepsilon$-网给出$\lVert A \rVert$，误差至多相差因子$1/(1 - 2\varepsilon)$（@lem:rmn-net-norm）。
- 均值为$0$的独立次高斯元素给出$\lVert A \rVert \le CK(\sqrt m + \sqrt n + t)$，概率至少为$1 - 2e^{-t^2}$（@thm:rmn-upper）。
- 独立的各向同性次高斯行使$\lvert s_k(A) - \sqrt m \rvert \le CK^2(\sqrt n + t)$对所有$k$成立，概率相同（@thm:rmn-two-sided）。因此，高矩阵近似等距（@cor:rmn-isometry）。
- 二次型尾界的界：先由高斯给出，即$\lVert A \rVert_F$，再由指数给出，即$\lVert A \rVert$（@thm:rmn-hanson-wright）。
- 兰兰所求的$S$与$T$的第$k$个特征向量的夹角正弦至多为$2 \lVert S - T \rVert$除以间隙（@thm:rmn-davis-kahan）。第二个特征向量能找出两个组，错误至多为$C/\mu^2$，概率至少为$1 - 2e^{-n}$（@thm:rmn-communities）。
- 对于方的高斯矩阵$\mathbb{P}(s_n(G) \le \varepsilon/\sqrt n) \le C\varepsilon$（@thm:rmn-smallest）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $s_k(A)$|$A$的奇异值，$s_1(A) \ge \cdots \ge s_n(A)$|@sec:rmn-opening |
| $N(T, d, \varepsilon)$|$T$的覆盖数，用开球，球心在$T$中|@sec:rmn-covering |
| $P(T, d, \varepsilon)$|$T$的包装数|@sec:rmn-covering |
| $d_H(u, v)$|汉明距离，即$u$与$v$不同的位置数|@sec:rmn-covering |
| $V(n, r)$|半径为$r$的汉明球内的点数|@sec:rmn-covering |
| $\bar A$|网络表格$A$的均值|@sec:rmn-communities |
| $\gamma$|一个特征值与其他特征值的距离|@sec:rmn-communities |
| $G$|元素为独立$N(0, 1)$的方阵|@sec:rmn-square |
