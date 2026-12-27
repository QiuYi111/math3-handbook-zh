---
title: 补充阅读
---

## 历史

麦克莱恩寻找一种交换子群与商群的对偶性。1950年，他定义了阿贝尔双范畴，这是本章公理的早期形式[@maclane1950]。布克斯鲍姆于1955年定义了正合范畴，其公理与今天的阿贝尔范畴公理相近[@buchsbaum1955]。

格罗滕迪克在1957年的Tôhoku论文中给出了“阿贝尔范畴”这个名称[@grothendieck1957]。他列出了关于@exr:abc-grothendieck的无穷和的公理AB3到AB5。他证明了：一个满足AB5且有生成元的范畴有足够多的内射对象，因此空间上的阿贝尔群层有导出函子。

完整的嵌入定理出现于1964年，见于米切尔的一篇论文[@mitchell1964]和弗罗伊登塔尔的书[@freyd1964]。它把模论中用元素追迹的证明变成了对每个小阿贝尔范畴都成立的证明。

## 后续内容

第12章证明了空间上阿贝尔群层构成阿贝尔范畴，其中余核不是预层的余核。A6卷对模证明了五项引理和蛇引理，并建立张量积、投射模和内射模，正如@sec:abc-embedding末尾的链接部分所述。A10卷在这些基础上建立导出函子和上同调。

程序包`abelian`用@alg:abc-kernel求整数矩阵的核与余核，这里用的是A4中的史密斯标准形。它用@alg:abc-exact检验有限阿贝尔群序列的正合性，并用@alg:abc-snake构造蛇引理的连接映射。它的测试在随机图上检验五项引理，以及蛇引理的六项序列。

## Mathlib（玛斯利布）

在Mathlib [@mathlib2026] 中，零对象是`Limits.HasZeroObject`，零态射是`Limits.HasZeroMorphisms`，预加性范畴是`Preadditive`。@prop:abc-mono-kernel是`Preadditive.mono_iff_cancel_zero`。双积是`Limits.biprod`，其类为`HasBinaryBiproducts`和`HasFiniteBiproducts`；加性函子是`Functor.Additive`。核与余核分别是`Limits.kernel`和`Limits.cokernel`。

类`Abelian`扩展了`Preadditive`，加入有限积、核与余核，并要求每个单态射都是核、每个满态射都是余核。余像与像分别是`Abelian.coimage`和`Abelian.image`，而@thm:abc-coimage-image给出`Abelian.coimageIsoImage`。范畴`ModuleCat R`以及到阿贝尔范畴的函子范畴是阿贝尔范畴的实例。

左正合函子是满足`Limits.PreservesFiniteLimits`的函子，右正合函子是满足`Limits.PreservesFiniteColimits`的函子。正合序列是`ShortComplex.Exact`和`ShortComplex.ShortExact`。四项引理在`Abelian.mono_of_epi_of_mono_of_mono`和`Abelian.epi_of_epi_of_epi_of_mono`中，而@thm:abc-five是`Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`。蛇引理是`ShortComplex.SnakeInput`，其中的映射是`SnakeInput.δ`。@thm:abc-freyd-mitchell的嵌入是`CategoryTheory.Abelian.freyd_mitchell`，嵌入函子是`Abelian.FreydMitchell.functor`。

## 其他书籍

[@maclane1998, 第VIII章] 讨论加性范畴和阿贝尔范畴，并证明图示引理。@freyd1964从公理出发建立阿贝尔范畴，并证明嵌入定理。
