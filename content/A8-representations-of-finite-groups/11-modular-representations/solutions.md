---
title: 答案与解法
---

## 自测

::: answer chk:modr-opening
1. 是。在$\mathbb{F}_5$上，$u$的和$3$不等于$0$，所以$u \notin V_0$，并且与$p = 2$的情形一样，$k^3 = L \oplus V_0$。这也可由@thm:msk-maschke推出，因为$5 \nmid 6$。
2. 由@prop:modr-cyclic-p的第3部分，一个向量张成$J_3$当且仅当它不在$\ker N^2$中。所以有$3^3 - 3^2 = 18$个这样的向量，它们都张成$J_3$。
3. 由@prop:modr-cyclic-p中第3部分的证明可知，维数为$1$的子模是$\ker N$，即由$x - 1$张成的直线。在$\mathbb{F}_2$上，另外两个非零向量$1$和$x$被$g$所移动。
:::

::: answer chk:modr-indecomposable
1. 由@prop:modr-p-group的第2部分，$J = I$的维数是$4 - 1 = 3$。一组基是$a - 1$、$b - 1$和$ab - 1$，即元素$g - 1$，其中$g \ne 1$。
2. 理想$P_1 = k[G]e$以$e, se$为基，所以它的维数是$2$。理想$k[G](1 - e) \cong M_2(\mathbb{F}_2)$的维数是$4$，它是平面$V_0$的两个副本的直和。所以$6 = 2 + 2 \cdot 2$。
3. 子群$P = \langle g^2 \rangle$的阶为$3$，且是正规子群。所以它在每个单模上作用为恒等映射，单模正是$G/P \cong C_2$的那些。由于$2$在$\mathbb{F}_3$中可逆，对$C_2$的生成元$h$，有$k[C_2] = k\frac{1 + h}{2} \times k\frac{1 - h}{2}$。所以有两个单模，维数都是$1$：在一个上$g$作用为$1$，在另一个上作用为$-1$。
:::

::: answer chk:modr-count
1. $A_4$的共轭类分别是包含$1$、$(1\,2)(3\,4)$、$(1\,2\,3)$和$(1\,3\,2)$的类，阶分别为$1, 2, 3, 3$。$3$-正则类是包含$1$和$(1\,2)(3\,4)$的类。
2. 元素$g$的阶是$6$，且$g^2 = (1\,3\,2)$、$g^3 = (4\,5)$、$g^4 = (1\,2\,3)$。当$p = 2$时，$g_p = (4\,5)$和$g_{p'} = (1\,2\,3)$。当$p = 3$时，$g_p = (1\,2\,3)$和$g_{p'} = (4\,5)$。两种情况下，两个因子都是$g$的幂，所以它们可交换。
3. $S_5$的共轭类的轮换类型依次为$1^5$、$2\,1^3$、$3\,1^2$、$2^2\,1$、$4\,1$、$3\,2$和$5$，阶依次为$1, 2, 3, 2, 4, 6, 5$。除$5$-轮换外，其余都是$5$-正则的。所以由@thm:modr-number-simples，有$6$个单模。
:::

::: answer chk:modr-brauer
1. 这里$\varphi_V(1) = \dim V = 2$，每个$g$都有特征值$1$，且重数为2，所以$\varphi_V(g) = 2$。$1$的迹在$\mathbb{F}_2$中是$1 + 1 = 0$，所以迹看不出维数。
2. 这里$a = 0$，$m = 8$，且$P = \Phi_8 = x^4 + 1$。模$3$，有$x^4 + 1 = (x^2 + x + 2)(x^2 + 2x + 2)$，因为乘积是$x^4 + 3x^3 + 6x^2 + 6x + 4$。两个因子都不可约，因为它们在$\mathbb{F}_3$中没有根。所以$F = \mathbb{F}_9$。
3. 这时每个元素都是$p$-正则的，所以布劳尔特征在整个$G$上都有定义。由@prop:modr-reduction-character，在$G$上处处有$\varphi_{\bar\rho} = \chi_\rho$：约化后的布劳尔特征就是原来的普通特征。
:::

::: answer chk:modr-decomposition
1. 次数是$1, 1, 2, 3, 3$。$1$的行是$(1, 0)$，所以$\dim S_1 = 1$。$\chi_2$的行是$(0, 1)$，所以$\dim V_0 = 2$。可由$\chi_3$和$\chi_3'$两行核对：$3 = 1 + 2$。
2. 把$g = 1$代入$\chi(g) = \sum_j d_{\chi j}\varphi_j(g)$，并用$\varphi_j(1) = \dim S_j$。
3. 由@prop:modr-p-group，群$C_3$在特征$3$下只有一个单模，即平凡模。三个特征的次数都是$1$，并且都约化为它。所以$D$是由三个$1$组成的一列。
:::

::: answer chk:modr-cartan
1. 只有一个单模，即平凡模，并且$P_1 = k[G]$有$4$个平凡合成因子。所以$C = (4)$。另外，$D$是由四个$1$组成的一列，且$D^{\mathsf T}D = (4)$。
2. 利用$C = \operatorname{diag}(2, 1)$、$\dim P_1 = 2 \cdot 1 = 2$和$\dim P_{V_0} = 1 \cdot 2 = 2$。然后$n_1\dim P_1 + n_{V_0}\dim P_{V_0} = 1 \cdot 2 + 2 \cdot 2 = 6 = |S_3|$。
3. $D_{S_4, 3}$的各列是$(1, 0, 1, 0, 0)$、$(0, 1, 1, 0, 0)$、$(0, 0, 0, 1, 0)$和$(0, 0, 0, 0, 1)$。它们的点积给出
$$ C_{S_4, 3} = \begin{pmatrix} 2 & 1 & 0 & 0 \\ 1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, $$
其中$\det C = 3$。$P_j$的维数是$3, 3, 3, 3$，且$1 \cdot 3 + 1 \cdot 3 + 3 \cdot 3 + 3 \cdot 3 = 24$。
:::

::: answer chk:modr-blocks
1. 第1种。由@prop:modr-cyclic-p的第1部分，有$k[C_p] \cong k[x]/((x - 1)^p)$。这个环的一个幂等元$f$是$f(1) + (x - 1)q$，其中$f(1)$等于$0$或$1$。于是$f$或$1 - f$既幂零又幂等，因此它是$0$。所以$1$是唯一的本原中心幂等元。
2. 这里$|A_4| = 4 \cdot 3$，各次数为$1, 1, 1, 3$。只有次数为$3$的特征标满足$3 \mid \chi(1)$，因此它是唯一亏格为零的特征标。
3. 它的次数为$1$，而$p^a \ge p$不能整除$1$。因此它不满足@thm:modr-defect-zero的条件。
:::

## 习题

::: solution exr:modr-s3-simples
由@sec:modr-indecomposable，$J = kN$，所以$B = k[G]/J$是维数为$5$的半单代数。每个单模$S$对应$B$的一个因子$M_n(E)$，其中$E = \operatorname{End}_{k[G]}(S)^{\mathrm{op}}$，且$n = \dim_E S$，这是由@thm:artw-artin-wedderburn。该因子的维数为$n^2\dim_k E \ge 1$。平凡模给出一个维数为$1$的因子。$S_3$在$V_0$上的矩阵张成$M_2(\mathbb{F}_2)$，所以$V_0$的每个自同态都与$M_2(\mathbb{F}_2)$中所有元素可交换，从而是标量。所以$V_0$给出因子$M_2(\mathbb{F}_2)$，其维数为$4$。由于$1 + 4 = 5$，没有空间容纳第三个因子，因此没有第三个单模。
:::

::: solution exr:modr-a4-regular
$A_4$的共轭类是$1$、$(1\,2)(3\,4)$、$(1\,2\,3)$和$(1\,3\,2)$，大小依次为$1, 3, 4, 4$，阶依次为$1, 2, 3, 3$。阶为$2$的类是阶为$1, 3, 3$的三个类。阶为$3$的类是阶为$1, 2$的两个类。因此由@thm:modr-number-simples，共有$2$个单$\overline{\mathbb{F}}_3[A_4]$-模。它们是平凡模和次数为$3$的特征标约化所得的模；由@thm:modr-defect-zero，后者是单模，因为$3 \mid 3$。
:::

::: solution exr:modr-c3-radical
由@prop:modr-p-group的第2部分，$J = I$有基$g - 1$、$g^2 - 1$。由于在$\mathbb{F}_3$中$3 = 0$，
$$ (g - 1)^2 = g^2 - 2g + 1 = g^2 + g + 1 = (g^2 - 1) + (g - 1) . $$
所以$g - 1$和$(g - 1)^2$属于$J$，它们是基$g - 1$、$g^2 - 1$在矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$作用下的像，而该矩阵可逆。因此它们构成$J$的基。
:::

::: solution exr:modr-c7
模$x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$后，等价于模$2$，是互异的不可约因式的乘积。因此由中国剩余定理，$\mathbb{F}_2[C_7] \cong \mathbb{F}_2[x]/(x^7 - 1)$是三个域$\mathbb{F}_2$、$\mathbb{F}_2[x]/(x^3 + x + 1)$和$\mathbb{F}_2[x]/(x^3 + x^2 + 1)$的乘积。这三个域使$g$作用为$x$，它们就是三个单模。

在平凡模上，$\varphi(g) = 1$。在第二个模上，扩张到$F = \mathbb{F}_2[x]/(x^3 + x + 1)$后，$g$的特征值是$x^3 + x + 1$在$\bar x, \bar x^2, \bar x^4$中的根。所以$\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$。第三个多项式是第二个的反向多项式，所以它的根是$\bar x^6, \bar x^5, \bar x^3$。所以$\varphi(g) = \zeta^3 + \zeta^5 + \zeta^6 = (-1 - i\sqrt 7)/2$。

为验证这些值，令$\eta = \zeta + \zeta^2 + \zeta^4$，$\eta' = \zeta^3 + \zeta^5 + \zeta^6$。则$\eta + \eta' = -1$，且$\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$。所以$\eta$和$\eta'$是$x^2 + x + 2$的根，且$\operatorname{Im}\eta = \sin\frac{2\pi}{7} + \sin\frac{4\pi}{7} - \sin\frac{6\pi}{7} > 0$。
:::

::: solution exr:modr-cyclic-snf
设$V$为有限维的$k[G]$-模。设$x$在$V$上作用为$g$。这使得$V$成为有限生成的$k[x]$-模，其$k[x]$-子模即为其$k[G]$-子模。由A4，@thm:snf-elementary，$V \cong \bigoplus_i k[x]/(q_i^{e_i})$具有首一不可约$q_i$，且$q_i^{e_i}$的列表在顺序上唯一。由@prop:modr-cyclic-p的第一部分，$(x - 1)^p$ annihilates $V$，因此它消去每个直和项，且$q_i^{e_i}$整除$(x - 1)^p$。所以$q_i = x - 1$与$e_i \le p$，该直和项是$J_{e_i}$。两个$k[G]$-模在恰当且仅当它们作为$k[x]$-模同构。因此，直和项的个数$J_j$是唯一的。
:::

::: solution exr:modr-p-group-count
$G$在$V$上的轨道大小整除$|G|$，所以每个轨道大小是$1$或$p$的倍数。固定向量就是大小为$1$的轨道。所以固定向量的个数模$p$等于$|V| = p^d$，即$0$（因为$d \ge 1$）。由于$0$是固定的，至少有$p - 1 \ge 1$个非零固定向量。

现在设$k$的特征为$p$，设$S$是简单$k[G]$-模。取$s \ne 0$属于$S$，令$V$为有限集$Gs$的$\mathbb{F}_p$-生成空间。它是有限维$\mathbb{F}_p$-空间，且不等于$0$，而$G$将其映到自身。因此它有一个不变向量$v \ne 0$。$S$的固定向量空间$S^G$是一个子模，且$v \in S^G$。所以$S^G = S$，且$G$在$S$上的作用是恒等变换。于是$S$的每条线都是子模，所以$\dim S = 1$，且$S$是平凡模。
:::

::: solution exr:modr-s3-reduction
每个$v \in \mathbb{Z}^3$都是$(v - (\sum_i v_i)e_3) + (\sum_i v_i)e_3$，所以$\mathbb{Z}^3 = L \oplus \mathbb{Z}e_3$。因此$L/pL$单射到$\mathbb{F}_p^3$，并且满射到和为$0$的平面$V_0$上。其特征是$\chi_2$。

对于$p = 3$，$u = (1, 1, 1)$位于$V_0$中，且$0 \subset ku \subset V_0$是合成列，因为两个因子的维数均为$1$。该群在$ku$上的作用是恒等作用。在$V_0/ku$中，向量$(1, -1, 0)$是一组基。对换$(1\,2)$将其映为其负向量。$3$-轮换将其映到$(0, 1, -1)$或$(-1, 0, 1)$，二者与它相差$-u$或$u$，因为$3 = 0$。所以$V_0/ku$是符号模。因子$1$和$\operatorname{sgn}$给出了$\chi_2$中$(1, 1)$行的$D_{S_3, 3}$。

对于$p = 2$，由@sec:modr-opening知$L/2L \cong V_0$是单模。这给出了$D_{S_3, 2}$中$(0, 1)$行的$\chi_2$。
:::

::: solution exr:modr-coprime-brauer
因为$p \nmid |G|$，每个元素都是$p$-正则的。根据@cor:modr-coprime，每个简单模$S_j$恰好对于一个$\chi \in \operatorname{Irr}(G)$，都等于$\bar\chi$。根据@prop:modr-reduction-character，$\varphi_j = \chi$在整个$G$上成立。因此$\varphi_j$是不可约特征，而$\varphi_1, \dots, \varphi_l$是互不相同的不可约特征。

设$V$是$k[G]$-模。由@thm:msk-maschke知$V \cong S_1^{m_1} \oplus \dots \oplus S_l^{m_l}$，所以$\varphi_V = \sum_j m_j\varphi_j$。由第三章的正交关系，得$m_j = \langle \varphi_V, \varphi_j \rangle$。因此$\varphi_V$决定了数$m_j$，从而在同构意义下决定了$V$。
:::

::: solution exr:modr-cyclic-cartan
将$G = P \times H$写成$P \cong C_p$和$H \cong C_m$。根据@prop:modr-p-group的第3部分，$P$在每个单模上的作用是恒等变换，所以单模就是$H$的单模。由于$p \nmid m$，多项式$x^m - 1$在$k$中有$m$个互异的根，且$k[H] \cong k[x]/(x^m - 1) \cong k^m$。因此共有$l = m$个单模$S_\lambda$，维数都为$1$，其中$P$的作用是$1$，且$H$的生成元$h$的作用是一个$m$次单位根$\lambda$。这与@thm:modr-number-simples一致：$p$-正则元素就是$H$中的元素。

不可约特征是$pm$个乘积$\alpha \times \psi$，其中$\alpha \in \operatorname{Irr}(P)$且$\psi \in \operatorname{Irr}(H)$，次数均为$1$。$\alpha \times \psi$的约化是$S_\lambda$，其中$\lambda = \theta(\psi(h))$，因为$\theta(\alpha(a))$在特征$p$中是$p$次单位根，所以它等于$1$。因此$D$有$pm$行，每行有一个元素$1$，并且每个$S_\lambda$对应的列有$p$个元素$1$。于是$C = D^{\mathsf T}D = pI_m$。

直接地，设$e_\lambda \in k[H]$是幂等元，它在$S_\lambda$上的作用是$1$，在其余部分上的作用是$0$。则$P_\lambda = k[G]e_\lambda \cong k[P] \otimes S_\lambda$的维数为$p$，其全部$p$个合成因子都是$S_\lambda$，正如@thm:modr-cdc所预测的。
:::

::: solution exr:modr-klein
令$X = a - 1$，$Y = b - 1$。则$X(u, w) = (0, u)$，$Y(u, w) = (0, Nu)$。所以$X^2 = Y^2 = XY = YX = 0$。在特征$2$下，这给出$a^2 = 1 + 2X + X^2 = 1$，$b^2 = 1$和$ab = 1 + X + Y = ba$。所以$V$是$k[G]$-模。

设$\phi(u, w) = (Au + Bw, S u + Tw)$是线性映射。它与$a$和$b$可交换，当且仅当它与$X$和$Y$可交换。现在$X\phi(u, w) = (0, Au + Bw)$，$\phi X(u, w) = (Bu, Tu)$。对所有$u, w$二者都一致，当且仅当$B = 0$且$A = T$。于是$Y\phi(u, w) = (0, NTu)$，$\phi Y(u, w) = (0, TNu)$，所以$TN = NT$。

设$v = e_n$，使得$v, Nv, \dots, N^{n-1}v$是一组基。记$Tv = q(N)v$，其中$q$是多项式。则对每个$i$，有$TN^iv = N^iTv = q(N)N^iv$，所以$T = q(N)$。于是每个自同态都有形式$(u, w) \mapsto (Tu, Tw + Su)$，其中$T$是$N$的多项式，且每个$S$都出现。

设$E$是这样的自同态，且$E^2 = E$。则$E^2(u, w) = (T^2u, T^2w + (ST + TS)u)$，所以$T^2 = T$。记$T = c_0 + c_1N + \dots$，其中$c_i \in k$。则$c_0^2 = c_0$。若$c_0 = 0$，则$T$是幂零的，且对充分大的$r$，有$T = T^{2^r} = 0$。若$c_0 = 1$，则$T$可逆，且由$T^2 = T$得$T = 1$。若$T = 0$，则$E^2 = 0$，所以$E = 0$。若$T = 1$，则$E^2(u, w) = (u, w + 2Su) = (u, w)$，所以$E = 1$。若存在分解$V = V_1 \oplus V_2$且$V_1, V_2 \ne 0$，就会得到投影$E \ne 0, 1$。所以$V$是不可分解的，维数为$2n$。
:::

::: solution exr:modr-abelian-count
设$P$为$p$次幂阶元素的集合，$H$为$p$-正则元素的集合。由于$G$是阿贝尔群，两者都是子群，且$g \mapsto (g_p, g_{p'})$给出$G = P \times H$，其中$p \nmid |H|$。

由@prop:modr-p-group的第3部分可知，$P$在每个单模$k[G]$上作用为恒等变换。因此，单模$k[G]$就是单模$k[H]$，通过$G \to G/P \cong H$赋予$k[G]$-模结构。由@thm:msk-maschke知，$k[H]$是半单环。它是交换环，且$k$代数闭，因此由@cor:artw-closed可知，它是若干个$k$的直积，每个简单模对应一个。故共有$\dim k[H] = |H|$个单模。

在阿贝尔群中，每个类只含一个元素。所以$p$-正则类的个数是$|H|$，两者相等。
:::

::: solution exr:modr-defect-column
设$\psi \in \operatorname{Irr}(G)$满足$\psi \ne \chi$。由@thm:modr-defect-zero知，$\psi$不在$\chi$的块中。$\bar\psi$的因子位于$\psi$的块中，$S$在$\chi$的块中。因此$d_{\psi S} = 0$。由于$\bar\chi = S$，有$d_{\chi S} = 1$。所以$S$这一列在$\chi$行处为$1$，其余各行皆为$0$。

在@thm:modr-defect-zero的证明中，有$k[G]\bar e \cong M_n(k)$。它作为左模是$S^n$，且对于映射到$E_{11}$的幂等元$\varepsilon$，有$S \cong k[G]\varepsilon$。因此$S$是主不可分解模，其顶为$S$，由@prop:jrad-pim-simple中的唯一性得$P_S = S$。于是对$T \ne S$有$c_{SS} = 1$和$c_{TS} = 0$。$D$中$S$这一列与自身的点积为$1$，与其他各列的点积为$0$，所以$D^{\mathsf T}D$给出相同的元素。

对于$p = 2$时的$S_3$，有$|G|_2 = 2$整除$\chi_2(1) = 2$。偶数阶元素是换位，且$\chi_2((1\,2)) = 0$。
:::

::: solution exr:modr-a4-cartan
这里 $n = 12$、$\zeta = e^{2\pi i/12}$ 和 $P = \Phi_{12} = x^4 - x^2 + 1 \equiv (x^2 + x + 1)^2$ 模 $2$。所以是 $F = \mathbb{F}_4$。令 $r = (1\,2\,3)$。由 @sec:modr-count，简单模是 $S_0, S_1, S_2$，维数为 $1$，其中 $V_4$ 在 $S_j$ 上作用为 $1$，$r$ 作用为 $\omega^j$。选择 $\omega$ 使得 $\iota(\omega) = \varepsilon = e^{2\pi i/3}$。在 $1$ 上的 $2$-正则类中，$r$ 和 $r^2$ 的 Brauer 特征为 $\varphi_j = (1, \varepsilon^j, \varepsilon^{2j})$。

不可约特征有：度为$1$的$\lambda_0, \lambda_1, \lambda_2$，经由$A_4/V_4 \cong C_3$得到，以及度为$3$的$\psi$。在这些类上，$\lambda_j = \varphi_j$且$\psi = (3, 0, 0) = \varphi_0 + \varphi_1 + \varphi_2$，因为$1 + \varepsilon + \varepsilon^2 = 0$。所以
$$ D = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \qquad C = D^{\mathsf T}D = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}, $$
其中$\det C = 4$。每个$P_j$的维数为$2 + 1 + 1 = 4$，且$3 \cdot 4 = 12$。

为求出它们，令$e_j = 1 + \omega^{-j}r + \omega^{-2j}r^2$。由于在$k$中$3 = 1$，有$e_j^2 = 3e_j = e_j$，$e_0 + e_1 + e_2 = 1$，且对$j \ne j'$有$e_je_{j'} = 0$，所以$k[G] = k[G]e_0 \oplus k[G]e_1 \oplus k[G]e_2$。由于$re_j = \omega^je_j$，理想$k[G]e_j$有基$ve_j$（其中$v \in V_4$），所以它的维数是$4$。映射$\phi: k[G]e_j \to S_i$满足$\phi(e_j) = e_j\phi(e_j)$，它属于$e_jS_i$。元素$e_j$在$S_i$上的作用为$1 + \omega^{i-j} + \omega^{2(i-j)}$，当$i = j$时它是$1$，否则为$0$。所以$S_j$是$k[G]e_j$的唯一单商。由 A6，@thm:flen-krull-schmidt，$k[G]e_j$是某些$P_i$的和，因此它们全都是$P_j$。比较维数，$k[G]e_j \cong P_j$。它的因子是$S_j$（两次）和另外两个（各一次）。
:::

::: solution exr:modr-cauchy-binet
设$D$为$r \times l$矩阵，且$r \ge l$。柯西-比奈公式给出$\det D^{\mathsf T}D = \sum_K (\det D_K)^2$，其中$K$取遍所有含$l$行的集合，$D_K$是由这些行组成的方阵。

对于$p = 2$时的$S_4$，行为$r_1 = r_2 = (1, 0)$、$r_3 = (0, 1)$和$r_4 = r_5 = (1, 1)$。配对$\{1, 2\}$和$\{4, 5\}$的余子式为$0$。配对$\{i, 3\}$和$\{i, j\}$，其中$i \in \{1, 2\}$，$j \in \{4, 5\}$，得到$1$，共六对。配对$\{3, 4\}$和$\{3, 5\}$得到$-1$。所以$\det C = 6 + 2 = 8$。

对于$S_3$在$p = 3$时，行是$(1, 0)$、$(0, 1)$、$(1, 1)$。三个余子式为$1$、$1$和$-1$，所以$\det C = 3$。
:::

::: solution exr:modr-reciprocity
1. 模$P_j$是$k[G]$的直和项，且$\operatorname{Hom}_{k[G]}(k[G], M) \cong M$在$M$中正合。所以$M \mapsto \operatorname{Hom}_{k[G]}(P_j, M)$正合，其维数沿$M$的合成列相加。由于$J$在$S_i$上作用为$0$，映射$P_j \to S_i$消去$JP_j$。所以由代数闭域$k$上的舒尔引理，$\operatorname{Hom}(P_j, S_i) \cong \operatorname{Hom}(S_j, S_i)$，当$i = j$时其维数为$1$，否则为$0$。相加即得结论。
2. 设$\bar\chi$是$\chi$的一个约化。由步骤1可知，$\dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi) = d_{\chi j}$。因此，$\langle \Phi_j, \chi \rangle = d_{\chi j}$。不可约特征是类函数（@thm:chor-basis）的正交归一基，所以$\Phi_j = \sum_\chi \langle \Phi_j, \chi \rangle\chi = \sum_\chi d_{\chi j}\chi$。
3. $P_j$的提升是$R$上的表示，其约化为$P_j$。由@prop:modr-reduction-character知，在$p$-正则元素上有$\varphi_{P_j} = \Phi_j$。$P_j$的因子给出$\varphi_{P_j} = \sum_i c_{ij}\varphi_i$。由步骤2及$D$的定义，在$p$-正则元素上
$$ \Phi_j = \sum_\chi d_{\chi j}\chi = \sum_\chi d_{\chi j}\sum_i d_{\chi i}\varphi_i = \sum_i (D^{\mathsf T}D)_{ij}\varphi_i . $$
由@thm:modr-brauer-basis可知$\varphi_i$线性无关，因此$c_{ij} = (D^{\mathsf T}D)_{ij}$。
:::

::: solution exr:modr-brauer-nesbitt
1. 令$g$通过$\rho(g)$作用在$S$上。由于$g_{p'}$是$p$-正则的，如同@sec:modr-brauer中那样，$\rho(g_{p'})$可对角化。由于$g_p$与$g_{p'}$交换，$\rho(g_p)$将$\rho(g_{p'})$的每个特征空间$S_\lambda$映到自身。若$g_p$的阶为$p^b$，则$(\rho(g_p) - 1)^{p^b} = \rho(g_p)^{p^b} - 1 = 0$。所以$\rho(g_p)$在$S_\lambda$上的特征值都是$1$，其迹为$\dim S_\lambda$。在$S_\lambda$上，$\rho(g) = \lambda\rho(g_p)$，所以$\operatorname{tr}_S(g) = \sum_\lambda \lambda\dim S_\lambda = \operatorname{tr}_S(g_{p'})$。
2. 对于$p$-正则的$g$，$\varphi_j(g) = \sum_i \iota(\lambda_i)$，所以$\theta(\varphi_j(g)) = \sum_i \lambda_i = \operatorname{tr}_{S_j}(g)$。将$\theta$应用于$\sum_j c_j\varphi_j(g) = 0$。这给出$\sum_j \theta(c_j)\operatorname{tr}_{S_j}(g) = 0$，对$p$-正则的$g$成立，由步骤1从而对所有$g$成立。由线性性，对所有$a \in k[G]$有$\sum_j \theta(c_j)\operatorname{tr}_{S_j}(a) = 0$。由@cor:artw-closed，$k[G]/J \cong \prod_i \operatorname{End}_k(S_i)$。所以存在某个$a$，它在$S_j$上作用为秩$1$、迹$1$的矩阵，在其他$S_i$上作用为$0$。由此推出$\theta(c_j) = 0$。
3. $\varphi_j$的值属于$\mathbb{Z}[\zeta]$。假设它们在$\mathbb{C}$上线性相关。由于高斯消元保持在$\mathbb{Q}(\zeta)$中，这些值所成矩阵的秩在$\mathbb{Q}(\zeta)$上与在$\mathbb{C}$上相同。所以存在系数在$\mathbb{Q}(\zeta)$中的关系，且不全为$0$。消去分母得到系数在$c_j \in \mathbb{Z}[\zeta] \subseteq R$中的关系。将每个非零的$c_j$写成$u_j\pi^{e_j}$，令$e$为最小的$e_j$，并将该关系除以$\pi^e$。新系数属于$R$，其中一个为单位$u_j$，且$\theta(u_j) \ne 0$。这与步骤2矛盾。所以$\varphi_j$线性无关。若$V$中含有$m_j$重因子$S_j$，则$\varphi_V = \sum_j m_j\varphi_j$，且由线性无关性可从$\varphi_V$恢复$m_j$。
:::

::: solution exr:modr-specht
`examples/A8/modular/modular_test.go`中的测试`TestS4`和`TestS5`用`Specht`和`Decompose`完成了这一点。对于$S_4$，它们给出@prop:modr-small和@sec:modr-cartan的矩阵，其中$p = 2$处为$\det C = 8$，$p = 3$处为$3$。

对于$S_5$，取分区$5$、$1^5$、$4\,1$、$2\,1^3$、$3\,2$、$2^2\,1$和$3\,1^2$的 Specht 模，次数为$1, 1, 4, 4, 5, 5, 6$。在$p = 2$处有$3$个单模，维数为$1, 4, 4$，且
$$ D_{S_5, 2} = \begin{pmatrix} 1 & 1 & 0 & 0 & 1 & 1 & 2 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 1 \end{pmatrix}^{\mathsf T}, \qquad C = \begin{pmatrix} 8 & 0 & 4 \\ 0 & 2 & 0 \\ 4 & 0 & 3 \end{pmatrix}, $$
其中$\det C = 2(24 - 16) = 16$。两个次数为$5$的模的因子为$1$和第二个维数为$4$的模，次数为$6$的模的因子为$1, 1$和该模。

在$p = 3$处有$5$个单模，维数为$1, 1, 4, 4, 6$。次数为$1$、$4$和$6$的 Specht 模仍为单模。$3\,2$模的因子为$\operatorname{sgn}$和$4\,1$的约化，$2^2\,1$模的因子为$1$和$2\,1^3$的约化。所以
$$ C_{S_5, 3} = \begin{pmatrix} 2 & 0 & 0 & 1 & 0 \\ 0 & 2 & 1 & 0 & 0 \\ 0 & 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{pmatrix}, \qquad \det C = 3 \cdot 3 \cdot 1 = 9 . $$
次数为$6$的特征的亏格为零，正如@thm:modr-defect-zero所预言的，因为$3 \mid 6$。
:::

::: solution exr:modr-frobenius-lean
```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) : (p : ZMod p) = 0 :=
  ZMod.natCast_self p
```
前两个证明用到`add_pow_char`，它需要`CharP R p`和素数$p$。对于`ZMod p`，Lean 自己找到了`CharP (ZMod p) p`。第三个是`ZMod.natCast_self`，它对任意$p$都成立，不论是否为素数。
:::
