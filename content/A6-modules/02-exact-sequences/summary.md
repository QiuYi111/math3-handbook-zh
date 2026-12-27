---
title: 本章小结
---

- 当每个像都等于下一个核时，模序列是正合的。映射$f$给出正合序列$0 \to \ker f \to M \to N \to \operatorname{coker} f \to 0$；短正合序列的映射是一个行都正合的交换图（@def:exsq-commutative-diagram）。
- 短五项引理（@prop:exsq-short-five）和五项引理（@thm:exsq-five）用追图法证明。外层的条件不能去掉（@pit:exsq-five-hypotheses）。
- 蛇引理（@thm:exsq-snake）通过分四步构造的连接同态$\delta$，把正合行映射的核与余核联系起来。对于在$0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$上乘以$n$，它给出$0 \to \mathbb{Z}/d \to \mathbb{Z}/n \xrightarrow{m} \mathbb{Z}/n \to \mathbb{Z}/d \to 0$，其中$d = \gcd(m, n)$。@alg:exsq-snake对有限阿贝尔群计算了这一结果。
- 分裂引理在任意环上成立。$0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$不分裂，而在除环上，每一个短正合序列都分裂（@prop:exsq-division-ring-splits）。
- 等价扩张用一个在两端都是恒等映射的映射来比较（@def:exsq-module-extension）。$\mathbb{Z}/p$被$\mathbb{Z}/p$的扩张共有$p$个类，其中$p - 1$个类的中间模为$\mathbb{Z}/p^2$（@prop:exsq-zp-extensions）。
- 索引$i(f) = |\operatorname{coker} f| / |\ker f|$是乘性的（@thm:exsq-index-product），由蛇引理得出。它对有限模之间的映射是$|N|/|M|$（@prop:exsq-index-endomorphism），且对具有$\det A \neq 0$的平方整数矩阵是$|\det A|$。
- 复形的同调是 $H_k = \ker d_k / \operatorname{im} d_{k+1}$（@def:exsq-chain-complex）。在 $\mathbb{Z}$ 上，它来自边界矩阵的史密斯标准形（@prop:exsq-homology-smith，@alg:exsq-homology）。复形的短正合序列给出同调的长正合序列（@thm:exsq-long-exact）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{coker} f$ | 模同态的余核，即目标模对其像的商模 | @sec:exsq-diagrams |
| $i(f)$ | 映射的指数 $f$，其余核的阶除以其核的阶 | @sec:exsq-index |
| $H_k(C)$ | 链复形$C$的第$k$同调 | @sec:exsq-homology |
