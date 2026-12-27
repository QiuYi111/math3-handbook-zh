---
title: 答案与解法
---

## 自我检测

::: answer chk:cip-first-slot
一个标量使第一个槽共轭，所以 $\langle iu, v \rangle = \overline{i}(2 + i) = -i(2 + i) = 1 - 2i$。在第二个槽中它保持不变：$\langle u, iv \rangle = i(2 + i) = -1 + 2i$。由共轭对称性得 $\langle v, u \rangle = 2 - i$。
:::

::: answer chk:cip-coordinates
$\langle e_1, v \rangle = \frac{1}{\sqrt2}(\overline{1} \cdot 1 + \overline{i} \cdot 0) = \frac{1}{\sqrt2}$，同样地 $\langle e_2, v \rangle = \frac{1}{\sqrt2}$。
:::

::: answer chk:cip-riesz-c3
由@thm:cip-riesz以标准基表示，得$u = (\overline{2}, \overline{0}, \overline{-i}) = (2, 0, i)$。
:::

::: answer chk:cip-adjoint-scalar
由@eq:cip-adjoint-rules，得$(3iI)^* = \overline{3i}\,I^* = -3iI$。一般地，$(cI)^* = \overline{c}\,I$，因此$(cI)^* = cI$当且仅当$c$为实数。
:::

::: answer chk:cip-unitary
是的，列向量是 $(1, i)/\sqrt2$ 和 $(i, 1)/\sqrt2$。每个向量的长度都是 1，它们的内积是 $\frac12(i - i) = 0$。其特征值是 $(1 \pm i)/\sqrt2 = e^{\pm i\pi/4}$，位于单位圆上。
:::

::: answer chk:cip-self-adjoint
只有第二个。在第一个中，对角线上的元素为$i$和$i$，它们不是共轭复数。在第三个中，对角线上的元素$i$不是实数。
:::

::: answer chk:cip-dft-constant
常数向量是 $\sqrt N\,f_0$，因此在其傅里叶基下的坐标为 $X = (\sqrt N, 0, \dots, 0)$。一个常数信号仅包含频率为 0 的波。作为验证，$\lVert X \rVert^2 = N = \lVert x \rVert^2$。
:::

## 练习题

::: solution exr:cip-inner-c2
1. $\langle z, w \rangle = (2 + i)(1 + i) + (-3i) \cdot 1 = (1 + 3i) - 3i = 1$，以及 $\langle w, z \rangle = \overline{1} = 1$。接着 $\lVert z \rVert^2 = 5 + 9 = 14$ 和 $\lVert w \rVert^2 = 2 + 1 = 3$。Cauchy-Schwarz 表明 $1 \le \sqrt{14}\sqrt3 = \sqrt{42} \approx 6.48$。
2. $\langle iz, w \rangle = \overline{i}\langle z, w \rangle = -i$ 和 $\langle z, iw \rangle = i\langle z, w \rangle = i$不同，尽管 $iz$ 和 $iw$来自同一个标量。
:::

::: solution exr:cip-conjugate-transpose
$$ A^* = \begin{pmatrix} 1 & 3 \\ -2i & 1 + i \\ 0 & -i \end{pmatrix}, \qquad AA^* = \begin{pmatrix} 5 & 1 + 2i \\ 1 - 2i & 12 \end{pmatrix} . $$
对角线上的元素是实数，对角线两侧的元素是共轭，因此$AA^*$是埃尔米特矩阵。
:::

::: solution exr:cip-unitary-check
1. 正交矩阵。每列的平方长度为 $\frac14(2 + 2) = 1$，各列之间的内积为 $\frac14\left((1 - i)^2 + (1 + i)^2\right) = 0$。
2. 单位向量。$(0, i)$和$(i, 0)$是单位向量，其内积为0。
3. 单位向量。列向量$(1, i)/\sqrt2$和$(1, -i)/\sqrt2$的内积为$\frac12(1 - 1) = 0$。
4. 非单位阵。第二列$(1, 1)$的长度为$\sqrt2$。

第2部分的矩阵的特征多项式为$\lambda^2 - i^2 = \lambda^2 + 1$，因此其特征值为$i$和$-i$，模均为1。
:::

::: solution exr:cip-orthonormal-coords
每个向量的长度都是1，且$\langle e_1, e_2 \rangle = \frac12(i - i) = 0$。坐标是
$$ \langle e_1, v \rangle = \tfrac{1}{\sqrt2}\left(3 - i(1 + i)\right) = \tfrac{4 - i}{\sqrt2}, \qquad \langle e_2, v \rangle = \tfrac{1}{\sqrt2}\left(-3i + 1 + i\right) = \tfrac{1 - 2i}{\sqrt2} . $$
帕塞瓦尔：$\frac{17}{2} + \frac52 = 11 = 9 + 2 = \lVert v \rVert^2$。
:::

::: solution exr:cip-adjoint-poly
1. $\lVert e_1 \rVert^2 = 1$，$\lVert e_2 \rVert^2 = 3\int_0^1 (2x - 1)^2\,dx = 3 \cdot \frac13 = 1$，和$\langle e_1, e_2 \rangle = \sqrt3\int_0^1 (2x - 1)\,dx = 0$。
2. $De_1 = 0$和$De_2 = 2\sqrt3 = 2\sqrt3\,e_1$。所以$D$的矩阵是$\begin{pmatrix} 0 & 2\sqrt3 \\ 0 & 0 \end{pmatrix}$，而$D^*$的共轭转置是$\begin{pmatrix} 0 & 0 \\ 2\sqrt3 & 0 \end{pmatrix}$。因此$D^*1 = 2\sqrt3\,e_2 = 12x - 6$。
3. 对于$p = a + bx$、$\langle 1, Dp \rangle = \int_0^1 b\,dx = b$和$\langle 12x - 6, p \rangle = \int_0^1 (12x - 6)(a + bx)\,dx = 6a + 4b - 6a - 3b = b$。
4. 分部积分留下项$\overline{p(1)}q(1) - \overline{p(0)}q(0)$，该项对周期函数为0，但此处并非如此。事实上$-D1 = 0$而$D^*1 \neq 0$。
:::

::: solution exr:cip-hermitian-skew
1. 由@eq:cip-adjoint-rules、$(A^*A)^* = A^*(A^*)^* = A^*A$，以及同样的方法得$(AA^*)^* = AA^*$。也得$(A - A^*)^* = A^* - A = -(A - A^*)$。
2. $T^* = \begin{pmatrix} -i & 0 \\ 2 & 1 \end{pmatrix}$，所以 $A = \frac12(T + T^*) = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ 和 $B = \frac{1}{2i}(T - T^*) = \begin{pmatrix} 1 & -i \\ i & 0 \end{pmatrix}$。验证：$A + iB = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$。
3. $A^* = -A$给出$\overline{a_{kk}} = -a_{kk}$，所以$2\operatorname{Re} a_{kk} = a_{kk} + \overline{a_{kk}} = 0$。
:::

::: solution exr:cip-dft-four
对于$N = 4$，傅里叶基是$f_0 = \frac12(1, 1, 1, 1)$、$f_1 = \frac12(1, i, -1, -i)$、$f_2 = \frac12(1, -1, 1, -1)$和$f_3 = \frac12(1, -i, -1, i)$。

1. $X = \frac12(1, 1, 1, 1)$。每个$f_k$的第一个分量都是$\frac12$，所以这个向量对每个波一视同仁。
2. $X_k = \frac12(-i)^k$，所以 $X = \frac12(1, -i, -1, i)$。信号移动一步，会使 $X_k$ 乘以 $\omega^{-k} = (-i)^k$。
3. 向量是$2f_2$，所以$X = (0, 0, 2, 0)$。
4. 向量是$2f_1$，所以$X = (0, 2, 0, 0)$。

在每种情况下都有$\lVert X \rVert = \lVert x \rVert$。软件包中的函数`DFT`和`fourier`给出相同的数值。
:::

::: solution exr:cip-riesz-functional
1. $u = (1, 1 - i, i)$的共轭系数。由柯西-施瓦茨不等式$|\varphi(z)| = |\langle u, z \rangle| \le \lVert u \rVert = \sqrt{1 + 2 + 1} = 2$对单位$z$成立，等号成立于$z = u/2$。
2. 条件是$\langle u, 1 \rangle = 1$和$\langle u, x \rangle = 1$。对于$u = a + bx$，它们分别是$a + \frac{b}{2} = 1$和$\frac{a}{2} + \frac{b}{3} = 1$，因此得到$a = -2$、$b = 6$和$u = 6x - 2$。变化$t = 1 - x$将$p(1)$变为$q(0)$，伴随$q(x) = p(1 - x)$，并将$4 - 6x$变为$4 - 6(1 - t) = 6t - 2$。
:::

::: solution exr:cip-gram-schmidt-c3
$q_1 = (1, 0, i)/\sqrt2$。接着$r_{12} = \langle q_1, a_2 \rangle = i/\sqrt2$，$w_2 = a_2 - r_{12}q_1 = (\frac{i}{2}, 1, \frac12)$，长度为$\sqrt{3/2}$，所以$q_2 = (i, 2, 1)/\sqrt6$。再接着$r_{13} = \langle q_1, a_3 \rangle = -i/\sqrt2$，$r_{23} = \langle q_2, a_3 \rangle = 1/\sqrt6$，所以$w_3 = (0, 0, 1) + \frac{i}{2}(1, 0, i) - \frac16(i, 2, 1) = \frac13(i, -1, 1)$，长度为$1/\sqrt3$，并且$q_3 = (i, -1, 1)/\sqrt3$。所以
$$ Q = \begin{pmatrix} 1/\sqrt2 & i/\sqrt6 & i/\sqrt3 \\ 0 & 2/\sqrt6 & -1/\sqrt3 \\ i/\sqrt2 & 1/\sqrt6 & 1/\sqrt3 \end{pmatrix}, \qquad R = \begin{pmatrix} \sqrt2 & i/\sqrt2 & -i/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 1/\sqrt3 \end{pmatrix} . $$
:::

::: solution exr:cip-parallelogram
1. 由@eq:cip-expand，$\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$。将两个方程相加。
2. $\lVert u + v \rVert_\infty = \lVert u - v \rVert_\infty = 1$，因此左边是 2，而右边是 $2 + 2 = 4$。由第 1 部分可知，不存在赫尔米特内积能给出这样的长度。
:::

::: hint exr:cip-polarization-real
1. 展开 $\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\langle u, v \rangle + \lVert v \rVert^2$ 并相减。
2. 在$\mathbb{C}$上进行相同的减法会留下$4\operatorname{Re}\langle u, v \rangle$，相差@eq:cip-expand。也$\langle iu, v \rangle = -i\langle u, v \rangle$，以及$\operatorname{Re}(-ia) = \operatorname{Im} a$。
3. $\langle u, v \rangle = \operatorname{Re}\langle u, v \rangle + i\operatorname{Re}\langle iu, v \rangle$。对两个实部分别应用命题2的第2部分，并与@prop:cip-polarization的四项比较。
:::

::: hint exr:cip-kernel-range
1. 将第一个方程应用于$T^*$，结合$(T^*)^* = T$：$\ker T = (\operatorname{range} T^*)^{\perp}$。取正交补，并在有限维情况下使用$(U^{\perp})^{\perp} = U$。
2. $\ker T = \{0\}$当且仅当$(\ker T)^{\perp} = V$。
3. 若$T^*Tv = 0$，则$0 = \langle v, T^*Tv \rangle = \langle Tv, Tv \rangle$。然后对$T$和$T^*T$使用秩-零度定理，它们具有相同的定义域。
:::

::: hint exr:cip-gram-psd
1. $G_{kj} = \langle v_k, v_j \rangle = \overline{\langle v_j, v_k \rangle}$.
2. 由两个位置上的规则可得$c^*Gc = \sum_{j,k} \overline{c_j}\,\langle v_j, v_k \rangle\,c_k = \langle \sum_j c_jv_j, \sum_k c_kv_k \rangle$。
3. 如果$Gc = 0$，那么$c^*Gc = 0$，所以$\sum c_jv_j = 0$。如果$\sum c_kv_k = 0$，那么$(Gc)_j = \langle v_j, \sum_k c_kv_k \rangle = 0$。
4. $\det G = \lVert v_1 \rVert^2\lVert v_2 \rVert^2 - |\langle v_1, v_2 \rangle|^2$.
:::

::: hint exr:cip-unitary-hermitian
1. 由于$v - Pv$与$U$正交，故$\langle Pu, v \rangle = \langle Pu, Pv \rangle = \langle u, Pv \rangle$。由$P^2 = P$得$U_P^*U_P = (2P - I)^2 = 4P - 4P + I = I$。映射$U_P$保持$U$中每个向量不变，并将$U^{\perp}$中的每个向量映射为其相反向量：它是关于$U$的反射。
2. $S^2 = S^*S = I$，且$Sv = \lambda v$给出$\lambda^2 = 1$。然后$P^2 = \frac14(S^2 + 2S + I) = P$和$P^* = P$，因此$\langle Pu, v - Pv \rangle = \langle u, Pv - P^2v \rangle = 0$：向量$v - Pv$与$P$的像空间正交。
:::

::: hint exr:cip-convolution
1. 在$\sqrt N\,Z_k = \sum_j \omega^{-jk}\sum_m x_my_{j-m}$中，将$l = j - m$对$N$取模，并使用$\omega^{-jk} = \omega^{-mk}\omega^{-lk}$。这个双重求和分解为$\sqrt N X_k$乘以$\sqrt N Y_k$。
2. $(Cf_k)_j = \frac{1}{\sqrt N}\sum_l c_l\,\omega^{(j - l)k} = \left(\sum_l c_l\omega^{-lk}\right) f_k(j)$。所以$f_k$是特征向量，特征值为$\sum_l c_l\omega^{-lk}$，等于$c$在$k$处的变换值的$\sqrt N$倍。换言之，$U^*CU$是对角矩阵。
3. 比较两边，误差在$10^{-12}$以内。
:::

::: hint exr:cip-numerical-range
设$M$是由$u$和$v$张成的空间，设$S$是$PT$限制在$M$上的算子，设$P$是到$M$上的正交投影。则$W(S)$属于$W(T)$，并包含$\alpha$和$\beta$，所以只需处理二维情形。取$M$的一组标准正交基，使第一个向量是$S$的特征向量。则$S$的矩阵为$\begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$。由于$W(aS + bI) = aW(S) + b$，可以把$\lambda_1$移到0，把$\lambda_2$移到1；当$\lambda_1 = \lambda_2$时，也可移到0。对$x = (\cos t, e^{is}\sin t)$计算$\langle x, Sx \rangle$，并说明这些值填满一个椭圆，其焦点为$\lambda_1$和$\lambda_2$，短轴为$|c|$，如@fig:cip-cartesian所示。填满的椭圆是凸的。这是Toeplitz [@toeplitz1918]和Hausdorff [@hausdorff1919]的做法。
:::

::: hint exr:cip-fft
1. 将$X_k = \frac{1}{\sqrt N}\sum_j \omega^{-jk}x_j$拆分为含有$j = 2m$和$j = 2m + 1$的项。使用$\omega^2 = e^{2\pi i/(N/2)}$和$\omega^{-(k + N/2)} = -\omega^{-k}$，结合$\sqrt{N} = \sqrt2\sqrt{N/2}$。
2. 如果$M(N)$表示乘法的次数，那么$M(N) = 2M(N/2) + N/2$，因此$M(2^p) = \frac{p}{2}2^p$。
3. `fourier`这个包在不包含因子$1/\sqrt2$的情况下进行拆分，最后乘以$1/\sqrt N$一次：

```go file=examples/A2/fourier/fourier.go region=fft
n := len(x)
if n == 1 {
    return []complex128{x[0]}
}
if n%2 != 0 {
    panic("fourier: FFT needs a power of 2")
}
even, odd := make([]complex128, n/2), make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = x[2*j], x[2*j+1]
}
e, o := fft(even), fft(odd)
y := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * o[k]
    y[k], y[k+n/2] = e[k]+t, e[k]-t
}
return y
```

$N^2$与$\frac12N\log_2 N$相比，预计在$N = 1024$时约快200倍。
:::
