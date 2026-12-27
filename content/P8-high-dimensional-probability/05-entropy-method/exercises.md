---
title: 练习
---

::: exercise exr:lsi-two-values {level=1}
令 $Y$ 以概率 $p \in (0, 1)$ 取值 $a > 0$，否则取值 $0$。

1. 计算 $\operatorname{Ent}(Y)$。
2. 保持均值$m = pa$不变。当$p \to 0$时会发生什么？与$\sqrt Y$的方差进行比较。
:::

::: exercise exr:lsi-sum {level=1}
设$f(x) = u_1(x_1) + \cdots + u_n(x_n)$，其中$u_i(X_i)$平方可积。证明@eq:lsi-efron-stein两边相等。
:::

::: exercise exr:lsi-normal-laws {level=1}
设$\nu = N(a, 1)$，$\mu = N(b, 1)$。对$d(x, y) = \lvert x - y \rvert$计算$D(\nu \Vert \mu)$和$W_1(\nu, \mu)$。与$v = 1$时的@eq:lsi-otto-villani比较。
:::

::: exercise exr:lsi-quadratic {level=1}
在直线上计算 $f(x) = \alpha x + \beta x^2$ 对应的 @eq:lsi-poincare 的两边。对于哪些 $\alpha$ 和 $\beta$，它们相等？
:::

::: exercise exr:lsi-two-points {level=2}
证明 @lem:lsi-two-points。设 $a = f(1)$ 和 $b = f(-1)$。

1. 证明只需考虑$a \ge b > 0$。
2. 固定$b$，令$h(a) = \frac12(a - b)^2 - \operatorname{Ent}(f(\varepsilon_1)^2)$。证明$h(b) = h'(b) = 0$和$h''(a) = u - 1 - \log u$，其中$u = \frac{2a^2}{a^2 + b^2}$。完成证明。
3. 证明仅当$a = b$时成立。
:::

::: exercise exr:lsi-poincare-from-log {level=2}
设$Y$是$\mathbb{R}^n$中的随机向量，且对所有有界、梯度有界的连续可微函数$f$，都有$\operatorname{Ent}(f(Y)^2) \le 2v \, \mathbb{E} \lvert \nabla f(Y) \rvert^2$。证明对这些$f$，有$\operatorname{Var} f(Y) \le v \, \mathbb{E} \lvert \nabla f(Y) \rvert^2$。提示：对$1 + sf$应用该不等式，并令$s \to 0$。
:::

::: exercise exr:lsi-variational {level=2}
证明@thm:lsi-variational。提示：对于密度为$h$的分布$\nu$，在@thm:lsi-entropy-dual中使用$T = f - \log \int e^f d\mu$。
:::

::: exercise exr:lsi-different-values {level=2}
设$X_1, \ldots, X_n$相互独立，取值于一个可数集合，并设$N$为其中不同取值的个数。

1. 证明$\operatorname{Var} N$至多为恰好出现一次的值的平均数。
2. 设各$X_i$在$m$个值上均匀分布。计算$\mathbb{E}N$及其界。对$m = n = 100$求值。此时方差为$9.74$。
:::

::: exercise exr:lsi-covariance {level=2}
设$Y$是$\mathbb{R}^n$中的高斯向量，均值为$0$，协方差矩阵为$\Sigma \ne 0$。设$f$连续可微，且$f(Y)$和$\lvert \nabla f(Y) \rvert$平方可积。

1. 证明$\operatorname{Ent}(f(Y)^2) \le 2 \, \mathbb{E} \langle \Sigma \nabla f(Y), \nabla f(Y) \rangle$。提示：$Y$服从$Ag$的分布，其中$AA^{\mathsf T} = \Sigma$。
2. 设$f$为$L$-Lipschitz，$L > 0$。求$f(Y) - \mathbb{E}f(Y)$的尾界，其算子范数为$\lVert \Sigma \rVert$。
:::

::: exercise exr:lsi-lean-sign {level=2 lean=true}
在Lean中证明一个单随机符号函数的方差为$\frac14 (f(1) - f(-1))^2$。有用的名称是`ProbabilityTheory.variance_eq_integral`、`integral_add_measure`和`integral_dirac`。

```lean
open MeasureTheory

example (f : ℝ → ℝ) (hf : Measurable f) :
    ProbabilityTheory.variance f
        ((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (f 1 - f (-1)) ^ 2 / 4 := by
  sorry
```
:::

::: exercise exr:lsi-best-constant {level=2 compute=true}
对$n = 2$，研究商$\operatorname{Ent}(f^2) / \Delta$，其中$\Delta$如@alg:lsi-cube所定义。

1. 对顶点指示函数计算该商，并对$1 + s(x_1 + x_2)$计算，取$s = 0.5$、$0.1$、$0.01$。
2. 用随机函数$f$搜索最大值。大值出现在哪里？
3. 上确界是什么？它是一个最大值吗？
:::

::: exercise exr:lsi-subadditivity {level=3}
设$S_1, \ldots, S_n$为有限集合，设$X$是$S_1 \times \cdots \times S_n$中具有任意分布$p$的随机元素。各坐标不必独立。设$H(X) = - \sum_x p(x) \log p(x)$，并设$X^{(-i)}$为去掉坐标$i$后的$X$。

1. 将@thm:lsi-tensorization应用于乘积上的均匀分布和$p$的密度。推导出$\sum_i \big( H(X) - H(X^{(-i)}) \big) \le H(X)$。
2. 取$n = 2$，证明$H(X) \le H(X_1) + H(X_2)$。由此推出对所有$n$有$H(X) \le \sum_i H(X_i)$。
:::

::: exercise exr:lsi-transport-product {level=3}
设$S_1, \ldots, S_n$是带度量$d_i$的有限集合。设每个在$S_i$上的分布$\mu_i$都以同一常数$v$满足@eq:lsi-transport。证明$\mu_1 \otimes \cdots \otimes \mu_n$对度量$\sum_i d_i(x_i, y_i)$以常数$nv$满足该式。提示：仿照@thm:lsi-marton的证明。
:::

::: exercise exr:lsi-convex-potential {level=3}
设$\mu$是$\mathbb{R}$上的分布，密度为$p = e^{-V}$，其中$V$二阶连续可微且$V'' \ge \kappa > 0$。设$F$为其分布函数，$\Phi$为$N(0, 1)$的分布函数，并设$T = F^{-1} \circ \Phi$。于是$T(g_1)$服从分布$\mu$。

1. 设 $y \in \mathbb{R}$ 和 $b = V'(y)/\sqrt\kappa$。证明 $1 - F(y) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(b)}{\varphi(b)}$ 和 $F(y) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{\Phi(b)}{\varphi(b)}$。其中 $\varphi = \Phi'$。
2. 证明$(1 - \Phi)/\varphi$递减。由此推出$0 < T' \le \kappa^{-1/2}$。提示：对$y = T(x)$，分$b \ge x$与$b \le x$两种情形处理。
3. 证明：对所有有界且导数有界的连续可微函数$f$，都有$\operatorname{Ent}_\mu(f^2) \le \frac2\kappa \int f'^2 \, d\mu$。
:::

::: exercise exr:lsi-exponential-law {level=3}
设$\mu$在$(0, \infty)$上的密度为$e^{-x}$。利用$f(x) = e^{ax/2}$和$0 < a < 1$证明：不存在常数$v$，使$\operatorname{Ent}_\mu(f^2) \le 2v \int f'^2 \, d\mu$对所有满足$f$和$f'$平方可积的连续可微函数$f$成立。
:::

::: exercise exr:lsi-hypercontractive {level=3}
对$f : \{-1, 1\}^n \to \mathbb{R}$和$s \ge 0$，设$P_s f(x) = \mathbb{E}f(Y)$。$Y$的各坐标相互独立：以概率$\frac12(1 + e^{-s})$有$Y_i = x_i$，否则有$Y_i = -x_i$。设$p > 1$、$q(s) = 1 + (p - 1)e^{2s}$和$\lVert f \rVert_p = (\mathbb{E} \lvert f(\varepsilon) \rvert^p)^{1/p}$。证明$\lVert P_s f \rVert_{q(s)} \le \lVert f \rVert_p$。

1. 证明只需取$f > 0$，且$u = P_s f$满足$\frac{d}{ds} u(x) = -\frac12 \sum_i (u(x) - u(x^{(i)}))$。其中$x^{(i)}$是把$x$的第$i$个符号翻转后得到的。
2. 证明$(a^{q/2} - b^{q/2})^2 \le \frac{q^2}{4(q - 1)} (a^{q-1} - b^{q-1})(a - b)$对于$a, b > 0$和$q > 1$成立。
3. 证明$q^2 \, \mathbb{E}u^q \, \frac{d}{ds} \log \lVert u \rVert_q = q' \operatorname{Ent}(u^q) + q^2 \, \mathbb{E}\big[ u^{q-1} \frac{du}{ds} \big]$，且由@thm:lsi-cube可知其不超过$0$。
:::

::: exercise exr:lsi-gaussian-matrix {level=3}
设$R$为随机对称$n \times n$矩阵，其元素$r_{ij}$在$i \le j$上相互独立。设$r_{ij}$的分布为：当$i < j$时是$N(0, 1)$，当$N(0, 2)$时是$i = j$。证明在$t \ge 0$时，$\operatorname{Var} \lambda_1(R) \le 2$且$\mathbb{P}(\lambda_1(R) - \mathbb{E}\lambda_1(R) \ge t) \le e^{-t^2/4}$。
:::

::: exercise exr:lsi-superconcentration {level=4 source=talagrand1994}
对于$f : \{-1, 1\}^N \to \mathbb{R}$设$D_i f = \frac12 (f(\varepsilon) - f(\varepsilon^{(i)}))$。塔拉格兰德证明存在一个常数$C$使得
$$ \operatorname{Var} f(\varepsilon) \le C \sum_{i=1}^N \frac{\lVert D_i f \rVert_2^2}{1 + \log \big( \lVert D_i f \rVert_2 / \lVert D_i f \rVert_1 \big)} $$
对所有$N$和$f$，其中含$D_i f = 0$的项是$0$[@talagrand1994]。利用这一点可证明$\operatorname{Var} \max_{k \le n} g_k \le \frac{2C}{\log n}$对$n \ge 2$成立。

1. 设$S_1, \ldots, S_n$为$m$个符号的独立标准化和，且$M = \max_k S_k$。设$D$为$S_1$中一个符号的差$D_iM$。证明$\lvert D \rvert \le m^{-1/2}$，且$\mathbb{P}(D \ne 0) \le p_m$成立，其中$p_m = \mathbb{P}(S_1 \ge \max_{k \ge 2} S_k - 2m^{-1/2})$。
2. 证明 $\operatorname{Var} M \le C n p_m / (1 + \frac12 \log \frac1{p_m})$。
3. 设 $m \to \infty$。
:::

## 谈谈它

- **教一位同学。** 用@fig:lsi-opening说明为什么方差至多等于各单个坐标的方差之和。然后画一个函数，使这个和明显过大。
- **讨论。** 你有一个由独立数据决定的函数，需要为它的值留出一个区间。要回答关于这个函数的哪些问题，才能在第3至第5章的方法之间做出选择？
- **项目。** 对若干尺寸的随机符号对称矩阵，计算其最大特征值。它的标准差如何随$n$变化？这与已知上界相比如何？
