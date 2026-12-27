---
title: 答案与解法
---

## 自我检测

::: answer chk:ncss-opening
1. 第一列$(0, 1)$的长度为$1$。所以$k = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$、$a = 1$和$n = k^{-1}g = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$。
2. $g = \operatorname{diag}(2, \frac12)\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，所以$k_1 = 1$、$D = \operatorname{diag}(2, \frac12)$，而$k_2$是旋转$90^\circ$。
3. 需要$i$来完成$e^{2t}i$。距离是$\int dy/y = 2|t|$。
:::

::: answer chk:ncss-involution
1. 由@lem:ncss-brackets$\theta$可知$1$在$\mathfrak{su}(2)$上。因此$\mathfrak{k} = \mathfrak{su}(2) \oplus \mathfrak{so}(2)$，且$\mathfrak{p}$是第二个因子中迹为$0$的对称矩阵的空间。
2. 由于$D^2 = 1$，它是一个自同构，平方为$1$。它在矩阵$X = \operatorname{diag}(x, -x)$上取值为$1$，并且在那些矩阵上还有$-\kappa(X, X) = -8x^2 < 0$。所以$\kappa_\theta$不是正定的。
:::

::: answer chk:ncss-cartan
1. $g^Tg = \operatorname{diag}(\frac14, 4)$。所以$\exp X = \operatorname{diag}(\frac12, 2)$、$X = \operatorname{diag}(-\log2, \log2)$，且$k = g\exp(-X) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。
2. $K = G$表示$\mathfrak{p} = 0$，因此$\theta = 1$。这些是其李代数$\mathfrak{g}$为紧致的群。
3. 它是紧致的，因此与$SO(2)$（@thm:ncss-maximal-compact）中的一个有限子群共轭。平面旋转的有限群由其最小正转角生成。
:::

::: answer chk:ncss-restricted
1. $SL(2, \mathbb{R})$：$\mathfrak{a} = \{\operatorname{diag}(t, -t)\}$，$W = \{\pm1\}$，以及$\rho = t$，即根$2t$的一半。$SL(3, \mathbb{R})$：$\mathfrak{a}$是迹为$0$的对角矩阵的空间，$W$是三个元素的置换群，且$\rho = \frac12((t_1 - t_2) + (t_2 - t_3) + (t_1 - t_3)) = t_1 - t_3$。
2. 是的：$\mathfrak{so}(1, 6)$有一个正根，重数为$6 - 1 = 5$（@ex:ncss-lorentz）。
:::

::: answer chk:ncss-iwasawa
1. 对于$SL(n, \mathbb{C})$：$K = SU(n)$，$A$由行列式为$1$的正对角矩阵构成，$N$由对角元为1的复上三角矩阵构成。对于紧群$K = G$，$A$和$N$均为平凡。
2. 第一列是$(1, 1)$。所以$k = \frac{1}{\sqrt2}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$、$a = \operatorname{diag}(\sqrt2, \frac{1}{\sqrt2})$和$n = \begin{pmatrix} 1 & \frac12 \\ 0 & 1 \end{pmatrix}$。
:::

::: answer chk:ncss-haar
1. 根$2t$的重数为$2$，因此$2\rho(H) = 4t$适用于$H = \operatorname{diag}(t, -t)$。密度为$e^{4t}$和$\sinh^2(2t)$。
2. 于是$\mathfrak{a}^+ = \{0\}$，且乘积为空。该公式说明$\int_G f$是$\int_K\int_K f(k_1k_2)\,dk_1\,dk_2$的常数倍。这是因为内层积分与$k_2$无关。
3. 如果$Z(G)$是无限的，那么$K$不是紧的，测度也是无限的。映射$(k_1, H, k_2) \mapsto k_1\exp(H)k_2$在$M \supseteq Z(G)$的轨道上取相同的值。所以右边对每个点都计算了无限多次，因此对每个几乎处处不$0$的$f \ge 0$，它都是$\infty$。
:::

::: answer chk:ncss-bruhat
1. 对于$w = 1$，它是$B$，即满足$g_{21} = 0$的矩阵。另一组由满足$g_{21} \ne 0$的矩阵组成。
2. 点$p_0$是$e_1$的直线。它的稳定子的分块为$1, 2$，所以$I = \{t_2 - t_3\}$。直线$L_0$是$e_1, e_2$的平面。它的稳定子的分块为$2, 1$，所以$I = \{t_1 - t_2\}$。
3. 秩$r_{ij}$分别为：对于$i = 1$是$1, 2, 3$，对于$i = 2$是$1, 2, 2$，对于$i = 3$是$0, 1, 1$。所以$w(1) = 2$、$w(2) = 3$和$w(3) = 1$。
:::

::: answer chk:ncss-real-forms
1. $K = Sp(1) \times Sp(1)$，实秩为$1$，根为$\pm2t_1$，重数为$3$。李代数$\mathfrak{so}(1, 4)$也有一对重数为$3$的根，且两种情况下都有$\dim\mathfrak{k} = 6$。
2. 是的，利用$J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$可得$J\operatorname{diag}(2, \frac12)J^{-1} = \operatorname{diag}(\frac12, 2)$。
3. 李代数不是单的。投影到$SU(2)$是一个非平凡的酉表示。
:::

::: answer chk:ncss-computing
1. 正特征值为$1$，重数为$4$（来自$t_1$和$t_2 - t_1$）；$2$，重数为$3$（来自$t_2$和$2t_1$）；$3$，重数为$2$；$4$，重数为$1$。负特征值与之相同，且$0$的重数为$4$。不同的根取相同的值，因此特征子空间是根空间的和。
2. 对于$\varepsilon \ne 0$，元素$g_{21}$不是$0$，所以$w$是$1$与$2$的交换；但对于$\varepsilon = 0$，它是$1$。因子$k, a, n$是$g$的连续函数，所以它们收敛于$1$。
:::

::: answer chk:ncss-link-g8
1. 当且仅当$[X, Y] = 0$，因为$\kappa$在$\mathfrak{k}$上是负定的。
2. 它是实秩 $n - 1$。
3. 不对。实秩是$2$，因此存在一个维数为$2$的平坦子空间，其曲率为$0$。
:::

## 练习题

::: solution exr:ncss-shear
第一列是$e_1$，长度为$1$，所以$k = a = 1$和$n = g$。

我们有$g^Tg = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$，迹为$3$，行列式为$1$。其正根为$p = \frac{1}{\sqrt5}(g^Tg + 1) = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}$，因为$(g^Tg)^2 = 3g^Tg - 1$得出$(g^Tg + 1)^2 = 5g^Tg$。然后
$$ k = gp^{-1} = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix} , $$
转角为$-26.57^\circ$。

$g^Tg$的特征值为$\frac{3 \pm \sqrt5}{2}$，因此$D = \operatorname{diag}(\varphi, 1/\varphi)$具有$\varphi = 1.6180$。$g^Tg$对应$\varphi^2$的一个单位特征向量是$(1, \varphi)/\sqrt{1 + \varphi^2} = (0.5257, 0.8507)$。它是$k_2$的第一行。所以
$$ k_2 = \begin{pmatrix} 0.5257 & 0.8507 \\ -0.8507 & 0.5257 \end{pmatrix} , \qquad k_1 = kk_2^{-1} = \begin{pmatrix} 0.8507 & -0.5257 \\ 0.5257 & 0.8507 \end{pmatrix} . $$
:::

::: solution exr:ncss-sopq
方程$X^TS + SX = 0$给出$X^T = -SXS$，所以$\theta X = SXS = -X^T$。该代数是半单的，且当$p + q \ge 3$时其中心为$0$，并且它包含满足$X$的$X^T = -\theta X$。由@prop:ncss-star可知$\theta$是嘉当对合。

分块为$X = \begin{pmatrix} A & C \\ C^T & D \end{pmatrix}$，其中$A$和$D$是反对称的，$C$是任意的$p \times q$矩阵。映射$\theta$改变$C$的符号。所以$\mathfrak{k} = \mathfrak{so}(p) \oplus \mathfrak{so}(q)$的维数为$\frac{p(p - 1)}{2} + \frac{q(q - 1)}{2}$，而$\mathfrak{p}$是满足$A = D = 0$的矩阵空间，维数为$pq$。
:::

::: solution exr:ncss-ranks
*$SL(n, \mathbb{C})$.* $\mathfrak{p}$是迹为$0$的厄米特矩阵的空间。可交换的厄米特矩阵有一组共同的单位正交特征基。所以迹为$0$的实对角矩阵构成一个极大阿贝尔子空间，且秩为$n - 1$。

*$SO(1, n)_0$.* $\mathfrak{p}$由$X_v = \begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$组成，而$[X_v, X_w]$的右下角分块为$vw^T - wv^T$。这仅对平行向量成立时等于$0$。所以秩为$1$。

*$SU(p, q)$，其中$p \le q$.* $\mathfrak{p}$由形如$X_C = \begin{pmatrix} 0 & C \\ C^* & 0 \end{pmatrix}$的元素组成，其中$C$是复的$p \times q$矩阵。设$\mathfrak{a}$是满足$C = (T, 0)$且$T$为实对角矩阵的那些元素构成的空间。它们可交换。设$T$具有互不相同的正元素$t_i$，并设$X_{C'}$与$X_C$可交换。那么$CC'^* = C'C^*$和$C^*C' = C'^*C$。记$C' = (Y, Z)$。第二个方程给出$TZ = 0$和$TY = Y^*T$，第一个方程给出$TY^* = YT$。所以$T^2Y = TY^*T = YT^2$，且$Y$是对角的。然后$TY = Y^*T$表明$Y$是实数。所以$\mathfrak{a}$是极大的，且秩为$p = \min(p, q)$。
:::

::: solution exr:ncss-permutation
秩为$r_{11}, r_{12}, r_{13} = 1, 2, 3$。对于最后两行，秩为$1, 1, 2$，因为第$(2, 2)$行和第$(1, 1)$行平行。对于最后一行，秩为$1, 1, 1$。在第一列中，三个秩都是$1$，所以$w(1) = 3$。对于$j = 2$，秩只在$i = 1$处增大，所以$w(2) = 1$。其余为$w(3) = 2$。

通过列运算：第一列的最低非零项位于第 $3$ 行。将第一列从其余各列中减去。得到 $\begin{pmatrix} 1 & -1 & 0 \\ 2 & 0 & -1 \\ 1 & 0 & 0 \end{pmatrix}$。各列的最低非零项现在位于第 $3, 1, 2$ 行。因此 $w = 312$。它具有翻转 $(1, 2)$ 和 $(1, 3)$，且该格的维数为 $2$。
:::

::: solution exr:ncss-so12
*第一部分.* 设$X$是满足$Xe_0 = e_2$、$Xe_1 = -e_2$和$Xe_2 = v$的矩阵。它属于$\mathfrak{so}(1, 2)$：它的第一行与第一列相同，且它在最后两个坐标中的块是反对称的。这里$X^2e_0 = v$、$X^2e_1 = -v$、$X^2e_2 = Xv = 0$，因此$X^3 = 0$和$e^{xX} = 1 + xX + \frac{x^2}{2}X^2 = n_x$。所以$n_x$构成$G$的一个子群，且$n_xv = v$。

提升$a_s$保持$e_0, e_1$的平面不变，所以$a_s(e_0 - e_1) = e^{-s}(e_0 - e_1)$。矩阵$a_sXa_s^{-1}$把$e_2$送到$e^sv$，把$v$送到$0$，把$e_0 - e_1$送到$e^s \cdot 2e_2$。所以它是$e^sX$，且$a_sn_xa_s^{-1} = n_{e^sx}$。$a_s$和$X$的导数$H$满足$[H, X] = X$。由于实秩为$1$，重数为$1$（@ex:ncss-lorentz），$\mathbb{R}H$是$\mathfrak{a}$空间，且对于满足$s > 0$的室，有$\mathfrak{n} = \mathbb{R}X$。所以由@thm:ncss-iwasawa可得$G = KAN$。

*第二部分.* 我们有$gv = ka_sv = e^skv$。旋转$k$保持第一个坐标不变，且对于$v$它是$1$。提升把$e_0$送到$\cosh u\,e_0 + \sinh u\,e_2$，把$e_2$送到$\sinh u\,e_0 + \cosh u\,e_2$，并固定$e_1$。所以$gv = (\cosh u, 1, \sinh u)$。所以$e^s = \cosh u$，且$k$把$e_1$转到$(1, \sinh u)/\cosh u$。它的转角为$\vartheta$，其中$\cos\vartheta = 1/\cosh u$和$\sin\vartheta = \tanh u$。矩阵$a_sn_x$的最后一行是$(x, -x, 1)$。矩阵$k^{-1}g$的最后一行是$-\sin\vartheta$乘以矩阵$g$的第二行，加上$\cos\vartheta$乘以第三行，即$(\tanh u, -\tanh u, 1)$。所以$x = \tanh u$。
:::

::: solution exr:ncss-half-plane
*第一部分.* $\infty$的像是$a/c$。它等于$\infty$当且仅当$c = 0$，因此当且仅当该矩阵属于$B$。第一列为$(\cos\varphi, \sin\varphi)$的旋转把$\infty$送到$\cot\varphi$，后者的取值范围遍及$\mathbb{R} \cup \{\infty\}$。所以$G/B$是圆$K$的像，且$K \cap B = \{\pm1\}$。因此$G/B = K/\{\pm1\}$是一个圆。

*第二部分.* $AN = NA$中的元素是$\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}\operatorname{diag}(\alpha, 1/\alpha)$，其中$\alpha > 0$，并且它把$i$送到$x + \alpha^2i$。所以$x$是$\tau$的实部，而$\alpha$是虚部的根。对于$\tau = 3 + 4i$，我们得到
$$ \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix} = \begin{pmatrix} 2 & \frac32 \\ 0 & \frac12 \end{pmatrix} . $$
:::

::: solution exr:ncss-roots-su21
李代数$\mathfrak{su}(2, 1)$由满足下列条件的$X = \begin{pmatrix} A & c \\ c^* & d \end{pmatrix}$组成：其中反对称厄米特的$2 \times 2$块为$A$，且$c \in \mathbb{C}^2$和$d = -\operatorname{tr} A$。设
$$ X_z = \begin{pmatrix} 0 & z & 0 \\ -\bar z & 0 & \bar z \\ 0 & z & 0 \end{pmatrix} , \qquad Y = i\begin{pmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ 1 & 0 & -1 \end{pmatrix} , \qquad U = i\operatorname{diag}(1, -2, 1) , $$
其中$z \in \mathbb{C}$。它们都属于该代数。乘积$HX$交换$X$的第一行与第三行，并把$0$放在第二行；$XH$对列也做同样的变换。所以
$$ HX_z = \begin{pmatrix} 0 & z & 0 \\ 0 & 0 & 0 \\ 0 & z & 0 \end{pmatrix} , \quad X_zH = \begin{pmatrix} 0 & 0 & 0 \\ \bar z & 0 & -\bar z \\ 0 & 0 & 0 \end{pmatrix} , \quad HY = Y , \quad YH = -Y . $$
因此，$[H, X_z] = X_z$、$[H, Y] = 2Y$和$[H, U] = 0$。映射$\theta X = -X^*$给出$\theta X_z$和$\theta Y$，其特征值为$-1$和$-2$。对应于$1$、$2$、$-1$、$-2$和$0$的特征子空间至少具有维度$2$、$1$、$2$、$1$和$2$（来自$H$和$U$）。总和为$8 = \dim\mathfrak{su}(2, 1)$，因此这些就是维度。

$\operatorname{ad} H$的核由$H \in \mathfrak{p}$和$U \in \mathfrak{k}$张成。因此，$\mathfrak{a} = \mathbb{R}H$在$\mathfrak{p}$、$\mathfrak{m} = \mathbb{R}U$和$\Phi = \{\pm\lambda, \pm2\lambda\}$中是极大阿贝尔子代数。一维系统中的根系，其外尔群是$\{1, -1\}$。
:::

::: solution exr:ncss-order-three
我们有$c^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$和$c^3 = 1$。所以
$$ cc^T = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} , \quad c^2(c^2)^T = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \quad S = \frac13\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix} . $$
在这个群中，可以用矩阵本身来代替$\operatorname{Ad}(G)$。$S$的行列式是$\frac43$。对正定矩阵$p$，若满足$\det p = 1$，则矩阵$p^{-1/2}Sp^{-1/2}$的行列式为$\frac43$，其迹为$f(p)$。一个$2 \times 2$正定矩阵的迹至少是它的行列式平方根的$2$倍，且仅当它是$1$的倍数时取等号。所以最小值是$2\sqrt{4/3} = 4/\sqrt3 = 2.3094$，且仅在$p_0 = S/\sqrt{4/3} = \frac{1}{\sqrt3}\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$处取得。

设$A = p_0^{1/2}$。由$cp_0c^T = p_0$可知$A^{-1}cA$是正交的，其行列式为$1$。所以$A^{-1}CA \subseteq SO(2)$。$c$的迹为$-1$，所以$A^{-1}cA$是旋转角为$120^\circ$或$-120^\circ$的旋转。
:::

::: solution exr:ncss-finite-field
@thm:ncss-bruhat的证明只用到列变换和秩，因此该定理对任意域$\mathbb{F}$上的$SL(n, \mathbb{F})$成立。由第3部分，映射$N_w \times B \to BwB$，即$(u, b) \mapsto u\dot wb$，是双射，且$|N_w| = q^{\ell(w)}$。所以$|BwB| = q^{\ell(w)}|B|$。

群$SL(n, \mathbb{F})$在旗上传递作用：把$\mathbb{F}^n$的一组适应于旗的基作为矩阵的列，再给一个向量乘上适当的标量，就得到一个行列式为$1$的矩阵。标准旗的稳定子是$B$。所以旗的个数是$|G|/|B| = \sum_w q^{\ell(w)}$。

另一方面，我们选$V_1$，即$\mathbb{F}^n$中的一条直线，有$\frac{q^n - 1}{q - 1}$种选法。其余的旗是$\mathbb{F}^n/V_1 \cong \mathbb{F}^{n - 1}$中的一个旗。由归纳法，旗的个数是@eq:ncss-flag-count中的乘积。
:::

::: solution exr:ncss-ball-growth
由@eq:ncss-ball得$\mu_G(B_r) = \pi(e^r - e^{-r})^2 = \pi e^{2r}(1 - e^{-2r})^2$。商为$(1 - e^{-2r})^2 \to 1$。

对$g = k_1\operatorname{diag}(e^t, e^{-t})k_2$，我们有$|g|^2 = e^{2t} + e^{-2t} = 2\cosh 2t$，因为旋转保持平方和不变。所以$\log|g| \le r$等价于$\cosh 2t \le \frac12e^{2r}$。若$2r < \log 2$，则该集合为空。对$2r \ge \log 2$，它是满足$\cosh d = \frac12e^{2r}$且使$i$移动距离不超过$d$的那些$g$的集合，其体积为$2\pi(\cosh d - 1) = \pi e^{2r} - 2\pi$。增长速度相同。
:::

::: solution exr:ncss-big-cell
数$r_{ij}(\dot w_0)$计数的是满足$n + 1 - l \ge i$的那些$l \le j$。因此它是$\min(j, n + 1 - i)$，即这个大小的角块所能具有的最大秩。由@thm:ncss-bruhat的证明，$g \in Bw_0B$当且仅当所有$r_{ij}(g)$都取这些值时成立。

如果确实如此，取$i = n + 1 - j$：$j \times j$角块的秩为$j$，且其行列式不为$0$。反过来，设这些行列式对所有$j < n$都非零。对$j = n$，该角块是$g$，行列式为$1$。考虑取第$i, \dots, n$行、第$j$列的角块，并令$m = \min(j, n + 1 - i)$。它包含大小为$m \times m$的左下角块，其秩为$m$。所以$r_{ij}(g) = m$。
:::

::: solution exr:ncss-p-generates
设$\mathfrak{h} = \mathfrak{p} + [\mathfrak{p}, \mathfrak{p}]$。由雅可比恒等式得$[\mathfrak{k}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{p}]$，且$[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$。此外有$[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{h}$和$[\mathfrak{p}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{k}] \subseteq \mathfrak{p}$。所以$\mathfrak{h}$是理想。它不是$0$，因为$\mathfrak{g}$不是紧致的。所以$\mathfrak{h} = \mathfrak{g}$，且$\mathfrak{h}$中位于$\mathfrak{k}$的部分是$[\mathfrak{p}, \mathfrak{p}]$。

对$\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$，空间$\mathfrak{p}$位于第二个因子中，并且只生成这个因子。
:::

::: solution exr:ncss-overgroups
由于$BQB = Q$，群$Q$是集合$BwB$的并。设$V$是这些$w$组成的集合。若$w, w' \in V$，则$\dot w\dot w'$和$\dot w^{-1}$都在$Q$中，所以$V$是置换群$S_3$的子群。

设$w \in V$和$i < j$满足$w(i) > w(j)$。则对所有$x$，$\dot w(1 + xE_{ij})\dot w^{-1} = 1 \pm xE_{w(i)w(j)}$属于$Q$。这是一个下三角矩阵。

若$V$包含$w = 321$，则得到元素$(3, 2)$、$(3, 1)$和$(2, 1)$。若$V$包含一个$3$-轮换，则它包含$231$和$312$。前者给出$(2, 1)$和$(3, 1)$，后者给出$(3, 1)$和$(3, 2)$。两种情况下，$Q$都包含所有满足$i \ne j$的矩阵$1 + xE_{ij}$。它们生成$SL(3, \mathbb{R})$，所以$Q = G$。

$S_3$的其他子群是$\{1\}$、$\{1, 213\}$和$\{1, 132\}$。对第一个，$Q = B$。对第二个，$Q = B \cup B\dot wB$，其中$w = 213$。分块为$2, 1$的块上三角矩阵群包含$B$，其中除符号外唯一的置换矩阵是$1$和$213$对应的矩阵。所以它也是$B \cup B\dot wB$，且对$I = \{t_1 - t_2\}$有$Q = P_I$。同样地，第三个子群给出分块$1, 2$。所以我们不需要$Q$是封闭的。
:::

::: solution exr:ncss-normalizer
令$g = k\exp X$正规化$K$，且$X \in \mathfrak{p}$。则$\exp X$正规化$K$。令$l \in K$。元素$\exp(X)l\exp(-X)$在$K$中，所以@thm:ncss-cartan的$\Theta$固定它，且
$$ \exp(X)\,l\exp(-X) = \exp(-X)\,l\exp(X) . $$
所以$l$与$\exp(2X)$可交换。这说明$\exp(2\operatorname{Ad}(l)X) = \exp(2X)$。映射$\exp$在$\mathfrak{p}$上是单射，所以对所有$l \in K$都有$\operatorname{Ad}(l)X = X$。因此对所有$U \in \mathfrak{k}$都有$[U, X] = 0$。

设$Y \in \mathfrak{p}$。则$[X, Y] \in \mathfrak{k}$，且对所有$U \in \mathfrak{k}$有$\kappa([X, Y], U) = \kappa(Y, [U, X]) = 0$。由于$\kappa$在$\mathfrak{k}$上是负定的，所以$[X, Y] = 0$。因此$X$属于$\mathfrak{g}$的中心，而该中心为$0$，并且$g = k$。
:::

::: solution exr:ncss-kostant
*第1部分。* 设$t = t_1 = -t_2$。设$k$的第一列为$(\cos\varphi, \sin\varphi)$。$ak$的$A$部分的第一个元素是第一列的长度，所以$y(k) = \operatorname{diag}(s, -s)$，其中
$$ e^{2s} = e^{2t}\cos^2\varphi + e^{-2t}\sin^2\varphi . $$
这是一个关于$\varphi$的连续函数，最小值为$e^{-2t}$，最大值为$e^{2t}$。因此，$s$恰好取到$[-t, t]$中的所有值。

*第2部分。* 设$ak = k'a'n'$，并设$a'_1, \dots, a'_n$是$a'$的元素。对集合$J = \{j_1 < \dots < j_m\}$，令$e_J = e_{j_1} \wedge \dots \wedge e_{j_m}$属于$\bigwedge^m\mathbb{R}^n$。由于$a'n'$是上三角矩阵，$\bigwedge^m(a'n')e_J$中$e_J$的系数是$a'_j$（其中$j \in J$）的乘积。映射$\bigwedge^m k$和$\bigwedge^m k'$是正交的。所以这个乘积至多等于$\bigwedge^m(ak) = \bigwedge^m(k'a'n')$的范数，也就是$\bigwedge^ma$的范数，即$e^{t_1 + \dots + t_m}$。因此，对$y = y(k)$，
$$ \sum_{j \in J} y_j \le t_1 + \dots + t_m \quad \text{for } |J| = m , \qquad \sum_{j = 1}^n y_j = 0 = \sum_{j = 1}^n t_j . $$

假设$y$不在$wH$的凸包$C$中。则存在向量$c$，使得对所有$z \in C$都有$\sum c_jy_j > \sum c_jz_j$。设$\pi$是满足$c_{\pi(1)} \ge \dots \ge c_{\pi(n)}$的排列。由分部求和和上面的不等式，
$$ \sum_j c_{\pi(j)}y_{\pi(j)} = \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} y_{\pi(j)} \le \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} t_j = \sum_j c_{\pi(j)}t_j . $$
对满足$z_{\pi(j)} = t_j$的点$z = wH$，右边等于$\sum c_jz_j$。这是矛盾。
:::

::: solution exr:ncss-self-adjoint
一个紧致群。设$\theta$是$\mathfrak{g} \subseteq \mathfrak{gl}(n, \mathbb{R})$的一个Cartan反自同构，其中$\mathfrak{k}$和$\mathfrak{p}$。在$\mathfrak{gl}(n, \mathbb{C})$中令$\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$。这是个实李代数。若$X + iY = 0$为具有实矩阵$X$和$Y$的矩阵，则$X = Y = 0$。因此$\mathfrak{g} \oplus i\mathfrak{g}$是$\mathfrak{g}$的复化，而$\mathfrak{u}$是它的实形式。其Killing形式为负定的，因为$\kappa(iX, iX) = -\kappa(X, X)$。设$U$为$GL(n, \mathbb{C})$中的连通李子群，其李代数为$\mathfrak{u}$。代数$\mathfrak{u}$是紧致的，中心为$0$，所以它属于一个紧致李群（@thm:lhaa-compact-algebra）。由@thm:ccls-weyl-finite可知，该连通分量的universal covering群是紧致的。$U$是这个单连通群的商群，因此$U$是紧致的。

*一个内积。* 对于$U$而言，存在一个埃尔米特内积$\langle v, w \rangle$作用在$\mathbb{C}^n$上，并且$U$保持不变。对于$\mathfrak{u}$中的元素而言，它们在此内积下是斜埃尔米特的。因此$X \in \mathfrak{k}$是斜埃尔米特的，而$X \in \mathfrak{p}$是埃尔米特的，因为$iX$是斜埃尔米特的。设$b(v, w) = \operatorname{Re}\langle v, w \rangle$对于$v, w \in \mathbb{R}^n$成立。这是作用在$\mathbb{R}^n$上的一个内积。$\mathfrak{g}$中的矩阵是实矩阵，因此$\mathfrak{k}$中的矩阵是斜对称的，而$\mathfrak{p}$中的矩阵是关于$b$对称的。

*复共轭.* 取满足$h \in GL(n, \mathbb{R})$和$b(v, w) = (hv)^Thw$的 h。对$b$而言，$X$的转置是$h^{-1}(hXh^{-1})^Th$。所以当$X \in \mathfrak{k}$和$X \in \mathfrak{p}$时，$(hXh^{-1})^T = \mp hXh^{-1}$。因此$h\mathfrak{g}h^{-1}$包含其每个元素的转置。群$hGh^{-1}$由满足$X \in h\mathfrak{g}h^{-1}$和$(e^X)^T = e^{X^T}$的矩阵$e^{X}$生成。因此它包含$g^T$，其中每个$g$。
:::

::: solution exr:ncss-hexagon
随机旋转是具有独立正态元素的矩阵的因子$k$，因为这类矩阵的分布在从左边乘旋转下保持不变。若其行列式为负，则先交换两行。然后对$ak$应用@alg:ncss-factor的第1步，并取对角线元素的对数。

所有$2000$个点都位于一个六边形内，其顶点是$(1, \frac14, -\frac54)$的六个排列。在我们的计算中，第一个坐标从$-1.2013$变化到$0.9996$，因此这些点接近端点$-\frac54$和$1$。该软件包的测试`TestConvexity`针对每个点检验@exr:ncss-kostant的解中的不等式。
:::

::: solution exr:ncss-lean
如果$c = g_{21} \ne 0$，我们可以取$b = \begin{pmatrix} 1 & g_{11}/c \\ 0 & 1 \end{pmatrix}$和$b' = \begin{pmatrix} c & g_{22} \\ 0 & 1/c \end{pmatrix}$。乘积$bwb'$等于$g$，因为$g_{11}g_{22} - 1 = g_{12}c$。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.LinearCombination

open Matrix

example {F : Type*} [Field F] (g : Matrix (Fin 2) (Fin 2) F) (hg : g.det = 1) :
    g 1 0 = 0 ∨ ∃ b b' : Matrix (Fin 2) (Fin 2) F, b.det = 1 ∧ b'.det = 1 ∧
      b 1 0 = 0 ∧ b' 1 0 = 0 ∧ g = b * !![0, -1; 1, 0] * b' := by
  by_cases hc : g 1 0 = 0
  · exact Or.inl hc
  · right
    have h : g 0 0 * g 1 1 - g 0 1 * g 1 0 = 1 := by rw [← det_fin_two, hg]
    refine ⟨!![1, g 0 0 / g 1 0; 0, 1], !![g 1 0, g 1 1; 0, 1 / g 1 0], ?_, ?_, rfl, rfl, ?_⟩
    · simp [det_fin_two]
    · simp [det_fin_two, hc]
    · ext i j
      fin_cases i <;> fin_cases j
      · simp [Matrix.mul_apply, Fin.sum_univ_two, hc]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
        field_simp
        linear_combination -h
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
```
:::
