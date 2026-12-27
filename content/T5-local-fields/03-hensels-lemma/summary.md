---
title: 本章小结
---

- 设$K$完备，$f \in \mathcal{O}[x]$，且$\bar f \neq 0$。若$\bar f$分解为互素因式，则可提升为$\mathcal{O}$上的分解$f = gh$，其中$g$保持次数不变（@thm:lhen-factorization）。值群可以是稠密的。
- 当$g$是首一多项式时，在每个局部环上只有唯一的提升（@cor:lhen-unique-factors）。约化互素意味着$\operatorname{Res}(g, h)$是单位（@lem:lhen-coprime）。
- 完备域上不可约多项式的最大系数是首项或末项。若它是首一多项式且常数项为整数，则所有系数都是整数（@cor:lhen-ends）。
- 若$\lvert f(a) \rvert < \lvert f'(a) \rvert^2$，则恰有一个根比$\lvert f'(a) \rvert$更接近$a$，且牛顿法使有效数字加倍（@prop:lhen-newton）。
- 剩余域有$q$个元素的局部域恰好包含$q - 1$个单位根，其阶与$p$互素（@prop:lhen-roots-of-unity）。若$\lvert u - 1 \rvert < \lvert m \rvert^2$，则$u$是$m$次幂（@prop:lhen-powers）。
- 对于$n$个方程、$n$个未知数的情形，导数的行列式$J$取代了$f'$（@thm:lhen-several）。对于因式，这给出条件$\lVert f - g_0h_0 \rVert < \lvert \operatorname{Res}(g_0, h_0) \rvert^2$（@cor:lhen-resultant）。
- 在局部域上，多项式在$\mathcal{O}^n$中有公共零点，当且仅当它们在每个模$\pi^m$下都有公共零点。对于齐次形式，我们使用本原零点（@prop:lhen-compactness）。
- 模$\pi$的光滑零点可以提升，其上有$q^{(n - 1)(m - 1)}$个模$\pi^m$的零点（@prop:lhen-smooth）。在奇异零点处没有这样的规则（@ex:lhen-node）。
- 若单根都能提升，则称局部环是亨泽尔的。对于秩一赋值环，互素因子的提升与牛顿条件都等价于这一点（@thm:lhen-henselian）。$\mathbb{Z}_p$中的代数元素构成一个亨泽尔环，但它不完备（@prop:lhen-algebraic）。
- 要对$f \in \mathbb{Z}[x]$作因式分解，可以先模一个素数分解，再以翻倍的精度提升（@alg:lhen-lift），然后检验提升后因式的乘积。界$(M + 2)^d$说明了需要多少位数字（@lem:lhen-coefficient-bound）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{O}$ | $K$的赋值环，简称 $\mathcal{O}_K$ | @sec:lhen-opening |
| $\bar f$ | 多项式$f$模极大理想后的约化 | @sec:lhen-factorization |
| $\lVert f \rVert$ | $f$的高斯范数，即其系数绝对值的最大值 | @sec:lhen-ends |
| $\operatorname{Res}(g, h)$ | 结果式，即乘以$h$在模$g$下的行列式 | @sec:lhen-factorization |
| $J(x)$ | $n$多项式的导数矩阵的行列式 | @sec:lhen-several |
