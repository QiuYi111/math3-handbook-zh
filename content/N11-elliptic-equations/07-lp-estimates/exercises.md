---
title: 练习
---

如无其他说明，设$1 < p < \infty$，$n \ge 2$。$T_{ij}$是乘子为$-\frac{\xi_i \xi_j}{|\xi|^2}$的算子。

::: exercise exr:ecz-symbol {level=1}
设 $f \in L^2(\mathbb{R}^2)$。

1. $T_{12}$的乘子的最大值是多少？由此推出平面上的$\lVert T_{12} f \rVert_2 \le C \lVert f \rVert_2$中的最佳常数。
2. 设 $-\Delta u + u = f$。求映射 $f \mapsto \partial_{12} u$ 的乘子。它的范数更小吗？
:::

::: exercise exr:ecz-circle-mean {level=1}
证明：由@eq:ecz-kernel，对所有$i$、$j$和所有$n \ge 2$，$\partial_{ij} \Phi$在围绕$0$的每个球面上的积分为$0$。
:::

::: exercise exr:ecz-scaling {level=1}
对函数$u \in C_c^\infty(\mathbb{R}^n)$和$\lambda > 0$，设$v(x) = u(\lambda x)$。

1. 证明$\lVert D^2 v \rVert_p$和$\lVert \Delta v \rVert_p$等于$u$的范数的$\lambda^{2 - n/p}$倍。
2. 设$1 \le p, q \le \infty$。假设$\lVert D^2 u \rVert_p \le C \lVert \Delta u \rVert_q$对所有$u \in C_c^\infty(\mathbb{R}^n)$成立。证明$p = q$。
:::

::: exercise exr:ecz-indicator {level=1}
设$f$是$Q_0 = (0, 1)$上$(0, \frac18)$的指示函数。求高度$t = \frac12$处的停止区间、$g$和$b$，然后求高度$t = \frac25$处的。
:::

::: exercise exr:ecz-weak-not-strong {level=2}
设$n = 2$和$T = T_{12}$，设$f$为单位正方形$(0, 1)^2$的指示函数。

1. 对$|x| \ge 4$证明$|Tf(x) - K(x)| \le C |x|^{-3}$，并由此得出$Tf$不属于$L^1(\mathbb{R}^2)$。
2. 对每一个$t > 0$，由@chk:ecz-weak-bound$t \, |\{ |K| > t \}| = \frac1\pi$得，当$t \to 0$时，有$t \, |\{ |Tf| > t \}| \to \frac1\pi$。
:::

::: exercise exr:ecz-cubes-maximal {level=2}
设$f \in L^1(\mathbb{R}^n)$和$t > 0$，设$Q_k$为$f$在高度$t$处的停止立方体，设$Mf$为最大函数（@def:ldiff-maximal）。设$3Q_k$为具有相同中心且边长为三倍的立方体。

1. 证明 $Mf > ct$ 在每一个 $Q_k$ 上成立，且满足 $c = \frac{1}{\omega_n n^{n/2}}$。
2. 证明$Mf \le Ct$在$\bigcup_k 3 Q_k$之外，存在一个仅依赖于$n$的常数$C$。
3. 推导出$M$的一个弱界，而无需使用覆盖引理。
:::

::: exercise exr:ecz-best-l2 {level=2}
设 $u \in H^2(\mathbb{R}^n)$。

1. 用普朗歇尔定理证明@eq:ecz-l2对于$u$成立。
2. 展示 $\lVert \partial_{11} u \rVert_2 \le \lVert \Delta u \rVert_2$。证明 $1$ 是最佳常数，且仅当 $u = 0$ 时取等。
:::

::: exercise exr:ecz-gradient-product {level=2}
证明存在一个仅依赖于$n$和$p$的常数$C$，使得
$$ \lVert \nabla u \rVert_p^2 \le C \, \lVert u \rVert_p \, \lVert \Delta u \rVert_p \qquad \text{for all } u \in W^{2,p}(\mathbb{R}^n) . $$
对于$p = 2$，用$C = 1$在一句话中给出证明。
:::

::: exercise exr:ecz-reverse-power {level=2}
设$g(x) = |x|^{-a}$与$a > 0$，且设$q > 1$和$aq < n$。证明存在常数$M$使得
$$ \frac{1}{|B|} \int_B g^q \, dx \le M \Big( \frac{1}{|B|} \int_B g \, dx \Big)^q \qquad \text{for all balls } B = B_r(y) . $$
分别处理 $|y| \ge 2r$ 和 $|y| < 2r$。$aq \ge n$ 又会怎样？
:::

::: exercise exr:ecz-helmholtz {level=3}
设$F \colon \mathbb{R}^n \to \mathbb{R}^n$在$C_c^\infty(\mathbb{R}^n)$中的分量为。设$G$是具有分量$G_i = -\sum_j T_{ij} F_j$的域。

1. 证明存在光滑函数$w$，使得$G = \nabla w$；且$H = F - G$满足$\operatorname{div} H = 0$，并且$\lVert G \rVert_p + \lVert H \rVert_p \le C \lVert F \rVert_p$。
2. 证明该分解是唯一的：若$F = \nabla w_1 + H_1$，其中$\nabla w_1, H_1 \in L^p$，且$\operatorname{div} H_1 = 0$，则$\nabla w_1 = G$。
3. 将分解扩展到所有 $F \in L^p(\mathbb{R}^n; \mathbb{R}^n)$。$p = 2$有什么特殊之处？
:::

::: exercise exr:ecz-neumann {level=3}
设$u \in W^{2,p}(\mathbb{R}^n_+)$在有界区域外为$0$。

1. 设 $\partial_n u$ 关于 $\{ x_n = 0 \}$ 的迹为 $0$。证明 $\lVert D^2 u \rVert_{L^p(\mathbb{R}^n_+)} \le C \lVert \Delta u \rVert_{L^p(\mathbb{R}^n_+)}$。
2. 设$A_0$为如@lem:ecz-half-space所示的常数矩阵。对$\{ x_n = 0 \}$施加什么条件，可使$A_0 : D^2 u$的估计成立？
:::

::: exercise exr:ecz-gradient-continuous {level=3}
设$U$有界，且其边界属于类$C^\infty$，设$u$为@thm:ecz-solvability在$f \in L^p(U)$下的解。

1. 对于$p > n$证明$\sup_U |\nabla u| \le C \lVert f \rVert_{L^p(U)}$，并证明$u$在$\bar U$上属于类$C^1$。
2. 对于$p = n$这是错误的。设$u = x_1 (-\log r)^\beta$接近$0$且满足$0 < \beta < 1 - \frac1n$。证明$\Delta u$在$L^n$中接近$0$，且$\nabla u$无界。
:::

::: exercise exr:ecz-corner-coefficients {level=3}
设$a > b > 0$。在平面中，第一、第三象限内取$A = aI$，第二、第四象限内取$A = bI$。设$u = r^\alpha \varphi(\theta)$，其中当$0 \le \theta \le \frac\pi2$时$\varphi = \cos\big( \alpha (\theta - \frac\pi4) \big)$，当$\frac\pi2 \le \theta \le \pi$时$\varphi = -c \sin\big( \alpha (\theta - \frac{3\pi}{4}) \big)$，且$\varphi(\theta + \pi) = -\varphi(\theta)$。

1. 找出$c$和$\alpha$，使得$\varphi$以及$A$与$\varphi'$的乘积都是连续的。
2. 证明$u$是$\operatorname{div}(A \nabla u) = 0$在$B_1$中的弱解。不要忘记点$0$。
3. 对哪些$p$，有$\nabla u \in L^p(B_1)$？对$a = 4$和$b = 1$计算其极限，并与@eq:ecz-meyers-limit比较。
4. 证明对每一个$p > 1$都成立$u \notin W^{2,p}(B_1)$。
:::

::: exercise exr:ecz-meyers-limit {level=3}
1. 证明在任意维度中，当 $\frac{a_1}{a_0} \to \infty$ 时，$n \ge 2$ 中 @thm:ecz-meyers 的指数 $p_0$ 趋于 $2$。
2. 兰兰自己的证明如下。设$P$是映射$F \mapsto G$在@exr:ecz-helmholtz上的表现，设$C_p$为其在$L^p(\mathbb{R}^n; \mathbb{R}^n)$上的范数。我们不证明地使用$C_p \to 1$等于$p \to 2$。设$A$是对称矩阵，其特征值介于$a_0$与$a_1$之间，且设$F \in L^2 \cap L^p$。写出$A = a_1 (I - E)$，并证明当$C_p \big( 1 - \frac{a_0}{a_1} \big) < 1$成立时，$G = P(EG) + \frac{1}{a_1} P F$在$L^2 \cap L^p$中有解。$G$解哪一个方程？
:::

::: exercise exr:ecz-principal-value {level=4 source=calderonzygmund1952}
卡尔德隆和齐格蒙德是从核函数出发的，而不是从方程出发。设$K$在$\mathbb{R}^n \setminus \{0\}$上属于类$C^1$，是$-n$次齐次的，且在单位球面上的积分为$0$。对$0 < \varepsilon < R$，当$\varepsilon < |x| < R$时令$K_{\varepsilon,R} = K$，其他情形下令其为$0$。

1. 证明函数$K_{\varepsilon,R}$的傅里叶变换的绝对值不超过一个常数。在$|x| = \frac{1}{|\xi|}$处分割。在内部，利用平均值为$0$这一事实。在外部，将$x$与$x - z$比较，其中$z = \frac{\xi}{2|\xi|^2}$。
2. 证明$K_{\varepsilon,R} * f$对$f \in C_c^\infty(\mathbb{R}^n)$在$\varepsilon \to 0$和$R \to \infty$时一致收敛，并由此推出它在$L^2$中对每个$f \in L^2(\mathbb{R}^n)$收敛。
3. 可得极限算子在$L^p(\mathbb{R}^n)$上关于$1 < p < \infty$是有界的。
:::

::: exercise exr:ecz-quasiconformal {level=4 source=gehring1973}
兰兰需要他的引理用于仅以有界量扭曲角度的映射。设$f = (u, v) \colon B_1 \to \mathbb{R}^2$的分量在$H^1(B_1)$中，设$J = \det Df$，且设$|Df|^2 \le \kappa J$几乎处处成立，其中$|Df|$是最大的奇异值，且$\kappa \ge 1$。

1. 设$A = J \, (Df^T Df)^{-1}$，其中$J > 0$，其他情况设$A = I$。证明$A$是对称的，且其特征值介于$\frac1\kappa$和$\kappa$之间。
2. 证明$A \nabla u = (\partial_2 v, -\partial_1 v)$，并证明$u$和$v$都是$\operatorname{div}(A \nabla w) = 0$的弱解。
3. 由此推出：对只依赖于$\kappa$的某个$p > 2$，有$|Df| \in L^p(B_{1/2})$；对可测的$E \subseteq B_{1/2}$，有$\int_E J \, dx \le C |E|^{1 - 2/p}$，其中$C$与$E$无关。
4. 设 $f(x) = |x|^{\alpha - 1} x$ 与 $0 < \alpha < 1$。求最小的 $\kappa$ 及所有满足 $|Df| \in L^p(B_1)$ 的 $p$，用 $\kappa$ 表示。
:::

::: exercise exr:ecz-power-bound {level=3 compute=true}
$T_{12}$在$L^p(\mathbb{R}^2)$上的范数的下界。

1. 证明 @eq:ecz-power-bound。
2. 用同样的方法使用$u = r^{2 - \beta}$，并证明$\lVert T_{12} \rVert_p \ge \frac{1}{2(p-1)} \, \mu_p$，其中$\mu_p$是$|\sin 2\theta|^p$在圆上的平均值的$p$次方根。
3. 计算$p = 1.1$、$2$、$4$、$16$的两个界限（`PowerRatio`给出第一个界限），并将它们与精确范数进行比较。当$p$较小时，哪个族表现更好？为什么？
:::

::: exercise exr:ecz-lean-cubes {level=2 lean=true}
二进划分上的阶梯函数是一棵二叉树，每个叶子带一个有理数。在 Lean 中定义树的平均值，以及在高度$t$处停止区间上平均值的列表。证明：若所有值非负，且树的平均值不超过$t$，则列表中每个平均值$m$都满足$t < m \le 2t$。
:::

## 谈谈它

- 停止规则先查看较大的尺度，一旦出现较大特征便立即停止。人们以这种方式搜索时，会在何处进行搜索？他们又会遗漏什么？
- 这个证明把函数分成好部分和坏部分，每部分用不同的方法处理。本书中还有哪些证明是这样做的？
- 迈耶斯定理给出一点提升，但不说提升有多少。什么时候仅知道存在某种提升就有用？
- 项目：把一张照片看作网格上的函数，在三个高度上画出它的停止方块。他们发现了什么？你会怎样用这些停止方块来存储这张图片？
