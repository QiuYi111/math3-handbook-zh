---
title: Julia 集的性质
---

这些例子表明，$J_c$包含了所有有趣的动力学行为，并且是一个很大的集合。本节用一条关于$f$如何移动圆盘的引理，以及多项式导数的界，证明这一图景的第一部分。

::: definition def:jul-completely-invariant (完全不变集)
如果$f^{-1}(E) = E$，则集合$E \subseteq \mathbb{C}$在$f$下是**完全不变的**。
:::

由于$f$将$\mathbb{C}$映射到$\mathbb{C}$，该条件也给出$f(E) = f(f^{-1}(E)) = E$。因此$z \in E$当且仅当$f(z) \in E$：轨道不会向前或向后进入或离开$E$。

::: lemma lem:jul-open (根的变化很小)
设$f(z_0) = w_0$和$|w - w_0| < \varepsilon^2$。则存在某个$z$满足$f(z) = w$，且有$|z - z_0| < \varepsilon$。因此$f$把开集映为开集。
:::

::: proof
设$z_1, z_2$为$z^2 = w - c$的根，因此有$z^2 - (w - c) = (z - z_1)(z - z_2)$。在$z = z_0$处，此式表示为
$$ (z_0 - z_1)(z_0 - z_2) = z_0^2 + c - w = w_0 - w . $$
两个距离的乘积小于 $\varepsilon^2$，所以其中一个距离小于 $\varepsilon$。若 $U$ 是开集且 $z_0 \in U$，则选取 $\varepsilon$，使得以 $z_0$ 为中心、半径为 $\varepsilon$ 的圆盘位于 $U$ 中。那么以 $w_0$ 为中心、半径为 $\varepsilon^2$ 的圆盘位于 $f(U)$ 中。
:::

::: theorem thm:jul-invariant (不变性)
集合$K_c$、$\operatorname{int} K_c$、$J_c$和$A(\infty)$在$f_c$作用下完全不变。
:::

::: proof
$z$ 的轨道有界当且仅当 $f(z)$ 的轨道有界，因此 $f^{-1}(K_c) = K_c$成立，且$A(\infty)$的补集也是完全不变的。集合 $f^{-1}(\operatorname{int} K_c)$ 是开集，因为 $f$ 连续，且它包含于 $f^{-1}(K_c) = K_c$ 中。所以它包含于 $\operatorname{int} K_c$ 中。反之，由 @lem:jul-open 可知 $f(\operatorname{int} K_c)$ 是开集，且它包含于 $f(K_c) = K_c$ 中，因此它包含于 $\operatorname{int} K_c$ 中，这意味着 $\operatorname{int} K_c \subseteq f^{-1}(\operatorname{int} K_c)$。最后，$J_c = K_c \setminus \operatorname{int} K_c$，而原像保持集合的差。
:::

所以$f$把$J_c$映到自身，且$J_c$上的每一点，其原像都在$J_c$中。下一个引理是本章在最后一节之前用到的唯一分析工具。它用圆上的取值来估计导数的上界。

::: lemma lem:jul-coefficient (系数界)
设$P$为一个多项式，设$|P(z)| \le M$在圆$|z - z_0| = r$上成立。则$|P'(z_0)| \le M/r$。
:::

::: proof
写出$P(z_0 + u) = \sum_{k=0}^{d} a_k u^k$，使得$a_1 = P'(z_0)$。由于$\int_0^{2\pi} e^{imt}\,dt$是$2\pi$的$m = 0$，且对其他每一个整数$0$都是$m$。
$$ \frac{1}{2\pi} \int_0^{2\pi} P(z_0 + re^{it})\, e^{-it}\, dt = \sum_{k=0}^{d} a_k r^k \frac{1}{2\pi}\int_0^{2\pi} e^{i(k - 1)t}\, dt = a_1 r . $$
复函数的积分的模至多等于其模的积分，此处至多为$2\pi M$。所以$|a_1| r \le M$。
:::

::: proposition prop:jul-repelling (排斥周期点在Julia集内)
$f_c$的每个排斥周期点都在$J_c$中，每个吸引周期点都在$\operatorname{int} K_c$中。
:::

::: proof
第二个结论见@sec:jul-basins。设$z_0$具有周期$n$和乘数$\lambda$，且满足$|\lambda| > 1$。其轨道有界，因此$z_0 \in K_c$。假设$z_0 \in \operatorname{int} K_c$，其中以$z_0$为中心、半径为$r$的闭圆盘包含于$K_c$中。对每一个$m$，多项式$P = f^{nm}$将该圆盘映射到$K_c \subseteq D_R$内，因此在圆周上成立$|P| \le R$。由链式法则得$P'(z_0) = \lambda^m$，而@lem:jul-coefficient给出对所有$m$成立的$|\lambda|^m \le R/r$。当$m$足够大时，此式不成立，故$z_0 \notin \operatorname{int} K_c$，即$z_0 \in J_c$。
:::

该命题把百合花的固定点$(1 \mp \sqrt5)/2$以及兔子的固定点$\alpha$、$\beta$都放在$J_c$中，如图所示。对每个$c$，都有一个固定点从一开始就在$J_c$中。设$\beta = \frac12 + \sqrt{\frac14 - c}$，其中平方根取非负实部。则$\operatorname{Re}(2\beta) \ge 1$，因此乘数$2\beta$满足$|2\beta| \ge 1$，仅当$\sqrt{1/4 - c} = 0$时取等号。对$c \ne 1/4$，点$\beta$是排斥的，并且在$J_c$中。

## Julia 集的大小是多少？

首先，$J_c$没有内点，因为$J_c$中含有的开圆盘会在$K_c$中，从而在$\operatorname{int} K_c$中。其次，$K_c$没有空洞：盆域$A(\infty)$是连通的。若$W$是$A(\infty)$的一个有界连通分支，则$\partial W \subseteq K_c$，因此对所有的$n$，$|f^n| \le R$在$\partial W$上成立。多项式在有界开集的闭包上取到最大模的位置在边界上（@exr:jul-full），所以$|f^n| \le R$在$W$上成立，于是$W \subseteq K_c$，这是不成立的。对$c = 0$，这两个事实可以同时看出：$J_0$是一个没有内点的圆，而单位闭圆盘的外部是连通的。圆环不可能是填充Julia集，因为它的空洞会是$A(\infty)$的一个有界部分。

$J_c$是一个无限集合。假设一个有限集合$E$包含$|E|$个点，并且是完全不变的。每个$w \ne c$有两个原像，而$c$只有$0$个原像，因此当$c \in E$成立时，$f^{-1}(E)$有$2|E| - 1$个点，否则有$2|E|$个点。由于$f^{-1}(E) = E$，这迫使$|E| = 1$和$E = \{c\}$具有$f^{-1}(c) = \{c\}$个点，所以$c = 0$和$E = \{0\}$成立。但$J_0$是单位圆。因此$J_c$非空且完全不变，且不是$\{0\}$，是一个无限集合。

事实上还有更多结论。茱莉亚和法图对每个$c$证明了以下三个事实 [@milnor2006]。本章最后一节证明了前两个。

1. $J_c$没有孤立点。
2. 对于每一个$z \in J_c$，其逆轨道$\bigcup_{n} f^{-n}(z)$在$J_c$中是稠密的。
3. $J_c$是排斥周期点集合的闭包。

事实2给出了在$J_c$中作图的另一种方法。从一个属于$J_c$的点开始，例如排斥点$\beta$，随机选择一个反函数分支$z \mapsto \pm\sqrt{z - c}$。由@thm:jul-invariant，所有点都留在$J_c$中，并且以概率$1$接近它的每一点。这些分支是$f$的逆，所以$f$排斥的地方它们会收缩，舍入误差会逐渐消失。

::: algorithm alg:jul-inverse (反迭代)
1. 输入：参数$c$，点$z_0 \in J_c$，计数$n$，以及要丢弃的步数$s$
2. $z \leftarrow z_0$
3. 重复$n + s$次：$z \leftarrow \sqrt{z - c}$；以概率$\frac12$执行$z \leftarrow -z$；在最初的$s$步之后，记录$z$
4. 返回记录的$n$个点
:::

Go 包中的函数`Inverse`使用`math/rand/v2`的生成器来实现这一算法。

```go file=examples/N10/julia/julia.go region=inverse
out := make([]complex128, 0, n)
z := z0
for k := 0; k < n+skip; k++ {
    z = cmplx.Sqrt(z - c)
    if rng.IntN(2) == 1 {
        z = -z
    }
    if k >= skip {
        out = append(out, z)
    }
}
```

::: pitfall pit:jul-inverse-start
从$J_c$出发的逆迭代仍然可行，但它最初的几个点是错的。除$c = 0$的例外点$0$外，任何点的后向轨道都聚到$J_c$上；然而，若从吸引循环的吸引域出发，最初的点会落在该吸引域中，远离$J_c$。对兔子来说，从$0$出发得到$\pm\sqrt{-c}$，它们位于$\operatorname{int} K_c$中。这就是为什么算法要舍弃最初$s$步，也是为什么从位于$J_c$中的$\beta$出发更稳妥。
:::

@fig:jul-inverse展示了兔子的方法。以$10^3$个点为基准，轮廓已大致呈现，但分布不均：点集中在耳朵尖端，很少到达$K_c$各部分相接之处。以$10^5$个点为基准，轮廓几乎完整。分布不均并非生成器的缺陷。长期来看，记录的点在$J_c$上遵循固定的分布规律，且对$K_c$各部分之间的狭窄区域赋予的权重很小。对于$c = -2$，其分布可以精确求得。用$z = 2\cos t$表示$t \in [0, \pi]$。两条分支分别向$2\cos t$和$2\cos(t/2)$延伸，再向$-2\cos(t/2) = 2\cos(\pi - t/2)$延伸，角度上它们是$t \mapsto t/2$与$t \mapsto \pi - t/2$。每条分支将长度减半，其像$[0, \pi/2]$和$[\pi/2, \pi]$可铺满$[0, \pi]$。因此，若$t$在$[0, \pi]$上均匀分布，则经过一次随机步长后仍保持均匀。点$2\cos t$在$(-2, 2)$上的密度为$1/(\pi\sqrt{4 - z^2})$，即为@eq:erg-logistic-density经$z = 2 - 4x$平移后的密度$\rho$。该密度在靠近尖端$\pm 2$处最大，正如@fig:jul-inverse中尖端处的聚集现象所表明的那样。

::: figure fig:jul-inverse {fig=n10-jul-inverse panels=3 width=1.0}
逆迭代用于兔子情形，从$\beta$开始，丢弃$20$步后分别有$10^3$、$10^4$和$10^5$个点。每个小图标出$150 \times 128$网格中点所到过的格子，背景为浅色绘制的$K_c$。点聚集在尖端处，最后才到达狭窄处。
:::

两种方法互为补充：逃逸时间法绘制$K_c$并需要一个网格，而逆迭代法直接绘制$J_c$，仅需其中的一个起始点。

::: check chk:jul-properties
1. 证明$\{-1, 0\}$对$c = -1$不是完全不变的；另外证明$\{0\}$对$c = 0$是完全不变的。
2. 把@lem:jul-coefficient用于$|z| = r$上的$P(z) = z^d$，中心取$z_0 = 0$。这个界是否是最优的？
3. 对$c = -2$，逆迭代从哪个点开始，为什么它的所有点都位于$[-2, 2]$中？
:::
