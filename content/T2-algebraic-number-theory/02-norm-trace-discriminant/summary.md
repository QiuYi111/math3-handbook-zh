---
title: 本章小结
---

- $\alpha$的范数和迹是其各嵌入像的乘积与和，在塔中也是如此（@prop:nrmd-embeddings）。$K$中的整数的范数和迹属于$\mathbb{Z}$，一个整数是单位当且仅当它的范数为$1$或$-1$（@prop:nrmd-units）。
- 一个基的判别式是$\det(\operatorname{Tr}(w_iw_j)) = \det(\sigma_i(w_j))^2$（@prop:nrmd-square）。基变换$P$使判别式乘以$\det(P)^2$（@prop:nrmd-change）。
- $K$的所有整基有相同的判别式，这就是数域$d_K$的判别式（@def:nrmd-field-discriminant）。
- 基底$1, a, \dots, a^{n-1}$的判别式等于$a$的最小多项式$f(x)$的判别式，它等于$(-1)^{n(n-1)/2}\operatorname{N}(f'(a))$（@prop:nrmd-power-basis）。对$x^n + ax + b$，有一个公式（@prop:nrmd-trinomial）。
- 在$\mathcal{O}_K$中，指数为$m$的格的判别式是$m^2d_K$（@thm:nrmd-index）。所以判别式为无平方因子的整基就是整基（@cor:nrmd-squarefree）。
- 若$p$整除指数，则缺少一个分母为$p$的整数（@prop:nrmd-test）。寻找这个整数就能得到整基（@alg:nrmd-basis）。对使多项式满足艾森斯坦判别法的素数$p$，不需要寻找（@lem:nrmd-eisenstein）。
- $\mathbb{Q}(\zeta_p)$中的整数是$\mathbb{Z}[\zeta_p]$（@ex:nrmd-cyclotomic）。对$\mathbb{Q}(\sqrt[3]{hk^2})$，判别式为$-27h^2k^2$或$-3h^2k^2$，由$hk^2$模$9$的余数决定（@prop:nrmd-pure-cubic）。
- $d_K$的符号是$(-1)^{r_2}$（@prop:nrmd-sign），且模$4$时$d_K$为$0$或$1$（@thm:nrmd-stickelberger）。
- 若$[KL : \mathbb{Q}] = [K : \mathbb{Q}][L : \mathbb{Q}]$，且$d_K$与$d_L$互素，则两个整基两两相乘得到$KL$的一个整基（@thm:nrmd-composite）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{N}_{L/K}(\alpha)$ | $\alpha$从$L$到$K$的范数 | @sec:nrmd-norm |
| $\operatorname{Tr}_{L/K}(\alpha)$ | $\alpha$从$L$到$K$的迹 | @sec:nrmd-norm |
| $\operatorname{N}(\alpha)$ | 从$K$到$\mathbb{Q}$的范数 | @sec:nrmd-norm |
| $\operatorname{Tr}(\alpha)$ | 从$K$到$\mathbb{Q}$的迹 | @sec:nrmd-norm |
| $\operatorname{disc}(w_1, \dots, w_n)$ | 一个基的判别式 | @sec:nrmd-basis |
| $d_K$ | 数域 $K$的判别式，及其符号 | @sec:nrmd-basis |
| $\operatorname{disc} f$ | 多项式 $f(x)$ 的判别式 | @sec:nrmd-polynomial |
| $\operatorname{disc}\mathbb{Z}[a]$ | 基$1, a, \dots, a^{n-1}$的判别式 | @sec:nrmd-polynomial |
| $[\mathcal{O}_K : \Lambda]$ | 格点 $\Lambda$ 在 $\mathcal{O}_K$ 中的指数 | @sec:nrmd-index |
