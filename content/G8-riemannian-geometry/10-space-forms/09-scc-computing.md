---
title: 群的计算
---

## 八边形群

在双曲面模型中，设$P$是以$o = (0, 0, 1)$为中心、边$s_k$的中点在方向$\frac{k\pi}{4}$上的八边形。边配对$a_k$是沿这个方向平移$2r$，其中$\cosh r = 1 + \sqrt{2}$。它把$s_{k+4}$映到$s_k$，并且$a_{k+4} = a_k^{-1}$。

```go file=examples/G8/spaceforms/spaceforms.go region=octagon
// Translation returns the translation by the length d along the line through (0, 0, 1) with the angle t.
func Translation(t, d float64) Mat {
    x, y := math.Cos(t), math.Sin(t)
    c, s := math.Cosh(d), math.Sinh(d)
    return Mat{
        {1 + (c-1)*x*x, (c - 1) * x * y, s * x},
        {(c - 1) * x * y, 1 + (c-1)*y*y, s * y},
        {s * x, s * y, c},
    }
}

// Pairing returns the side pairing a_k of the octagon. The inverse of a_k is a_{k+4}.
func Pairing(k int) Mat {
    return Translation(float64(k)*math.Pi/4, 2*math.Acosh(1+math.Sqrt2))
}
```

设$F \colon \mathbb{H}^2 \to X$是曲面$X$的覆盖映射，它在$P$上就是@ex:scc-octagon的粘合映射，并设$\Gamma$是它的覆盖变换群。在边$s_{k+4}$附近，映射$F \circ a_k$和$F$一致。所以由@thm:rgeo-isometry-rigidity得$F \circ a_k = F$，并且$a_k \in \Gamma$。像$\gamma P$铺满$\mathbb{H}^2$，而$\gamma P$的相邻块是$\gamma a_kP$。从$o$到$\gamma o$且不经过顶点的路径只穿过有限条边，所以$\gamma$是若干边配对的乘积。每个顶点周围有八个像相交。这就给出一个与@ex:scc-octagon中单词形式相同的关系：
$$ a_0\,a_1^{-1}\,a_2\,a_3^{-1}\,a_0^{-1}\,a_1\,a_2^{-1}\,a_3 = 1 . $$ {#eq:scc-relation}

由@prop:chad-axis可知，每个$\gamma \ne 1$在$\Gamma$中都有一条轴。$a_k$保持定向，所以$\gamma$是沿轴平移距离$\ell$。这条轴在$X$中给出一条长度为$\ell$的闭测地线，而且所有闭测地线都是这样得到的。取一个基，使这条轴位于某个坐标平面内，则$\gamma$的矩阵就是上面的平移矩阵，因此它的迹为$1 + 2\cosh\ell$。

::: algorithm alg:scc-octagon (八边形曲面的短闭测地线)
1. 输入：一个字数为$w$的词
2. 计算矩阵$a_0, \dots, a_7$，并验证@eq:scc-relation。
3. 对$a_k$中每个长度不超过$w$、不含相邻字母$a_k$$a_{k+4}$的词，计算乘积$\gamma$
4. 若$\gamma \ne 1$，由$\operatorname{tr}\gamma = 1 + 2\cosh\ell$计算$\ell$
5. 返回值$\ell$按递增顺序排列
:::

这些矩阵的每个元素都满足@eq:scc-relation，误差不超过$10^{-10}$。但字母数很少的词也可能给出很长的测地线。所以，从有限多个词得到的列表不能证明某个长度不存在。对这个群，算术方法可以帮助判断。

::: proposition prop:scc-octagon-lengths (可能的长度)
对每个$\gamma \ne 1$（属于$\Gamma$），都存在整数$m, n \ge 1$，使得
$$ \cosh\frac{\ell}{2} = m + n\sqrt{2} , \qquad m \text{ odd} , \qquad |m - n\sqrt{2}| \le 1 . $$ {#eq:scc-lengths}
所以$X$的闭测地线的最短长度是$2\,\mathrm{arcosh}(1 + \sqrt{2}) = 3.05714$。
:::

::: proof
在圆盘模型中，保持定向的等距变换是$z \mapsto \frac{\alpha z + \beta}{\bar{\beta}z + \bar{\alpha}}$，其中$|\alpha|^2 - |\beta|^2 = 1$。两个这样的变换之积满足$\alpha'' = \alpha\alpha' + \beta\bar{\beta}'$和$\beta'' = \alpha\beta' + \beta\bar{\alpha}'$。从中心沿方向$\phi$平移距离$d$的变换满足$\alpha = \cosh\frac{d}{2}$和$\beta = \sinh\frac{d}{2}\,e^{i\phi}$。共轭不改变$\operatorname{Re}\alpha$，所以平移距离$\ell$的变换满足$|\operatorname{Re}\alpha| = \cosh\frac{\ell}{2}$。

设$\varepsilon = e^{i\pi/4}$，$u = \sinh^2 r = 2 + 2\sqrt{2}$。对$a_k$，有$\alpha = 1 + \sqrt{2}$和$\beta = \sqrt{u}\,\varepsilon^k$。下面证明对每个$\gamma \in \Gamma$
$$ \alpha \in 1 + \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i] , \qquad \beta \in \sqrt{u}\,\mathbb{Z}[\varepsilon] . $$
这对$a_k$成立，而且乘积仍保持这一性质：$u = \sqrt{2} \cdot \sqrt{2}(1 + \sqrt{2})$和$u\varepsilon = \sqrt{2}(1 + \sqrt{2})(1 + i)$。因此$u\,\mathbb{Z}[\varepsilon] \subseteq \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i]$，并且$\beta\bar{\beta}'$也属于其中。于是得到$\operatorname{Re}\alpha = m + n\sqrt{2}$，其中$m$为奇数。我们选取$(\alpha, \beta)$的符号，使它为正。

域$\mathbb{Q}(\sqrt{2}, i)$有一个自同构$\sigma$，满足$\sigma(\sqrt{2}) = -\sqrt{2}$和$\sigma(i) = i$。它与复共轭可交换。记$\beta = \sqrt{u}\,\beta_0$，并对$|\alpha|^2 - u|\beta_0|^2 = 1$作用$\sigma$。结果是
$$ |\sigma(\alpha)|^2 + (2\sqrt{2} - 2)\,|\sigma(\beta_0)|^2 = 1 . $$
所以$|m - n\sqrt{2}| = |\operatorname{Re}\sigma(\alpha)| \le 1$。由于$m + n\sqrt{2} = \cosh\frac{\ell}{2} > 1$，这两个数的和与差都是正数，因此$m, n \ge 1$。最小值是$1 + \sqrt{2}$，由$a_k$取得。
:::

按长度顺序，满足@eq:scc-lengths的第一批如下。程序对每一对都能找到含给定字母数的词。程序用整数计算$\alpha$和$\beta/\sqrt{u}$，而不使用矩阵。所以这张表是完整的。

| $(m, n)$ | $(1, 1)$ | $(3, 2)$ | $(5, 3)$ | $(5, 4)$ | $(7, 5)$ | $(9, 6)$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | $3.05714$ | $4.89690$ | $5.82807$ | $6.11428$ | $6.67201$ | $7.10738$ |
| 字母 | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

## 平坦环面上的点

::: algorithm alg:scc-lattice-moduli ($D$中平坦环面上的点)
1. 输入：平面格的一个基$a, b$，$b$在$a$的左侧
2. 计算一个约化基$c, d$，满足@alg:rmet-lattice
3. 设$x = \frac{\langle c, d \rangle}{|c|^2}$和$y = \frac{|\det(c, d)|}{|c|^2}$
4. 如果$d$在$c$的右侧，并且$x + iy$是$D$的内点，就把$x$换成$-x$
5. 返回$x + iy$
:::

::: example ex:scc-moduli-point (一个有长基的格)
设$a = (4, 1)$，$b = (7, 4)$。算法从$b$中减去$2a$，得到$(-1, 2)$，它比$a$短。约化基是$c = (-1, 2)$、$d = (-4, -1)$，其中$|c|^2 = 5$、$\langle c, d \rangle = 2$，$\det(c, d) = 9$。所以这个点是$0.4 + 1.8i$。对$300$个随机格做检验，用$SL(2, \mathbb{Z})$中的随机矩阵改变基，这个点保持不变，误差不超过$10^{-6}$。
:::

::: check chk:scc-computing
1. 平移在$O^+(2, 1)$中的矩阵的迹是$15$。求$\ell$。
2. 八边形曲面上是否存在满足$\cosh\frac{\ell}{2} = 2 + \sqrt{2}$的闭测地线？
3. $D$中哪个点属于以$(1, 0)$、$(5, 1)$为基的格？
:::
