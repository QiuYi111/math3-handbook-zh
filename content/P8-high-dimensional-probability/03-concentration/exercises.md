---
title: 练习
---

::: exercise exr:cms-cap-bound {level=1}
设 $n = 10{,}000$ 和 $\varepsilon = \frac1{20}$。

1. 计算$\langle \xi, u \rangle \ge \varepsilon$的@prop:cms-cap界。函数`Cap`给出测度$2.83 \cdot 10^{-7}$。这个界大了多少倍？
2. 比较两个台冠$\lvert \langle \xi, u \rangle \rvert \ge \varepsilon$的界与@eq:rvd-sphere-tail中的界。
3. 当$\varepsilon$取何值时，一个台冠的界等于$10^{-6}$？
:::

::: exercise exr:cms-which-lipschitz {level=1}
函数$\lvert x \rvert$、$\lvert x \rvert^2$、$\max_i x_i$和$\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$中，哪些在$\mathbb{R}^n$上是$1$-利普希茨的？对其中利普希茨的函数，求其最小利普希茨常数。
:::

::: exercise exr:cms-archimedes {level=1}
设 $n = 3$。

1. 用@prop:rvd-coordinates证明：当$-1 \le a \le b \le 1$时，$S^2$上的带状区域$a \le \xi_1 \le b$的测度为$\frac{b-a}2$。因此，带状区域$\lvert \xi_1 \rvert \le \varepsilon$的测度为$\varepsilon$。
2. 地球表面哪些部分在纬度$30^\circ$以北？将地球视为一个球体。
3. 设$n \ge 5$为奇数，且$0 < \varepsilon < 1$。用@alg:cms-cap证明：$S^{n-1}$上的带状区域$\lvert \xi_1 \rvert \le \varepsilon$的测度大于$\varepsilon$。
:::

::: exercise exr:cms-uniform-map {level=1}
1. 证明$\Phi : \mathbb{R} \to [0, 1]$将$\gamma^1$映射到均匀分布，并且其最小Lipschitz常数为$\frac1{\sqrt{2\pi}}$。
2. 设$F : \mathbb{R} \to [0, 1]$为任意$L$-Lipschitz映射，将$\gamma^1$映射到均匀分布。证明$L \ge \frac1{\sqrt{2\pi}}$。提示：将小量$t$的集中函数与@prop:cms-lipschitz-image的第一部分进行比较。
:::

::: exercise exr:cms-median-mean {level=2}
证明 @lem:cms-median-mean。

1. 第1部分：对尾部积分，以界定$\lvert \mathbb{E}Y - m \rvert$。然后对$Y - m$的范数用@thm:sgv-equivalence，对中心的平移用@prop:sgv-norm。
2. 第2部分：先证明，若中位数至少为$\mathbb{E}Y + s$，则$\mathbb{P}(Y - \mathbb{E}Y \ge s) \ge \frac12$成立。
:::

::: exercise exr:cms-sets-functions {level=2}
1. 写出@eq:cms-median-tail中第二个和第三个界的证明。
2. 设$f$是$L$-利普希茨函数，且$L > 0$。用集中函数估计$\mu(\lvert f - Mf \rvert \ge t)$的上界。
3. 设$\alpha(t) < \frac12$。证明：一个$L$-利普希茨函数的两个中位数之差小于$Lt$。
:::

::: exercise exr:cms-great-subspheres {level=2}
设$1 \le k < n$，且设$V$是$\mathbb{R}^n$的一个维数为$n - k$的子空间。集合$S_V = V \cap S^{n-1}$是一个余维数为$k$的大子球面。

1. 证明对所有$\xi \in S^{n-1}$成立$d(\xi, S_V) \le \sqrt2 \, d(\xi, V)$。
2. 证明：对所有$t \ge 0$，$\sigma_{n-1}\big( d(\xi, S_V) \ge \sqrt2 (\sqrt{k/n} + t) \big) \le e^{-nt^2/(9\pi^2)}$成立。
3. 设$n = 10^6$和$k = 1{,}000$。求一个距离$\delta < 0.08$，使得球面上至少有$98$%的部分到$S_V$的距离不超过$\delta$。
:::

::: exercise exr:cms-psi2-lipschitz {level=2}
1. 设$f : \mathbb{R}^n \to \mathbb{R}$为$L$-Lipschitz。由@eq:cms-gauss-mgf可推得$\lVert f(g) - \mathbb{E} f(g) \rVert_{\psi_2} \le CL$，且满足$C = \pi \sqrt{2/3}$。
2. 证明在第1部分中，常数$C < \sqrt{8/3}$是不可能的。
3. 设$f$在$S^{n-1}$上是$1$-Lipschitz的。证明$\lVert f(\theta) - \mathbb{E} f(\theta) \rVert_{\psi_2} \le \frac{3\sqrt3 \, \pi}{\sqrt n}$。
:::

::: exercise exr:cms-l1-norm {level=2}
设$Y = \lVert g \rVert_1 = \sum_{i=1}^n \lvert g_i \rvert$。

1. 计算 $\mathbb{E}Y$ 和 $\operatorname{Var}Y$。标准差与平均值的比值是多少？
2. 求$\lVert \cdot \rVert_1$的最小利普希茨常数，并证明@eq:cms-lp对$p = 1$成立。
3. $\lvert g_i \rvert$是独立的。@thm:sgv-hoeffding对@eq:cms-lp中的事件给出了怎样的界？比较指数。
:::

::: exercise exr:cms-signs {level=3}
设$R$是一个$m \times n$的独立随机符号矩阵，且设$A = \frac1{\sqrt m} R$。

1. 设$x$为单位向量，设$r_1, \ldots, r_m$为矩阵$R$的行向量。证明变量$\langle r_i, x \rangle^2$相互独立，其均值为$1$，且满足$\lVert \langle r_i, x \rangle^2 - 1 \rVert_{\psi_1} \le \frac{16}3$。
2. 证明：对$0 < \varepsilon < 1$，$\mathbb{P}\big( \big\lvert \lvert Ax \rvert^2 - 1 \big\rvert \ge \varepsilon \big) \le 2 \exp(-\frac{9 \varepsilon^2 m}{1024})$成立。
3. 推得在条件$m \ge C \varepsilon^{-2} \log N$下，@eq:cms-distances对$A$成立的概率至少为$1 - \frac1N$。求一个$C$的值。此处条件$m \le n$是否必要？
:::

::: exercise exr:cms-exponent {level=3}
假设数$a > 0$具有如下性质：对固定的$n$，每个在$S^{n-1}$上关于$1$的利普希茨函数$f$，以及所有$t \ge 0$，都有$\mathbb{P}(\lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t) \le 2e^{-at^2}$。

1. 使用$f(\xi) = \xi_1$证明$a \le 2n$。因此，@thm:cms-sphere中的指数$n$具有正确的数量级。
2. 对每一个$n$，设$a_n$是一个具有此性质的数。使用@thm:rvd-maxwell证明$\limsup_{n \to \infty} \frac{a_n}n \le \frac12$。
:::

::: exercise exr:cms-two-sets {level=3}
设$c$为@thm:cms-sphere的常数，设$\delta > 0$，且设$A, B \subseteq S^{n-1}$为贝塞尔集。

1. 设 $\sigma_{n-1}(A) > 2e^{-cn\delta^2}$ 和 $\sigma_{n-1}(B) > 2e^{-cn\delta^2}$。证明存在点 $a \in A$ 和 $b \in B$ 满足 $\lvert a - b \rvert < 2\delta$。
2. 设 $\sigma_{n-1}(A) > 2e^{-cn\delta^2}$。证明 $\sigma_{n-1}(A_{2\delta}) \ge 1 - 2e^{-cn\delta^2}$。
:::

::: exercise exr:cms-average-lipschitz {level=3}
设$p \ge 1$，且设$f : \mathbb{R}^n \to \mathbb{R}$具有连续偏导数，并满足$\mathbb{E} \lvert \nabla f(g) \rvert^p < \infty$。梯度可以无界。设$Z$服从分布$N(0, 1)$。

1. 证明：对$g$的一个独立副本$h$，$\mathbb{E} \lvert f(g) - f(h) \rvert^p \le \big( \frac\pi2 \big)^p \, \mathbb{E} \lvert Z \rvert^p \, \mathbb{E} \lvert \nabla f(g) \rvert^p$成立。
2. 证明$f(g)$是可积的，并且对所有$t > 0$，
$$ \mathbb{P}\big( \lvert f(g) - \mathbb{E} f(g) \rvert \ge t \big) \le \Big( \frac\pi2 \Big)^p \, \mathbb{E} \lvert Z \rvert^p \; \frac{\mathbb{E} \lvert \nabla f(g) \rvert^p}{t^p} . $$
3. 将此方法应用于$f(x) = \lvert x \rvert^2$，并结合$p = 4$和$t = \delta n$。界限如何依赖于$n$？
:::

::: exercise exr:cms-second-moment {level=3}
1. 设$f : \mathbb{R}^n \to \mathbb{R}$具有连续偏导数，且满足$\mathbb{E} \lvert \nabla f(g) \rvert^2 < \infty$。证明$\operatorname{Var} f(g) \le \frac{\pi^2}8 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$。提示：对独立副本$h$，$\mathbb{E}(f(g) - f(h))^2 = 2 \operatorname{Var} f(g)$。
2. 证明：对每一个$L$-利普希茨函数$f$，$\operatorname{Var} f(g) \le \frac{\pi^2}8 L^2$都成立，而且不需要导数。
3. 比较第1部分中$f(x) = x_1$和$f(x) = \lvert x \rvert^2$两边的值。哪一个常数是可能的？
:::

::: exercise exr:cms-extension-constant {level=3}
1. 设 $\lvert x \rvert \ge \lvert y \rvert > 0$。证明 $\lvert y \rvert \, \big\lvert \frac x{\lvert x \rvert} - \frac y{\lvert y \rvert} \big\rvert \le \lvert x - y \rvert$。何时成立等号？
2. 设$f$在$S^{n-1}$上是$1$-利普希茨的，且$\mathbb{E} f(\theta) = 0$。证明$\lvert f \rvert \le \sqrt2$。由此得出扩展@eq:cms-extension是$(1 + \sqrt2)$-利普希茨的。
3. 那么@thm:cms-sphere的证明给出哪个常数$c$？
4. 现在考虑一个不保持长度的径向映射。设$F$为@prop:cms-lipschitz-image中的第3部分所给的映射。设$a = \omega_n (2\pi)^{-n/2}$，其中$\omega_n$是单位球的体积。证明$a r^n e^{-r^2/2} \le w(r)^n \le ar^n$，并且对所有$r > 0$，$w'(r) \le a^{1/n}$成立。由此得出$F$是$\sqrt{e/n}$-利普希茨的。
:::

::: exercise exr:cms-two-point {level=4 source=benyamini1984}
本题证明@thm:cms-sphere-isoperimetry。我们用$\sigma$表示$\sigma_{n-1}$和$A_{\le t} = \{ \xi \in S^{n-1} : d(\xi, A) \le t \}$。对单位向量$u$，令$\rho x = x - 2 \langle x, u \rangle u$为把$u$映到$-u$的反射，并令$S_+ = \{ \xi \in S^{n-1} : \langle \xi, u \rangle \ge 0 \}$。闭集$A \subseteq S^{n-1}$的两点对称化是
$$ A^u = (A \cap \rho A) \cup \big( S_+ \cap (A \cup \rho A) \big) . $$

1. 证明$A^u$是闭集且$\sigma(A^u) = \sigma(A)$。
2. 证明 $\lvert x - y \rvert \le \lvert x - \rho y \rvert$ 对于 $x, y \in S_+$。然后证明 $(A^u)_{\le t} \subseteq (A_{\le t})^u$，因此 $\sigma((A^u)_{\le t}) \le \sigma(A_{\le t})$ 对所有 $t \ge 0$ 成立。
3. 设$A$以$0 < \sigma(A) < 1$闭合，且$B = \{ \xi : \langle \xi, e \rangle \ge s \}$与单位向量$e$具有相同的测度。设$\mathcal{C}$为非空闭集$C$的类，对所有$t \ge 0$满足$\sigma(C) = \sigma(A)$和$\sigma(C_{\le t}) \le \sigma(A_{\le t})$。证明存在某个$C \in \mathcal{C}$，其$\sigma(C \cap B)$取最大值。提示：对函数$d(\cdot, C)$使用@thm:asc-arzela-ascoli。
4. 证明这个$C$包含$B$。提示：若不然，取$x$的密度点$C \setminus B$和$y$的密度点$B \setminus C$，并使用$u = (y - x)/\lvert y - x \rvert$。
5. 由此得出：对每个满足$0 < \sigma(A) < 1$的博雷尔集$A$，以及每个$t > 0$，$\sigma(A_t) \ge \sigma(B_t)$成立。
:::

::: exercise exr:cms-least-dimension {level=2 compute=true}
取 $N = 100$ 个独立的标准高斯点，位于 $\mathbb{R}^{1000}$ 和 $\varepsilon = \frac15$ 中。函数 `Keeps` 将这些点投影到随机子空间。对于列表中的每一维 $m$，它返回满足 @eq:cms-distances 的投影所占的比例。

1. 找出（在 $20$ 步骤以内）使得至少一半的投影保持所有距离的最小 $m$。同时找出使得几乎所有的投影都保持所有距离的最小 $m$。
2. 将结果与@ex:cms-million的$24 \varepsilon^{-2} \log N$界进行比较。
3. 一个投影的相对误差与标准差接近$\sqrt{(1 - m/n)/(2m)}$。利用此值和@prop:sgv-maximum来预测第1部分的$m$。
:::

::: exercise exr:cms-lean-direction {level=2 lean=true}
在Lean中证明映射$x \mapsto x/\lvert x \rvert$在开单位球外是$1$-Lipschitz的。有用的名称是`norm_sub_sq_real`、`real_inner_smul_left`、`real_inner_smul_right`、`real_inner_le_norm`和`norm_smul`。

```lean
open scoped RealInnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {x y : E}
    (hx : 1 ≤ ‖x‖) (hy : 1 ≤ ‖y‖) :
    ‖‖x‖⁻¹ • x - ‖y‖⁻¹ • y‖ ≤ ‖x - y‖ := by
  sorry
```
:::

## 讨论一下

- **教一位同学。** 解释为什么在$1{,}000$维球面上，几乎所有的点都靠近赤道，尽管每个点都远离某些赤道。
- **讨论。** 搜索引擎用$1{,}000$个数来描述每张图片。这些数不是高斯向量。本章的哪些方法仍然适用？你会先检查什么？
- **项目。** 取一张至少有$500$列的实数数据表。把它的行投影到$m = 20$、$50$和$200$维，并与@fig:cms-projection比较距离之比。
