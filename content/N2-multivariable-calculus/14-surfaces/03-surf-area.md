---
title: 表面积
---

设$\mathbf{r}$是$D$上的一个正则曲面片，把$D$切成边长分别为$\Delta u$和$\Delta v$的小矩形。在角点$(u_0, v_0)$附近，这个映射与它的线性近似很接近，
$$ \mathbf{r}(u_0 + s, \ v_0 + t) \approx \mathbf{r}(u_0, v_0) + s \, \mathbf{r}_u(u_0, v_0) + t \, \mathbf{r}_v(u_0, v_0) . $$
这个仿射映射把矩形$[u_0, u_0 + \Delta u] \times [v_0, v_0 + \Delta v]$映成由向量$\Delta u \, \mathbf{r}_u$和$\Delta v \, \mathbf{r}_v$张成的平行四边形。由@prop:cross-orthogonal可知，它的面积是
$$ \lVert \Delta u \, \mathbf{r}_u \times \Delta v \, \mathbf{r}_v \rVert = \lVert \mathbf{N}(u_0, v_0) \rVert \, \Delta u \, \Delta v . $$
所以小矩形的像的面积接近$\lVert \mathbf{N} \rVert \, \Delta u \, \Delta v$，如@fig:surf-area-element所示。这些数的和是$\lVert \mathbf{N} \rVert$在$D$上的积分的一个黎曼和，我们把这个积分定义为面积。

::: definition def:surface-area (曲面的面积)
设$\mathbf{r}$是一个正则曲面片，参数域为$D$，并设$S = \mathbf{r}(D)$。$S$的**表面积**是
$$ \operatorname{area}(S) = \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-area}
我们用$dS = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv$表示面积元。由有限多个曲面片拼成的曲面，如果各片的像只在边界处相交，那么它的面积就是各片面积之和。
:::

::: lean def:surface-area
:::

被积函数在闭有界区域$D$上连续，所以根据第10章，积分存在。在@sec:surf-reparametrization中我们证明，面积与求$S$时所用的正则曲面片无关。对于平面上的曲面片$\mathbf{r}(u, v) = (u, v, 0)$，我们得到$\mathbf{N} = (0, 0, 1)$和$D$的面积，这是必然的。

## 球面与函数图像

::: proposition prop:sphere-area (球面的面积)
半径为$a$的球面，其面积是$4\pi a^2$。
:::

::: proof
由@ex:surf-sphere-normal，@ex:surf-sphere的曲面片有$\lVert \mathbf{N} \rVert = a^2 \sin\varphi$，它在$0 \le \varphi \le \pi$上不为负。由富比尼定理，
$$ \operatorname{area} = \int_0^{2\pi} \int_0^\pi a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^2 \big[ -\cos\varphi \big]_0^\pi = 4\pi a^2 . $$
:::

::: lean prop:sphere-area
:::

对$0 \le \varphi \le \varphi_0$作同样的计算，得到球冠的面积$2\pi a^2 (1 - \cos\varphi_0)$。这个球冠的下沿高度为$a \cos\varphi_0$，所以它的面积是$2\pi a$乘以其高度$a - a\cos\varphi_0$。阿基米德早就知道：球面上介于两个平行平面之间的部分，其面积等于$2\pi a$乘这两个平面间的距离。@exr:surf-hat-box要求你证明它。

::: proposition prop:graph-surface-area (函数图像的面积)
设$f$在包含区域$D$的开集上属于类$C^1$。则$f$在$D$上的图像的面积是
$$ \iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA . $$
:::

::: proof
由@eq:surf-graph-normal，该图像有$\mathbf{N} = (-f_x, -f_y, 1)$，其长度为$\sqrt{f_x^2 + f_y^2 + 1}$。
:::

::: lean prop:graph-surface-area
:::

因子$\sqrt{1 + f_x^2 + f_y^2}$至少为1，当切平面水平时它等于1。它等于$1 / \cos\alpha$，其中$\alpha$是法向量$\mathbf{N}$与$z$轴的夹角，因为$\mathbf{N} \cdot \mathbf{e}_3 = 1$。倾斜平面上的一小块面积比它在$xy$平面上的投影大同样的倍数。

::: example ex:surf-paraboloid-area (抛物面)
抛物面$z = x^2 + y^2$在单位圆盘上方的部分有$f_x = 2x$和$f_y = 2y$，所以它的面积是$\iint \sqrt{1 + 4x^2 + 4y^2} \, dA$。在极坐标（@thm:polar-integral）下，
$$ \int_0^{2\pi} \int_0^1 \sqrt{1 + 4r^2} \, r \, dr \, d\theta = 2\pi \Big[ \tfrac{1}{12} (1 + 4r^2)^{3/2} \Big]_0^1 = \frac{\pi}{6} \big( 5\sqrt{5} - 1 \big) \approx 5.3304 . $$
它下方的圆盘面积是$\pi \approx 3.1416$。
:::

::: example ex:surf-torus-area (环面)
由@ex:surf-torus-normal，环面有$\lVert \mathbf{N} \rVert = a(R + a \cos v)$。它的面积是
$$ \int_0^{2\pi} \int_0^{2\pi} a (R + a \cos v) \, du \, dv = 2\pi \cdot a \cdot 2\pi R = 4\pi^2 a R , $$
因为$\int_0^{2\pi} \cos v \, dv = 0$。这等于小圆的长度$2\pi a$乘以小圆圆心所画圆的长度$2\pi R$。@exr:surf-pappus解释了原因。
:::

对旋转曲面，@eq:surf-revolution-normal给出面积
$$ 2\pi \int_c^d g(t) \sqrt{g'(t)^2 + h'(t)^2} \, dt . $$ {#eq:surf-revolution-area}
因子$\sqrt{g'^2 + h'^2} \, dt$是母线曲线的弧长元素，$2\pi g(t)$是距轴$g(t)$处的点所描出的圆的长度。

## 用数值求积计算面积

大多数面积积分没有封闭形式。例子中的函数`Area`在矩形$[a, b] \times [c, d]$上用$m \times n$个网格单元，通过中点法则近似计算@eq:surf-area。它用步长$h$通过中心差分计算$\mathbf{r}_u$和$\mathbf{r}_v$，所以只需要映射$\mathbf{r}$：

```go file=examples/N2/surfacearea/surfacearea.go region=area
du, dv := (b-a)/float64(m), (d-c)/float64(n)
sum := 0.0
for i := 0; i < m; i++ {
    u := a + (float64(i)+0.5)*du
    for j := 0; j < n; j++ {
        v := c + (float64(j)+0.5)*dv
        ru := sub(r(u+h, v), r(u-h, v)) // 2h times r_u
        rv := sub(r(u, v+h), r(u, v-h)) // 2h times r_v
        sum += norm(cross(ru, rv)) / (4 * h * h)
    }
}
return sum * du * dv
```

它的测试把它用于单位球面、参数为$R = 2$和$a = 1$的环面（其面积为$8\pi^2$）以及椭球面$x^2/4 + y^2/4 + z^2 = 1$（其面积有含对数的闭式表达式）。它打印出每边的网格数$m = n$和误差：

```text
     m       sphere        torus    ellipsoid
    10     5.18e-02    -5.00e-09     2.09e-01
    20     1.29e-02    -4.31e-09     5.18e-02
    40     3.23e-03    -4.62e-09     1.29e-02
    80     8.07e-04    -4.67e-09     3.23e-03
```

对球面和椭球面，当$m$加倍时，误差大约缩小为原来的1/4，与一维的中点法则相同。对环面，每个$m$的误差都很小。它的被积函数$a(R + a\cos v)$对两个参数都是周期的，中点法则在完整周期上积分$\cos v$没有误差。剩下的误差来自中心差分。

## 施瓦茨灯笼

在第3章中，我们把曲线的长度定义为内接多边形长度的最小上界（@def:arc-length）。同样的想法对曲面不成立。内接多面体的面越小，其面积可能越不趋于曲面的面积，甚至可能无限增大。

取以$z$轴为轴、半径为1、高为1的圆柱面。固定两个整数$m \ge 2$和$n \ge 1$。在$n + 1$个圆周上，即高度为$k/n$（$k = 0, \dots, n$）的圆周上，均匀地标出$m$个点，并把每隔一个圆周上的点转过角度$\pi/m$。每个标记点与下一个圆周上最近的两个标记点构成一个三角形，每个标记点也与前一个圆周上最近的两个标记点构成一个三角形。这些$2mn$个三角形构成一个内接于圆柱面的多面体，即**施瓦茨灯笼**$L(m, n)$。@fig:surf-schwarz-lantern画出了其中三个。

::: figure fig:surf-schwarz-lantern {fig=n2-schwarz-lantern width=0.95}
三个内接于半径为1、高为1的圆柱面的施瓦茨灯笼，每个圆周上有$m = 8$个点。(a) $L(8, 1)$的面积是$6.14$。(b) $L(8, 4)$的面积是$6.40$。(c) $L(8, 16)$的面积是$9.65$。圆柱面的面积是$2\pi \approx 6.28$。随着圆周越来越密，三角形像手风琴一样折叠，面积不断增大。
:::

::: proposition prop:schwarz-lantern (施瓦茨灯笼的面积)
施瓦茨灯笼$L(m, n)$的面积是
$$ A(m, n) = 2m \sin\frac{\pi}{m} \sqrt{1 + n^2 \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
:::

::: proof
所有三角形都全等，所以我们只算一个。取下圆周上从$(1, 0, 0)$到$(\cos(2\pi/m), \sin(2\pi/m), 0)$的边作为底边。它的长度是$2\sin(\pi/m)$，中点$\mathbf{q}$到轴的距离为$\cos(\pi/m)$，方向为角$\pi/m$。第三个顶点$\mathbf{c}$在下一个圆周上，角度为$\pi/m$，到轴的距离为1，高度为$1/n$。向量$\mathbf{c} - \mathbf{q}$的水平部分为$1 - \cos(\pi/m)$，方向沿角$\pi/m$，竖直部分为$1/n$，所以它垂直于底边。因此三角形的高是
$$ \lVert \mathbf{c} - \mathbf{q} \rVert = \sqrt{\frac{1}{n^2} + \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
$2mn$个三角形的面积是$2mn \cdot \tfrac{1}{2} \cdot 2\sin(\pi/m)$乘以这个高，这就是公式。
:::

::: lean prop:schwarz-lantern
:::

当$m \to \infty$时，因子$2m \sin(\pi/m)$趋于$2\pi$。根号下的因子取决于$n$随$m$增长的快慢。由余弦的泰勒级数，$1 - \cos(\pi/m)$接近$\pi^2 / (2m^2)$。所以如果$m$和$n$都趋于$\infty$，并且所有三角形都变小：

1. 用$n = m$，项$n (1 - \cos(\pi/m))$接近$\pi^2/(2m)$，后者趋于0，且$A(m, m) \to 2\pi$；
2. 取$n = m^2$，该项趋于$\pi^2/2$，且$A(m, m^2) \to 2\pi \sqrt{1 + \pi^4/4} \approx 31.6$；
3. 取$n = m^3$，该项接近$\pi^2 m / 2$，且$A(m, m^3) \to \infty$。

例子中的函数`Lantern`计算这个公式，它的测试打印出这三种情形：

```text
     m        n = m      n = m^2      n = m^3
    10       6.8809      30.8737     302.5505
   100       6.2898      31.6288    3099.8691
  1000       6.2833      31.6364   31006.2008
```

所以内接多面体面积的最小上界是$\infty$，即使对圆柱面的一段也是如此。问题出在面的方向上。$L(m, m^3)$的一个面几乎水平：它的法向量与该面各顶点处圆柱面的法向量夹角很大。趋近曲线的多边形，由中值定理，其边方向趋近于切线方向；但内接多面体的面不一定趋近切平面。@def:surface-area通过$\mathbf{r}_u \times \mathbf{r}_v$使用切平面，从而避免了这个问题。

::: check chk:surf-area
1. 用@prop:graph-surface-area计算平面$x + y + z = 1$在$x, y, z \ge 0$中的部分的面积。
2. 计算$A(4, 1)$，并与$2\pi$比较。$L(4, 1)$比圆柱面大还是小？
:::
