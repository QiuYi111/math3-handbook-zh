---
title: 对数导数
---

在 $f$ 没有零点的圆盘上，存在全纯函数 $g$ 使得 $f = e^{g}$，且 $g' = f'/f$。因此商 $f'/f$ 是 $f$ 的某个对数的导数，即使在整个定义域上 $f$ 不存在对数。它把乘积化为和，其极点标出 $f$ 的零点和极点。

## 定义与法则

::: definition def:argp-log-derivative (对数导数)
设 $f$ 在开集 $U$ 上亚纯（@def:laur-meromorphic），且在 $U$ 的每个连通分支上不恒为 $0$。$f$ 的**对数导数**是 $U$ 上的亚纯函数 $f'/f$。
:::

::: lean def:argp-log-derivative
:::

商 $f'/f$ 在 $f$ 全纯且不为 $0$ 的每一点处全纯。它的其他奇点必是 $f$ 的零点或极点。这些点组成的集合在 $U$ 中没有极限点，这是因为在每个连通分支上有 @prop:cif-zeros-isolated，再加上亚纯函数的定义。

这些法则由求导法则推出。设 $f$ 和 $g$ 亚纯且不恒为 $0$，
$$ \frac{(fg)'}{fg} = \frac{f'}{f} + \frac{g'}{g} , \qquad \frac{(f/g)'}{f/g} = \frac{f'}{f} - \frac{g'}{g} , \qquad \frac{(f^n)'}{f^n} = n \, \frac{f'}{f} \quad (n \in \mathbb{Z}) . $$ {#eq:argp-log-rules}
若 $f = e^{g}$，则 $f'/f = g'$。对于多项式 $p(z) = c (z - z_1) \cdots (z - z_n)$，按重数计入零点，第一条法则给出
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z - z_j} . $$ {#eq:argp-polynomial-log}
常数 $c$ 不起作用。对于有理函数，分母的零点加上项 $-1/(z - b)$。

## 对数导数的留数

::: proposition prop:argp-log-derivative-residues ($f'/f$ 的留数) {lean="none: this library has only the points where f is not zero, not the residues at zeros and poles"}
设 $f$ 在 $U$ 上亚纯，且在 $a \in U$ 附近不恒为 $0$。

1. 若 $f$ 在 $a$ 处有 $m$ 阶零点，则 $f'/f$ 在 $a$ 处有单极点，留数为 $m$。
2. 若 $f$ 在 $a$ 处有 $m$ 阶极点，则 $f'/f$ 在 $a$ 处有单极点，留数为 $-m$。
3. 若 $f$ 在 $a$ 处全纯且 $f(a) \ne 0$，则 $f'/f$ 在 $a$ 处全纯。
:::

::: proof
在每种情形下，在 $a$ 的某个圆盘上有 $f(z) = (z - a)^k g(z)$，其中 $k \in \mathbb{Z}$，且 $g$ 在该圆盘上全纯且无零点。对于 $m$ 阶零点，此为 @prop:cif-factor，且 $k = m$。对于 $m$ 阶极点，此为 @thm:laur-pole-order，且 $k = -m$。在第三种情形下，$k = 0$ 且 $g = f$。由 @eq:argp-log-rules，
$$ \frac{f'(z)}{f(z)} = \frac{k}{z - a} + \frac{g'(z)}{g(z)} , $$
且 $g'/g$ 在该圆盘上全纯。因此 $\operatorname{Res}(f'/f, a) = k$（@def:res-residue）。
:::

::: example ex:argp-log-derivative (三个对数导数)
对于 $f(z) = \sin z$，对数导数为 $\cot z$。$\sin z$ 的每个零点 $k\pi$ 都是单零点，因此 $\cot z$ 在每个 $k\pi$ 处有单极点，留数为 $1$。对于 $f(z) = z^2/(z - 1)^3$，法则给出 $f'/f = 2/z - 3/(z - 1)$，留数分别为 $2$ 和 $-3$。对于 $f(z) = e^{z^2}$，对数导数为 $2z$；由于 $f$ 无零点，它没有极点。
:::

## 对数导数即对数的变化

设 $\gamma \colon [\alpha, \beta] \to U$ 是一条分段光滑曲线，$f$ 在其上全纯且无零点。则 $f \circ \gamma$ 是避开 $0$ 的分段光滑曲线，且由链式法则有 $(f \circ \gamma)'(t) = f'(\gamma(t)) \gamma'(t)$。因此
$$ \int_\gamma \frac{f'(z)}{f(z)} \, dz = \int_\alpha^\beta \frac{(f \circ \gamma)'(t)}{f(\gamma(t))} \, dt = \int_{f \circ \gamma} \frac{dw}{w} . $$ {#eq:argp-substitution}
$f'/f$ 沿 $\gamma$ 的积分等于 $dw/w$ 沿像曲线的积分。在 @thm:cint-index-integer 的证明中，$dw/w$ 沿曲线的积分 $h(t)$ 是该曲线的一个对数，随 $t$ 连续变化，至多相差一个常数。所以
$$ \int_\gamma \frac{f'}{f} \, dz = \log |f(\gamma(\beta))| - \log |f(\gamma(\alpha))| + i \, \Delta_\gamma \arg f , $$ {#eq:argp-change}
其中 $\Delta_\gamma \arg f$ 是 $f(\gamma(t))$ 的辐角连续选取的变化量。

对于闭曲线，前两项相消，积分等于 $i$ 乘以辐角的变化量。这一变化量是 $2\pi$ 的整数倍，因为 $f$ 回到其初值。下一节将说明，这个倍数等于曲线内部的零点数减去极点数。

## 多项式的根的幂和

对于 $|z| > \max_j |z_j|$，@eq:argp-polynomial-log 的每一项都是几何级数：
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z} \cdot \frac{1}{1 - z_j/z} = \sum_{k = 0}^{\infty} \frac{s_k}{z^{k + 1}} , \qquad s_k = \sum_{j = 1}^{n} z_j^k . $$ {#eq:argp-power-series}
所以 $p'/p$ 在 $\infty$ 处的洛朗系数就是根的幂和 $s_k$。系数 $s_0 = n$ 计入根的个数。对于 $p(z) = z^3 - 1$，得到 $p'/p = 3z^2/(z^3 - 1) = 3 z^{-1} (1 - z^{-3})^{-1} = 3 z^{-1} + 3 z^{-4} + \dots$，因此 $s_0 = 3$、$s_1 = s_2 = 0$ 和 $s_3 = 3$。这些根是三次单位根，每个的三次方都是 $1$。@sec:argp-counting 对非多项式函数的零点计算同样的和。

::: check chk:argp-log-derivative
1. 求 $f(z) = (z - 2)^3 e^{z}/(z + 1)$ 的对数导数及其留数。
2. 求 $\tan z$ 在 $\pi/2$ 处的留数，写出 $\tan z = -(\cos z)'/\cos z$。
3. 设 $p(z) = z^2 - 2z + 5$。由 @eq:argp-power-series 求出其根的 $s_1$ 和 $s_2$，不解方程求根。
:::
