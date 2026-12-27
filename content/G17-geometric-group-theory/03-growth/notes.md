---
title: 补充阅读
---

## 历史

Švarc 于1955年、Milnor 于1968年研究了基本群的 growth，用于处理体积和曲率问题 [@svarc1955; @milnor1968]。同年，Milnor 和 Wolf 研究了可解群 [@milnor1968b; @wolf1968]。Bass 和 Guivarc'h 求出了幂零群的次数 [@bass1972; @guivarch1973]。Grigorchuk 于1983年回答了 Milnor 关于其间的增长的问题 [@grigorchuk1985; @grigorchuk2014, 第3节]。@lem:grow-kronecker可追溯到 Kronecker [@kronecker1857]。

格罗莫夫于1981年证明了他的定理 [@gromov1981b]。他的证明取空间$(G, \frac1n d)$的极限，就像第2.7节那样。多项式增长使这个极限成为有限维空间。然后，一个关于这种空间的等距群的定理，给出了我们用调和函数找到的矩阵作用。van den Dries 和 Wilkie 用超滤子简化了极限的构造 [@vandendrieswilkie1984]。2010年，Kleiner 用调和函数给出了证明 [@kleiner2010]，其中借用了 Colding 和 Minicozzi 关于流形上调和函数的思想。Shalom 和 Tao 使它成为有限的 [@shalomtao2010]。

## 后续内容

第4章研究双曲群。它们或者具有指数增长，或者是有现的或几乎是$\mathbb{Z}$的有限群。第7章用到@lem:grow-laplacian证明中的不等式：次指数增长的群是可顺从的。算子$A$描述了$G$上的随机游走，P4讨论随机游走。N43讨论近似群以及 Breuillard、Green 和 Tao 的定理。

## 其他书籍

Tao 在 [@tao2014] 中按本章的方法并用近似群证明了格罗莫夫定理。Druţu 和 Kapovich 用渐近锥证明了它 [@drutukapovich2018]。De la Harpe 在 [@delaharpe2000, 第VI至VIII章] 中论述了增长和 Grigorchuk 群，Mann 有一本只讲增长的书 [@mann2011]。

Mathlib 中有费克特引理，名为`Subadditive.tendsto_lim`；有几乎幂零群，名为`Group.IsVirtuallyNilpotent`[@mathlib2026]。我们没有在其中找到格罗莫夫定理的证明。
