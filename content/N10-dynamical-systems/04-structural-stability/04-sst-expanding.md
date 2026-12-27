---
title: 圆上的扩张映射
---

第一章中的倍增映射 $E_2(x) = 2x \bmod 1$ 把圆上的每段弧拉伸为 $2$ 倍。它的轨道由二进制数字（@eq:orb-doubling-binary）描述。对 $E_2$ 作小改动后，得到的仍是把每段弧都拉伸的映射。本节说明这样的映射与 $E_2$ 共轭，并由二进制数字计算该共轭映射。

## 扩张映射

设整数 $d$ 满足 $|d| \ge 2$，记 $E_d(x) = dx \bmod 1$。对于圆上的 $C^1$ 映射 $f$，其提升为 $F$，导数 $f'(x) = F'(\tilde x)$ 既不依赖于 $x$ 的提升 $\tilde x$，也不依赖于 $F$ 的选取。

::: definition def:sst-expanding (扩张映射)
圆上的 $C^1$ 映射 $f$ 称为**扩张映射**，如果对每个 $x$，都有 $|f'(x)| > 1$。
:::

圆是紧的，所以扩张映射满足 $|f'| \ge \mu$，其中 $\mu > 1$ 为某常数。导数不为零，所以它保持同一个符号。若 $F' \ge \mu$，则 $d = F(x + 1) - F(x) \ge \mu > 1$，因此 $f$ 的度至少为 $2$；若 $F' \le -\mu$，则度至多为 $-2$。映射 $E_d$ 是扩张映射，且 $f' = d$。映射 @fig:orb-lift 的提升 $F(x) = 2x + 0.12 \sin 2\pi x$ 满足 $F' \ge 2 - 0.24\pi > 1.24$，因此它是度为 $2$ 的扩张映射。

一个扩张映射不是一一对应的：每个点有$|d|$个前像。

## 共轭

::: theorem thm:sst-expanding (扩张映射与 $E_d$ 共轭)
设 $f$ 是度数为 $d \ge 2$ 的圆上扩张映射，且 $f' > 1$。则 $f$ 与 $E_d$ 共轭：存在圆上的同胚 $h$，使得 $h \circ f = E_d \circ h$。它的提升为 $H = I + u$，其中 $u$ 连续且为周期函数，并且
$$ H(x) = \lim_{n \to \infty} \frac{F^n(x)}{d^n} . $$ {#eq:sst-expanding-limit}
特别地，每个满足 $f' > 1$ 的扩张映射都是结构稳定的；@exr:sst-expanding-reversing 也对 $f' < -1$ 给出同样的结论。
:::

::: proof
设 $F$ 是 $f$ 的提升，因此 $F(x + 1) = F(x) + d$ 且 $F' \ge \mu > 1$。我们寻找 $H = I + u$，其中 $u$ 是周期函数，并且
$$ H(F(x)) = d \, H(x) . $$ {#eq:sst-expanding-equation}
这样的 $H$ 满足 $H(x + 1) = H(x) + 1$，因此它诱导出圆上的映射 $h$，满足 $h \circ f = E_d \circ h$。写成展开形式，@eq:sst-expanding-equation 表示 $F(x) + u(F(x)) = dx + d\,u(x)$，即 $u = S(u)$，其中
$$ S(u)(x) = \frac{F(x) - dx + u(F(x))}{d} . $$
设 $P$ 是周期为 $1$ 的连续函数组成的巴拿赫空间，配备上确界范数。若 $u \in P$，则 $S(u) \in P$，因为 $F(x) - dx$ 的周期为 $1$，且 $u(F(x + 1)) = u(F(x) + d) = u(F(x))$。对 $u, v \in P$，有 $\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / d$。因此 $S$ 是压缩映射，由 @thm:cmap-banach 可知它有且只有一个不动点 $u \in P$。

迭代序列 $u_n = S^n(0)$ 收敛到 $u$。设 $H_n = I + u_n$。则 $H_0 = I$，且
$$ H_{n+1}(x) = x + \frac{F(x) - dx + u_n(F(x))}{d} = \frac{H_n(F(x))}{d} , $$
因此 $H_n = F^n / d^n$，这就证明了 @eq:sst-expanding-limit。每个 $H_n$ 都是递增的，所以极限 $H$ 是非减的。

假设对某个 $x < y$ 有 $H(x) = H(y)$。则 $H$ 在 $[x, y]$ 上为常数。由 @eq:sst-expanding-equation，对所有 $z$ 有 $H(F^n(z)) = d^n H(z)$，所以 $H$ 在区间 $[F^n(x), F^n(y)]$ 上为常数，该区间的长度至少为 $\mu^n (y - x)$。当 $n$ 很大时，该长度超过 $1$，于是由 $H(z + 1) = H(z) + 1$ 推出矛盾。因此 $H$ 严格递增。它连续且 $H(z + 1) = H(z) + 1$，所以它是 $\mathbb{R}$ 的同胚；而 $h$ 是圆上的同胚。

对于最后一个结论，设$\mu > 1$为$f'$的最小值，设$g$为一个$C^1$映射，满足$d_1(f, g) < \mu - 1$。则$g' > 1$，且$g$与$f$具有相同的度数，因为$d_1(f, g)$是有限的。由第一部分可知，$f$和$g$都与$E_d$共轭，因此它们彼此共轭。
:::

对于 $f' < -1$ 的映射，其度数满足 $d \le -2$；同样的证明也适用于 $H_n = F^n/d^n$，它也是递增的（@exr:sst-expanding-reversing）。

## 用二进制数字计算共轭

设 $d = 2$，且假设 $F(0) = 0$。不动点总是存在的，因为 $F(x) - x$ 取遍所有实数值，并且旋转可把它移到 $0$。于是 $u(0) = u(0)/2$，因此 $H(0) = 0$。满足 $F(c) = 1$ 的 $c \in (0, 1)$ 只有一个，且 $H(c) = H(F(c))/2 = H(1)/2 = \frac12$。所以 $h$ 把 $[0, c)$ 映到 $[0, \frac12)$ 上，把 $[c, 1)$ 映到 $[\frac12, 1)$ 上。$h(x)$ 的第一位二进制数字是 $1$，当且仅当 $x \in [c, 1)$。由于 $h(f(x)) = 2h(x) \bmod 1$ 会移位二进制数字，$h(x)$ 的第 $k$ 位是 $1$，当且仅当 $f^k(x) \in [c, 1)$。因此
$$ h(x) = \sum_{k \ge 0} b_k 2^{-k-1} , \qquad b_k = \begin{cases} 1 & f^k(x) \in [c, 1) , \\ 0 & f^k(x) \in [0, c) . \end{cases} $$ {#eq:sst-coding}
数字 $b_k$ 记录了在每一步，轨道访问的是两个原像弧 $[0, c)$ 或 $[c, 1)$ 中的哪一个。前 $n$ 位数字给定的点构成一段弧，长度至多为 $\mu^{-n}$，因为 $f^n$ 把它映满整圆，且拉伸至少为 $\mu^n$。

::: algorithm alg:sst-circle-conjugacy (与倍增映射的共轭)
1. 输入：度数为 $2$ 的扩张映射的递增提升 $F$，满足 $F(0) = 0$；一个点 $x \in [0, 1)$；数字个数 $n$
2. 在 $[0, 1]$ 上用二分法求 $c$，满足 $F(c) = 1$
3. 令 $y = x$、$h = 0$、$w = \frac12$；重复 $n$ 次：若 $y \ge c$，就把 $w$ 加到 $h$ 上；再把 $y$ 换成 $F(y) \bmod 1$，把 $w$ 换成 $w/2$
4. 返回 $h$，它与 $h(x)$ 的差不超过 $2^{-n}$
:::

```go file=examples/N10/torus/torus.go region=conjugacy
lo, hi := 0.0, 1.0
for k := 0; k < 100; k++ {
    m := (lo + hi) / 2
    if F(m) < 1 {
        lo = m
    } else {
        hi = m
    }
}
c := (lo + hi) / 2
y, h, w := x-math.Floor(x), 0.0, 0.5
for k := 0; k < n; k++ {
    if y >= c {
        h += w
    }
    y = F(y)
    y -= math.Floor(y)
    w /= 2
}
```

对于$F(x) = 2x + 0.12 \sin 2\pi x$我们有$F(\frac12) = 1$，所以$c = \frac12$。@fig:sst-expanding显示了由@alg:sst-circle-conjugacy计算出的共轭，它与极限@eq:sst-expanding-limit至$10^{-12}$一致。由于$F(1 - x) = 2 - F(x)$，共轭满足$h(1 - x) = 1 - h(x)$。它始终在单位元附近$0.0635$之内，但差值$h(x) - x$是一个粗糙的函数：$x$的微小变化会改变$b_k$的远端数字，且每次变化会使$h$变动一个$\frac12$的幂。

::: figure fig:sst-expanding {fig=n10-sst-expanding panels=2 width=1.0}
从提升为 $F(x) = 2x + 0.12 \sin 2\pi x$ 的扩张映射到倍增映射的共轭 $h$，由 @alg:sst-circle-conjugacy 以 $50$ 位数字算出。(a) $h$（深色）的图像接近对角线（灰色）。(b) 差值 $h(x) - x$，大小不超过 $0.0635$，在 $(0, \frac12)$ 上大多为正，在 $(\frac12, 1)$ 上大多为负，并且每个尺度上都显得不光滑。
:::

::: check chk:sst-expanding
1. $f(x) = 3x + 0.1 \sin 2\pi x \bmod 1$ 是扩张映射吗？它的度是多少？
2. 对于$F(x) = 2x + 0.12 \sin 2\pi x$，计算$h(0.3)$的前三位数字$b_0, b_1, b_2$。
3. 为什么当 $F(0) = 0$ 时必须有 $H(0) = 0$？为什么 $H$ 必须把 $f$ 的不动点 $0$ 映成 $E_2$ 的一个不动点？
:::
