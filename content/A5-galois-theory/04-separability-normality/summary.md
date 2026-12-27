---
title: 本章小结
---

- $f = \sum a_ix^i$的形式导数是$f' = \sum ia_ix^{i-1}$（@def:sepn-formal-derivative）。它是线性的，并满足乘积法则（@prop:sepn-derivative-rules）。在特征为$p$时，非常数$f$的导数也可能是0，例如$x^p$。
- $\alpha$是$f$的重根，当且仅当$f'(\alpha) = 0$。$f$和$f'$的最大公因式在每个扩张域中都是同一个，它的根就是$f$的重根（@thm:sepn-multiple-root）。例如，对于$f = (x - 1)^3(x + 1)^2$，有$\gcd(f, f') = (x - 1)^2(x + 1)$。
- 一个多项式没有重根时称为可分离的，即当$\gcd(f, f') = 1$时。一个元素在它的最小多项式可分离时称为可分离的，一个代数扩张在它的所有元素都可分离时称为可分离的（@def:sepn-separable）。
- 不可约多项式$f$可分离，当且仅当$f' \neq 0$。在特征为0时，每个不可约多项式都可分离（@thm:sepn-char-zero）。在特征为$p$时，有$f' = 0$，当且仅当$f = g(x^p)$（@prop:sepn-inseparable-form）。在$\mathbb{F}_p(t)$上，$x^p - t = (x - \beta)^p$是不可约且不可分离的（@ex:sepn-xp-t）。
- Yun 算法反复计算与导数的最大公约数，把$f = c\,a_1a_2^2\cdots a_k^k$写成平方自由的$a_i$的乘积（@alg:sepn-squarefree）。在$\mathbb{F}_p$上，它多了一步取$p$次根。
- 一个域称为完美域，如果它上面的每个不可约多项式都可分离（@def:sepn-perfect）。特征为0的域和有限域都是完美域；特征为$p$的域是完美域，当且仅当它的弗罗贝尼乌斯映射是满射（@thm:sepn-perfect-fields）。$\mathbb{F}_p(t)$不是完美域。
- 可分性沿扩张塔向下传递（@prop:sepn-tower），也向上传递：$L/K$可分离，当且仅当$L/E$和$E/K$都可分离（@cor:sepn-separable-tower）。
- 代数扩张称为正规扩张，如果每个在其中有根的不可约多项式都在这扩张里完全分解（@def:sepn-normal）。有限扩张是正规扩张，当且仅当它是分裂域（@thm:sepn-normal-splitting）。$\mathbb{Q}(\sqrt[3]{2})$在$\mathbb{Q}$上不是正规扩张；而在$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$中，每一步都是正规扩张，整体却不是（@ex:sepn-not-transitive）。
- $L = K(\alpha_1, \dots, \alpha_n)$的正规闭包是$m_{\alpha_1}\cdots m_{\alpha_n}$的分裂域，也就是$K$的包含$L$的最小正规扩张（@def:sepn-normal-closure）。
- 有限扩张$L/K$到大域中的K-嵌入个数为$[L : K]_s \leq [L : K]$，等号成立当且仅当$L/K$可分离（@thm:sepn-embeddings）。于是$\lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s$，并且$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$当且仅当$L/K$是正规可分离扩张（@prop:sepn-aut-equality）。
- 每个有限可分扩张都是单扩张（@thm:sepn-primitive-element）。在无限域上，$\alpha + c\beta$对除了有限多个外的所有$c$都适用。$\sqrt 2 + \sqrt 3$生成$\mathbb{Q}(\sqrt 2, \sqrt 3)$，而最小多项式为$x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9$的$\sqrt[3]{2} + \omega$生成$\mathbb{Q}(\sqrt[3]{2}, \omega)$。
- $\mathbb{F}_p(s, t)/\mathbb{F}_p(s^p, t^p)$的次数为$p^2$，且没有本原元，因为每个元素的次数至多为$p$（@prop:sepn-no-primitive）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f'$ | 域上多项式$f$的形式导数 | @sec:sepn-derivative |
| $[L : K]_s$ | 有限扩张$L/K$的可分次数，即它到大域的K-嵌入个数 | @sec:sepn-embeddings |
