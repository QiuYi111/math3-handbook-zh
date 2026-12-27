---
title: 西蒙斯恒等式
---

稳定性不等式对每一个检验函数都成立。最佳选择是利用$M$本身的曲率，为此我们需要$\lvert A \rvert$的一个方程。西蒙斯于1968年[@simons1968]找到了这个方程。在本节中，$M$是$\mathbb{R}^n$的*极小*超曲面，具有单位法向量场$\nu$。

## 空间坐标的导数

在$\mathbb{R}^n$的坐标下进行计算时，无需使用移动框架。对于定义在$M$上的函数$f$，令

$$ \delta_i f = e_i \cdot \nabla f , \qquad i = 1, \dots, n , $$

它是其梯度沿$M$的第$i$个分量。重复指标表示从$1$到$n$求和。则$\nu_i \delta_i f = 0$，且$\Delta f = \delta_i \delta_i f$。设

$$ A_{ij} = \delta_i \nu_j . $$

若$P$是到切空间的正交投影，则$A_{ij} = D_{Pe_i} \nu \cdot e_j = A(Pe_i, Pe_j)$。所以矩阵$(A_{ij})$是对称的，它是切方向上的第二基本形式，并且把法向量映为零：$A_{ij} \nu_j = 0$。另外$A_{ii} = H = 0$，$A_{ij} A_{ij} = \lvert A \rvert^2$。

::: lemma lem:scon-commutator (二阶导数的交换) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
对于 $f \in C^2(M)$ 和所有 $i$，$j$。

$$ \delta_i \delta_j f - \delta_j \delta_i f = (\nu_i A_{jl} - \nu_j A_{il}) \, \delta_l f . $$ {#eq:scon-commutator}

此外 $\Delta \nu_j = - \lvert A \rvert^2 \nu_j$，且

$$ \delta_l A_{ij} - \delta_i A_{lj} = \nu_l (A^2)_{ij} - \nu_i (A^2)_{lj} . $$ {#eq:scon-codazzi}
:::

::: proof
把$f$和$\nu$延拓到$M$上一小块的邻域，使它们在法线上为常数。则在$M$上$\delta_j f = \partial_j f$，且在整个邻域内$\nu_l \partial_l f = 0$。对最后一个方程求导，得到在$M$上$\nu_l \partial_j \partial_l f = - \partial_j \nu_l \, \partial_l f = - A_{jl} \delta_l f$。函数$\partial_j f$不必在法线上为常数，所以

$$ \delta_i \delta_j f = \partial_i \partial_j f - \nu_i \nu_l \partial_l \partial_j f = \partial_i \partial_j f + \nu_i A_{jl} \delta_l f . $$

第一项在$i$和$j$中对称，因此得到@eq:scon-commutator。

由$f = \nu_i$和$\delta_i \nu_j = \delta_j \nu_i$可得

$$ \Delta \nu_j = \delta_i \delta_i \nu_j = \delta_i \delta_j \nu_i = \delta_j \delta_i \nu_i + \nu_i A_{jl} A_{li} - \nu_j A_{il} A_{li} . $$

这里 $\delta_i \nu_i = H = 0$ 和 $\nu_i A_{li} = 0$，所以右边是 $- \lvert A \rvert^2 \nu_j$。对于最后的结论，取 $f = \nu_j$ 代入 @eq:scon-commutator，其中指标为 $l$ 和 $i$。
:::

在一点处选择坐标轴，使$\nu = e_n$。对切向指标$a, b, c < n$，式@eq:scon-codazzi的右边为$0$。因此，若置换$a$、$b$和$c$，$\delta_c A_{ab}$不变。这就是柯达齐方程。我们定义

$$ \lvert \nabla A \rvert^2 = \sum_{a, b, c < n} (\delta_c A_{ab})^2 \qquad \text{in such axes.} $$

它是$A$沿$M$的导数的长度平方。

方程$\Delta \nu_j = - \lvert A \rvert^2 \nu_j$具有其自身的含义。对于固定的向量$e$，函数$w = \nu \cdot e$是平移在方向$e$上的法向速度，且

$$ \Delta w + \lvert A \rvert^2 w = 0 . $$ {#eq:scon-translation}

第12.7节使用了这个方程。

## 恒等式

::: theorem thm:scon-simons-identity (西蒙斯) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
在$\mathbb{R}^n$中的极小超曲面上

$$ \frac12 \Delta \lvert A \rvert^2 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4 . $$ {#eq:scon-simons}
:::

证明中计算$A_{ij} \Delta A_{ij}$，并用@lem:scon-commutator交换导数。我们记$\operatorname{tr} A^4 = (A^2)_{ij} (A^2)_{ij}$。

::: proof
*步骤1.* 我们证明 $A_{ij} \, \Delta A_{ij} = - \lvert A \rvert^4 - 2 \operatorname{tr} A^4$。由 @eq:scon-codazzi

$$ A_{ij} \Delta A_{ij} = A_{ij} \, \delta_l \delta_l A_{ij} = A_{ij} \, \delta_l \bigl( \delta_i A_{lj} + \nu_l (A^2)_{ij} - \nu_i (A^2)_{lj} \bigr) . $$ {#eq:scon-three-terms}

第二项是$0$，因为$\delta_l \nu_l = H = 0$和$\nu_l \delta_l = 0$。在第三项中$A_{ij} \nu_i = 0$，因此只剩$\nu_i$的导数。由此得到$-A_{ij} A_{li} (A^2)_{lj} = - \operatorname{tr} A^4$。对第一项，取$f = A_{lj}$的@eq:scon-commutator得

$$ A_{ij} \, \delta_l \delta_i A_{lj} = A_{ij} \, \delta_i \delta_l A_{lj} + A_{ij} (\nu_l A_{im} - \nu_i A_{lm}) \, \delta_m A_{lj} . $$

这里$\delta_l A_{lj} = \delta_l \delta_l \nu_j = - \lvert A \rvert^2 \nu_j$，因此第一部分是$- A_{ij} \lvert A \rvert^2 A_{ij} = - \lvert A \rvert^4$，因为$A_{ij} \nu_j = 0$。在第二部分中，含$\nu_i$的项是$0$。$\nu_l A_{lj} = 0$的导数给出$\nu_l \, \delta_m A_{lj} = - A_{ml} A_{lj}$。因此第二部分是$- A_{ij} A_{im} A_{ml} A_{lj} = - \operatorname{tr} A^4$。

*第2步.* 我们证明$(\delta_l A_{ij}) (\delta_l A_{ij}) = \lvert \nabla A \rvert^2 + 2 \operatorname{tr} A^4$。在一点处取坐标轴，使$\nu = e_n$。则$\delta_n = 0$。由$A_{ij} \nu_j = 0$的导数得到$\delta_c A_{an} = - A_{cj} A_{aj} = - (A^2)_{ac}$（对$a, c < n$）。由$A_{ij} \nu_i \nu_j = 0$的导数得到$\delta_c A_{nn} = 0$。因此，含一个$n$的项贡献$2 \sum_{a, c} (A^2)_{ac}^2 = 2 \operatorname{tr} A^4$。

*步骤3.* 现在 $\frac12 \Delta \lvert A \rvert^2 = (\delta_l A_{ij}) (\delta_l A_{ij}) + A_{ij} \Delta A_{ij}$，且含有 $\operatorname{tr} A^4$的两项相互抵消。
:::

这就是**西蒙斯恒等式**。对于$\mathbb{R}^3$中的曲面，可用悬链面（@exr:scon-catenoid-identity）验证。

没有$\lvert A \rvert^4$项时，函数$\lvert A \rvert^2$将是亚调和的。该项会抵消这种性质，而$\lvert \nabla A \rvert$的大小起决定作用。在锥体上我们已知$\nabla A$的一部分。

::: lemma lem:scon-cone-gradient (锥面上的梯度) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
设$M \subset \mathbb{R}^n \setminus \{0\}$是极小超曲面，对所有$\lambda > 0$有$\lambda M = M$，并设$r = \lvert x \rvert$。则在$M$上

$$ \lvert A \rvert^2 \, \lvert \nabla A \rvert^2 \ge \frac14 \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2 + \frac{2}{r^2} \lvert A \rvert^4 . $$ {#eq:scon-cone-gradient}

其中$A \ne 0$写道$\lvert \nabla A \rvert^2 \ge \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 + \frac{2}{r^2} \lvert A \rvert^2$。
:::

::: proof
法向量场在每条射线上为常数。所以$A(\lambda x) = \lambda^{-1} A(x)$，且$A$沿径向的导数为$- \frac1r A$。在点$x \in M$处选择坐标轴，使$\nu = e_n$和$e_1 = x / r$。这是切方向，且对所有$b$有$A_{1b} = 0$，因为$\nu$沿射线不变。

我们按$1$的个数给$a, b, c < n$中的元素$\delta_c A_{ab}$分类。由柯达齐方程，含一个$1$的元素等于径向导数$\delta_1 A_{bc} = - \frac1r A_{bc}$。若$1$占两个，则结果为$0$。一个$1$有三个位置，所以

$$ \lvert \nabla A \rvert^2 = T + \frac{3}{r^2} \lvert A \rvert^2 , \qquad T = \sum_{a, b, c = 2}^{n-1} (\delta_c A_{ab})^2 . $$

现在$\frac12 \delta_c \lvert A \rvert^2 = \sum_{a,b} A_{ab} \, \delta_c A_{ab}$，其中只有$a, b \ge 2$有贡献。对$c = 1$，这是$- \frac1r \lvert A \rvert^2$。对$c \ge 2$，柯西-施瓦茨不等式把对$c$求和的平方和限制在$\lvert A \rvert^2 \, T$以内。所以

$$ \frac14 \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2 \le \frac{1}{r^2} \lvert A \rvert^4 + \lvert A \rvert^2 \, T = \lvert A \rvert^2 \Bigl( \lvert \nabla A \rvert^2 - \frac{2}{r^2} \lvert A \rvert^2 \Bigr) . $$

在$A \ne 0$处我们有$\nabla \lvert A \rvert^2 = 2 \lvert A \rvert \, \nabla \lvert A \rvert$，并将它除以$\lvert A \rvert^2$。
:::

右边的数$2$是$3 - 1$。径向方向在$\nabla A$中出现三次，在$\nabla \lvert A \rvert$中出现一次。增益来自柯达齐方程中的对称性。

::: example ex:scon-identity-cone (在$S^k \times S^k$上的锥体上成立的恒等式)
这里$\lvert A \rvert^2 = \frac{c}{r^2}$，其中$c = 2k$，而$M$的维数为$m = 2k + 1$。锥体的拉普拉斯算子作用于$r$的函数时，作用结果为$f'' + \frac{m-1}{r} f'$。所以$\frac12 \Delta \lvert A \rvert^2 = \frac{c}{2} \, (6 - 2(m-1)) \, r^{-4} = c \, (4 - m) \, r^{-4}$。恒等式给出$\lvert \nabla A \rvert^2 = \bigl( c (4 - m) + c^2 \bigr) r^{-4} = 3 c \, r^{-4}$，因为$4 - m + c = 3$。在引理中这正是$T = 0$的情形，且取等号。
:::

::: check chk:scon-simons-identity
1. 证明@eq:scon-translation在单位球面上成立，即使那里$H \ne 0$。对一般的$H$，证明中给出的是哪一项？
2. 为什么在锥体上有$\delta_1 A_{1b} = 0$？
3. 极小超曲面的$\lvert A \rvert$为常数。把$\lvert \nabla A \rvert^2$代入@eq:scon-simons，得到什么？
:::
