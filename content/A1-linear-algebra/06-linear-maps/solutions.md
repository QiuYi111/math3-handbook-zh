---
title: 答案与解法
---

## 自我检测

::: answer chk:linear-maps
1. $(x, y) \mapsto (y, x)$和$(x, y) \mapsto (2x - y, 0)$是线性的。映射$(x, y) \mapsto (x + 1, y)$不是线性的，因为它将$\mathbf{0}$映射到$(1, 0)$。映射$(x, y) \mapsto (|x|, y)$不是线性的，因为它将$(-1, 0)$映射到$(1, 0)$，而不是映射到$-T(1, 0) = (-1, 0)$。
2. $(2, 0) = (1, 1) + (1, -1)$，所以 $T(2, 0) = (3, 1) + (1, -1) = (4, 0)$。而且 $(0, 1) = \tfrac12(1, 1) - \tfrac12(1, -1)$，所以 $T(0, 1) = \tfrac12(3, 1) - \tfrac12(1, -1) = (1, 1)$。
3. $x(p + q) = xp + xq$ 和 $x(cp) = c(xp)$。乘以 $x$会使次数增加一，因此它将 $\mathcal{P}_2$ 映射到 $\mathcal{P}_3$。
:::

::: answer chk:kernel-and-image
1. $(x - y, y - z) = \mathbf{0}$当且仅当$x = y = z$，所以核是过$(1, 1, 1)$的直线。像中有$T(1, 0, 0) = (1, 0)$和$T(0, 0, -1) = (0, 1)$，所以像是$\mathbb{R}^2$。
2. 它不是单射：$x(x - 1)$映到$(0, 0)$。它是满射：常数$c$映到$(c, c)$，$x$映到$(0, 1)$，而这两个向量张成$\mathbb{R}^2$。
3. 一个解是常数$2$。在0处求值的核是多项式$bx + cx^2$的集合。因此，所有解为$2 + bx + cx^2$，其中$b$和$c$是任意数。
:::

::: answer chk:rank-nullity
1. 像是$\mathbb{R}^3$，所以核的维数是$5 - 3 = 2$。
2. 不。$\dim \mathcal{P}_4 = 5 > 4 = \dim \mathbb{R}^{2 \times 2}$，所以由@cor:dimension-bounds可知，该映射不是单射。
3. 常数$c$映到$c$，所以该映射是满射，秩为1。零度为$4 - 1 = 3$。
:::

::: answer chk:matrix-of-a-map
1. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，且$\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}$，因为$\mathbf{e}_1 \mapsto (0, 1)$、$\mathbf{e}_2 \mapsto (0, 0)$和$\mathbf{e}_3 \mapsto (1, 0)$。
2. $T1 = (1, 0)$、$Tx = (1, 1)$和$Tx^2 = (0, 2)$，所以这个矩阵是$\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 2 \end{bmatrix}$。
3. $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$。它将$(4, -2, 5)$映到$(-2, 10, 0)$，所以$D(4 - 2x + 5x^2) = -2 + 10x$。
:::

::: answer chk:change-of-basis
1. $P = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$和$P^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$。$(3, 4)$的新坐标是$P^{-1}(3, 4) = (-1, 5)$，确实$-(2, 1) + 5(1, 1) = (3, 4)$。
2. $P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$、$AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix}$和$P^{-1}AP = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$。向量$(1, 1)$被拉长了3倍。
3. 不。它们的迹是3和4，而由@prop:similar-trace可知，相似矩阵有相同的迹。
:::

::: answer chk:isomorphisms
1. $\mathbb{R}^6$、$\mathcal{P}_5$和$\mathbb{R}^{2 \times 3}$的维数都是6，因此它们彼此同构。$\mathcal{P}_6$的维数是7，$\mathbb{R}^{3 \times 3}$的维数是9，所以这两个空间都不与其余任何空间同构。
2. 这个映射的矩阵是$\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$，所以它是线性的。如果$x + y = 0$且$x - y = 0$，则$x = y = 0$，所以它是单射；由@cor:injective-iff-surjective可知它是同构。其逆映射是$(u, v) \mapsto \bigl(\tfrac12(u + v),\ \tfrac12(u - v)\bigr)$。
3. 不对。第二列是第一列的两倍，因此两列相关，第3条命题不成立，所以第4条命题也不成立。
:::

::: answer chk:graphics
1. $\begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$。它将$(2, 2, 1)$映到$(1, 5, 1)$，即点$(1, 5)$。
2. 绕$\mathbf{c} = (1, 1)$点旋转$180^\circ$所得的是$\mathbf{v} \mapsto -(\mathbf{v} - \mathbf{c}) + \mathbf{c} = -\mathbf{v} + (2, 2)$，其变换矩阵为$\begin{bmatrix} -1 & 0 & 2 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$。
3. 由@eq:perspective可知，$(3, 0, -6)$出现在$(3/6, 0) = (0.5, 0)$，而$(3, 0, -12)$出现在$(0.25, 0)$：离中心两倍远，离中心一半远。
:::

## 练习题

::: solution exr:which-linear
1. 非线性：$T(2(1, 1)) = (4, 4)$，但$2T(1, 1) = (4, 2)$。
2. 线性：它是矩阵$\begin{bmatrix} 2 & 0 & -1 \\ 0 & 0 & 0 \end{bmatrix}$对应的映射。
3. 线性：它是两个函数值之和。
4. 非线性：$(2 \cdot 1)^2 = 4$，但$2 \cdot 1^2 = 2$。
5. 线性：因为$B(A + C) = BA + BC$，且$B(cA) = c(BA)$。
6. 非线性：$(2I)^{\mathsf T}(2I) = 4I$，但$2(I^{\mathsf T}I) = 2I$。
:::

::: solution exr:standard-matrices
1. $\mathbf{e}_1 \mapsto (\cos\theta, \sin\theta)$和$\mathbf{e}_2 \mapsto (-\sin\theta, \cos\theta)$，所以矩阵是$\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$。
2. 直线上离$\mathbf{e}_1$最近的点是$(\tfrac12, \tfrac12)$，对$\mathbf{e}_2$也一样。矩阵是$\frac12\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$。
3. $\begin{bmatrix} 1 & -1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$.
4. $\mathbf{e}_1 \mapsto \mathbf{e}_2$、$\mathbf{e}_2 \mapsto \mathbf{e}_3$和$\mathbf{e}_3 \mapsto \mathbf{e}_1$，所以矩阵是$\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$。每做三次，每个坐标都回到原位，所以得到$I$。
:::

::: solution exr:matrix-in-bases
1. $T1 = (1, 1)$、$Tx = (0, 1)$和$Tx^2 = (0, 1)$，所以矩阵是$\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$。
2. $T\bigl(x(x - 1)\bigr) = (0, 0)$，所以这个矩阵是 $\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \end{bmatrix}$。
3. 前两列线性无关，所以秩为2；第三列表明$x(x - 1)$在核中。由@thm:rank-nullity-maps可知零度为$3 - 2 = 1$，所以核是$x(x - 1)$的所有倍数组成的集合。
:::

::: solution exr:kernels-images
1. $D^2p = 0$当且仅当$p$的次数至多为1，所以$\ker D^2 = \mathcal{P}_1$，维数为2。像是$\mathcal{P}_2$，维数为3，且$5 = 2 + 3$。
2. 核是迹为0的矩阵组成的集合，维数为8。像是$\mathbb{R}$，且$9 = 8 + 1$。
3. 核就是对称矩阵的集合，其维数为$n(n + 1)/2$：对角线及其上方的元素可以自由选取。每个$B = A - A^{\mathsf T}$都满足$B^{\mathsf T} = -B$，这类矩阵构成的向量空间维数为$n(n - 1)/2$。由定理，像的维数为$n^2 - n(n + 1)/2 = n(n - 1)/2$，所以像就是整个空间。
4. $MX = 0$当且仅当$X$的每一列都属于$N(M)$，即$(2, -1)$的倍数。所以核的维数为 2。$MX$的各列都属于$C(M)$，即$(1, 2)$的倍数，而且每个这样的矩阵都是像中的向量：所以像的维数为 2，且$4 = 2 + 2$。
:::

::: solution exr:shift-polynomial
1. $(p + q)(x + 1) = p(x + 1) + q(x + 1)$，且$(cp)(x + 1) = c\,p(x + 1)$。由于$S1 = 1$、$Sx = 1 + x$和$Sx^2 = 1 + 2x + x^2$，该矩阵为$\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$。
2. 映射$p(x) \mapsto p(x - 1)$的作用与$S$相反。它的矩阵是$\begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{bmatrix}$，这两个矩阵的乘积是$I$。
3. $D1 = 0$、$D(x + 1) = 1$和$D(x + 1)^2 = 2(x + 1)$，因此矩阵为$\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$，与基$1, x, x^2$下的矩阵相同。基变换矩阵$P$的列是$[1]$、$[x + 1]$、$[(x + 1)^2]$，所以$P = [S]$。由@thm:change-of-basis和@thm:composition-matrix可知，新矩阵为$[S]^{-1}[D][S] = [S^{-1}DS]$。函数$p(x + 1)$的导数是$p'(x + 1)$，所以$DS = SD$和$S^{-1}DS = D$。
:::

::: solution exr:x-derivative
1. $T x^k = x \cdot kx^{k-1} = kx^k$，所以该矩阵是对角矩阵，对角线上的元素为$0, 1, 2, 3$。
2. 核是常数多项式的集合。像由$x$、$x^2$、$x^3$张成：它是所有满足$p(0) = 0$的多项式的集合。
3. $T - cI$有对角矩阵，对角线上的元素为$-c, 1 - c, 2 - c, 3 - c$。它是同构当且仅当没有元素为 0，也就是$c$不为 0、1、2 或 3。
:::

::: solution exr:projection-change
1. $T(1, 2) = (1, 2)$和$T(-2, 1) = \mathbf{0}$，所以矩阵是$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$。
2. 取$P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$时，有$A = P\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 0 \\ 2 & 0 \end{bmatrix} \cdot \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$。
3. $A^2 = \frac1{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = A$。已经在这条直线上的点不会移动，所以再做一次投影，什么也不会改变。
:::

::: solution exr:sequence-shifts
1. $LR(a_1, a_2, \dots) = L(0, a_1, a_2, \dots) = (a_1, a_2, \dots)$。但$RL(a_1, a_2, \dots) = (0, a_2, a_3, \dots)$，这与$a_1 \neq 0$时的序列不同。
2. $\ker L$是形如$(c, 0, 0, \dots)$的序列的集合，且$L$是满射。$\ker R = \{\mathbf{0}\}$，而$\operatorname{im} R$是满足$a_1 = 0$的序列的集合。由于$R$是单射，$\ker RL = \ker L$，且$\operatorname{im} RL = \operatorname{im} R$。
3. 在基底下，$S$和$T$变为$[S][T] = I$乘以@thm:composition-matrix的方阵。由@thm:one-sided-inverse可知$[T][S] = I$，因此$TS = I$。
:::

::: solution exr:isomorphism-basis
1. 若$\sum c_i\,T\mathbf{v}_i = \mathbf{0}$，则$T(\sum c_i\mathbf{v}_i) = \mathbf{0}$；又因为$T$是单射，得$\sum c_i\mathbf{v}_i = \mathbf{0}$。线性无关性给出：对每个$i$，都有$c_i = 0$。
2. $W$中的每一个$\mathbf{w}$都是某个$\mathbf{v}$的$T\mathbf{v}$，且$\mathbf{v} = \sum c_i\mathbf{v}_i$。因此$\mathbf{w} = \sum c_i\,T\mathbf{v}_i$。
3. $T(U)$是$T$在$U$上的限制，是一个从$U$到$W$的线性映射，因此由@prop:kernel-image-subspaces可知它是子空间。该限制是单射，所以由@thm:rank-nullity-maps得$\dim T(U) = \dim U - 0$。
:::

::: solution exr:affine-moves
1. 反射将$(x, y)$变为$(x, 2 - y)$，其矩阵为$\begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$。
2. 利用$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$和$\mathbf{c} = (1, 2)$，得到$R\mathbf{c} = (-2, 1)$和$\mathbf{c} - R\mathbf{c} = (3, 1)$。矩阵是$\begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix}$，并保持$(1, 2)$。
3. 绕$\mathbf{c}$旋转$\theta$角的变换，其矩阵由块$R_\theta$和$\mathbf{c} - R_\theta\mathbf{c}$组成；绕$\mathbf{d}$旋转$-\theta$角的变换，其矩阵由块$R_{-\theta}$和$\mathbf{d} - R_{-\theta}\mathbf{d}$组成。由@prop:affine-matrix可知，复合变换的左上角块为$R_{-\theta}R_\theta = I$，因此它是一个平移。
:::

::: hint exr:rank-nullity-second-proof
对于线性无关性，将$T$应用于$\sum a_i\mathbf{u}_i + \sum b_j\mathbf{k}_j = \mathbf{0}$：得到$\sum a_i\mathbf{w}_i = \mathbf{0}$。对于生成性，写出$T\mathbf{v} = \sum a_i\mathbf{w}_i$，并证明$\mathbf{v} - \sum a_i\mathbf{u}_i$位于核中。像空间具有有限维，因为$T$将$V$的一个基映射为一个有限列表，该列表张成$\operatorname{im} T$。
:::

::: hint exr:kernel-equals-image
1. 如果维数相等$k$，就会得到$3 = k + k$。
2. 试一试$T(x_1, x_2, x_3, x_4) = (x_3, x_4, 0, 0)$。
3. 每个$T\mathbf{v}$都在像中，所以也在核中，且$T(T\mathbf{v}) = \mathbf{0}$。反过来，$T(T\mathbf{v}) = \mathbf{0}$说明$T\mathbf{v}$在核中。
:::

::: hint exr:product-rank
1. 每个$ST\mathbf{v}$都是某个$S$的值。$ST$的像是$S$在$\operatorname{im} T$上的限制的像，所以由@thm:rank-nullity-maps可知，它的维数至多为$\dim \operatorname{im} T$。
2. 对@thm:composition-matrix使用标准基。
3. 试一试$A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$和$B = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$。
:::

::: hint exr:st-and-ts
1. 若$T\mathbf{v} = \mathbf{0}$，则$\lambda\mathbf{v} = S(T\mathbf{v}) = \mathbf{0}$，这不可能。因此$TS(T\mathbf{v}) = T(ST\mathbf{v}) = T(\lambda\mathbf{v}) = \lambda\,T\mathbf{v}$。
2. 试一试$T(x, y) = x$和$S(x) = (x, 0)$，并取$\mathbf{v} = (0, 1)$。
:::

::: hint exr:space-of-maps
1. 坐标保持加法和数乘，所以$[S + T] = [S] + [T]$和$[cT] = c[T]$逐列成立。由@prop:map-from-basis可知，每个矩阵恰好是一个线性映射的矩阵。
2. 使用 @thm:isomorphic-iff-dimension。
3. 位于$(i, j)$位置上元素为1的矩阵，属于将$\mathbf{v}_j$映射到$\mathbf{w}_i$，并将$\mathcal{B}$的其他基向量映射到$\mathbf{0}$的变换。
:::

::: hint exr:rank-normal-form
1. 从证明中取出$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_r, \mathbf{k}_1, \dots, \mathbf{k}_q)$，把$T\mathbf{v}_1, \dots, T\mathbf{v}_r$扩充为$W$的基$\mathcal{C}$。
2. 这两个矩阵在改变$\mathbb{R}^n$和$\mathbb{R}^m$的基后都等于同一个矩阵$N_r$。对于逆命题，可逆因子不改变秩，如同@prop:similar-trace的证明所示。
:::

::: hint exr:hermite-interpolation
1. $p(0) = p'(0) = 0$给出$p = x^2(a + bx)$。然后$p(1) = a + b = 0$和$p'(1) = 2a + 3b = 0$给出$a = b = 0$。两个空间的维数都是4，因此使用@cor:injective-iff-surjective。
2. $p = 1 + cx^2 + dx^3$与$1 + c + d = 0$和$2c + 3d = 0$结合，所以$p = 1 - 3x^2 + 2x^3$。
3. 四个多项式$H^{-1}\mathbf{e}_i$是$\mathcal{P}_3$的一个基。具有给定端点和端斜率的曲线的每一段都是它们的一个组合，相邻段连接处无角点。
:::

::: hint exr:sylvester-rank
把$A$限制在$C(B)$上，所得映射的像是$C(AB)$，核是$N(A) \cap C(B)$。因此$\operatorname{rank}(AB) = \operatorname{rank} B - \dim(N(A) \cap C(B)) \ge \operatorname{rank} B - \dim N(A)$，而$\dim N(A) = n - \operatorname{rank} A$。要构造满足$AB = 0$且等号成立的例子，可取两个$n \times n$的对角矩阵。$A$的对角线上前$r$个数是 1，其余是 0。$B$的对角线上前$r$个数是 0，其余是 1。
:::

::: hint exr:rodrigues-rotation
1. 旋转保持$(\mathbf{k} \cdot \mathbf{v})\mathbf{k}$。在垂直于$\mathbf{k}$的平面内，向量$\mathbf{k} \times \mathbf{v}_\perp$被$\mathbf{v}_\perp$旋转了$90^\circ$，长度不变，因此旋转将$\mathbf{v}_\perp$映射到$(\cos t)\mathbf{v}_\perp + (\sin t)\,\mathbf{k} \times \mathbf{v}_\perp$。使用$\mathbf{k} \times \mathbf{v}_\perp = \mathbf{k} \times \mathbf{v}$。
2. $(\mathbf{k} \cdot \mathbf{v})\mathbf{k} = \mathbf{k}\mathbf{k}^{\mathsf T}\mathbf{v}$ 和 $\mathbf{k} \times \mathbf{v} = K\mathbf{v}$。
3. 利用$\cos t = -\tfrac12$、$\sin t = \tfrac{\sqrt3}{2}$和$\mathbf{k}\mathbf{k}^{\mathsf T}$，得到所有元素为$\tfrac13$的矩阵，结果是$R = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$。
4. 将$\mathbf{c}$移至原点，旋转，再移回，如@ex:rotation-about-point所示。函数`RotateAxis`在`examples/A1/graphics/transform.go`中构建了关于通过原点的直线的旋转。
:::
