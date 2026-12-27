---
title: 三次样条
---

@fig:itp-spline中的数据是一个阶跃：在$x = 0, 1, \dots, 7$处取$0, 0, 0, 1, 1, 1, \frac{1}{2}, \frac{1}{2}$。过这些点的7次多项式在前两个点之间升到$0.96$，而那里数据是平的。这些点的折线没有这种波动；由@eq:itp-error可知，对光滑的$f$，它的误差至多为$h^2 \lVert f'' \rVert_\infty/8$。但折线有尖角。三次样条在每段上仍用低次多项式，又消除了这些尖角。

::: figure fig:itp-spline {fig=c1-itp-spline width=0.9}
八个数据点位于$x = 0, \dots, 7$。黑色曲线：次数为7的插值多项式，会在$0.96$、$-0.36$和$-0.29$处出现震荡，这些位置的数据是平坦的。强调部分：通过相同点的自然三次样条曲线，其值始终介于$-0.2$和$1.2$之间。
:::

## 定义

::: definition def:itp-spline (三次样条)
设$a = x_0 < x_1 < \dots < x_n = b$为结点。在这些结点上的**三次样条函数**是函数$s \in C^2[a, b]$，它在每个$[x_i, x_{i + 1}]$上都是次数不超过3的多项式。一个**自然三次样条函数**还具有$s''(a) = s''(b) = 0$。
:::

::: lean def:itp-spline
:::

这个名字来自薄木尺——样条，制图员用它贴着钉子弯曲；勋伯格给出了它的数学定义[@schoenberg1946]。数一下插值样条的条件：$n$段三次多项式共有$4n$个系数；节点处的函数值，以及$n - 1$个内部节点处$s'$和$s''$的连续性，共给出$2n + 2(n - 1) = 4n - 2$个条件。还剩两个条件，两端各一个。自然样条在两端取$s'' = 0$。

设$h_i = x_{i + 1} - x_i$，设$d_i = (y_{i + 1} - y_i)/h_i$为弦的斜率，设$M_i = s''(x_i)$为未知的二阶导数。在$[x_i, x_{i + 1}]$上，函数$s''$是线性的，从$M_i$到$M_{i + 1}$。两次积分并代入值$y_i, y_{i + 1}$可得
$$ s(x) = M_i \frac{(x_{i + 1} - x)^3}{6 h_i} + M_{i + 1} \frac{(x - x_i)^3}{6 h_i} + \Bigl( \frac{y_i}{h_i} - \frac{M_i h_i}{6} \Bigr) (x_{i + 1} - x) + \Bigl( \frac{y_{i + 1}}{h_i} - \frac{M_{i + 1} h_i}{6} \Bigr) (x - x_i) . $$ {#eq:itp-spline-piece}
对任意的$M_i$，这个$s$连续且$s''$也连续。在$x_i$处，右导数为$d_i - h_i (2 M_i + M_{i + 1})/6$，左导数为$d_{i - 1} + h_{i - 1} (M_{i - 1} + 2 M_i)/6$。两者相等当且仅当
$$ h_{i - 1} M_{i - 1} + 2 (h_{i - 1} + h_i) M_i + h_i M_{i + 1} = 6 (d_i - d_{i - 1}), \qquad i = 1, \dots, n - 1 . $$ {#eq:itp-spline-system}

::: proposition prop:itp-spline-system (样条系统) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
对任意节点和函数值，存在唯一的自然三次样条$s$，满足$s(x_i) = y_i$。其二阶导数$M_1, \dots, M_{n - 1}$满足@eq:itp-spline-system和$M_0 = M_n = 0$。
:::

::: proof
由上面的推导，$s$是自然插值样条，当且仅当它的$M_i$满足该方程组。方程组的矩阵是三对角的，每行的对角元$2(h_{i - 1} + h_i)$大于其余元素绝对值之和$h_{i - 1} + h_i$。设$A M = 0$，取绝对值最大的$\lvert M_i \rvert$。由第$i$行得$2 (h_{i - 1} + h_i) \lvert M_i \rvert \le h_{i - 1} \lvert M_{i - 1} \rvert + h_i \lvert M_{i + 1} \rvert \le (h_{i - 1} + h_i) \lvert M_i \rvert$，故$M_i = 0$，从而$M = 0$。所以$A$非奇异。
:::

第七章说明，对于这样的矩阵，高斯消元法无需行交换且保持稳定。对于三对角矩阵，其计算量为$O(n)$次运算。该程序设置@eq:itp-spline-system的各行以及自然末端行$M_0 = M_n = 0$：

```go file=examples/C1/interp/spline.go region=spline-natural
for i := 1; i < n; i++ { // row i: the slopes of the two pieces agree at x_i
    sub[i], dia[i], sup[i] = h[i-1], 2*(h[i-1]+h[i]), h[i]
    r[i] = 6 * ((y[i+1]-y[i])/h[i] - (y[i]-y[i-1])/h[i-1])
}
dia[0], dia[n] = 1, 1 // natural ends: M_0 = M_n = 0
```

对于结点 $0, 1, 2, 3, 4$ 和值 $0, 1, 0, 1, 0$，示例打印出 $M_i$ 和 $s(0.5)$：

```text
[0 -4.285714285714286 5.142857142857142 -4.285714285714286 0]
0.7679
```

这里 $d_i = \pm 1$，各行 $4 M_1 + M_2 = -12$、$M_1 + 4 M_2 + M_3 = 12$、$M_2 + 4 M_3 = -12$给出 $M_1 = M_3 = -\frac{30}{7}$ 和 $M_2 = \frac{36}{7}$。

## 其他边界条件

如果斜率$s'(a) = f'(a)$和$s'(b) = f'(b)$已知，就用它们构造夹持三次样条。上面的斜率公式给出边界行的方程
$$ 2 h_0 M_0 + h_0 M_1 = 6 (d_0 - f'(a)), \qquad h_{n - 1} M_{n - 1} + 2 h_{n - 1} M_n = 6 (f'(b) - d_{n - 1}) , $$
且方程组仍然对角占优。`Spline`函数为此情况接受一个标志。没有斜率时，非结点条件要求$s'''$在$x_1$和$x_{n - 1}$处连续，这样前两段和后两段各是同一个三次多项式。这两个条件能复现任意三次多项式，而自然条件不能。

## 最小曲率

自然样条具有一个解释其名称的性质。

::: theorem thm:itp-holladay (霍拉代定理) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
设$s$是自然三次样条，满足$s(x_i) = y_i$，其中$i = 0, \dots, n$，且$n \ge 1$。对任意满足$g(x_i) = y_i$的$g \in C^2[a, b]$，
$$ \int_a^b s''(x)^2 \, dx \le \int_a^b g''(x)^2 \, dx , $$
仅当$g = s$@holladay1957时取等。
:::

::: proof
代入 $e = g - s$。于是 $\int g''^2 = \int s''^2 + 2 \int s'' e'' + \int e''^2$，所以只需证明 $\int_a^b s'' e'' = 0$。分部积分得 $\int_a^b s'' e'' = \bigl[ s'' e' \bigr]_a^b - \int_a^b s''' e'$。第一项是 $0$，因为 $s''(a) = s''(b) = 0$。在 $(x_i, x_{i + 1})$ 上，函数 $s'''$ 是常数 $c_i$，所以第二项是 $\sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr) = 0$，因为 $e$ 在节点处为零。等式迫使 $\int e''^2 = 0$，所以 $e$ 是线性的，有 $n + 1 \ge 2$ 个零点，故 $e = 0$。
:::

对于细长梁而言，$\int s''^2$近似于弯曲能，因此自然样条是经过各点且能量最小的曲线。这就是为何曲线@fig:itp-spline显得平缓。

## 误差与一个反例

若 $f \in C^4[a, b]$，则固支三次样条满足
$$ \lVert f - s \rVert_\infty \le \frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty , \qquad h = \max_i h_i , $$
同样的结论也适用于非结点样条，其中常数换成 @deboor2001。该软件包的测试在 $[0, \pi]$ 上检查了 $\sin$ 的误差界。阶数 $h^4$ 与三次埃尔米特插值相同，但样条只需函数值。

反例：分段三次埃尔米特插值给出 $C^1$ 函数，但它不一定是三次样条。取 $0, 1, 2$ 处的函数值 $0, 1, 1$ 和斜率 $0, 0, 0$。在 $[0, 1]$ 上，三次多项式为 $3x^2 - 2x^3$，在 $x = 1$ 处二阶导数为 $-6$；在 $[1, 2]$ 上，它是常数 $1$，二阶导数为 $0$。曲率在 $x = 1$ 处跳跃。

::: pitfall pit:itp-natural-ends
自然条件 $s''(a) = s''(b) = 0$ 只是一种猜测。若 $f''(a) \ne 0$，自然样条在两端处的误差阶为 $h^2$，而在中间区域仅为 $h^4$ 阶。当 $f$ 光滑且端点不平坦时，应使用固支端点或非结点端点。
:::

::: check chk:itp-splines
1. 求经过$(0, 0)$、$(1, 1)$、$(2, 2)$的自然三次样条。
2. 函数在$[0, 1]$上等于$x^3$，在$[1, 2]$上等于$3x^2 - 3x + 1$，是否为三次样条？检查$s$、$s'$和$s''$在$x = 1$处的值。
3. 三次函数 $f$ 不满足 $f''(a) \ne 0$，为何其自然样条与 $f$ 不同？
:::
