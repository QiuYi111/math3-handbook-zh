---
title: 本章小结
---

- 模满足升链条件，是指每个子模链$N_1 \subseteq N_2 \subseteq \cdots$都终止。这当且仅当每个子模都是有限生成的，也当且仅当每个非空的子模集合都有极大元（@thm:noeth-equivalent）。诺特环是指其理想具有这一性质的环。域和主理想整环都是诺特环（@prop:noeth-pid），而$\mathbb{Z}[x_1, x_2, \dots]$不是（@ex:noeth-infinitely-many）。
- 具有子模$N$的模$M$是诺特模，当且仅当$N$和$M/N$都是诺特模（@prop:noeth-module-extension）。因此，诺特环上的有限生成模是诺特模（@prop:noeth-fg-module），诺特环的商环是诺特环（@prop:noeth-quotient）。诺特环的子环不一定是诺特环。
- 希尔伯特基定理：若$R$是诺特环，则$R[x]$也是（@thm:noeth-hilbert-basis）。证明用到首项系数生成的理想$L_d(I)$构成的升链。因此$F[x_1, \dots, x_n]$、$\mathbb{Z}[x_1, \dots, x_n]$以及它们上任何有限生成的代数都是诺特环（@cor:noeth-polynomials）。
- 一个单项式理想包含一个多项式，当且仅当它包含该多项式的每一项（@lem:noeth-monomial-membership）。迪克森引理：每个单项式理想都由有限多个单项式生成；$\mathbb{N}^n$中的任意无穷序列中，必有两项$\alpha(i) \leq \alpha(j)$满足$i < j$（@thm:noeth-dickson）。最简生成元是阶梯的角点。阶梯下方的标准单项式构成商环的一组基（@prop:noeth-standard-basis）。
- 在字典序下，迪克森引理给出了域上基定理的第二个证明（@prop:noeth-leading-terms）。这是格罗布纳基的开端。
- 仿射簇$V(S)$是多项式集合$S$的公共零点的集合。每个簇都是有限多个多项式的零点集，每个下降的簇链都会终止（@prop:noeth-varieties-stop），且每个簇都是有限多个不可约簇的并（@prop:noeth-components）。
- 在诺特整环中，每个非零非单位元都是不可约元的乘积（@prop:noeth-factorization-exists）。唯一性可能不成立，例如在$\mathbb{Z}[\sqrt{-5}]$中。在诺特环中，每个真理想都包含在一个极大理想中，无需使用佐恩引理（@prop:noeth-maximal-ideal）。
- 若$R/Q$中的每个零因子都是幂零元，则理想$Q \neq R$称为准素理想。它的根是素理想（@prop:noeth-primary-radical）。在$\mathbb{Z}$中，准素理想是$(0)$和$(p^k)$（@prop:noeth-primary-z）。在诺特环中，每个真理想都是有限多个准素理想的交（@thm:noeth-lasker-noether），但这种分解不一定唯一：$(x^2, xy) = (x) \cap (x^2, y) = (x) \cap (x, y)^2$。
- 阿廷环是其理想的一个下降链必然终止的环。有限环和$F[x]/(f)$都是阿廷环（@prop:noeth-artinian-examples），$\mathbb{Z}$不是，且阿廷整环是域（@prop:noeth-artinian-domain）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L_d(I)$ | $R[x]$中理想$I$里次数为$d$的多项式，其首项系数构成的理想，再有$0$ | @sec:noeth-hilbert |
| $V(S)$ | 多项式集合$S$的零点集，一个仿射变种 | @sec:noeth-varieties |
| $I(X)$ | vanishing于$X$每一个点的多项式理想 | @sec:noeth-varieties |
