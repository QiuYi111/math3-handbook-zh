---
title: 练习
---

::: exercise exr:pdh-invert-line {level=1}
求直线$\operatorname{Re} z = 1$在单位圆反演下的像，并写出它的三要素、圆心和半径。
:::

::: exercise exr:pdh-distance-disc {level=1}
求$\mathbb{D}$中的距离$d(0, 1/2)$和$d(-1/2, 1/2)$。验证第二个距离是第一个的两倍。
:::

::: exercise exr:pdh-distance-half {level=1}
求$\mathbb{U}$中的$d(i, 2i)$和$d(i, 2 + i)$。
:::

::: exercise exr:pdh-cross-ratio-conjugate {level=2}
证明反演$\iota$将四个不同的点映为四个点，其交叉比为原交叉比的共轭：$(\iota a, \iota b; \iota c, \iota d) = \overline{(a, b; c, d)}$。
:::

::: exercise exr:pdh-half-turn {level=2}
设 $0 < |a| < 1$ 和 $h(z) = (a - z)/(1 - \overline{a} z)$。证明 $h$ 是 $\mathbb{D}$ 的等距变换，交换 $0$ 和 $a$，且 $h \circ h$ 为恒等变换。这是哪种等距变换？
:::

::: exercise exr:pdh-orthogonal-through-two {level=2}
设$z \ne 0$在$\mathbb{D}$内。证明过$z$的圆与单位圆正交，当且仅当它经过$1 / \overline{z}$。利用这个结论求过$1/2$和$(1 + i)/2$的$\mathbb{D}$的直线。
:::

::: exercise exr:pdh-circumference-half {level=2}
用@thm:pdh-circles写出$\mathbb{U}$中以$i$为圆心、半径为$r$的双曲圆：$z = i \cosh r + \sinh r \, e^{it}$。由@def:pdh-length求它的长度。对$a > |b|$，可以用$\int_0^{2\pi} dt / (a + b \sin t) = 2\pi / \sqrt{a^2 - b^2}$。
:::

::: exercise exr:pdh-triangle-area {level=2}
求一个双曲三角形的面积，其三个角为$\pi/2$、$\pi/4$和$\pi/6$；并求它最长边的长度。
:::

::: exercise exr:pdh-classify-half {level=2}
求映射$z \mapsto (2z + 1)/(z + 1)$、$z \mapsto (z - 1)/z$和$z \mapsto z/(z + 1)$在$\mathbb{U}$内及其边界上的不动点，并说明哪个是椭圆型、哪个是抛物型、哪个是平移。
:::

::: exercise exr:pdh-horocycle-length {level=2}
证明：地平线圆$\operatorname{Im} z = 1$中从$i$到$t + i$的弧长为$|t|$，且$d(i, t + i) = 2 \operatorname{arsinh}(|t|/2)$。对较大的$t$，比较两者。
:::

::: exercise exr:pdh-inversion-circles-proof {level=3}
对不过反演圆$C$的圆心$O$的圆$K$，用点的幂（@prop:cir-power）给出@thm:pdh-inversion-circles的第二种证明。证明$\iota_C(K)$是$K$关于$O$作位似变换后的像。
:::

::: exercise exr:pdh-disc-isometric-proof {level=3}
计算证明@thm:pdh-disc-isometric。设$n$是一个单位类空向量，$B = n_1 + i n_2$。设$x$是$\mathbf{H}^2$中的点，$z = \sigma(x)$，$k = (1 - |z|^2) \langle x, n \rangle$。证明$\sigma(r_n x) = (z - kB)/(1 - k n_3)$，且这就是$z$关于$C_n$的反演。
:::

::: exercise exr:pdh-area-gauss {level=3}
设$f(\theta)$是含两个理想顶点和一个有限顶点、该有限顶点内角为$\pi - \theta$的三角形的面积，其中$0 < \theta < \pi$。在理想三角形内取一点$P$，把它与三个顶点相连，证明：当$\theta_1 + \theta_2 + \theta_3 = \pi$时$f(\theta_1) + f(\theta_2) + f(\theta_3) = \pi$。假设$f$连续，且当$\theta$趋于$0$时趋于$0$。由此推出$f(\theta) = \theta$，这就用@prop:pdh-ideal-area、无需积分证明了这些三角形情形的@thm:pdh-area-defect。
:::

::: exercise exr:pdh-tiling-angles {level=3}
设$p \ge 3$。证明$\mathbb{D}$中以$s e^{2\pi i k/p}$为顶点的正$p$边形，当$s$从$0$增大到$1$时，其内角从$(p - 2)\pi/p$连续变化到$0$。由此推出，当$1/p + 1/q < 1/2$时，存在用于$\{p, q\}$的瓷砖，无需使用角度的余弦定理。
:::

::: exercise exr:pdh-tiling-count {level=3 compute=true}
运行@alg:pdh-tiling生成$\{7, 3\}$，深度到$5$，并数出瓷砖的数量。对$\{5, 4\}$和$\{4, 5\}$做同样的计算。比较瓷砖数量的增长与圆盘面积$4\pi \sinh^2(r/2)$的增长。
:::

::: exercise exr:pdh-fuchsian {level=4 source=poincare1882}
庞加莱研究了由角为$\pi/l$、$\pi/m$和$\pi/n$的双曲三角形三边反射生成的群。证明：相交于角$\pi/l$的两边的反射之积是一个$l$阶旋转。对$(l, m, n) = (2, 3, 7)$，求三角形的面积，以及拼成$\{7, 3\}$的一块瓷砖所需的复制品个数。
:::

::: exercise exr:pdh-beltrami {level=4 source=beltrami1868}
贝尔特拉米把双曲平面画在一个圆盘里，其中的直线是弦。证明：从$\mathbf{H}^2$到平面$x_3 = 1$的中心投影$x \mapsto (x_1, x_2)/x_3$，把每条直线映为单位圆盘的一条弦，并且在$\mathbb{D}$中该映射为$z \mapsto 2z / (1 + |z|^2)$。
:::

::: exercise exr:pdh-circle-limit {level=4 source=coxeter1979}
在埃舍尔的木刻版画《圆极限III》中，白色弧线不是直线。科克斯特证明它们是等距曲线。它们与边界的交角$\omega$约为$80^\circ$，精确值满足$\cos \omega = (2^{1/4} - 2^{-1/4})/2$[@coxeter1979]。证明：到一条直线距离为$h$的等距曲线与边界的交角为$\varphi$，其中$\cosh h = 1 / \sin \varphi$。然后求出$\omega$的度数，以及白色弧线到其所在直线的距离$h$。
:::

## 谈谈它

- 圆盘和半平面是同一个平面的两种画法。哪些事实在各自中更容易看出？哪些公式更简单？
- 地平线圆是圆的极限情形，等距曲线与直线有相同的端点。为什么欧氏平面不需要这些曲线？
- 埃舍尔根据科克斯特的铺砌图创作了《圆极限》系列版画。把整个双曲平面画在一页纸上，会隐藏什么？
