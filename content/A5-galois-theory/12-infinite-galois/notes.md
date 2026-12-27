---
title: 补充阅读
---

## 历史

施泰尼茨 [@steinitz1910] 于1910年构造了每个域的代数闭包，并描述了$\mathbb{F}_p$的代数扩张，按如今以他命名的数（@exr:igal-steinitz）对它们进行了刻画。对于无限扩张，基本定理不再如所述成立，因为具有相同不动域的子群太多了。克鲁尔 [@krull1928] 于1928年修正了这一问题。他给伽罗瓦群赋予了@def:igal-krull的拓扑结构，并证明闭子群对应于中间域。

$p$-进整数更早出现。亨泽尔在1897年前后引入它们，用来同时研究模$p$的所有幂的数。投射有限完备化$\widehat{\mathbb{Z}}$以及投射有限群的一般概念后来才出现，与20世纪50年代的伽罗瓦上同调一起发展。克罗内克 [@kronecker1853] 于1853年断言$\mathbb{Q}$的阿贝尔扩张都位于分圆域中，韦伯 [@weber1886] 于1886年发表了证明。用本章的语言说，$\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$。

## 后续内容

T2 代数数论通过弗罗贝尼乌斯元素、切博塔廖夫定理和类域论来研究数域的绝对伽罗瓦群，其中类域论描述了它的阿贝尔商群。T4 椭圆曲线让$G_{\mathbb{Q}}$作用在椭圆曲线的有限阶点上，得到到$\operatorname{GL}_2(\mathbb{Z}_\ell)$的同态。$p$-进整数在N3中再次出现，是$\mathbb{Q}_p$的闭单位球。

程序包`profinite`检查本章中的数值：函数族`Odd`、由`Match`求得的幂、计数`CountIrreducible`以及阶数`FrobOrder`和`Order`。在Mathlib@mathlib2026中，`krullTopology`是@def:igal-krull的拓扑，而`krullTopology_t2`说明它能分离点。`InfiniteGalois.IntermediateFieldEquivClosedSubgroup`对每个伽罗瓦扩张都给出@thm:igal-fundamental。它的两个部分是`InfiniteGalois.fixedField_fixingSubgroup`和`InfiniteGalois.fixingSubgroup_fixedField`。`InfiniteGalois.isOpen_iff_finite`是第3部分，`InfiniteGalois.normal_iff_isGalois`是第4部分。`InfiniteGalois.mulEquivToLimit`是@thm:igal-galois-limit，而`InfiniteGalois.profiniteGalGrp`使伽罗瓦群成为`ProfiniteGrp`。`Field.absoluteGaloisGroup`是$\operatorname{Aut}(\overline{K}/K)$，通过限制同构于$G_K$，而`PadicInt`是$\mathbb{Z}_p$。

## 其他书籍

@dummitfoote2004的第14.9节讨论了无限伽罗瓦群和克鲁尔拓扑，并以$\overline{\mathbb{F}}_p$和分圆塔为例。诺伊基希[@neukirch1999第IV章第1节]陈述了无限扩张的基本定理，并将其用于类域论。里贝斯与扎莱斯基[@ribeszalesskii2010]是投射有限群、其闭子群及其表示方面的参考书。
