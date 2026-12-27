---
title: 索伯列夫不等式
---

沿坐标轴$i$方向的导数控制着每条平行于该轴的直线上的$u$。对于$u \in C_c^1(\mathbb{R}^n)$和$x \in \mathbb{R}^n$，从左侧和右侧积分分别得到
$$ 2 |u(x)| \le \int_{-\infty}^\infty |\partial_i u| \, dx_i , \qquad i = 1, \dots, n . $$ {#eq:esm-lines}
右边与$x_i$无关。因此$|u|$有$n$个界，每个界都忽略一个坐标。下一个引理说明如何把这些界结合起来。

## 体积与影子

对于$x \in \mathbb{R}^n$，设$\hat x_i \in \mathbb{R}^{n-1}$是把点$x$去掉坐标$x_i$后得到的点。

::: lemma lem:esm-loomis-whitney (Loomis-Whitney 不等式)
设$n \ge 2$，并设$f_1, \dots, f_n \colon \mathbb{R}^{n-1} \to [0, \infty]$可测。约定$0 \cdot \infty = 0$，
$$ \int_{\mathbb{R}^n} \prod_{i=1}^n f_i(\hat x_i) \, dx \le \prod_{i=1}^n \Big( \int_{\mathbb{R}^{n-1}} f_i^{\,n-1} \, dy \Big)^{1/(n-1)} . $$ {#eq:esm-loomis-whitney}
这是**洛米斯-怀特尼不等式**。
:::

::: proof
我们对$n$用归纳法。当$n = 2$时，由托内利定理，两边都等于$\int f_1 \, dy \int f_2 \, dy$。

*从$n$到$n + 1$的步骤。* 我们固定最后一个坐标$t = x_{n+1}$，对$n$使用引理，然后在$t$上积分。写成$x = (x', t)$，其中$x' \in \mathbb{R}^n$。那么$f_{n+1}$是$x'$的函数，并且对于$i \le n$，函数$f_i(\hat x_i)$依赖于$\hat x'_i$和$t$。令$F(t)$为这个乘积在$x' \in \mathbb{R}^n$上的积分。由霍尔德不等式，取指数$n$和$n' = \frac{n}{n-1}$，
$$ F(t) \le \lVert f_{n+1} \rVert_{L^n(\mathbb{R}^n)} \Big( \int_{\mathbb{R}^n} \prod_{i=1}^n f_i(\hat x'_i, t)^{n'} \, dx' \Big)^{1/n'} . $$
用于$n$的引理和函数$f_i(\cdot, t)^{n'}$适用于最后一个积分。由于$n' (n - 1) = n$和$\frac{1}{n'} \cdot \frac{1}{n-1} = \frac1n$，结果是
$$ F(t) \le \lVert f_{n+1} \rVert_{L^n(\mathbb{R}^n)} \prod_{i=1}^n h_i(t)^{1/n} , \qquad h_i(t) = \int_{\mathbb{R}^{n-1}} f_i(y, t)^n \, dy . $$
现在对$t$积分。对于$n$个因子、每个因子的指数为$n$的霍尔德不等式，可由两因子情形归纳得到，它给出
$$ \int_{\mathbb{R}} \prod_{i=1}^n h_i^{1/n} \, dt \le \prod_{i=1}^n \Big( \int_{\mathbb{R}} h_i \, dt \Big)^{1/n} = \prod_{i=1}^n \lVert f_i \rVert_{L^n(\mathbb{R}^n)} . $$
这是$n + 1$时的@eq:esm-loomis-whitney。
:::

这个引理在几何中有意义。设$E \subset \mathbb{R}^n$是开的有界区域，设$E_i$是它在方向$i$上的*影子*，即所有满足$x \in E$的$\hat x_i$组成的集合。若$f_i$在$E_i$上取$1$，在其他地方取$0$，则该乘积在$E$上至少为$1$。所以
$$ |E|^{n-1} \le |E_1| \, |E_2| \cdots |E_n| . $$ {#eq:esm-shadows}
影子较小的物体体积也小，如@fig:esm-loomis-whitney所示。

::: figure fig:esm-loomis-whitney {fig=n11-esm-loomis-whitney width=0.75}
由四个单位立方体组成的物体$E$位于$\mathbb{R}^3$中，以及它在墙面和地板上的三个影子。每个影子的面积为$3$。@eq:esm-shadows给出$4^2 = 16 \le 3 \cdot 3 \cdot 3 = 27$。
:::

## 不等式

::: theorem thm:esm-sobolev (Gagliardo-Nirenberg-Sobolev 不等式)
设$n \ge 2$和$1 \le p < n$。每个$u \in W^{1,p}(\mathbb{R}^n)$都在$L^{p^*}(\mathbb{R}^n)$中，且
$$ \lVert u \rVert_{L^{p^*}(\mathbb{R}^n)} \le K_{n,p} \, \lVert \nabla u \rVert_{L^p(\mathbb{R}^n)} , \qquad K_{n,p} = \frac{1}{2 \sqrt n} \cdot \frac{p (n - 1)}{n - p} . $$ {#eq:esm-sobolev}
这是**Gagliardo-Nirenberg-Sobolev 不等式**。
:::

::: proof
思路：当$p = 1$且$u \in C_c^1(\mathbb{R}^n)$时，引理把两个界@eq:esm-lines联系起来。当$p > 1$时，我们对$|u|$的一个幂应用$p = 1$的情形。然后取极限。

$p = 1$、$u \in C_c^1(\mathbb{R}^n)$的情形。这里$1^* = \frac{n}{n-1}$。令$g_i(\hat x_i) = \frac12 \int_{\mathbb{R}} |\partial_i u| \, dx_i$。由@eq:esm-lines$|u|^n \le \prod_i g_i$，所以$|u|^{n/(n-1)} \le \prod_i g_i^{1/(n-1)}$。具有$f_i = g_i^{1/(n-1)}$的引理给出
$$ \int_{\mathbb{R}^n} |u|^{n/(n-1)} \, dx \le \prod_{i=1}^n \Big( \int_{\mathbb{R}^{n-1}} g_i \, dy \Big)^{1/(n-1)} = \prod_{i=1}^n \Big( \frac12 \lVert \partial_i u \rVert_{L^1} \Big)^{1/(n-1)} . $$
我们把它提升到$\frac{n-1}{n}$次幂。几何平均不超过算术平均，且$\sum_i |\partial_i u| \le \sqrt n \, |\nabla u|$。所以
$$ \lVert u \rVert_{L^{n/(n-1)}} \le \frac12 \prod_{i=1}^n \lVert \partial_i u \rVert_{L^1}^{1/n} \le \frac{1}{2n} \sum_{i=1}^n \lVert \partial_i u \rVert_{L^1} \le \frac{1}{2 \sqrt n} \, \lVert \nabla u \rVert_{L^1} . $$

*$1 < p < n$、$u \in C_c^\infty(\mathbb{R}^n)$、$u \ne 0$的情形。* 令$s = \frac{p(n-1)}{n-p}$。则$s > 1$，所以$|t|^s$属于$C^1$类，且$v = |u|^s$属于$C_c^1(\mathbb{R}^n)$，满足$|\nabla v| = s |u|^{s-1} |\nabla u|$。对$v$用第一种情形，再用霍尔德不等式，得到
$$ \Big( \int |u|^{sn/(n-1)} \, dx \Big)^{(n-1)/n} \le \frac{s}{2 \sqrt n} \int |u|^{s-1} |\nabla u| \, dx \le \frac{s}{2 \sqrt n} \Big( \int |u|^{(s-1) p'} \, dx \Big)^{1/p'} \lVert \nabla u \rVert_{L^p} . $$
我们选$s$，使$|u|$的两个幂次都是$p^*$。确实有$\frac{sn}{n-1} = \frac{np}{n-p} = p^*$。又有$s - 1 = \frac{n(p-1)}{n-p}$，因此$(s - 1) p' = \frac{np}{n-p} = p^*$。不等式为$\lVert u \rVert_{L^{p^*}}^s \le \frac{s}{2\sqrt n} \lVert u \rVert_{L^{p^*}}^{s-1} \lVert \nabla u \rVert_{L^p}$。由于$0 < \lVert u \rVert_{L^{p^*}} < \infty$，我们可以除以它的$s - 1$次幂。

*取极限。* 设$u \in W^{1,p}(\mathbb{R}^n)$，并取测试函数$u_j \to u$属于$W^{1,p}(\mathbb{R}^n)$（@prop:esb-local-approximation）。对$u_j - u_k$的不等式表明$(u_j)$是$L^{p^*}$中的柯西列。它的一个子列在$L^{p^*}$中几乎处处收敛到其极限，也收敛到$u$，所以两个极限相同。现在在关于$u_j$的不等式中令$j \to \infty$。
:::

记住$|u|^s$这一步是关键。$u$的幂是一个新函数，而对这个新函数容易得到的不等式，正对应$u$的一个更强不等式。Trudinger 不等式（见@sec:esm-limit）和第九章的 Moser 方法都多次用到同样的想法。这个幂也说明了$p = n$时的情况：此时$s = \infty$，且当$p \to n$时，$K_{n,p}$趋于$\infty$。

常数$K_{n,p}$是显式的，但并非最优。对于$n = 3$和$p = 2$，它是$\frac{2}{\sqrt 3} = 1.155$。@sec:esm-best-constant找到了最优常数$0.427$。

## 中间指数

属于$L^a \cap L^b$的函数属于所有中间的空间。设$1 \le a < q < b \le \infty$且$\frac1q = \frac\theta a + \frac{1-\theta}{b}$，满足$0 < \theta < 1$。则
$$ \lVert u \rVert_{L^q} \le \lVert u \rVert_{L^a}^\theta \, \lVert u \rVert_{L^b}^{1-\theta} . $$ {#eq:esm-between}
对于 $b < \infty$，这是 Hölder 不等式在 $|u|^q = |u|^{\theta q} |u|^{(1-\theta) q}$ 中，指数为 $\frac{a}{\theta q}$ 和 $\frac{b}{(1-\theta) q}$ 的情形，其倒数之和为 $1$。对于 $b = \infty$，我们有 $|u|^q \le |u|^a \, \lVert u \rVert_{L^\infty}^{q-a}$ 几乎处处成立。

所以对所有$p \le q \le p^*$都有$W^{1,p}(\mathbb{R}^n) \subset L^q(\mathbb{R}^n)$，而这些正是缩放所允许的全部指数。

::: example ex:esm-h1-space (能量与质量之间)
设$n = 3$，$p = 2$，$q = 4$。由$\frac14 = \frac\theta2 + \frac{1-\theta}{6}$得$\theta = \frac14$。所以对$u \in H^1(\mathbb{R}^3)$
$$ \lVert u \rVert_{L^4} \le \lVert u \rVert_{L^2}^{1/4} \lVert u \rVert_{L^6}^{3/4} \le K_{3,2}^{3/4} \, \lVert u \rVert_{L^2}^{1/4} \lVert \nabla u \rVert_{L^2}^{3/4} . $$
在平面中，由@eq:esb-ladyzhenskaya可知，两个幂次都是$\frac12$和$\frac12$。对于纳维-斯托克斯方程，平面的这两个幂次足够强，可以证明弱解唯一；而空间的幂次则太弱，无法完成这一证明。
:::

::: check chk:esm-sobolev
在证明$p > 1$时，我们除以$\lVert u \rVert_{L^{p^*}}^{s-1}$。为什么这个数是有限的？对于常数函数$u = 1$，证明会如何失败？
:::
