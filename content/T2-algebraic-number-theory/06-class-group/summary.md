---
title: 本章小结
---

- 每一类群$\operatorname{Cl}(K)$都包含一个范数至多为闵可夫斯基界$M_K$的理想$\mathcal{O}_K$。因此，类群是有限的，其阶数$h_K$即为类数（@thm:fcls-finite）。
- 在类 $c$ 中寻找一个小理想，可取类 $c^{-1}$ 的理想 $\mathfrak{a}$ 中的一个小元素 $\alpha$。包含 $(\alpha) = \mathfrak{a}\mathfrak{c}$ 的理想 $\mathfrak{c}$ 属于 $c$。
- 范数不超过$M_K$的素理想的类生成了类群，且每个范数为$K^\times$、其理想是这些素理想乘积的元素都给出一个关系（@prop:fcls-generators）。
- 手工计算分为两部分。范数较小的元素产生关系，而没有解的范数方程表明理想不是主理想（@sec:fcls-by-hand）。
- 矩阵关系的Smith形式给出一个映射到$\operatorname{Cl}(K)$的群。搜索只能为$h_K$提供上界。当群中没有阶为素数的元素生成主理想时（@prop:fcls-search），答案是正确的。
- 在实二次域中，一个单位$\varepsilon > 1$限制了生成元的大小，因此可以通过有限次检验判断一个理想是否为主理想（@lem:fcls-real-generator）。
- 设$d > 1$为无平方因子数，$d \not\equiv 3 \pmod 4$且$3 \nmid h_K$对于$K = \mathbb{Q}(\sqrt{-d})$。则$x^2 + d = y^3$仅有整数解当且仅当$d = 3a^2 \pm 1$，即$y = a^2 + d$和$x = \pm a(a^2 - 3d)$（@thm:fcls-cubes）。
- 如果 $S$ 中素类生成 $\operatorname{Cl}(K)$，则 S-整数环 $\mathcal{O}_{K,S}$ 是主理想整环（@prop:fcls-s-integers）。
- 所有$K$的理想在一个次数至多为$h_K$（@cor:fcls-all-principal）的扩张中都变为主理想。
- 兰兰的引理是一个弱除法：某个倍数$ta$与$1 \leq t \leq T$相乘后，对$b$取模有较小的余数。它给出了一个不依赖体积的有限性证明（@lem:fcls-hurwitz，@prop:fcls-divisors）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M_K$ | $K$（第五章）的闵可夫斯基界 | @sec:fcls-finite |
| $h_K$ | $K$的类数，$\operatorname{Cl}(K)$的阶 | @sec:fcls-finite |
| $\Lambda$ | 所有选定生成元之间的关系构成的群 | @sec:fcls-machine |
| $S$ | 一个非零素数的有限集合属于 $K$ | @sec:fcls-s-integers |
| $\mathcal{O}_{K,S}$ | $K$的S-整数环 | @sec:fcls-s-integers |
| $T$ | 赫尔维茨引理中的倍数个数 | @sec:fcls-second-proof |
