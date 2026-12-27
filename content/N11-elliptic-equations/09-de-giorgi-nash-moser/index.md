---
title: 德吉奥吉-纳什-莫泽定理
---

将两种金属的颗粒随意混合，压成一块板，并让相对的两边保持不同的温度。导热率在颗粒之间跳跃变化。它没有导数，也不连续。温度可以有多光滑？

前几章的所有估计都在度量系数的光滑性。对这块板来说，它们什么也没有说明。但图看上去并不混乱。

::: figure fig:edg-opening {fig=n11-edg-opening width=0.95}
(a) 由$16 \times 16$个颗粒组成的正方形。白色颗粒中导热率为$1$，阴影颗粒中为$9$。(b) 温度$u$的等值线，设左侧为$u = 0$，右侧为$u = 1$，其他两边没有热量流入。这些线有拐角，但没有一条断开，也不会聚集到一点。
:::

本章的定理说明，这总是成立的。方程$-\operatorname{div}(A \nabla u) = 0$的弱解是霍尔德连续的，连续性指数仅依赖于$n$以及椭圆性的两个常数。颗粒的排列模式无关紧要，也不需要$A$的连续性。

德吉奥吉于1957年证明了这一点。纳什独立地用另一种方法证明了它，莫泽则在1960年给出了第三种证明。该定理是回答希尔伯特1900年提出的问题时缺少的一步，也开启了多于两个变量的非线性方程理论。本章讲述德吉奥吉和莫泽的证明。我们只需要一个关于解的不等式，即卡乔波利不等式，但要在无穷多个高度上反复使用它。

## 目标

学完本章后，你可以：

- 求出解在奇点附近的指数，并说明为什么一般不能得到更好的指数；
- 用德吉奥吉迭代，用解的均方值来估计解；
- 证明解的振幅从每个球到下一个球都按一个固定因子减小；
- 证明并应用正解的哈纳克不等式；
- 判断一个解是否在边界上连续；
- 证明正则能量泛函的极小元是光滑的；
- 计算小尺度混合物的导热率。

## 预备知识

第一章和第二章：截断（@lem:esb-truncation）、零边界值（@prop:esb-zero-rules）、Sobolev不等式和Poincaré不等式（@thm:esm-sobolev，@thm:esm-poincare-wirtinger）。第三章：常数$a_0$和$a_1$（@def:ewk-elliptic），以及泛函$f - \operatorname{div} F$（@prop:ewk-dual）。第四章：卡乔波利不等式（@prop:edq-caccioppoli）和差商（@prop:edq-quotients）。第五章：弱下解（@sec:emx-weak-solutions）。第六章，仅针对@sec:edg-hilbert：@thm:esc-divergence和@thm:esc-higher。第七章，仅针对@sec:edg-harnack：@lem:ecz-exponential。对于序列的极限，我们使用弱紧性（@thm:wtop-reflexive-ball）、@thm:esm-rellich-kondrachov和@thm:asc-arzela-ascoli。

本章$n \ge 2$。在$1$维时，无右端项的解的通量$A u'$是常数，所以$u$是利普希茨连续的。矩阵$A$满足@eq:ewk-elliptic，其中常数为$a_0$和$a_1$。它是可测的，不必是对称的，其他性质一概不知。设$p > 0$，$E$是满足$0 < |E| < \infty$的集合，$v$是定义在$E$上的可测函数，
$$ m_p(v, E) = \Big( \frac{1}{|E|} \int_E |v|^p \, dx \Big)^{1/p} . $$ {#eq:edg-mean}
由赫尔德不等式，$m_p(v, E)$随$p$增大而增大。记号$\sup$和$\inf$分别表示本质上确界和本质下确界。
