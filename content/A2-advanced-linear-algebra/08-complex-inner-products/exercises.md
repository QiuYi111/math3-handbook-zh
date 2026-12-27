---
title: 练习
---

::: exercise exr:cip-inner-c2 {level=1}
令 $\mathbb{C}^2$ 中的 $z = (2 - i, 3i)$ 和 $w = (1 + i, 1)$。

1. 计算 $\langle z, w \rangle$、$\langle w, z \rangle$、$\lVert z \rVert$ 和 $\lVert w \rVert$，并验证柯西-施瓦茨不等式。
2. 计算 $\langle iz, w \rangle$ 和 $\langle z, iw \rangle$，并与第一部分进行比较。
:::

::: exercise exr:cip-conjugate-transpose {level=1}
设 $A = \begin{pmatrix} 1 & 2i & 0 \\ 3 & 1 - i & i \end{pmatrix}$。求 $A^*$，计算 $AA^*$，并验证 $AA^*$是厄米矩阵。
:::

::: exercise exr:cip-unitary-check {level=1}
哪些矩阵是酉矩阵？使用@thm:cip-unitary-equivalent中的测试6。

1. $\frac12\begin{pmatrix} 1 + i & 1 - i \\ 1 - i & 1 + i \end{pmatrix}$
2. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
3. $\frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$
4. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$

对于第2部分的矩阵，求其特征值，并验证它们位于单位圆上。
:::

::: exercise exr:cip-orthonormal-coords {level=1}
说明 $e_1 = (1, i)/\sqrt2$ 和 $e_2 = (i, 1)/\sqrt2$ 构成 $\mathbb{C}^2$ 的一组标准正交基。用两个内积求 $v = (3, 1 + i)$ 的坐标，验证帕塞瓦尔等式 @eq:cip-parseval，再由坐标重建 $v$。
:::

::: exercise exr:cip-adjoint-poly {level=2}
设$V$为具有复系数的多项式$a + bx$的空间，满足$\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$，且设$Dp = p'$。

1. 验证$e_1 = 1$和$e_2 = \sqrt3\,(2x - 1)$是否构成$V$的正交归一基。
2. 求 $D$ 在该基下的矩阵，再求 $D^*$ 的矩阵，以及多项式 $D^*1$。
3. 验算答案：对$V$中的每一个$p$代入$\langle D^*1, p \rangle = \langle 1, Dp \rangle$。
4. @ex:cip-derivative在三角多项式上找到$D^* = -D$。解释为何此处此方法失效。
:::

::: exercise exr:cip-hermitian-skew {level=2}
1. 证明对于任意复矩阵$A$，$A^*A$和$AA^*$均为厄米矩阵，而$A - A^*$为反厄米矩阵。
2. 求向量 $T = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$ 的直角分解 $T = A + iB$。
3. 证明：反厄米矩阵的对角元都位于虚轴上。
:::

::: exercise exr:cip-dft-four {level=2 compute=true}
求每个向量的4阶离散傅里叶变换，并用傅里叶基$f_0, f_1, f_2, f_3$解释每个答案。

1. $(1, 0, 0, 0)$
2. $(0, 1, 0, 0)$
3. $(1, -1, 1, -1)$
4. $(1, i, -1, -i)$
:::

::: exercise exr:cip-riesz-functional {level=2}
1. 求 $\mathbb{C}^3$ 上的线性泛函 $\varphi(z) = z_1 + (1 + i)z_2 - iz_3$ 的 Riesz 向量 $u$。求 $|\varphi(z)|$ 在所有单位向量 $z$ 上的最大值，并求取得该最大值的一个单位向量。
2. 在 @exr:cip-adjoint-poly 的空间上，求 $\varphi(p) = p(1)$ 的 Riesz 向量。通过变换 $x \mapsto 1 - x$，把它与 @ex:cip-riesz-poly 联系起来。
:::

::: exercise exr:cip-gram-schmidt-c3 {level=2 compute=true}
用手工在 $a_1 = (1, 0, i)$、$a_2 = (i, 1, 0)$ 和 $a_3 = (0, 0, 1)$ 上运行 @alg:cip-gram-schmidt。把结果写成 $A = QR$，检验 $Q^*Q = I$，再用包 `cqr` 中的函数 `GramSchmidt` 核对你的数值。
:::

::: exercise exr:cip-parallelogram {level=2}
1. 证明复内积空间中的平行四边形法则 $\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$。
2. 在 $\mathbb{C}^2$ 上定义 $\lVert z \rVert_\infty = \max(|z_1|, |z_2|)$。证明平行四边形法则对 $u = (1, 0)$ 和 $v = (0, 1)$ 不成立。解释为什么没有以 $\lVert \cdot \rVert_\infty$ 为长度的 Hermitian 内积。
:::

::: exercise exr:cip-polarization-real {level=3 lean=true}
1. 在实内积空间中，证明$\langle u, v \rangle = \frac14\left(\lVert u + v \rVert^2 - \lVert u - v \rVert^2\right)$。
2. 在复内积空间中，证明右边的表达式等于$\operatorname{Re}\langle u, v \rangle$，且等于$\operatorname{Im}\langle u, v \rangle = \operatorname{Re}\langle iu, v \rangle$。
3. 利用第2部分对@prop:cip-polarization给出第二个证明。
:::

::: lean exr:cip-polarization-real
:::

::: exercise exr:cip-kernel-range {level=3}
设$T : V \to W$是有限维复内积空间之间的线性映射。

1. 由@eq:cip-kernel-range的第一个方程证明$\operatorname{range} T^* = (\ker T)^{\perp}$。
2. 证明$T$是单射当且仅当$T^*$是满射。
3. 证明 $\ker T^*T = \ker T$，并推出 $T^*T$ 和 $T$ 的秩相同。
:::

::: exercise exr:cip-gram-psd {level=3}
设$v_1, \dots, v_m$为复内积空间中的向量，设$G$为$m \times m$矩阵，其元素为$G_{jk} = \langle v_j, v_k \rangle$，即该向量列的Gram矩阵。

1. 证明$G$是厄米矩阵。
2. 证明对 $\mathbb{C}^m$ 中的每个 $c$ 都有 $c^*Gc = \lVert c_1v_1 + \dots + c_mv_m \rVert^2$，从而 $c^*Gc \ge 0$。
3. 证明$G$可逆当且仅当$v_1, \dots, v_m$线性无关。
4. 对于$m = 2$，证明$\det G \ge 0$是柯西-施瓦茨不等式。
:::

::: exercise exr:cip-unitary-hermitian {level=3}
1. 设 $P$ 是到 $V$ 的子空间 $U$ 上的正交投影。证明 $P^* = P$，且 $U_P = 2P - I$ 既是酉算子也是自伴算子。用文字描述 $U_P$。
2. 反过来，设 $S$ 既是酉算子又是自伴算子。证明 $S^2 = I$，$S$ 的特征值只能是 $1$ 或 $-1$，并且 $P = (S + I)/2$ 是正交投影。
:::

::: exercise exr:cip-convolution {level=3 compute=true}
对于$\mathbb{C}^N$中的$x$和$y$，循环卷积是向量$x \ast y$，其元素为$(x \ast y)_j = \sum_{m=0}^{N-1} x_m\,y_{(j - m) \bmod N}$。

1. 设$X$、$Y$和$Z$分别为$x$、$y$和$x \ast y$的离散傅里叶变换。证明$Z_k = \sqrt N\,X_kY_k$。
2. 循环矩阵 $C$ 的元素满足 $C_{jm} = c_{(j - m) \bmod N}$，所以 $Cy = c \ast y$。由此推出：每个傅里叶向量 $f_k$ 都是 $C$ 的特征向量，并求出它的特征值。
3. 用函数 `DFT` 对 16 阶的随机向量在 Go 中检验第 1 部分。
:::

::: exercise exr:cip-numerical-range {level=4 source=toeplitz1918}
证明托普利茨 [@toeplitz1918] 与豪斯多夫 [@hausdorff1919] 的定理：有限维复内积空间上算子 $T$ 的数值域 $W(T)$ 是凸的。取 $W(T)$ 中的两点 $\alpha = \langle u, Tu \rangle$ 和 $\beta = \langle v, Tv \rangle$，它们分别由单位向量 $u$ 和 $v$ 给出，证明从 $\alpha$ 到 $\beta$ 的线段落在 $W(T)$ 内。
:::

::: exercise exr:cip-fft {level=4 compute=true source=cooley1965}
设$N$为偶数，设$E$和$O$分别为向量$(x_0, x_2, \dots, x_{N-2})$和$(x_1, x_3, \dots, x_{N-1})$的阶数为$N/2$的单位离散傅里叶变换。

1. 证明：当 $0 \le k < N/2$ 时，取 $\omega = e^{2\pi i/N}$，有
$$ X_k = \frac{E_k + \omega^{-k}O_k}{\sqrt2}, \qquad X_{k + N/2} = \frac{E_k - \omega^{-k}O_k}{\sqrt2} . $$
2. 再次使用第1部分，计算阶数为$N = 2^p$的变换，大约需要$N\log_2 N$次复数乘法。
3. 用 Go 写出该方法，用 `DFT` 对 $N$ 不超过 1024 的情形进行测试，并比较运行时间。
:::

## 讨论

- 用向量$(1, i)$向朋友解释，为什么向量 A1 的点积无法测量复长度。
- 讨论为什么伴随需要内积，而第 3 章的对偶映射不需要。
- 一个小项目：使用包`fourier`对一段短声音信号进行离散傅里叶变换，保留最大的十分之一的系数，然后进行逆变换。使用@eq:cip-parseval来解释你丢失了什么。
