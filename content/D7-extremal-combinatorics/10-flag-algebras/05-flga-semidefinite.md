---
title: 半定方法
---

## 一个矩阵中的多个平方

一般地，我们希望把若干个平方项相加，这些平方项可以有不同类型。正半定矩阵是存储这种和的一种方便方式。回想一下：一个对称实矩阵$Q$是正半定的，是指对每一个实向量$x$，都有$x^{\mathsf T} Q x \ge 0$。

设$\sigma$为一种类型，$F_1, \dots, F_N$为列表$\mathcal{F}^\sigma_\ell$。设$Q$为对称的$N \times N$矩阵。它给出$\mathcal{A}^\sigma$中的元素$\sum_{a,b} Q_{ab} F_a F_b$。若$Q = \sum_i c_i\, v_i v_i^{\mathsf T}$，其中$c_i \ge 0$，向量为$v_i$，则这个元素是平方和$\sum_i c_i f_i^2$，其中$f_i$的系数来自$v_i$。每个正半定矩阵都可以这样写出，例如用它的特征向量。

下一个定理是**半定方法**。设$\mathcal{H}$为一族图，每张图至少有一条边。它可以是空的，也可以是无限的。设$\mathcal{G}$为不包含$\mathcal{H}$中任何成员作为子图的图类。*目标*$T$是$\mathcal{G}$中的一个图，或是这类图的线性组合，我们要找其密度的上界。对于Turán密度，取$T = K_2$。

::: theorem thm:flga-certificate (证明凭证)
设$m \ge 1$至少为目标$T$中每个图的顶点数。对$j = 1, \dots, s$，设$\sigma_j$是大小为$k_j$的类型，设$\ell_j > k_j$满足$2 \ell_j - k_j \le m$，并设$Q_j$是实对称半正定矩阵，其行和列都对应$\mathcal{F}^{\sigma_j}_{\ell_j}$中的一个旗。对$L \in \mathcal{F}^\emptyset_m$，令
$$ v(L) = p(T; L) + \sum_{j=1}^{s} c_j(L) , \qquad c_j(L) = \sum_{F, F'} (Q_j)_{F F'} \, p([\![ F \cdot F' ]\!]_{\sigma_j}; L) , $$ {#eq:flga-value}
其中乘积用大小为$m$的旗写出。设$B$是数$v(L)$中最大的。则每个有$n \ge m$个顶点的$G \in \mathcal{G}$都满足
$$ p(T; G) \le B + \sum_{j=1}^{s} \frac{(\ell_j - k_j)^2}{n - k_j} \sum_{F, F'} \lvert (Q_j)_{F F'} \rvert . $$ {#eq:flga-certificate-bound}
特别地，对$\mathcal{G}$中每个图的极限$\varphi$，都有$\varphi(T) \le B$。对$T = K_2$，$\mathcal{H}$的Turán密度至多为$B$。
:::

::: proof
计划：由链式法则，$p(T; G)$加上各平方的平均值，等于数$v(L)$的平均值，所以总和至多为$B$。这些平均值都接近0，并不小很多。

设$G \in \mathcal{G}$有$n \ge m$个顶点，且设$c_j(G) = \sum_{F, F'} (Q_j)_{FF'}\, p([\![ F \cdot F' ]\!]; G)$。图$L \in \mathcal{F}^\emptyset_m$在$G$中的密度之和为1。由链式法则
$$ p(T; G) + \sum_j c_j(G) = \sum_{L} v(L)\, p(L; G) \le B . $$

现在固定$j$，并省去这个下标。我们有$k < \ell$，所以$n \ge m \ge 2\ell - k > k$。设$\Theta$是从$[k]$到$V(G)$的随机单射，设$x$是由$X_F$（@eq:flga-random-roots中的旗，$F \in \mathcal{F}^\sigma_\ell$）构成的向量。如果$(G, \Theta)$是$\sigma$-旗，令$Y = \sum_{F,F'} Q_{FF'}\, p(F, F'; (G, \Theta))$；否则令$Y = 0$。如同@thm:flga-cauchy-schwarz的证明中一样，我们有$\mathbb{E}\, Y = c(G)$，并且由@lem:flga-product
$$ Y \ge x^{\mathsf T} Q x - \frac{(\ell - k)^2}{n - k} \sum_{F,F'} \lvert Q_{FF'} \rvert . $$
右边的第一项至少为0。因此$c(G)$至少是误差项的相反数，$p(T; G)$的界由此得出。当$n \to \infty$时，误差趋于0。
:::

$v(L)$这些数值与$G$无关，且只有有限多个。因此，类型和矩阵一起构成了界$B$的*证书*。验证时无需知道它是如何找到的。@fig:flga-certificate列出了Mantel定理的全部数据。

::: figure fig:flga-certificate {fig=d7-flga-certificate width=1}
Mantel定理的证书。矩阵$Q$有一行对应$e$，一行对应$\bar e$。它是半正定的，因为它属于$\frac12 (e - \bar e)^2$。每个有3个顶点的无三角形图$L$取值$v(L)$，即边密度加上平方部分。这些值是$\frac12$、$\frac16$、$\frac12$，其中最大的就是界。
:::

::: example ex:flga-mantel-matrix (三个值)
对无三角形图，取$m = 3$，取大小为1的类型$\ell = 2$，并对旗$e, \bar e$取$Q = \frac12 \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$。由@eq:flga-one-square，部分$c(L)$对$D_0$、$D_1$、$D_2$分别为$\frac12$、$-\frac16$、$-\frac16$。边密度分别为$0$、$\frac13$、$\frac23$。所以$v = \frac12, \frac16, \frac12$，$B = \frac12$。矩阵$Q$各元素绝对值之和为2，所以由@eq:flga-certificate-bound，每个有$n \ge 3$个顶点的无三角形图都满足$p(K_2; G) \le \frac12 + \frac{2}{n-1}$。由@thm:tur-mantel，当$n$为偶数时，$p(K_2; G)$的最大值确实是$\frac12 + \frac{1}{2(n-1)}$。
:::

## 搜索 {#sec:flga-search link=C4}

怎样找到好的矩阵？数$c_j(L)$关于矩阵元素是线性的。因此，我们在以下条件下寻找最小的数$B$：对列表中每个$L$，都有$p(T; L) + \sum_j c_j(L) \le B$；每个$Q_j$都是半正定的。目标函数和前面的条件都是线性的。这样的问题叫半定规划问题。矩阵不太大时，好的求解程序能用浮点数求解。

下一节的五边形用$m = 5$就够了。对更大的$m$，列表增长很快：5个顶点的图有34个，6个有156个，7个有1044个。更大的$m$不会使最好的界变差，因为由链式法则，每个新值都是旧值的平均值。

## 从浮点数到证明

搜索得到的是四舍五入后的数，它不能证明任何结论。程序判定为半正定的矩阵，其特征值可能是$-10^{-9}$，此时@thm:flga-certificate的证明就失败了。我们需要能精确检验的矩阵，例如元素为有理数的矩阵。如果稍弱一点的界就够了，那么这样的矩阵总能找到。

::: proposition prop:flga-rational (有理矩阵)
假设用实矩阵的证书给出界$B$，并设$\varepsilon > 0$。那么存在元素为有理数的半正定矩阵，对同样的$m$和同样的类型，给出界$B' \le B + \varepsilon$。
:::

::: proof
设 $\delta > 0$。对每个 $j$，令 $N_j$为矩阵 $Q_j$的行数。选取一个对称的有理矩阵 $R_j$，使得 $R_j - (Q_j + \delta I)$的每个元素的绝对值不超过 $\delta / N_j$。对于一个实向量 $x$，我们有
$$ x^{\mathsf T} R_j x \ge x^{\mathsf T} Q_j x + \delta \lvert x \rvert^2 - \frac{\delta}{N_j} \Bigl( \sum_a \lvert x_a \rvert \Bigr)^2 \ge 0 , $$
因为由@thm:cauchy-schwarz有$(\sum_a \lvert x_a \rvert)^2 \le N_j \lvert x \rvert^2$。所以$R_j$是半正定的。$R_j$的每个元素与$Q_j$的对应元素相差至多为$2\delta$，且密度$p([\![ F \cdot F' ]\!]; L)$都在$[0, 1]$中。所以每个值$v(L)$至多增加$2 \delta \sum_j N_j^2$，而对小的$\delta$，这个增加量至多为$\varepsilon$。
:::

要得到精确结果，我们需要精确的界$B$，不能有$\varepsilon$。下面的命题说明为什么这更难，以及什么有帮助。

::: proposition prop:flga-sharp (精确证书必须满足什么)
设某张证书给出界$B$，并设$\varphi$是$\mathcal{G}$中图的极限，满足$\varphi(T) = B$。那么对每个满足$v(L) < B$的$L \in \mathcal{F}^\emptyset_m$，都有$\varphi(L) = 0$。如果矩阵写成平方和$\sum_i c_i f_i^2$加$c_i > 0$的形式，那么对每个$i$都有$\varphi([\![ f_i^2 ]\!]) = 0$。
:::

::: proof
由线性性，$\varphi(T) + \sum_i c_i\, \varphi([\![ f_i^2 ]\!]) = \sum_L v(L)\, \varphi(L)$，其中第一个和式对所有类型的所有平方求和。左边第一项是$B$，其余各项由@thm:flga-cauchy-schwarz都至少为0。右边是数$v(L) \le B$的平均值，所以至多为$B$。因此两边都等于$B$，左边其余各项都为0，并且只有满足$v(L) = B$的图才有正密度。
:::

所以最好的构造会给出方程。设$\varphi$是图$H$的吹胀的极限，如@ex:flga-blowup-limit中所说。选取根的各部分，使它们张成$\sigma$。在极限中，这种选取的概率为正，所以$\varphi([\![ f_i^2 ]\!]) = 0$说明对这些根，$f_i$的值为0。这是关于$f_i$的系数的一个线性方程。

这给出了寻找精确证书的步骤。

1. 解具有浮点数的半定规划问题，并将结果与最优构造进行比较。猜测精确的$B$。
2. 写出平方的受迫方程，并为每个在构造中具有正密度的图$v(L) = B$写出$L$。
3. 选取所有这些方程中接近数值解的有理数解，并用精确运算验证它。

::: example ex:flga-mantel-forced (再看Mantel定理)
$K_{t,t}$的极限密度为$\rho = \frac12$。对每个根，旗$e$和旗$\bar e$的值都是$\frac12$。精确证书中的组合$f = a e + b \bar e$必须满足$\frac12 (a + b) = 0$。所以$f$是$e - \bar e$的倍数，矩阵为$c \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$，其中$c \ge 0$。图$D_0$和$D_2$在极限中的密度为正。所以$v(D_0) = c$和$v(D_2) = \frac23 - \frac c3$都必须等于$B = \frac12$。由此得到$c = \frac12$。整张证书被唯一确定。
:::

::: pitfall pit:flga-real-rational (两个不同的说法)
@thm:flga-certificate对实矩阵成立。元素是有理数，并不是定理的内容，而是检验时的事。看到某个界是“用旗代数找到的”时，要问：是否存在精确矩阵？由谁检验过？
:::

::: check chk:flga-semidefinite
1. 证明@thm:flga-certificate的过程中，哪一部分用了$Q_j$是半正定的性质？
2. 将$c > \frac12$代入@ex:flga-mantel-forced。矩阵给出的界限是什么？
3. 某张证书给出$B = \frac12$，并且对某个$L$有$v(L) = \frac13$。若某个极限满足$\varphi(T) = \frac12$，关于其中的$L$你能知道什么？
:::
