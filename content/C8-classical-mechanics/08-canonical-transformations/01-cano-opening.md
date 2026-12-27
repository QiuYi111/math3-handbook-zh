---
title: 相空间中的坐标变换
---

设$q = (q^1, \dots, q^n)$和$p = (p_1, \dots, p_n)$是$T^*Q$的自然坐标。典范形式为$\omega = \sum_i dq^i \wedge dp_i$（@thm:dfm-symplectic-canonical）。函数$H$的向量场$X_H$由$i_{X_H}\omega = dH$定义，其积分曲线是哈密顿方程@eq:dfm-hamilton-equations的解。所以方程只通过$\omega$依赖坐标。保持$\omega$的映射必须保持它们的形式。

## 保持形式的映射

::: definition def:cano-canonical-transformation (规范变换)
设$(N, \omega)$和$(\bar{N}, \bar\omega)$是维数同为$2n$的辛流形（@def:dfm-symplectic-form）。光滑映射$\Phi \colon N \to \bar{N}$称为**典范变换**，或典范映射，如果
$$ \Phi^*\bar\omega = \omega . $$ {#eq:cano-canonical}
:::

本章中这个词的含义是这样。有些书也允许$\Phi^*\bar\omega = c\,\omega$加上一个常数$c \ne 0$，有些则允许$\Phi$依赖于$t$。第九章讨论依赖于时间的映射。

典范映射是局部微分同胚。事实上，若$d\Phi_z(v) = 0$，则对所有$w$有$\omega_z(v, w) = \bar\omega(d\Phi_z v, d\Phi_z w) = 0$，从而$v = 0$。但它不必是单射，@ex:cano-polar将说明这一点。典范映射的复合仍是典范的；典范微分同胚的逆也是典范的，因为$(\Psi \circ \Phi)^* = \Phi^*\Psi^*$。

::: definition def:cano-canonical-coordinates (标准坐标)
辛流形中维数为$2n$的开集$U$上的**典范坐标**，是在$U$上的坐标卡$(q^1, \dots, q^n, p_1, \dots, p_n)$，且在$U$上满足$\omega = \sum_i dq^i \wedge dp_i$。
:::

换句话说，该坐标卡是到$\mathbb{R}^{2n}$（带标准形式）的典范映射。$T^*Q$的自然坐标，对$Q$的每个坐标卡来说，都是典范坐标。还有很多别的典范坐标。

::: example ex:cano-shears (踢与漂移)
设$U$是开集$W \subseteq \mathbb{R}^n$上的光滑函数，$T$是$\mathbb{R}^n$上的光滑函数，且$a \in \mathbb{R}$。$W \times \mathbb{R}^n$上的踢$K_a$和$\mathbb{R}^n \times \mathbb{R}^n$上的漂移$L_a$定义为
$$ K_a(q, p) = \bigl( q, \; p - a\nabla U(q) \bigr) , \qquad L_a(q, p) = \bigl( q + a\nabla T(p), \; p \bigr) . $$ {#eq:cano-shears}
两者都是典范的。对踢，
$$ \sum_i dq^i \wedge d\Bigl( p_i - a\frac{\partial U}{\partial q^i} \Bigr) = \omega - a\sum_{i, j} \frac{\partial^2U}{\partial q^i\,\partial q^j}\,dq^i \wedge dq^j = \omega , $$
因为二阶导数对$i$和$j$对称，而楔积是反对称的。漂移类似。踢把每个动量改变一个只依赖位置的量，而它可以任意远离线性。
:::

## 线性映射

对于线性映射，该条件变为对矩阵的条件。写$z = (q, p)$表示一个长度为$2n$的列向量，设
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , \qquad J^{\mathsf T} = J^{-1} = -J . $$ {#eq:cano-j}
则$\omega(u, w) = u^{\mathsf T}Jw$和$X_H = J\nabla H$，如@def:lyap-hamiltonian所示。

::: proposition prop:cano-linear (线性标准映射)
对于一个实矩阵$2n \times 2n$$P$，下列条件等价：

1. 映射$z \mapsto Pz$（定义在$\mathbb{R}^{2n}$上）是典范的；
2. $P^{\mathsf T}JP = J$;
3. $PJP^{\mathsf T} = J$.

在这种情况下$P^{-1} = -JP^{\mathsf T}J$和$\det P = 1$。对于$n = 1$，条件$\det P = 1$也是充分的。
:::

::: lean prop:cano-linear
:::

你在@exr:cano-linear中证明这一点。对$n \ge 2$，行列式不能决定：$\operatorname{diag}(2, \frac12, 1, 1)$按顺序$(q^1, q^2, p_1, p_2)$排列时行列式为$1$，但它把$dq^1 \wedge dp_1$变为$2\,dq^1 \wedge dp_1$。在Lean的Mathlib中，矩阵`Matrix.J`是$-J$。对$-J$和对$J$，条件2和3是相同的。

@fig:cano-linear展示了平面的三个线性标准映射。

::: figure fig:cano-linear {fig=c8-cano-linear width=1.0}
单位正方形（虚线）及其在三个平面线性典范映射下的像。(a) 剪切$(q + \frac35p, p)$，一种漂移。(b) 旋转$35$度。(c) 压缩$(\frac32q, \frac23p)$。每个像的面积都是$1$。
:::

## 向量场的方向

::: proposition prop:cano-fields (典范映射与哈密顿向量场)
设$\Phi \colon N \to \bar{N}$是同维数辛流形之间的光滑映射。则$\Phi$是典范的，当且仅当对$\bar{N}$上每个光滑函数$H$，$N$上的向量场$X_{H \circ \Phi}$与$X_H$是$\Phi$相关的：
$$ d\Phi_z\bigl( X_{H \circ \Phi}(z) \bigr) = X_H(\Phi(z)) , \qquad z \in N . $$ {#eq:cano-fields}
:::

::: proof
对于每一个$z \in N$和$w \in T_zN$，链式法则给出
$$ \omega\bigl( X_{H \circ \Phi}, w \bigr) = d(H \circ \Phi)(w) = dH(d\Phi\,w) = \bar\omega\bigl( X_H, d\Phi\,w \bigr) . $$ {#eq:cano-fields-proof}
设$\Phi$是典范的。左边是$\bar\omega(d\Phi X_{H \circ \Phi}, d\Phi\,w)$。由于$d\Phi_z$是同构，$d\Phi\,w$取遍所有值，且$\bar\omega$非退化。所以@eq:cano-fields成立。

现在设@eq:cano-fields对所有$H$成立。在$\Phi(z)$处的每个余向量都是某个$dH$，所以在$\Phi(z)$处的每个切向量都是某个$X_H(\Phi(z))$。因此$d\Phi_z$是满射；又因维数相同，它是同构。由@eq:cano-fields，向量$X_{H \circ \Phi}(z)$填满$T_zN$。令@eq:cano-fields，则@eq:cano-fields-proof对$v = X_{H \circ \Phi}(z)$可写成$\omega(v, w) = \bar\omega(d\Phi\,v, d\Phi\,w)$。这些都是$v$，所以$\Phi^*\bar\omega = \omega$。
:::

由@prop:vff-related-flows可知，一个标准$\Phi$将$H \circ \Phi$的每个解变为$H$的解。实际操作中：将旧函数$H$用新的标准坐标写出，哈密顿方程在这些坐标中仍然成立。

::: pitfall pit:cano-one-hamiltonian (一个哈密顿量还不够)
设 $H = \frac12(q^2 + p^2)$。映射 $\Phi(z) = 2z$与旋转相容，因此它将 $H$的解映射为 $H$的解。但 $\Phi^*\omega = 4\omega$，且 $\Phi$不是规范的。规范映射必须保持每个 $H$的方程形式。
:::

## 振子的极坐标表示

::: example ex:cano-polar (角度与面积)
在$\mathbb{R} \times (0, \infty)$上，取坐标$(\varphi, I)$和形式$d\varphi \wedge dI$，设
$$ \Phi(\varphi, I) = (q, p) = \bigl( \sqrt{2I}\sin\varphi, \; \sqrt{2I}\cos\varphi \bigr) . $$ {#eq:cano-polar}
然后
$$ dq \wedge dp = \Bigl( \sqrt{2I}\cos\varphi \cdot \frac{\cos\varphi}{\sqrt{2I}} + \frac{\sin\varphi}{\sqrt{2I}} \cdot \sqrt{2I}\sin\varphi \Bigr) d\varphi \wedge dI = d\varphi \wedge dI . $$
所以$\Phi$是标准的，$\varphi$充当位置，$I$充当动量。函数$H = \frac12(q^2 + p^2)$变为$H \circ \Phi = I$，方程为$\varphi' = 1$、$I' = 0$。运动为$q = \sqrt{2I}\sin(t + \varphi_0)$、$p = \sqrt{2I}\cos(t + \varphi_0)$。

此例有四点说明。

- 角度$\varphi$从$p$轴出发，沿运动方向测量，即顺时针方向。以从$q$轴起的逆时针角度$\theta$，可得$dq \wedge dp = dI \wedge d\theta$。然后$I$代替了位置。
- 通常的极坐标不是规范的：$dq \wedge dp = r\,dr \wedge d\theta$。
- 映射$\Phi$不是单射的，因为$\varphi$和$\varphi + 2\pi$对应同一个点。若$\varphi$是$S^1$中的一个角，则$\Phi$是将平面去掉原点的微分同胚。在原点处这些坐标不存在。
- 形式$p\,dq$并不保持不变。计算得$p\,dq - I\,d\varphi = d\bigl( \frac12I\sin 2\varphi \bigr)$，它的导数为$0$，这是必然的。
:::

能量$I$的圆包围的面积为$2\pi I$。第10章为每个可积系统定义这样一对量。

::: check chk:cano-opening
1. 对于哪个$a, b, c, d$，$(q, p) \mapsto (aq + bp, cq + dp)$是标准的？
2. 在$p > 0$上求函数$\bar{q}(q, p)$，使得$(\bar{q}, \bar{p})$与$\bar{p} = \frac12p^2$是标准坐标。用$H = \frac12p^2$表示时，自由粒子的方程是什么？
3. 设$\Phi^*\bar\omega = c\,\omega$，其中$c \ne 0$为常数。$H \circ \Phi$的哪个倍数所对应的向量场与$X_H$是$\Phi$相关的？
:::
