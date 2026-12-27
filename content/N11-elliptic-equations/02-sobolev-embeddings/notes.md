---
title: 补充阅读
---

## 历史

涉及平均值为$0$的函数及其梯度的不等式，可以追溯到Poincaré在19世纪90年代关于特征值的工作。周期函数的不等式以Wirtinger命名。Payne和Weinberger求出了凸集的常数$\frac d\pi$[@payneweinberger1960]。他们的证明在$n \ge 3$时存在漏洞，Bebendorf于2003年补全了该漏洞[@bebendorf2003]。

Rellich于1930年证明，在具有良好边界的有界区域上，$H^1$中的有界序列有子列在$L^2$中收敛[@rellich1930]。Sobolev于1938年找到了指数$p^*$[@sobolev1938]。他把$u$写为其梯度的势，该方法适用于$p > 1$。Kondrachov于1945年把所有低于$p^*$的指数上的紧性都推广了[@kondrachov1945]。1938年，Morrey证明了平面内非线性椭圆方程的解是Hölder连续的[@morrey1938]。

通过沿线积分给出的证明出现在二十年后。Gagliardo和Nirenberg各自独立发现了它，其中包含$p = 1$[@gagliardo1958; @nirenberg1959]。其背后的几何引理出自Loomis和Whitney的一篇两页论文[@loomiswhitney1949]。

Trudinger于1967年用指数函数的级数证明了$p = n$的不等式[@trudinger1967]。Yudovich曾在1961年发表过这类不等式[@yudovich1961]。Moser找到了指数中的最佳常数[@moser1971]。关于$1 < p < n$的最佳常数由Aubin和Talenti给出[@aubin1976; @talenti1976]。

## 后续去向

第三章用Poincaré不等式求解$H_0^1(U)$中的方程，并用Sobolev指数确定允许的右端项。第四章在$L^2$中估计许多导数，@thm:esm-embedding则把它们变成连续的。Hölder空间是第六章的框架。第八章中，紧性给出特征值，而$p^*$处紧性失效，则导致无解的方程。第九章一次又一次地在小球上使用@thm:esm-sobolev。N20证明了有限周长集合的等周不等式。

## 其他书籍

[@evans2010，第5.6至5.8节]讨论了边界为$C^1$类的区域上的不等式、紧性定理和几乎处处可微性。[@gilbargtrudinger2001，第7.7至7.12节]讲解了势，这与我们对$p \ge n$的处理相同，并且也证明了Trudinger不等式。[@brezis2011，第9.3节]简短清晰，并附有许多关于极限情形的注记。

Mathlib包含证明所需形式的@lem:esm-loomis-whitney的不等式，以及在有限维实赋范空间上对紧支撑的$C^1$类函数的@thm:esm-sobolev[@mathlib2026]。主要命题是用于$p = 1$的`eLpNorm_le_eLpNorm_fderiv_one`和用于$p < n$的`eLpNorm_le_eLpNorm_fderiv_of_eq`，两者都在命名空间`MeasureTheory`中。对于有界支撑，`eLpNorm_le_eLpNorm_fderiv_of_le`给出的指数更小。我们使用的Mathlib版本不包含定义域上的Sobolev空间，因此也没有Rellich-Kondrachov定理。
