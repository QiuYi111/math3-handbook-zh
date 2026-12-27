---
title: 一维的 Koenigs 线性化
---

在一维情形中，吸引不动点不存在共振，且到线性部分的共轭有公式。Koenigs 于 1884 年找到了它 [@koenigs1884]：沿着$x$的轨道趋向不动点，再用乘子的幂作缩放。

::: theorem thm:hgr-koenigs (Koenigs 线性化)
设$f$是靠近$0$在$\mathbb{R}$中的$C^2$映射，具有$f(0) = 0$和$f'(0) = \lambda$，其中$0 < |\lambda| < 1$。则在某个区间$[-r, r]$上，极限
$$ \varphi(x) = \lim_{n \to \infty} \frac{f^n(x)}{\lambda^n} $$ {#eq:hgr-koenigs}
一致存在，$\varphi$是到其像上的$C^1$微分同胚，满足$\varphi(0) = 0$和$\varphi'(0) = 1$，且
$$ \varphi(f(x)) = \lambda \, \varphi(x) . $$ {#eq:hgr-schroeder}
若$\psi$在$0$附近是$C^1$映射，且$\psi(0) = 0$、$\psi'(0) = 1$与$\psi \circ f = \lambda \psi$在$0$附近，则$\psi = \varphi$在$0$附近。
:::

映射$\varphi$是$f$在$0$处的**Koenigs 线性化**，也称为 Koenigs 函数，而@eq:hgr-schroeder是 Schröder 方程。

::: proof
令 $M$ 在 $0$ 附近束缚 $\frac12 |f''|$。泰勒定理给出 $|f(x) - \lambda x| \le M x^2$ 和 $|f'(x) - \lambda| \le 2M|x|$。选择 $r > 0$ 足够小，使得 $\kappa = |\lambda| + Mr$ 满足 $\kappa^2 < |\lambda|$。则 $|f(x)| \le (|\lambda| + M|x|)|x| \le \kappa |x|$ 对于 $|x| \le r$ 成立，因此点 $x_j = f^j(x)$ 满足 $|x_j| \le \kappa^j |x|$。

*收敛性。*设$\varphi_n(x) = x_n / \lambda^n$。则
$$ |\varphi_{n+1}(x) - \varphi_n(x)| = \frac{|f(x_n) - \lambda x_n|}{|\lambda|^{n+1}} \le \frac{M \kappa^{2n} x^2}{|\lambda|^{n+1}} = \frac{M x^2}{|\lambda|} \Big( \frac{\kappa^2}{|\lambda|} \Big)^n . $$
右边是收敛的几何级数，所以$\varphi_n$在$[-r, r]$上一致收敛，且$\varphi(0) = 0$。由于$\varphi_n(f(x)) = x_{n+1}/\lambda^n = \lambda \varphi_{n+1}(x)$，极限满足@eq:hgr-schroeder。

*导数。*由链式法则，$\varphi_n'(x) = \prod_{j=0}^{n-1} f'(x_j)/\lambda = \prod_{j=0}^{n-1} (1 + a_j)$，其中$|a_j| \le 2M \kappa^j r / |\lambda|$。各上界之和有限，因此这些乘积一致收敛到一个连续函数；当$r$足够小、使得每个$|a_j| < 1$时，这个函数没有零点。由导数一致极限定理，$\varphi$是$C^1$的，并满足$\varphi'(x) = \prod_{j \ge 0} f'(x_j)/\lambda$和$\varphi'(0) = 1$。导数符号恒定的$C^1$函数是到其像上的微分同胚。

唯一性。设$g = \psi \circ \varphi^{-1}$接近$0$。它满足$g(0) = 0$和$g'(0) = 1$，且$C^1$，而@eq:hgr-schroeder对$\psi$和$\varphi$给出$g(\lambda y) = \lambda g(y)$。因此，对每个$n$，都有$g(y) = g(\lambda^n y)/\lambda^n$，右边趋于$g'(0) y = y$。
:::

公式@eq:hgr-koenigs是一个算法。证明把它的误差限定为常数乘以$(\kappa^2/|\lambda|)^n$，对$0$附近的点，这个量很快趋于$0$，此时$\kappa$接近$|\lambda|$。

::: algorithm alg:hgr-koenigs (柯尼希函数)
1. 输入：一张映射$f$，它有一个吸引不动点在$0$，乘数为$\lambda$；一个在它的吸引域中的点$x$；步数$n$
2. $y \leftarrow x$, $p \leftarrow 1$
3. 重复 $n$ 次：$y \leftarrow f(y)$, $p \leftarrow \lambda p$
4. 返回 $y / p$
:::

```go file=examples/N10/linearize/linearize.go region=koenigs
y, p := x, 1.0
for k := 0; k < n; k++ {
    y = f(y)
    p *= lambda
}
return y / p
```

## 一个例子

设$f(x) = x/2 + x^2$，其中$\lambda = \frac12$。它的不动点是$0$，它吸引；和$\frac12$，它排斥。幂级数$\varphi(x) = x + a x^2 + b x^3 + \cdots$在下列情形满足@eq:hgr-schroeder
$$ \frac{x}{2} + \Big( 1 + \frac a4 \Big) x^2 + \Big( a + \frac b8 \Big) x^3 + \cdots = \frac x2 + \frac a2 x^2 + \frac b2 x^3 + \cdots , $$
所以$a = 4$，$b = \frac{32}{3}$。每个系数由一个线性方程求出，方程的主要因子是$\lambda^m - \lambda$，其中$\lambda^m$来自$\varphi(f(x))$，$\lambda$来自$\lambda \varphi(x)$。这个因子永不为$0$，因为没有共振。取$n = 60$时，@alg:hgr-koenigs给出$\varphi(0.1) = 0.154233$、$\varphi(0.2) = 0.526459$和$\varphi(0.3) = 1.638603$，软件包`linearize`检查@eq:hgr-schroeder到$10^{-12}$。

函数$\varphi$可以定义在定理所给区间之外。公式$\varphi(x) = \lambda^{-k} \varphi(f^k(x))$中，取$k$足够大，使$f^k(x)$接近$0$，就定义了$\varphi$在整个$0$的吸引域上的函数，该吸引域是区间$(-1, \frac12)$。在$(-\frac14, \frac12)$上，映射$f$递增，$\varphi$是到$(\varphi(-\frac14), \infty)$上的微分同胚，且$\varphi(-\frac14) = -0.098227$。当$x$趋近排斥点$\frac12$时，$x$的轨道在$\frac12$附近停留很久，且$\varphi(x)$趋于$\infty$。在临界点$-\frac14$处，导数$\varphi'$为零，因为$f'(-\frac14) = 0$是证明中乘积的一个因子。@fig:hgr-koenigs画出$\varphi$和共轭映射。

::: figure fig:hgr-koenigs {fig=n10-hgr-koenigs panels=2 width=1.0}
$f(x) = x/2 + x^2$的柯尼希函数。（a）在吸引域$(-1, \frac12)$上，截到高度$4$的$\varphi$的图像，以及$0$附近的三次近似$x + 4x^2 + \frac{32}{3} x^3$（虚线）。由于$f(-\frac12 - x) = f(x)$，图像关于临界点$-\frac14$对称，且两端都无限增长。（b）从$x_0 = 0.4$出发的$f$的轨道（黑色）及其像$\varphi(x_n) = \varphi(x_0)/2^n$（强调色），随$n$变化的图像，用对数尺度。像在一条直线上，当$x_n$趋近$0$时，轨道趋近这条直线。
:::

柯尼希定理对$0 < |\lambda| < 1$的复平面全纯映射也成立，证明相同，此时$\varphi$是全纯的。这是复动力系统局部理论的起点。其中情形$|\lambda| = 1$引出数论问题：在$\lambda = e^{2\pi i \theta}$中，$\theta$被分数逼近得有多好。

::: check chk:hgr-koenigs
1. 求$f(x) = \lambda x / (1 + x)$在$0 < \lambda < 1$时的柯尼希函数。（提示：考虑$1/f(x)$。）
2. 对于$f(x) = x/2 + x^2$，计算$\varphi$中$x^4$的系数。
3. 为何证明需要$\lambda \ne 0$？
:::
