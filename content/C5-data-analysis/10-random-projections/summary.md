---
title: 本章小结
---

- 高斯随机投影是映射$f(x) = Gx/\sqrt{k}$，其中$k \times d$矩阵$G$的元素是独立的标准正态变量（@def:jll-random-projection，@alg:jll-gaussian）。它在平均意义上保持每个平方长度。
- 当随机变量的矩生成函数不超过$e^{\sigma^2 t^2/2}$时，称其以$\sigma^2$为方差代理是次高斯的（@def:jll-subgaussian）。均值为 0 的正态变量和有界变量都是次高斯的（@prop:jll-gaussian-bounded）。其尾部按$2e^{-s^2/(2\sigma^2)}$衰减（@prop:jll-subgaussian-tail），独立项的方差代理相加（@thm:jll-subgaussian-sum）。由此可得霍夫丁不等式。
- 对于固定的$x$，$\lVert Gx \rVert^2 / \lVert x \rVert^2$服从分布$\chi^2(k)$，且满足$P(\lvert Q/k - 1 \rvert \ge \varepsilon) \le 2 e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$（@thm:jll-chi-squared）。符号矩阵和稀疏符号矩阵满足相同的界（@prop:jll-signs，@alg:jll-signs）。
- 约翰逊-林德斯特劳斯引理：在任意维度下（@thm:jll-lemma），$k \ge 4 \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$个行向量以至少$1/n$的概率，使$n$个点之间的所有平方距离保持在$1 \pm \varepsilon$的范围内。一般来说，任何映射的效果都不会好于$c \, \varepsilon^{-2} \ln n$（@prop:jll-lower-bound）。
- 球面$S^{d-1}$上存在一个$\rho$-网，最多包含$(1 + 2/\rho)^d$个点（@thm:jll-net）。结合@lem:jll-net-norm，可以证明：量级为$(d + \ln(1/\delta))/\varepsilon^2$的$m$个高斯行可以嵌入整个$d$维子空间（@def:jll-subspace-embedding，@thm:jll-subspace）。
- 草图求解法用$\min \lVert S(Xb - y) \rVert$代替$\min \lVert Xb - y \rVert$。如果$S$能嵌入$[X \ y]$的列空间，那么平方残差不超过最小残差的$(1 + \varepsilon)/(1 - \varepsilon)$倍（@def:jll-sketch，@thm:jll-sketch，@alg:jll-sketch-ls）。这个草图还能给出一个预条件子。
- 随机SVD的范围查找器对$A$的行进行随机投影。投影空间中得到的最近邻，在$(1 + \varepsilon)/(1 - \varepsilon)$倍以内是最优的；@alg:jll-knn-recall衡量了它保留了多大比例的最近邻。

## 符号说明

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G$ | 随机投影的 $k \times d$ 标准正态矩阵 | @sec:jll-opening |
| $\varepsilon$ | 扭曲：平方长度保持在因子 $1 \pm \varepsilon$ | @sec:jll-opening |
| $\operatorname{subG}(\sigma^2)$ | 方差参数为$\sigma^2$的亚高斯随机变量 | @sec:jll-subgaussian |
| $\chi^2(k)$ | 自由度为$k$的卡方分布 | @sec:jll-norm |
| $S$ | 一个草图矩阵：随机的$m$行$n$列矩阵 | @sec:jll-subspace |
