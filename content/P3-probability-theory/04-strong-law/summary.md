---
title: 本章小结
---

- 独立项的随机级数 $\sum_n X_n$ 以概率 $0$ 或 $1$ 收敛。强大数定律归结为这样的级数：若 $\sum_k (X_k - \mu)/k$ 收敛，则由克罗内克引理（@lem:slaw-kronecker），$S_n / n \to \mu$。级数 $\sum_k \varepsilon_k / k$ 收敛，其和的方差为 $\pi^2/6$。
- 柯尔莫哥洛夫最大不等式给出部分和路径离开带区的概率的上界 $\operatorname{Var}(S_n) / \lambda^2$（@thm:slaw-maximal）。证明使用首次离开时间 $\tau$，它是一个停时。莱维不等式比较对称项的最大值与最后一个和项（@prop:slaw-levy-inequality）；对有界项，当 $\operatorname{Var}(S_n)$ 相对 $(\lambda + c)^2$ 很大时，路径离开带区的概率很高（@lem:slaw-lower-maximal）。
- 若对独立的中心化项有 $\sum_n \operatorname{Var}(X_n) < \infty$，则 $\sum_n X_n$ 几乎必然收敛（@thm:slaw-variance-series）。级数 $\sum_n \varepsilon_n a_n$ 收敛当且仅当 $\sum_n a_n^2 < \infty$（@prop:slaw-rademacher）。
- 柯尔莫哥洛夫三级数定理判定每一个独立项级数：令 $Y_n = X_n \mathbf{1}\{\lvert X_n \rvert \le c\}$，级数几乎必然收敛当且仅当 $\sum_n \mathbb{P}(\lvert X_n \rvert > c)$、$\sum_n \mathbb{E}[Y_n]$ 和 $\sum_n \operatorname{Var}(Y_n)$ 都收敛（@thm:slaw-three-series）。必要性用到对称化和下最大不等式。
- 柯尔莫哥洛夫强律：若$\sum_n \operatorname{Var}(X_n) / n^2 < \infty$，则$(S_n - \mathbb{E}[S_n]) / n \to 0$几乎必然成立（@thm:slaw-kolmogorov）。通过在水平$n$处截断，可证明独立同分布随机变量具有有限均值时的强律（@prop:slaw-iid-truncation）。
- 有限均值不能去掉：若 $\mathbb{E}[\lvert X_1 \rvert] = \infty$，则 $\limsup_n \lvert S_n \rvert / n = \infty$（@thm:slaw-converse），柯西变量的滑动平均永不收敛。均值为无穷的非负变量有 $S_n / n \to \infty$（@prop:slaw-infinite-mean）。
- 应用：更新次数满足 $N_t / t \to 1/\mu$（@prop:slaw-renewal）；经验分布函数一致收敛（@prop:slaw-glivenko-cantelli）；信源每符号的信息量趋于其熵，对 $p = 0.2$ 的偏置比特，熵为 $0.7219$ 比特。
- 迭代对数定律给出了波动的精确大小：$\limsup_n S_n / \sqrt{2 \sigma^2 n \log \log n} = 1$（@prop:slaw-lil），此处列出，并在P4中证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S_n$ | 部分和 $X_1 + \cdots + X_n$ | @sec:slaw-random-series |
| $Y_n$ | 截断 $X_n \mathbf{1}\{\lvert X_n \rvert \le c\}$ | @sec:slaw-three-series |
| $\varepsilon_n$ | 独立的随机符号，每个取 $1$ 或 $-1$，概率各为 $\frac12$ | @sec:slaw-random-series |
| $N_t$ | 到时刻 $t$ 的更新次数 | @sec:slaw-uses |
| $F_n(x)$ | $X_1, \ldots, X_n$的经验分布函数 | @sec:slaw-uses |
