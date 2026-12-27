---
title: 答案与解法
---

## 自我检测

::: answer chk:tp-problem
1. 第一个映射是双线性的：对固定的$w$，它是$v$的线性函数$w_2 v_1 - w_1 v_2$；对固定的$v$，它是$w$的线性函数$v_1 w_2 - v_2 w_1$。第二个映射不是双线性的：对$v = (1, 1)$，它对每个$w$都给出$1$；而关于$w$的线性函数在$w = 0$处取值为0。
2. $\beta(e_i, f_j) = m_{ij}$：对于$i = 1$和$j = 1, 2, 3$，取值是$1, 0, 2$；对于$i = 2$，取值是$0, 1, -1$。
3. 双线性映射由$F^4$中$2 \cdot 3 = 6$个值$\beta(e_i, f_j)$唯一确定，而这些值可以是任意向量（@prop:tp-bilinear-basis）。因此维数是$6 \cdot 4 = 24$。
:::

::: answer chk:tp-construction
1. $2\, e_1 \otimes e_1 - 2\, e_1 \otimes e_2 + e_2 \otimes e_1 - e_2 \otimes e_2$.
2. 是的：$3\, e_1 \otimes e_2 + 6\, e_2 \otimes e_2 = (3e_1 + 6e_2) \otimes e_2$。
3. 只有第二个可以。映射$(v, w) \mapsto w \otimes v$是双线性的，因此泛性质给出交换映射。规则$v \otimes w \mapsto v + w$没有定义任何东西：$0 \otimes w = 0$，但按该规则应把它映到$w$。
:::

::: answer chk:tp-bases
1. $2 \cdot 3 \cdot 4 = 24$，和 $4 \cdot 3 = 12$。
2. 系数矩阵的所有元素都是1，因此秩为1，该张量是$(e_1 + e_2) \otimes (f_1 + f_2)$。
3. $\begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$.
:::

::: answer chk:tp-kronecker
1. 两个乘积都是 $\begin{bmatrix} 2 & -2 \\ 3 & -3 \end{bmatrix}$。对于一行 $a^{\mathsf T}$ 和一列 $u$，两种顺序都得到矩阵 $u a^{\mathsf T}$。
2. 这里$n = 3$和$m = 2$，所以$\det(A \otimes B) = 2^2 \cdot 5^3 = 500$，和$\operatorname{tr}(I_3 \otimes B) = 3 \cdot 4 = 12$。
3. $\operatorname{vec} X = (1, 3, 2, 4)$。取$B = I_p$时，恒等式成为$\operatorname{vec}(AX) = (I_p \otimes A) \operatorname{vec} X$：该矩阵是分块对角矩阵，有$p$个$A$块，每块对应$X$的一列。
:::

::: answer chk:tp-hom
1. 这个映射将$e_1$送至$e_2$，并将$e_2$送至$e_2$，因此其矩阵是$\begin{bmatrix} 0 & 0 \\ 1 & 1 \end{bmatrix}$。
2. $(\varepsilon_1 + 2\varepsilon_2)(3e_1 - e_2) = 3 - 2 = 1$.
3. $\Phi^{-1}(I_n) = \sum_{i=1}^{n} \varepsilon_i \otimes e_i$，秩为$n$，$I_n$的秩。
:::

::: answer chk:tp-extension
1. $(2 + i)(1 - i) = 3 - i$，所以张量是$(3 - i) \otimes e_1 = 1 \otimes 3e_1 + i \otimes (-e_1)$，即$x = (3, 0)$和$y = (-1, 0)$。
2. $x = (0, 1)$ 和 $y = (\sqrt2, 0)$，加上 $a = 0$ 和 $b = \sqrt2$。然后 $Tx = (-2, 0) = ax - by$ 和 $Ty = (0, \sqrt2) = bx + ay$。
3. $\mathbb{C}^2$有实维数4，所以维数是$4 \cdot 3 = 12$。
:::

::: answer chk:tp-rank
1. $M_1 = 5 \cdot 13 = 65$, $M_2 = 7 \cdot 5 = 35$, $M_3 = 1 \cdot (-2) = -2$, $M_4 = 4 \cdot 2 = 8$, $M_5 = 3 \cdot 8 = 24$, $M_6 = 2 \cdot 11 = 22$, $M_7 = (-2) \cdot 15 = -30$。然后$C_{11} = 65 + 8 - 24 - 30 = 19$, $C_{12} = -2 + 24 = 22$, $C_{21} = 35 + 8 = 43$和$C_{22} = 65 - 35 - 2 + 22 = 50$，即$AB$。
2. $\omega \le \log_3 23 \approx 2.854$。这比$\log_2 7 \approx 2.807$更差；需要秩为21或更小。
3. 在递推中，各项是矩阵块，而矩阵不满足交换律。若公式假定各项满足$a b = b a$，就会得到错误的块乘积。
:::

## 练习题

::: solution exr:tp-coordinates
1. 由@eq:tp-pure-coordinates得$(e_1 + 2e_2) \otimes (f_1 - f_3) = e_1 \otimes f_1 - e_1 \otimes f_3 + 2\, e_2 \otimes f_1 - 2\, e_2 \otimes f_3$，对应的表为$\begin{bmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \end{bmatrix}$。
2. 表格是$\begin{bmatrix} 2 & 1 & 0 \\ 4 & 2 & 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 0 \end{bmatrix}$，所以$t = (e_1 + 2e_2) \otimes (2f_1 + f_2)$。
3. 不对。表格$\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \end{bmatrix}$的秩为2，且由@prop:tp-rank-matrix可知，张量的秩也为2。
:::

::: solution exr:tp-complexify
1. $R u = (\cos\theta + i\sin\theta, \sin\theta - i\cos\theta) = (e^{i\theta}, -i e^{i\theta}) = e^{i\theta} u$，所以特征值是 $e^{i\theta} = \cos\theta + i\sin\theta$。
2. $x = (1, 0)$ 和 $y = (0, -1)$，加上 $a = \cos\theta$ 和 $b = \sin\theta$。然后 $Rx = (\cos\theta, \sin\theta) = ax - by$ 和 $Ry = (\sin\theta, -\cos\theta) = bx + ay$。
3. 平面是全部的$\mathbb{R}^2$，在基$x, y$下的矩阵是$\begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}$。基$x, y$与$e_1, e_2$的定向相反，因此$\theta$的符号发生改变。
:::

::: solution exr:tp-strassen-expand
对于$C_{11}$，
$$ \begin{aligned} M_1 + M_4 - M_5 + M_7 &= (A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22}) + (A_{22}B_{21} - A_{22}B_{11}) \\ &\quad - (A_{11}B_{22} + A_{12}B_{22}) + (A_{12}B_{21} + A_{12}B_{22} - A_{22}B_{21} - A_{22}B_{22}) \\ &= A_{11}B_{11} + A_{12}B_{21}. \end{aligned} $$
对于$C_{12}$、$C_{21}$和$C_{22}$，
$$ \begin{aligned} M_3 + M_5 &= A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}, \\ M_2 + M_4 &= A_{21}B_{11} + A_{22}B_{11} + A_{22}B_{21} - A_{22}B_{11} = A_{21}B_{11} + A_{22}B_{21}, \\ M_1 - M_2 + M_3 + M_6 &= A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22} - A_{21}B_{11} - A_{22}B_{11} \\ &\quad + A_{11}B_{12} - A_{11}B_{22} + A_{21}B_{11} + A_{21}B_{12} - A_{11}B_{11} - A_{11}B_{12} \\ &= A_{21}B_{12} + A_{22}B_{22}. \end{aligned} $$
:::

::: solution exr:tp-rank-2x2
1. 由@prop:tp-rank-matrix可知，$t$的秩等于$2 \times 2$矩阵$[t_{ij}]$的秩。一个$2 \times 2$矩阵的秩为1，当且仅当它非零且行列式$t_{11} t_{22} - t_{12} t_{21}$为零。
2. 第一个的矩阵是$\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$，行列式为1，因此秩为2，$e_1 \otimes e_2 + e_2 \otimes (-e_1)$是两个纯张量之和。第二个的矩阵是$\begin{bmatrix} 2 & 6 \\ 1 & 3 \end{bmatrix}$，行列式为0，因此秩为1：它是$(2e_1 + e_2) \otimes (e_1 + 3e_2)$。
3. 非零纯张量形如$u \otimes w$，其中$u, w \ne 0$；在$\mathbb{F}_2$上唯一的非零标量是1，因此$u \otimes w$唯一确定$u$和$w$。表中各行是0或$w$，$u$标出等于$w$的行。这样的张量有$3 \cdot 3 = 9$个，再加上0，共有10个纯张量。
:::

::: solution exr:tp-kronecker-eigen
1. $A$的特征值是2和3，$B$的特征值是$i$和$-i$。所以$A \otimes B$的特征值是$2i, -2i, 3i, -3i$，$A \otimes I_2 + I_2 \otimes B$的特征值是$2 + i, 2 - i, 3 + i, 3 - i$。矩阵$A \otimes B$可逆，因为0不是它的特征值；它的行列式是$(2i)(-2i)(3i)(-3i) = 36 = (\det A)^2 (\det B)^2$。
2. 由@prop:tp-kronecker-eigen可知，特征值是$4 - 2\cos\frac{j\pi}{n+1} - 2\cos\frac{k\pi}{n+1}$，其中$j, k = 1, \dots, n$。当$n = 3$时，$L$的特征值为$2 - \sqrt2$、$2$和$2 + \sqrt2$，其中最小的和为$4 - 2\sqrt2 \approx 1.17$。
:::

::: solution exr:tp-sylvester-solve
1. 对于一个对角矩阵$B$，$B^{\mathsf T} \otimes I_2 + I_2 \otimes A$是块对角矩阵，其块为$A + I$和$A + 2I$：
$$ \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 3 & 0 & 0 \\ 0 & 0 & 3 & 1 \\ 0 & 0 & 0 & 4 \end{bmatrix} \operatorname{vec} X = \begin{bmatrix} 3 \\ 3 \\ 4 \\ 4 \end{bmatrix}. $$
回代得$\operatorname{vec} X = (1, 1, 1, 1)$，因此$X$是所有元素均为1的矩阵。验证：$AX + XB = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix} + \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix} = C$。
2. 现在两块是$A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$和$A + 5I = \begin{bmatrix} 6 & 1 \\ 0 & 7 \end{bmatrix}$。$X$的第一列满足$(A - I)x = (3, 3)$，所以对每个$s$都有$x = (s, 3)$。第二列满足$(A + 5I)x = (4, 4)$，所以有$x = (4/7, 4/7)$。因此对每个$s$都有$X = \begin{bmatrix} s & 4/7 \\ 3 & 4/7 \end{bmatrix}$。当$C' = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$时，第一列需要$(A - I)x = (1, 0)$，但$A - I$的像是由$(1, 1)$确定的直线，因此无解。这两点都与@cor:tp-sylvester一致：$A$有特征值1，$-B'$有特征值1，所以该系统的矩阵是奇异的。
:::

::: solution exr:tp-distributive
1. 映射$(v_1 + v_2, w) \mapsto (v_1 \otimes w, v_2 \otimes w)$是双线性的，因为每个分量都是双线性的。所以由@thm:tp-universal恰好得到一个具有所述值的线性映射$\psi$。对于逆映射，双线性映射$(v_1, w) \mapsto (v_1 + 0) \otimes w$（在$V_1 \times W$上）和$(v_2, w) \mapsto (0 + v_2) \otimes w$（在$V_2 \times W$上）分别给出线性映射$\chi_1$和$\chi_2$，令$\chi(t_1, t_2) = \chi_1(t_1) + \chi_2(t_2)$。则$\chi\psi((v_1 + v_2) \otimes w) = (v_1 + 0) \otimes w + (0 + v_2) \otimes w = (v_1 + v_2) \otimes w$，所以$\chi\psi$在纯张量上是恒等映射，而纯张量张成整个空间。还有$\psi\chi(v_1 \otimes w, 0) = (v_1 \otimes w, 0)$和$\psi\chi(0, v_2 \otimes w) = (0, v_2 \otimes w)$，且这些元素张成直和。所以$\psi$和$\chi$互为逆映射。
2. 对$k$归纳：$F^k = F \oplus F^{k-1}$，所以$F^k \otimes W \cong (F \otimes W) \oplus (F^{k-1} \otimes W)$，再由@thm:tp-isomorphisms的第三同构定理得$F \otimes W \cong W$。
:::

::: solution exr:tp-unique
1. 映射$\psi \circ \varphi : T \to T$是线性的，将$v \otimes w$映射到$v \otimes w$。恒等映射$T$也实现同样的作用。对双线性映射$\otimes$本身应用$T$的普遍性质：存在唯一的线性映射$\lambda : T \to T$满足$\lambda(v \otimes w) = v \otimes w$，因此$\psi \circ \varphi$是恒等映射。
2. 同样地，$\varphi \circ \psi$是$T'$的恒等映射，所以$\varphi$是同构。由$T$的普遍性质，它是唯一满足$\varphi(v \otimes w) = v \otimes' w$的线性映射。
:::

::: solution exr:tp-rank-matrix
1. 若$t = \sum_{k=1}^{r} v_k \otimes w_k$，则$C = \sum_k a_k b_k^{\mathsf T}$，其中$a_k$和$b_k$分别是$v_k$和$w_k$的坐标向量。$C$的每一列都是$a_1, \dots, a_r$的线性组合，所以$C$的列空间维数至多为$r$，即$\operatorname{rank} C \le r$。故$\operatorname{rank} C$至多等于张量秩。
2. 设$\operatorname{rank} C = r$，并设$a_1, \dots, a_r$为$C$的列空间的一组基。$C$的第$j$列是$\sum_k b_{jk} a_k$，其中$b_{jk}$是某些数。这意味着$C = \sum_{k=1}^{r} a_k b_k^{\mathsf T}$，其中$b_k = (b_{1k}, \dots, b_{nk})$。设$v_k \in V$和$w_k \in W$的坐标分别为$a_k$和$b_k$。则$t$和$\sum_k v_k \otimes w_k$的系数矩阵相同，所以它们相等，张量秩至多为$r$。
:::

::: solution exr:tp-associative
1. 固定$w \in W$。映射$(u, v) \mapsto u \otimes (v \otimes w)$是双线性的，所以它给出一个线性映射$L_w : U \otimes V \to U \otimes (V \otimes W)$，满足$L_w(u \otimes v) = u \otimes (v \otimes w)$。
2. 映射$(x, w) \mapsto L_w(x)$在$(U \otimes V) \times W$上关于$x$是线性的。关于$w$它也是线性的，因为$L_{w + w'}$和$L_w + L_{w'}$在所有纯张量$u \otimes v$上一致，而纯张量张成整个空间。所以它是双线性的，并给出$(U \otimes V) \otimes W$上的线性映射$\alpha$，满足$\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$。唯一性成立，因为张量$(u \otimes v) \otimes w$张成整个空间。
3. 取基$e_i$、$f_j$、$g_k$时，映射$\alpha$将左边的基$(e_i \otimes f_j) \otimes g_k$映到右边的基$e_i \otimes (f_j \otimes g_k)$，所以它是同构。
:::

::: solution exr:tp-complexify-basis
1. 由@thm:tp-basis，取$\mathbb{C}$的实基$1, i$，则$2n$个张量$1 \otimes e_k$和$i \otimes e_k$构成$V_{\mathbb{C}}$的实基。所以每个元素都可写成$\sum_k a_k (1 \otimes e_k) + \sum_k b_k (i \otimes e_k) = 1 \otimes x + i \otimes y$，其中$x = \sum a_k e_k$、$y = \sum b_k e_k$。实数$a_k$、$b_k$唯一，所以$x$和$y$唯一。
2. 由于$i \otimes e_k = i \cdot (1 \otimes e_k)$，$1 \otimes e_k$的复张成包含一组实基，且就是整个$V_{\mathbb{C}}$。若$\sum_k (a_k + i b_k) \cdot (1 \otimes e_k) = 0$，其中$a_k$、$b_k$为实数，则$1 \otimes \sum a_k e_k + i \otimes \sum b_k e_k = 0$。由第1部分得$\sum a_k e_k = \sum b_k e_k = 0$，所以所有$a_k$和$b_k$都为零。
3. 有$T_{\mathbb{C}}(1 \otimes x + i \otimes y) = 1 \otimes Tx + i \otimes Ty$。特别地，$T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j = \sum_i a_{ij}\,(1 \otimes e_i)$，其中$[a_{ij}]$是$T$的矩阵。
:::

::: solution exr:tp-kronecker-eigen-proof
由@thm:inv-triangularization，存在可逆的$P$和$Q$，使得$A = P R P^{-1}$和$B = Q R' Q^{-1}$，其中$R$和$R'$是对角线分别为$\lambda_1, \dots, \lambda_n$和$\mu_1, \dots, \mu_m$的上三角矩阵。由@prop:tp-kronecker-rules的规则1和规则3，
$$ A \otimes B = (P \otimes Q)(R \otimes R')(P \otimes Q)^{-1}. $$
矩阵$R \otimes R'$的块为$r_{ij} R'$，这些块在块对角线下方为零，对角块$\lambda_i R'$是上三角的。所以$R \otimes R'$是上三角的，对角元为$\lambda_i \mu_k$。相似矩阵有相同的特征多项式，三角矩阵的特征值就是它的对角元。对于和，同一个相似变换把$A \otimes I_m + I_n \otimes B$化为$R \otimes I_m + I_n \otimes R'$，它是上三角的，对角元为$\lambda_i + \mu_k$。
:::

::: solution exr:tp-trace-cyclic
1. 对$x \in V$，$ST(x) = S(\alpha(x) w) = \alpha(x)\gamma(w) v$，所以由@prop:tp-trace-contraction得$ST = \Phi(\gamma(w)\, \alpha \otimes v)$和$\operatorname{tr}(ST) = \gamma(w)\alpha(v)$。对$y \in W$，$TS(y) = T(\gamma(y) v) = \gamma(y)\alpha(v) w$，所以$TS = \Phi(\alpha(v)\, \gamma \otimes w)$和$\operatorname{tr}(TS) = \alpha(v)\gamma(w)$。这两个数相等。
2. 映射$(S, T) \mapsto \operatorname{tr}(ST) - \operatorname{tr}(TS)$是双线性的。由@thm:tp-hom和@prop:tp-sum-of-pure，每个$S$和每个$T$都是第1部分中那种映射之和；而由第1部分，该映射在这类元素对上为零。所以它恒为零。
3. 第2部分取$S = AB$和$T = C$，得$\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$。取$A = E_{11}$、$B = E_{12}$和$C = E_{21}$时，$ABC = E_{12}E_{21} = E_{11}$的迹为1，但$BAC = 0$，因为$E_{12}E_{11} = 0$。
:::

::: solution exr:tp-sym-alt
1. 因为$\sigma^2$是恒等映射，所以$\sigma(t + \sigma t) = t + \sigma t$和$\sigma(t - \sigma t) = -(t - \sigma t)$。因此$t = \frac12(t + \sigma t) + \frac12(t - \sigma t)$是$\mathrm{Sym}$中一个元素与$\mathrm{Alt}$中一个元素之和。若$t$同时属于两者，则$t = \sigma t = -t$，所以$2t = 0$和$t = 0$。两个集合都是子空间，分别是$\sigma - \mathrm{id}$和$\sigma + \mathrm{id}$的核。
2. 对$t = \sum t_{ij}\, e_i \otimes e_j$，有$\sigma t = \sum t_{ij}\, e_j \otimes e_i$，所以$\sigma t = t$当且仅当对所有$i, j$都有$t_{ij} = t_{ji}$。这样的$t$就是$\sum_{i < j} t_{ij}(e_i \otimes e_j + e_j \otimes e_i) + \sum_i \frac{t_{ii}}{2}(2\, e_i \otimes e_i)$。所列张量线性无关，因为它们用的基张量互不相同。所以$\dim \mathrm{Sym} = n(n+1)/2$。同样地，$\sigma t = -t$意味着$t_{ij} = -t_{ji}$，所以$t_{ii} = 0$和$t = \sum_{i < j} t_{ij}(e_i \otimes e_j - e_j \otimes e_i)$，且$\dim \mathrm{Alt} = n(n-1)/2$。其和为$n^2$，这正是第1部分所需的。
3. 对称矩阵与反对称矩阵（$C^{\mathsf T} = -C$）。
4. 在$\mathbb{F}_2$上，$-1 = 1$，所以$\sigma(e_1 \otimes e_1) = e_1 \otimes e_1 = -e_1 \otimes e_1$。第一部分的证明要除以2，而在$\mathbb{F}_2$上这是不可能的。
:::

::: solution exr:tp-strassen-speed
这些数值取决于计算机。在@fig:tp-strassen-speed的服务器上，截断值为64时，交叉点位于1024和1536之间。截断值较小时，Strassen乘积变慢，因为更多工作花在小块相加上。截断值较大时，交叉点略微下移，只要截断处的块仍能放入缓存。把和写入预先分配的矩阵，可以消除大部分内存分配，因此$n = 2048$处的加速更接近乘法次数给出的因子$(8/7)^5 \approx 1.95$。一份细致的报告会写明处理器、Go版本、运行次数以及计时方式（测试取三次中最好的一次）。
:::

::: solution exr:tp-lean-finrank
1. 使用`open scoped TensorProduct`：
```lean
example : Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6 := by
  rw [Module.finrank_tensorProduct, Module.finrank_fin_fun, Module.finrank_fin_fun]
```
第一次重写后，目标是`finrank ℚ (Fin 2 → ℚ) * finrank ℚ (Fin 3 → ℚ) = 6`；另外两次重写把它变成`2 * 3 = 6`，再由`rw`通过计算完成。
2. 它在一个例子中检验了维数公式@eq:tp-dimension。它没有指定基$e_i \otimes f_j$；该基在Mathlib中是`Module.Basis.tensorProduct`。
:::

::: hint exr:tp-lean-trace
行列式仅在交换环上定义，因为排列路径上的元素乘积依赖于因子的顺序；而迹是求和，不需要交换性。对于第2部分，展开`Matrix.trace`和`Matrix.diag`，用`Matrix.kronecker_apply`重写元素，按`Fintype.sum_prod_type`拆分成对的求和，并将两个求和的乘积转化为双重求和，用`Finset.sum_mul_sum`实现。一个`simp only`结合这些引理即可完成证明。
:::

::: hint exr:tp-rank-r-vs-c
第二部分给出$\det(sS_1 + uS_2) = -s^2 - u^2$，它对实数$(s, u) \ne (0, 0)$不为零。在第三部分，$S_1$和$S_2$是$M_1$与$M_2$的组合，其系数为$a_1$和$a_2$的坐标。选择$(s, u)$与$s a_{11} + u a_{12} = 0$，得到一个关于两个未知数的方程。在第四部分，展开$z^{\otimes 3}$：实部收集含有偶数个因子的项$i e_2$。
:::

::: hint exr:tp-c-tensor-c
映射 $(z, w) \mapsto (zw, z\bar w)$ 是实双线性的。在基$\psi(1 \otimes 1) = (1, 1)$，$\psi(1 \otimes i) = (i, -i)$，$\psi(i \otimes 1) = (i, i)$ 和 $\psi(i \otimes i) = (-1, 1)$ 上；这四个向量在 $\mathbb{R}$ 上在 $\mathbb{C}^2$ 中线性无关，其具有实维数 4。对于第 3 部分，尝试 $\frac12(1 \otimes 1 \mp i \otimes i)$。对于第 4 部分，$J_{\mathbb{C}} = \mathrm{id} \otimes J$ 将 $z \otimes w$ 映到 $z \otimes iw$，且特征值为 $i$ 和 $-i$。
:::

::: hint exr:tp-winograd
来源：S. 温诺格拉德，《关于 2 × 2 矩阵的乘法》[@winograd1971]。J. 兰斯伯格对此以及对更大矩阵的下界给出了现代阐述[@landsberg2012，第11章]。
:::

::: hint exr:tp-alphatensor
来源：A. Fawzi 等人，《利用强化学习发现更快的矩阵乘法算法》[@fawzi2022]。该文提及的分解方法见论文中所指的仓库。按照论文中的顺序，将$U$、$V$、$W$的行按成对方式索引，并记住论文可能将因子$W$对应于$C$的转置。
:::
