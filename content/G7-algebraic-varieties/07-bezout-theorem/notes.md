---
title: 补充阅读
---

## 历史

18世纪上半叶，数$de$已经被使用，并由此引出了一个难题。两条三次曲线有九个公共点，但九个点应当确定唯一一条三次曲线。Gabriel Cramer 在1750年的书中描述了这一问题[@cramer1750]。Leonhard Euler 在同年印出的一篇论文中讨论了它[@euler1750]。Étienne Bézout 研究了多个方程组成的方程组中未知数的消去方法。在他1779年的书中，最后一个方程的次数一般是各方程次数之积[@bezout1779]。

Max Noether 于1873年发表了他关于形如$AF + BG$的多项式的定理[@noether1873]。两条三次曲线的第九点定理归功于 Michel Chasles [@eisenbudgreenharris1996]。Arthur Cayley 在1843年给出了对任意次数都成立的形式，但缺少所需的条件。Isaak Bacharach 在1881年的学位论文中改正了这个错误[@eisenbudgreenharris1996]。他1886年的论文标题中带有 Cayley 的名字[@bacharach1886]。帕斯卡于1640年发表了他关于六边形的定理，印在一张单页上[@pascal1640]。

## 后续内容

第8章用@cor:bzt-noether-smooth求出光滑平面曲线上具有给定极点的所有函数，从而得到曲线的亏格。第9章吹胀曲线上的点，于是@prop:bzt-singular-bound的数目就变成两个亏格之差。

T4 卷用@thm:bzt-cayley-bacharach给出光滑三次曲线的群律：两族三条直线的九个点表明加法满足结合律。G2 卷在射影几何中不用计数，再次证明了帕斯卡定理。

对于高维的变种，局部环的长度并不总是正确的数值。如果$X$和$Y$在$\mathbb{P}^n$中具有互补维度，则塞尔公式通过额外项修正了$\mathcal{O}_p/(I(X) + I(Y))$的长度。在@thm:bzt-hypersurface中，它们是$0$，因为该形式不是零除子。以概形的语言来说，$\mathcal{O}_p/(F, G)_p$是概形$F \cap G$在$p$处的环，且@exr:bzt-cayley-bacharach对这类维数为$0$的概形也有相应的版本。

在 Mathlib [@mathlib2026] 中，结式是`Polynomial.resultant`，`Polynomial.resultant_eq_zero_iff`给出了它等于$0$的条件。对于较大的指数，与$p/(1 - X)^d$的系数一致的多项式是`Polynomial.hilbertPoly p d`。在撰写本书时，我们尚未发现 Mathlib 中有平面曲线的贝祖定理。

## 其他书籍

Fulton 在第3章给出七条规则，并在第5章讲解贝祖定理和诺特定理[@fulton1969]。Harris 在第13讲讨论希尔伯特多项式，在第18讲讨论次数，并举了很多例子[@harris1992]。Eisenbud、Green 和 Harris 讲述了从帕普斯到现代代数中关于第九点的故事[@eisenbudgreenharris1996]。Brieskorn 和 Knörrer 在第6章证明贝祖定理，在第9章讨论普吕克公式[@brieskornknorrer1986]。
