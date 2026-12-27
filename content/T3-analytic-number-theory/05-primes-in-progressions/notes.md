---
title: 补充阅读
---

## 历史

兰兰在其关于互反律的工作中使用了该定理，并试图证明它，但他的论证基于一个未经证明的观察。狄利克雷于1837年找到了证明 [@dirichlet1837]。对于合数模，他对$L(1, \chi) \ne 0$的证明使用了二次型类的数量。查尔斯-朱尔·德·拉·瓦莱·普桑于1896年证明了这些类具有相等的份额 [@vallee1896]。第五节中的第二个证明使用了埃·兰道1905年的定理 [@landau1905]。阿塞尔伯格于1950年给出了算术级数中素数定理的初等证明 [@selberg1950]。

切比雪夫于1853年注意到模4下的数列偏倚。J. E. 莱特伍德于1914年证明了两个同余类都无限次出现[@littlewood1914; @granvillemartin2006]。M. 鲁宾斯坦与P. 萨纳克于1994年解释了这种偏倚，基于两个假设[@rubinsteinsarnak1994]。Yu. V. 林尼克于1944年给出了某一类中最小素数的上界[@linnik1944]。

## 后续内容

第6章使用@thm:anpr-lower-bound将一个实零远离点1。第7章用$L(s, \chi)$的零点写出$\psi(x; q, a)$。第8章让$q$随$x$增长，此时实特征再次成为难点。卷A5陈述了切博塔列夫定理但不给出证明。

## 其他参考书

[@davenport2000] 第1、4、6和7章从狄利克雷本人对素数模的证明开始。[@montgomeryvaughan2007] 第4.3节通过$\frac{\Lambda(n)}{n}$上的和来证明该定理，正如我们所做的那样。[@serre1973] 第六章篇幅简短，使用了所有L函数的乘积以及兰道引理。[@granvillemartin2006] 讲述了这些竞赛的故事，并附有许多表格。

Mathlib [@mathlib2026] 中有这个定理，编号为`Nat.infinite_setOfPred_prime_and_eq_mod`；还给出$\frac1p$在某个剩余类上之和发散的结论，编号为`ArithmeticFunction.vonMangoldt.not_summable_residueClass_prime_div`。直线 (@thm:anpr-line) 上不为零的结论是`DirichletCharacter.LFunction_ne_zero_of_one_le_re`，渐近公式是`Nat.isEquivalent_card_prime_modEq`。我们在那里没有找到$L(1, \chi)$的下界。
