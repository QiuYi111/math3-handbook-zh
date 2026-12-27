---
title: 本章小结
---

- 一般多项式$\prod_i (x - t_i)$的系数$\pm e_i$在$E = K(e_1, \dots, e_n)$中。它的分裂域是$F = K(t_1, \dots, t_n)$，且由阿廷定理（@thm:quin-general-group）得$\operatorname{Gal}(F/E) = S_n$。$e_i$的行为如同独立字母，因此以字母为系数的多项式有相同的群（@def:quin-general-polynomial）。
- 对$n \ge 5$，群$S_n$不可解，所以次数为$n$的一般多项式不能根式求解：这就是阿贝尔–鲁菲尼定理（@thm:quin-abel-ruffini）。该定理并不针对某个系数为具体数值的多项式，许多五次多项式是根式可解的（@pit:quin-one-polynomial）。
- 五次多项式$x^5 - 4x + 2$在 2 处艾森斯坦，且有 3 个实根（@prop:quin-real-roots）。复共轭给出一个对换（@prop:quin-conjugation），且 5 整除群的阶。一个$p$轮换和一个对换生成$S_p$（@prop:quin-cycle-transposition）。所以该群是$S_5$（@thm:quin-example）。斯图姆序列能精确数出实根（@alg:quin-sturm）。
- 素数次$p$的不可约多项式若恰有两个非实根，其群为$S_p$（@thm:quin-prime-two-nonreal）。多项式$N g - 2$具有$g = (x^2 + 2)\,x \prod (x^2 - (2n)^2)$，在每个素数次数下各给出一个例子（@prop:quin-build-prime）。
- $S_5$的传递子群按共轭分类为$C_5$、$D_5$、$F_{20}$、$A_5$和$S_5$（@thm:quin-transitive-s5）。不可约五次多项式可根式求解，当且仅当它的群包含在$F_{20}$中（@prop:quin-f20-solvable）；此时每个根都是任意两个根的有理函数（@thm:quin-galois-prime）。五次多项式$x^5 - 2$、$x^5 - 5x + 12$以及$2\cos(2\pi/11)$的最小多项式，其群分别为$F_{20}$、$D_5$和$C_5$。
- 代换$y = g(x)$保持分裂域（@prop:quin-bring），并把每个五次多项式化为布里恩形式$x^5 + x + a$，其中用到平方根、立方根和四次方根（@def:quin-bring-form）。埃尔米特用模函数解出了这一形式，克莱因则用二十面体解释了解法；二十面体的旋转群是$A_5$。
