---
title: 练习
---

::: exercise exr:chad-which {level=1}
哪些流形$S^3$、$T^3$和$\mathbb{R}P^3$具有$K \le 0$对应的度量？哪些具有$K < 0$对应的度量？
:::

::: exercise exr:chad-hinge {level=1}
两条长度为$2$的边在$\mathbb{H}^2$处形成直角。求第三条边，保留四位数字，并与平面进行比较。
:::

::: exercise exr:chad-mobius {level=1}
行向量为$(2, 1)$和$(1, 1)$的矩阵作用于上半平面时，通过$\varphi(z) = \frac{2z + 1}{z + 1}$实现变换。求其轴及最小位移。验证点$i$的位移。
:::

::: exercise exr:chad-plane-rays {level=1}
1. 证明$\mathbb{R}^n$中的射线$t \mapsto x + tu$和$t \mapsto x' + tu'$为渐近线，当且仅当$u = u'$。
2. 在上半平面中设$c_0(t) = ie^t$，$c_1(t) = 1 + ie^t$。计算$d(c_0(t), c_1(t))$。当$t \ge 0$时它有界吗？当$t \le 0$时呢？
:::

::: exercise exr:chad-sphere-square {level=2}
设 $p \in S^2$，$r = d(p, \cdot)$ 和 $f = \frac{1}{2} r^2$。求 $\operatorname{Hess} f$ 在 $0 < r < \pi$ 下的特征值。在哪些以 $p$ 为中心的球内，$\operatorname{Hess} f \ge 0$ 成立？对于哪些 $r$，它至少是度量？
:::

::: exercise exr:chad-product {level=2}
证明两个哈达玛流形的乘积也是哈达玛流形。证明：因子维数为正的乘积度量永远不具有$K < 0$。
:::

::: exercise exr:chad-ideal {level=2}
设$\alpha(a)$为$\mathbb{H}^2$中三边长为$a$的三角形的角。证明$\tan^2 \frac{\alpha(a)}{2} = \frac{1}{1 + 2\cosh a}$。求当$a \to 0$和$a \to \infty$时三角和的极限，以及当$a \to \infty$时面积的极限。
:::

::: exercise exr:chad-no-closed {level=2}
1. 证明哈达玛流形没有闭合测地线。
2. 设$f \colon \mathbb{R} \to (0, \infty)$为光滑的。证明当$f' > 0$成立时，$dr^2 + f(r)^2 d\theta^2$在$\mathbb{R} \times S^1$上不存在闭合测地线。证明当$f = \cosh$成立时，圆$r = 0$是唯一的（至多相差参数）。
:::

::: exercise exr:chad-finite-motions {level=2}
1. 证明$\mathbb{R}^n$的有限等距变换群有不动点。分别用轨道的中心和平均值各给出一个证明。
2. 求集合$\{0, \frac{1}{4}, 1\}$在$\mathbb{R}$中的中心及平均值。
:::

::: exercise exr:chad-projection {level=3}
设$C \subseteq H$为闭合、凸且非空。证明$d(\pi_C(x), \pi_C(y)) \le d(x, y)$对所有$x, y \in H$成立。
:::

::: exercise exr:chad-quadrilateral {level=3}
设$x_1, x_2, x_3, x_4 \in H$，其中任意三条点不共一条测地线。$x_i$处的角是其两个邻点在循环顺序下的两条测地线之间的夹角。证明四个角的和至多为$2\pi$。当取等时，存在一个平面中的凸四边形$Q$，以及一个映射$\Phi \colon Q \to H$，满足$d(\Phi(u), \Phi(v)) = |u - v|$，将顶点映射到点$x_i$。
:::

::: exercise exr:chad-centre-trivial {level=3}
设$M$是维数为$n \ge 2$、紧致连通、且满足$K < 0$的流形。证明：与$\pi_1(M)$中所有元素都可交换的只有恒等变换。
:::

::: exercise exr:chad-normal {level=3}
设$M$如@exr:chad-centre-trivial所述。证明$\pi_1(M)$的每一个正规阿贝尔子群都是平凡的。
:::

::: exercise exr:chad-join {level=3}
设$H$是满足$K \le -1$的哈达玛流形。

1. 证明对于如@thm:chad-cosine所示的三角形，有$\cosh c \ge \cosh a \cosh b - \sinh a \sinh b \cos \gamma$。
2. 设$\sigma$和$\rho$是从$p$出发的两条射线，夹角为$\theta > 0$。证明对于每一个$s > 0$，点$p$到连接$\sigma(s)$与$\rho(s)$的测地线的距离$h$满足$\tanh h \le \cos \frac{\theta}{2}$。
3. 设$\xi, \eta \in H(\infty)$不同。证明存在一条单位速度的测地线$c \colon \mathbb{R} \to H$，使得当$t \to \infty$时$c(t) \to \xi$，当$t \to -\infty$时$c(t) \to \eta$。这意味着它的两半分别是这两类中的射线。证明$c$在参数平移的意义下唯一。
:::

::: exercise exr:chad-byers {level=4 source=byers1970}
设$M$为紧致且连通，具有$K < 0$。证明$\pi_1(M)$中每个含多个元素的可解子群都是无限循环群。
:::

::: exercise exr:chad-milnor {level=4 source=milnor1968}
设$M$是维数为$n \ge 2$、紧致连通、且满足$K < 0$的流形。设$p$是万有覆叠$H$中的一点，$N(r)$是满足$d(p, \gamma p) \le r$的覆叠变换$\gamma$的个数。

1. 证明对所有$r \ge 0$，存在$C, \lambda > 0$满足$N(r) \ge Ce^{\lambda r}$。
2. 设$S$是$\pi_1(M)$的一个有限生成集。证明：由$S \cup S^{-1}$中的至多$k$个因子相乘得到的元素个数，至少以$k$为底呈指数增长。
:::

::: exercise exr:chad-hundred-centres {level=2 compute=true}
取$100$组随机点，每组十个点，都在$\mathbb{H}^2$中，且到一个固定点的距离不超过$2$。用包中的函数`Ball`计算每组点的中心。

1. 这些球中有多少个被两点固定？`Ball`需要几轮？
2. @alg:chad-centre需要多少步才能使到中心的距离保持在$0.01$以内？并与@prop:chad-rate所需的步数比较。
:::

::: exercise exr:chad-lean {level=2 lean=true}
设$m$为内积空间中$x$和$y$的中点。在 Lean 中证明@eq:chad-cat0在$t = \frac{1}{2}$时的等号情形。

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  sorry
```
:::
