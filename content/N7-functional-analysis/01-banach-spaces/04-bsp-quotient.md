---
title: 商与正交补
---

在平面上，范数为$\lVert (a, b) \rVert_\infty = \max(|a|, |b|)$，设$M$为过点$(1, 1)$的直线。商空间$\mathbb{R}^2 / M$的每个类是平行于$M$的直线$a - b = c$。这样的直线有多长？一个自然的答案是它到$M$的距离。点$(a, b)$到点$(t, t)$的距离是$\max(|a - t|, |b - t|)$，当$t = (a + b)/2$时它最小，此时等于$|a - b|/2$。因此，直线$a - b = c$的长度为$|c|/2$。@fig:bsp-quotient展示了这些直线。点$(2, 0)$所在的类是直线$a - b = 2$，其长度为$1$。该直线上离$0$最近的点，也就是范数最小的点，是$(2, 0) - (1, 1) = (1, -1)$，它是单位球的一个顶点。

::: figure fig:bsp-quotient {fig=n7-bsp-quotient width=0.5}
过点$(1, 1)$的直线$M$，以及最大范数下的单位正方形。直线$a - b = c$（对应$c = \pm 1, \pm 2$）是$\mathbb{R}^2/M$的类，并标出它们的商范数$\frac12$和$1$。$(2, 0)$所在的类在角点$(1, -1)$处与单位正方形相切，因此其范数为$1$。
:::

## 商范数

::: definition def:bsp-quotient-norm (商范数)
设$M$是赋范空间$X$的一个闭子空间，令$[x] = x + M$为$x$在商空间$X/M$中的类（@def:quo-quotient-space）。$[x]$的**商范数**是
$$ \lVert [x] \rVert = \inf_{m \in M} \lVert x - m \rVert , $$
从$x$到$M$的距离。商映射是$\pi \colon X \to X/M$，$\pi x = [x]$。
:::

::: lean def:bsp-quotient-norm
:::

下确界不依赖于其类中$x$的选择，因为$x + M = x' + M$给出相同的差值集合。它是一个范数。对于$\lambda \ne 0$，$\lVert \lambda x - m \rVert = |\lambda| \, \lVert x - m/\lambda \rVert$，以及$m/\lambda$遍历$M$，且满足$m$。关于三角不等式，$\lVert x + y - (m + m') \rVert \le \lVert x - m \rVert + \lVert y - m' \rVert$；取$m$上的下确界，再取$m'$上的下确界。若$\lVert [x] \rVert = 0$，则$x$是$M$中点列的极限，因此$x \in M$，因为$M$是闭集，且$[x] = 0$。这一步需要$M$是闭集。取$m = 0$得到$\lVert \pi x \rVert \le \lVert x \rVert$，所以$\pi$有界，且以$\lVert \pi \rVert \le 1$为界。

::: theorem thm:bsp-quotient-banach (巴拿赫空间的商空间)
设$X$为巴拿赫空间，$M$为闭子空间。则$X/M$配备商范数后是巴拿赫空间。
:::

::: lean thm:bsp-quotient-banach
:::

证明使用了@thm:nsp-absolute-series的检验法。设$\sum \lVert \xi_k \rVert$在$X/M$中收敛。根据下确界的定义，每个类$\xi_k$都包含一个元素$x_k$，使得$\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$成立。则$\sum x_k$在$X$中绝对收敛，因此其和为$x$。由于$\pi$是线性且有界的，故$\sum \xi_k = \pi x$。@exr:bsp-quotient-proof要求给出细节。

::: example ex:bsp-quotient-c01 (函数模其在$0$处的零点)
在$X = C[0, 1]$中令$M = \{ f : f(0) = 0 \}$。它闭合，因为$|f(0)| \le \lVert f \rVert_\infty$。对于$g \in M$，$\lVert f - g \rVert_\infty \ge |f(0) - g(0)| = |f(0)|$，且$g = f - f(0)$成立等式。所以$\lVert [f] \rVert = |f(0)|$，映射$[f] \mapsto f(0)$是从$X/M$到$\mathbb{R}$的线性双射，并保持范数。
:::

设直线$M$过点$0$，向量$v$在$\mathbb{R}^n$中。则$[x]$的商范数是凸函数$t \mapsto \lVert x - t v \rVert_p$的最小值。若$|t| \, \lVert v \rVert > 2 \lVert x \rVert$，则$\lVert x - t v \rVert > \lVert x \rVert$，即在$t = 0$处的值。因此最小值位于$[-T, T]$中，且满足$T = 2 \lVert x \rVert / \lVert v \rVert$，可用黄金分割搜索找到它。

::: algorithm alg:bsp-quotient (商模长对一条直线而言)
1. 给定$x$、$v \ne 0$（在$\mathbb{R}^n$中）以及$p$；令$g(t) = \lVert x - t v \rVert_p$
2. 让$T = 2 \lVert x \rVert_p / \lVert v \rVert_p$，$a = -T$，$b = T$和$r = (\sqrt5 - 1)/2$
3. 当$b - a$不太小时
4. | 令$c = b - r(b - a)$，$d = a + r(b - a)$
5. | 若$g(c) \le g(d)$，则令$b = d$；否则令$a = c$
6. 返回$g((a + b)/2)$
:::

```go file=examples/N7/normspace/normspace.go region=quotient
T := 2 * PNorm(x, p) / PNorm(v, p)
a, b := -T, T
r := (math.Sqrt(5) - 1) / 2
for b-a > 1e-12*(1+T) {
    c, d := b-r*(b-a), a+r*(b-a)
    if g(c) <= g(d) {
        b = d
    } else {
        a = c
    }
}
return g((a + b) / 2)
```

对于凸函数$g$，若$g(c) \le g(d)$，则最小值点位于$[a, d]$中，因此每一步都保留一个最小值点。在$(2, 0)$中，对过点$(1, 1)$的直线取商，这些测试针对所得商空间类给出$1$、$\sqrt2$和$2$，其中$p = \infty$，且$2$，$1$。

## 补子空间（直和补）

在线性代数中，每个子空间$M$都有一个补空间$N$，满足$M \cap N = \{0\}$和$M + N = X$。在巴拿赫空间中，我们还希望$N$是闭合的。

::: definition def:bsp-complemented (补子空间（直和补）)
Banach空间$X$的闭子空间$M$称为**补子空间**，如果存在闭子空间$N$，满足$M \cap N = \{0\}$和$M + N = X$。
:::

::: lean def:bsp-complemented
:::

一个有界线性映射 $P \colon X \to X$ 且满足 $P^2 = P$，则是一个有界投影。若其像为 $M$，则 $M$ 是补的。确实，$P$ 的核 $N$ 是闭的，$x = Px + (x - Px)$ 与 $x - Px \in N$，且 $x \in M \cap N$ 给出 $x = Px = 0$。第5.6节利用闭图像定理证明了其逆命题。

映射$P f = f - f(0)$是把$C[0, 1]$有界投影到@ex:bsp-quotient-c01的子空间$M$上的投影，其核为常数函数。同样，$P x = x - (\lim x_n) \mathbf{1}$以$\mathbf{1} = (1, 1, \ldots)$为核，把$c$投影到$c_0$上。两种情形下，$X/M$的维数都是$1$，这是一般规律。

::: proposition prop:bsp-finite-codim (有限余维数)
设$M$是Banach空间$X$的闭子空间，且$X/M$是有限维的，维数为$n$。则$M$是补的。
:::

::: proof
取$X/M$的一个基$\xi_1, \dots, \xi_n$，以及点$x_k \in X$满足$\pi x_k = \xi_k$。把每个$\xi \in X/M$写成$\xi = \sum_k c_k(\xi) \xi_k$。坐标映射$c_k$在有限维空间上是线性的，因此是有界的（@cor:nsp-finite-dim）。所以$Q x = \sum_k c_k(\pi x) \, x_k$是有界线性映射，满足$\pi Q x = \pi x$。令$P = I - Q$。则$\pi P x = 0$，故$P x \in M$。对$m \in M$，由$\pi m = 0$得$Q m = 0$和$P m = m$。因此$P$是有界投影，值域为$M$。
:::

::: lean prop:bsp-finite-codim
:::

::: example ex:bsp-codim-two (在两端都为零的函数)
在$X = C[0, 1]$中令$M = \{ f : f(0) = f(1) = 0 \}$。映射$f \mapsto (f(0), f(1))$是从$X$到$\mathbb{R}^2$的线性映射，核为$M$，因此$X/M$的维数为$2$。把$x_1(t) = 1 - t$和$x_2(t) = t$代入上述证明，得到$Q f(t) = f(0) (1 - t) + f(1) t$，即连接$f$图像两端点的直线，以及到$M$上的投影$P f = f - Q f$。每个值$Q f(t)$都介于$f(0)$和$f(1)$之间，所以
$$ \lVert Q f \rVert_\infty = \max(|f(0)|, |f(1)|) \le \lVert f \rVert_\infty , \qquad \lVert P \rVert \le 2 . $$
对于$q(x) = 1 - 8x(1 - x)$中的@ex:bsp-quadratics，$Q q = 1$和$P q(\frac12) = -2$，而$\lVert q \rVert_\infty = 1$。因此$\lVert P \rVert = 2$。每个$g \in M$都满足$\lVert f - g \rVert_\infty \ge |f(0)|$和$\lVert f - g \rVert_\infty \ge |f(1)|$，且由$g = P f$得$f - g = Q f$。所以商范数是$\lVert [f] \rVert = \max(|f(0)|, |f(1)|)$。
:::

第四章证明了有限维子空间也是补的。并非每个闭子空间都是补的：第5.6节叙述了菲利普斯定理，即$c_0$在$\ell^\infty$中不是补的。

::: check chk:bsp-quotient
1. 在赋范$\lVert \cdot \rVert_1$的平面中，求$(2, 0)$关于过$(1, 1)$的直线的商类的范数。
2. 证明 $P x = x - (\lim x_n) \mathbf{1}$ 在 $\lVert P \rVert = 2$ 上有 $c$。
3. 为何$M$必须在@def:bsp-quotient-norm中闭合？
:::
