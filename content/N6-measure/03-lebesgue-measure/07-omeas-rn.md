---
title: $\mathbb{R}^n$上的勒贝格测度
---

到目前为止的所有内容在$\mathbb{R}^n$中都成立，只需把区间换成盒子。盒子是有界区间的乘积$B = I_1 \times \dots \times I_n$，体积为$|B| = \ell(I_1) \cdots \ell(I_n)$。

## 外测度与盒子

$E \subseteq \mathbb{R}^n$的勒贝格外测度是
$$ m^*(E) = \inf \Big\{ \sum_k |B_k| : B_k \text{ open boxes}, \ E \subseteq \bigcup_k B_k \Big\}, $$ {#eq:omeas-outer-rn}
一个集合是勒贝格可测的，当且仅当它对这个$m^*$满足卡拉泰奥多里测度条件。@prop:omeas-outer-properties的证明逐字成立，因此$m^*$是外测度，而@thm:omeas-caratheodory给出了$\sigma$-代数$\mathcal{L}(\mathbb{R}^n)$及其上的测度$m$。需要强调维数时，我们写作$m_n$。

新的工作是证明与@thm:omeas-interval类似的结果。在平面中，用开矩形$(-0.1, 1.2) \times (-0.1, 1.1)$和$(0.9, 2.1) \times (-0.2, 1.2)$覆盖$Q = [0, 2] \times [0, 1]$。过所有边的直线把平面分成若干小格子。每个小格子不可能一部分在覆盖矩形内、一部分在覆盖矩形外，因此$Q$的每个小格子都完全落在某一个覆盖矩形内。$Q$的面积等于它所有小格子面积之和，而每个小格子至少在一个覆盖矩形的面积中被计算了一次。所以这些覆盖矩形的面积之和至少是$2$。

::: proposition prop:omeas-box
对每个盒子$B \subseteq \mathbb{R}^n$，无论它是开盒子、闭盒子还是既不开也不闭的盒子，都有$m^*(B) = |B|$。
:::

::: proof
设$Q$是闭盒。将$Q$略微放大，得到一个开盒，其体积接近$|Q|$，所以$m^*(Q) \le |Q|$。现在设开盒$B_k$覆盖$Q$。由海涅-博雷尔定理，其中有限个$B_1, \dots, B_N$就覆盖$Q$。在每个坐标方向$i$，列出$Q, B_1, \dots, B_N$中$i$条边的所有端点。这些点把$\mathbb{R}$分成若干区间，把这些区间的乘积组合起来，就把$\mathbb{R}^n$分成若干网格块。每个网格块都是相邻列出端点之间区间的乘积，所以对每个盒子$B_j$，相应的开网格块要么在$B_j$内，要么与它不相交。$Q$的每个网格块都有一个点落在某个$B_j$中，所以这个网格块包含在$B_j$的闭包内。体积在盒子的各网格块上是可加的：展开乘积$\prod_i \ell(I_i) = \prod_i \sum_r \ell(I_{i,r})$。因此
$$ |Q| = \sum_{\text{cells } P \subseteq Q} |P| \le \sum_{j=1}^{N} \ \sum_{\text{cells } P \subseteq \overline{B_j}} |P| = \sum_{j=1}^{N} |B_j|. $$
所以$m^*(Q) = |Q|$。任意盒子$B$都夹在两个闭盒子之间，而这两个闭盒子的体积都接近$|B|$，由此得到$m^*(B) = |B|$。
:::

@lem:omeas-half-line的证明也适用于半空间$\{x : x_i > a\}$，因为超平面$x_i = a$把每个盒子分成两个盒子，且这两个盒子的体积之和等于原盒子的体积。每个开集都是可数个以有理点为角点的开盒子的并，所以每个博雷尔集都是可测的，并且对每个盒子 \(B\) 都有$m(B) = |B|$。@thm:omeas-regularity的证明也同样成立。

## 数正方形

用边长为$2^{-k}$的正方形划分平面。完全位于$E$内的正方形给出$m(E)$的下界，与$E$相交的正方形给出上界。@fig:omeas-dyadic-disc对单位圆盘做了这样的处理。

::: figure fig:omeas-dyadic-disc {fig=n6-omeas-dyadic-disc width=0.95}
边长分别为$\frac12$、$\frac14$、$\frac18$的网格上的单位圆盘。深色方格完全在圆内；浅色方格与圆相交但不完全在圆内。深色方格的总面积和所有方格的总面积分别从下方和上方给出$\pi$的界。
:::

::: algorithm alg:omeas-dyadic (内外二进制方格计数)
1. 给定一个闭合集合$E$，位于一个边长为$h = 2^{-k}$的方盒$R$内，其顶点在网格上。
2. 设$a = 0$和$A = 0$
3. 对$R$中每个边长为$h$的闭方格$Q$
4. | 若 $Q \subseteq E$，则设 $a = a + 1$
5. | 若 $Q \cap E \ne \varnothing$，则设 $A = A + 1$
6. 返回 $a h^2$ 和 $A h^2$
:::

第3至5步是这些条目。答案通过方法`Contains`和`Meets`完成了第4和第5步。

```go file=examples/N6/outer/outer.go region=dyadic
for i := 0; i < nx; i++ {
    for j := 0; j < ny; j++ {
        q := Box{r.X0 + float64(i)*h, r.Y0 + float64(j)*h,
            r.X0 + float64(i+1)*h, r.Y0 + float64(j+1)*h}
        if s.Contains(q) {
            inner++
        }
        if s.Meets(q) {
            outer++
        }
    }
}
```

这些正方形只在边上重叠，而边上的测度为$0$，所以$a h^2 \le m(E) \le A h^2$。对单位圆盘，该程序给出以下界。

| $k$ | 内部面积 | 外部面积 | 间隙 |
|---|---|---|---|
| 1 | 1 | 4 | 3 |
| 5 | 3.007812 | 3.253906 | 0.246094 |
| 10 | 3.137589 | 3.145397 | 0.007809 |

当$k$增加一的时候，间隙减半：大约$8 \cdot 2^k$个面积为$4^{-k}$的正方形与圆相接。

## 若尔当内容

N2 给出了一个若尔当可测集$D$，它的边界内容为零（@def:jordan-measurable），体积为$v(D) = \int 1_D$。$1_D$在网格上的黎曼下和与上和，就是@alg:omeas-dyadic的内面积和外面积。

::: proposition prop:omeas-jordan
每个若尔当可测集$D \subseteq \mathbb{R}^n$都是勒贝格可测的，且$m(D) = v(D)$。
:::

::: proof
边界$\partial D$的容量为零，因此可以被总体积小于$\varepsilon$的有限个盒子覆盖，对每一个$\varepsilon > 0$而言。所以$m^*(\partial D) = 0$。$D$的内部是开集，故为Borel集。由于$D$是其内部与外测度为$0$的集合$D \cap \partial D$的并集，因此它是可测的。

对边长为$2^{-k}$的网格，内面积$a_k$和外面积$A_k$满足$a_k \le m(D) \le A_k$，如上所述。它们分别是该网格上$1_D$的下和与上和。由于$1_D$黎曼可积（N2，@thm:mult-integrable-content-zero），当$k \to \infty$时，两个和都趋近于$\int 1_D = v(D)$。因此$m(D) = v(D)$。
:::

反之不成立。设$S$是胖康托集，$E = S \times [0, 1]$。集合$S_k \times [0, 1]$的面积为$\frac12 + 2^{-k-1}$，且递减到$E$，因此$m(E) = \frac12$。但$E$中不含任何正方形，所以每个内部计数都是$0$，而外部计数趋于$\frac12$（@exr:omeas-dyadic-counts）。因此$E$不是若尔当可测的，尽管它有勒贝格测度。

## 平移与伸缩

::: proposition prop:omeas-dilation
设$E \subseteq \mathbb{R}^n$是勒贝格可测集，$x \in \mathbb{R}^n$，$r \ne 0$。那么$E + x$和$rE$都是勒贝格可测的，并且
$$ m(E + x) = m(E), \qquad m(rE) = |r|^n \, m(E). $$ {#eq:omeas-dilation}
:::

@fig:omeas-dilation展示了当$r = 2$时，由三个单位正方形组成的 L 形的因子$|r|^n$。

::: figure fig:omeas-dilation {fig=n6-omeas-dilation width=0.75}
左：由三个单位正方形组成的集合$E$。右：集合$2E$。$E$中的每个单位正方形都变成一个边长为$2$的正方形，后者由四个单位正方形组成（其中一个被画出轮廓），所以$m(2E) = 4 \cdot 3 = 12$。
:::

::: proof
映射$\phi(y) = ry + x$把盒子$B$映成各边长都乘以$|r|$的盒子，所以$|\phi(B)| = |r|^n |B|$。用开盒子覆盖$E$会映成用开盒子覆盖$\phi(E)$，反过来也一样，所以对每个集合$S$，都有$m^*(\phi(S)) = |r|^n m^*(S)$。于是@prop:omeas-translate-line的证明表明$\phi(E)$满足可测条件。
:::

第11章证明了线性映射$T$的一般法则$m(T(E)) = |\det T| \, m(E)$，其中@eq:omeas-dilation是$T = r I$的情形。

## 仅有一个不变测度

证明再次使用立方体计数。第$k$层的二进制立方体是盒子$\prod_i (j_i 2^{-k}, (j_i + 1) 2^{-k}]$，其中各$j_i$都是整数。它们互为平移，其中$2^{nk}$个正好组成$(0, 1]^n$。

::: theorem thm:omeas-translation-unique (勒贝格测度的唯一性)
设$\mu$是$\mathbb{R}^n$上博雷尔集的测度，对每个博雷尔集$E$和每个$x \in \mathbb{R}^n$，都有$\mu(E + x) = \mu(E)$，并且满足$c = \mu((0, 1]^n) < \infty$。那么$\mu = c \, m$在博雷尔集上成立。特别地，勒贝格测度是唯一在平移下不变的博雷尔测度，并使得$(0, 1]^n$的测度为$1$。
:::

::: proof
第$k$层的二进制立方体$P$的$2^{nk}$个平移组成$(0, 1]^n$，所以$2^{nk} \mu(P) = c$，且$\mu(P) = c \, 2^{-nk} = c \, m(P)$。每个有界集都包含在$(0, 1]^n$的有限个平移之内，所以$\mu$在有界集上是有限的。

设$B = \prod_i (a_i, b_i]$是有界半开盒子。设$D_k$是层级$k$中、位于$B$内的二进制立方体的并，$D_k'$是与$B$相交的那些二进制立方体的并。那么$D_k \subseteq B \subseteq D_k'$，而且两者都是有限个互不相交的立方体的并，在每个这样的并上，都有$\mu = c \, m$。所以
$$ c \, m(D_k) \le \mu(B) \le c \, m(D_k'). $$
当$2^{-k}$很小时，$D_k \supseteq \prod_i (a_i + 2^{-k}, b_i - 2^{-k}]$和$D_k' \subseteq \prod_i (a_i - 2^{-k}, b_i + 2^{-k}]$都会趋于$c \, m(B)$。因此$\mu(B) = c \, m(B)$。

设$\mathcal{A}_n$是盒子$\prod_i (a_i, b_i]$的有限个互不相交的并，其中$-\infty \le a_i < b_i \le \infty$。和在直线上的情形一样，它是一个生成博雷尔集的代数，且$m$在$\mathcal{A}_n$上是$\sigma$-有限预测度。无界盒子是有界盒子的递增并，所以由下连续性，$\mu = c \, m$在$\mathcal{A}_n$上成立。$\mu$和$c \, m$都是博雷尔集上的测度，都延拓了$\mathcal{A}_n$上的$\sigma$-有限预测度$c \, m$，因此由@thm:omeas-extension可知它们相等。
:::

条件$c < \infty$很重要。给每个非空博雷尔集赋予测度$\infty$的测度是平移不变的，计数测度也是平移不变的；它们都不是$m$的倍数。

::: check chk:omeas-rn
1. 通过@prop:omeas-jordan求顶点为$(0, 0)$、$(1, 0)$、$(0, 1)$的三角形的$m_2$，并说明斜边的测度为何为$0$。
2. 在@fig:omeas-dyadic-disc中取$k = 1$时，为什么$16$个正方形都与圆盘相交？
3. 设$E \subseteq \mathbb{R}^3$可测，且$m(E) = 5$成立。求$m(-2E + (1, 1, 1))$。
:::
