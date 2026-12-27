---
title: 极小曲面的高斯映射
---

在极小曲面上，两个主曲率互为相反数。本节说明由此得到的高斯映射性质：在 $K \ne 0$ 处它保持角度，曲率从不为正，恩内珀曲面的总曲率为 $-4\pi$。

## 共形高斯映射

设$S$为一个最小曲面，其高斯映射为$N$。在每一点处，形状算子$W_{\mathbf{p}} = -dN_{\mathbf{p}}$是自伴的（@thm:gmap-self-adjoint）。因此$dN_{\mathbf{p}}$是自伴的，其特征值为$-k_1$和$-k_2$，而$H = 0$表明$k_2 = -k_1$。

::: proposition prop:msf-nonpositive (最小曲面具有 $K \le 0$)
极小曲面每一点处都有 $K = -k_1^2 \le 0$，并且恰在其平面点处有 $K = 0$。
:::

::: proof
由$k_2 = -k_1$可得$K = k_1 k_2 = -k_1^2$。这恰好等于$0$，当且仅当$k_1 = k_2 = 0$，而这正是平面点的定义。
:::

::: lean prop:msf-nonpositive
:::

::: theorem thm:msf-gauss-map-conformal (高斯映射是共形的)
设$S$为一个最小曲面。则对所有$\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = -K(\mathbf{p}) \, \langle \mathbf{a}, \mathbf{b} \rangle . $$ {#eq:msf-gauss-conformal}
所以，在每个满足$K \ne 0$的点附近，高斯映射是将$S$映入单位球的保角映射，其中$\mu^2 = -K$按@def:ffm-conformal定义。
:::

::: proof
设$\mathbf{e}_1$、$\mathbf{e}_2$为主方向的正交基，具有$dN_{\mathbf{p}}(\mathbf{e}_1) = -k_1\mathbf{e}_1$和$dN_{\mathbf{p}}(\mathbf{e}_2) = k_1\mathbf{e}_2$。对于$\mathbf{a} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$和$\mathbf{b} = b_1\mathbf{e}_1 + b_2\mathbf{e}_2$，
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = \langle -k_1 a_1\mathbf{e}_1 + k_1 a_2\mathbf{e}_2, \ -k_1 b_1\mathbf{e}_1 + k_1 b_2\mathbf{e}_2 \rangle = k_1^2 (a_1 b_1 + a_2 b_2) . $$
由 @prop:msf-nonpositive 得 $k_1^2 = -K$。在 $K \ne 0$ 处，微分 $dN_{\mathbf{p}}$ 可逆，所以由 @thm:rsf-inverse-function，$N$ 在该处是局部微分同胚；而 @eq:msf-gauss-conformal 正是 @def:ffm-conformal 的条件。
:::

::: lean thm:msf-gauss-map-conformal
:::

部分逆命题成立。如果对所有 $\mathbf{a}$ 都有 $\lvert dN_{\mathbf{p}}(\mathbf{a}) \rvert = \mu \lvert \mathbf{a} \rvert$，其中 $\mu > 0$，那么 $k_1^2 = k_2^2 = \mu^2$，所以 $k_2 = -k_1$ 或 $k_2 = k_1$。高斯映射共形的曲面要么是极小曲面，要么只有脐点；球面是第二类曲面。

## 数据中的曲率

对于由魏尔斯特拉斯数据给出的曲面，@eq:msf-normal 表明 $N = \boldsymbol{\sigma} \circ g$，其中 $\boldsymbol{\sigma}$ 是立体投影映射 @eq:rsf-stereo-inverse。这就给出了 $K$ 的闭式表达。

::: proposition prop:msf-curvature-data (数据表面的曲率)
在 Weierstrass 数据为$(f, g)$的曲面的正则点处，
$$ K = -\bigg( \frac{4 \, \lvert g' \rvert}{\lvert f \rvert \, (1 + \lvert g \rvert^2)^2} \bigg)^2 . $$ {#eq:msf-curvature}
:::

::: proof
将$g = a + ib$表示为平面上的一个映射$(u, v) \mapsto (a, b)$。由@eq:msf-polynomial、$a_u + ib_u = g'$和$a_v + ib_v = ig'$可知，这个映射的偏导数矩阵是$\lvert g' \rvert$乘以一个旋转矩阵，并且它将所有长度乘以因子$\lvert g' \rvert$。由@eq:rsf-stereo-metric知，$\boldsymbol{\sigma}$将长度乘以因子$2/(1 + \lvert g \rvert^2)$。因此，$(N \circ \mathbf{x})_u$的长度为$2\lvert g' \rvert/(1 + \lvert g \rvert^2)$，而$\mathbf{x}_u$的长度为$\lambda = \frac12 \lvert f \rvert (1 + \lvert g \rvert^2)$。由@eq:msf-gauss-conformal与$\mathbf{a} = \mathbf{b} = \mathbf{x}_u$可知，
$$ -K = \frac{\lVert dN(\mathbf{x}_u) \rVert^2}{\lVert \mathbf{x}_u \rVert^2} = \frac{4\lvert g' \rvert^2}{(1 + \lvert g \rvert^2)^2} \cdot \frac{4}{\lvert f \rvert^2 (1 + \lvert g \rvert^2)^2} . $$
这是@eq:msf-curvature。
:::

所以曲面的平面点是 $g'$ 的零点。对数据 $(f, z)$，没有平面点，且高斯映射是一一对应的，因为 $\boldsymbol{\sigma}$ 和 $z \mapsto z$ 都是一一对应的。

## 恩奈珀曲面的总曲率

::: proposition prop:msf-enneper-total (恩奈珀曲面的总曲率)
设 $D_R$ 是 @ex:msf-enneper-data 的坐标图中的圆盘 $u^2 + v^2 \le R^2$。则
$$ \iint_{D_R} K \, dA = -\frac{4\pi R^2}{1 + R^2} , $$
且当 $R \to \infty$ 时它趋于 $-4\pi$。高斯映射把 $D_R$ 一一对应地映到面积为 $4\pi R^2/(1 + R^2)$ 的球冠上，并把整个曲面映到去掉北极的球面上。
:::

::: proof
对于 $f = 1$、$g = z$ 和 $r^2 = u^2 + v^2$，由 @eq:msf-curvature 得 $K = -16/(1 + r^2)^4$，并且 $dA = \lambda^2 \, du \, dv$ 且 $\lambda^2 = (1 + r^2)^2/4$。在极坐标中
$$ \iint_{D_R} K \, dA = -\int_0^{2\pi} \!\! \int_0^R \frac{4 r}{(1 + r^2)^2} \, dr \, d\theta = -8\pi \Big[ -\frac{1}{2(1 + r^2)} \Big]_0^R = -\frac{4\pi R^2}{1 + R^2} . $$
由@eq:msf-normal可知，$N$将圆$r = R$映射到球面上高度为$(R^2 - 1)/(R^2 + 1)$的圆周，并将圆盘$D_R$映射到其下方的球冠。由@ex:ffm-cap可知，该球冠的面积为$2\pi \big( 1 + (R^2 - 1)/(R^2 + 1) \big) = 4\pi R^2/(1 + R^2)$。
:::

所以，圆盘的总曲率等于其高斯像面积的相反数，正如@thm:gcv-area-ratio对改变定向的高斯映射所预测的那样。曲面上的一小块及其像见@fig:msf-gauss-map。恩内珀曲面的总曲率为$-4\pi$，即球面面积的相反数。奥斯曼于1964年证明：具有有限总曲率的完备极小曲面的总曲率为$-4\pi m$，其中$m \ge 0$是整数。他还证明，该曲面的高斯映射在立体投影图中的表达式是一个次数为$m$的有理函数@osserman1964。

::: figure fig:msf-gauss-map {fig=g3-msf-gauss-map width=1.0}
左图：在@ex:msf-enneper-data的坐标图中，$r \le 1.2$的恩内珀曲面，以及圆$r = 0.4$、$0.8$、$1.2$和六条射线。右图：高斯映射下的像，即球面上的一块球冠。这些圆和射线分别映射到纬线圈和经线，并且仍然互相垂直。
:::

::: check chk:msf-gauss-map
1. 在@ex:msf-enneper-data的坐标图中，求恩奈珀曲面在原点处的$K$。
2. 螺旋面的高斯映射为什么不是一一对应的？
3. 当$R$取何值时，恩内珀曲面的圆盘$D_R$的总曲率为$-2\pi$？
:::
