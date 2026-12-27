---
title: 本章小结
---

- 若$L/K$的剩余域扩张是可分的，则对某个元素$x$有$\mathcal{O}_L = \mathcal{O}_K[x]$（@thm:lrmg-monogenic）。因此一个元素可以刻画所有自同构。
- $G_i$由在$\mathcal{O}_L/\Pi^{i + 1}$上作用平凡的自同构构成。$G/G_0$是剩余域扩张的伽罗瓦群，且对于子群$H$，$H_i = H \cap G_i$成立（@prop:lrmg-lower）。
- $G_0/G_1$同构于$\ell^\times$的一个子群，且对于$i \geq 1$，$G_i/G_{i + 1}$同构于$\ell$的一个子群（@thm:lrmg-quotients）。因此$G_1$是$G_0$中唯一的Sylow$p$-子群，且局部域上的每个有限Galois群都是可解群（@cor:lrmg-solvable）。
- $G_u$在商群$G/H$中的像的值是$\varphi_{L/M}(u)$（@thm:lrmg-herbrand）。Herbrand函数在塔中复合（@prop:lrmg-tower）。
- 在上编号中，群取商时编号不变（@thm:lrmg-upper），对无穷扩张也成立（@cor:lrmg-infinite）。对于阿贝尔群，上断裂点为整数。这是Hasse–Arf定理，此处不加证明地叙述（@thm:lrmg-hasse-arf）。
- 对于$\mathbb{Q}_p(\zeta_{p^n})$，其中关于$v \geq 0$的群$G^v$由$a \equiv 1 \pmod{p^m}$组成，这里$m$是满足$\geq v$的最小整数（@prop:lrmg-cyclotomic）。
- 对于局部域的素数度$r$的循环扩张，范群的指数为$r$（@thm:lrmg-norm-index）。在单位群的每一层上，范映射都是双射，断裂点处除外（@lem:lrmg-norm-filtration）。
- 对于艾森斯坦多项式$g(x)$，$g(\Pi x + \Pi)$的牛顿多边形显示所有断裂点（@prop:lrmg-ramification-polygon，@alg:lrmg-breaks）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $i_G(\sigma)$ | $y \in \mathcal{O}_L$中$\sigma(y) - y$的最小赋值 | @sec:lrmg-lower |
| $G_u$ | 下编号中的分歧群 | @sec:lrmg-lower |
| $\theta_i$ | $G_i/G_{i + 1}$上的映射$\sigma \mapsto \frac{\sigma(\Pi)}\Pi$ | @sec:lrmg-quotients |
| $\varphi_{L/K}$ | Herbrand函数 | @sec:lrmg-herbrand |
| $\psi_{L/K}$ | Herbrand函数的逆 | @sec:lrmg-herbrand |
| $G^v$ | 上编号中的分歧群 | @sec:lrmg-upper |
| $N_m$ | 单位群第$m$层上的范数 | @sec:lrmg-norm-index |

## 主要例子

| 扩张 | $G_0, G_1, \dots$的阶 | 下断裂点 | 上断裂点 |
| --- | --- | --- | --- |
| $\mathbb{Q}_2(\sqrt3)$在$\mathbb{Q}_2$上的扩张 | $2, 2, 1$ | $1$ | $1$ |
| $\mathbb{Q}_2(\sqrt2)$在$\mathbb{Q}_2$上的扩张 | $2, 2, 2, 1$ | $2$ | $2$ |
| $\mathbb{Q}_2(\zeta_8)$在$\mathbb{Q}_2$上的扩张 | $4, 4, 2, 2, 1$ | $1, 3$ | $1, 2$ |
| $\mathbb{Q}_3(\zeta_9)$在$\mathbb{Q}_3$上的扩张 | $6, 3, 3, 1$ | $0, 2$ | $0, 1$ |
| $\mathbb{Q}_3(\sqrt[3]2, \zeta_3)$在$\mathbb{Q}_3$上的扩张 | $6, 3, 1$ | $0, 1$ | $0, \frac12$ |
| $\mathbb{Q}_3(\sqrt[3]3, \zeta_3)$在$\mathbb{Q}_3$上的扩张 | $6, 3, 3, 3, 1$ | $0, 3$ | $0, \frac32$ |
