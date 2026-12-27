---
title: Banach 空间中的牛顿法
---

逆函数定理的证明解决了$f(x) = y$这一问题，其固定导数为$A = Df(a)$。牛顿法则使用当前点的导数。N1 证明了它对实值函数具有二次收敛性（@thm:newton-quadratic）。相同的证明在巴拿赫空间中成立，其中用中值不等式代替了泰勒公式。

## 二次收敛

设$f \colon U \to Y$为$C^1$。从$x \in U$出发，当$Df(x)$可逆时，牛顿步为
$$ N(x) = x - Df(x)^{-1} f(x) . $$ {#eq:bder-newton-step}
实际上我们并不计算逆矩阵。我们解线性方程 $Df(x) s = -f(x)$ 求出步长 $s$，并代入 $N(x) = x + s$。

::: theorem thm:bder-newton (牛顿法收敛是二次的)
设$X$和$Y$为巴拿赫空间，设$U \subseteq X$为开集，设$f \colon U \to Y$为$C^1$，且设$p \in U$满足$f(p) = 0$和$Df(p)$可逆。设$\beta = \lVert Df(p)^{-1} \rVert$，设$B(p, \rho) \subseteq U$，设$Df$在$B(p, \rho)$上关于$L > 0$满足利普希茨条件。设$r = \min(\rho, 1/(4\beta L))$。则对每个$x_0 \in B(p, r)$，牛顿迭代$x_{k+1} = N(x_k)$均有定义，位于$B(p, r)$内，并满足
$$ \lVert x_{k+1} - p \rVert \le 2 \beta L \, \lVert x_k - p \rVert^2 \le \tfrac12 \lVert x_k - p \rVert . $$ {#eq:bder-newton-quadratic}
所以 $x_k \to p$。
:::

::: proof
设 $x \in B(p, r)$。则 $\lVert Df(x) - Df(p) \rVert \le L \lVert x - p \rVert < 1/(4\beta)$。由 @prop:bder-inverse-operators可知，$Df(x)$可逆。
$$ \lVert Df(x)^{-1} \rVert \le \frac{\beta}{1 - \frac14} = \frac{4\beta}{3} . $$
因为 $f(p) = 0$，
$$ N(x) - p = Df(x)^{-1} \big( Df(x)(x - p) - f(x) + f(p) \big) = Df(x)^{-1} \big( f(p) - f(x) - Df(x)(p - x) \big) . $$
球 $B(p, r)$ 是凸的。在从 $x$ 到 $p$ 的线段上，有 $\lVert Df(z) - Df(x) \rVert \le L \lVert x - p \rVert$，因此 @eq:bder-mean-value 与 $T = Df(x)$ 相结合得到
$$ \lVert f(p) - f(x) - Df(x)(p - x) \rVert \le L \lVert x - p \rVert^2 . $$
因此 $\lVert N(x) - p \rVert \le \frac{4\beta}{3} L \lVert x - p \rVert^2 \le 2\beta L \lVert x - p \rVert^2$。由于 $\lVert x - p \rVert < 1/(4\beta L)$，右边至多为 $\frac12 \lVert x - p \rVert$，所以 $N(x) \in B(p, r)$。对 $k$进行归纳得 @eq:bder-newton-quadratic。
:::

@eq:bder-newton-quadratic表示，当误差较小时，每一步正确的数字位数大约翻倍。令$e_k = 2\beta L \lVert x_k - p \rVert$。则$e_{k+1} \le e_k^2$，因此$e_k \le e_0^{2^k}$。

该定理假定存在一个解$p$。康托罗维奇的一个定理证明了解的存在性，其前提条件仅在开始时进行检验$x_0$。该定理还给出了包含该解的球的半径。

::: theorem thm:bder-kantorovich (坎托罗维奇)
设 $X$ 和 $Y$ 为巴拿赫空间，设 $U \subseteq X$ 为开集，设 $f \colon U \to Y$ 为 $C^1$，且 $Df$ 在 $U$ 上满足利普希茨条件，利普希茨常数为 $L$。设 $x_0 \in U$ 且 $Df(x_0)$ 可逆，设 $\beta = \lVert Df(x_0)^{-1} \rVert$ 和 $\eta = \lVert Df(x_0)^{-1} f(x_0) \rVert$。设
$$ h = \beta L \eta \le \tfrac12 , \qquad t^* = \frac{1 - \sqrt{1 - 2h}}{\beta L} , $$
且设闭球 $\bar B(x_0, t^*)$ 位于 $U$ 内。则从 $x_0$ 出发的牛顿迭代点定义良好，位于 $\bar B(x_0, t^*)$ 内，并收敛于 $f(p) = 0$ 在该球内的一个解 $p$。
:::

我们这里不证明这个定理。证明将迭代过程与实二次方程$q(t) = \frac12 \beta L t^2 - t + \eta$的牛顿法进行比较，其较小根为$t^*$（@exr:bder-kantorovich）。数$\eta$是第一次牛顿步的长度。因此，若第一步较短，即$\beta$较小，且$L$也较小，则可得到一个接近$x_0$的解。

## 网格上的边界值问题

我们回到 $-u'' = \lambda e^u$，加入 $u(0) = u(1) = 0$，来自 @ex:bder-integral-equation。选取 $n$个内部点 $x_i = i h$，满足 $h = 1/(n + 1)$，并将 $u''(x_i)$替换为二阶差分。引入 $u_0 = u_{n+1} = 0$后，问题转化为在 $\mathbb{R}^n$中的方程组 $F(u) = 0$。
$$ F_i(u) = \frac{-u_{i-1} + 2 u_i - u_{i+1}}{h^2} - \lambda e^{u_i} \qquad (i = 1, \dots, n) . $$
导数$DF(u)$是主对角线上为$2/h^2 - \lambda e^{u_i}$、其相邻位置为$-1/h^2$的三对角矩阵。一个三对角方程组可通过消元在约$8n$次运算内求解，且不会产生填充。

::: algorithm alg:bder-newton (牛顿法用于离散问题)
1. 给定 $\lambda$, $n$, 起始值 $u \in \mathbb{R}^n$ 和容差 $\tau$
2. 设 $h = 1/(n + 1)$
3. 重复
4. | 设置 $f_i = -F_i(u)$ 为 $i = 1, \dots, n$
5. | 将 $b_i = 2/h^2 - \lambda e^{u_i}$ 和 $a_i = c_i = -1/h^2$ 用于 $i = 1, \dots, n$
6. | 求解三对角方程组，其对角线为 $a$、$b$、$c$，右端项为 $f$，求出 $s$
7. | 集合 $u = u + s$
8. 直到 $\lVert s \rVert_\infty \le \tau$
9. 返回 $u$
:::

Go 程序`newtonbvp`实现了该算法。第4至7步对应这些代码行，其中`SolveTridiag`实现第6步的消元。

```go file=examples/N3/newtonbvp/newtonbvp.go region=step
f := Residual(lambda, u)
for i := 0; i < n; i++ {
    a[i] = -1 / (h * h)
    b[i] = 2/(h*h) - lambda*math.Exp(u[i])
    c[i] = -1 / (h * h)
    f[i] = -f[i]
}
s, err := SolveTridiag(a, b, c, f)
if err != nil {
    return res, err
}
for i := range u {
    u[i] += s[i]
}
```

对于$\lambda = 1$和$n = 99$，程序找到两个解，如@fig:bder-newton-bvp所示。从开始$u = 0$起，步长分别为$0.1395$、$1.045 \cdot 10^{-3}$、$6.02 \cdot 10^{-8}$，之后约为$10^{-16}$，而$F$的最大范数分别为$1$、$1.02 \cdot 10^{-2}$、$6.28 \cdot 10^{-7}$和$4.39 \cdot 10^{-13}$。比值$1.045 \cdot 10^{-3} / 0.1395^2 = 0.054$和$6.02 \cdot 10^{-8} / (1.045 \cdot 10^{-3})^2 = 0.055$几乎相等，符合@eq:bder-newton-quadratic的预测。该解具有$u(\tfrac12) = 0.140541$。它在网格点处与微分方程的精确解相差$1.42 \cdot 10^{-6}$，误差阶为$h^2$，来自二阶差分。

::: figure fig:bder-newton-bvp {fig=n3-bder-newton-bvp width=0.95}
问题$-u'' = e^u$、$u(0) = u(1) = 0$在$99$个内部点上。（a）两个解，对应极大值$0.1405$和$4.0915$。（b）从$u_0 = 12 x(1 - x)$出发的牛顿法。迭代值$u_1$和$u_2$分别达到极大值$5.80$和$4.94$，迭代过程最终趋近于黑色绘制的上侧解。
:::

上解具有 $u(\tfrac12) = 4.0915$。牛顿法从它附近的初值出发求得该解：从 $12 x(1 - x)$ 开始，迭代的最大值依次为 $3$、$5.80$、$4.94$、$4.46$、$4.15$、$4.094$ 和 $4.091$，九步达到容差 $10^{-12}$。从 $10 x(1 - x)$ 出发，迭代趋向于下解。界 @thm:bder-newton 在解附近成立，但并未说明哪些初值会收敛到哪个解。

一种更简单的方法是所有步骤都使用一个矩阵，就像逆函数定理的证明一样。固定点迭代法$T u_{k+1} = \lambda e^{u_k}$，其中$T$是二阶差分矩阵，在下界解附近是一个压缩映射。@fig:bder-quadratic将其与牛顿法进行比较。其误差每步缩小$0.1145$倍，因此需要约十五步才能达到舍入精度，而牛顿法只需三步即可达到。它只能找到下界解，因为在上界解附近不是压缩映射。

::: figure fig:bder-quadratic {fig=n3-bder-quadratic width=0.62}
下解的误差$\max_i |u_k(x_i) - u(x_i)|$，由$u_0 = 0$得，以对数尺度表示。牛顿法（点状）的误差为$0.1405$、$1.0 \cdot 10^{-3}$和$6.0 \cdot 10^{-8}$，之后达到舍入水平。不动点迭代（方块状）每步约增加一位有效数字，其比值为$0.1145$。
:::

::: check chk:bder-newton
1. 对$f(A) = A^2 - C$在$L(X)$处进行一个牛顿步，其中步长$S$解一个关于$S$的线性方程。该方程是什么？
2. 在@thm:bder-newton中令$\beta = 1$，$L = 2$和$\lVert x_0 - p \rVert = 0.1$。限定$\lVert x_3 - p \rVert$。
3. 对于离散问题$\lambda = 0$，证明从任意初始点进行一次牛顿迭代可得解$u = 0$。
:::
