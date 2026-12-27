---
title: 三角形与边
---

## 哪些密度组合会出现？

设$\varphi$是全体图的图类中一个图序列的极限。它给出两个数：边密度$\rho = \varphi(K_2)$和三角形密度$\tau = \varphi(K_3)$。单位正方形中$(\rho, \tau)$这些点里，哪些会出现？@fig:flga-triangle-density给出了答案。

::: figure fig:flga-triangle-density {fig=d7-flga-triangle-density width=0.85}
边密度$\rho$和三角形密度$\tau$的取值区域。上边界是$\tau = \rho^{3/2}$。下边界在$\rho = \frac12$之前是0，之后是拉兹博罗夫曲线，即图兰图的点之间由一段段弧连成的链。虚线抛物线是古德曼的界$\tau = \rho(2\rho - 1)$，它只在这些点处与下边界相切。
:::

*上边界。* 三角形多就需要边多。一个有$\binom x2$条边的图，其中$x \ge 3$，由@exr:sset-lovasz-steps可知它最多有$\binom x3$个三角形。如果一个$n$个顶点的图有$\rho \binom n2$条边，且$\rho > 0$固定，那么$x = (\sqrt\rho + o(1))\, n$。所以三角形密度不超过$\rho^{3/2} + o(1)$。$\sqrt\rho\, n$个顶点的团，其余顶点孤立，说明这个值是最好的。

*抛物线。* 由@thm:flga-cauchy-schwarz取$f = e$，得到$\rho^2 \le \varphi([\![ e^2 ]\!]) = \varphi(\frac13 D_2 + D_3)$。再结合边密度$\rho = \varphi(\frac13 D_1 + \frac23 D_2 + D_3)$，得到$\tau \ge \rho (2\rho - 1)$。具体步骤见@exr:flga-many-triangles。对于$n \ge 3$个顶点的有限图，@prop:tur-triangle-count给出三角形密度一个略小的上界$\rho (2\rho - 1) - \frac{2 \rho (1 - \rho)}{n - 2}$。当$\rho > \frac12$时，数$\rho (2\rho - 1)$为正。

抛物线何时是锐利的？在证明中，度数的方差必须为0，且$D_1$的密度为0。因此几乎没有三个顶点恰好张成一条边，就像在完全多部图中那样。对于$t$个等份，其中有$\rho = 1 - \frac1t$和$\tau = (1 - \frac1t)(1 - \frac2t)$，这是抛物线上的一个点。在$\rho$的两个这样的值之间，它并不锐利。

## 不等分部分

对于$\rho$在$1 - \frac1t$与$1 - \frac1{t+1}$之间，取一个完全多部图，它有$t$个大小相等的大部和一个较小的部。

::: proposition prop:flga-unequal-parts (一小部分)
设$t \ge 1$且$1 - \frac1t \le \rho \le 1 - \frac1{t+1}$。令
$$ w = \sqrt{t \bigl( t - \rho (t + 1) \bigr)} , \qquad c = \frac{t + w}{t(t+1)} . $$
对于$n \to \infty$，取完全$(t+1)$-部图，它有$n$个顶点，其中$t$个部各有$\lfloor cn \rfloor$个顶点，其余顶点都在另一个部中。它们的边密度趋于$\rho$，三角形密度趋于
$$ g(\rho) = \frac{(t - 1)(t - 2w)(t + w)^2}{t^2 (t + 1)^2} . $$ {#eq:flga-razborov-curve}
:::

::: proof
对于$\rho \le 1 - \frac{1}{t+1} = \frac{t}{t+1}$，根号下的数至少为0；对于$\rho \ge 1 - \frac1t$，它至多为1。所以$0 \le w \le 1$，且$\frac{1}{t+1} \le c \le \frac1t$。最后一个部的相对大小为$c' = 1 - tc \in [0, c]$。对于$t = 1$和$\rho = 0$，它是空集。

两个随机顶点若属于同一部分，则不相邻。因此在极限情况下，边的密度为$1 - tc^2 - (1 - tc)^2 = 2tc - t(t+1) c^2$。数$c$是$t(t+1) c^2 - 2tc + \rho = 0$的根，因为根是$\frac{t \pm \sqrt{t^2 - \rho t (t+1)}}{t(t+1)}$。所以密度为$\rho$。

三角形的顶点分属三个不同的部。它的密度是$3! \bigl( \binom t3 c^3 + \binom t2 c^2 c' \bigr)$，即
$$ t(t-1)c^2 \bigl( (t - 2) c + 3 (1 - tc) \bigr) = t (t - 1) c^2 \bigl( 3 - 2(t+1) c \bigr) . $$
这里$2(t+1)c = \frac{2(t + w)}{t}$，所以最后一个因式是$\frac{t - 2w}{t}$。代入$c^2 = \frac{(t+w)^2}{t^2(t+1)^2}$得@eq:flga-razborov-curve。
:::

::: theorem thm:flga-razborov (Razborov指出的结论（未给出证明）)
设$t \ge 1$且$1 - \frac1t \le \rho \le 1 - \frac{1}{t+1}$。每条满足$\varphi(K_2) = \rho$的图的极限$\varphi$都有$\varphi(K_3) \ge g(\rho)$，其中$g$取自@eq:flga-razborov-curve。
:::

所以@prop:flga-unequal-parts的构造对每个$\rho$[@razborov2008]都是最优的。对于$t = 1$，公式给出$g(\rho) = 0$，正符合预期。对于$\rho = 1 - \frac1t$，有$w = 1$，而$g$是抛物线上的值$\frac{(t-1)(t-2)}{t^2}$。在这些点之间，曲线位于抛物线上方。每段弧都是凹的。证明使用了旗代数和一个新工具——导数。它说明了：当我们从一个具有最小$\tau$的极限中删去一个顶点或一条边时，密度会怎样变化。

::: example ex:flga-sixty (边密度为60%)
设$\rho = 0.6$。则$t = 2$，且$w = \sqrt{2(2 - 1.8)} = \sqrt{0.4} \approx 0.632$。由此得$c \approx 0.439$，所以图由两个各约$43.9$%的部和一个$12.3$%的部组成。由@eq:flga-razborov-curve，得$g(0.6) = \frac{(2 - 2w)(2 + w)^2}{36} \approx 0.1415$。抛物线只给出$0.6 \cdot 0.2 = 0.12$。上边界是$0.6^{3/2} \approx 0.465$。
:::

## 更大的团

如果把$K_3$换成$K_r$，同样的问题有同样的极值图。L. Lovász和M. Simonovits猜想：对每个$r \ge 3$，在边密度为$\rho$的所有极限中，@prop:flga-unequal-parts的图的$K_r$密度最小。对于$r = 3$，这是@thm:flga-razborov。V. Nikiforov证明了$r = 4$的情形，并给出了$r = 3$的新证明[@nikiforov2011]。C. Reiher对所有$r$证明了该猜想[@reiher2016]。我们陈述这些定理，不给出证明。此前，B. Bollobás证明了：连接各Turán图对应点的分段线性函数是一个下界[@bollobas1976]。

::: check chk:flga-triangle-density
1. 哪些$t$和$w$满足$\rho = \frac34$？$g(\frac34)$是多少？
2. 找出一列图，满足$\rho = \frac12$，并使$\tau$尽量大。$\tau$是多少？
3. 在图中，下边界的所有弧都在抛物线上方。@thm:flga-razborov对抛物线与弧之间的一个点说明了什么？
:::
