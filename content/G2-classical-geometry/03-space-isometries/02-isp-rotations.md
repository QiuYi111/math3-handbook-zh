---
title: 空间的旋转
---

让球心固定，先绕一个方向旋转，再绕另一个方向旋转。球最终会绕同一个第三个方向转动。绕通过$0$的两条直线作旋转，复合后仍是绕通过$0$的某条直线的旋转；本节要证明这一点。工具是正交矩阵的一个特征向量。如果绕第一个轴转 θ，再绕第二个轴转 φ，则绕第三个轴转 θ + φ（这里的轴向可能不同）。同一句话的译文：绕通过同一点的两个轴旋转，复合后还是绕通过该点的某个轴的一次旋转。

::: theorem thm:isp-euler (欧拉旋转定理) {lean="none: the proof is long and is left to a later pass"}
$SO(3)$中的每个矩阵$A$都是绕通过$0$的直线旋转的变换$R_{\mathbf{u}, \theta}$，其中$\mathbf{u}$是单位向量，$\theta$是旋转角，且$0 \le \theta \le \pi$。若$A \ne I$，则$A$固定的向量恰为$\mathbf{u}$的倍数。
:::

::: proof
我们首先找一个固定向量。由于 $A^{\mathsf{T}} A = I$，
$$A - I = A (I - A^{\mathsf{T}}) = A (I - A)^{\mathsf{T}}.$$
取行列式，有 $\det A = 1$: $\det(A - I) = \det(I - A) = (-1)^3 \det(A - I)$。所以 $\det(A - I) = 0$，且存在单位向量 $\mathbf{u}$，满足 $A\mathbf{u} = \mathbf{u}$。

由垂直于$\mathbf{u}$的向量组成的平面$\mathbf{u}^\perp$被映到自身：若$x \cdot \mathbf{u} = 0$，则$Ax \cdot \mathbf{u} = Ax \cdot A\mathbf{u} = x \cdot \mathbf{u} = 0$。在$\mathbf{u}^\perp$中选取标准正交基$\mathbf{v}, \mathbf{w}$，且$\mathbf{v} \times \mathbf{w} = \mathbf{u}$。在基$\mathbf{v}, \mathbf{w}, \mathbf{u}$下，$A$的矩阵为
$$\begin{pmatrix} B & 0 \\ 0 & 1 \end{pmatrix},$$
其中$B$是$2 \times 2$的正交矩阵，且$\det B = \det A = 1$。由@prop:ipl-o2，$B$是旋转矩阵$R_\theta$，所以$A = R_{\mathbf{u}, \theta}$。若$\theta$属于$(\pi, 2\pi)$，把$\mathbf{u}$换成$-\mathbf{u}$，把$\theta$换成$2\pi - \theta$。这就得到$0 \le \theta \le \pi$。

若$A \ne I$，则$\theta \ne 0$，所以$R_\theta - I$可逆，且$A$不固定$\mathbf{u}^\perp$中的任何非零向量。若$a\mathbf{u} + x$形如$x$，且是$\mathbf{u}^\perp$中的固定向量，则$Ax = x$，所以$x = 0$。
:::

::: definition def:isp-axis (轴与角度)
对于$A \ne I$中的$SO(3)$，@thm:isp-euler的$\mathbb{R}\mathbf{u}$是$A$的**旋转轴**，$\theta$是其角度。
:::

::: lean def:isp-axis
:::

@fig:isp-euler展示了这种旋转。该证明还有一个推论。在奇数维中，同样的行列式技巧可找到特征值$1$，所以$\mathbb{R}^3$中的任一旋转总固定一条直线。在$\mathbb{R}^2$和$\mathbb{R}^4$中，它只能固定$0$。

::: figure fig:isp-euler {fig=g2-isp-euler width=0.55}
空间绕轴$\mathbb{R}\mathbf{u}$的旋转。垂直于$\mathbf{u}$的平面在自身内旋转角度$\theta$，点$x$绕轴沿圆周运动到$Ax$。
:::

## 由矩阵求轴和角

::: proposition prop:isp-trace-angle (由迹求角)
设$A = R_{\mathbf{u}, \theta}$在$SO(3)$中。则
$$\operatorname{tr} A = 1 + 2 \cos\theta,$$
而当$A \ne I$时，轴是$A - I$的零空间。此外，
$$(a_{32} - a_{23},\; a_{13} - a_{31},\; a_{21} - a_{12}) = 2 \sin\theta \; \mathbf{u}.$$
:::

::: proof
迹在基变换下不变（@prop:similar-trace），在基$\mathbf{v}, \mathbf{w}, \mathbf{u}$下，对角元素为$\cos\theta$、$\cos\theta$、$1$。由@thm:isp-euler，$A - I$的零空间是固定向量所在的直线。对于最后一个公式，设$K$是映射$x \mapsto \mathbf{u} \times x$的矩阵。在基$\mathbf{v}, \mathbf{w}, \mathbf{u}$下，有$\mathbf{u} \times \mathbf{v} = \mathbf{w}$和$\mathbf{u} \times \mathbf{w} = -\mathbf{v}$，所以在此基下$A - A^{\mathsf{T}} = 2 \sin\theta \, K$。两边都是线性映射的矩阵，而在每个满足$\mathbf{v} \times \mathbf{w} = \mathbf{u}$的标准正交基中，叉积都相同。所以$A - A^{\mathsf{T}} = 2\sin\theta\, K$在标准基下也成立。在标准基下
$$K = \begin{pmatrix} 0 & -u_3 & u_2 \\ u_3 & 0 & -u_1 \\ -u_2 & u_1 & 0 \end{pmatrix},$$
对角线以下的项给出该公式。
:::

::: lean prop:isp-trace-angle
:::

当$0 < \theta < \pi$时，最后一个公式给出$\mathbf{u}$及其符号。当$\theta = \pi$时，它给出$0$，但随后$A = 2\mathbf{u}\mathbf{u}^{\mathsf{T}} - I$，且$A + I$的每一个非零列都是$\mathbf{u}$的倍数。

::: example ex:isp-cyclic
置换矩阵
$$C = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$$
映射 $\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$。其迹是 $0$，所以 $\cos\theta = -1/2$ 和 $\theta = 2\pi/3$。命题的向量是 $(1, 1, 1)$，所以轴是通过 $(1, 1, 1)$ 的直线，从该点看，旋转呈逆时针方向转 $2\pi/3$。
:::

给定轴和旋转角的旋转有一个闭式公式。

::: theorem thm:isp-rodrigues (罗德里格斯公式)
设$\mathbf{u}$是单位向量。绕$\mathbf{u}$旋转$\theta$的旋转为
$$R_{\mathbf{u}, \theta}\, x = \cos\theta \; x + \sin\theta \; (\mathbf{u} \times x) + (1 - \cos\theta)(\mathbf{u} \cdot x)\, \mathbf{u}.$$
写成矩阵，就是$R_{\mathbf{u}, \theta} = I + \sin\theta \, K + (1 - \cos\theta) K^2$，其中$K$的定义见@prop:isp-trace-angle。
:::

::: proof
把$x = (\mathbf{u} \cdot x)\mathbf{u} + x_\perp$写出来，其中$x_\perp$属于$\mathbf{u}^\perp$。旋转固定第一部分。在平面$\mathbf{u}^\perp$中，向量$\mathbf{u} \times x_\perp$是$x_\perp$按正方向转过$\pi/2$所得，因为$\mathbf{u} \times \mathbf{v} = \mathbf{w}$且$\mathbf{u} \times \mathbf{w} = -\mathbf{v}$。所以旋转把$x_\perp$映射到$\cos\theta \, x_\perp + \sin\theta \, (\mathbf{u} \times x_\perp)$。现在利用$x_\perp = x - (\mathbf{u} \cdot x)\mathbf{u}$和$\mathbf{u} \times x_\perp = \mathbf{u} \times x$。至于矩阵形式，有$K^2 x = \mathbf{u} \times (\mathbf{u} \times x) = (\mathbf{u} \cdot x)\mathbf{u} - x$。
:::

::: lean thm:isp-rodrigues
:::

## 由反射得到旋转

::: proposition prop:isp-two-reflections (两个平面中的反射) {lean="none: the proof is long and is left to a later pass"}
设$\Pi_1$和$\Pi_2$是两个平面。若它们相交于直线$\ell$，夹角为$\varphi$，则$\sigma_{\Pi_2} \sigma_{\Pi_1}$是绕$\ell$旋转$2\varphi$。若两平面平行，则它是沿从$\Pi_1$到$\Pi_2$的向量的两倍所做的平移。
:::

::: proof
对于相交的平面，把$\ell$上的一个点放在$0$，并取基$\mathbf{v}, \mathbf{w}, \mathbf{u}$，使$\mathbf{u}$沿$\ell$。两个反射都固定$\mathbf{u}$，并且各自把$\mathbf{u}^\perp$映到自身。在$\mathbf{u}^\perp$上，它们分别是在各平面与$\mathbf{u}^\perp$相交所得直线上的反射，这两条直线夹角为$\varphi$。由@prop:ipl-two-reflections，它们的乘积是绕$\mathbf{u}^\perp$旋转$2\varphi$。对于平行平面，取$\mathbf{n}$垂直于两平面。两个反射只改变沿$\mathbf{n}$的坐标，而在该直线上，它们是关于相距$d$的两点的反射。它们的乘积是平移$2d$。
:::

因此，每一次旋转都可以写成两个反射的乘积，这两个反射的平面都经过旋转轴，夹角等于旋转角的一半。这解释了开篇提到的事实。设$A$和$A'$是绕通过$0$的轴的旋转，设$\Pi$是包含这两条轴的平面。记$A' = \sigma_\Pi \sigma_{\Pi_1}$和$A = \sigma_{\Pi_2} \sigma_\Pi$，其中$\Pi_1$是过$A'$的轴的平面，$\Pi_2$是过$A$的轴的平面。则$AA' = \sigma_{\Pi_2} \sigma_\Pi \sigma_\Pi \sigma_{\Pi_1} = \sigma_{\Pi_2} \sigma_{\Pi_1}$。平面$\Pi_1$和$\Pi_2$都经过$0$，因此$AA'$是绕它们公共直线的旋转。

## 分类

::: theorem thm:isp-classification (空间中等距变换的分类) {lean="none: the proof is long and is left to a later pass"}
空间中的每个直接等距变换都是恒等变换、平移、绕一条直线的旋转或螺旋运动。每个反向等距变换都是关于一个平面的反射、滑动反射或旋转反射。
:::

::: proof
设 $f(x) = Ax + b$。首先设 $A$为直接的。若 $A = I$，则 $f$是恒等变换或平移。否则 $A = R_{\mathbf{u}, \theta}$与 $\theta \ne 0$由 @thm:isp-euler得到。将 $b = t\mathbf{u} + b_\perp$用 $b_\perp$在 $\mathbf{u}^\perp$中表示。在 $\mathbf{u}^\perp$上，映射 $I - A$是可逆的，因此存在 $c$在 $\mathbf{u}^\perp$中，满足 $c - Ac = b_\perp$。然后
$$f(x) = A(x - c) + c + t\mathbf{u}.$$
映射$x \mapsto A(x - c) + c$是绕通过$c$、方向为$\mathbf{u}$的直线的旋转。若$t = 0$，它就是$f$；若$t \ne 0$，则$f$是这个旋转再沿轴平移$t\mathbf{u}$，即螺旋运动。

现在设$A$为对边。则$-A$在$SO(3)$中，所以$-A = R_{\mathbf{u}, \alpha}$由@thm:isp-euler得出，且$A = R_{\mathbf{u}, \alpha + \pi} M$，其中$M$是平面$\mathbf{u}^\perp$上的反射矩阵$I - 2\mathbf{u}\mathbf{u}^{\mathsf{T}}$。设$\theta = \alpha + \pi$。若$\theta \equiv 0$，则$A = M$固定平面$\mathbf{u}^\perp$。写出$b = t\mathbf{u} + b_\perp$。映射$x \mapsto Mx + t\mathbf{u}$是平面$\mathbf{u} \cdot x = t/2$上的反射，因此$f$在$b_\perp = 0$时是反射，在否则为滑动反射。若$\theta \not\equiv 0$，则$A$的特征值为$-1$和$e^{\pm i\theta}$，所以$I - A$可逆，且$f$有一个唯一的不动点$c$，满足$c - Ac = b$。于是$f(x) = A(x - c) + c$是绕过点$c$且方向为$\mathbf{u}$的旋转$\theta$，后接平面$c$上垂直于该方向的反射。
:::

该定理给出了每种类型所需的反射次数。由@prop:isp-two-reflections可知，两个反射的乘积是旋转或平移。螺旋运动没有不动点，也不是平移，所以需要四次反射。滑动反射和旋转反射都不是反射，所以需要三次。

::: check chk:isp-rotations
1. 求以$(0, -1, 0)$、$(1, 0, 0)$、$(0, 0, 1)$为行的矩阵的旋转轴和旋转角。
2. 矩阵$SO(3)$中的矩阵，其迹为$-1$。它的旋转角是多少？它的平方是什么？
3. 这个变换$(x, y, z) \mapsto (-y, x, z + 1)$是旋转还是螺旋运动？
:::
