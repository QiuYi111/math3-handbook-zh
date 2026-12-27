---
title: 不变测度
---

每个非空紧度量空间上的连续映射都有不变概率测度（@prop:uqe-set）。现在$\Gamma$以同胚方式作用：每个$g \in \Gamma$都对应$X$上的一个同胚$T_g$，满足$T_1 = \mathrm{id}$和$T_gT_h = T_{gh}$。是否存在一个概率测度，使得所有$T_g$都保持它？两个映射不一定有共同的这种测度。

::: example ex:flr-no-common (两个没有共同不变测度的映射)
把$[0, 1]$的两端$0$和$1$粘起来，得到圆$\mathbb{T}$。设$R$是旋转$x \mapsto x + \alpha$，其中$\alpha$是无理数，并设$h(x) = x^2$。这是圆上的同胚，不动点为$0$，并把其他每个点都映到$0$。由@ex:uqe-square可知，$x^2$在$[0, 1]$上的不变概率测度是$\delta_0$与$\delta_1$的混合。在圆上，二者相同。因此$\delta_0$是$h$的唯一不变概率测度。但$R$把$\delta_0$映到$\delta_\alpha \ne \delta_0$。
:::

对于可交换的映射，这不会发生。

::: theorem thm:flr-invariant-measure (可驯群与不变测度)
可数群$\Gamma$是可驯的，当且仅当$\Gamma$在任意非空紧度量空间上以同胚方式进行的每个作用都有一个不变Borel概率测度。
:::

::: proof
*设$\Gamma$可驯。* 设$(F_n)$是Følner序列，并固定一点$x \in X$。泛函$f \mapsto A_{F_n}f(x)$在$C(X)$上是正的，在$f = 1$处的值为$1$。空间$C(X)$是可分的。因此由@prop:wtop-sequential可知，存在一个子列，使对每个$f \in C(X)$，$A_{F_n}f(x)$沿该子列收敛到极限$J(f)$。由Riesz定理（@thm:rmk-riesz）可知，存在Borel概率测度$\mu$，满足$J(f) = \int f \, d\mu$。由@eq:flr-average
$$ \lvert A_{F_n}(f \circ T_h)(x) - A_{F_n}f(x) \rvert \le \max \lvert f \rvert \cdot \frac{\lvert hF_n \triangle F_n \rvert}{\lvert F_n \rvert} \to 0 . $$ {#eq:flr-almost-invariant}
因此对所有$f \in C(X)$和$h \in \Gamma$，有$\int f \circ T_h \, d\mu = \int f \, d\mu$。由@prop:mps-integral可知，每个$T_h$保持$\mu$。

*假设$\Gamma$不可驯。* 那么Reiter条件不成立。设$K$、$\varphi_s$、$\delta$如@lem:flr-separation所述，并设$M$是所有$\lvert \varphi_s \rvert$的一个上界。$Z = \big( [-M, M]^{\Gamma} \big)^K$中的点$x$是一族函数$x_s : \Gamma \to [-M, M]$。乘积$Z$有可数多个因子，因此在逐坐标收敛的意义下是紧度量空间。映射$(T_hx)_s(k) = x_s(kh)$是连续的，并且像@eq:flr-shift中的平移那样满足$T_gT_h = T_{gh}$。设$y = (\varphi_s)_{s \in K}$，并设$Y$是其轨道$\{T_hy : h \in \Gamma\}$的闭包。那么$\Gamma$作用在紧集$Y$上。

函数$\Phi(x) = \sum_{s \in K} \big( x_s(s) - x_s(1) \big)$在$Z$上连续。在轨道上它为$\Phi(T_hy) = \sum_s (\varphi_s(sh) - \varphi_s(h)) \ge \delta$。因此$\Phi \ge \delta$在$Y$上成立。假设$\mu$是$Y$上的不变概率测度，并令$e_s(x) = x_s(1)$。则$x_s(s) = e_s(T_sx)$，所以$\int \Phi \, d\mu = \sum_s \big( \int e_s \circ T_s \, d\mu - \int e_s \, d\mu \big) = 0$。这与$\Phi \ge \delta$矛盾。
:::

由@cor:flr-abelian可知，非空紧度量空间上可交换的同胚$T_1, \dots, T_d$有一个共同的不变概率测度。而@ex:flr-no-common给出了自由群不可驯的另一个证明：在每个约化词中，把$R$换成$a$，把$h$换成$b$。

证明的第一部分还表明：从任意起点出发，关于Følner序列的平均值的每个极限都是不变测度。如果这样的测度只有一个，那么所有平均值都收敛到同一个数（@exr:flr-uniform）。

::: check chk:flr-invariant
1. 由$x \mapsto -x$和$x \mapsto x + 1$生成的群作用在$\mathbb{R}$上。它是可驯的吗？它在$\mathbb{R}$上是否有不变概率测度？
2. 对$h$取@ex:flr-no-common中的幂，结合$F_n = [0, n)$和任意点$x$，使用证明的第一部分。我们会得到什么测度？
:::
