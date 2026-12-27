---
title: 曲面群
---

亏格为$g$的闭可定向曲面$M_g$是一个$4g$边形，各边成对粘合（@prop:svk-surfaces）。当$g = 1$时，正方形铺满平面，每个顶点处有四个。当$g \geq 2$时，所有$4g$个角合为一点，所以每个顶点处必须有$4g$个副本相交。欧氏平面中没有内角为$\frac{\pi}{4}$的正八边形。双曲平面中有。

## 双曲平面上的距离

设$\mathbb{H}^2$为上半平面，配备度量$\frac{dx^2 + dy^2}{y^2}$，并设$d(z, w)$为从$z$到$w$的分段光滑曲线长度的下确界。设$\mathbb{D}$为开单位圆盘。

::: proposition prop:qiso-hyperbolic (距离、圆盘与余弦定理)
1. $\mathbb{H}^2$中任意两点都可由一段竖直线或一段圆心在实轴上的半圆连接。这段曲线是两点间的最短曲线。$\mathbb{H}^2$是真测地空间，并且
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:qiso-half-plane}
2. 从$\mathbb{H}^2$到$\mathbb{D}$的映射$z \mapsto \frac{z - i}{z + i}$保持角度，并把距离变为
$$ \cosh d(z, w) = 1 + \frac{2|z - w|^2}{(1 - |z|^2)(1 - |w|^2)} . $$ {#eq:qiso-disc}
特别是，$d(0, w) = r$当且仅当$|w| = \tanh \frac{r}{2}$。
3. 在边长为$a, b, c$、$\gamma$所对边为$c$的三角形中，
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos\gamma . $$ {#eq:qiso-cosine}
:::

::: proof
1. 从$ia$到$ib$的曲线$x(t) + iy(t)$的长度为$\int \frac{\sqrt{x'^2 + y'^2}}{y} dt \geq \int \frac{|y'|}{y} dt \geq |\log \frac{b}{a}|$，等号仅当它沿竖直线走且不折返时成立。现设$z, w$是任两点。若它们的实部相等，就平移到虚轴上。若不等，取过$z$和$w$、圆心在实轴上的半圆，并把它的一个端点平移到$0$。等距变换$z \mapsto \frac{z}{|z|^2}$（@thm:ccs-hyperbolic-curvature）把它映成一条竖直线，再把它平移到虚轴上。

@eq:qiso-half-plane的右边在平移下不变。它在$z \mapsto \frac{z}{|z|^2}$下也不变，因为这个映射把$|z - w|$除以$|z||w|$，把$\operatorname{Im} z$除以$|z|^2$。对$ia$和$ib$，它是$\frac{a^2 + b^2}{2ab} = \cosh \log \frac{b}{a}$。这就证明了公式。由公式知，$d$给出通常的拓扑。在$z$周围的球上，$|\log \frac{\operatorname{Im} w}{\operatorname{Im} z}|$以及随后的$|z - w|$有界，所以闭球是与实轴距离为正的闭有界集，因而紧。

2. 设 $z' = \frac{z - i}{z + i}$。则 $1 - |z'|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$ 和 $z' - w' = \frac{2i(z - w)}{(z + i)(w + i)}$。将此代入 @eq:qiso-disc 的右边，并与 @eq:qiso-half-plane 比较。该映射具有一个不是 $0$ 的复导数，因此它保持角度。对于 $z = 0$，得到 $\cosh d = \frac{1 + |w|^2}{1 - |w|^2}$，这在 $|w| = \tanh \frac{r}{2}$ 下是 $\cosh r$。

3. $\mathbb{H}^2$中满足$\lambda > 0$的等距变换$z \mapsto \lambda z + t$把每个点移到$i$。因此可以用$\mathbb{D}$，并把介于$\gamma$的角放在$0$处。绕$0$的旋转是等距变换，而$\mathbb{H}^2$的虚轴变成一条直径，所以从$0$出发的最短曲线是半径。另外两个角点是$p$和$s e^{i\gamma}$，分别有$p = \tanh \frac{a}{2}$和$s = \tanh \frac{b}{2}$。于是@eq:qiso-disc给出
$$ \cosh c = 1 + \frac{2(p^2 + s^2 - 2ps\cos\gamma)}{(1 - p^2)(1 - s^2)} = \frac{(1 + p^2)(1 + s^2) - 4ps\cos\gamma}{(1 - p^2)(1 - s^2)} . $$
现在使用$\cosh a = \frac{1 + p^2}{1 - p^2}$和$\sinh a = \frac{2p}{1 - p^2}$，对$b$和$s$也同样使用。
:::

::: example ex:qiso-modular (一个不余紧的作用)
在$SL(2, \mathbb{Z})$中，以$(a, b)$和$(c, d)$为行的矩阵按$\gamma z = \frac{az + b}{cz + d}$作用于$\mathbb{H}^2$。由@eq:qiso-half-plane得$2\cosh d(i, \gamma i) = a^2 + b^2 + c^2 + d^2$。所以@def:qiso-geometric-action的性质2成立。但$\operatorname{Im} \gamma i = \frac{1}{c^2 + d^2} \leq 1$成立，所以对每个$r$，点$ie^r$到$i$的轨道的距离至少为$r$。性质3不成立，而@thm:qiso-svarc-milnor对此不作说明。事实上，$SL(2, \mathbb{Z})$有一个有限指数的自由子群（第6章），并且它与$\mathbb{H}^2$不拟等距（@exr:qiso-tree-plane）。
:::

## 八边形及其等距变换

一个直角三角形，直角边为$a, b$，斜边为$c$，与$a, b$相对的角为$\alpha, \beta$，则它满足$\cosh c = \cosh a \cosh b$。在另外两个角处用余弦定理，得到$\cos\alpha = \frac{\cosh a \sinh b}{\sinh c}$和$\cos\beta = \frac{\cosh b \sinh a}{\sinh c}$。由$1 - \cos^2\beta$得到$\sin\beta = \frac{\sinh b}{\sinh c}$。因此
$$ \cosh a = \frac{\cos\alpha}{\sin\beta} , \qquad \cosh c = \cot\alpha \cot\beta . $$ {#eq:qiso-right-triangle}

取一个直角三角形，两条直角边长均为$r$。它的两个锐角相等；由@eq:qiso-right-triangle可知，当且仅当$\cosh r = \cot \frac{\pi}{4g}$时，它们等于$\frac{\pi}{4g}$。当$g \geq 2$时，这样的$r > 0$存在。把$8g$个这样的三角形绕点$0$放置，每个都是前一个的镜像。它们组成一个正$4g$边形$P$，内角为$2 \cdot \frac{\pi}{4g} = \frac{\pi}{2g}$（@fig:qiso-octagon）。

沿正方向给各边编号为$0, 1, \dots, 4g - 1$，并设$v_k$为边$k - 1$与边$k$之间的角点。边$j(k)$是边$k$的配对边：若$k$除以$4$的余数是$0$或$1$，则$j(k) = k + 2$；否则$j(k) = k - 2$。设$t_k$为$\mathbb{H}^2$中保持定向、把边$j(k)$映到边$k$且两端颠倒的等距变换。它把$P$映到边$k$外侧的多边形。于是$t_{j(k)} = t_k^{-1}$。

::: figure fig:qiso-octagon {fig=g17-qiso-octagon width=1.0}
圆盘中$g = 2$时的八边形$P$。(a)$16$个三角形中的一个，其内切圆半径为$r = 1.5286$，外接圆半径为$R = 2.4485$，角为$\frac{\pi}{8}$。(b)边的配对。等距变换$t_k$把箭头尾部的边映到箭头头部标号为$k$的边。颜色相同的边互为配对。
:::

::: theorem thm:qiso-octagon (曲面群作用在双曲平面上)
设$g \geq 2$，并设$\Gamma$为$\mathbb{H}^2$的等距变换群中由$t_0, \dots, t_{4g-1}$生成的群。

1. 当$\gamma \in \Gamma$时，多边形$\gamma P$覆盖$\mathbb{H}^2$，并且不同的多边形没有公共内点。
2. $\Gamma$的定义关系是$t_{j(k)} = t_k^{-1}$以及
$$ [t_0, t_1^{-1}] \, [t_4, t_5^{-1}] \cdots [t_{4g-4}, t_{4g-3}^{-1}] = 1 . $$ {#eq:qiso-surface-relation}
所以$\Gamma \cong \pi_1(M_g)$。
3. $\Gamma$在$\mathbb{H}^2$上的作用是自由且几何的，因此$\pi_1(M_g)$与$\mathbb{H}^2$拟等距。
:::

::: proof
*关系。* 我们绕角点$v_0$走一圈。边$k$从$v_k$到$v_{k+1}$，而$t_k$把$v_{j(k)+1}$映到$v_k$。因此，如果我们站在多边形$\gamma P$中的$\gamma v_k$处，穿过它的边$\gamma(\text{side } k)$，就来到$\gamma t_k P$，并站在它的角点$\gamma t_k v_{j(k)+1}$处。那里下一条边编号为$j(k) + 1$。从$k = 0$出发，得到编号序列$0, 3, 2, 1, 4, 7, 6, 5, 8, \dots$，走$4g$步后又是$0$，所以所有角点都出现了。这$4g$个角的和是$2\pi$。因此$t_0 t_3 t_2 t_1 t_4 t_7 t_6 t_5 \cdots$固定$v_0$和该处边$0$的方向，它就是$1$。有$t_3 = t_1^{-1}$、$t_2 = t_0^{-1}$等等，这就得到@eq:qiso-surface-relation。

*一个多边形空间。* 设$\hat\Gamma$为以这些生成元和关系定义的抽象群，设$\rho \colon \hat\Gamma \to \Gamma$为投影。把复制品$\{h\} \times P$（$h \in \hat\Gamma$）沿着边粘合：对每个$k$和边$j(k)$上的每个$x$，把点$(h, t_k x)$与点$(h t_k, x)$粘合。设$X$为商空间，$\hat\Gamma$从左侧作用于它。映射$\delta \colon X \to \mathbb{H}^2$（$\delta[h, x] = \rho(h)x$）是良定义且连续的。下面证明$\delta$是同胚。若$x$是$P$的内点，则点$[h, x]$有一个代表元；若$x$在边的内部，则有两个；若$x$是角点，则有$4g$个。最后一个数目成立，是因为绕角点走一圈会在$\hat\Gamma$中闭合。任何两个代表元的第二个分量都不同。对小的$s$，设$U_s[h, x]$为所有$[h', x'']$的集合，其中$(h', x')$是$[h, x]$的一个代表元且满足$d(x', x'') < s$。它由一个圆盘、两个半圆盘或$4g$个总角为$2\pi$的扇形组成，这些部分沿半径粘合，因为这些半径的像落在$\mathbb{H}^2$中。因此$U_s$是开集，而$\delta$把它同胚地映到以$\delta[h, x]$为中心、半径为$s$的开圆盘上。

由$\hat\Gamma$的作用，$s$必须多小只取决于$x \in P$。对每个$x$，取一个有效的半径$s_x$。以$x_i$为圆心、以$\frac12 s_{x_i}$为半径的有限多个圆盘覆盖紧集$P$。设$\epsilon$为这些半径中最小的一个。则每个$\xi \in X$都有一个开邻域$V_\xi$，$\delta$把它同胚地映到以$\delta(\xi)$为中心、半径为$\epsilon$的圆盘上。

$X$是豪斯多夫空间。设$\xi \neq \eta$。若$\delta(\xi) \neq \delta(\eta)$，则取不相交圆盘的原像。若$\delta(\xi) = \delta(\eta)$，且开集$U_s(\xi) \cap U_s(\eta)$非空，则它包含一点$[h, z]$，使得$z$在$P$的内部。所以$\xi = [h, x]$，且$\eta = [h, y]$，并有$\rho(h)x = \rho(h)y$。因此$x = y$与$\xi = \eta$，矛盾。

$\delta$是覆盖映射。对于每一个$\delta(\xi)$，其像包含以它为中心、半径为$\epsilon$的圆盘，因此$\delta$是满射。设$p \in \mathbb{H}^2$，并令$E$为以$p$为中心、半径为$\frac{\epsilon}{2}$的圆盘。对于$\delta(\xi) = p$，令$V'_\xi$为$V_\xi$在$E$上的部分。若$\delta(\eta) \in E$，则从$\delta(\eta)$到$p$的线段在$V_\eta$中存在一个提升，该提升从$\eta$出发，并终止于$p$上方的点$\xi$。在豪斯多夫空间中，局部同胚的线段提升至多只有一个，具有给定起点的提升：两个提升重合的集合既是闭集又是开集。因此$\eta \in V'_\xi$，仅对应这个$\xi$，而无其他。$E$的原像是若干个集合$V'_\xi$的不相交并。

$X$是路径连通的，因为$t_k$生成$\hat\Gamma$，而$\mathbb{H}^2$是单连通的。所以由同伦提升（@thm:covr-homotopy-lifting）可知，$\delta$是单射。

*结论。* 设$\rho(h)$固定一点$\delta[h', x]$。则$[hh', x] = [h', x]$，所以$hh' = h'$且$h = 1$。因此$\rho$是同构，且$\Gamma$的作用是自由的。第1、2部分由此得证，其中用到$a_i = t_{4i-4}$和$b_i = t_{4i-3}^{-1}$时$\pi_1(M_g)$在@prop:svk-surfaces中的表示。对于第3部分，紧集$P$与每个轨道相交。设$B$为一个球。紧集$\delta^{-1}(B)$被有限多个开集$U_s$覆盖，且其中每个至多与$4g$个多边形相交。所以$B$只与有限多个多边形相交，设它们是$\gamma P$，其中$\gamma \in F$。若$p$和$\gamma p$分别属于$B$和$p \in \gamma' P$，则$\gamma'$和$\gamma\gamma'$属于$F$，所以这样的$\gamma$只有有限多个。现在应用@thm:qiso-svarc-milnor。
:::

商空间$\mathbb{H}^2 / \Gamma$是把$P$的边粘合得到的，所以它是带有曲率$-1$度量的曲面$M_g$。@fig:qiso-tiling展示了这种铺砌和该群。

::: figure fig:qiso-tiling {fig=g17-qiso-tiling width=1.0}
八边形$P$以及在八个生成元中长度不超过$3$的所有$\gamma P$（$\gamma$）。(b) 长度不超过$2$的八边形的中心，凡两个八边形有公共边，就用一条边连接它们的中心。这是$\pi_1(M_2)$的凯莱图的一部分。
:::

::: example ex:qiso-octagon-numbers (亏格2的数值)
这里$\cosh r = \cot \frac{\pi}{8} = 1 + \sqrt2$，所以$r = 1.5286$；又$\cosh R = \cot^2 \frac{\pi}{8} = 3 + 2\sqrt2$，所以$R = 2.4485$。$P$的边长是$2r = 3.0571$，这也是两个相邻八边形中心的距离。面积等于$16$个三角形乘以$\pi - \frac{\pi}{2} - \frac{\pi}{8} - \frac{\pi}{8} = \frac{\pi}{4}$（@prop:ccs-hyperbolic-area），合计$4\pi = 12.5664$。对亏格$g$，面积为$4\pi(g - 1)$。
:::

## 用程序计算轨道

程序可以把$\mathbb{D}$的等距变换存为形如$z \mapsto \frac{Az + B}{\bar{B}z + \bar{A}}$的映射，其中$|A|^2 - |B|^2 = 1$，并对矩阵做乘法。

::: algorithm alg:qiso-octagon (边的配对与轨道)
1. 输入：亏格$g$和字长$n$
2. 设$\cosh r = \cot \frac{\pi}{4g}$。对每个$k$，令$t_k$为：先旋转$\pi - \frac{2\pi j(k)}{4g}$，再沿实轴平移$2r$，最后旋转$\frac{2\pi k}{4g}$。
3. 从只含恒等变换的列表开始
4. 重复$n$次：把列表中每个新元素在右侧乘以每个$t_k$，若乘积把$0$移到新的点，就把它加入列表
5. 返回附有字长的列表
:::

第4步在较小容差内比较点。长度为$0, 1, 2, 3, 4$的元素个数分别是$1, 8, 56, 392, 2736$。

::: algorithm alg:qiso-constants (给定误差下的最佳因数)
1. 有限多组距离$(a, b)$、$a = d(x, x')$和$b = d(f(x), f(x'))$，以及一个数$C \geq 0$
2. 令$L = 1$。
3. 对每个满足$a > 0$的对，将$L$替换为$L$、$\frac{b - C}{a}$和$\frac{a}{b + C}$中最大的一个；若这样的对满足$b + C = 0$，则没有$L$能行：返回$\infty$
4. 返回 $L$
:::

当长度从$1$到$4$时，距离$d(0, \gamma 0)$介于$3.0571$与$12.2286$之间。对每个长度，都有一些元素使边界$d(0, \gamma 0) \leq 2r|\gamma|$取等号。@exr:qiso-orbit-constants计算最佳常数。

::: check chk:qiso-surface
1. 在@eq:qiso-cosine中代入$\gamma = \frac{\pi}{2}$。当$a = b$很大时，比较$c$与$a + b$。
2. 当$g = 3$时，我们绕过一个角，经过各边的顺序是什么？
3. 为什么当$g$取每个值时，角为$\frac{\pi}{2g}$的正$4g$边形的边长等于其内切圆半径的两倍？
:::
