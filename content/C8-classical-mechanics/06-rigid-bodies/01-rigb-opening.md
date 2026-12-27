---
title: 刚体的位置
---

一本书的原子太多，无法逐一追踪，但其位置只需少数几个数字来描述。本节用一个旋转来代替这本书@arnold1989§28。

## 整个刚体用一个旋转表示

::: definition def:rigb-rigid-body (具有固定点的刚体)
以 $\mathbf{0}$ 为固定点的 **刚体** 是一个有限点系，各质点的质量为 $m_i > 0$，位置向量为 $\mathbf{b}_i \in \mathbb{R}^3$，且这些向量不全在过 $\mathbf{0}$ 的同一条直线上。它的位置是
$$ \mathbf{x}_i = R\,\mathbf{b}_i \qquad \text{for all } i, \text{ with one rotation } R \in SO(3) . $$ {#eq:rigb-position}
向量$\mathbf{b}_i$与时间无关。
:::

::: lean def:rigb-rigid-body
:::

一个具有连续密度$\rho$的区域$D$上的物体，处理方式相同。求和式$\sum_i m_i(\dots)$变为积分式$\int_D (\dots)\,\rho\,d\mathbf{b}$，我们对两者都写成求和形式。

由@ex:lagm-spaces的第4部分，位形空间是$Q = SO(3)$。那里需要用到关于同一条直线的条件。如果所有$\mathbf{b}_i$都在这条直线上，那么绕这条直线旋转不会移动任何点，不同的$R$会给出相同的位形。在另一种情况下，$\mathbf{b}_i$中有两个向量线性无关，它们的像决定了$R$。此外，$R \mapsto (R\mathbf{b}_i)_i$是紧流形$SO(3)$（即@thm:smf-so3）到其像的嵌入。它的微分是单射，因为要使$\mathbf{w} \times \mathbf{b}_i = \mathbf{0}$对所有$i$都成立，需要$\mathbf{w} = \mathbf{0}$。所以$Q$的维数是$3$。

在空中运动的物体没有固定点。它的质心像一个质量为$m$的质点那样运动，而绕质心的转动是另一个独立问题：@exr:rigb-konig把拉格朗日量分成两部分。因此，对自由物体，我们把$\mathbf{0}$放在质心处。

## 两个坐标系

::: definition def:rigb-frames (体坐标系和空间坐标系)
**空间坐标系**是$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$的固定正交基$\mathbb{R}^3$。在位置$R$处的**体坐标系**是基$R\mathbf{e}_1, R\mathbf{e}_2, R\mathbf{e}_3$，该基随物体转动。若一个向量在空间坐标系中的分量为$\mathbf{v}$，则其在体坐标系中的分量为$R^{\mathsf T}\mathbf{v}$。
:::

::: lean def:rigb-frames
:::

因此，刚体上一点在体坐标系中的分量$\mathbf{b}$保持不变，在空间坐标系中的分量$\mathbf{x} = R\mathbf{b}$随时间变化，如@fig:rigb-frames所示。矩阵$R$把体坐标系分量转换为空间坐标系分量。本章中，下标为$s$的向量表示空间分量，而$\boldsymbol{\Omega}$、$\mathbf{M}$和$\boldsymbol{\gamma}$表示体坐标系分量。

::: figure fig:rigb-frames {fig=c8-rigb-frames width=0.7}
在某一位置处的空间坐标系（细线表示）和体坐标系（粗线表示）$R$。该点在体坐标系中的分量为$\mathbf{b} = (0.7, 0.5, 0.6)$，沿$R\mathbf{e}_1$读取，再沿虚线路径读取。在空间坐标系中的分量为$\mathbf{x} = R\mathbf{b}$。
:::

## 欧拉角

三个角是表示$R$的常用方法。

::: definition def:rigb-euler-angles (欧拉角)
旋转的**欧拉角**$\varphi, \theta, \psi$是带有$0 \le \theta \le \pi$和
$$ R = R(\mathbf{e}_3, \varphi)\,R(\mathbf{e}_1, \theta)\,R(\mathbf{e}_3, \psi) . $$ {#eq:rigb-euler-angles}
:::

::: lean def:rigb-euler-angles
:::

从右往左读：绕第三轴转动$\psi$，绕第一轴倾斜$\theta$，再绕第三轴转动$\varphi$，每次都绕空间坐标系的轴转动。@fig:rigb-euler-angles给出了结果。不同教材采用的轴序可能不同，所以使用表格前先核对公式。物体第三轴的方向为
$$ R\mathbf{e}_3 = (\sin\theta\sin\varphi, \; -\sin\theta\cos\varphi, \; \cos\theta) . $$ {#eq:rigb-axis}
所以$\theta$是它与竖直方向的夹角。

::: figure fig:rigb-euler-angles {fig=c8-rigb-euler-angles width=0.65}
欧拉角$\varphi = 50°$、$\theta = 40°$、$\psi = 60°$。角$\varphi$把$\mathbf{e}_1$转到水平圆盘与倾斜圆盘的交线（虚线）处，$\theta$绕这条交线倾斜，$\psi$则绕物体自身的轴转动。
:::

::: proposition prop:rigb-euler-chart (欧拉角何时成为坐标)
设$C_+$和$C_-$分别为所有满足$R \in SO(3)$且$R\mathbf{e}_3 = \mathbf{e}_3$和满足$R\mathbf{e}_3 = -\mathbf{e}_3$的集合。它们都是圆。公式@eq:rigb-euler-angles给出从$S^1 \times (0, \pi) \times S^1$到$SO(3)$中去掉$C_+$和$C_-$后的双射，而且是微分同胚。
:::

::: proof
固定$\mathbf{e}_3$的旋转是$R(\mathbf{e}_3, \alpha)$，其中的角$\alpha$按模$2\pi$取值。所以$C_+$是一个圆，$C_- = R(\mathbf{e}_1, \pi)\,C_+$也是一个圆。

设$R \notin C_+ \cup C_-$。由@eq:rigb-axis，向量$R\mathbf{e}_3 \ne \pm\mathbf{e}_3$决定了$\theta \in (0, \pi)$，进而决定了$\varphi$模$2\pi$。旋转$R(\mathbf{e}_1, \theta)^{\mathsf T}R(\mathbf{e}_3, \varphi)^{\mathsf T}R$固定$\mathbf{e}_3$，所以它是$R(\mathbf{e}_3, \psi)$，其中角$\psi$按模$2\pi$取值。因此这个光滑映射是双射。它的微分可逆，这由下文@eq:rigb-euler-omega说明：$\varphi', \theta', \psi'$的系数矩阵的三列行列式为$-\sin\theta \ne 0$。由反函数定理，逆映射也光滑。
:::

::: lean prop:rigb-euler-chart
:::

在$\theta = 0$处，旋转是$R(\mathbf{e}_3, \varphi + \psi)$，此时只能确定两个角的和。$\theta = \pi$处只能确定$\varphi - \psi$。若物体的第三轴接近竖直方向，它的角$\varphi$和$\psi$会变化得很快；这是坐标的缺陷，不是物体本身的问题。

::: check chk:rigb-opening
1. 一根杆很细，可以绕其一端在任意方向转动。它的构型空间是什么？
2. 在某一位置，体坐标系为$R\mathbf{e}_1 = \mathbf{e}_2$，$R\mathbf{e}_2 = -\mathbf{e}_1$，$R\mathbf{e}_3 = \mathbf{e}_3$。体上一点$\mathbf{b} = (1, 0, 2)$的空间分量是多少？空间向量$\mathbf{e}_1$的体坐标系分量是多少？
3. 求$\theta$以及问题2中旋转的所有数对$(\varphi, \psi)$。
:::
