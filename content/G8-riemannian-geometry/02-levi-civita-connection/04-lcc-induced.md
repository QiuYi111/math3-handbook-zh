---
title: 由旧联系推导出新联系
---

$E$上的联络和$F$上的联络，可得到由$E$和$F$经线性代数构造出的所有丛上的联络。乘积法则决定它们全部。

::: proposition prop:lcc-induced (诱导联络)
设$E$和$F$是$M$上的向量丛，并带有联络，这些联络都记作$\nabla$。给定如下规则，则下列向量丛上存在唯一的联络。这些规则对$E$的截面$s$和$F$的截面$u$成立。

1. 关于$E \oplus F$：$\nabla_X(s, u) = (\nabla_X s, \nabla_X u)$。
2. 在对偶丛$E^*$上：$(\nabla_X \lambda)(s) = X(\lambda(s)) - \lambda(\nabla_X s)$。
3. 关于$E \otimes F$：$\nabla_X(s \otimes u) = \nabla_X s \otimes u + s \otimes \nabla_X u$。
4. 关于$\operatorname{Hom}(E, F)$：$(\nabla_X B)(s) = \nabla_X(Bs) - B(\nabla_X s)$。
5. 设$f^*E \to N$是光滑映射$f \colon N \to M$的拉回丛：对$v \in TN$，有$\nabla_v(s \circ f) = \nabla_{df(v)} s$。
:::

::: proof
规则1无需证明。在规则4中，将$s$换成$hs$，其中$h$是函数。项$(Xh) Bs$相互抵消，因此右边关于$s$上的函数是线性的。因此它定义了$\operatorname{Hom}(E, F)$的一个截面$\nabla_X B$。$B$的乘法法则可由$F$上的乘法法则推出。规则2是$F = M \times \mathbb{R}$的情形；对复向量丛则是$M \times \mathbb{C}$的情形，此时取平凡联络。

对于规则3，取标架$(s_j)$和$(u_b)$，在$s_j \otimes u_b$上按该规则定义$\nabla_X$，在组合上则按乘法法则定义。于是该规则对所有乘积$s \otimes u$成立，因为当$s$或$u$乘以一个函数时，两边变化的方式相同。所以该定义与标架的选取无关。

对于规则5，$E$在$U$上的一组标架$(s_j)$给出$f^*E$在$f^{-1}(U)$上的一组标架$(s_j \circ f)$。该规则迫使联络矩阵为$f^*\omega$。由@eq:lcc-change-of-frame，两组标架下的矩阵的拉回对应于同一个联络，因为拉回与$d$和乘积都可交换。
:::

在联络矩阵分别为$\omega_E$和$\omega_F$的标架下，$\operatorname{Hom}(E, F)$的一个截面是函数组成的矩阵$B$，规则4表述为
$$ \nabla B = dB + \omega_F B - B \, \omega_E . $$ {#eq:lcc-hom-matrix}
$E^*$上的矩阵是$-\omega_E^{\mathsf{T}}$。设$c \colon I \to M$是曲线，$d/dt$是$I$上的向量场，规则5给出$c^*E$上的一个联络，它就是@thm:lcc-along-curve中的映射$D_t$。

设$h$是$E$上的双线性型，$E^* \otimes E^*$是它的一个截面。由规则2和3可得
$$ (\nabla_X h)(s, u) = X\big( h(s, u) \big) - h(\nabla_X s, u) - h(s, \nabla_X u) . $$ {#eq:lcc-bilinear}

## 保持度量的联络

设$E$带有度量，即纤维上一族光滑内积$\langle \cdot, \cdot \rangle$。对于复向量丛，我们取埃尔米特内积，它对第一个分量线性。

::: definition def:lcc-metric (度量联络)
一个**度量联络**是定义在$E$上的一个联络，具有
$$ X \langle s, u \rangle = \langle \nabla_X s, u \rangle + \langle s, \nabla_X u \rangle $$ {#eq:lcc-metric}
对所有向量场 $X$ 和所有截面 $s$ 与 $u$。
:::

由@eq:lcc-bilinear可知$\nabla \langle \cdot, \cdot \rangle = 0$：度量本身是平行的。

::: proposition prop:lcc-metric (度量的三种说法)
设$\nabla$是丛$E$上的一个联络，且该丛带有度量，则以下命题等价。

1. $\nabla$是一个度量联络。
2. 对于每条从$p$到$q$的曲线$c$，沿曲线传输$P_c \colon E_p \to E_q$保持内积。
3. 在每组标准正交标架下，$\omega^i_j = -\overline{\omega^j_i}$。对于实向量丛，这表示$\omega$是反对称的。
:::

要证明1推出2，对两条沿$c$平行的截面，对$\langle s, u \rangle$求导。要证明3，把一组标准正交标架的截面代入@eq:lcc-metric。细节见@exr:lcc-prove-metric。

每个带度量的丛都存在度量联络。在标准正交标架的定义域上，平凡联络就是一个。像@prop:lcc-affine的证明中那样求和$\sum_\alpha \chi_\alpha \nabla^\alpha$，得到的结果仍满足@eq:lcc-metric，因为该方程对$\nabla$和$\sum_\alpha \chi_\alpha = 1$都是线性的。

::: example ex:lcc-subbundle (子丛)
设$E \subseteq M \times \mathbb{R}^N$为一个子丛，其纤维上具有$\mathbb{R}^N$的内积。由投影定义的联络是度量的：$X \langle s, u \rangle = \langle Xs, u \rangle + \langle s, Xu \rangle$，且$u$位于纤维中，因此仅$Xs$的投影起作用。在$M \times \mathbb{C}^N$中同样成立。
:::

::: example ex:lcc-tautological (平凡线丛)
$\mathbb{C}P^1$中的一点是$\mathbb{C}^2$中过$0$的一条直线。重言丛$L \subseteq \mathbb{C}P^1 \times \mathbb{C}^2$以这条直线为纤维，与实情形相同（@def:vbd-tautological）。取投影联络。在满足$[1 : z]$的直线$z \in \mathbb{C}$上，截面$s = (1, z)$构成标架。它的导数是$ds = (0, dz)$。将$(0, dz)$投影到$s$所在直线上得到$\frac{\langle (0, dz), s \rangle}{\langle s, s \rangle} s$，所以
$$ \omega = \frac{\bar{z} \, dz}{1 + |z|^2} . $$ {#eq:lcc-tautological-form}
:::

::: check chk:lcc-induced
1. 设$\nabla$是$E$上的一个联络。$\operatorname{End} E$的哪个截面总是平行的？
2. 用$TM$上联络的克里斯托费尔符号，计算$\nabla(dx^k)$在$T^*M$上的值。
3. 设$c$是带黎曼度量的定向曲面上的一条闭合曲线，设$\nabla$是切丛上的度量联络。为何$P_c$是一个旋转？
:::
