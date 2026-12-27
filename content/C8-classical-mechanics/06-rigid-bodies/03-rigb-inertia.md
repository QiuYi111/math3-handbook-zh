---
title: 惯性
---

质量为$m$的质点具有动能$\frac12m\lvert\mathbf{v}\rvert^2$。对于转动物体，角速度取代了$\mathbf{v}$，对称矩阵取代了$m$。

## 惯性张量

由@prop:rigb-velocities可知，点$\mathbf{b}_i$的速度为$\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert$，再由@prop:cross-orthogonal可得$\lvert\boldsymbol{\Omega} \times \mathbf{b}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2\lvert\mathbf{b}\rvert^2 - (\boldsymbol{\Omega} \cdot \mathbf{b})^2$。这是关于$\boldsymbol{\Omega}$的二次型。

::: definition def:rigb-inertia-tensor (惯性张量)
刚体关于原点$\mathbf{0}$的**惯性张量**是如下对称矩阵
$$ \mathbb{I} = \sum_i m_i\bigl(\lvert\mathbf{b}_i\rvert^2\,I - \mathbf{b}_i\mathbf{b}_i^{\mathsf T}\bigr) . $$ {#eq:rigb-inertia}
:::

::: lean def:rigb-inertia-tensor
:::

所以动能是
$$ T = \tfrac12\sum_i m_i\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert^2 = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$ {#eq:rigb-kinetic}
对于单位矢量$\mathbf{n}$，$\mathbb{I}\mathbf{n} \cdot \mathbf{n} = \sum_i m_i\lvert\mathbf{n} \times \mathbf{b}_i\rvert^2$这个数等于各质点质量乘以它们到$\mathbf{n}$所表示直线的距离的平方之和。这就是关于该轴的转动惯量（@def:moment-of-inertia）。矩阵$\mathbb{I}$是常量，因为$\mathbf{b}_i$是常量。在空间系中，该矩阵为$R\,\mathbb{I}R^{\mathsf T}$，它会随刚体转动而变化。

角动量也对应同一个矩阵。在空间系中，$\mathbf{M}_s = \sum_i m_i\,\mathbf{x}_i \times \mathbf{x}_i'$（@def:nwtn-angular-momentum）。由@prop:rigb-velocities和@eq:rigb-cross-rotation可知，它等于$R\sum_i m_i\,\mathbf{b}_i \times (\boldsymbol{\Omega} \times \mathbf{b}_i)$。利用恒等式$\mathbf{b} \times (\boldsymbol{\Omega} \times \mathbf{b}) = \lvert\mathbf{b}\rvert^2\boldsymbol{\Omega} - (\mathbf{b} \cdot \boldsymbol{\Omega})\mathbf{b}$可得
$$ \mathbf{M}_s = R\,\mathbf{M} , \qquad \mathbf{M} = \mathbb{I}\,\boldsymbol{\Omega} . $$ {#eq:rigb-momentum}
向量$\mathbf{M}$是机体系中的角动量。一般而言，它不平行于$\boldsymbol{\Omega}$，本章其余部分讨论的就是这一现象。

::: definition def:rigb-principal-moments (主转动惯量)
$\mathbb{I}$的特征值$I_1, I_2, I_3$是该刚体关于原点$\mathbf{0}$的**主转动惯量**。由特征向量组成的标准正交基，其各向量所确定的直线就是该刚体的主轴。
:::

::: lean def:rigb-principal-moments
:::

由@cor:principal-axes可知，这样的基存在。我们旋转刚体坐标，使主轴与坐标轴重合。于是$\mathbb{I} = \operatorname{diag}(I_1, I_2, I_3)$，且$2T = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2$。

由@eq:rigb-kinetic可知，$\mathbb{I}\mathbf{w} \cdot \mathbf{w} \ge 0$，并且只有当所有$\mathbf{b}_i$都平行于$\mathbf{w}$时，才成立$0$。因此，对于@def:rigb-rigid-body意义下的刚体，矩阵$\mathbb{I}$是正定的，并且$I_1, I_2, I_3 > 0$。如果质量都位于过原点$\mathbf{0}$的一条直线上，则至少有一个转动惯量为$0$，且$\mathbb{I}$没有逆矩阵。本节的公式对这类物体仍然成立，但下面的欧拉方程需要$I_i > 0$。

## 计算转动惯量

::: example ex:rigb-rod-box-cube (一根杆，一个盒子，一个立方体)
三者密度均匀，质量都是$m$，且$\mathbf{0}$是它们的中心。

1. 一根长为$l$的细杆沿$\mathbf{e}_3$放置：$\int b_3^2 = \frac ml\int_{-l/2}^{l/2}z^2\,dz = \frac{1}{12}ml^2$。因此$I_1 = I_2 = \frac{1}{12}ml^2$，且$I_3 = 0$。
2. 一个长方体，三条边长$a_1, a_2, a_3$分别沿坐标轴方向：与细杆类似，$\rho\,b_j^2$的积分是$\frac{1}{12}ma_j^2$；由对称性，乘积$b_jb_k$的积分为$0$。所以
$$ I_1 = \tfrac{1}{12}m(a_2^2 + a_3^2) , \qquad I_2 = \tfrac{1}{12}m(a_3^2 + a_1^2) , \qquad I_3 = \tfrac{1}{12}m(a_1^2 + a_2^2) . $$ {#eq:rigb-box}
3. 边长为$a$的立方体有$\mathbb{I} = \frac16ma^2I$。因此，每条通过中心的直线都是主轴，关于立方体对角线的转动惯量也是$\frac16ma^2$。
:::

边长最长的那一边对应的转动惯量最小。一张A4纸的两边长度之比为$\sqrt2$。取$a_1 = \sqrt2\,a_2$和$a_3 = 0$，由公式@eq:rigb-box可得三个转动惯量之比为$1 : 2 : 3$。这就是我们的标准物体：$I = (1, 2, 3)$（取适当的单位）。

::: proposition prop:rigb-parallel-axis (平行轴)
设$m$为物体的质量，$\mathbb{I}_c$为关于质心的惯性张量，$\mathbf{a}$为从另一点$P$指向质心的矢量。则关于点$P$、且坐标轴与原来平行的惯性张量为
$$ \mathbb{I}_P = \mathbb{I}_c + m\bigl(\lvert\mathbf{a}\rvert^2\,I - \mathbf{a}\mathbf{a}^{\mathsf T}\bigr) . $$ {#eq:rigb-parallel-axis}
:::

::: proof
由$P$可知，这些点的位置是$\mathbf{a} + \mathbf{b}_i$，其中$\sum_i m_i\mathbf{b}_i = \mathbf{0}$。对于向量$\mathbf{w}$，
$$ \mathbb{I}_P\mathbf{w} \cdot \mathbf{w} = \sum_i m_i\lvert\mathbf{w} \times \mathbf{a} + \mathbf{w} \times \mathbf{b}_i\rvert^2 = m\lvert\mathbf{w} \times \mathbf{a}\rvert^2 + \mathbb{I}_c\mathbf{w} \cdot \mathbf{w} . $$
交叉项是 $2(\mathbf{w} \times \mathbf{a}) \cdot (\mathbf{w} \times \sum_i m_i\mathbf{b}_i) = 0$。两个具有相同二次型的对称矩阵相等。
:::

::: lean prop:rigb-parallel-axis
:::

对于每个方向，通过质心的轴所产生的力矩最小，而距离为$d$的轴则增加$md^2$。

::: proposition prop:rigb-triangle (哪些转动惯量是可能的)
主转动惯量满足$I_1 + I_2 \ge I_3$、$I_2 + I_3 \ge I_1$和$I_3 + I_1 \ge I_2$。当且仅当所有质量都位于平面$b_3 = 0$内时，等式$I_1 + I_2 = I_3$成立。
:::

::: lean prop:rigb-triangle
:::

证明见@exr:rigb-triangle。所以没有物体具有转动惯量$1, 1, 3$。转动惯量$1, 2, 3$是扁平物体的极端情形。

@fig:rigb-ellipsoid给出了集合$\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$，即盒子的惯性椭球。沿单位向量$\mathbf{n}$方向，椭球上的点到$\mathbf{0}$的距离为$1/\sqrt{\mathbb{I}\mathbf{n} \cdot \mathbf{n}}$。转动惯量小的方向，椭球伸得长，所以椭球的形状大致与物体相似。

::: figure fig:rigb-ellipsoid {fig=c8-rigb-ellipsoid width=0.7}
一个边长为$1.6$、$1$、$0.5$的盒子及其惯性椭球$\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$，以适当比例绘制。两者具有相同的主轴，且椭球的最长轴与盒子的最长边方向一致。
:::

::: check chk:rigb-inertia
1. 四个相等的质量位于平面$b_3 = 0$内一个正方形的四个顶点，正方形的中心为$\mathbf{0}$。证明$I_1 = I_2$，且$I_3 = 2I_1$。
2. 对于哪些物体，$\mathbb{I}$不是正定的？
3. 某物体关于一条轴的转动惯量为$5$，质量为$2$，该轴到质心的距离为$1$。求该物体关于另一条平行轴的转动惯量，这条轴到质心的距离为$2$。
:::
