---
title: 极点与亚纯函数
---

在极点处，主部是$1/(z - a)$的多项式。其次数衡量函数在该点附近增长的速度。

## 极点的阶数

::: definition def:laur-order (极点的阶数)
设 $f$ 在 $a$ 处有一个极点。函数 $f$ 在 $a$ 处的极点阶数是最大的 $m \ge 1$，使得 $c_{-m} \ne 0$ 属于 @eq:laur-punctured。阶数为 $1$ 的极点称为**单极点**，阶数为 $2$ 的极点称为**二阶极点**。
:::

::: lean def:laur-order
:::

::: theorem thm:laur-pole-order (极点及其阶数)
设 $a$ 是 $f$ 的孤立奇点，在 $D'(a, r)$ 上全纯，且设 $m \ge 1$。

1. 点$a$是阶为$m$的极点，当且仅当$f(z) = g(z)/(z - a)^m$在$D'(a, r)$上成立，对于在$D(a, r)$上全纯且满足$g(a) \ne 0$的函数$g$。
2. 点$a$是极点当且仅当$|f(z)| \to \infty$作为$z \to a$。
:::

::: proof
1. 若$a$是阶为$m$的极点，则$f(z) = \sum_{n \ge -m} c_n (z - a)^n$。令$g(z) = \sum_{n \ge -m} c_n (z - a)^{n + m}$，这是一个在$D(a, r)$上收敛的幂级数，且满足$g(a) = c_{-m} \ne 0$。反之，具有$b_0 = g(a) \neq 0$的泰勒级数$g(z) = \sum_{k \ge 0} b_k (z - a)^k$给出函数$f$的洛朗级数$\sum_k b_k (z - a)^{k - m}$。其最低次幂为$(z - a)^{-m}$。

2. 如果 $a$ 是阶数为 $m$ 的极点，第1部分给出 $s > 0$ 且在 $D(a, s)$ 上有 $|g(z)| \ge |g(a)|/2$，由连续性可知。接着得到 $|f(z)| \ge \frac{|g(a)|}{2 |z - a|^m} \to \infty$。反之，设 $|f(z)| \to \infty$，则在某个 $D'(a, s)$ 上有 $|f| \ge 1$，因此 $h = 1/f$ 在该处解析且满足 $|h| \le 1$。由 @thm:laur-riemann-removable 知其可延拓至 $D(a, s)$，且由于 $h(z) \to 0$，有 $h(a) = 0$。函数 $h$ 没有其他零点，因此不恒为 $0$。由 @prop:cif-factor 知 $h(z) = (z - a)^m k(z)$ 且满足 $m \ge 1$，$k$ 在 $D(a, s)$ 和 $k(a) \ne 0$ 上解析。由于 $h$ 在 $D'(a, s)$ 上无零点，故 $k$ 亦无零点，因此 $1/k$ 在 $D(a, s)$ 上解析。于是得到 $f = (1/k)/(z - a)^m$，第1部分表明 $a$ 是阶数为 $m$ 的极点。
:::

::: lean thm:laur-pole-order
:::

第2部分的证明也说明了$f$的极点与$1/f$的零点如何对应。

::: proposition prop:laur-reciprocal (互倒的极点与零点)
设 $m \ge 1$。若 $f$在 $a$处有阶为 $m$的极点，则 $1/f$在 $a$处有可去奇点，其延拓在该点有阶为 $m$的零点。若 $h$在 $a$附近全纯且在 $a$处有阶为 $m$的零点，则 $1/h$在 $a$处有阶为 $m$的极点。
:::

::: proof
若$f = g/(z - a)^m$如@thm:laur-pole-order所示，则$1/f = (z - a)^m/g$在$a$附近成立，其中$g \ne 0$。函数$(z - a)^m/g$在$a$处阶数低于$m$的导数均为零，而$m$阶导数为$m!/g(a) \ne 0$。对于第二部分，将$h = (z - a)^m k$表示为@prop:cif-factor，并应用@thm:laur-pole-order的第一部分，其中取$g = 1/k$。
:::

::: lean prop:laur-reciprocal
:::

@fig:laur-pole展示了两个阶的增长情况。沿指向阶为$m$的极点的射线，$|f(z)|$的行为类似于$|c_{-m}|/|z - a|^m$，因此在对数坐标系中，其图像接近斜率为$-m$的直线。

::: figure fig:laur-pole {fig=n5-laur-pole width=0.6}
$\log_{10} |f(t e^{i\pi/4})|$与$\log_{10} t$的值对应于$10^{-3} \le t \le 1$。函数$1/\sin z$在$0$处有一个单极点，产生一条斜率为$-1$的直线。函数$1/(1 - \cos z)$在$0$处有一个二阶极点，产生一条斜率为$-2$的直线，向上平移了$\log_{10} 2 = 0.301$。
:::

## 商的零点与极点

大多数极点来自分母的零点。设$g$和$h$在$a$附近全纯，不恒为$0$，在$a$处分别有阶数为$j \ge 0$和$k \ge 0$的零点（阶数为$0$表示无零点）。由@prop:cif-factor，$g = (z - a)^j g_1$和$h = (z - a)^k h_1$，以及$g_1(a) \ne 0$和$h_1(a) \ne 0$。因此在$a$附近
$$ \frac{g(z)}{h(z)} = (z - a)^{j - k} \, \frac{g_1(z)}{h_1(z)} , $$ {#eq:laur-quotient}
且$g_1/h_1$在$a$附近全纯且在$a$处非零。若$j \ge k$，则商函数具有可去奇点，其零点阶数为$j - k$。若$j < k$，则它具有阶数为$k - j$的极点。

::: example ex:laur-quotients (公式提供的顺序)
1. 函数$\sin z$在$k\pi$处有单零点，因为其导数$\cos k\pi = \pm 1$不为$0$。所以$1/\sin z$在$k\pi$处有单极点，且无其他奇点。
2. 在$0$处，函数$1 - \cos z = z^2/2 - z^4/24 + \cdots$有一个阶数为$2$的零点，因此$(1 - \cos z)/z^5$有一个阶数为$3$的极点。级数给出了它的主部$\frac{1}{2z^3} - \frac{1}{24 z}$。
3. 函数$\sin z / z^3$在$0$处有阶数为$2$的极点，而非$3$，因为分子在那里有一个一阶零点。
:::

若$f$在$a$和$f = g/h$处有单极点，且在$g(a) \ne 0$和$h$处有单零点，于$a$处有简单零点，则
$$ c_{-1} = \lim_{z \to a} (z - a) f(z) = \frac{g(a)}{h'(a)} . $$ {#eq:laur-simple-pole}
第六章多次使用此公式。

## 亚纯函数

::: definition def:laur-meromorphic (亚纯函数)
设$U$为开集。函数$f$在$U$上是**亚纯的**，当且仅当存在一个在$U$内没有聚点的集合$P \subseteq U$，使得$f$在$U \setminus P$上全纯，并且在$P$的每一点处有一个极点。
:::

::: lean def:laur-meromorphic
:::

集合$U \setminus P$是开集，因为$P$在$U$中没有极限点。每个全纯函数都是亚纯函数，其$P$为空集。由@eq:laur-quotient知，若$g$和$h$在区域$U$上全纯，且$h$不恒为$0$，则$g/h$在$U$上是亚纯函数，只要去掉其可去奇点即可。它的极点位于$h$的零点之中，而这些零点在$U$中无极限点，由@prop:cif-zeros-isolated可知。有理函数、$\tan z = \sin z/\cos z$和$\cot z$在$\mathbb{C}$上是亚纯的。亚纯函数的和、积与导数在去掉可去奇点后仍是亚纯函数。

::: pitfall pit:laur-meromorphic-limit (奇点不得累积)
函数$1/\sin(1/z)$在点$1/(k\pi)$处有极点，这些极点趋近于$0$。它在$\mathbb{C} \setminus \{0\}$上是亚纯的，但在$\mathbb{C}$上不是。点$0$根本不是一个孤立奇点，因此三种类型都不适用于它。
:::

::: check chk:laur-poles
1. 求$0$处$\frac{1}{z^2 \sin z}$及$\frac{e^z - 1}{z^4}$的极点阶数。
2. 求$\frac{z}{z^4 - 1}$在$z = i$处展开式中的$c_{-1}$，即具有单极点的情形，见@eq:laur-simple-pole。
3. $\frac{1}{e^z - 1}$的极点位于何处？它们的阶数是多少？
:::
