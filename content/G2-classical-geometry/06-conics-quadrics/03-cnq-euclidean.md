---
title: 欧几里得分类
---

在A1的@ex:sym-ellipse中，旋转把$5x^2 + 4xy + 2y^2 = 6$变为不含$xy$项的椭圆。在那里，二次曲线的中心在$0$。现在我们允许有线性项。平面的等距变换是$x \mapsto R x + t$，其中$R$是正交矩阵（@thm:ipl-affine）。它通过@eq:cnq-change改变二次曲线的矩阵，其中$M = R$。

::: theorem thm:cnq-euclidean-normal-form (欧几里得标准型) {lean="none: the proof needs the spectral theorem for symmetric matrices, and it is long"}
对每个二次曲线$q$，存在一个等距变换，将$q$乘以一个非零因子后，变为以下二次曲线之一，其中$a \ge b > 0$，$p > 0$。

| 标准型 | 名称 | 标准型 | 名称 |
| --- | --- | --- | --- |
| $x^2/a^2 + y^2/b^2 - 1$ | 椭圆 | $x^2/a^2 + y^2/b^2$ | 点 |
| $x^2/a^2 + y^2/b^2 + 1$ | 虚椭圆 | $x^2/a^2 - y^2/b^2$ | 两条相交直线 |
| $x^2/a^2 - y^2/b^2 - 1$ | 双曲线 | $x^2 - a^2$ | 两条平行线 |
| $y^2 - 2 p x$ | 抛物线 | $x^2 + a^2$ | 两条虚平行直线 |
| | | $x^2$ | 二重直线 |

在双曲线的情形，不再要求$a \ge b$。在点与两条相交直线这两类中，$b = 1$。
:::

::: proof
由谱定理（@thm:spectral-real），存在正交矩阵$R$，满足$R^{\mathsf T} A R = \operatorname{diag}(\lambda_1, \lambda_2)$。通过把其中一列变号，我们可以取$\det R = 1$。作旋转$x = R x'$后，
$$ q = \lambda_1 x_1^2 + \lambda_2 x_2^2 + 2 b_1' x_1 + 2 b_2' x_2 + c , $$
这里我们省略$x$上的撇号。由于$A \ne 0$，至少有一个$\lambda_k$不为零。设$\lambda_1 \ne 0$。

若$\lambda_2 \ne 0$，平移$x_k \mapsto x_k - b_k' / \lambda_k$完成配方，得到$\lambda_1 x_1^2 + \lambda_2 x_2^2 + k$。当$k \ne 0$时，把$q$乘以$\pm 1/|k|$。若$\lambda_1$与$\lambda_2$同号，得到椭圆、虚椭圆或点。若异号，交换坐标轴后得到双曲线，或得到两条相交直线。交换坐标轴是旋转$\pi/2$，也使$a \ge b$成立。

若$\lambda_2 = 0$，对$x_1$配方，得$\lambda_1 x_1^2 + 2 b_2' x_2 + c'$。若$b_2' \ne 0$，把$x_2$平移$c' / (2 b_2')$，消去$c'$。剩下$\lambda_1 x_1^2 + 2 b_2' x_2$。旋转$\pm\pi/2$并乘以因子$1/\lambda_1$，得到$y^2 - 2 p x$，其中$p = |b_2' / \lambda_1|$。若$b_2' = 0$，得$\lambda_1 x_1^2 + c'$，从而得到最后三种形式。
:::

@fig:cnq-normal-form是一个例子。有中心的二次曲线的轴就是它的主轴，即$A$的特征向量（@cor:principal-axes）。

::: example ex:cnq-euclidean (标准型)
设$q = 5x^2 + 4xy + 8y^2 - 18x - 36y + 9$。这里$A$的行是$(5, 2)$和$(2, 8)$，特征值为$4$和$9$，单位特征向量为$u_1 = (2, -1)/\sqrt5$和$u_2 = (1, 2)/\sqrt5$。中心由$A t = (9, 18)$解出，所以$t = (1, 2)$，且$q(t) = -36$。用坐标$x = t + s_1 u_1 + s_2 u_2$表示，
$$ q = 4 s_1^2 + 9 s_2^2 - 36 , \qquad \text{or} \qquad \frac{s_1^2}{9} + \frac{s_2^2}{4} = 1 . $$
所以$q$是椭圆，中心为$(1, 2)$，半轴长为$3$和$2$，长轴沿$u_1$方向，离心率为$\sqrt5/3$。
:::

::: figure fig:cnq-normal-form {fig=g2-cnq-normal-form}
欧氏标准型。(a) @ex:cnq-euclidean中的椭圆$5x^2 + 4xy + 8y^2 - 18x - 36y + 9 = 0$，中心为$(1, 2)$，轴沿特征向量$u_1$和$u_2$。(b) 经平移和旋转后的标准型$x^2/9 + y^2/4 = 1$。
:::

## 不变量

圆锥曲线的标准型是唯一的。为证明这一点，我们寻找等距变换不改变的量。

::: proposition prop:cnq-invariants (二次曲线的不变量) {lean="none: the proof needs the Euclidean normal form, which this library has not stated yet"}
在等距变换下，数$\operatorname{tr} A$、$\det A$和$\det \hat A$不变。在$q \mapsto \lambda q$下，它们分别乘以$\lambda$、$\lambda^2$和$\lambda^3$。特别地：

1. 若$\det A \ne 0$，标准型为$\lambda_1 x^2 + \lambda_2 y^2 + k$，其中$\lambda_1$、$\lambda_2$是$\lambda^2 - (\operatorname{tr} A) \lambda + \det A$的两个根，$k = \det \hat A / \det A$。
2. 若$\det A = 0$且$\det \hat A \ne 0$，则该二次曲线是抛物线，且$p^2 = -\det \hat A / (\operatorname{tr} A)^3$。
:::

::: proof
对等距变换$x = R x' + t$，由@eq:cnq-change得$A' = R^{\mathsf T} A R = R^{-1} A R$。这个矩阵与$A$相似，因此迹和行列式相同。还有$\det \hat A' = (\det R)^2 \det \hat A = \det \hat A$。因子$\lambda$使$2 \times 2$行列式乘以$\lambda^2$，使$3 \times 3$行列式乘以$\lambda^3$。

第一部分，形式$\lambda_1 x^2 + \lambda_2 y^2 + k$满足$\operatorname{tr} A = \lambda_1 + \lambda_2$、$\det A = \lambda_1 \lambda_2$和$\det \hat A = \lambda_1 \lambda_2 k$。第二部分，@thm:cnq-euclidean-normal-form的证明把$q$变为$\lambda x^2 + 2 \beta y$，不乘任何因子。其矩阵满足$\operatorname{tr} A = \lambda$和$\det \hat A = -\lambda \beta^2$。它是抛物线$x^2 = -2(\beta/\lambda) y$，所以$p^2 = \beta^2 / \lambda^2 = -\det \hat A / (\operatorname{tr} A)^3$。
:::

因此，当$\det A \ne 0$时，在抛物线的情形中，不变量确定了标准形式（正规形）。对于@thm:cnq-euclidean-normal-form的后三种形式，两条直线之间的距离$2a$确定了它的形式。例如，椭圆@ex:cnq-euclidean有$\operatorname{tr} A = 13$、$\det A = 36$和$\det \hat A = -1296$。因此$k = -36$，且$\lambda_1$、$\lambda_2$是$\lambda^2 - 13 \lambda + 36$的根$4$和$9$。数值$(\operatorname{tr} A)^2 / \det A$和$(\det \hat A)^2 / (\det A)^3$在$q \mapsto \lambda q$下保持不变。第一个不变量确定了比值$\lambda_1 / \lambda_2$，因而也确定了中心二次曲线在相似变换下的形状。对于椭圆$x^2/a^2 + y^2/b^2 = 1$，第二个不变量是$a^2 b^2$，它给出面积$\pi a b$（@exr:cnq-invariant-shape）。

::: check chk:cnq-euclidean
1. 求二次曲线$xy - 1$的$\operatorname{tr} A$、$\det A$和$\det \hat A$。
2. 求$xy - 1$的欧几里得正规形。
3. 在抛物线$x^2 - y$的正规形式中，求$p$。
:::
