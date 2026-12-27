---
title: 局部高斯-博内定理
---

现在我们把各部分拼起来。沿单连通区域的边界，测地曲率等于切线相对于标架的转向加上项$a u' + b v'$（@eq:lgb-kappa-g）。转向的总和等于$2\pi$减去各外角（@thm:lgb-turning-tangents-patch），而格林公式把$a\,du + b\,dv$的积分化为高斯曲率的积分（@eq:lgb-frame-curvature）。

## 定理

::: theorem thm:lgb-gauss-bonnet (局部高斯-博内定理)
设$R$是有向曲面$S$中的一个单连通区域，$\boldsymbol{\alpha}$是它的取正定向的边界，各边$\boldsymbol{\alpha}_i$位于$[s_{i-1}, s_i]$上，测地曲率为$\kappa_g$，外角为$\theta_1, \dots, \theta_k$。则
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g(s)\,ds + \iint_R K\,dA + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-gauss-bonnet}
:::

::: proof
设$\mathbf{x} \colon U \to S$为正坐标图，$D \subseteq U$为@def:lgb-simple-region中相应的区域，其中$R = \mathbf{x}(D)$，而$\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$。在边$i$上，设$\varphi_i$是$\boldsymbol{\alpha}_i'$与$\mathbf{e}_1$的夹角。由@eq:lgb-kappa-g可得
$$ \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \varphi_i(s_i) - \varphi_i(s_{i-1}) + \int_{s_{i-1}}^{s_i} \Big( a\frac{du}{ds} + b\frac{dv}{ds} \Big) ds . $$
所有边上的最后一个积分之和是场量$(a, b)$沿闭合曲线$\boldsymbol{\beta} = (u, v)$的线积分，该曲线顺时针绕行$D$。函数$a$和$b$在$U$上光滑，且包含$D$，因此格林公式（@thm:green-general）和@eq:lgb-frame-curvature成立。
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_D K\sqrt{EG - F^2}\,du\,dv = -\iint_R K\,dA , $$
其中最后一步用到了曲面上区域积分的定义（@def:ffm-area）。所以
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) - \iint_R K\,dA , $$
并且@thm:lgb-turning-tangents-patch把右边第一个和式替换为$2\pi - \sum \theta_i$。
:::

关系式@eq:lgb-gauss-bonnet就是**局部高斯-博内定理**。它的三项都只依赖第一基本形式：测地曲率（第8章）、高斯曲率（绝妙定理）和角度。所以这个定理是内在的，对一张只弯曲、不拉伸的曲面片照样成立。对于没有顶点的光滑边界，它写为
$$ \oint \kappa_g\,ds + \iint_R K\,dA = 2\pi . $$
在平面上，$K = 0$，且$\kappa_g$是有向曲率，于是该定理就是带角点曲线的转向切线定理（@thm:gpc-hopf-piecewise），适用于$C^2$类曲线。在曲面上，当区域内$K > 0$时，区域边界的转向比平面上少；当区域内$K < 0$时，转向比平面上多。区域内的高斯曲率恰好补上这个差额。

证明中有两处值得再看一看。标架$\mathbf{e}_1$、$\mathbf{e}_2$以及函数$a$和$b$依赖于坐标图，但它们会相互抵消：它们出现在第一个和中，也出现在线积分中，符号正好相反。而转向数$2\pi$来自平面：由上同调霍普夫定理（@thm:gpc-hopf）给出，再通过@thm:lgb-turning-tangents-patch的变形带到曲面上。条件“$R$位于同一坐标图中”用了两次：一次用于标架，一次用于格林公式。第10章将去掉这个条件。

## 半球

::: proposition prop:lgb-hemisphere (半球)
设$R$是单位球面$S^2$的上半部分$z \ge 0$，取外法向；设$\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$是从@prop:rsf-stereographic的南极出发的坐标图。那么$R$是单位圆盘$D$对应的单连通区域$\mathbf{x}(D)$，沿它的边界（赤道，从上方看是逆时针方向）：

1. 切线与$\mathbf{e}_1$的夹角转到$2\pi$，并且$\oint a\,du + b\,dv = -2\pi$；
2. 测地曲率是$0$，并且$\iint_R K\,dA = 2\pi$。

所以@eq:lgb-gauss-bonnet中的三项分别是$0$、$2\pi$和$0$。
:::

::: proof
坐标图在$\mathbf{x}(0, 0) = (0, 0, 1)$处的法向是$(0, 0, 1)$，即外法向，所以这个坐标图是正坐标图，因为它连通。第三个坐标$\ge 0$恰好当$u^2 + v^2 \le 1$时成立，所以$R = \mathbf{x}(D)$，单位圆映到赤道上。由@eq:rsf-stereo-metric可知，该坐标图是等温的，$\lambda = 2/(1 + r^2)$，其中$r^2 = u^2 + v^2$。所以$\mathbf{e}_1 = \mathbf{x}_u/\lambda$，而$d\mathbf{x}$是$\lambda$乘以一个旋转，这保持了平面中向量之间的夹角。切线与$\mathbf{e}_1$的夹角，就是单位圆的切线与$(1, 0)$的夹角，它转过了$2\pi$。

由@eq:lgb-isothermal之前的说明可知，$a\,du + b\,dv = -(\log\lambda)_v\,du + (\log\lambda)_u\,dv$。在单位圆上，令$u = \cos t$，$v = \sin t$，这等于$\log\lambda$沿向外半径方向的导数乘以$dt$。由于$\log\lambda = \log 2 - \log(1 + r^2)$，该导数在$r = 1$处等于$-2r/(1 + r^2) = -1$。因此，$\oint a\,du + b\,dv = -2\pi$。

由@eq:lgb-kappa-g可知，$\kappa_g$的积分是$2\pi - 2\pi = 0$。赤道是大圆，因此是测地线。在每个点处，由平面$z = 0$中的对称性确实有$\kappa_g = 0$；该对称性将$R$映到下半部分，并保持赤道不变。在单位球面$K = 1$上，$\iint_R K\,dA$等于半球的面积$2\pi$。
:::

::: lean prop:lgb-hemisphere
:::

相同的计算对每个帽状区域都成立 $z \ge \sin v_0$。其边界具有常数测地曲率 $\tan v_0$，为 @ex:lgb-latitude，长度为 $2\pi\cos v_0$，因此 $\oint \kappa_g\,ds = 2\pi\sin v_0$，该帽状区域的面积为 $2\pi(1 - \sin v_0)$。总和为 $2\pi$。@exr:lgb-latitude-region要求详细说明。@fig:lgb-opening展示了一个有三个角的区域，下一节将讨论此类区域。

::: check chk:lgb-theorem
1. 单位球的一个简单区域具有光滑边界且满足$\oint \kappa_g\,ds = \pi$。它的面积是多少？
2. 半径为$r$的平面圆盘，其边界具有常曲率$1/r$。验证@eq:lgb-gauss-bonnet。
3. 一个边界光滑的简单区域位于一个曲面上，且满足$K \le 0$。证明$\oint \kappa_g\,ds \ge 2\pi$。
:::
