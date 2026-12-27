---
title: 兰兰的方法
---

@sec:nest-heavy-ball中的重球法在非二次的强凸函数上可能失效（@prop:nest-heavy-ball-fails）。1983 年，Nesterov 作了两处改动[@nesterov1983]。他取动量所到达处的梯度，并让动量沿一个固定序列增长。由此，该方法对每个凸的 L-光滑函数都收敛，速率为$1/k^2$，与下界@thm:nest-lower-convex一致。本节中，$f$为凸函数且 L-光滑，有最小值点$x^*$，并且$f^* = f(x^*)$。

## 方法

::: definition def:nest-accelerated (加速梯度法)
设$f$为凸且L-光滑，且设$x_0 \in \mathbb{R}^n$。**加速梯度法**从$y_0 = x_0$和$t_0 = 1$开始，并对$k = 0, 1, 2, \dots$进行迭代。
$$ x_{k+1} = y_k - \frac1L \nabla f(y_k), \qquad t_{k+1} = \frac{1 + \sqrt{1 + 4 t_k^2}}{2}, \qquad y_{k+1} = x_{k+1} + \frac{t_k - 1}{t_{k+1}} \big( x_{k+1} - x_k \big) . $$ {#eq:nest-agd}
:::

::: lean def:nest-accelerated
:::

它也称为 Nesterov 方法。我们采用 Beck 和 Teboulle [@beck2009] 的形式，他们在 FISTA（第 10 章）中把它与近端步骤一起使用。点$y_k$是外推点。数$m_k = (t_k - 1)/t_{k+1}$是第$k$步的动量。

重球法（@eq:nest-heavy-ball）在$x_k$处取梯度。Nesterov 方法先用动量移动到$y_k = x_k + m_{k-1}(x_k - x_{k-1})$，再用该处的梯度修正这一步。如果动量把迭代点推送得太远、冲上了山谷的坡面，$y_k$处的梯度就会发现这一坡面，并把迭代点推回来。

由归纳法可知，$y_k$和$x_k$位于$x_0 + \operatorname{span}\{\nabla f(y_0), \dots, \nabla f(y_{k-1})\}$中。因此该方法是一阶方法（@def:nest-first-order-model），且@sec:nest-lower-bounds的下界适用于它。

## 数列 $t_k$

由于$t_0 = 1$，第一个动量为$m_0 = 0$，所以前两步就是梯度下降的步骤。

::: proposition prop:nest-t-sequence (Nesterov 方法的序列)
$t_k$的@eq:nest-agd满足，对每个$k \ge 0$，
$$ t_{k+1}^2 - t_{k+1} = t_k^2 $$ {#eq:nest-t-identity}
并且
$$ \frac{k + 2}{2} \le t_k \le k + 1 . $$ {#eq:nest-t-bounds}
:::

::: proof
$t_{k+1}$是$s^2 - s - t_k^2 = 0$的较大根，因为根是$(1 \pm \sqrt{1 + 4t_k^2})/2$。这是@eq:nest-t-identity。

以下界为例，用数学归纳法证明。它们在$t_0 = 1$处成立。由于$\sqrt{1 + 4t^2} \ge 2t$对$t \ge 0$成立，有$t_{k+1} \ge (1 + 2t_k)/2 = t_k + \frac12$。由于$\sqrt{1 + 4t^2} \le 1 + 2t$，有$t_{k+1} \le t_k + 1$。把这些步骤代入$t_0 = 1$。
:::

::: lean prop:nest-t-sequence
:::

测验`TestTSequence`检验@eq:nest-t-identity对$k \le 1000$是否成立，而@exr:nest-lean-t-sequence在 Lean 中证明它。借助$t_k \approx (k + 2)/2$，动量是
$$ m_k = \frac{t_k - 1}{t_{k+1}} \approx \frac{k}{k + 3} = 1 - \frac{3}{k + 3} . $$
数$3$出现在@sec:nest-restart的微分方程中。

## 算法

::: algorithm alg:nest-agd (内斯特罗夫方法配合序列$t_k$) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度，常数$L$，起始点$x_0$以及步数$n$。
1. 设定$x = y = x_0$和$t = 1$；记录$f(x)$
2. 对于$k = 0, 1, \dots, n - 1$：
3. | 集合 $g = \nabla f(y)$、$x^+ = y - g/L$ 和 $t^+ = (1 + \sqrt{1 + 4t^2})/2$
4. | 令$y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$，然后$x = x^+$和$t = t^+$
5. | 记录 $f(x)$
6. 返回 $x$ 和记录
:::

函数`AGD`在`examples/C4/accel/`中按该算法执行。其循环体是

```go file=examples/C4/accel/accel.go region=agd
tn := NextT(t)
m := (t - 1) / tn // the momentum coefficient
for i := range x {
    next := y[i] - g[i]/L // a gradient step from the extrapolated point
    y[i] = next + m*(next-x[i])
    x[i] = next
}
t = tn
```

## 速率

::: theorem thm:nest-convex-rate (内斯特罗夫方法的收敛速率) {lean="none: Mathlib has no convergence rates for accelerated methods"}
设$f$为凸函数且具有L-光滑性，其最小值点为$x^*$。迭代序列@eq:nest-agd满足，对每个$k \ge 1$，
$$ f(x_k) - f^* \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$ {#eq:nest-convex-rate}
:::

下界@thm:nest-lower-convex为$3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$，小一个常数因子$64/3$。因此在最坏情况下，没有任何一阶方法能比涅斯托罗夫方法快超过这个因子。梯度下降法，其界限为@thm:gdes-convex-rate，需要大约平方数量的步长。

## 一个李雅普诺夫函数

@thm:gdes-convex-rate的证明使用了值$f(x_k)$递减这一性质，而这里它们并不总是递减（@prop:nest-not-monotone）。一种**方法的李雅普诺夫函数**是根据迭代值计算出的一个数$E_k$，它从一步到下一步不会增加，并且能对误差进行界估。它就像具有摩擦的系统中的能量。

::: proposition prop:nest-lyapunov (不递增的能量) {lean="none: Mathlib has no energy bounds for accelerated methods, and the proof is a long chain of bounds"}
设$f$为凸函数且具有L-光滑性，其最小值点为$x^*$，执行@eq:nest-agd，并记作$v_k = f(x_k) - f^*$。对于$k \ge 1$，设定
$$ u_k = t_{k-1} x_k - (t_{k-1} - 1) x_{k-1} - x^* , \qquad E_k = \frac2L t_{k-1}^2 v_k + \lVert u_k \rVert^2 . $$ {#eq:nest-energy}
然后对每个$E_{k+1} \le E_k$，有$k \ge 1$，且$E_1 \le \lVert x_0 - x^* \rVert^2$。
:::

证明分为三个步骤：一个梯度步的基本不等式，将其应用于$x_k$，并结合权重$t_k - 1$和$1$应用于$x^*$，再乘以$t_k$。在最后一步，恒等式@eq:nest-t-identity将$t_k^2 - t_k$转化为$t_{k-1}^2$，代数得以闭合。@exr:nest-convex-rate-proof列出常规部分。

::: proof
第一步：设 $y^+ = y - \nabla f(y)/L$。在 $y$处满足充分减少条件 @eq:cvxf-sufficient-decrease和一阶条件 @eq:cvxf-first-order，且满足 $\nabla f(y) = -L(y^+ - y)$，对每个 $x$成立。
$$ f(x) - f(y^+) \ge \frac L2 \lVert y^+ - y \rVert^2 + L \langle y^+ - y, y - x \rangle . $$ {#eq:nest-basic}

第二步：固定$k \ge 1$，记$s = t_k \ge 1$，$d = x_{k+1} - y_k$。应用@eq:nest-basic，其中$y = y_k$，分别对$x = x_k$以权重$s - 1$、对$x = x^*$以权重$1$使用它。相加得
$$ (s - 1) v_k - s v_{k+1} \ge \frac{sL}{2} \lVert d \rVert^2 + L \langle d, s y_k - (s - 1) x_k - x^* \rangle . $$

第3步：乘以$s$。左边用$s(s - 1) = t_{k-1}^2$和@eq:nest-t-identity。右边令$a = s d$和$b = s y_k - (s - 1) x_k - x^*$，于是右边为$\frac L2 (\lVert a + b \rVert^2 - \lVert b \rVert^2)$。在@eq:nest-agd中关于$y_k$的更新给出$b = u_k$和$a + b = u_{k+1}$。乘以$2/L$：
$$ \frac2L t_{k-1}^2 v_k - \frac2L t_k^2 v_{k+1} \ge \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 , $$
即$E_{k+1} \le E_k$。对于$E_1$，应用@eq:nest-basic，其中$y = x_0$，$x = x^*$，并用同样的方法配方。
:::

贝克和特博勒从$t_1 = 1$开始［@beck2009，引理4.1］，因此他们的$t_k$就是我们的$t_{k-1}$。

::: proof (@thm:nest-convex-rate的证明)
由@prop:nest-lyapunov，得$\frac2L t_{k-1}^2 v_k \le E_k \le E_1 \le \lVert x_0 - x^* \rVert^2$。由@eq:nest-t-bounds，$t_{k-1} \ge (k + 1)/2$，所以$t_{k-1}^2 \ge (k + 1)^2/4$。因此
$$ f(x_k) - f^* = v_k \le \frac{L \lVert x_0 - x^* \rVert^2}{2 t_{k-1}^2} \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$
:::

## 该方法不具备单调性

::: proposition prop:nest-not-monotone (函数值可能上升) {lean="none: the example needs bounds on nested square roots in the iterates that are long to check in Lean"}
内斯特罗夫方法不是下降法：存在凸的 L-光滑函数和起始点，使得对某些$k$有$f(x_{k+1}) > f(x_k)$。例如，设$f(x) = \frac12 x^2$在$\mathbb{R}$上，取$L = 2$和$x_0 = 1$。则$f(x_5) > f(x_4)$。
:::

::: proof
该函数是 L-光滑的，取$L = 2$，因为$f'' = 1 \le 2$。迭代步为$x_{k+1} = y_k - y_k/2 = y_k/2$。由$t_1 = (1 + \sqrt5)/2$、$t_2 \approx 2.1935$、$t_3 \approx 2.7498$和$t_4 \approx 3.2949$可得动量依次为$m_0 = 0$、$m_1 \approx 0.2818$、$m_2 \approx 0.4340$和$m_3 \approx 0.5311$。迭代点如下：

- $x_1 = 0.5$和$y_1 = x_1$，因为$m_0 = 0$；
- $x_2 = 0.25$ 和 $y_2 = 0.25 - 0.2818 \cdot 0.25 \approx 0.1796$；
- $x_3 \approx 0.0898$ 和 $y_3 \approx 0.0898 - 0.4340 \cdot 0.1602 \approx 0.0202$；
- $x_4 \approx 0.0101$ 和 $y_4 \approx 0.0101 - 0.5311 \cdot 0.0797 \approx -0.0322$；
- $x_5 \approx -0.0161$.

所以$\lvert x_5 \rvert > \lvert x_4 \rvert$，且$f(x_5) \approx 1.3 \cdot 10^{-4} > f(x_4) \approx 5.1 \cdot 10^{-5}$。动量把$y_4$带过了极小值点。
:::

在$E_k$中，差距的上升以$\lVert u_k \rVert^2$的下降为代价。在谷底$\frac12 (x^2 + 100 y^2)$处，上升幅度较大（@fig:nest-ripples）。测试`TestRateAndRestart`在那里验证了$f$在某些步骤上出现上升，并且@eq:nest-convex-rate对$k \le 300$成立。@sec:nest-restart利用这些上升来重启该方法。

## 一个问题中的两个速率

要显示两个界的斜率，一个问题需要在各种尺度上都有曲率，正如第六章中的@eq:gdes-octaves那样。@fig:nest-rates使用
$$ f(x) = \frac12 \sum_{i=1}^{N} \frac{1}{i^2} \Big( x_i - \frac{1}{\sqrt{i}} \Big)^2 \qquad \text{on } \mathbb{R}^N, \ N = 20000 , $$ {#eq:nest-scales}
其中$L = 1$、$f^* = 0$和$\lVert x_0 - x^* \rVert^2 = \sum_{i \le N} 1/i \approx 10.48$取自$x_0 = 0$。在$k = 100$和$k = 1000$之间，$\log f(x_k)$对$\log k$的斜率，梯度下降约为$-1.00$，内斯特罗夫方法约为$-1.95$。在$k = 1000$处，误差分别为$1.25 \cdot 10^{-4}$和$9.6 \cdot 10^{-7}$。

::: figure fig:nest-rates {fig=c4-nest-rates width=0.85}
在对数坐标轴上，步长为$1/L$的梯度下降和内斯特罗夫方法@eq:nest-agd在@eq:nest-scales上从$0$开始。虚线是上界$L \lVert x_0 - x^* \rVert^2/(2k)$和$2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$，斜率分别为$-1$和$-2$。点线是@thm:nest-lower-convex的下界。它只对最坏情况下的函数成立，不对此函数成立，所以内斯特罗夫方法可能穿过它。
:::

::: check chk:nest-method
设$f(x, y) = \frac12 (x^2 + 4y^2)$，其中$L = 4$，从$x_0 = (1, 1)$开始运行@eq:nest-agd。计算$x_1$、$x_2$、$y_2$和$x_3$，并把$f(x_3)$与界@eq:nest-convex-rate以及$f$比较，后者是步长为$1/4$的梯度下降在第3个迭代点处的值。
:::
