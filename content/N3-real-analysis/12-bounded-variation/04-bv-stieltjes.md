---
title: 黎曼-斯蒂尔切斯积分
---

黎曼和用每段的长度$x_i - x_{i-1}$给该段上的取值$f(t_i)$加权。Thomas Stieltjes（托马斯·斯蒂尔切斯）则用直线上质量分布在该段中的质量$\alpha(x_i) - \alpha(x_{i-1})$来加权，其中$\alpha(x)$是$x$左侧的质量。同样的想法也适用于和、普通积分以及两者的混合。

## 和与积分

::: definition def:bv-rs-sum (黎曼-斯蒂尔切斯和)
设$f, \alpha \colon [a, b] \to \mathbb{R}$，并设$P = \{x_0, \dots, x_m\}$是$[a, b]$的一个划分，带标签$t_i \in [x_{i-1}, x_i]$，如@def:riemann-sum所示。$f$关于$\alpha$的**黎曼-斯蒂尔切斯和**是
$$ S(f, \alpha, P, t) = \sum_{i = 1}^{m} f(t_i) \, \big( \alpha(x_i) - \alpha(x_{i-1}) \big) . $$
函数$\alpha$是**积分器**。我们写作$\Delta \alpha_i = \alpha(x_i) - \alpha(x_{i-1})$。
:::

::: lean def:bv-rs-sum
:::

::: definition def:bv-rs-integral (黎曼-斯蒂尔切斯积分)
函数$f$在$[a, b]$上关于$\alpha$黎曼-斯蒂尔切斯可积，是指存在一个数$I$具有如下性质：对每个$\varepsilon > 0$，存在$\delta > 0$，使得
$$ |S(f, \alpha, P, t) - I| < \varepsilon $$
对每个满足$\operatorname{mesh}(P) < \delta$（@def:mesh）的划分$P$以及每种标签选取方式都成立。数$I$称为**黎曼-斯蒂尔切斯积分**，记作$\int_a^b f \, d\alpha$。
:::

::: lean def:bv-rs-integral
:::

极限是唯一的，如同数列一样。当$\alpha(x) = x$时，这些和就是黎曼和；由@thm:riemann-sums-converge，该积分就是N1中的黎曼积分。这些和对$f$和$\alpha$都是线性的。所以若$\int f \, d\alpha$和$\int g \, d\alpha$存在，则$\int (f + g) \, d\alpha$存在且等于二者之和；对常数倍和积分函数之和也成立。常数积分函数给出的积分为$0$。

有些书（其中包括@rudin1976第6章）让划分通过加细而非通过网格变细。当$f$连续时，这两种定义给出相同的积分，这是本章的主要情形。当$f$和$\alpha$在同一点跳跃时（@exr:bv-common-discontinuity），两者不同。

## 步进积分器

如果$\alpha$在某个区间上为常数，则该区间内部的小段贡献为零。只有$\alpha$发生变化的地方才算数。对于阶梯函数$\alpha$，这些就是它的跳跃点，积分变成有限和（@fig:bv-rs-sum）。

::: figure fig:bv-rs-sum {fig=n3-bv-rs-sum width=0.9}
在$[0, 3.5]$上，以$\alpha(x) = \lfloor x \rfloor$为积分函数的$f(x) = 1 + x^2/4$的黎曼-斯蒂尔切斯和；划分的网格为$0.25$，取中点作标签。(a)$f$的图像及标签；只有终点为$\alpha$的跳跃点的三段才有$\Delta\alpha_i \ne 0$。(b)积分函数，在$1$、$2$和$3$处有跳跃$1$。和为$f(0.875) + f(1.875) + f(2.875) = 6.14$，接近积分值$f(1) + f(2) + f(3) = 6.5$。
:::

::: proposition prop:bv-step-integrator (步进积分器)
设 $a = c_0 < c_1 < \dots < c_k = b$，且设 $\alpha$在每个开区间 $(c_{j-1}, c_j)$上为常数。设 $f$在 $[a, b]$上有界，并在每个 $c_j$处连续。则
$$ \int_a^b f \, d\alpha = \sum_{j = 0}^{k} f(c_j) \, \big( \alpha(c_j^+) - \alpha(c_j^-) \big) , $$ {#eq:bv-step-integrator}
其中约定$\alpha(a^-) = \alpha(a)$和$\alpha(b^+) = \alpha(b)$。
:::

::: proof
写出$J_j = \alpha(c_j^+) - \alpha(c_j^-)$和$V = \sum_j \big( |\alpha(c_j) - \alpha(c_j^-)| + |\alpha(c_j^+) - \alpha(c_j)| \big)$。设$\varepsilon > 0$，并选取$\delta > 0$小于每个间隙$c_j - c_{j-1}$的一半，其中$|f(t) - f(c_j)| < \varepsilon$对应于$|t - c_j| < 2\delta$以及每一个$j$。设$P$的网格大小小于$\delta$。包含没有$c_j$的某一块$[x_{i-1}, x_i]$位于某个$(c_{j-1}, c_j)$内部，因此$\Delta \alpha_i = 0$。其他每一块恰好包含一个$c_j$，因为间隙大于$2\delta$。包含$c_j$的那些块是相邻的其中一个或两个，它们的并集构成一个区间$[u, w]$，其长度为$u < c_j < w$，除了当$u = a$对应于$c_0$以及$w = b$对应于$c_k$的情况。由于$\alpha$在$(c_{j-1}, c_j)$和$(c_j, c_{j+1})$上恒定，它们的$\Delta \alpha_i$之和为$\alpha(w) - \alpha(u) = J_j$。它们的标签位于$\delta$之内，距离$c_j$。所以
$$ \Big| S(f, \alpha, P, t) - \sum_{j} f(c_j) J_j \Big| \le \sum_j \sum_{[x_{i-1}, x_i] \ni c_j} |f(t_i) - f(c_j)| \, |\Delta \alpha_i| \le \varepsilon V . $$
在$c_j$处对各部分的$\sum |\Delta \alpha_i|$至多等于$V$在$c_j$中的项，因为这些部分仅在$c_j$处发生$\alpha$的变化。
:::

例如，$\lfloor x \rfloor$在每个整数处跳变$1$，因此对于每个连续$f$
$$ \int_0^N f(x) \, d\lfloor x \rfloor = \sum_{n = 1}^{N} f(n) . $$ {#eq:bv-floor-sum}
一个和是黎曼-斯蒂尔杰斯积分，而@sec:bv-uses利用这一点将和转化为积分。

## 光滑积分器

::: proposition prop:bv-smooth-integrator (光滑积分器)
设$\alpha$在$[a, b]$上具有连续导数，且$f$在$[a, b]$上是黎曼可积的。则$\int_a^b f \, d\alpha$存在，且
$$ \int_a^b f \, d\alpha = \int_a^b f(x) \, \alpha'(x) \, dx . $$ {#eq:bv-smooth-integrator}
:::

::: proof
设 $|f| \le B$。由中值定理，$\Delta \alpha_i = \alpha'(s_i) \Delta x_i$对某个 $s_i \in (x_{i-1}, x_i)$成立。所以
$$ \Big| S(f, \alpha, P, t) - \sum_{i} f(t_i) \alpha'(t_i) \Delta x_i \Big| \le B \sum_i |\alpha'(s_i) - \alpha'(t_i)| \, \Delta x_i \le B \, \omega(\operatorname{mesh}(P)) (b - a) , $$
其中$\omega(\delta)$是$|\alpha'(u) - \alpha'(v)|$在$|u - v| \le \delta$上的上确界。它随着$\delta$趋近于$0$，因为$\alpha'$是一致连续的。乘积$f \alpha'$是可积的（@exr:ri-product），而第二个和式是它的黎曼和，由@thm:riemann-sums-converge可知它趋近于$\int_a^b f \alpha'$。
:::

例如，$\int_0^1 x \, d(x^2) = \int_0^1 2 x^2 \, dx = \frac23$。一个由阶跃函数和光滑函数之和构成的积分器，根据$\alpha$中的线性性质，给出两个答案之和。

## 上和与下和

对于递增积分器，权重$\Delta \alpha_i$是非负的，且N1的达布方法成立。设$f$有界，设$M_i$和$m_i$分别为$f$在$[x_{i-1}, x_i]$上的上确界和下确界。上和与下和为
$$ U(f, \alpha, P) = \sum_i M_i \, \Delta \alpha_i , \qquad L(f, \alpha, P) = \sum_i m_i \, \Delta \alpha_i . $$
对于每种标签的选择，$L(f, \alpha, P) \le S(f, \alpha, P, t) \le U(f, \alpha, P)$。

::: lemma lem:bv-darboux (增加型积分器的细化方法)
设$\alpha$为递增的，设$Q$是$P$的一个细分。则
$$ L(f, \alpha, P) \le L(f, \alpha, Q) \le U(f, \alpha, Q) \le U(f, \alpha, P) . $$
所以对于任意两个划分$L(f, \alpha, P_1) \le U(f, \alpha, P_2)$、$P_1$和$P_2$。
:::

::: proof
@lem:ri-refinement的证明适用于将$\Delta x_i$替换为$\Delta \alpha_i \ge 0$的情况。若一点$y$将$[x_{i-1}, x_i]$分割，则$M_i \Delta \alpha_i = M_i (\alpha(y) - \alpha(x_{i-1})) + M_i (\alpha(x_i) - \alpha(y))$成立，且两部分的上确界均不超过$M_i$。对于最后这一结论，将两个和与$P_1 \cup P_2$的和进行比较。
:::

::: proposition prop:bv-darboux-criterion (存在性的判据)
设$\alpha$递增，且$f$在$[a, b]$上有界。如果当$\operatorname{mesh}(P) \to 0$时$U(f, \alpha, P) - L(f, \alpha, P) \to 0$，那么$\int_a^b f \, d\alpha$存在，并且
$$ |S(f, \alpha, P, t) - \textstyle\int_a^b f \, d\alpha| \le U(f, \alpha, P) - L(f, \alpha, P) $$
对每个带标签的划分。
:::

::: proof
由 @lem:bv-darboux 可知，下和的上确界 $I$ 不超过每个上和。因此 $I$ 和 $S(f, \alpha, P, t)$ 都位于 $[L(f, \alpha, P), U(f, \alpha, P)]$ 内，它们之间的距离至多等于该区间的长度，该长度随着网格的变细趋近于 $0$。
:::

## 计算这些和

::: algorithm alg:bv-rs-sum (黎曼-斯蒂尔杰斯和)
1. 给定 $f$, $\alpha$, 一个划分 $x_0 < \dots < x_m$ 和标记 $t_1, \dots, t_m$
2. 设定$S = 0$和$A = \alpha(x_0)$
3. 对于$i = 1, \dots, m$
4. | 集合 $A' = \alpha(x_i)$
5. | 集合 $S = S + f(t_i)(A' - A)$ 和 $A = A'$
6. 返回 $S$
:::

程序`stieltjes`遵循该算法，检查每个标签是否位于其所属的区域。第2至第5步是以下几行。

```go file=examples/N3/stieltjes/stieltjes.go region=rs-sum
s := 0.0
prev := alpha(x[0])
for i, ti := range t {
    if ti < x[i] || ti > x[i+1] {
        return 0, ErrTags
    }
    cur := alpha(x[i+1])
    s += f(ti) * (cur - prev)
    prev = cur
}
```

利用$f(x) = x^2$和$\alpha(x) = \lfloor x \rfloor$在$[0, 3]$上，@eq:bv-floor-sum得到$1 + 4 + 9 = 14$。该程序以$n$等份并带有中点标签，给出$13.94$用于$n = 300$，给出$13.994$用于$n = 3000$。这些标签每跳缺失半段长度为$h = 3/n$的部分，因此误差约为$(1 + 2 + 3) h = 18/n$。

::: check chk:bv-stieltjes
1. 计算 $\int_0^2 x \, d\alpha$ 在 $\alpha = 0$ 上对 $[0, 1)$ 和 $\alpha = 1$ 在 $[1, 2]$ 上的值。
2. 计算 $\int_0^{\pi/2} \cos x \, d(\sin x)$。
3. 设$\alpha$为递增函数。证明$\int_a^b 1 \, d\alpha = \alpha(b) - \alpha(a)$。
:::
