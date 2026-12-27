---
title: 有限元的阶数
---

## 均方意义下的二阶

@thm:ewk-fem在$u \in H^2(U)$成立时，用$C h \lVert D^2 u \rVert$估计线性有限元的能量范数误差。现在我们知道它在什么条件下成立。@ex:ewk-square中的表格显示，函数值本身收敛更快，阶为$h^2$。原因是对另一个方程再次使用正则性。

::: theorem thm:edq-l2-error (凸多边形中的误差)
设$U \subset \mathbb{R}^2$为一个凸多边形，其网格剖分$\mathcal{T}$的网格尺寸为$h$，且所有内角至少为$\theta_0$。设$f \in L^2(U)$，设$u \in H_0^1(U)$为$-\Delta u = f$的弱解，设$u_\mathcal{T} \in V_\mathcal{T}$为其有限元近似。则
$$ \lVert \nabla (u - u_\mathcal{T}) \rVert \le C h \, \lVert f \rVert , \qquad \lVert u - u_\mathcal{T} \rVert \le C^2 h^2 \, \lVert f \rVert , $$ {#eq:edq-l2-error}
其中$C$仅依赖于$\theta_0$。
:::

::: proof
*能量。* 由@thm:edq-convex得$\lVert D^2 u \rVert \le \lVert f \rVert$。将其代入@thm:ewk-fem的第2部分。

*均方。* 设$e = u - u_\mathcal{T}$，并设$z \in H_0^1(U)$为$-\Delta z = e$的弱解。用$e$本身测试该方程：
$$ \lVert e \rVert^2 = \int_U \nabla z \cdot \nabla e \, dx = \int_U \nabla (z - z_\mathcal{T}) \cdot \nabla e \, dx \le \lVert \nabla (z - z_\mathcal{T}) \rVert \, \lVert \nabla e \rVert . $$ {#eq:edq-duality}
这里$z_\mathcal{T} \in V_\mathcal{T}$是$z$的近似，可以减去它，因为$\nabla e$对所有$v \in V_\mathcal{T}$都与$\nabla v$正交。对右端为$e$的$z$应用第一部分，第一个因子以$C h \lVert e \rVert$为界。第二个因子至多为$C h \lVert f \rVert$。除以$\lVert e \rVert$。
:::

这个技巧称为**Aubin-Nitsche 对偶性**：误差变成新问题的右端项，而新解的正则性提供了一个额外因子 $h$。

## 带角的区域

设$U$为 L 形域，即正方形$(-1, 1)^2$去掉右下四分之一$[0, 1) \times (-1, 0]$。其内角在$0$。取角函数$s$，其中$\omega = \frac{3\pi}{2}$、$\alpha = \frac23$，作为精确解：它在$U$中调和，并在$\partial U$上给定它自身的值。因此所有误差都可计算。

*下界。* 设$T$是剖分中一个顶点在角处、直径为$h$的三角形。线性函数在$T$上不能跟随$s$。经缩放$x = hy$，对所有线性函数$l$，$\int_T |\nabla (s - l)|^2 \, dx$的最小值为$c h^{2\alpha}$。因子$c > 0$只依赖三角形$\frac1h T$的形状和位置。因此无论该方法在其余部分怎么做，能量误差至少为$h^\alpha$阶。

*上界。* 在尺寸为$h$、到角点距离$r \ge h$处的三角形上，插值误差的梯度至多为$C h |D^2 s|$，即$C h r^{\alpha - 2}$。平方和至多为
$$ C h^2 \int_h^2 r^{2\alpha - 4} \, r \, dr \le C h^2 \, h^{2\alpha - 2} = C h^{2\alpha} . $$ {#eq:edq-mesh-sum}
由缩放可知，角处的三角形至多贡献$C h^{2\alpha}$。因此能量范数中的阶为$h^{2/3}$。在@eq:edq-duality中，两个因子现在都具有这个阶，因为$z$中含有同一个角函数。误差$e$在外边界上不恰好是$0$，但$s$在那里光滑，这只会增加一个阶为$h^2$的项。这解释了$L^2$中的阶$h^{4/3}$，程序也显示了这一点。

## 角处更小的三角形

@eq:edq-mesh-sum中的积分指明了补救办法：在角附近需要更小的三角形。让均匀网格的顶点向角移动。最大范数下距离为$d$的顶点，沿同一射线移到距离$d^g$，其中数$g > 1$满足相应条件。距离$r = d^g$处的三角形大小约为$g h d^{g-1} = g h r^{1 - 1/g}$。用这个大小代替$h$，平方和至多为
$$ C h^2 \int_0^2 r^{2 - 2/g} \, r^{2\alpha - 4} \, r \, dr , $$ {#eq:edq-graded}
当且仅当$\alpha > \frac1g$时，该量有限。因此，对L形区域来说，$g > \frac32$就足够了，$g = 2$是个好选择（@fig:edq-lshape）。三角形的个数不变，且当$g$固定时，各角都远离$0$。在我们的网格中，取$g = 2$时最小角约为$15$度。

::: figure fig:edq-lshape {fig=n11-edq-lshape width=0.95}
两个L形区域网格，三角形个数相同。（a）边上有$h = \frac18$的均匀网格。（b）取$g = 2$的加密网格。在角点处边长为$\frac1{64}$，在外边界处边长几乎是原来的两倍。
:::

::: algorithm alg:edq-lshape (加密网格上的有限元)
输入：L形区域的均匀三角剖分、一个数$g \ge 1$和边界值$s$。输出：$\Delta u = 0$的有限元解在各顶点处的值。用`Graded`移动顶点。先在所有顶点处取$s$的值，再像@alg:ewk-fem中那样用共轭梯度法在内部修正它们。
:::

```go file=examples/N11/regularity/regularity.go region=graded
// Graded moves the vertices of a mesh toward the corner 0: a vertex at the
// distance d in the maximum norm moves on its ray to the distance d^g.
func Graded(m fem.Mesh, g float64) fem.Mesh {
    p := make([][2]float64, len(m.P))
    for i, q := range m.P {
        if d := math.Max(math.Abs(q[0]), math.Abs(q[1])); d > 0 {
            s := math.Pow(d, g-1)
            p[i] = [2]float64{q[0] * s, q[1] * s}
        }
    }
    m.P = p
    return m
}
```

::: example ex:edq-rates (四种阶数)
该程序计算边长为$1$、每边有$m$个区间的网格的误差。积分由求积公式算出，因此最后一位数字可能有$1$或$2$的误差。阶数是两个误差之商的以$2$为底的对数。

| $m$ | 均匀$L^2$ | 阶数 | 能量 | 阶数 | 加密$L^2$ | 阶数 | 能量 | 阶数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $8$ | $0.00664$ | | $0.1238$ | | $0.00292$ | | $0.0772$ | |
| $16$ | $0.00272$ | $1.29$ | $0.0790$ | $0.65$ | $0.00077$ | $1.92$ | $0.0401$ | $0.95$ |
| $32$ | $0.00110$ | $1.30$ | $0.0502$ | $0.65$ | $0.00020$ | $1.95$ | $0.0205$ | $0.97$ |
| $64$ | $0.00045$ | $1.31$ | $0.0318$ | $0.66$ | $0.00005$ | $1.97$ | $0.0104$ | $0.98$ |

在均匀网格上，阶数趋于$\frac43$和$\frac23$。在加密网格上，阶数趋于$2$和$1$，与正方形情形（@fig:edq-rates）相同。当$m = 64$时，在同样计算量下，加密网格在$L^2$中的误差比均匀网格小九倍（是后者的九分之一）。若用均匀网格达到相同的能量误差，$m$必须约为原来的五倍，因为$5^{2/3} \approx 3$。
:::

::: figure fig:edq-rates {fig=n11-edq-rates width=0.95}
误差随$h = \frac1m$变化的双对数图。（a）$L^2$范数中，（b）能量范数中。点：取$u = \sin \pi x_1 \sin \pi x_2$的单位正方形。圆圈：均匀网格上的L形区域。方块：加密网格上的L形区域。虚线在（a）中的斜率为$2$和$\frac43$，在（b）中的斜率为$1$和$\frac23$。
:::

::: pitfall pit:edq-smooth-data (光滑的数据与慢的方法)
在三角形上用更高次多项式也无济于事。在均匀网格上，它们在能量范数中的阶数也是$h^{2/3}$，因为多项式同样无法跟上$r^{2/3}$。
:::

::: check chk:edq-fem
1. 在带裂缝的区域上用均匀网格，你预计会得到什么阶数？哪个$g$能修复这些阶数？
2. 在@thm:edq-l2-error的证明中，凸性用了两次。用在哪里？
3. 设右端项只在$H^{-1}(U)$中。对偶论证对$\lVert u - u_\mathcal{T} \rVert$还能给出什么？
:::
