---
title: 连续函数上的伊斯顿定理
---

在第六章，我们把$2^{\aleph_0}$变大了。在第七章，我们保持$2^{\aleph_0} = \aleph_1$不变，把$2^{\aleph_1}$变大。但一个模型有无穷多个基数，而我们要控制它们全部。$2^{\aleph_0} = \aleph_3$、$2^{\aleph_1} = \aleph_5$和$2^{\aleph_2} = \aleph_{\omega + 1}$能同时成立吗？$2^\kappa$的取值有哪些方案是可能的？

ZFC 证明了两条规律。数值不会减少，且$2^\kappa$的紧致性大于$\kappa$。威廉·埃斯通在其论文中证明，对于正则基数$\kappa$，这两条规律是唯一的。每一条同时尊重这两条规律的方案，在某个模型中都为真。对于奇异基数，答案则不同，且 ZFC 在那里证明了更多的内容。

@fig:east-opening展示了三个模型中的最初几个值。

::: figure fig:east-opening {fig=f9-east-opening width=0.92}
在三个模型中$n \le 5$的$2^{\aleph_n}$值。圆点和实线：GCH。方块和虚线：$2^{\aleph_0} = \aleph_3$且$2^{\aleph_1} = \aleph_5$。三角形和点线：对每个$n \le 5$有$2^{\aleph_n} = \aleph_{\omega + 1}$。$\aleph_{\omega + 1}$所在的行位于一段断口上方。
:::

第8.1节陈述两条定律。第8.2节改变一个正则基数的值。第8.3节分两步改变两个值，顺序错了会破坏基数。第8.4节证明使顺序不会造成问题的引理。第8.5和8.6节为整个方案构造一个偏序集，并证明伊斯顿定理。第8.7节概述如何处理真类多个基数。第8.8节讨论奇异基数和西尔弗定理。第8.9节中程序计算本章模型中的$\aleph_\alpha^{\aleph_\beta}$。

## 目标

学完本章后，你可以：

- 检验连续函数的方案是否符合两条定律；
- 在GCH模型上用$\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$作力迫后，求$2^\mu$的所有值；
- 说明按错误顺序作力迫时，哪些基数会丢失；
- 证明伊斯顿引理，并用它在乘积的一小部分中找出新子集；
- 为给定方案构造伊斯顿积，并把它在一个正则基数处分割；
- 计算这些模型中奇异$\kappa$的$2^\kappa$；
- 用几乎不交函数和Fodor引理证明西尔弗定理。

## 预备知识

你需要第4至第7章。第5章中用到力迫定理（@thm:fnam-truth、@thm:fnam-definability）、好名字（@def:fnam-nice-name）和一致性定理（@thm:fnam-consistency）。第7章中用到$\theta$-链条件（@def:pcar-cc）、闭偏序集（@def:pcar-closed）、关于一个基数的新子集的定理（@thm:pcar-add-subsets）和乘积定理（@thm:pcar-product）。F3中用到共尾性（@def:cof-cofinality）、柯尼希定理的推论（@cor:cof-cof-power）、GCH下的幂（@prop:cof-gch-powers）、平稳集（@def:club-stationary）和Fodor引理（@thm:club-fodor）。
