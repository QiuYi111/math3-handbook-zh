---
title: 本章小结
---

- 设$K$完备，并带有离散赋值。$K$的不分歧扩张对应于剩余域的有限可分扩张，同态也相同（@thm:lunr-unramified）。
- 局部域对每个次数$n$恰有一个不分歧扩张$K_n$。它由阶为$q^n - 1$的单位根生成，其群是循环群，以弗罗贝尼乌斯自同构为生成元（@cor:lunr-each-degree）。$K$中的每个单位都是来自$K_n$的范（@prop:lunr-norm-units）。
- 若剩余域扩张可分，则有限扩张有最大的不分歧部分$L_0$，且$L/L_0$是完全分歧的（@cor:lunr-inertia-field）。所有不分歧扩张的并$K^{ur}$的剩余域是$k$的可分闭包（@thm:lunr-maximal）。
- 完全分歧扩张是形如$K(\Pi)$的域，其中$\Pi$是艾森斯坦多项式的根，且$\mathcal{O}_L = \mathcal{O}_K[\Pi]$（@thm:lunr-eisenstein）。
- 次数$e$不被$k$的特征整除的完全分歧扩张可写成$K(\sqrt[e]{\pi})$，其中$\pi$是素元（@thm:lunr-tame）。局部域上的驯伽罗瓦群有两个生成元，满足$\varphi\tau\varphi^{-1} = \tau^q$（@prop:lunr-tame-group）。
- 特征不整除$n$的局部域$K$，在$\bar K$中只有有限多个次数为$n$的扩张（@thm:lunr-finitely-many）。塞尔的Ω公式给出对所有完全分歧扩张求和所得的$q^{-(d(L) - n + 1)}$之和：其值为$n$（@thm:lunr-mass）。
- 域$\mathbb{Q}_p(\zeta_{p^n})$是次数为$p^{n - 1}(p - 1)$的完全分歧扩张，素元为$1 - \zeta_{p^n}$（@thm:lunr-cyclotomic）。阶与$p$互素的单位根生成不分歧扩张（@cor:lunr-cyclotomic）。
- 用一个不分歧步骤和一个艾森斯坦步骤，就能在$\mathbb{Q}_p$的每个有限扩张中进行计算（@alg:lunr-arithmetic）。质量公式说明一份域列表是否完整（@ex:lunr-cubic-three）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $K_n$ | $K$的无分歧扩张，次数为$n$ | @sec:lunr-local |
| $K^{ur}$ | $K$的最大的无分歧扩张 | @sec:lunr-maximal |
| $L_0$ | $K$在$L$中的最大无分歧扩张 | @sec:lunr-maximal |
| $d(L)$ | 以$L$的素元为根的艾森斯坦多项式的判别式的赋值 | @sec:lunr-finite |
