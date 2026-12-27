---
title: 数值方法
---

很少有边值问题的解能用闭式表示。打靶法把问题化为初值问题，再求一个一元函数的根。有限差分法用差分代替导数，并求解一个线性方程组。

## 打靶法

设$y'' = f(t, y, y')$在$[a, b]$上成立，且$y(a) = \alpha$和$y(b) = \beta$。是数$m$，令$y(t; m)$解初值问题，满足$y(a) = \alpha$和$y'(a) = m$，并令
$$ F(m) = y(b; m) - \beta . $$ {#eq:bvp-miss}
边值问题的解是满足$F(m) = 0$的函数$y(\cdot\,; m)$。**打靶法**用初值问题求解器计算$F$，再用一元方程求根方法（如二分法或割线法）求其根。

::: proposition prop:bvp-shooting (偏差作为斜率的函数)
设$f$属于$C^1$类，且$y(\cdot\,; m)$在$[a, b]$上关于斜率$m$在开区间$I$内存在。

1. $F$在$I$上可微，且$F'(m) = z(b)$，其中$z$满足变分方程
$$ z'' = f_y(t, y, y') \, z + f_{y'}(t, y, y') \, z' , \qquad z(a) = 0 , \quad z'(a) = 1 , $$ {#eq:bvp-variational}
沿着 $y = y(\cdot\,; m)$。
2. 若方程是线性的，即$y'' + p y' + q y = g$，则$F(m) = F(0) + m \, z(b)$，其中$z$满足$z'' + p z' + q z = 0$，且$z(a) = 0$、$z'(a) = 1$。边值问题有且仅有一个解，当且仅当$z(b) \ne 0$；从任意两个不同的斜率$m_0 \ne m_1$出发，用一步割线法即可求得该解。
:::

::: proof
将方程写成系统 $x_1' = x_2$、$x_2' = f(t, x_1, x_2)$，初始值为 $(\alpha, m)$。由@thm:dep-differentiable可知，解关于初始值是$C^1$类函数，且它关于方向$(0, 1)$的导数满足变分系统$z_1' = z_2$、$z_2' = f_y z_1 + f_{y'} z_2$，以及$z(a) = (0, 1)$。这就有@eq:bvp-variational，其中$z = z_1$，且$F'(m) = z_1(b)$。

对于线性方程，$y(t; m) - y(t; 0)$解出满足初始值$0$和$m$的齐次方程，因此它是$m z(t)$，且$F(m) = F(0) + m z(b)$。若$z(b) \ne 0$，则$F$有且仅有一个根。若$z(b) = 0$，则$z$是齐次问题的非零解，且满足$y(a) = y(b) = 0$，@thm:bvp-alternative排除了唯一解。过一个仿射函数图像上两个点的割线，当该函数具有$F(m_0) \ne F(m_1)$时，就是图像本身，因此其根即为$F$的根。
:::

::: algorithm alg:bvp-shooting (用割线法打靶)
1. 输入：函数$f$，端点$a < b$，数值$\alpha$、$\beta$，两个斜率$m_0 \ne m_1$，龙格-库塔步数$n$，容差$\varepsilon$，最大迭代次数$K$
2. 由@eq:bvp-miss计算$F(m_0)$和$F(m_1)$，通过@alg:foe-rk4在系统$y' = v$上进行$n$步，得到$v' = f(t, y, v)$。
3. 对于$k = 1, \dots, K$：
4. $\quad$若 $|F(m_1)| < \varepsilon$，则返回 $m_1$
5. $\quad$若$F(m_1) = F(m_0)$，停止并报错
6. $\quad$设$m_2 = m_1 - F(m_1) \frac{m_1 - m_0}{F(m_1) - F(m_0)}$，然后$m_0 = m_1$、$m_1 = m_2$，并计算$F(m_1)$
7. 失败，停止
:::

本卷的 Go 包`bvp`把该方法实现为函数`Shoot`，它使用第1章的龙格-库塔求解器，对@eq:bvp-miss调用`Miss`。第2步到第6步就是下面这几行代码。

```go file=examples/N4/bvp/bvp.go region=shooting
f0 := Miss(f, a, b, alpha, beta, m0, n)
f1 := Miss(f, a, b, alpha, beta, m1, n)
for k := 0; k < maxit; k++ {
    if math.Abs(f1) < tol {
        return m1, nil
    }
    if f1 == f0 {
        break
    }
    m0, m1 = m1, m1-f1*(m1-m0)/(f1-f0)
    f0, f1 = f1, Miss(f, a, b, alpha, beta, m1, n)
}
```

对于满足$y(0) = 4$和$y(1) = 1$的$y'' = \frac32 y^2$，函数$y = \frac{4}{(1 + t)^2}$满足$y'' = \frac{24}{(1 + t)^4} = \frac32 y^2$和右端值条件，因此斜率$-8$是$F$的根。用割线法从$m_0 = -7$、$m_1 = -9$出发，$6$步即可求得该根。从$m_0 = -30$、$m_1 = -40$出发，该方法$5$步求得第二个根$-35.8585$。方法求得哪个根取决于起点；在不同斜率范围内扫描$F$，如@fig:bvp-opening所示，可以看出有多少个根。

::: pitfall pit:bvp-shooting-unstable (经过增长解的打靶)
打靶法要求$y(b; m)$以合理的方式依赖于$m$。对于$[0, 1]$上满足$y(0) = y(1) = 1$的$y'' = k^2 y$，关于@prop:bvp-shooting的函数$z$为$\sinh(kt)/k$，因此$F'(m) = \sinh(k) / k$。对$k = 50$，这是$5.2 \cdot 10^{19}$。根接近$m = -50$，其双精度舍入误差约为$50 \cdot 1.1 \cdot 10^{-16}$，会使$y(1)$改变约$3 \cdot 10^{5}$。没有任何浮点数斜率能命中目标。解决办法是多重打靶法：在$[a, b]$的若干点处重新启动初值问题并将它们匹配起来[@ascherbook1995, 第4章]；或者一次处理所有点，例如下面要介绍的方法。
:::

## 有限差分

取$n$个等步长$h = \frac{b - a}{n}$，并取$0 \le i \le n$的网格$t_i = a + i h$。由泰勒定理，$C^4$类函数满足
$$ \frac{y(t_{i-1}) - 2 y(t_i) + y(t_{i+1})}{h^2} = y''(t_i) + \frac{h^2}{12} \, y''''(\xi_i) $$ {#eq:bvp-central-difference}
其中某个$\xi_i \in (t_{i-1}, t_{i+1})$。对于带有$y(a) = \alpha$、$y(b) = \beta$的$-y'' + q y = g$，**有限差分法**用差商替换$y''(t_i)$，并求数$y_0, \dots, y_n$，使其满足$y_0 = \alpha$、$y_n = \beta$及
$$ -y_{i-1} + \big( 2 + h^2 q(t_i) \big) y_i - y_{i+1} = h^2 g(t_i) , \qquad 1 \le i \le n - 1 . $$ {#eq:bvp-scheme}
这些是关于$n - 1$的$y_1, \dots, y_{n-1}$个线性方程，每个方程只涉及三个相邻点，所以矩阵是三对角矩阵。对三对角矩阵做高斯消元只会涉及三条对角线，其运算次数约为$n$，而不是$n^3$。这种算法称为托马斯算法。

::: algorithm alg:bvp-tridiagonal (用托马斯算法的有限差分法)
1. 输入：函数$q$、$g$，端点$a < b$，数值$\alpha$、$\beta$，步数$n \ge 2$
2. 设 $h = (b - a)/n$；对 $1 \le i \le n - 1$，设 $l_i = -1$、$d_i = 2 + h^2 q(t_i)$、$u_i = -1$ 和 $r_i = h^2 g(t_i)$；把 $\alpha$ 加到 $r_1$，把 $\beta$ 加到 $r_{n-1}$
3. 设定$m_1 = d_1$和$x_1 = r_1 / m_1$
4. 对$i = 2, \dots, n - 1$：设$c_{i-1} = u_{i-1} / m_{i-1}$、$m_i = d_i - l_i c_{i-1}$和$x_i = (r_i - l_i x_{i-1}) / m_i$
5. 设$y_{n-1} = x_{n-1}$，对于$i = n - 2, \dots, 1$设$y_i = x_i - c_i y_{i+1}$
6. 返回 $y_0 = \alpha$、$y_1, \dots, y_{n-1}$ 和 $y_n = \beta$
:::

在包中，函数`FiniteDifference`建立第2步的各行，

```go file=examples/N4/bvp/bvp.go region=fd
for i := 0; i < k; i++ {
    t := ts[i+1]
    l[i], d[i], u[i] = -1, 2+h*h*q(t), -1
    r[i] = h * h * g(t)
}
r[0] += alpha
r[k-1] += beta
```

函数`Thomas`执行第3步到第5步：索引从$0$开始，并把$y_i$存放在$x_i$的位置。

```go file=examples/N4/bvp/bvp.go region=thomas
m := d[0]
x[0] = r[0] / m
for i := 1; i < n; i++ {
    c[i-1] = u[i-1] / m
    m = d[i] - l[i]*c[i-1]
    x[i] = (r[i] - l[i]*x[i-1]) / m
}
for i := n - 2; i >= 0; i-- {
    x[i] -= c[i] * x[i+1]
}
```

该算法用主元$m_i$做除法，但不寻找更大的主元。当$q \ge 0$时这是安全的。有$m_1 = d_1 \ge 2$；若$m_{i-1} \ge 1$，则$c_{i-1} = -1/m_{i-1}$且$m_i = d_i - 1/m_{i-1} \ge 2 - 1 = 1$。因此所有主元都至少为$1$。当$q = 0$时，主元为$m_i = \frac{i + 1}{i}$。

## 有限差分的误差

数值$y_i$逼近$y(t_i)$，误差阶为$h^2$。证明用的是网格上的@sec:bvp-maximum最大原理。

::: theorem thm:bvp-finite-difference (有限差分的误差)
设$q \ge 0$和$g$在$[a, b]$上连续，且$-y'' + q y = g$、$y(a) = \alpha$、$y(b) = \beta$的解$y$是$C^4$类的，并满足$|y''''| \le M_4$。则系统@eq:bvp-scheme连同$y_0 = \alpha$、$y_n = \beta$有且仅有一个解，且
$$ |y_i - y(t_i)| \le \frac{h^2 M_4}{24} (t_i - a)(b - t_i) \le \frac{h^2 (b - a)^2 M_4}{96} , \qquad 0 \le i \le n . $$ {#eq:bvp-fd-error}
:::

::: proof
对$1 \le i \le n - 1$写出$(A w)_i = -w_{i-1} + (2 + h^2 q_i) w_i - w_{i+1}$，其中$q_i = q(t_i)$。先证明离散最大值原理：若对$1 \le i \le n - 1$、$w_0 \le 0$和$w_n \le 0$有$(A w)_i \le 0$，则对所有$i$有$w_i \le 0$。假设$M = \max_i w_i > 0$，令$i$是满足$w_i = M$的最小下标。则$0 < i < n$，并且
$$ (A w)_i = (w_i - w_{i-1}) + (w_i - w_{i+1}) + h^2 q_i w_i \le 0 . $$
三项都至少为$0$，且第一项为正，因为由$i$的选择有$w_{i-1} < M$。矛盾。

如果$w$解了齐次方程组，将$A w = 0$与$w_0 = w_n = 0$结合，应用于$w$和$-w$时得到$w = 0$。因此，方阵方程组@eq:bvp-scheme有且仅有一个解。

设 $Y_i = y(t_i)$ 和 $e_i = Y_i - y_i$。由 @eq:bvp-central-difference 和 $-y'' + q y = g$，
$$ (A Y)_i = h^2 \big( -y''(t_i) + q_i Y_i \big) - \frac{h^4}{12} y''''(\xi_i) = h^2 g(t_i) - \frac{h^4}{12} y''''(\xi_i) , $$
相减得$|(A e)_i| \le \frac{h^4 M_4}{12}$，其中$e_0 = e_n = 0$满足@eq:bvp-scheme。令$W_i = \frac{h^2 M_4}{24} (t_i - a)(b - t_i)$。中心差分对次数不超过$2$的多项式是精确的，因此$-W_{i-1} + 2 W_i - W_{i+1} = -h^2 \cdot \frac{h^2 M_4}{24} \cdot (-2) = \frac{h^4 M_4}{12}$，再结合$h^2 q_i W_i \ge 0$可得$(A W)_i \ge \frac{h^4 M_4}{12}$。所以$A(e - W) \le 0$和$A(-e - W) \le 0$，两端取值为零。离散最大值原理给出$\pm e_i \le W_i$，即@eq:bvp-fd-error，因为$(t - a)(b - t) \le \frac14 (b - a)^2$。
:::

这个界是@eq:bvp-max-bound的离散形式，其中用差商的误差代替了$g$。@fig:bvp-fd-error对$-y'' + (1 + t) y = g$在$[0, 1]$上进行了测试，其中$g$的选取使得$y = \sin \pi t + t$成立，此时$M_4 = \pi^4$。在$h = \frac14, \frac18, \frac1{16}, \frac1{32}$处的误差依次为$4.57 \cdot 10^{-2}$、$1.12 \cdot 10^{-2}$、$2.79 \cdot 10^{-3}$和$6.98 \cdot 10^{-4}$。每次将$h$减半，误差大约除以$4$，且每个误差都低于这个界$\frac{h^2 \pi^4}{96}$。

::: figure fig:bvp-fd-error {fig=n4-bvp-fd-error width=1.0}
对$[0, 1]$上的$-y'' + (1 + t) y = g$，当精确解为$y = \sin \pi t + t$时，有限差分法在$h = 2^{-2}, \dots, 2^{-10}$上的最大误差，采用对数坐标（以点表示）。虚线为@thm:bvp-finite-difference中的界$\frac{h^2 \pi^4}{96}$。两者的斜率都是$2$。
:::

对于布拉图问题@eq:bvp-bratu，离散格式为$y_{i-1} - 2 y_i + y_{i+1} + h^2 \lambda e^{y_i} = 0$，用牛顿法解这个方程组时，每一步只需解一个三对角方程组。取$\lambda = 1$，经过$400$步，程序包中的函数`Bratu`从起点$y = 0$出发求得下解，从起点$4 \sin \pi t$出发求得上解，如@sec:bvp-nonlinear的表中所示。

::: check chk:bvp-numerics
1. 用打靶法解线性问题$y'' = y$：在$[0, 1]$上满足$y(0) = 0$、$y(1) = 1$。求$F(m)$，以及从$m_0 = 0$出发做第一步割线法所得到的斜率$m_1 = 1$。
2. 在$[0, 1]$上写出$-y'' = 1$的方程组@eq:bvp-scheme，边界值为零，并取$h = \frac14$，然后求解。将结果与$\frac12 t (1 - t)$比较。
3. 当$h$除以$10$时，界@eq:bvp-fd-error如何变化？
:::
