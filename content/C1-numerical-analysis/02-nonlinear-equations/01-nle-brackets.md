---
title: 括号
---

在$[2, 3]$上考虑$f(x) = x^3 - 2x - 5$。由$f(2) = -1$和$f(3) = 16$可以看出，根离 2 比离 3 近得多。二分法忽略这一点，直接取中点$2.5$。本节利用函数值来选择下一个点，并且每一步都保持一个区间，即一个函数值变号的区间。

## 二分法回顾

二分法每步把区间减半，所以由@prop:bisection-rate可知，经过$n$次减半后，中点离根的距离不超过$(b - a)/2^{n + 1}$。在浮点运算中，结果的误差不超过$\eta/\mu$：其中$\eta$界定计算出的$f$的误差，$\mu$为$\lvert f' \rvert$给出下界（@prop:num-bisection-rounding）。Go 函数`Bisect`在中点等于端点时停止。在$[2, 3]$上，它取 52 个中点后停止，结果离$p$相差一个最后一位单位；见下面输出的第一行。

## 试位法

::: definition def:nle-regula-falsi (试位法)
设$f$在$[a, b]$上连续，且$f(a) f(b) < 0$。**试位法**取过$(a, f(a))$和$(b, f(b))$的弦的零点，
$$ x = b - f(b) \frac{b - a}{f(b) - f(a)} = \frac{a f(b) - b f(a)}{f(b) - f(a)} , $$ {#eq:nle-chord}
并用$x$替换端点：在该端点处，$f$与$f(x)$同号。当$f(x) = 0$或下文所述的某种检验成立时停止。
:::

::: lean def:nle-regula-falsi
:::

新点落在$(a, b)$内，所以区间始终是包含根的区间。在 Go 中：

```go file=examples/C1/roots/bracket.go region=regula-falsi
x := b - fb*(b-a)/(fb-fa) // the zero of the chord
fx := f(x)
```

在$x^3 - 2x - 5$上，由$[2, 3]$得到的第一个弦给出$x_1 = 2.0588235294117645$，第二个弦给出$x_2 = 2.0812636598450229$。两者都在$p$的左边，右端点$3$始终没有被替换。@fig:nle-regula-falsi画出了这些弦。

::: figure fig:nle-regula-falsi {fig=c1-nle-regula-falsi width=0.85}
在$[2, 3]$上用试位法求$x^3 - 2x - 5$的根。由于函数是凸的，每条弦都从$(3, 16)$出发，每个点都在根的左边。伊利诺伊法的虚线弦从$(3, 8)$出发，与横轴交于$2.0979$，在根的右边。
:::

固定端点使试位法呈线性收敛，如下一命题所示。

::: proposition prop:nle-regula-falsi-linear (试位法是线性收敛的) {lean="none: the proof needs the mean value theorem at each step and a limit of the error ratios, and it is long"}
设$f$在$[a, b]$上二阶连续可导，且$f'' > 0$、$f(a) < 0 < f(b)$。则$f$在$(a, b)$内恰有一个根$p$。从$[a, b]$出发的试位法保持端点$b$，其点列递增趋于$p$，误差$e_n = x_n - p$满足
$$ \frac{e_{n + 1}}{e_n} \to 1 - \frac{f'(p) (b - p)}{f(b)} \in (0, 1) . $$ {#eq:nle-falsi-rate}
:::

::: proof
由@thm:intermediate-value知$f$有根$p$。对于$x > p$，将$p = \lambda a + (1 - \lambda) x$写成$\lambda \in (0, 1)$。凸性给出$0 \le \lambda f(a) + (1 - \lambda) f(x)$，因此$f(x) > 0$。同样地，$f < 0$在$[a, p)$上成立，且$p$是唯一的根。

设 $f(x_n) < 0$。从 $(x_n, f(x_n))$ 到 $(b, f(b))$ 的弦位于 $(x_n, b)$ 上方，因此在其零点 $x_{n + 1}$ 处有 $f(x_{n + 1}) < 0$。由归纳法，每一点都在 $(a, p)$ 中，端点 $b$ 保持不变，且 $x_{n + 1} > x_n$。递增数列有极限 $L \le p$。在 @eq:nle-chord 中令 $n \to \infty$，得 $f(L)(b - L) = 0$，所以 $L = p$。

由中值定理 $f(x_n) = f'(\xi_n) e_n$，其中 $\xi_n$ 位于 $x_n$ 与 $p$ 之间。用 @eq:nle-chord 减去 $p$，并代入 $a = x_n$，得
$$ e_{n + 1} = e_n \Bigl( 1 - \frac{f'(\xi_n)(b - x_n)}{f(b) - f(x_n)} \Bigr) , $$
括号的极限趋近于@eq:nle-falsi-rate。由严格凸性可得 $f(b) = f(b) - f(p) > f'(p)(b - p) > 0$，所以该极限位于 $(0, 1)$。
:::

对于$x^3 - 2x - 5$，我们有 $f'(p) = 11.1614$ 和 $b - p = 0.9054$，因此收敛速度为 $1 - 10.106/16 = 0.3684$。这优于二分法的 $\tfrac12$，且试位法需要33个点，而不是52个点。但区间 $[x_n, 3]$ 的长度永远不会小于 $0.905$。

反例：试位法并不总比二分法快。对于区间$[0, 1.3]$上的$x^{10} - 1$，速率@eq:nle-falsi-rate为$1 - 10 \cdot 0.3/12.79 = 0.765$，而$x_{41}$仍与根相距$1.8 \cdot 10^{-4}$。

## 伊利诺伊法

补救办法是防止固定端点把每条弦都拉向它。当端点$b$连续第二次被保留时，伊利诺伊法将存储值$f(b)$减半，对端点$a$也作同样处理：

```go file=examples/C1/roots/bracket.go region=illinois
if (fx < 0) == (fa < 0) {
    a, fa = x, fx // b is kept
    if illinois && side == 1 {
        fb /= 2 // b was kept twice: halve its value
    }
    side = 1
} else {
    b, fb = x, fx // a is kept
    if illinois && side == -1 {
        fa /= 2
    }
    side = -1
}
```

在@fig:nle-regula-falsi中，减半后的值$8$使第三点越过根，于是另一端终于移动。该方法始终保持一个区间，M. Dowell 和 P. Jarratt 证明了它的收敛阶为$3^{1/3} \approx 1.442$[@dowell1971]。Go 示例运行这三种方法，并打印点的个数、最后一点、试位法的收敛速率以及伊利诺伊法的误差：

```text
bisection    52 2.094551481542327
regula falsi 33 2.0945514815423261 rate 0.3684
Illinois     8 2.0945514815423265
 -3.6e-02 -1.3e-02 3.3e-03 -2.5e-05 -4.6e-08 4.6e-08 -8.9e-16 0.0e+00
```

## 停止准则

方法可以因三种检验之一而停止，而每种检验都可能造成误判。

1. 步长检验 $\lvert x_{n + 1} - x_n \rvert \le \tau$。对于收敛速率 $C$ 的线性方法，误差约为步长的 $C/(1 - C)$ 倍；当 $C$ 接近 1 时，这个倍数很大。
2. 残差检验 $\lvert f(x_n) \rvert \le \tau$。它取决于 $f$ 的尺度：误差约为 $\lvert f(x_n) \rvert / \lvert f'(p) \rvert$；当 $f$ 平缓时，这个误差很大。
3. 括号检验 $b - a \le \tau$。此法安全，因为根位于括号内，但割线法从未通过此检验。

好的程序在有区间时使用区间检验，并采用像 $\tau = 4u \lvert x \rvert + t$ 这样的相对容差，同时设置步数上限。

::: pitfall pit:nle-residual
残差小并不一定误差小。对于$f(x) = (x - 1)^{10}$，每个满足 $\lvert x - 1 \rvert < 0.063$ 的 $x$ 都有 $\lvert f(x) \rvert < 10^{-12}$。
:::

::: check chk:nle-brackets
1. 对$x^2 - 2$从区间$[1, 2]$出发，做一步试位法。
2. 对凸的增函数，兰兰为什么总让一端保持不动？
3. 三种停止检验中，哪种是区间法总能使用的？为什么它可靠？
:::
