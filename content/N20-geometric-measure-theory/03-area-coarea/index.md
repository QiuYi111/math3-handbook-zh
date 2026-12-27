---
title: 面积公式与余面积公式
---

曲面的面积有多大？长度是内接多边形长度的极限，但对面积来说这一做法不成立。@fig:arco-lantern展示了两个多面体，它们的顶点都在圆柱面上。当用很多小三角形带时，即使多面体很接近圆柱，其表面积也会大得多。

::: figure fig:arco-lantern {fig=n20-arco-lantern width=0.95}
半径为$1$、高为$1$的圆柱上的两个施瓦茨灯笼，每个圆周上有$10$个顶点。（a）用$10$条带时，表面积为$6.88$。（b）用$30$条带时，表面积为$10.98$。圆柱的表面积为$2\pi = 6.28$。
:::

出路在于用导数。在几乎每个点处，利普希茨映射都接近一个线性映射，而线性映射把所有面积乘以同一个因子，即它的雅可比行列式。对这个雅可比行列式积分，就得到像的面积，但要按像中每个点被映到的次数来计。这就是*面积公式*。

如果目标空间的维数小于定义域的维数，同一因子就有了另一种含义：它比较定义域中的体积与各水平集的面积。这就是*余面积公式*。它包含菲比尼定理、极坐标，以及管状体体积的变化率等于其表面积这一事实。

## 目标

学完本章后，你可以：

- 计算线性映射的雅可比行列式，可通过其格拉姆行列式或其各阶子式求得。
- 用面积公式求曲线、图和曲面的面积，包括一个点被映到不止一次的映射；
- 证明前面几卷中的曲面测度就是豪斯多夫测度；
- 用埃伦伯格不等式估计任意维数集合的切片；
- 沿水平集积分，使用共面积公式；
- 对于哪些$r$，管状体的体积以其水平集的面积为导数；
- 从其投影中求凸体的面积；
- 根据函数在网格上的取值估计一个水平集的面积。

## 先决条件

来自 N2：曲线的长度（@def:arc-length）和施瓦茨灯笼（@prop:schwarz-lantern）。来自 N6：线性映射与勒贝格测度（@thm:cvar-linear）、变量替换（@thm:cvar-change-of-variables）、极坐标（@thm:cvar-polar、@prop:cvar-sphere-area）以及像的豪斯多夫测度（@prop:haus-lipschitz、@prop:haus-scaling、@thm:haus-jump）。也来自 N6：托内利定理（@thm:fub-tonelli、@thm:fub-complete）、法图引理（@thm:mct-fatou）、控制收敛（@thm:mct-dominated）、积分的微分（@thm:ldiff-lebesgue-differentiation、@thm:ldiff-ftc）和凸集的最近点（@thm:lsp-projection）。来自 A2：柯西–比内公式（@cor:wedge-cauchy-binet）和平方根（@thm:spec-square-root）。来自 G4：体积形式（@eq:stk-volume-chart）、单位分解（@thm:pou-partition-exists）和管状邻域（@thm:vbd-tubular）。来自 N11：利普希茨区域（@ex:esb-domains、@eq:esb-surface）。

第一章：$\mathcal{H}^n$ 是勒贝格测度（@thm:hcov-lebesgue）和等直径不等式（@thm:hcov-isodiametric）。第二章：导数是博雷尔函数（@lem:lipf-borel），拉德马赫定理（@thm:lipf-rademacher），延拓（@thm:lipf-kirszbraun）以及将映射分割为几乎线性的部分（@lem:lipf-linearization）。第二章还涉及距离函数（@ex:lipf-distance），在水平集上的导数（@exr:lipf-level），以及作为练习题的惠特尼定理（@thm:lipf-whitney）。

若无特别说明，字母$f$表示利普希茨映射，$L$表示线性映射或利普希茨常数（视上下文而定）。范数取欧氏范数，$|M|$是矩阵的算子范数。对集合$A \subset \mathbb{R}^n$，记$|A|$为其勒贝格测度；若集合$A$不可测，则记其外测度。测度$\mathcal{H}^s$具有常数@def:hcov-hausdorff，因此在$\mathbb{R}^n$中$\mathcal{H}^n(A) = |A|$成立；$\mathcal{H}^0(A)$是集合$A$的点数。若集合对外测度$\mathcal{H}^s$可测，则称它为$\mathcal{H}^s$-可测。博雷尔集和测度为$0$的集合都具有这一性质。我们采用$0 \cdot \infty = 0$的约定。
