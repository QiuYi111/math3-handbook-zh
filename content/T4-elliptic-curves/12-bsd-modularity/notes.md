---
title: 补充阅读
---

## 历史

本奇和斯温纳顿-戴尔在剑桥的EDSAC 2计算机上做了2-下降 [@birch1963]。在他们的第二篇论文中，他们把曲线$y^2 = x^3 - Dx$的秩与@eq:bsdm-partial-product的乘积并列，并提出了猜想 [@birch1965]。泰特将其改写成@eq:bsdm-strong的形式，用群Ш替代了他们的修正因子。

谷山在1955年提出了模性问题，志村则将其精确化。韦伊把它与$L(E, s)$的扭曲的函数方程联系起来 [@weil1967]。科茨和威尔斯证明了该猜想的第一个情形：具有复乘且$L(E, 1) \ne 0$的曲线 [@coates1977]。

弗雷在1986年提出了他的曲线 [@frey1986]。塞雷在其关于模$p$的Galois表示的猜想中，把与低层模形式的联系精确化 [@serre1987]，里贝特证明了费马定理所需的情形 [@ribet1990]。格罗斯和扎吉尔证明了他们的Heegner点高度公式 [@gross1986]，科利瓦金用这些点给出了Selmer群的上界 [@kolyvagin1988]。威尔斯证明了半稳定曲线的模性，从而证明了费马大定理 [@wiles1995]，其中一步与泰勒共同完成 [@taylorwiles1995]。布雷伊、康拉德、戴蒙德和泰勒在2001年去掉了半稳定条件 [@breuil2001]。巴尔加瓦和香卡尔在2015年给出了平均秩的上界 [@bhargava2015]。

## 其他书籍

[@silverman2009，附录C] 陈述了猜想和模性定理，并附有参考文献；[@silverman2009，第VII章] 讨论了约化类型和玉河数。[@diamond2005] 构造了$\Gamma_0(N)$的模形式、Hecke算子和Eichler-Shimura构造，最后给出模性定理的几种形式。[@cremona1997] 给出了求导数、模符号和首项系数的算法，并附有小导数曲线的表格。[@washington2008] 和 [@husemoller2004] 各自给出了费马大定理证明的概要。

## 链接

N5 第12章给出了$\zeta$的欧拉乘积及其通过θ函数延拓的形式，这是第12.2节的范例。N5 第13章介绍了模群及其基本域，这是第12.4节的开端。T1 第9章陈述了费马大定理，并证明了其$n = 4$的情形。

在 Mathlib 中，@mathlib2026、`WeierstrassCurve.LSeries`和`WeierstrassCurve.LFunction`是@def:bsdm-l-function的 L-级数和 L-函数。@prop:bsdm-local-factor的局部因子是`WeierstrassCurve.localEulerFactor`。约化类型为`WeierstrassCurve.HasGoodReduction`、`WeierstrassCurve.HasMultiplicativeReduction`和`WeierstrassCurve.HasAdditiveReduction`。模形式和 cusps 形式是`ModularForm`和`CuspForm`。@thm:bsdm-flt的$n = 4$情形是`fermatLastTheoremFour`，依据命题`FermatLastTheoremFor`。导数、模性定理和猜想目前尚未纳入 Mathlib。

## 它去了哪里

T16、T7、T12 和 T10 继续了这一主题，如第12章第6节所述。T12 也遵循了模性定理的证明。
