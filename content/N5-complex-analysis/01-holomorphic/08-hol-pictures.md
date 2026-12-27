---
title: 复函数的图像
---

函数$\mathbb{C} \to \mathbb{C}$的图像位于四维实空间中，因此我们无法把它画出来。另有两种图示方法效果不错。第一种是在$z$平面中画一个网格，并画出它在$w$平面中的像，如@fig:hol-opening所示。第二种是在$z$平面中画出$u = \operatorname{Re} f$和$v = \operatorname{Im} f$的等值线。对于全纯函数，这两种图示中，小方格几乎仍是方格，曲线相交成直角。

## 网格的图像

网格线是一条线段$t \mapsto z_0 + t d$，其像为曲线$t \mapsto f(z_0 + td)$。对于$f(z) = z^2$和竖直线$x = a \neq 0$，我们得到$u = a^2 - t^2$和$v = 2at$，因此像是一条向左开口的抛物线$u = a^2 - v^2/4a^2$。水平线$y = b \neq 0$映射到向右开口的抛物线$u = v^2/4b^2 - b^2$。在点$a + bi$的像处，两条抛物线以直角相交，正如两条直线那样。

对于$f(z) = 1/z$，图像为圆。写出$w = 1/z$，于是$z = 1/w$，并令$w = u + iv$。直线$x = a$与$a \neq 0$构成的集合是$\operatorname{Re}(1/w) = u/(u^2 + v^2) = a$，即$u^2 + v^2 - u/a = 0$。这是以$1/(2a)$为圆心、$1/(2|a|)$为半径的圆，不包含点$0$。同样地，直线$y = b$对应于以$-i/(2b)$为圆心且经过$0$的圆。@fig:hol-inversion展示了这些图像。在@sec:hol-riemann-sphere的黎曼球面上，缺失的点是$\infty$的像，而@thm:hol-stereographic-circles说明直线和圆都是球面上的圆。

::: figure fig:hol-inversion {fig=n5-hol-inversion width=0.85}
(a) $a, b = \pm\tfrac12, \pm1, \pm2$时的直线$x = a$和$y = b$。(b) 它们在$z \mapsto 1/z$下的像：经过$0$的圆，圆心$1/(2a)$在实轴上，$-i/(2b)$在虚轴上。直线$x = \tfrac12$变为圆$|w - 1| = 1$，直线$x = 2$变为圆$|w - \tfrac14| = \tfrac14$。
:::

程序可以为任意映射画出这样的图。它在每条网格线上取很多点，计算这些点的像，再用线段把这些像连起来。在$f$没有定义的点附近，例如$1/z$中的$0$，相邻两点的像可能相距很远。连接它们的线段就会成为图中一条虚假的线。程序会在这里把折线断开。

::: algorithm alg:hol-grid-image (网格线的图像)
1. 给定映射$f$，从$a$到$b$的一条线段，步数$n$，以及像中每一步长度的上界$J$
2. 对于$k = 0, 1, \dots, n$
3. | 计算 $z = a + (b - a) k / n$ 和 $w = f(z)$
4. | 若$w$不为有限值，或当前线段的终点距离$w$超过$J$，则闭合当前线段
5. | 若$w$为有限值，将$w$加到当前片段
6. 返回至少包含两个点的各段
:::

步骤2到5的循环就是下面的代码。

```go file=examples/N5/cplx/cplx.go region=sample
for k := 0; k <= n; k++ {
    z := a + (b-a)*complex(float64(k)/float64(n), 0)
    w := f(z)
    if !finite(w) || (len(cur) > 0 && cmplx.Abs(w-cur[len(cur)-1]) > jump) {
        if len(cur) > 1 {
            out = append(out, cur)
        }
        cur = nil
        if !finite(w) {
            continue
        }
    }
    cur = append(cur, w)
}
```

程序包的测试检查了$x = 1$在$z^2$和$1/z$下的像，也检查了当$1/z$取值时，虚轴的像分成两段。该程序包还用中心差商估计$u_x$、$u_y$、$v_x$和$v_y$，并报告$|u_x - v_y| + |u_y + v_x|$在@eq:hol-cauchy-riemann中的偏差。步长取$10^{-5}$时，$z^2$的偏差小于$10^{-8}$，而$\bar z$在每个点上的偏差都为$2$。

## 等值线

第二幅图绘制了若干常数对应的曲线$u = c$和$v = d$。对于$f(z) = z^2$，这些是双曲线$x^2 - y^2 = c$和$2xy = d$，如@fig:hol-level-curves所示。

::: figure fig:hol-level-curves {fig=n5-hol-level-curves width=0.42}
$u = x^2 - y^2$和$v = 2xy$在取值$0$、$\pm\tfrac12$、$\pm1$和$\pm2$时的等值线。在远离$0$的地方，每条曲线$u = c$与每条曲线$v = d$垂直相交。在$0$处，导数$2z$为零，等值集$u = 0$（对角线）与$v = 0$（坐标轴）相交成角$\pi/4$。
:::

::: corollary cor:hol-orthogonal-levels (等值线互相垂直)
设$f = u + iv$在$U$上全纯，且$a \in U$，其中$f'(a) \neq 0$。那么$u$和$v$在$a$处的梯度互相垂直，都不为零，且长度都等于$|f'(a)|$。因此，经过$a$的$u$和$v$的等值线互相垂直。
:::

::: proof
由@eq:hol-cauchy-riemann，梯度为$\nabla u = (u_x, u_y)$和$\nabla v = (v_x, v_y) = (-u_y, u_x)$。它们的点积是$0$，并且两者的长度都是$\sqrt{u_x^2 + u_y^2} = |f'(a)|$，它不等于$0$。根据N2（@cor:inv-level-set-graph和@prop:tangent-space-kernel），函数在某点处的等值线与该点处的梯度垂直。因此，两条等值线在此处垂直相交。
:::

::: lean cor:hol-orthogonal-levels
:::

这两幅图展示的是同一个事实。若全纯映射满足$f'(a) \neq 0$，则它在$a$处把所有方向旋转相同的角度，因此保持曲线之间的夹角不变。第9章把这样的映射称为共形映射。

::: check chk:hol-pictures
1. 求直线$y = x$在$z^2$及$1/z$作用下的像。
2. 求$\operatorname{Re}(1/z)$和$\operatorname{Im}(1/z)$的等值线，并验证它们垂直相交。
3. 兰兰的程序@alg:hol-grid-image在步数为偶数时，会为实轴在$1/z$下的像画出什么？它采样自$-1$到$1$。
:::
