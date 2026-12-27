---
title: 答案与解法
---

## 自我检测

::: answer chk:eig-eigenvectors
1. 是的。$\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}(1, -1) = (2, -2) = 2(1, -1)$，所以特征值是 2。
2. 根据@prop:eig-powers，$A^4\mathbf{v} = 3^4\mathbf{v} = 81\mathbf{v}$以及$(A - 5I)\mathbf{v} = (3 - 5)\mathbf{v} = -2\mathbf{v}$。
3. 反射保持$x$轴上的每个向量不变，所以$(1, 0)$是特征值1的特征向量。它把$y$轴上的每个向量反向，所以$(0, 1)$是对应特征值$-1$的特征向量。该矩阵是$\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$。
:::

::: answer chk:eig-charpoly
1. 迹是3，行列式是$2 - 6 = -4$，所以$p(\lambda) = \lambda^2 - 3\lambda - 4 = (\lambda - 4)(\lambda + 1)$。特征值是4和$-1$。
2. 迹是$1 + 1 + 3 = 5$，行列式是$1 \cdot 1 \cdot 3 = 3$，这由@thm:trace-det-eigenvalues可得。
3. 这个矩阵是上三角矩阵，因此由@prop:eig-triangular可知其特征值为 2、$-1$和 5。
:::

::: answer chk:eig-eigenspaces
1. 对于$5I$，矩阵$5I - 5I = 0$的秩为0，所以$E_5 = \mathbb{R}^2$。对于$\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$，矩阵$A - 5I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$的秩为1，且$E_5$是$x$轴。
2. 不。由@prop:eig-union-independent可知特征子空间的维数之和至多为3，且$2 + 2 + 2 = 6$。
3. 不成立。若$A(\mathbf{u} + \mathbf{v}) = \mu(\mathbf{u} + \mathbf{v})$，则$2\mathbf{u} + 7\mathbf{v} = \mu\mathbf{u} + \mu\mathbf{v}$，所以$(2 - \mu)\mathbf{u} + (7 - \mu)\mathbf{v} = \mathbf{0}$。由@thm:eigenvectors-independent知两个系数均为0，所以$\mu = 2$和$\mu = 7$，这不可能。
:::

::: answer chk:eig-diagonalization
1. 特征值是 1 和 3。对应特征值 1，$A - I = \begin{bmatrix} 0 & 2 \\ 0 & 2 \end{bmatrix}$给出$(1, 0)$。对应特征值 3，$A - 3I = \begin{bmatrix} -2 & 2 \\ 0 & 0 \end{bmatrix}$给出$(1, 1)$。所以$P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和$D = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$。检验：$AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix} = PD$。
2. 是的，它有三个不同的特征值，因此@cor:distinct-eigenvalues适用。
3. $A^2 = PD^2P^{-1} = PIP^{-1} = I$.
:::

::: answer chk:eig-multiplicities
1. 唯一的特征值是 3，它的代数重数是 3。矩阵$A - 3I$只有一行非零行$(0, 1, 0)$，所以它的秩是 1，几何重数是 2。由于$2 < 3$，矩阵不可对角化。
2. 根据@thm:multiplicity-bound，它是1或2。
3. 对每个$b$都成立。特征值 1 和 4 不同，所以@cor:distinct-eigenvalues适用。
:::

::: answer chk:eig-complex
1. 迹是 2，行列式是 2，所以$\lambda^2 - 2\lambda + 2 = 0$和$\lambda = 1 \pm i$。模是$\sqrt{2}$，辐角是$\pm 45^\circ$。该矩阵是缩放了$\sqrt{2}$倍的旋转矩阵，旋转角为$45^\circ$。
2. 根据@prop:eig-conjugate，第三个特征值是$1 - i$。迹是$2 + (1 + i) + (1 - i) = 4$，行列式是$2(1 + i)(1 - i) = 4$。
3. 如果特征值不是实数，它们将是一对共轭复数$\lambda, \bar{\lambda}$，乘积为$\lambda\bar{\lambda} = |\lambda|^2 \ge 0$。但乘积是$\det A < 0$。所以它们是实数；又因为乘积为负，一个为正，一个为负。
:::

::: answer chk:eig-recurrences
1. 取$\mathbf{u}_k = (a_{k+1}, a_k)$，$A = \begin{bmatrix} 3 & -2 \\ 1 & 0 \end{bmatrix}$，$p_A(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$。特征值是 1 和 2。
2. 设$a_k = c_1 + c_2 2^k$，其中$c_1 + c_2 = 1$，$c_1 + 2c_2 = 3$。所以$c_2 = 2$，$c_1 = -1$和$a_k = 2^{k+1} - 1$。检验：$a_2 = 3 \cdot 3 - 2 \cdot 1 = 7 = 2^3 - 1$。
3. 递推关系是斐波那契规则，矩阵为$F$，因此增长由$\varphi \approx 1.618$决定。事实上，$L_k = \varphi^k + \psi^k$。
:::

::: answer chk:eig-power
1. $A\mathbf{x}_0 = (2, 1)$缩放至$(1, 0.5)$。然后$A\mathbf{x}_1 = (2, 0.5)$缩放至$(1, 0.25)$。该方法求得特征值2及其特征向量$(1, 0)$，第二项在每一步中减半，比值为$1/2$。
2. 比值是$9/10$，要让$0.9^k = 10^{-3}$成立，需要$k = 3/\log_{10}(10/9) \approx 66$步。
3. 一个接近 2 但不等于 2 的数，例如$\sigma = 1.9$。如果取$\sigma = 2$，$B - 2I$就是奇异矩阵，第 3 步的方程组没有唯一解。若取$\sigma = 1.9$，它到特征值 1、2、4 的距离分别为 0.9、0.1 和 2.1，比值是$0.1/0.9 \approx 0.11$。
:::

## 练习题

::: solution exr:eig-find-two
1. $p(\lambda) = \lambda^2 - 4\lambda + 3 = (\lambda - 3)(\lambda - 1)$。对于 3：$(1, 1)$。对于 1：$(1, -1)$。和是$4 = \operatorname{tr} A$，积是$3 = \det A$。
2. $p(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$。对于 1：$A - I = \begin{bmatrix} 4 & -2 \\ 6 & -3 \end{bmatrix}$给出$(1, 2)$，且$A(1, 2) = (1, 2)$成立。对于 2：$A - 2I = \begin{bmatrix} 3 & -2 \\ 6 & -4 \end{bmatrix}$给出$(2, 3)$，且$A(2, 3) = (4, 6)$成立。和是 3，积是 2。
3. $p(\lambda) = \lambda^2 - 3\lambda + 2$再次出现，特征值为 1 和 2。对于 1：$(1, 1)$，且$A(1, 1) = (1, 1)$成立。对于 2：$(1, 2)$，且$A(1, 2) = (2, 4)$成立。
:::

::: solution exr:eig-test-vectors
$A(1, 1, 0) = (3, 3, 0)$，所以$(1, 1, 0)$是特征值 3 的特征向量。$A(1, -1, 0) = (-1, 1, 0)$，所以它是特征值$-1$的特征向量。$A(0, 0, 1) = (0, 0, 3)$，所以它是特征值 3 的特征向量。$A(1, 0, 0) = (1, 2, 0)$不是$(1, 0, 0)$的倍数，因此不是特征向量。矩阵$A - 3I = \begin{bmatrix} -2 & 2 & 0 \\ 2 & -2 & 0 \\ 0 & 0 & 0 \end{bmatrix}$的秩为 1，所以$E_3$的维数为 2，一组基为$(1, 1, 0)$、$(0, 0, 1)$。
:::

::: solution exr:eig-charpoly-three
1. 这个矩阵是三角矩阵，所以$p(\lambda) = (\lambda - 1)(\lambda - 4)(\lambda - 6)$，特征值为1、4和6。
2. 迹为 6。二阶主子式为$M_{11} = 0 \cdot 6 - (-11) \cdot 1 = 11$、$M_{22} = 0 \cdot 6 - 6 \cdot 0 = 0$和$M_{33} = 0 \cdot 0 - 0 \cdot 1 = 0$，它们的和为 11。沿第一行展开，得$\det A = 6 \cdot (1 \cdot 1 - 0 \cdot 0) = 6$。所以$p(\lambda) = \lambda^3 - 6\lambda^2 + 11\lambda - 6 = (\lambda - 1)(\lambda - 2)(\lambda - 3)$，特征值为 1、2 和 3。该矩阵是这个多项式的伴随矩阵，见@sec:recurrences。
:::

::: solution exr:eig-from-trace-det
1. $\lambda^2 - 5\lambda + 6 = (\lambda - 2)(\lambda - 3)$，所以特征值是 2 和 3。
2. 一个答案是 $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$。它的迹是 2，其行列式是 $-3$，所以 $p(\lambda) = \lambda^2 - 2\lambda - 3 = (\lambda - 3)(\lambda + 1)$。
3. $\operatorname{tr} A = 2 + 2 - 1 = 3$，且$\det A = 2 \cdot 2 \cdot (-1) = -4$。由于$\det A \neq 0$，矩阵可逆。
:::

::: solution exr:eig-diagonalize-two
迹是 2，行列式是$-3$，所以特征值是 3 和$-1$。对于特征值 3，$A - 3I = \begin{bmatrix} -2 & 4 \\ 1 & -2 \end{bmatrix}$给出特征向量$(2, 1)$。对于特征值$-1$，$A + I = \begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$给出特征向量$(2, -1)$。所以
$$ P = \begin{bmatrix} 2 & 2 \\ 1 & -1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix} , \quad P^{-1} = \frac{1}{4}\begin{bmatrix} 1 & 2 \\ 1 & -2 \end{bmatrix} , $$
并且
$$ A^k = PD^kP^{-1} = \frac{1}{4}\begin{bmatrix} 2 \cdot 3^k + 2(-1)^k & 4 \cdot 3^k - 4(-1)^k \\ 3^k - (-1)^k & 2 \cdot 3^k + 2(-1)^k \end{bmatrix} . $$
代入$k = 3$，得到$\begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$。由矩阵乘法，$A^2 = \begin{bmatrix} 5 & 8 \\ 2 & 5 \end{bmatrix}$，且$A^3 = A^2A = \begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$。
:::

::: solution exr:eig-complex-two
迹是 4，行列式是$3 + 2 = 5$，所以$\lambda^2 - 4\lambda + 5 = 0$且$\lambda = 2 \pm i$，模为$\sqrt{5}$。取$\lambda = 2 - i$，$A - \lambda I = \begin{bmatrix} -1 + i & -2 \\ 1 & 1 + i \end{bmatrix}$的第二行给出$v_1 = -(1 + i)v_2$，所以$\mathbf{v} = (-1 - i, 1)$。然后$\mathbf{x} = (-1, 1)$，$\mathbf{y} = (-1, 0)$，$a = 2$，$b = 1$，以及
$$ P = \begin{bmatrix} -1 & -1 \\ 1 & 0 \end{bmatrix} , \qquad C = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
$AP$和$PC$都等于$\begin{bmatrix} -3 & -1 \\ 2 & -1 \end{bmatrix}$。
:::

::: solution exr:eig-polynomial
1. 由@prop:eig-powers，对每个$j$有$A^j\mathbf{v} = \lambda^j\mathbf{v}$，且$I\mathbf{v} = \mathbf{v}$。所以$q(A)\mathbf{v} = \sum_j c_jA^j\mathbf{v} = \sum_j c_j\lambda^j\mathbf{v} = q(\lambda)\mathbf{v}$。
2. 由$q(t) = t^3 - 2t + 1$可知，$A$的特征向量$(1, 1)$和$(1, -2)$对应特征值$q(5) = 116$和$q(2) = 5$。验证：$A^3 - 2A + I = \begin{bmatrix} 79 & 37 \\ 74 & 42 \end{bmatrix}$的迹为$121 = 116 + 5$。
3. 设 $q(t) = t^2 - t$。则 $q(A) = A^2 - A = 0$。对于特征向量 $\mathbf{v}$，部分1给出 $\mathbf{0} = q(A)\mathbf{v} = (\lambda^2 - \lambda)\mathbf{v}$。由于 $\mathbf{v} \neq \mathbf{0}$，$\lambda^2 = \lambda$，所以 $\lambda = 0$ 或 $\lambda = 1$。
:::

::: solution exr:eig-transpose
1. $\lambda I - A^{\mathsf T} = (\lambda I - A)^{\mathsf T}$，且由@prop:det-transpose可知，这两个矩阵的行列式相同。
2. $A^{\mathsf T} = \begin{bmatrix} 4 & 2 \\ 1 & 3 \end{bmatrix}$. 对于 5：$A^{\mathsf T} - 5I = \begin{bmatrix} -1 & 2 \\ 1 & -2 \end{bmatrix}$给出$(2, 1)$。对于 2：$A^{\mathsf T} - 2I = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$给出$(1, -1)$。特征值与$A$相同，但特征向量不同。
3. $(2, 1) \cdot (1, -2) = 0$。一般地，设$A^{\mathsf T}\mathbf{w} = 5\mathbf{w}$且$A\mathbf{v} = 2\mathbf{v}$。则$5\,\mathbf{w} \cdot \mathbf{v} = (A^{\mathsf T}\mathbf{w}) \cdot \mathbf{v} = \mathbf{w} \cdot A\mathbf{v} = 2\,\mathbf{w} \cdot \mathbf{v}$，所以$\mathbf{w} \cdot \mathbf{v} = 0$。
:::

::: solution exr:eig-nilpotent
1. 若$N\mathbf{v} = \lambda\mathbf{v}$且$\mathbf{v} \neq \mathbf{0}$，则$\mathbf{0} = N^k\mathbf{v} = \lambda^k\mathbf{v}$，所以$\lambda = 0$。0 是特征值，因为$(\det N)^k = \det N^k = 0$使$N$奇异（@prop:eig-zero-singular）。
2. 若$N = PDP^{-1}$，则$D$的对角元是$N$的特征值，所以由第 1 部分$D = 0$，且$N = P0P^{-1} = 0$。
3. $N$是三角矩阵，对角元为零，所以$p_N(\lambda) = \lambda^3$。然后$N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$和$N^3 = N^2N = 0$。
:::

::: solution exr:eig-projection
1. $\mathbf{x} = P\mathbf{x} + (\mathbf{x} - P\mathbf{x})$显然成立。然后$P(P\mathbf{x}) = P^2\mathbf{x} = P\mathbf{x}$，且$P(\mathbf{x} - P\mathbf{x}) = P\mathbf{x} - P^2\mathbf{x} = \mathbf{0}$。
2. 由第 1 部分，特征子空间$E_1$和$E_0$共同张成$\mathbb{R}^n$（若其中一个是$\{\mathbf{0}\}$，另一个就是整个$\mathbb{R}^n$）。由@prop:eig-union-independent，它们的基合并成一个线性无关的组，因此构成$\mathbb{R}^n$的一组基，故$P$可对角化。那么$\operatorname{tr} P$是特征值之和，等于$\dim E_1$。每个$P\mathbf{x}$都在$E_1$中，而$E_1$中的每个$\mathbf{y}$都是$P\mathbf{y}$，所以$E_1$是$P$的列空间，且$\dim E_1 = \operatorname{rank} P$成立。
3. 迹是 $\frac{4}{5} + \frac{1}{5} = 1$，秩为 1，因为第二列是第一列的一半。
:::

::: solution exr:eig-double-root
1. 对于$a_k = r^k$：$p\,r^{k+1} + q\,r^k = r^k(2r^2 - r^2) = r^{k+2}$。对于$a_k = k\,r^k$：$p(k + 1)r^{k+1} + qk\,r^k = r^{k+2}(2k + 2 - k) = (k + 2)r^{k+2}$。
2. 由第 1 部分和线性性质，$(c_1 + c_2 k)r^k$对所有$c_1, c_2$都是解。给定$a_0$和$a_1$，选取$c_1 = a_0$和$c_2 = a_1/r - a_0$，使前两项一致。由对$k$的归纳，解由其前两项唯一确定，所以它等于$(c_1 + c_2 k)r^k$。
3. 这里 $r = 2$、$c_1 = 0$ 和 $c_2 = \frac{1}{2}$，所以 $a_k = k\,2^{k-1}$，如同 @ex:eig-repeated-root。
:::

::: solution exr:eig-two-state
1. $M(b, a) = ((1 - a)b + ab, ab + (1 - b)a) = (b, a)$，所以$(b, a)$是1的特征向量。$M(1, -1) = (1 - a - b, a - 1 + b) = (1 - a - b)(1, -1)$，所以$(1, -1)$是$1 - a - b$的特征向量。两个特征值之和等于迹$2 - a - b$。
2. 由于$0 < a + b < 2$，有$-1 < 1 - a - b < 1$。把$(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1, -1)$写成这个形式。由@prop:eig-recurrence，$M^k(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1 - a - b)^k(1, -1)$，它趋近于$\frac{1}{a + b}(b, a)$。
3. 极限是 $\frac{1}{0.4}(0.3, 0.1) = (0.75, 0.25)$。
:::

::: solution exr:eig-defective-family
矩阵是三角矩阵，所以$p_A(t) = (t - 1)^2(t - 2)$。特征值 2 的代数重数和几何重数都等于 1。对于特征值 1，代数重数为 2，且$A - I = \begin{bmatrix} 0 & a & b \\ 0 & 0 & c \\ 0 & 0 & 1 \end{bmatrix}$。若$a = 0$，它的各行是$(0, 0, 1)$的倍数，秩为 1，几何重数为 2。若$a \neq 0$，行$(0, a, b)$和$(0, 0, 1)$线性无关，秩为 2，几何重数为 1。由@cor:eig-diagonalizable-multiplicities，$A$可对角化，当且仅当$a = 0$，对所有$b$和$c$都成立。
:::

::: solution exr:eig-commuting
1. 设 $A\mathbf{v} = \lambda\mathbf{v}$。则 $A(B\mathbf{v}) = BA\mathbf{v} = \lambda B\mathbf{v}$，所以 $B\mathbf{v}$在 $E_\lambda(A)$中。
2. $A$的每个特征值的代数重数为1，因此由@thm:multiplicity-bound可知，$A$的每个特征子空间是一条直线。若$\mathbf{v}$是$A$的特征向量，则由第1部分知$B\mathbf{v}$位于$\mathbf{v}$的直线上，故$B\mathbf{v} = \mu\mathbf{v}$等于某个数$\mu$。由于$\mathbf{v} \neq \mathbf{0}$，它也是$B$的特征向量，可能对应特征值$\mu = 0$。
3. 设$P$的列是一组$A$的特征向量。由第 2 部分，它们也是$B$的特征向量，所以由@thm:diagonalizable-criterion，$P^{-1}AP$和$P^{-1}BP$都是对角矩阵。
:::

::: hint exr:eig-shifted-power
1. 由$\mathbf{x}_0 = \frac{1}{2}(1, 1) + \frac{1}{2}(1, -1)$可知，向量$\mathbf{x}_k$是$(1 + 0.9^k, 1 - 0.9^k)$的倍数，误差为$2 \cdot 0.9^k/(1 + 0.9^k)$。经过182步后，误差降至$10^{-8}$以下。
2. $G - 0.85I$的特征值为0.15和0.05，其比值为$1/3$，对应的特征向量不变。误差约为$2 \cdot 3^{-k}$，18步已足够。
3. $G - 0.95I = 0.05\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$的特征值为$0.05$和$-0.05$，两者大小相同。迭代过程在$(1, 0)$和$(0, 1)$之间交替进行，如@ex:eig-power-fail所示。
:::

::: solution exr:eig-cayley-hamilton
1. 取$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，有$A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ac + cd & bc + d^2 \end{bmatrix}$和$(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$。两者之差是$(bc - ad)I = -(\det A)I$。
2. 第一部分给出$A\big((\operatorname{tr} A)I - A\big) = (\det A)I$，所以得到$A^{-1} = \frac{1}{\det A}\big((\operatorname{tr} A)I - A\big)$。对于$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$，这是$\frac{1}{10}\begin{bmatrix} 3 & -1 \\ -2 & 4 \end{bmatrix}$，而$A$倍的它就是$I$。
3. 设$A = PDP^{-1}$。则$A^j = PD^jP^{-1}$，因此$p_A(A) = P\,p_A(D)\,P^{-1}$。矩阵$p_A(D)$是对角矩阵，对角元素为$p_A(d_i)$，它们都是 0，因为每个$d_i$都是特征值。所以$p_A(A) = 0$。这个结论对所有方阵都成立。这就是凯利-哈密顿定理，本章注释介绍了它的历史。
:::

::: hint exr:eig-gershgorin
1. 第$i$行给出$(\lambda - a_{ii})v_i = \sum_{j \neq i} a_{ij}v_j$。比较各分量的绝对值，用$|v_j| \le |v_i|$，再除以$|v_i| > 0$。
2. 这些圆盘的中心为 10、5、1，半径分别为 1、2、1。在实轴上，它们覆盖了$[9, 11]$、$[3, 7]$和$[0, 2]$，且彼此不相交。计算出的特征值约为$10.197$、$5.045$和$0.758$，每个特征值分别位于一个圆盘内。注意，第三个圆盘触及 0，因此仅凭这些圆盘无法证明该矩阵是可逆的。
3. 如果对每个$i$都有$|a_{ii}| > R_i$，那么 0 不在任何圆盘内，因此 0 不是特征值。用@prop:eig-zero-singular。
:::

::: hint exr:eig-ab-ba
1. 展开相乘：两边都是$\begin{bmatrix} AB & ABA \\ B & BA \end{bmatrix}$。
2. 矩阵$S = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}$的逆是$\begin{bmatrix} I_m & -A \\ 0 & I_n \end{bmatrix}$，所以这两个分块矩阵相似。第一个是分块下三角矩阵，对角块为$AB$和$0_n$，所以它的特征多项式是$t^n p_{AB}(t)$；对它取转置，用@exr:block-triangular。第二个得到$t^m p_{BA}(t)$。
3. 取$m = 1$、$A = \mathbf{w}^{\mathsf T}$和$B = \mathbf{u}$。则$AB = \mathbf{w} \cdot \mathbf{u}$是$1 \times 1$和$BA = \mathbf{u}\mathbf{w}^{\mathsf T}$，所以$p_{\mathbf{u}\mathbf{w}^{\mathsf T}}(t) = t^{n-1}(t - \mathbf{w} \cdot \mathbf{u})$。由于$p_{I + M}(t) = \det((t - 1)I - M) = p_M(t - 1)$，$I + \mathbf{u}\mathbf{w}^{\mathsf T}$的特征值是这些数加 1，重数相同，因此由@thm:trace-det-eigenvalues可知，行列式为$1^{n-1}(1 + \mathbf{w} \cdot \mathbf{u})$。
:::
