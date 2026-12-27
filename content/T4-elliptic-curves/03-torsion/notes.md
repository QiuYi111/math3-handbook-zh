---
title: 补充阅读
---

## 历史

特格夫·纳格尔于1935年证明：定义在$y^2 = x^3 + ax + b$上、满足整数$a$和$b$的有限阶有理点，其坐标为整数。他还证明了$y = 0$或$y^2$整除$4a^3 + 27b^2$[@nagell1935]。伊丽莎白·卢茨于1937年在$p$-进数上工作，证明了同一定理[@lutz1937]。她按分母大小建立的滤过是@thm:tors-filtration，而@exr:tors-lutz沿用了她的方法。

卡尔·路德维希·西格尔于1929年证明，亏格至少为1的曲线仅有有限多个整数点@siegel1929。他的证明并未给出这些点大小的上界。曲线$y^2 = x^3 + 17$的整数点是检验寻找所有整数点方法的经典例证。

丹尼尔·库伯特从塔特标准形式出发，为十五个群列出了曲线族@thm:tors-mazur[@kubert1976]。巴里·马祖尔于1977年证明，不会出现其他群@mazur1977。他的证明研究了模曲线的有理点$X_1(N)$，这些模曲线参数化具有阶为$N$的点的曲线。

## 后文安排

第四章证明了莫德尔定理：$E(\mathbb{Q})$是有限生成的，因此$E(\mathbb{Q}) \cong E(\mathbb{Q})_{\mathrm{tors}} \times \mathbb{Z}^r$；本章计算第一个因子。第四章中的高度精确说明了$nP$的分母为何如@fig:tors-filtration所示增长。

第六章证明了@sec:tors-reduction中所用的群满足哈塞界$|\#\tilde{E}(\mathbb{F}_p) - p - 1| \leq 2\sqrt{p}$。第八章表明，任何定义在$\mathbb{C}$上的曲线都来自一个晶格，这完成了@sec:tors-division的计数$\#E[n] = n^2$。第九章$E[n]$上建立韦尔配对，并研究其上的伽罗瓦作用。

## 其他书籍

@silvermantate2015第2章通过相同的滤过证明了纳格尔-吕茨定理，并给出了许多例子。@silverman2009第VII章讨论局部域上的约化以及滤过$E_0 \supseteq E_1$，@silverman2009第VIII.7节陈述了马祖尔定理以及纳格尔-吕茨定理的长形式……@silverman2009第IX章证明了西格尔定理。

在 Mathlib@mathlib2026中，除法多项式是`WeierstrassCurve.ψ`、`WeierstrassCurve.φ`和`WeierstrassCurve.ψ₂`，而@prop:tors-order-two的三次多项式是`WeierstrassCurve.twoTorsionPolynomial`。极小方程和良好约化分别是类`WeierstrassCurve.IsMinimal`和`WeierstrassCurve.HasGoodReduction`。纳格尔-吕茨定理和马祖尔定理尚未加入 Mathlib。

## 链接

A3 第8章定义了阿贝尔群的挠子群（@def:fab-torsion），并对有限阿贝尔群进行分类（@thm:fab-structure），这给出了@thm:tors-mazur中各群的名称。T1 第10章定义了$p$进赋值（@def:cheb-valuation），用于@sec:tors-proof。N5 第13章从格构造$\mathbb{C}$上的曲线（@prop:ell-torus-curve），由此得到$E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$。
