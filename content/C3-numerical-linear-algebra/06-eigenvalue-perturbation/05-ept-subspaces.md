---
title: 不变子空间与角度
---

当两个特征值很接近时，它们的特征向量可能相去甚远（@eq:ept-eigenvector-condition），但它们张成的平面可以是稳定的。为了说明这一点，需要引入子空间之间的夹角。

## 标准角

设$\mathcal{X}$和$\mathcal{Y}$是$\mathbb{C}^n$的子空间，维数为$k$，其正交归一基分别位于$X$和$Y$的列中。

::: definition def:ept-canonical-angles (标准角)
设$\cos \theta_1 \ge \dots \ge \cos \theta_k$为$X^{*} Y$的奇异值，且$0 \le \theta_1 \le \dots \le \theta_k \le \pi / 2$。数$\theta_i$称为$\mathcal{X}$与$\mathcal{Y}$之间的**标准角**，记作$\Theta(\mathcal{X}, \mathcal{Y}) = \operatorname{diag}(\theta_1, \dots, \theta_k)$。
:::

这些角与基的选择无关。当$k = 1$时，$\cos \theta_1 = \lvert x^{*} y \rvert$。若$X^{*} Y = P \cos \Theta \, R^{*}$是SVD，则$X P$和$Y R$的列就是主向量，它们两两成角$\theta_i$。@fig:ept-angles展示了两个平面。

::: figure fig:ept-angles {fig=c3-ept-angles width=0.75}
平面$\operatorname{span}(e_1, e_2)$和$\operatorname{span}(e_1, \cos 35^\circ e_2 + \sin 35^\circ e_3)$，其基已旋转，使得一个平面中不含另一个平面的任何基向量。标准角为0°和35°。主向量是$e_1$与$e_1$，以及$e_2$与倾斜向量（带撇的那个）。
:::

最大的角表示子空间之间的距离。设$X_\perp$为$\mathcal{X}$补空间的一个正交基。由于$[X, X_\perp]$是酉矩阵，$Y^{*} Y = I$给出
$$ (X_\perp^{*} Y)^{*} (X_\perp^{*} Y) = I - (X^{*} Y)^{*} (X^{*} Y) , $$
其特征值为$1 - \cos^{2} \theta_i = \sin^{2} \theta_i$。因此
$$ \lVert \sin \Theta(\mathcal{X}, \mathcal{Y}) \rVert = \sin \theta_k = \lVert X_\perp^{*} Y \rVert . $$ {#eq:ept-sin-theta}
它也是正交投影的距$\lVert X X^{*} - Y Y^{*} \rVert$。

## sin θ 定理

设$A$和$A + E$为埃尔米特矩阵，满足$(A + E) \hat{X} = \hat{X} \hat{\Lambda}_1$，其中$n \times k$的$\hat{X}$是标准正交组，$\hat{\Lambda}_1$是对角矩阵，其元素属于$[a, b]$。设$A = [X_1, X_2] \operatorname{diag}(\Lambda_1, \Lambda_2) [X_1, X_2]^{*}$为酉对角化，其中$X_1$的大小为$n \times k$。

::: theorem thm:ept-davis-kahan (戴维斯与卡恩，sin θ 定理)
在此设定下，设$\delta > 0$，并假设$\Lambda_2$中的每个特征值都在区间$(a - \delta, b + \delta)$之外。则
$$ \lVert \sin \Theta(X_1, \hat{X}) \rVert \le \frac{\lVert E \hat{X} \rVert}{\delta} \le \frac{\lVert E \rVert}{\delta} . $$ {#eq:ept-davis-kahan}
:::

::: proof
把$(A + E) \hat{X} = \hat{X} \hat{\Lambda}_1$左乘$X_2^{*}$，并利用$X_2^{*} A = \Lambda_2 X_2^{*}$。取$S = X_2^{*} \hat{X}$时便得到
$$ \Lambda_2 S - S \hat{\Lambda}_1 = - X_2^{*} E \hat{X} . $$
设$c = (a + b) / 2$和$\rho = (b - a) / 2$，并把左边写成$(\Lambda_2 - c I) S - S (\hat{\Lambda}_1 - c I)$。$\Lambda_2 - c I$的对角元的模至少为$\rho + \delta$，$\hat{\Lambda}_1 - c I$的对角元的模至多为$\rho$。所以$(\rho + \delta) \lVert S \rVert - \rho \lVert S \rVert \le \lVert E \hat{X} \rVert$。由于$X_2$张成$X_1$的正交补空间，由@eq:ept-sin-theta得$\lVert S \rVert = \lVert \sin \Theta(X_1, \hat{X}) \rVert$。
:::

由韦伊定理，间隙$\delta$至少为$A$的间隙减去$\lVert E \rVert$。@eq:ept-davis-kahan的中间项是残差$A \hat{X} - \hat{X} \hat{\Lambda}_1 = - E \hat{X}$的范数，因此该定理用可计算的残差来界定所计算子空间的夹角（@exr:ept-davis-kahan-residual）。

## 接近的特征值

在@fig:ept-davis-kahan的（a）图中，测得的正弦值介于$0.13$与$0.63$倍的上界之间。在（b）图中，接近1的特征值的特征向量具有间隙$0.001$，其正弦值在某些$\lVert E \rVert \le 10^{-2}$处超过$0.3$。两个接近1的特征向量所构成的平面具有间隙$\delta \approx 2$，其正弦值始终低于$\lVert E \rVert / \delta$。

::: figure fig:ept-davis-kahan {fig=c3-ept-davis-kahan width=0.9}
对称$E$的范数为$\eta$，不变$A$和$A + E$的子空间之间夹角的正弦值。(a) $A = \operatorname{diag}(0, 1, 1.5, 2, 2.5, 3)$及其特征值0对应的特征向量，与40个尺寸$\eta$的上界$\eta / \delta$对照。所有点都位于虚线对角线下方。(b) $A = \operatorname{diag}(1, 1.001, 3, 4, 5, 6)$。当$\eta$超过$10^{-3}$时，特征值靠近1（斜体标记）的单个特征向量会大幅转动。两个靠近1的特征向量（黑色）所张成的平面满足上界$\delta \approx 2$。
:::

所以，当一组特征值与其他特征值相距较远时，这组特征值对应的特征向量可能是病态的，而它们的不变子空间是良态的。

::: check chk:ept-subspaces
1. 求$\mathbb{R}^3$中$\operatorname{span}(e_1, e_2)$与$\operatorname{span}(e_1, e_3)$之间的标准角。
2. 设$A = \operatorname{diag}(1, 2, 10)$，$\lVert E \rVert = 0.1$。求$A$的前两个特征向量所张成的平面与$A + E$的前两个特征向量所张成的平面之间夹角的上界。
3. 当$\lVert E \rVert = 10^{-2}$时，为什么@thm:ept-davis-kahan没有说明$\operatorname{diag}(1, 1.001, 3)$的特征值1对应的单个特征向量的情况？
:::
