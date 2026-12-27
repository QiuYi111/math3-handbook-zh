---
title: 处处不可导的函数
---

在N1中，小金用锯齿波构造了高木函数$T$，并证明了它在任何点都没有导数（@def:fs-takagi，@thm:fs-takagi-nowhere）。本节回到魏尔斯特拉斯函数，N1画出了它但没有讨论它（@fig:fs-weierstrass-function）。然后本节用贝尔定理说明，这样的函数并不罕见。在完备空间$C[0, 1]$中，处处无导数的函数构成一个余集。

## 再次讨论 Takagi 函数

回顾$T$的证明。设$s(x)$为$x$到最近整数的距离。对于点$x_0$和$n \ge 1$，设$u_n = j/2^n \le x_0 < (j + 1)/2^n = v_n$。弦$T$到$[u_n, v_n]$的斜率$D_n$是$n$项之和$\pm 1$。事实上，第$k$项在$x_0$的第$(k+1)$个二进制数字为$0$时等于$+1$，在为$1$时等于$-1$。因此$D_n$是数字$0$的个数减去数字$1$的个数，其中取前$n$个$x_0$的二进制数字。它每步变化$\pm 1$，因此没有极限，且由@lem:fs-straddle可知$T$在$x_0$处不可导。

@fig:baire-takagi-slopes在$x_0 = \tfrac{3}{10} = 0.0100110011\ldots_2$处说明了这一点。斜率依次为$1, 0, 1, 2, 1, 0, 1, 2, \ldots$，并按数字的周期$4$重复。它们有界，但不会稳定下来。

::: figure fig:baire-takagi-slopes {fig=n3-baire-takagi-slopes width=1}
越过$x_0 = \tfrac{3}{10}$的高木函数弦。（a）$T$在$x_0$附近的图像，画出$n = 2, 3, 4, 5$时在$[u_n, v_n]$上的弦，斜率为$0, 1, 2, 1$。（b）对应$n = 1, \dots, 24$的斜率$D_n$。它们按$x_0$的二进制位变化，并以周期$1, 2, 1, 0$重复。
:::

## 魏尔斯特拉斯函数

::: definition def:baire-weierstrass-function (魏尔斯特拉斯函数)
设$0 < a < 1$，且$b > 1$。以$a$和$b$为常数的**魏尔斯特拉斯函数**是
$$ W(x) = \sum_{k=0}^\infty a^k \cos(b^k \pi x) , \qquad x \in \mathbb{R} . $$ {#eq:baire-weierstrass}
:::

::: lean def:baire-weierstrass-function
:::

各项连续，且$|a^k \cos(b^k \pi x)| \le a^k$满足$\sum a^k < \infty$。所以该级数由魏尔斯特拉斯M判别法（@thm:weierstrass-m-test）一致收敛，且$W$连续。当$ab < 1$时，由各项$-\pi (ab)^k \sin(b^k \pi x)$组成的导数级数也一致收敛，且$W$在每点可导。有趣的情形是$ab \ge 1$。魏尔斯特拉斯在1872年证明：当$b$是奇整数且$ab > 1 + \tfrac{3\pi}{2}$时，$W$在任何点都没有导数[@duboisreymond1875]。我们给出他的证明。

::: proposition prop:baire-weierstrass-function (魏尔斯特拉斯函数没有导数。)
设$0 < a < 1$，设$b$为奇整数，且设$ab > 1 + \tfrac{3\pi}{2}$。则关于@eq:baire-weierstrass的函数$W$在$\mathbb{R}$上连续，且在任何点都没有有限导数。
:::

::: proof
固定$x$和$m \ge 1$。设整数$\alpha_m$满足$b^m x = \alpha_m + \xi_m$和$-\tfrac12 \le \xi_m < \tfrac12$。令
$$ y_m = \frac{\alpha_m - 1}{b^m} , \qquad z_m = \frac{\alpha_m + 1}{b^m} . $$
则$x - y_m = (1 + \xi_m)/b^m$和$z_m - x = (1 - \xi_m)/b^m$，且两者都在$1/(2b^m)$和$3/(2b^m)$之间。所以$y_m < x < z_m$，且$y_m \to x$和$z_m \to x$。

把$y_m$的商按$k < m$和$k \ge m$分成两部分：
$$ \frac{W(y_m) - W(x)}{y_m - x} = \sum_{k < m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} + \sum_{k \ge m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} = S_1 + S_2 . $$
由中值定理（@thm:mean-value），$|\cos(b^k \pi y) - \cos(b^k \pi x)| \le b^k \pi |y - x|$。所以
$$ |S_1| \le \pi \sum_{k < m} (ab)^k = \pi \frac{(ab)^m - 1}{ab - 1} < \frac{\pi (ab)^m}{ab - 1} . $$
对$k \ge m$，数$b^{k-m}$是奇数。数$b^k y_m = b^{k-m}(\alpha_m - 1)$是整数，与$\alpha_m - 1$奇偶性相同，所以$\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$。另外$b^k x = b^{k-m} \alpha_m + b^{k-m} \xi_m$，由加法公式得$\cos(b^k \pi x) = (-1)^{\alpha_m} \cos(b^{k-m} \pi \xi_m)$。因此
$$ S_2 = (-1)^{\alpha_m} \sum_{k \ge m} a^k \, \frac{1 + \cos(b^{k-m} \pi \xi_m)}{x - y_m} . $$
和中的每一项都不小于$0$。含$k = m$的项不小于$a^m b^m \cdot \tfrac23$，因为对$|\xi_m| \le \tfrac12$和$x - y_m \le 3/(2b^m)$，有$\cos(\pi \xi_m) \ge 0$。所以$S_2$的符号为$(-1)^{\alpha_m}$，且$|S_2| \ge \tfrac23 (ab)^m$。

在$z_m$处重复同样的步骤，得到商$S_1' + S_2'$，满足$|S_1'| < \pi (ab)^m/(ab - 1)$，其中$S_2'$的符号为$-(-1)^{\alpha_m}$，且$|S_2'| \ge \tfrac23 (ab)^m$。设$c = \tfrac23 - \pi/(ab - 1)$。假设$ab > 1 + \tfrac{3\pi}{2}$说明$c > 0$。所以
$$ (-1)^{\alpha_m} \frac{W(y_m) - W(x)}{y_m - x} > c \, (ab)^m , \qquad (-1)^{\alpha_m} \frac{W(z_m) - W(x)}{z_m - x} < -c \, (ab)^m . $$ {#eq:baire-weierstrass-quotients}
如果$W$在$x$处有有限导数$L$，两个商都趋于$L$，它们的差趋于$0$。由@eq:baire-weierstrass-quotients，两商之差的绝对值大于$2c (ab)^m \to \infty$。所以$W$在$x$处没有有限导数。
:::

$a = \tfrac12$ 的条件需要 $b \ge 13$。1916 年，哈代证明了当 $0 < a < 1$、$b > 1$ 和 $ab \ge 1$ [@hardy1916] 成立时，$W$ 在任何点都没有有限导数。他的定理涵盖了本章开头图中所示的函数 $\sum 2^{-k} \cos(3^k \pi x)$，对于该函数有 $ab = \tfrac32$。

## 大多数连续函数没有导数。

高木和魏尔斯特拉斯各自给出了一个例子。巴拿赫和马祖尔凯维奇在1931年证明，这些例子具有典型性[@banach1931；@mazurkiewicz1931]：在带一致距离的完备空间$C[0, 1]$中，在某点有导数的函数构成一个贫集。证明中给出了某点处差商的界。对$n \ge 1$，令
$$ E_n = \big\{ f \in C[0, 1] : \text{there is an } x \in [0, 1] \text{ with } |f(t) - f(x)| \le n |t - x| \text{ for all } t \in [0, 1] \big\} . $$ {#eq:baire-e-n}

::: theorem thm:baire-nowhere-differentiable (大多数连续函数处处不可导。)
每个集合$E_n$在$C[0, 1]$中都是闭集，且内部为空。每个在$[0, 1]$中某点有有限导数（端点处为单侧导数）的函数$f \in C[0, 1]$，都属于某个$E_n$。因此，在任何点都没有有限导数的函数构成$C[0, 1]$的余集。特别地，它们在$C[0, 1]$中稠密。
:::

::: proof
集合$E_n$是闭集。设$f_k \in E_n$，$\lVert f_k - f \rVert_\infty \to 0$，并设点$x_k$对$f_k$满足@eq:baire-e-n。区间$[0, 1]$是紧集，所以存在子列$(x_{k_j})$收敛到某个$x \in [0, 1]$（@thm:cpt-sequential-equivalence）。对每个$t$，
$$ |f(t) - f(x)| \le 2 \lVert f - f_k \rVert_\infty + |f_k(t) - f_k(x_k)| + |f_k(x_k) - f_k(x)| \le 2 \lVert f - f_k \rVert_\infty + n |t - x_k| + n |x_k - x| . $$
沿该子列，右边趋于$n |t - x|$。所以$f \in E_n$，其中点为$x$。

集合$E_n$的内部为空。设$f \in C[0, 1]$和$\varepsilon > 0$。我们找到一个$g \notin E_n$满足$\lVert g - f \rVert_\infty < \varepsilon$。由魏尔斯特拉斯逼近定理（@thm:weierstrass-approximation）可知，存在一个多项式$p$，使得$\lVert f - p \rVert_\infty < \varepsilon/2$。令$M = \max_{[0, 1]} |p'|$，并选择一个整数$m$满足$\varepsilon m > n + M$。令
$$ \varphi(t) = \varepsilon \, s(mt) , \qquad g = p + \varphi . $$
锯齿波$\varphi$的取值在$[0, \varepsilon/2]$内，因此$\lVert g - f \rVert_\infty < \varepsilon$。在每个区间$I = [\tfrac{i}{2m}, \tfrac{i+1}{2m}]$上，它是一条斜率为$\pm \varepsilon m$的直线。设$x \in [0, 1]$，取这样一个区间$I$，使其包含$x$，并令$t$为$I$中离$x$更远的端点，使得$|t - x| \ge \tfrac{1}{4m} > 0$。由中值定理$|p(t) - p(x)| \le M |t - x|$，所以
$$ |g(t) - g(x)| \ge \varepsilon m |t - x| - M |t - x| > n |t - x| . $$
所以没有点$x$对$g$满足@eq:baire-e-n的条件，且$g \notin E_n$。@fig:baire-sawtooth给出了这样的$g$。

一个具有导数的函数位于某个$E_n$中。设$f$在$x$处有有限导数$f'(x)$。存在一个$\delta > 0$，使得$|f(t) - f(x)| \le (|f'(x)| + 1) |t - x|$对$|t - x| < \delta$成立。对于$|t - x| \ge \delta$，有$|f(t) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty / \delta) |t - x|$。因此，对每个整数$n \ge \max(|f'(x)| + 1, 2 \lVert f \rVert_\infty / \delta)$，有$f \in E_n$。

每个$E_n$都是内部为空的闭集，因此是 nowhere dense 的，且$\bigcup_n E_n$是贫集。在某点有导数的函数构成这个并集的子集，因此也构成贫集。它的补集是余集。空间$C[0, 1]$是完备的（@cor:cmpl-continuous-functions），所以由@cor:baire-category可知该余集稠密。
:::

::: figure fig:baire-sawtooth {fig=n3-baire-sawtooth width=0.7}
证明@thm:baire-nowhere-differentiable的这一步中，用到$p(t) = 0.2 + 1.2 t - t^2$（虚线）、$\varepsilon = 0.2$和$m = 12$。函数$g = p + \varepsilon s(12 t)$始终位于$p$上方高度为$0.1$的带内。它的斜率等于$\pm 2.4$加上$p$的一个斜率，后者大小至多为$1.2$，所以每段的斜率大小至少为$1.2$。
:::

该定理证明处处不可导函数存在，而不用给出公式。典型连续函数的图像看起来像$W$的图像，而不像多项式的图像。

## 用电脑计算差商

程序可以展示这些商如何增长。设$Q_k(f, x)$为$|f(x + h) - f(x)|/|h|$在步长$h = \pm i/2^{k+4}$（$i = 8, \dots, 16$）上的最大值，使得$2^{-k-1} \le |h| \le 2^{-k}$成立。如果$f'(x)$存在，则$Q_k(f, x) \to |f'(x)|$。对于不属于任何$E_n$的函数，商$|f(t) - f(x)|/|t - x|$在每个$x$处都无界，而$Q_k$在尺度$2^{-k}$上对它们采样。

::: algorithm alg:baire-difference-quotients (最大差商)
1. 给定函数$f$（程序可在二进制点处计算它，并给出误差界）、二进制点$x$和尺度$k_0 \le k_1$
2. 计算 $f(x)$，并给出误差界 $e_0$
3. 对于$k = k_0, \dots, k_1$
4. | 设$Q_k = 0$，$E_k = 0$
5. | 对$i = 8, \dots, 16$，$h = \pm i/2^{k+4}$
6. | | 计算 $f(x + h)$ 并给出误差界 $e_h$
7. | | 设$Q_k = \max(Q_k, |f(x + h) - f(x)|/|h|)$，$E_k = \max(E_k, (e_0 + e_h)/|h|)$
8. 返回数值$Q_k$及其误差范围$E_k$，以及通过点$(k, \log_2 Q_k)$的最小二乘线的斜率。
:::

程序在二进点$x = J/2^M$处计算$W$，方法是对@eq:baire-weierstrass逐项累加求和。当余项的上界$a^n/(1 - a)$小于容差时，程序停止。当$k$较大时，$\cos(b^k \pi x)$的辐角会变得很大，浮点乘积$b^k x$会丢失所有有效数字。因此，程序先把$b^k x$按模$2$精确约化，得到整数$r$，它满足$0 \le r < 2^{M+1}$，且$b^k x - r/2^M$为偶数，然后每一步都按模$2^{M+1}$把$r$乘以$b$。

```go file=examples/N3/weierstrass/weierstrass.go region=terms
n := int64(1) << (x.M + 1) // b^k x = r / 2^M modulo 2
r := mod(x.J, n)
ak := 1.0
tail = 1 / (1 - a)
for tail > tol {
    sum += ak * math.Cos(math.Pi*math.Ldexp(float64(r), -int(x.M)))
    ak *= a
    tail = ak / (1 - a)
    r = mod(r*b, n)
}
```

在二进点处，高木函数是一个有限和，程序能精确算出它。循环遍历各步$h$时，会同时记录误差界和最大的商。

```go file=examples/N3/weierstrass/weierstrass.go region=quotients
for i := int64(8); i <= 16; i++ {
    h := Dyadic{i, k + 4}
    for _, y := range []Dyadic{x.Add(h), x.Add(h.Neg())} {
        fy, ey, err := f(y)
        if err != nil {
            return 0, 0, err
        }
        hf := h.Float()
        if d := math.Abs(fy-fx) / hf; d > q {
            q = d
        }
        e = max(e, (ex+ey)/hf)
    }
}
```

@fig:baire-difference-quotients展示了$k = 0, \dots, 40$的结果，所用的二进点$x$取$46$位二进制数字，最接近$\tfrac13$。对$W$，取$a = \tfrac12$和$b = 3$时，商从$Q_4 \approx 18.9$增长到$Q_{40} \approx 141631$，$\log_2 Q_k$的斜率约为$0.364$。数值$1 - \log 2/\log 3 \approx 0.369$能预测这一点：$W$满足$|W(x + h) - W(x)| \le C |h|^{\alpha}$，其中$\alpha = \log 2/\log 3$（@exr:baire-holder），所以$Q_k \le C' \, 2^{k(1 - \alpha)}$。高木函数在$0$处，商满足$k + 1 \le Q_k \le k + 3$。在接近$\tfrac13$时，它们始终低于$1.8$，尽管$T$在$\tfrac13$处没有导数。在该处$T$取最大值$\tfrac23$，所以左边的弦上升，右边的弦下降。

::: figure fig:baire-difference-quotients {fig=n3-baire-difference-quotients width=0.75}
在尺度$2^{-k}$下的最大差商$Q_k$，纵轴为$\log_2 Q_k$，横轴为$k$。上图：魏尔斯特拉斯函数$\sum 2^{-j} \cos(3^j \pi x)$在$\tfrac13$附近，虚线斜率为$1 - \log 2/\log 3$。中图：高木函数在$0$处，其中$Q_k$按$k$的方式增长。下图：高木函数在$\tfrac13$附近，其中$Q_k$保持有界。
:::

::: check chk:baire-nowhere
1. 求$\tfrac{5}{8}$的前四位二进制数字，以及高木函数在$\tfrac58$处的斜率$D_1, \dots, D_4$。
2. 对于$a = \tfrac14$，哪些奇整数$b$满足条件@prop:baire-weierstrass-function？
3. 函数$|x - \tfrac12|$是否属于$E_1$？函数$\sqrt{x}$属于哪些集合$E_n$？
:::
