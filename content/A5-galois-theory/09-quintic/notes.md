---
title: 补充阅读
---

## 历史

拉格朗日于1771年说明了三次和四次方程公式成立的原因，并怀疑五次方程是否有这样的公式存在。鲁菲尼[@ruffini1799]于1799年给出了第一个不可能性证明，该证明分为两卷，超过500页，他后来又多次回到这个问题。他的论证计算的是五个根的函数在置换下取哪些值。接受这一证明的读者寥寥无几，而且它有一个漏洞：它假定公式中的每个根式都是根的有理函数（@exr:quin-ruffini1799）。柯西于1815年证明：一个五元函数如果取值的个数少于五个，那么它只取一个或两个值。这是鲁菲尼论证的一部分。

阿贝尔于1824年在一本小册子中证明了该定理，并在《克雷尔杂志》第一卷中给出了完整证明[@abel1826b]，填补了这个漏洞（@exr:quin-abel1826b）。他于1829年去世。伽罗瓦[@galois1846]为每个方程赋予一个群，证明了第8章的准则，并给出了关于素数次数的@thm:quin-galois-prime判别法。他的论文由刘维尔于1846年发表。斯图姆[@sturm1835]于1829年发现了他的序列，用它来分离数值方程的实根。

布林于1786年将五次方程化为$x^5 + x + a$的形式。他的工作被遗忘了，杰拉德于1834年再次发现了这一化简方法。埃尔米特[@hermite1858]、克罗内克和布里奥基于1858年用椭圆模函数解出了布林的形式。克莱因[@klein1884]用一个统一的图景呈现这些解法，中心是二十面体的旋转群。蒂尼奥尔[@tignol2016]从拉格朗日讲到伽罗瓦，叙述了原始的论证。

## 后续内容

第10章计算伽罗瓦群。判别式判断该群是否包含在$A_n$中，预解式求四次方程的群，模素数约化产生循环类型。借助这些工具，得到$x^5 - x - 1$和$x^5 - 5x + 12$的群分别为$S_5$和$D_5$。逆问题问哪些群在$\mathbb{Q}$上出现。由希尔伯特的不可约性定理，将一般多项式@sec:quin-general应用于此，所有对称群都会出现。

包 `quintic` 通过在 $\mathbb{Q}$ 上的 Sturm 序列精确计算实根，检验艾森斯坦准则，并搜索三元多项式 $x^5 + ax + b$（@exr:quin-compute-search）。它使用 A3 的 Schreier-Sims 算法从生成元计算群的阶。它使用包 `radicals` 的导群系列检验 $S_5$ 的五个传递子群的阶和可解性。

在 Mathlib [@mathlib2026] 中，`Equiv.Perm.not_isSolvable`说明：当$X$至少有五个元素时，$S_X$不可解；`solvableByRad`和`isSolvable_gal_of_irreducible`给出了伽罗瓦准则的一个方向。合起来，它们说明：群为$S_n$且$n \ge 5$的不可约多项式的任何根都不能由根式求解。引理`Equiv.Perm.closure_prime_cycle_swap`就是@prop:quin-cycle-transposition，而`Equiv.Perm.closure_cycle_adjacent_swap`是它对任意$n$的相邻情形。引理`Equiv.Perm.subgroup_eq_top_of_swap_mem`用$p$整除$\lvert H\rvert$代替传递性，并推出@exr:quin-transitive-transposition。引理`Polynomial.Gal.card_complex_roots_eq_card_real_add_card_not_gal_inv`计数复共轭移动的根，如@prop:quin-conjugation中那样。`Polynomial.Gal.galActionHom_bijective_of_prime_degree`就是@thm:quin-prime-two-nonreal：对于在$\mathbb{Q}$上不可约的素数次多项式$f$，若它恰有两个非实根，则其群在根上的作用就是整个$S_p$。带撇的形式假设非实根有一到三个，由奇偶性可知就是两个。一般多项式的群以及$S_5$的传递子群尚未收入 Mathlib。

## 其他书籍

@dummitfoote2004中的第14.6节和第14.7节计算了一般多项式的伽罗瓦群，并证明一般五次方程不能用根式求解。它们对$x^5 - 6x + 3$的处理，就像我们对$x^5 - 4x + 2$的处理一样。蒂尼奥尔（Tignol）[@tignol2016] 按拉格朗日、鲁菲尼、阿贝尔和伽罗瓦各自的原话，介绍了他们的工作。克莱因的讲座 [@klein1884] 仍是关于五次方程与二十面体的经典论述。
