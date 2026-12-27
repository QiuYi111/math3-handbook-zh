---
title: 本章小结
---

- 一个域是代数闭域，当且仅当其中每一个非常数多项式都有根（@def:aclo-closed）。于是，每一个多项式都分解为一次因式，不可约多项式的次数为1，且该域没有真代数扩张（@thm:aclo-closed-equiv）。$\mathbb{C}$是代数闭域，而$\mathbb{R}$、$\mathbb{Q}$和$\mathbb{F}_p$不是。
- 代数闭域$L$中，关于子域$K$代数的元素构成一个代数闭域（@prop:aclo-qbar-closed）。对$L = \mathbb{C}$和$K = \mathbb{Q}$来说，这个域是$\overline{\mathbb{Q}}$，即代数数域。
- $K$的代数闭包是一个代数扩张，且是代数闭的（@def:aclo-closure）。阿廷构造通过极大理想同时添加每一个多项式的根，并重复（@thm:aclo-existence）。将$K$嵌入到一个代数闭域中的嵌入可以扩展到任何代数扩张。因此，代数闭包在$K$-同构意义下是唯一的，但同构并不唯一（@thm:aclo-uniqueness）。
- $\overline{\mathbb{F}}_p$是诸域$\mathbb{F}_{p^{n!}}$的并，它对每个阶$p^n$都包含一个子域（@prop:aclo-fpbar）。
- 代数数是可数的，因此大多数实数是超越数（@prop:aclo-countable）。实代数数可以分阶段列出（@alg:aclo-enumerate），对角论证法则构造出一个不在列表中的数。
- 刘维尔定理：一个次数为$d \geq 1$的实代数数$\alpha$满足$|\alpha - p/q| \geq c/q^d$，其中$c > 0$是常数（@thm:aclo-liouville）。刘维尔数违反每一个这样的界，因此是超越数（@cor:aclo-liouville-transcendental）。刘维尔常数$\sum 10^{-k!}$就是一个例子（@ex:aclo-liouville-constant）。
- 埃尔米特和林德曼证明了$e$和$\pi$是超越数，且对代数数$\alpha \neq 0$≠0，$e^\alpha$也是超越数（@prop:aclo-hermite-lindemann，不加证明）。
- 若没有非零多项式在它们处为零，则这些元素代数无关（@def:aclo-independent）。添加一个关于$K(S)$超越的元素，保持一个集合的代数无关性（@lem:aclo-adjoin），且交换引理成立（@prop:aclo-exchange）。
- 超越基是$B$中的一个代数无关集合，满足$L$在$K(B)$上代数（@def:aclo-basis）。超越基存在，且大小都相同，这个大小叫超越次数（@thm:aclo-degree-invariant）。$\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$的次数为2，而$\mathbb{Q}(e, \pi)$的次数为1或2（@ex:aclo-trdeg）。在特征0下，$K(f_1, \dots, f_m)$的次数等于雅可比矩阵的秩（@rem:aclo-jacobian）。
- 特征相同且超越次数相同的代数闭域同构（@prop:aclo-closed-isomorphic）。因此$\mathbb{C}$有满足$\sigma(\pi) = e$的自同构。
- 当$L = K(B)$且$B$代数无关时，$L/K$是纯超越的（@def:aclo-pure）。对最简分数形式的$u = f/g \notin K$，有$[K(t) : K(u)] = \max(\deg f, \deg g)$（@lem:aclo-rational-degree）。吕罗特定理：每个满足$K \subsetneq M \subseteq K(t)$的域$M$都是$K(u)$，其中$u$只有一个（@thm:aclo-luroth）。圆$x^2 + y^2 = 1$的函数域是$K(t)$（@prop:aclo-circle）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{K}$ | 域$K$的代数闭包 | @sec:aclo-closure |
| $\operatorname{trdeg}_K L$ | $L$关于$K$的超越次数，即超越基的大小 | @sec:aclo-bases |
