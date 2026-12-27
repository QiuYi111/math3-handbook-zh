---
title: 曲线、图形与子流形
---

先前的卷中，长度和面积有四种定义：曲线用多边形，图像用积分，球面用锥，子流形用体积形式。这四种都是豪斯多夫测度。

::: proposition prop:arco-surfaces (曲线与曲面的同一种测度)

1. 设$a < b$，设$\gamma \colon [a, b] \to \mathbb{R}^N$为利普希茨连续的。曲线$\gamma$的长度为$\int_a^b |\gamma'(t)| \, dt$。若$\gamma$是单射，则此长度为$\mathcal{H}^1(\gamma([a, b]))$。
2. 设$U \subset \mathbb{R}^m$为开集，且$u \colon U \to \mathbb{R}$在$U$的每个紧子集上为利普希茨连续。对每个可测的$A \subset U$
$$ \mathcal{H}^m \big( \{ (x, u(x)) : x \in A \} \big) = \int_A \sqrt{1 + |Du|^2} \, dx . $$ {#eq:arco-graph}
3. $S^{n-1}$（$n \ge 1$）上的表面测度$\sigma$对每个博雷尔集$A \subset S^{n-1}$满足$\sigma(A) = \mathcal{H}^{n-1}(A)$。特别地，$\mathcal{H}^{n-1}(S^{n-1}) = n \omega_n$。
4. 设$M \subset \mathbb{R}^N$是$m \ge 1$维的有向嵌入子流形，采用$\mathbb{R}^N$的度量。则对$M$上每个紧支集的连续函数$h$，有$\int_M h \, dV_g = \int_M h \, d\mathcal{H}^m$。
:::

::: proof
*第一部分.* $\gamma$的坐标是利普希茨连续的，因此绝对连续。所以由@thm:ldiff-ftc和$|\gamma(t) - \gamma(s)| \le \int_s^t |\gamma'|$得$\gamma(t) - \gamma(s) = \int_s^t \gamma'$。对划分求和，可知长度至多为$\int_a^b |\gamma'|$。为证另一方向，将$[a, b]$等分成$j$份，令$g_j$为在每一份上取常数斜率$\frac{\gamma(t_i) - \gamma(t_{i-1})}{t_i - t_{i-1}}$的函数。于是$\int_a^b |g_j|$是多边形的长度，因而不超过$\gamma$的长度。若$\gamma$在$t$处可微，则在使$t$不是划分点的$j$上有$g_j(t) \to \gamma'(t)$。这对几乎所有$t$上的所有$j$成立。所有$|g_j|$都不超过$\gamma$的常数，因此由控制收敛定理（@thm:mct-dominated）得$\int |g_j| \to \int |\gamma'|$。最后的结论就是$m = 1$的面积公式，其中$J\gamma = |\gamma'|$。

*第二部分.* 映射 $f(x) = (x, u(x))$ 是单射，且 $Jf = \sqrt{1 + |Du|^2}$。这在开集 $U$ 上是 @thm:arco-area。

*第三部分.* 对$n = 1$，两种测度给点$1$和$-1$的值都是$1$。设$n \ge 2$，设$B$是$\mathbb{R}^{n-1}$的开单位球。映射$\Phi(p) = (p, \sqrt{1 - |p|^2})$将$B$一一地映到球面的开上半部。设$A$是这部分球面的一个博雷尔子集，且$P = \Phi^{-1}(A)$。锥$C_A$除去一个测度为$0$的集合后，是$(0, 1) \times P$在单射$F(r, p) = r \Phi(p)$下的像。由于$|\Phi|^2 = 1$，向量$\Phi$是单位向量，且与所有$\partial_i \Phi$正交。矩阵$DF$的列为$\Phi$和$r \, \partial_i \Phi$。因此$JF = r^{n-1} J\Phi$，并且
$$ \sigma(A) = n |C_A| = n \int_0^1 r^{n-1} \, dr \int_P J\Phi \, dp = \mathcal{H}^{n-1}(A) $$ {#eq:arco-cone}
由$F$和$\Phi$的面积公式以及 Tonelli 定理可得。下半部分是镜像。对$\sigma$来说，赤道的测度为$0$，因为赤道的锥面位于一个超平面内。它是$\mathbb{R}^{n-1}$的单位球面，在那里 Lebesgue 测度为$0$，因此它的$\mathcal{H}^{n-1}$测度也是$0$。由@prop:cvar-sphere-area，总面积为$n \omega_n$。

*第四部分.* 设$\varphi$是开集$V \subset M$上符合定向的坐标图，并设$\psi = \varphi^{-1} \colon \varphi(V) \to \mathbb{R}^N$。该坐标图中的度量分量为$g_{ij} = \partial_i \psi \cdot \partial_j \psi$，因此$\sqrt{\det(g_{ij})} = J\psi$。若$h$的支集在$V$内，则由@eq:stk-volume-chart和@eq:arco-change-injective给出
$$ \int_M h \, dV_g = \int_{\varphi(V)} h(\psi(x)) \, J\psi(x) \, dx = \int_V h \, d\mathcal{H}^m , $$
先对$h \ge 0$，再对$h = h^+ - h^-$。一般的$h$是这类函数的有限和，这由单位分解（@thm:pou-partition-exists）得到。
:::

由第2部分，N11中利普希茨区域边界上的表面测度也是$\mathcal{H}^{n-1}$：在每个坐标图中它是$\sqrt{1 + |\nabla \psi|^2}$的积分（@eq:esb-surface），而坐标轴旋转不改变豪斯多夫测度。由第3部分，极坐标（@thm:cvar-polar）中的测度$\sigma$在球面上为$\mathcal{H}^{n-1}$。

@fig:arco-graph显示了与灯笼的对比。各个平面片与图像相切。因此它们具有正确的斜率，且其面积之和收敛到积分@eq:arco-graph。

::: figure fig:arco-graph {fig=n20-arco-graph width=0.75}
$u(x, y) = \frac14 (2 + x^2 - y^2)$在单位正方形上的图像，以及$16$个格子中心处的切平行四边形。以$c$为中心、位于格子$Q$上方的平行四边形面积为$\sqrt{1 + |Du(c)|^2} \, |Q|$。这些面积之和为$1.0779$，图像面积为$1.0790$（均取整到所示位数）。
:::

::: example ex:arco-torus (环面)
设$0 < a < R$。半径为$a$、圆心到$x_3$轴距离为$R$的圆绕该轴旋转。该曲面有映射
$$ f(s, t) = \big( (R + a \cos s) \cos t , \, (R + a \cos s) \sin t , \, a \sin s \big) , \qquad s, t \in [0, 2\pi) . $$
它是单射。向量$\partial_s f$和$\partial_t f$互相正交，长度分别为$a$和$R + a \cos s$。因此
$$ \mathcal{H}^2(\text{torus}) = \int_0^{2\pi} \! \int_0^{2\pi} a (R + a \cos s) \, ds \, dt = 4 \pi^2 a R . $$ {#eq:arco-torus}
对$R = 2$和$a = 1$，这等于$8\pi^2 = 78.96$（四舍五入）。
:::

::: example ex:arco-archimedes (用圆柱面表示球面)
将圆柱面$x_1^2 + x_2^2 = 1$（$|x_3| < 1$）上的每个点水平移向轴，直到碰到单位球面。在坐标中
$$ f(\theta, z) = \big( \sqrt{1 - z^2} \cos \theta , \, \sqrt{1 - z^2} \sin \theta , \, z \big) , \qquad 0 \le \theta < 2\pi , \ |z| < 1 . $$
这里$\partial_\theta f$的长度为$\sqrt{1 - z^2}$。向量$\partial_z f$与它正交，长度为$\sqrt{ \frac{z^2}{1 - z^2} + 1 } = \frac{1}{\sqrt{1 - z^2}}$。因此$Jf = 1$，该映射保持所有面积。去掉两极的球面面积为$2\pi \cdot 2 = 4\pi$。球面在两个平行平面之间的切片，其面积只取决于两平面的距离，等于$2\pi$乘以该距离。

函数$\sqrt{1 - z^2}$在$(-1, 1)$上不是利普希茨连续的，但在每个紧子集上是利普希茨连续的。我们需要的仅是这一点。
:::

::: check chk:arco-surfaces
1. 设$\gamma(t) = (\cos t, \sin t)$在$[0, 4\pi]$上。曲线$\gamma$的长度是多少？其像的$\mathcal{H}^1$测度是多少？
2. 位于集合$A \subset \mathbb{R}^2$上方的平面图像$u(x) = c \cdot x$的面积为$5|A|$。$|c|$是多少？
3. 单位球面在两个相距$\frac12$的平行平面之间的哪个切片面积最大？
:::
