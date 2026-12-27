---
title: 对数
---

在实数轴上，指数函数是一一对应的，其反函数是自然对数 $\ln$（@def:log）。复指数函数不是一一对应的，由 @thm:cps-exp-periodic可知，因此方程 $e^w = z$有多个解。对于 $z \ne 0$，将 $z = |z| e^{i\theta}$表示为具有辐角 $\theta$的 $z$。然后
$$ e^w = z \iff w = \ln |z| + i(\theta + 2\pi k) \text{ for an integer } k . $$ {#eq:cps-all-logs}
确实，$e^w = z$ 即 $e^{\operatorname{Re} w} = |z|$，而 $\operatorname{Im} w$ 是 $z$ 的一个辐角。这些数是 $z$ 的对数。它们位于一条竖直直线上，任意两个之间的距离为 $2\pi$。数 $0$ 没有对数。为了得到一个函数，我们必须为每个 $z$ 选择一个对数，并希望这个选择是连续的。

::: definition def:cps-branch-log (对数的分支)
设$U \subseteq \mathbb{C} \setminus \{0\}$为开集。在$U$上的一个**对数分支**是连续函数$L \colon U \to \mathbb{C}$，满足$e^{L(z)} = z$对所有$z \in U$成立。
:::

::: lean def:cps-branch-log
:::

## 关于分支的两个事实

::: theorem thm:cps-branches (对数的分支)
设$L$是开集$U$上对数的一个分支。

1. 函数$L$在$U$上全纯，且$L'(z) = 1/z$。
2. 若$U$是一个区域，$L_1$是$U$上的另一个分支，则对某个整数$k$有$L_1 = L + 2\pi i k$。
:::

::: proof
1. 固定$z \in U$，取充分小的$h \ne 0$，使$z + h \in U$成立。令$w = L(z)$，$w_h = L(z + h)$。则$e^{w_h} - e^{w} = h \ne 0$，所以$w_h \ne w$，且
$$ \frac{L(z + h) - L(z)}{h} = \frac{w_h - w}{e^{w_h} - e^{w}} . $$
当$h \to 0$时，由$L$的连续性得$w_h \to w$。商$(e^{w_h} - e^w)/(w_h - w)$趋于指数函数在$w$处的导数$e^w = z$，且$z \ne 0$。所以$L$的差商趋于$1/z$。
2. 函数$k(z) = (L_1(z) - L(z))/(2\pi i)$在$U$上连续。它的值是整数，因为$e^{L_1(z)} = e^{L(z)}$且@thm:cps-exp-periodic。在连通集上取整数值的连续函数是常函数（@prop:mcon-constant）。
:::

::: lean thm:cps-branches
:::

因此，一个区域上的分支由它在某一点的取值决定。

## 主对数

第一章中的主辐角$\operatorname{Arg} z \in (-\pi, \pi]$在割平面上连续，
$$ \mathbb{C}^- = \mathbb{C} \setminus (-\infty, 0] , $$
并在负实轴上跳跃$2\pi$（@def:hol-argument）。

::: definition def:cps-principal-log (主对数)
**主对数**是定义在$\mathbb{C} \setminus \{0\}$上的函数，其
$$ \operatorname{Log} z = \ln |z| + i \operatorname{Arg} z . $$ {#eq:cps-principal-log}
:::

::: lean def:cps-principal-log
:::

由 @eq:cps-all-logs、$e^{\operatorname{Log} z} = z$ 对所有 $z \ne 0$ 成立。在狭义平面上，$\operatorname{Log}$ 是连续的，因为 $\ln |z|$ 和 $\operatorname{Arg} z$ 是连续的。因此，它是 $\mathbb{C}^-$ 上的对数分支，且由 @thm:cps-branches 知，在该区域上是全纯的，其导数为 $1/z$。在正实轴上，它等于自然对数。它是 @prop:cps-exp-strip 带状区域上指数函数的逆函数：$\operatorname{Log}(e^w) = w$ 当且仅当 $-\pi < \operatorname{Im} w \le \pi$。

在负实轴上，$\operatorname{Log}$不连续：$\operatorname{Log}(-1) = i\pi$，但$-1$下方的点的对数接近$-i\pi$。

其他割法得到其他分支。对实数$\alpha$，设$\arg_\alpha z$是$z$在$(\alpha, \alpha + 2\pi]$中的辐角。则$\ln |z| + i \arg_\alpha z$是从$0$出发、角度为$\alpha$的射线以外的平面上对数的一个分支。当$\alpha = -\pi$时，它就是$\operatorname{Log}$。

## 去心平面上没有对数

@fig:cps-log-branch中，$e^{it}$的辐角随着$t$从$0$连续变化到$2\pi$而连续变化。它从$0$开始，到$2\pi$结束，尽管该点已回到$1$。连续对数必须回到它的初始值。该证明把这一图像转化为论证。

::: figure fig:cps-log-branch {fig=n5-cps-log-branch width=0.65}
单位圆上的点$e^{it}$的辐角，其中$0 \le t \le 2\pi$。它连续变化时是$t$，绕一圈后增加$2\pi = 6.283$（实线）。主辐角$\operatorname{Arg} e^{it}$（虚线）在$t = \pi$之前与它一致，之后突然下降$2\pi$。
:::

::: proposition prop:cps-no-global-log (去心平面上没有对数)
单位圆$|z| = 1$上不存在满足$e^{L(z)} = z$的连续函数$L$。特别地，$\mathbb{C} \setminus \{0\}$上不存在对数分支，任何包含单位圆的开集上也不存在。
:::

::: proof
假设$L$是一个这样的函数。对于实数$t$，数值$L(e^{it})$和$it$都是$e^{it}$的对数。由@thm:cps-exp-periodic，
$$ L(e^{it}) = it + 2\pi i \, k(t) $$
其中$k(t)$为整数。函数$k(t) = (L(e^{it}) - it)/(2\pi i)$在区间$[0, 2\pi]$上连续且取整数值，因此由@prop:mcon-constant知它是常函数。但$e^{i \cdot 0} = e^{2\pi i}$，所以$L(e^{i \cdot 0}) = L(e^{2\pi i})$，即$2\pi i \, k(0) = 2\pi i + 2\pi i \, k(2\pi)$。由此得$k(0) = 1 + k(2\pi)$，矛盾。
:::

::: lean prop:cps-no-global-log
:::

第三章证明：在不含$0$的每个无洞区域上，都存在一个分支。

## $\operatorname{Log}(1 + z)$的级数

N1 中的实数级数$\ln(1 + x)$可推广到单位圆盘。

::: proposition prop:cps-log-series (对数级数)
对于$|z| < 1$，
$$ \operatorname{Log}(1 + z) = \sum_{n=1}^{\infty} \frac{(-1)^{n+1} z^n}{n} = z - \frac{z^2}{2} + \frac{z^3}{3} - \cdots . $$ {#eq:cps-log-series}
:::

::: proof
这个级数的收敛半径是$1$。设其和为$g(z)$。由@thm:cps-holomorphic，
$$ g'(z) = \sum_{n=1}^{\infty} (-1)^{n+1} z^{n-1} = \frac{1}{1 + z} . $$
设圆盘上$h(z) = (1 + z) e^{-g(z)}$。则$h'(z) = e^{-g(z)} - (1 + z) g'(z) e^{-g(z)} = 0$。在区域上导数为$0$的函数是常函数（@thm:hol-zero-derivative），所以$h(z) = h(0) = 1$，且$e^{g(z)} = 1 + z$。因此$g(z)$是$1 + z$在圆盘上的一个对数分支。

当$|z| < 1$时，点$1 + z$在割平面内，所以$\operatorname{Log}(1 + z)$是另一个这样的分支。两者在$z = 0$处都为零，故由@thm:cps-branches知它们相等。
:::

::: lean prop:cps-log-series
:::

用$-z$代替$z$，命题给出：对$|z| < 1$有$-\operatorname{Log}(1 - z) = \sum_{n \ge 1} z^n/n$。

::: pitfall pit:cps-log-identities
数$\operatorname{Log} z + \operatorname{Log} w$是$zw$的对数，但不一定是主值。对于$z = w = -1$，它是$2\pi i$，而$\operatorname{Log}(1) = 0$。因此，以$\ln(xy) = \ln x + \ln y$为基础的$\ln$的公式一般对$\operatorname{Log}$不成立。公式$\operatorname{Log}(e^w) = w$也是如此，它仅在$-\pi < \operatorname{Im} w \le \pi$时成立。安全的规则是：同一个数的两个对数之差是$2\pi i$的整数倍。
:::

::: check chk:cps-logarithm
1. 计算 $\operatorname{Log}(-3i)$ 和 $\operatorname{Log}(\sqrt3 + i)$。
2. 求所有满足$w$的$e^w = 1 + i$。
3. 在不含正虚轴射线$[0, i\infty)$的平面上给出一个对数支，及其在$-1$处的值。
:::
