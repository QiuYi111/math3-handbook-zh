---
title: 圆上的整数点
---

## 一个没有表面测度的定理

在环面$\mathbb{T}^2$上，函数的变换作用于$\mathbb{Z}^2$，且一个圆上仅包含$\mathbb{Z}^2$的有限个点。因此，对于每一个可积函数，其在圆上的限制是定义良好的。问题是这个常数是否依赖于所选的圆。其对偶形式是：对频率位于某一圆上的三角多项式，给出一个上界。

::: theorem thm:hrs-zygmund (Zygmund定理) {lean="none: new; Mathlib has no bound of the L4 norm of trigonometric polynomials"}
设$\Lambda \subset \mathbb{Z}^2$是位于一个圆$\mathbb{R}^2$上的有限集合，该圆的中心和半径任意。设$P(x) = \sum_{k \in \Lambda} c_k e^{2\pi i k \cdot x}$与$c_k \in \mathbb{C}$。则
$$ \lVert P \rVert_{L^4(\mathbb{T}^2)} \le 3^{1/4} \, \lVert P \rVert_{L^2(\mathbb{T}^2)} . $$ {#eq:hrs-zygmund}
:::

这个常数对所有圆都相同。证明是第11.6节的证明，只是将积分换成求和。我们取$P$的平方。然后我们计算将一个点表示为圆上两个点之和的方法数。

::: proof thm:hrs-zygmund
设$z$为圆心，$\Lambda$为其上的所有整数点，$c_k = 0$表示新点，$A = \sum_k |c_k|^2 = \lVert P \rVert_2^2$。函数$P^2$的系数为$b_m = \sum_{k + l = m} c_k c_l$。因此帕塞瓦尔定理给出
$$ \lVert P \rVert_4^4 = \lVert P^2 \rVert_2^2 = \sum_{m} |b_m|^2 , \qquad b_m = \sum_{k + l = m} c_k c_l \quad (k, l \in \Lambda) . $$ {#eq:hrs-energy}

*和 $m \ne 2z$.* 假设 $k + l = m$ 且 $k, l \in \Lambda$。则 $k$ 在圆上，也位于其在 $\xi \mapsto m - \xi$ 下的像上。这是一个半径相同、中心为 $m - z \ne z$ 的圆。两个不同的圆至多有两个公共点。若 $k$ 是其中一个公共点，则 $l = m - k$ 是另一个公共点或等于 $k$。因此 $b_m$ 等于 $0$，或等于 $2 c_k c_l$ 与 $k \ne l$，或等于 $c_k^2$。故
$$ \sum_{m \ne 2z} |b_m|^2 \le \sum_{\{k, l\}, \, k \ne l} 4 |c_k|^2 |c_l|^2 + \sum_k |c_k|^4 = 2 \sum_{k \ne l} |c_k|^2 |c_l|^2 + \sum_k |c_k|^4 \le 2A^2 . $$

*和 $m = 2z$.* 现在 $l = 2z - k$ 是 $k$ 的对径点。由柯西-施瓦茨不等式得 $|b_{2z}| \le \sum_k |c_k| |c_{2z - k}| \le A$。综合起来有 $\lVert P \rVert_4^4 \le 3A^2$。
:::

::: example ex:hrs-circle-five (圆 $|k| = 5$)
圆$|k| = 5$有$12$个整数点$(\pm 5, 0)$、$(0, \pm 5)$、$(\pm 3, \pm 4)$和$(\pm 4, \pm 3)$。设所有系数都为$1$，于是$\lVert P \rVert_2^2 = 12$。$144$个有序对$(k, l)$给出$73$个不同的和$m$。其中$60$个满足$b_m = 2$，对那$12$个和$2k$，有$b_m = 1$，且$b_0 = 12$。因此
$$ \lVert P \rVert_4^4 = 60 \cdot 4 + 12 \cdot 1 + 144 = 396 , \qquad \frac{\lVert P \rVert_4^4}{\lVert P \rVert_2^4} = \frac{396}{144} = 2.75 . $$
@fig:hrs-circle展示了这些点以及两种类型的和。
:::

::: figure fig:hrs-circle {fig=n13-hrs-circle width=0.95}
$12$个整数点位于$|k| = 5$上。左图：点$m = (7, 1)$是仅由一对点相加得到的。在这两个点处，圆与半径相同、中心为$m$的虚线圆相交。右图：六条经过中心的弦连接了和为$0$的点对。
:::

如果圆心为$0$的圆上全部$N$个整数点的系数都是$1$，则该比值的四次方为$3 - \frac3N$（@exr:hrs-equal）。存在$N$任意大的圆。例如，圆$|k|^2 = 5^j$有$4(j + 1)$个整数点。因此@eq:hrs-zygmund中的数$3$不能换成更小的数。

由对偶性可知，该定理是限制定理。对于$f \in L^{4/3}(\mathbb{T}^2)$及每一个$\rho > 0$
$$ \Big( \sum_{|k| = \rho} |\hat f(k)|^2 \Big)^{1/2} \le 3^{1/4} \, \lVert f \rVert_{4/3} . $$ {#eq:hrs-zygmund-dual}
为说明这一点，设$P$为系数在圆上为$\hat f(k)$的多项式。左边的平方为$\int f \overline P$，它至多为$\lVert f \rVert_{4/3} \lVert P \rVert_4$。在$\mathbb{R}^2$中，指数$\frac43$不允许取值。环面是紧的，所以无穷远处没有损失。在$\mathbb{Z}^2$中，圆没有可以收缩为一点的弧，而且缺少第11.3节中的测试函数。

## 尚未解决的问题

::: remark rem:hrs-conjectures (本章之后的三个陈述) {lean="none: open statements or statements without proof here"}
1. 单位球的*限制猜想*指出，若$p < \frac{2n}{n+1}$且$\frac{n+1}{p'} \le \frac{n-1}{q}$，则$\lVert \hat f \rVert_{L^q(\sigma)} \le C \lVert f \rVert_p$成立。这是第11.3节的两个条件。当$n = 2$时，这恰是@thm:hrs-plane。当$n \ge 3$时，截至2026年12月，尚无经同行评审的证明。由@eq:hrs-dual-bounds可知，$q = 1$的情形是说：对每个$s > \frac{2n}{n-1}$，存在常数$C$，使得
$$ \lVert Eg \rVert_{L^s(\mathbb{R}^n)} \le C \, \lVert g \rVert_{L^\infty(\sigma)} \qquad (g \in L^\infty(\sigma)) . $$ {#eq:hrs-restriction-conjecture}
当$n = 3$时，这是范围$s > 3$。第11.4节给出了$s \ge 4$，Guth证明了$s > 3.25$的情形@guth2016。Wang和Wu的一篇预印本证明了$s > \frac{22}{7}$的情形@wangwu2024。OpenAI于2026年9月24日的一篇预印本声称，猜想在$q = p < \frac32$的情形下对$n = 3$成立，这包含了这里的整个范围$s > 3$@openai2026ag。其主要定理没有陈述满足$q > p$的配对，本章也没有用到它。
2. 博chner-里兹猜想指出，若满足$a > \max(a(p), 0)$和$1 \le p \le \infty$，则$B_1^a$在$L^p(\mathbb{R}^n)$和$n \ge 2$上有界。对于$n = 2$，卡尔森和斯乔林已证明了该结论[@carlesonsjolin1972]。截至2026年12月，对于$n \ge 3$尚无已发表的证明。2026年9月24日，OpenAI发布的一篇预印本声称证明了$n = 3$[@openai2026ah]，但本章未使用该结果。
3. 解耦是博尔盖恩与德梅特尔的一个定理@bourgaindemeter2015。设$S$为单位球，将其$\delta$邻域分割成若干块$\tau$，每块直径约为$\delta^{1/2}$。设$\hat f$位于该邻域内，令$f_\tau$为$f$中变换落在$\tau$的部分。则对$2 \le s \le \frac{2(n+1)}{n-1}$及任意$\varepsilon > 0$
$$ \lVert f \rVert_s \le C_\varepsilon \, \delta^{-\varepsilon} \, \Big( \sum_\tau \lVert f_\tau \rVert_s^2 \Big)^{1/2} . $$ {#eq:hrs-decoupling}
:::

一份日期为2026年10月25日的OpenAI预印本声称，已证明了Bochner-Riesz猜想对每一个$n \ge 2$[@openai2026aj]成立。它还声称对每一个$n \ge 2$证明了限制猜想，仅排除了$\frac{n+1}{p'} = \frac{n-1}{q}$对应的配对情况。这其中包括@eq:hrs-restriction-conjecture。该预印本在撰写时尚未经过同行评审，本章未使用该内容。

$s$在@eq:hrs-decoupling中的上限是Stein和Tomas的指数。限制猜想和Bochner-Riesz猜想都会对那种在每个方向都含有线段的薄集产生影响。第12章对此作了说明。

::: check chk:hrs-torus
1. 对于哪个$m$，圆$|k| = 5$在@ex:hrs-circle-five中具有$b_m = 1$？为什么？
2. 设$\Lambda = \{0, 1, \dots, N-1\} \times \{0\}$，它位于一条直线上。$c_k = 1$与$N^2$相比，$\lVert P \rVert_4^4$有多大？
3. 证明中在哪里用到了$k$和$l$在同一个圆上这一点？
:::
