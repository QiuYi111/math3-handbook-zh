---
title: 练习
---

::: exercise exr:chf-die {level=1}
设$X$为一颗均匀骰子的点数，在$\{1, \ldots, 6\}$上均匀分布。

1. 把$\varphi_X(t)$写成求和形式，并在$e^{it} \ne 1$时写成分数形式。
2. 计算$\varphi_X(\pi)$和$\varphi_X(2\pi)$，并解释第二个值。
3. 利用@thm:chf-moments，由$\varphi_X'(0)$求$\mathbb{E} X$。
:::

::: exercise exr:chf-poisson-sum {level=1}
设$X$和$Y$相互独立，且服从泊松分布，其均值分别为$\lambda$和$\kappa$。

1. 证明$X + Y$服从参数为$\lambda + \kappa$的泊松分布。
2. 求$X - Y$的特征函数。$X - Y$服从泊松分布吗？
:::

::: exercise exr:chf-conjugate {level=1}
设$X$和$X'$独立同分布，特征函数为$\varphi$。

1. 证明$X - X'$的特征函数为$\lvert \varphi \rvert^2$，它是实数且不小于$0$。
2. 设$X$服从参数为$p$的伯努利分布，证明$\lvert \varphi(t) \rvert^2 = 1 - 2p(1 - p)(1 - \cos t)$，并直接求出$X - X'$的分布。
:::

::: exercise exr:chf-normal-series {level=2}
设$Z$为标准正态变量。

1. 把$e^{-t^2/2}$展开为$t$的幂级数。
2. 利用@thm:chf-moments证明：对$k \ge 0$，$\mathbb{E} Z^{2k} = \frac{(2k)!}{2^k k!}$和$\mathbb{E} Z^{2k+1} = 0$成立。对$k = 1, 2, 3$检验值$1$、$3$和$15$。
:::

::: exercise exr:chf-symmetric {level=2}
1. 证明$\varphi_X$为实数当且仅当$X$与$-X$具有相同的分布，并且此时$\varphi_X(t) = \mathbb{E}[\cos tX]$成立。
2. 找出$\{-1, 0, 1\}$上所有具有实特征函数的分布，并写出其特征函数。
:::

::: exercise exr:chf-gamma {level=2}
设$r \ge 1$为整数且$\lambda > 0$，设$X$为$r$个独立指数变量之和，每个的速率为$\lambda$。

1. 证明$\varphi_X(t) = \big(\lambda / (\lambda - it)\big)^r$。
2. 利用@thm:chf-moments证明$\mathbb{E} X = r/\lambda$和$\mathbb{E} X^2 = r(r + 1)/\lambda^2$。
:::

::: exercise exr:chf-cauchy-stable {level=2}
设$X_1, \ldots, X_n$独立且服从标准柯西分布，设$a_1, \ldots, a_n > 0$。

1. 证明$a_1 X_1 + \cdots + a_n X_n$服从$(a_1 + \cdots + a_n) X_1$的分布。
2. 由此推出：对任意$n$，均值$(X_1 + \cdots + X_n)/n$服从标准柯西分布，并解释@ex:slaw-cauchy-means。
:::

::: exercise exr:chf-lattice {level=2}
设$t_0 \ne 0$。证明$\lvert \varphi_X(t_0) \rvert = 1$当且仅当存在实数$a$，使得$X \in a + \frac{2\pi}{t_0} \mathbb{Z}$几乎必然成立。利用$\varphi_X(t_0) = e^{i\theta}$和$1 - \cos(t_0 X - \theta)$的期望。
:::

::: exercise exr:chf-not-cf {level=2}
假设@exr:chf-second-derivative成立。证明$g(t) = e^{-t^4}$不是特征函数，尽管$g$连续，且$g(0) = 1$和$0 < g \le 1$成立。先求$g''(0)$。
:::

::: exercise exr:chf-atoms-sum {level=3}
设$X$服从分布$\mu$，特征函数为$\varphi$。

1. 利用@exr:chf-conjugate和@prop:chf-atoms证明
$$ \sum_{a} \mu(\{a\})^2 = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} \lvert \varphi(t) \rvert^2 \, dt , $$
其中求和遍历$\mu$的原子。
2. 由此推出：$\mu$没有原子当且仅当极限为$0$。对@exr:chf-conjugate的伯努利分布和标准正态分布检验这一点。
:::

::: exercise exr:chf-levy-uniform {level=3}
设$\mu_n \Rightarrow \mu$是$\mathbb{R}$上的测度，特征函数为$\varphi_n$和$\varphi$。证明在每个区间$[-K, K]$上一致地有$\varphi_n \to \varphi$。

1. 证明：对$a > 0$，$\lvert \varphi_n(t) - \varphi_n(s) \rvert \le a \lvert t - s \rvert + 2 \mu_n(\{ \lvert x \rvert > a \})$。
2. 利用序列的紧性（@thm:wconv-prokhorov的第2部分）和$[-K, K]$上的有限网格。
:::

::: exercise exr:chf-mgf-moments {level=3}
设$X$的所有矩都有限，且$m_k = \mathbb{E} \lvert X \rvert^k$，并假设对一切$k$有$m_k / k! \le C h^{-k}$，其中$C$和$h > 0$为常数。

1. 对$x = yX$应用@prop:chf-taylor-bound，乘以$e^{it_0 X}$并取均值，证明对$\lvert y \rvert < h$有$\varphi_X(t_0 + y) = \sum_k \varphi_X^{(k)}(t_0) y^k / k!$。
2. 仿照@prop:chf-mgf-uniqueness，推出：任何满足对一切$k$都有$\mathbb{E} Y^k = \mathbb{E} X^k$的$Y$，都服从$X$的分布。
3. 检验标准正态分布的条件，并说明该条件对对数正态分布@ex:chf-lognormal-twins不成立。
:::

::: exercise exr:chf-polya-general {level=3}
波利亚准则。设$g$是偶连续函数，满足$g(0) = 1$，在$[0, \infty)$上凸且非增，且当$t \to \infty$时$g(t) \to 0$。

1. 先假设$g$在每个区间$[s_{j-1}, s_j]$上是线性的，其中$0 = s_0 < s_1 < \cdots < s_m$，且在$[s_m, \infty)$上为$0$。设$c_j \ge 0$为斜率在$s_j$处的增量。证明$g(t) = \sum_j c_j s_j (1 - \lvert t \rvert / s_j)_+$以及$\sum_j c_j s_j = 1$。
2. 对一般的$g$，设$g_m$是这样的函数：在点$k/m$（$0 \le k \le m^2$）处与$g$相等，点与点之间是线性的，然后按最后的斜率延伸，直到达到$0$。证明$g_m$如第1部分那样成立，并且在每一点$g_m \to g$。
3. 由@prop:chf-polya和@thm:chf-levy-continuity推出$g$是特征函数。将此用于$e^{-\lvert t \rvert^a}$，其中$0 < a \le 1$。
:::

::: exercise exr:chf-second-derivative {level=3}
假设函数$\varphi_X$在$0$处二阶可导。

1. 证明$\frac{2 - \varphi(h) - \varphi(-h)}{h^2} = \mathbb{E}\Big[ \frac{2(1 - \cos hX)}{h^2} \Big]$，并且当$h \to 0$时它趋于$-\varphi''(0)$。
2. 用法图引理（@thm:mct-fatou）证明$\mathbb{E} X^2 \le -\varphi''(0) < \infty$，然后证明$\mathbb{E} X^2 = -\varphi''(0)$。
:::

::: exercise exr:chf-levy-1925 {level=4 source=levy1925}
阅读莱维1925年的书中关于特征函数的一章。找出他的反演公式和他形式的连续性定理。他要求极限在$0$处连续，还是要求在$0$附近一致收敛？与@thm:chf-inversion和@thm:chf-levy-continuity比较，并说明哪个版本更强。
:::

::: exercise exr:chf-cramer-wold-1936 {level=4 source=cramerwold1936}
阅读克拉默和沃尔德1936年的论文。找出现在称为克拉默-沃尔德方法的陈述，以及促使他们提出它的问题。把他们的证明与使用紧性和@thm:wconv-prokhorov的@thm:chf-cramer-wold的证明作比较。
:::

::: exercise exr:chf-three-uniforms {level=2 compute=true}
设$U_1$、$U_2$和$U_3$相互独立，且在$[0, 1]$上均匀分布。

1. 证明$U_1 + U_2 + U_3$的密度是分段二次的：在$[0, 1]$上为$x^2/2$，在$[1, 2]$上为$(-2x^2 + 6x - 3)/2$，在$[2, 3]$上为$(3 - x)^2/2$。
2. 利用@alg:chf-inversion和$\varphi(t) = \big((e^{it} - 1)/(it)\big)^3$，对$T = 5$、$20$和$100$计算该密度在$[-0.5, 3.5]$上的最大误差。
3. 证明截断误差至多为$4/(\pi T^2)$，并把误差与@sec:chf-inversion开头例子中的作比较。为什么它们下降得更快？
:::

::: exercise exr:chf-lean {level=2 lean=true}
在 Mathlib 中，`MeasureTheory.charFun μ t`是实内积空间上测度$\mu$的特征函数$\int e^{i \langle x, t \rangle} \, d\mu(x)$。证明@prop:chf-basic的第1部分：对$\mathbb{R}$上的概率，有$\varphi(0) = 1$和$\lvert \varphi(t) \rvert \le 1$。查找引理`charFun_zero`和`norm_charFun_le_one`。

```lean
open MeasureTheory

example (μ : Measure ℝ) [IsProbabilityMeasure μ] (t : ℝ) :
    charFun μ 0 = 1 ∧ ‖charFun μ t‖ ≤ 1 := by
  sorry
```
:::
