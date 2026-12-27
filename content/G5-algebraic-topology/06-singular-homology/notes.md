---
title: 补充阅读
---

## 历史

欧拉于1758年[@euler1758]为凸多面体提出$V - E + F = 2$。黎曼于1857年[@riemann1857]计算了使曲面单连通所需的割线数，这种连通性阶数是第一个同调不变量。贝蒂于1871年[@betti1871]将这一计数推广到任意维数的空间。他将每个维数上的连通性阶数定义为：合起来不围出任何边界的闭子流形的个数。

庞加莱在1895年的论文《Analysis situs》中创立了这一学科@poincare1895。他定义了带整数系数的闭子流形之间的同调，并把贝蒂数定义为它们的秩。海格德指出对偶性证明中的缺陷，庞加莱在1899年的第一补遗中作出回应@poincare1899b。他在那里将流形分割为胞腔，并用元素为$0$和$\pm 1$的关联矩阵计算贝蒂数，方法与@sec:shom-simplicial类似。在1900年的第二补遗@poincare1900中，他发现挠系数就是这些矩阵中大于$1$的不变因子，正如@thm:shom-snf-homology所示。射影平面和克莱因瓶是他的例子。

对庞加莱而言，这些数来自一种选定的胞腔剖分。它们是否与剖分方式无关，当时还没有定论。1915年，亚历山大证明了单纯复形的贝蒂数与挠系数仅由其空间决定[@alexander1915]。他的证明使用了单纯逼近和细分。诺特于1925年指出，这些数是群的不变量，即同调群@noether1925。她的观点通过她的学生以及霍普夫和亚历山德罗夫传播开来。几年之内，贝蒂数变成了群的秩，挠系数则成为其循环直和项的阶。

奇异同调把剖分从定义中去掉了。莱夫谢茨在20世纪30年代使用了奇异链，艾伦伯格于1944年给出了@def:shom-singular的定义，采用有序单形和交错边界[@eilenberg1944]。庞加莱早在1895年就看到，环路之间的同调来自基本群的阿贝尔化。胡雷维茨于1935年定义了所有次数上的@def:shom-hurewicz，这是他研究高阶同伦群工作的一部分。迪厄多内在其著作[@dieudonne1989]中讲述了这些思想从1900年到1960年的发展历史。

## 后续内容

这里的@thm:shom-simplicial-singular在此处陈述，其证明在第7.3节，用到切除定理和一对空间的长正合序列。第7章还计算了球面的同调，而本章只能求出次数$0$和$1$的情形。第8章建立胞腔同调，CW 复形的每个胞腔对应一个生成元。在那里，射影空间、透镜空间和闭曲面只需少数胞腔就能得到完整的同调，欧拉示性数也成为每个有限 CW 复形的不变量。第9章把链复形对偶为余链复形，边界矩阵做转置，于是@exr:shom-poincare1900的模$2$贝蒂数再次出现。

在 Mathlib 中，链复形是一个@mathlib2026，其上同调是`HomologicalComplex`。链同伦是一个`HomologicalComplex.homology`，其边界是`Homotopy`。`Homotopy.homologyMap_eq`的单纯集推广了 Δ 复形，而@prop:shom-chain-homotopy利用`SSet`的交替边界构建链复形。向量空间中的单纯复形是`AlgebraicTopology.alternatingFaceMapComplex`。奇异上同调是@eq:shom-boundary后接上同调，封装为`Geometry.SimplicialComplex`。它使用`AlgebraicTopology.singularChainComplexFunctor`，即`AlgebraicTopology.singularHomologyFunctor`的奇异单纯集，结合`TopCat.toSSet`与@sec:shom-singular方向上的`SSet.toTop`和`SimplexCategory.toTop`。@thm:shom-h0、@thm:shom-point和@thm:shom-homotopy-invariance的事实分别是`TopCat.singularHomology₀Iso`、`AlgebraicTopology.isZero_singularHomologyFunctor_of_totallyDisconnectedSpace`和`TopCat.Homotopy.congr_homologyMap_singularChainComplexFunctor`。@thm:shom-snf-homology的代数是`Submodule.smithNormalForm`和`Module.equiv_free_prod_directSum`。Hurewicz 定理尚未包含在 Mathlib 中。

## 其他书籍

哈切尔[@hatcher2002，第2.1节]像本章一样从 Δ 复形出发建立单纯同调与奇异同调，并用同样的棱柱证明同伦不变性。第2.A节证明了$H_1$的胡雷维茨定理。艾伦伯格与斯廷罗德[@eilenbergsteenrod1952]用公理刻画同调，书中还细致处理了单纯复形，以及从单纯同调到奇异同调的过渡。迪厄多内[@dieudonne1989]详细叙述了这段历史，并给出原始文献。
