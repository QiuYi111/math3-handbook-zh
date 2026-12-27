---
title: 有限差分
---

求函数最小值、或用牛顿法解 $f(x) = 0$ 的程序，若手头只有计算 $f$ 的子程序，常常需要 $f'(x)$。由定义 $f'(x) = \lim_{h \to 0} (f(x + h) - f(x))/h$ 可知应取较小的 $h$。对 $f = \exp$，在 $x = 1$ 处取 $h = 10^{-4}$，该商为 $2.7184177$，而 $e = 2.7182818$ 正好是：得到四位正确数字。

## 泰勒定理的公式

::: definition def:qdr-finite-difference (有限差分公式)
设 $k \ge 1$，设 $j_0 < j_1 < \dots < j_r$ 为整数，设 $c_0, \dots, c_r$ 为实数。用差分格式 $j_0, \dots, j_r$ 和系数 $c_i$ 构成的**有限差分公式**，用下式近似导数 $f^{(k)}(x)$：
$$ D_h f(x) = \frac{1}{h^{k}} \sum_{i = 0}^{r} c_i \, f(x + j_i h) . $$
若当 $h \to 0$ 时，对每个具有足够多阶连续导数的 $f$ 都有 $D_h f(x) - f^{(k)}(x) = O(h^{p})$，则它具有阶 $p$。
:::

::: lean def:qdr-finite-difference
:::

用于一阶和二阶导数的三个基本例子是
$$ \frac{f(x + h) - f(x)}{h} , \qquad \frac{f(x + h) - f(x - h)}{2h} , \qquad \frac{f(x + h) - 2 f(x) + f(x - h)}{h^{2}} , $$ {#eq:qdr-basic-differences}
前向差分、中心差分和二阶中心差分。任何公式的系数都来自泰勒定理。展开 $f(x + jh) = \sum_{m} f^{(m)}(x) (jh)^{m}/m!$，使组合 $\sum_i c_i f(x + j_i h)$ 中 $f^{(k)}(x)$ 的系数为 $h^{k}$，而其他低阶导数的系数为 0：
$$ \sum_{i = 0}^{r} c_i \, j_i^{m} = k! \, \delta_{mk} , \qquad m = 0, 1, \dots, r . $$ {#eq:qdr-difference-moments}
这是范德蒙德方程组（@def:itp-vandermonde），其节点 $j_i$ 互不相同，因此恰有一个解。对于差分格式 $-1, 0, 1$ 和 $k = 1$，方程为 $c_0 + c_1 + c_2 = 0$、$-c_0 + c_2 = 1$ 和 $c_0 + c_2 = 0$，所以 $c = (-\frac{1}{2}, 0, \frac{1}{2})$：这就是中心差分。

::: proposition prop:qdr-central-error (差分的截断误差)
设$f$在某个区间上为实数，且满足$[x - h, x + h]$。

1. 若 $f \in C^{2}$，则存在 $\xi \in (x, x + h)$，使 $\dfrac{f(x + h) - f(x)}{h} - f'(x) = \dfrac{h}{2} f''(\xi)$。
2. 若 $f \in C^{3}$，则存在 $\xi \in (x - h, x + h)$，使 $\dfrac{f(x + h) - f(x - h)}{2h} - f'(x) = \dfrac{h^{2}}{6} f'''(\xi)$。
3. 若 $f \in C^{4}$，则存在 $\xi \in (x - h, x + h)$，使 $\dfrac{f(x + h) - 2f(x) + f(x - h)}{h^{2}} - f''(x) = \dfrac{h^{2}}{12} f^{(4)}(\xi)$。
:::

::: proof
1. 由@thm:taylor-lagrange得$f(x + h) = f(x) + h f'(x) + \frac{h^{2}}{2} f''(\xi)$。减去$f(x)$，再除以$h$。
2. 由 @thm:taylor-lagrange，得到 $f(x \pm h) = f(x) \pm h f'(x) + \frac{h^{2}}{2} f''(x) \pm \frac{h^{3}}{6} f'''(\xi_\pm)$，其中 $\xi_+ \in (x, x + h)$，$\xi_- \in (x - h, x)$。两式相减再除以 $2h$，得 $f'(x) + \frac{h^{2}}{6} \cdot \frac{1}{2} (f'''(\xi_+) + f'''(\xi_-))$。由介值定理，连续函数 $f'''$ 的两个函数值的平均值，就是它们之间的某个值 $f'''(\xi)$。
3. 同样的论证多取一项：两个展开式相加至四阶，奇次项相消，剩下 $2 f(x) + h^{2} f''(x) + \frac{h^{4}}{24} (f^{(4)}(\xi_+) + f^{(4)}(\xi_-))$。
:::

::: lean prop:qdr-central-error
:::

所以前向差分是 1 阶，两个中心差分是 2 阶。中心差分与前向差分一样，只用到 $f$ 的两个值，却因对称性提高了一阶。

```go file=examples/C1/quad/quad.go region=central
return (f(x+h) - f(x-h)) / (2 * h)
```

Richardson 外推（@eq:num-richardson）在此同样适用，正如它在 N1 中用于梯形法则一样。中心差分的误差为 $c_2 h^{2} + c_4 h^{4} + \dots$，只含偶次幂，所以 $(4 D_{h/2} - D_h)/3$ 是 4 阶的。写成差分格式为 $(f(x - 2h) - 8 f(x - h) + 8 f(x + h) - f(x + 2h))/(12 h)$，它也可由 @eq:qdr-difference-moments 得到。

## 舍入误差与最佳步长

$e^{x}$在$x = 1$处的误差表显示了@fig:qdr-opening的问题：

| $h$ | $10^{-2}$ | $10^{-4}$ | $10^{-6}$ | $10^{-8}$ | $10^{-10}$ | $10^{-12}$ |
| --- | --- | --- | --- | --- | --- | --- |
| 前向 | $1.4 \cdot 10^{-2}$ | $1.4 \cdot 10^{-4}$ | $1.4 \cdot 10^{-6}$ | $6.6 \cdot 10^{-9}$ | $1.5 \cdot 10^{-6}$ | $4.3 \cdot 10^{-4}$ |
| 中心 | $4.5 \cdot 10^{-5}$ | $4.5 \cdot 10^{-9}$ | $1.6 \cdot 10^{-10}$ | $6.6 \cdot 10^{-9}$ | $6.7 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

计算值 $\hat{f}(x \pm h)$ 的相对误差约为 $u$，而分子是两个相近数的差。这就是 @def:flp-cancellation 所说的相消误差：分子的绝对误差保持在 $u \lvert f \rvert$ 附近，而分子本身却按 $h$ 缩小。

::: proposition prop:qdr-best-step (最佳步长)
设$\lvert f \rvert \le M_0$和$\lvert f''' \rvert \le M_3$在$x$附近，设$x \pm h$为浮点数，且计算值满足$\hat{f}(x \pm h) = f(x \pm h)(1 + \delta_\pm)$，其中$\lvert \delta_\pm \rvert \le \varepsilon$。如果减法和除法都精确计算，则计算出的中心差分$\hat{D}$满足
$$ \lvert \hat{D} - f'(x) \rvert \le \frac{M_3 h^{2}}{6} + \frac{\varepsilon M_0}{h} . $$ {#eq:qdr-best-step}
该界在$h_* = (3 \varepsilon M_0/M_3)^{1/3}$处最小，此时等于$\frac{3}{2} \varepsilon M_0/h_*$，数量级为$\varepsilon^{2/3}$。
:::

::: proof
$\hat{D} - D_h = (f(x + h) \delta_+ - f(x - h) \delta_-)/(2h)$，其大小至多为$2 \varepsilon M_0/(2h)$。再加上@prop:qdr-central-error的截断误差。$g(h) = M_3 h^{2}/6 + \varepsilon M_0/h$的导数为$M_3 h/3 - \varepsilon M_0/h^{2}$，它在$h_*$处为零。此时有$M_3 h_*^{2}/6 = \frac{1}{2} \varepsilon M_0/h_*$，所以$g(h_*) = \frac{3}{2} \varepsilon M_0/h_*$。
:::

::: lean prop:qdr-best-step
:::

对于$e^{x}$在$1$处，取$\varepsilon = u = 1.1 \cdot 10^{-16}$和$M_0 = M_3 = e$时，最佳步长是$h_* = (3u)^{1/3} = 6.9 \cdot 10^{-6}$，误差界为$6.6 \cdot 10^{-11}$。在$h = 10^{-5}$和$10^{-6}$处测得的误差分别为$5.9 \cdot 10^{-11}$和$1.6 \cdot 10^{-10}$。对前向差分做同样的论证，得到误差界$M_2 h/2 + 2\varepsilon M_0/h$，最佳步长为$2 (\varepsilon M_0/M_2)^{1/2}$，误差阶为$\sqrt{\varepsilon}$。在双精度下，规则如下：前向差分取$h \approx \sqrt{u}$时约有8位有效数字，中心差分取$h \approx u^{1/3}$时约有10位有效数字。阶数为$p$的公式取$h \approx u^{1/(p + 1)}$时约有$u^{p/(p + 1)}$位有效数字，所以高阶方法有帮助，但无法达到完全准确。

反例：当$f$是带有相对噪声$\varepsilon = 10^{-3}$的测量数据时，中心差分用最佳步长只能得到约$\varepsilon^{2/3} = 10^{-2}$位有效数字，即两位。求导会放大噪声，无论选用哪种公式，都无法解决这个问题。

## 复步长法

如果计算$f$的程序也接受复数参数，就可以避免做减法。

::: definition def:qdr-complex-step (复步导数)
设$f$在实点$x$周围的一个圆盘内解析，并且在实轴上取实值。对于实数$h > 0$，**复步导数**为
$$ D^{\mathrm{cs}}_h f(x) = \frac{\operatorname{Im} f(x + ih)}{h} . $$
:::

::: lean def:qdr-complex-step
:::

在$x$处的泰勒级数的系数都是实数，所以
$$ f(x + ih) = f(x) - \frac{h^{2}}{2} f''(x) + \dots + i \Bigl( h f'(x) - \frac{h^{3}}{6} f'''(x) + \dots \Bigr) , $$
且$D^{\mathrm{cs}}_h f(x) = f'(x) - \frac{h^{2}}{6} f'''(x) + O(h^{4})$。截断误差与中心差分的截断误差相同，但这里没有两个数相减：虚部是直接计算出来的，相对误差很小。所以$h$可以取任意小。对于$e^{x}$，复步导数公式给出$e \sin h/h$；在@fig:qdr-opening中，它的误差按$h^{2}$减小，在$h = 10^{-7}$处为$4.4 \cdot 10^{-15}$，对所有更小的$h$，误差为0或一个舍入单位。@exr:qdr-complex-step-error使这一论证变得严格。

```go file=examples/C1/quad/quad.go region=complex-step
return imag(f(complex(x, h))) / h
```

对于$f(z) = z^{2}$在$x = 3$处，$\operatorname{Im}(3 + ih)^{2}/h = 6h/h = 6$对每个$h$都成立：该公式对二次多项式是精确的。

::: pitfall pit:qdr-complex-step-code
复步长法要求计算$f$的程序能把$z$当作复数来计算一个解析函数。如果程序使用了$\lvert z \rvert$、$\bar{z}$，或`if x > 0`这类对复数参数的比较，这一性质就会被破坏。例如$f(z) = z \bar{z}$在实轴上等于$x^{2}$，但复步长法返回的是$0$，而不是$2x$。应改用$z^{2}$代替。
:::

::: check chk:qdr-differences
1. 用@prop:qdr-central-error预测对$e^{x}$在$1$处、取$h = 10^{-3}$时前向差分的误差。
2. 为什么对$e^{x}$在$1$处用中心差分时，取$h = 10^{-12}$比取$h = 10^{-4}$的结果更差？
3. 计算$f(z) = z^{3}$在$x = 1$处、取$h = 0.1$时的复步导数，并与$f'(1) = 3$比较。
:::
