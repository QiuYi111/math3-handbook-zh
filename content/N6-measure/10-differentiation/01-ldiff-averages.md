---
title: 球上的平均值
---

在$\mathbb{R}^n$中取欧几里得范数$|x|$，设$B(x, r) = \{ y : |y - x| < r \}$为以$x$为中心、半径为$r > 0$的开球。由@prop:omeas-dilation知，$m(B(x, r)) = r^n m(B(0, 1))$。在$\mathbb{R}$上，这个球就是长度为$2r$的区间$(x - r, x + r)$。要对$f$在每个球上取平均，$f$必须在有界集上可积，但在整个$\mathbb{R}^n$上不可积。

::: definition def:ldiff-locally-integrable (局部可积函数)
设$f : \mathbb{R}^n \to \mathbb{R}$是可测函数。如果对每个紧集$K \subseteq \mathbb{R}^n$都有$\int_K |f| \, dm < \infty$，就称它是**局部可积**的。这些函数构成空间$L^1_{\mathrm{loc}}(\mathbb{R}^n)$。
:::

连续函数是局部可积的；由$K$上的赫尔德不等式（@thm:lsp-holder）可知，满足$1 \le p \le \infty$的每个$f \in L^p(\mathbb{R}^n)$也是局部可积的。函数$1 / |x|$在$\mathbb{R}$上不是局部可积的，因为它在$[-1, 1]$上的积分是无穷大。对$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$、$x \in \mathbb{R}^n$和$r > 0$，$f$在$B(x, r)$上的平均值为
$$ A_r f(x) = \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm . $$ {#eq:ldiff-average}
在$\mathbb{R}$中，它取$h = r$，就是第一章的窗口平均值$A_h f$，因为窗口的两端构成一个零集。@fig:ldiff-averages将其画成矩形的高度。

::: figure fig:ldiff-averages {fig=n6-ldiff-averages width=0.95}
左图：连续函数$f(x) = 1 + \frac12 \sin 3x + \frac{x}{4}$（墨色），以及覆盖在窗口$(x_0 - r, x_0 + r)$上的矩形。矩形的参数为$x_0 = 1$和$r = 0.6$，它与$f$下方的区域面积相同，高度为$A_r f(x_0) \approx 1.288$。右图：$A_r f(x_0)$关于$r$的曲线（强调色）。它趋于$f(x_0) \approx 1.321$，并且始终位于虚线曲线$f(x_0) \pm \omega(r)$之间，其中$\omega(r)$是$|f(y) - f(x_0)|$在窗口上的最大值。
:::

::: proposition prop:ldiff-continuous-averages (连续函数的平均值)
设 $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。

1. 对于每一个$r > 0$，函数$x \mapsto A_r f(x)$在$\mathbb{R}^n$上连续。
2. 如果$f$在$x$处连续，则当$r \to 0$时$A_r f(x) \to f(x)$。
3. 如果$f$一致连续，则$A_r f \to f$在$\mathbb{R}^n$上一致成立，当$r \to 0$时。
:::

::: proof
因为 $\int_{B(x, r)} f(x) \, dy = f(x) \, m(B(x, r))$，
$$ |A_r f(x) - f(x)| \le \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy \le \sup_{|y - x| < r} |f(y) - f(x)| . $$ {#eq:ldiff-average-error}
上确界在$0$处趋于，当$f$在$x$点连续时；且在$x$上一致趋于，当$f$一致连续时。这证明了第2和第3部分。

对于第 1 部分，令$x_k \to x$。对每个小的$\delta > 0$，球面$\{ y : |y - x| = r \}$位于$B(x, r + \delta) \setminus B(x, r - \delta)$中，后者是一个测度为$((r + \delta)^n - (r - \delta)^n) \, m(B(0, 1))$的集合。因此该球面是零测集；对于不在其上的$y$，有$\mathbf{1}_{B(x_k, r)}(y) \to \mathbf{1}_{B(x, r)}(y)$。当$|x_k - x| < 1$时，函数$f \mathbf{1}_{B(x_k, r)}$被$|f| \mathbf{1}_{B(x, r + 1)}$所界，而后者可积。控制收敛定理（@thm:mct-dominated）给出$\int_{B(x_k, r)} f \to \int_{B(x, r)} f$以及$m(B(x_k, r)) = m(B(x, r))$。
:::

对于有跳跃的函数，极限可能与$f(x)$不同：对$f = \mathbf{1}_{[0, 1]}$，当$r \le 1$时$A_r f(0) = \frac12$（@fig:riem-milestone）。平均值也看不见零测集。对$f = \mathbf{1}_{\mathbb{Q}}$，每个平均值都是$0$，所以在每个有理数$x$处极限为$0 \ne f(x)$。我们最多只能期望，对几乎每个$x$，极限等于$f(x)$。

::: check chk:ldiff-averages
1. 求$f(x) = x^2$在$\mathbb{R}$上的$A_r f(x)$。
2. 在$\mathbb{R}^2$中，令$f$为半平面$\{ (y_1, y_2) : y_1 \ge 0 \}$的指示函数。求$A_r f(0)$。
3. $|x|^{-1/2}$在$\mathbb{R}$上是否局部可积？
:::
