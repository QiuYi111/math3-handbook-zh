---
title: 标量扩张
---

实矩阵$A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$的特征多项式是$t^2 - 1.5t + 0.86$，没有实特征值。A1 通过让$A$作用在$\mathbb{C}^2$上，求出了它的复特征值$0.75 \pm 0.5454\,i$。对于实向量空间$V$上的算子$T$，这没有意义，因为$V$没有复向量。张量积给出了一个含复向量的空间，它由$V$构造而成，无需选择基。

## 复化

域$\mathbb{C}$是维数为2的实向量空间，其基为$1, i$。因此，对于实向量空间$V$，其在$\mathbb{R}$上的张量积$\mathbb{C} \otimes_{\mathbb{R}} V$是有定义的。它是一个实向量空间，我们将其变为复向量空间。对于$z \in \mathbb{C}$，令$m_z : \mathbb{C} \to \mathbb{C}$为实线性映射$w \mapsto zw$，并定义$z$与张量$t$的乘积为
$$ z \cdot t = (m_z \otimes \mathrm{id}_V)(t), \qquad \text{so that} \quad z \cdot (w \otimes v) = (zw) \otimes v. $$
@prop:tp-map-product的规则给出$z \cdot (z' \cdot t) = (zz') \cdot t$，$m_{z + z'} = m_z + m_{z'}$给出分配律。对于实$z$，这就是原来用实数作标量乘法。

::: definition def:tp-complexification (复化)
**复化**：实向量空间$V$的复化是一个复向量空间$V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$，其与复数的标量乘法如上所述。实线性映射$T : V \to W$的复化是$T_{\mathbb{C}} = \mathrm{id}_{\mathbb{C}} \otimes T : V_{\mathbb{C}} \to W_{\mathbb{C}}$。
:::

::: lean def:tp-complexification
:::

映射$T_{\mathbb{C}}$是复线性的：$T_{\mathbb{C}}$与$m_z \otimes \mathrm{id}$可交换，因为这两个复合映射都是@prop:tp-map-product所诱导的$m_z \otimes T$。

::: proposition prop:tp-complex-basis ($V_{\mathbb{C}}$的向量与基) {lean="none: this library has the complexification, but not its basis from a real basis or the matrix of the complexified map"}
设$V$为实向量空间。

1. $V_{\mathbb{C}}$中的每个元素都能唯一地写成$1 \otimes x + i \otimes y$的形式，其中$x, y \in V$。我们把它记作$x + iy$。
2. 如果$e_1, \dots, e_n$是$V$关于$\mathbb{R}$的基，则$1 \otimes e_1, \dots, 1 \otimes e_n$是$V_{\mathbb{C}}$关于$\mathbb{C}$的基。因此$\dim_{\mathbb{C}} V_{\mathbb{C}} = \dim_{\mathbb{R}} V$。
3. 对实线性映射$T$，有$T_{\mathbb{C}}(x + iy) = Tx + i\,Ty$，并且$T_{\mathbb{C}}$在第2部分所给的基下的矩阵就是$T$的实矩阵。
:::

::: proof
由@thm:tp-basis，取$\mathbb{C}$的实基$1, i$，则$2n$个张量$1 \otimes e_k$和$i \otimes e_k$构成$V_{\mathbb{C}}$的一个实基。合并同类项就得到第1部分。由于$i \otimes e_k = i \cdot (1 \otimes e_k)$，这些$1 \otimes e_k$在$\mathbb{C}$上张成整个空间，而第1部分表明它们线性无关，这就是第2部分。第3部分由$T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j$推出。@exr:tp-complexify-basis要求写出细节。
:::

所以$(\mathbb{R}^n)_{\mathbb{C}} = \mathbb{C}^n$，实矩阵按同样的公式作用于$\mathbb{C}^n$，实矩阵$A$的复特征值就是算子$T_{\mathbb{C}}$的特征值。现在无需指定基，对任意实空间上的算子$T$也有定义。把$V_{\mathbb{C}}$看作实空间时，它的维数是$2n$；这就是@def:fld-restriction-of-scalars的标量限制。

空间$V_{\mathbb{C}}$具有共轭运算$\overline{x + iy} = x - iy$：它是映射$\kappa \otimes \mathrm{id}_V$，其中$\kappa(z) = \bar z$在$\mathbb{C}$上是实线性的。因此这个映射是实线性的，并且在$\mathbb{C}$上是共轭线性的：$\overline{z \cdot t} = \bar z \cdot \bar t$。它与$T_{\mathbb{C}}$可交换。所以，如果$T_{\mathbb{C}} u = \lambda u$，那么$T_{\mathbb{C}} \bar u = \bar\lambda \bar u$：实算子的复特征值成共轭对出现，正如A1对矩阵的情形所说明的（@prop:eig-conjugate）。

## 实不变平面

$T_{\mathbb{C}}$的一个复特征向量给出一个实平面，$T$把这个平面映入自身。

::: proposition prop:tp-real-plane (复特征值的平面) {lean="none: the proof needs the real and imaginary parts of a vector of the complexification, which this library has not stated yet"}
设$T$是实向量空间$V$上的算子，设$\lambda = a + ib$是$T_{\mathbb{C}}$的特征值，其中$b \ne 0$，对应特征向量为$u = x + iy$。那么$x$与$y$线性无关，并且
$$ Tx = ax - by, \qquad Ty = bx + ay. $$ {#eq:tp-real-plane}
所以由$x$和$y$张成的平面$P$在$T$作用下不变，并且$T$在$P$上以$x, y$为基的矩阵是$\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$。
:::

::: proof
由@prop:tp-complex-basis的第3部分，有$T_{\mathbb{C}} u = Tx + i\,Ty$和$\lambda u = (ax - by) + i(bx + ay)$。由第1部分的唯一性，实部与虚部分别相等，这就是@eq:tp-real-plane。如果$x$与$y$线性相关，那么对某个实向量$w \ne 0$有$u = (s + ir) \cdot (1 \otimes w)$，所以$1 \otimes Tw = \lambda \cdot (1 \otimes w)$；取虚部得$bw = 0$，这与题设矛盾。
:::

这就是@prop:inv-real-invariant中不变平面的来源。将$\lambda = r(\cos\theta + i \sin\theta)$写成$r = |\lambda|$的形式。矩阵$\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$等于$r$乘以转角为$-\theta$的旋转矩阵。所以在平面$P$上，以基$x, y$为坐标，算子$T$把每个向量旋转角度$-\theta$，并把长度乘以$r$。

对于本节开头的矩阵$A$，$\lambda = 0.75 + 0.5454\,i$有特征值$r = \sqrt{0.86} \approx 0.927$，所以每个轨道$p, Ap, A^2 p, \dots$都螺旋趋近0，并且每一步旋转$\theta \approx 36^\circ$。@fig:tp-spiral画出了一个轨道以及两个向量$x$和$y$。

::: figure fig:tp-spiral {fig=a2-tp-spiral width=0.8}
$p = (1.6, 0.4)$在$A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$作用下的轨道：圆点是$A^k p$，其中$k = 0, \dots, 14$。黑色箭头是$A$对应于$\lambda = 0.75 + 0.5454\,i$的特征向量的实部$x$和虚部$y$。在基$x, y$下，矩阵$A$等于$0.927$乘以转角约为$-36^\circ$的旋转，所以轨道每一步都按同一因子旋转并收缩。
:::

## 其他域

这个构造并不只对$\mathbb{R}$和$\mathbb{C}$成立。若域$K$包含$F$，例如$\mathbb{Q} \subset \mathbb{R}$或$\mathbb{F}_2 \subset \mathbb{F}_4$，那么空间$K \otimes_F V$是$K$上的向量空间，且$\dim_K (K \otimes_F V) = \dim_F V$。证明与@prop:tp-complex-basis的证明相同，只是基改成$K$在$F$上的基。这就是从$F$到$K$的标量扩张。

::: pitfall pit:tp-base-field (张量符号下的域很重要)
空间$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$不是$\mathbb{C}$。由@thm:tp-basis可知，它有实基$1 \otimes 1$、$1 \otimes i$、$i \otimes 1$、$i \otimes i$，所以其实维数为4。而作为复空间（由左因子定义），其维数为2。在$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$中，不能把$i$移过张量符号：$i \otimes 1 \ne 1 \otimes i$。@exr:tp-c-tensor-c说明了$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$到底是什么。
:::

::: check chk:tp-extension
1. 把$(2 + i) \cdot \bigl((1 - i) \otimes e_1\bigr)$写成$x + iy$的形式，其中$x, y \in \mathbb{R}^2$。
2. 实矩阵$\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$有特征向量$u = (i\sqrt2, 1)$，对应特征值$\lambda = i\sqrt2$。求$x$和$y$，并验证@eq:tp-real-plane。
3. $\dim_{\mathbb{R}} \bigl(\mathbb{C}^2 \otimes_{\mathbb{R}} \mathbb{R}^3\bigr)$是什么？
:::
