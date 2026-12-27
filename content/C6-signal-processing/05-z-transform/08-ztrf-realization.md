---
title: 系数的舍入
---

我们设计了一个八阶的陡峭低通滤波器，把它的系数四舍五入到小数点后四位，然后启动它。输出无界增长。哪里出了问题？

## 一个陡峭的滤波器

这个滤波器让频率不超过$\omega_c = 0.05\pi$的频段通过。我们使用平方增益
$$ |G(i\Omega)|^2 = \frac{1}{1 + e^2\, T_8(\Omega/\Omega_c)^2} , \qquad \Omega_c = \tan\frac{\omega_c}{2} , $$ {#eq:ztrf-chebyshev}
其中$T_8$是8次切比雪夫多项式（@def:bap-chebyshev-t）。当$|\Omega| \le \Omega_c$时，平方增益在$1$与$\frac{1}{1 + e^2}$之间变动，而在$T_8$之外迅速增大。我们选取比增益1低$-0.5$dB 的较低值，即$1 + e^2 = 10^{0.05}$和$e = 0.34931$。这是一种切比雪夫滤波器。

它的极点由$T_8(\cos u) = \cos 8u$得出，该式对复变量$u$也成立。取$\mu = \frac18 \operatorname{arsinh}\frac1e$和$\theta_k = \frac{(2k-1)\pi}{16}$，左半平面内的极点就是
$$ s_k = \Omega_c\, (-\sinh\mu\, \sin\theta_k + i\cosh\mu\, \cos\theta_k) , \qquad k = 1, \dots, 8 . $$ {#eq:ztrf-chebyshev-poles}
确实，$s_k = i\Omega_c \cos(\theta_k - i\mu)$，且$\cos(8\theta_k - 8i\mu) = \pm i\sinh 8\mu = \pm\frac ie$，因此在那里满足$1 + e^2 T_8^2 = 0$。双线性变换给出递推关系。由于通带很窄，所有极点都靠近$z = 1$。最大的模是$0.9932$，所以滤波器是稳定的。

## 一个滤波器的两种形式

::: definition def:ztrf-sections (直接形式，二阶节) {lean="none: the direct form and the second-order sections are a description of a computation, a cascade of recursions with real coefficients, and not a mathematical statement to state in Lean"}
递推关系的*直接形式*按原样计算@eq:ztrf-recursion。**二阶节**是一种递推关系，满足$M \le 2$、$N \le 2$，且系数都是实数。分节实现的滤波器让信号依次通过若干节，一节接一节。
:::

由@prop:ztrf-rules[(e)]可知，链路的传递函数是乘积形式。每一个实递推关系都可以写成这种形式，因为实多项式$A$和$B$可分解为次数不超过2的实因式的乘积。

::: algorithm alg:ztrf-sections (按二阶节运行滤波器)
1. 输入：一个信号$x$，以及各节的抽头$b_0, b_1, b_2$和系数$a_1, a_2$。
2. 对每一节：先取$u = v = 0$，然后对每个样本依次取$x$：
3. | 让 $y = b_0 x + u$
4. | 将$u$替换为$b_1 x + a_1 y + v$，并将$v$替换为$b_2 x + a_2 y$
5. | 输出$y$是下一节的输入
6. 输出：最后一节的输出。
:::

```go file=examples/C6/ztransform/sections.go region=sections
y := append([]float64(nil), x...)
for _, s := range sections {
    u, v := 0.0, 0.0
    for n, in := range y {
        out := s.B[0]*in + u
        u = s.B[1]*in + s.A[0]*out + v
        v = s.B[2]*in + s.A[1]*out
        y[n] = out
    }
}
return y
```

每一节存储两个数，每个样本需要五次乘法，所以8阶滤波器需要$20$次，而直接形式需要$17$次。

现在只对系数$a_j$进行舍入。（这些抽头有一个公因子，我们把它留在外面。）在直接形式中，这些系数为$7.7714, -26.4727, 51.6260, \dots, -0.8353$，四舍五入到小数点后四位。最大极点从模$0.9932$移到$1.1839$，滤波器变得不稳定。在各节中，最大的模仍是$0.9932$。见@fig:ztrf-rounding。

::: figure fig:ztrf-rounding {fig=c6-ztrf-rounding width=1}
8阶滤波器在$z = 1$附近的极点，以及单位圆的一部分。圆圈：精确的极点。叉号：四舍五入到小数点后四位后的极点。（a）直接形式。三个舍入后的极点位于圆外，一个位于$1$处。（b）二阶节。叉号都位于精确极点所在的圆圈内。
:::

## 极点移动多远

::: proposition prop:ztrf-sensitivity (简单根的运动) {lean="none: the motion of a simple root under small changes of the coefficients needs the implicit function theorem for polynomials with a bound in a disc, which Mathlib does not give in this form"}
设$P(z) = z^N + c_1 z^{N-1} + \dots + c_N$有单根$p$，其余根为$p_2, \dots, p_N$。存在$\varepsilon_0 > 0$、$\rho > 0$和$C$，具有如下性质：若系数变为$c_k + e_k$，且$\varepsilon = \max_k |e_k| \le \varepsilon_0$，则新多项式恰好有一个根$\tilde p$，满足$|\tilde p - p| < \rho$，
$$ \Big|\, \tilde p - p + \frac{\sum_{k=1}^{N} e_k\, p^{N-k}}{\prod_{j=2}^{N} (p - p_j)} \,\Big| \le C \varepsilon^2 . $$ {#eq:ztrf-sensitivity}
:::

所以在一个$c_k$中的误差$e$会使根移动约$-e\, p^{N-k}$除以它到其余各根的距离之积。对于递推关系$c_k = -a_k$，在$a_k$中的误差会使极点移动相同的量，符号为$+$。这就是带余项的根移位@eq:flp-root-shift。证明见@exr:ztrf-sensitivity。

::: example ex:ztrf-sensitivity (两种形式，两个乘积)
对于8阶滤波器，极点$0.9656 + 0.0304i$在近距离内有七个邻近极点，且$1/\prod_j |p - p_j| = 6.4 \cdot 10^6$。四舍五入到四位小数，每个系数的误差可达$5 \cdot 10^{-5}$。于是一阶项可能大于$300$，所以这个估计说明不了什么，极点可能移得很远。程序发现，从九位小数起就能得到稳定的直接形式。在二阶节中，同一个极点只有一个邻近极点，即它的共轭极点，距离为$2 \cdot 0.0304 = 0.0608$。该因子为$16.4$，极点移动小于$0.002$。
:::

系数到根的映射在根彼此接近时具有较大的条件数。因此，设计时用因式，存储时用因式，运行时用因式。

::: check chk:ztrf-realization
1. 节$y[n] = 1.8\, y[n-1] - 0.8181\, y[n-2] + x[n]$的极点是$0.9 \pm 0.09i$。在一阶近似下，$a_2$中的误差$0.001$会使极点$0.9 + 0.09i$移动多少？
2. 为何命题要求一个单根？看$z^2 - e$中当$e > 0$较小时的情况。
3. 十段需要每样本多少次乘法？相同滤波器的直接形式需要多少次乘法？
:::
