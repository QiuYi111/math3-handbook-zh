---
title: 二次族
---

平面$\mathbb{R}^2$是复数$z = x + iy$的集合$\mathbb{C}$，其模长$|z| = \sqrt{x^2 + y^2}$表示长度。规则$|zw| = |z|\,|w|$和$|z + w| \le |z| + |w|$在本节中完成全部工作。$z$与$w$之间的距离是$|z - w|$，因此$\mathbb{C}$的开集和闭集、紧集以及连续映射，与$\mathbb{R}^2$相同。我们用$D_R = \{ z : |z| \le R \}$表示以$0$为中心、半径为$R$的闭圆盘。

::: definition def:jul-quadratic-family (二次族)
对$c \in \mathbb{C}$，令$f_c(z) = z^2 + c$，这是$\mathbb{C}$到自身的映射。所有满足$c \in \mathbb{C}$的映射$f_c$构成**二次族**。当$c$固定时，我们用$f$表示$f_c$。
:::

导数$f'(z) = 2z$是多项式，其计算规则与实多项式相同。它只在$0$处为零，即$f$的临界点，临界值是$f(0) = c$。每个点$w$都有原像$\pm\sqrt{w - c}$。这些原像有两个点，只有$w = c$例外，它的唯一原像是$0$。所以$f$是二对一的，临界点除外；这使得$0$在后续内容中具有特殊地位。

为什么只有$z^2 + c$？只要平移并缩放坐标，任何二次多项式都可以写成其中一种形式。

::: proposition prop:jul-normal-form (标准形式)
设 $p(z) = \alpha z^2 + \beta z + \gamma$ 与 $\alpha \ne 0$。存在唯一一个 $c$，使得某个仿射映射 $h(z) = az + b$ 满足 $a \ne 0$ 且满足 $h \circ p = f_c \circ h$。它为 $c = \alpha\gamma + \beta/2 - \beta^2/4$，其中 $a = \alpha$ 和 $b = \beta/2$。
:::

::: proof
我们有$h(p(z)) = a\alpha z^2 + a\beta z + a\gamma + b$和$f_c(h(z)) = a^2 z^2 + 2ab z + b^2 + c$。两者在所有$z$上一致，当且仅当$a\alpha = a^2$、$a\beta = 2ab$和$a\gamma + b = b^2 + c$成立。由于$a \ne 0$，这意味着$a = \alpha$、$b = \beta/2$和$c = \alpha\gamma + \beta/2 - \beta^2/4$。因此$c$和$h$是唯一的。
:::

映射$h$是$p$到$f_c$的共轭（@def:orb-conjugacy）。它把轨道变为轨道，把不动点变为不动点，把有界轨道变为有界轨道。若$c \ne c'$，则两个映射$f_c$和$f_{c'}$不可能通过仿射映射共轭，因为它们都形如$p$，而$c$是唯一的。

## 逃逸半径

$f$的大多数轨道都逃向无穷远，而且逃得很快。下面的定理说明了点要离得多远才能确定会逃逸。

::: theorem thm:jul-escape (逃离)
设 $R = \max(2, |c|)$。

1. 若$|z| > R$，则$|f^n(z)| \ge (|z| - 1)^n |z|$对所有$n$成立，故$|f^n(z)| \to \infty$。
2. $z$ 的轨道有界当且仅当对所有 $n \ge 0$ 都有 $|f^n(z)| \le R$。
3. $z$中有界轨道的集合是$\bigcap_{n \ge 0} f^{-n}(D_R)$。它紧致且非空，并且集合$f^{-n}(D_R)$随$n$递减。
:::

::: proof
1. 设$|z| > R$和$k = |z| - 1$，所以$k > 1$。由于$|c| \le R < |z|$，
$$ |f(z)| \ge |z|^2 - |c| \ge |z|^2 - |z| = k\,|z| > |z| . $$
所以$|f(z)| > R$和$|f(z)| - 1 \ge k$。由归纳法得$|f^n(z)| \ge k^n |z|$。
2. 若对某个$n$有$|f^n(z)| > R$，则第 1 部分适用于$f^n(z)$，轨道无界。若对所有$n$有$|f^n(z)| \le R$，则轨道有界。
3. 第一条断言重申第2部分。由第1部分，$|z| > R$蕴含$|f(z)| > R$，所以$f^{-1}(D_R) \subseteq D_R$。应用$f^{-n}$给出$f^{-n-1}(D_R) \subseteq f^{-n}(D_R)$。每个$f^{-n}(D_R)$都是闭的，因为$f^n$连续，所以交集是$D_R$的闭子集，由@thm:heine-borel知它是紧的。它非空：$z^2 - z + c = 0$的根是$f$的不动点，且它们的轨道有界。
:::

数 $R = \max(2, |c|)$是 $f_c$的**逃逸半径**。第一部分指出，越过该数值的轨道将逃逸。每一步模长都至少乘以 $|z| - 1$，因此它很快会像平方的塔一样增长，如 $z \mapsto z^2$在 @ex:orb-squaring中所示。

::: example ex:jul-escape-i
设 $c = i$，因此 $R = 2$。点 $z = 1$ 的轨道为 $1$、$1 + i$、$(1 + i)^2 + i = 3i$、$|3i| > 2$。所以它在第 $2$ 步逃逸。对 $3i$ 用第 1 部分，得 $|f^{n+2}(1)| \ge 3 \cdot 2^n$。点 $z = 0$ 的轨道为 $0$、$i$、$-1 + i$、$-i$、$-1 + i$、$\ldots$，始终不离开 $D_2$。
:::

## 逃逸率

第一部分的增长接近平方，极限可以衡量它。对于$|z| \ge R$，我们有$|c/z^2| \le 1/|z| \le \frac12$，所以
$$ \bigl| \log |f(z)| - 2\log |z| \bigr| = \bigl| \log |1 + c/z^2| \bigr| \le \log 2 . $$
若$|f^n(z)| \ge R$，除以$2^{n+1}$，并将其应用于$f^n(z)$：
$$ \bigl| 2^{-n-1} \log |f^{n+1}(z)| - 2^{-n} \log |f^n(z)| \bigr| \le 2^{-n-1} \log 2 . $$
右边的和是有限值，因此极限
$$ G_c(z) = \lim_{n \to \infty} 2^{-n} \log |f^n(z)| $$ {#eq:jul-escape-rate}
对每个轨道离开$D_R$的$z$，该极限都存在，且收敛在$|z| \ge R$上一致。在轨道有界的点上令$G_c = 0$。则$G_c(f(z)) = 2G_c(z)$，且$G_c > 0$恰好成立在有界轨道集合的补集上。对$|z| \ge R$，该和给出$|G_c(z) - \log |z|| \le \log 2$，所以离得足够远时，$G_c$和$\log |z|$只相差一个有界误差。$\{ G_c \le t \}$随$t \to 0$缩小到有界轨道集合，且当$t$很大时，它们接近半径为$e^t$的圆盘。本章的图画的是曲线$|f^n(z)| = 2$。当$|c| \le 2$时，把同一边界用于$f^n(z)$，得$0 \le G_c \le 2^{1-n} \log 2$，所以当$n$增大时，这些曲线紧贴有界轨道集合。

## Julia 集

::: definition def:jul-filled (填充朱利亚集)
$f_c$的**填充朱利亚集**是集合$K_c$，由轨道$z, f_c(z), f_c^2(z), \ldots$有界的点$z$组成。
:::

::: definition def:jul-julia (Julia 集)
$f_c$的**朱利亚集**是边界$J_c = \partial K_c$（@def:tsp-boundary）。
:::

由@thm:jul-escape，$K_c$是紧的且非空。由于$K_c$是闭的，$J_c = K_c \setminus \operatorname{int} K_c$位于$K_c$中。它也非空。否则$K_c$将等于它的内部，从而既开又闭。但它既非空也不等于整个$\mathbb{C}$，因为它有界，而$\mathbb{C}$是连通的（@def:tcon-connected）。点$z$属于$J_c$，当且仅当以$z$为心的每个圆盘都既含轨道有界的点，又含轨道逃逸的点。所以$J_c$是轨道的命运在起点极小改变时发生变化的地方。

定理给出了大多数朱利亚集图像背后的算法。如果格点的轨道在$K_c$步内保持落在$D_R$中，则该格点被计入$n_{\max}$。也就是说，图像显示了$f^{-n_{\max}}(D_R)$，它包含$K_c$，并且随着$n_{\max}$增大而收缩到它。

::: algorithm alg:jul-escape (逃逸时间)
1. 输入：参数$c$，点$z$和界限$n_{\max}$
2. $R \leftarrow \max(2, |c|)$
3. 对$n = 1, 2, \ldots, n_{\max}$：$z \leftarrow z^2 + c$；若$|z| > R$，返回$n$和“逃逸”
4. 返回$n_{\max}$和“留下”
:::

由@thm:jul-escape，答案“逃逸”总是正确的，而答案“留下”只是猜测。Go 包`julia`中的函数`Escape`按这个算法执行，并比较$|z|^2$和$R^2$以省去开平方。函数`Grid`在网格上运行它，其测试检查下一节的圆周和线段。

```go file=examples/N10/julia/julia.go region=escape
R2 := Radius(c) * Radius(c)
for n := 1; n <= nmax; n++ {
    z = z*z + c
    if real(z)*real(z)+imag(z)*imag(z) > R2 {
        return n, true
    }
}
return nmax, false
```

@fig:jul-escape显示了$c = -0.75 + 0.1i$时$f^{-n}(D_2)$的区域。每增加一步逃逸时间，就削去一层，区域随之缩小，趋向$K_c$。

::: figure fig:jul-escape {fig=n10-jul-escape panels=1 width=1.0}
$c = -0.75 + 0.1i$和$n = 0, 1, 2, 3, 5, 10, 30$时$f^{-n}(D_2) = \{ z : |f^n(z)| \le 2 \}$的区域，$n$越大颜色越深；第一个是圆盘$D_2$。它们层层嵌套，$K_c$是它们的交集。
:::

::: pitfall pit:jul-grid
@fig:jul-escape中最暗的区域看起来像一串相连的团块。然而对这个$c$，$0$的轨道在第$33$步就离开$D_2$，所以$c$不在@sec:jul-mandelbrot的曼德博集中。由@thm:jul-dichotomy，这时集合$K_c$是一个完全没有内部的康托尔集。区域$f^{-n}(D_2)$在大约$n = 33$之前一直保持连通，之后在远细于一个网格单元的颈部断开。$f^{-n}(D_R)$的图像分不清一个连通集和紧挨着它的尘埃。
:::

::: check chk:jul-quadratic
1. 将$p(z) = 2z^2 + 4z + 1$化为形式$z^2 + c$。
2. 求$c = -3$的逃逸半径。证明$z = 2.5$会逃逸，而$z = 2$不会，尽管二者都在$D_R$内。
3. 证明$K_c$关于$0$对称，即$-K_c = K_c$。
:::
