---
title: 绝对连续性
---

具有密度$\nu = g \cdot \mu$的测度，对每个满足$\mu(A) = 0$（@prop:mct-density-measure）的集合$A$赋予值$0$。这一性质将在下一节转化为密度的判别准则。

::: definition def:radn-absolutely-continuous (绝对连续性)
设$\mu$是$\mathcal{A}$上的测度，$\nu$是$\mathcal{A}$上的测度或有符号测度。若对每个满足$\mu(A) = 0$的$A \in \mathcal{A}$，都有$\nu(A) = 0$，则称$\nu$关于$\mu$**绝对连续**。记作$\nu \ll \mu$。
:::

若$\mu(A) = 0$，则$A$的每个可测子集都是$\mu$-零集。所以对有符号测度，$\nu \ll \mu$表示$\mu$-零集都是$\nu$-零集。这当且仅当$|\nu| \ll \mu$，也当且仅当$\nu^+ \ll \mu$且$\nu^- \ll \mu$。

绝对连续性与相互奇异是相反的概念。若$\nu \ll \mu$且$\nu \perp \mu$，取$E$与$\mu(E) = 0$及$\nu(X \setminus E) = 0$。则$\nu(E) = 0$亦然，故$\nu = 0$。@fig:radn-singular表明在$[0, 1]$上存在三个测度，每个测度都与其余两个相互奇异。

::: figure fig:radn-singular {fig=n6-radn-singular width=0.95}
$[0, 1]$上三个测度的分布函数$x \mapsto \lambda([0, x])$。左图：勒贝格测度$m$，对应直线$y = x$。中图：点质量$\delta_{1/2}$，只有一次跳跃。右图：康托测度$\mu_c$，即康托函数$c$。每个图下方，粗线或圆点标出承载整个测度的集合：$m$对应$[0, 1]$，然后是$\{\frac12\}$，再是康托集$C$。集合$C$画到其构造的第 4 层，共 16 个区间。因为$m(C \cup \{\frac12\}) = 0$，集合$[0, 1] \setminus (C \cup \{\frac12\})$也承载$m$。
:::

::: example ex:radn-lebesgue-dirac-cantor (三个奇异测度)
1. $\delta_{1/2}$对$m$不绝对连续：$m(\{\frac12\}) = 0$但$\delta_{1/2}(\{\frac12\}) = 1$。其分布函数有跳跃。
2. @prop:omeas-cantor-measure中的康托测度$\mu_c$满足$\mu_c([0, 1] \setminus C) = 0$且$m(C) = 0$，所以$\mu_c \perp m$。其分布函数$c$连续，所以$\mu_c$没有点质量。分布函数连续不能推出绝对连续。
3. 点$\frac12$位于中间三分之一处，因此不在$C$中。故$\delta_{1/2} \perp \mu_c$也不在。
:::

这个名字源于一个$\varepsilon$-$\delta$条件，用于描述积分的绝对连续性（@thm:lint-absolute-continuity）。

::: theorem thm:radn-epsilon-delta (绝对连续的ε-δ形式)
设$\mu$为一个测度，设$\nu$为一个有符号测度，且满足$\nu \ll \mu$。对每一个$\varepsilon > 0$，存在一个$\delta > 0$，使得对任意$A \in \mathcal{A}$，只要$\mu(A) < \delta$成立，则$|\nu|(A) < \varepsilon$成立。
:::

@exr:radn-epsilon-delta-proof给出证明。若命题不成立，则存在集合$A_n$，满足$\mu(A_n) < 2^{-n}$且$|\nu|(A_n) \ge \varepsilon$。博雷尔–坎泰利第一引理表明$\limsup_n A_n$是$\mu$-零集，而从上连续表明其$|\nu|$-测度至少为$\varepsilon$。这一步需要$|\nu|$有限。对$(0, 1)$上的无穷测度$\nu(A) = \int_A \frac{dx}{x}$，它关于$m$绝对连续，但定理不成立：区间$(0, \delta)$的长度很小，$\nu$-测度却无穷。

::: check chk:radn-absolute
1. $m$在$\mathcal{B}(\mathbb{R})$上关于$\delta_0$绝对连续吗？$\mathcal{B}(\mathbb{R})$上的计数测度关于$m$绝对连续吗？
2. 设$\nu = f \cdot m$，且$f \ge 0$可积。证明$\nu \ll m$，并且$\nu \perp \mu_c$。
3. 给出一个承载$\mu_c$、勒贝格测度为$0$的集合，再给出一个承载$m$、$\mu_c$-测度为$0$的集合。
:::
