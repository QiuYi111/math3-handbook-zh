---
title: 答案与解法
---

## 自测

::: answer chk:exto-opening
1. 在$\mathbb{Z}/5$上，乘以$6$是恒等映射，所以它的核是$0$。由于$\operatorname{Hom}(\mathbb{Z}/5, \mathbb{Z}/6) = 0$，它的余核也是$0$。
2. 在$\mathbb{Z}/6$上，乘以$6$是$0$，所以核有$6$个元素。$\operatorname{Hom}(\mathbb{Z}/6, \mathbb{Z}/6)$的全部$6$个元素都丢失了。当$g = 1$时，群$E$由满足$y \equiv a$的$(y, a)$对$6$取模组成，所以$E \cong \mathbb{Z}$。
:::

::: answer chk:exto-tor
1. 它是${}_{12}(\mathbb{Z}/8) \oplus {}_{12}\mathbb{Z} \cong \mathbb{Z}/4$。
2. 对$0 \to I \to R \to R/I \to 0$和$N = R/J$使用@eq:exto-tor-long-first。该群是$I \otimes_R R/J = I/IJ \to R/J$的核，也就是$(I \cap J)/IJ$。
3. $M$在次数$0$是$M$的一个平坦分解。使用@thm:exto-tor-balance。
:::

::: answer chk:exto-ext
1. 第一个群是$(\mathbb{Z}/18)/12(\mathbb{Z}/18) \cong \mathbb{Z}/6$，第二个是$\mathbb{Z}/6 \oplus \mathbb{Z}/18$。
2. 对一切$i \geq 0$，第一个群都是$\mathbb{Z}/2$，因为@ex:exto-tor-z4的分解中，$\operatorname{Hom}(P, \mathbb{Z}/2)$的所有映射都是$0$。对于第二个，$\operatorname{Hom}(P, \mathbb{Z}/4)$是$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \cdots$，至多差符号。因此，当$i = 0$时该群是$\mathbb{Z}/2$，当$i > 0$时该群是$0$。
3. 可除群是内射的（@thm:injf-pid-divisible）。它等于自身的分解。
:::

::: answer chk:exto-extensions
1. 共有$\gcd(6, 4) = 2$个类。对于$k = 0$，群是$\mathbb{Z}/6 \oplus \mathbb{Z}/4$。对于$k = 1$，有$\gcd(6, 4, 1) = 1$，所以群是$\mathbb{Z}/24$。
2. 这个类是$2$。该扩张是类$\pm 1 \in \operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}) = \mathbb{Z}/6$沿$g$的拉回。在$g$的分解上，$3$在$0$次提升，在$1$次提升为$2$，因为$3 \cdot 4 = 6 \cdot 2$。因此$g^\ast$把$1$映到$2$。
3. 因为$\operatorname{Ext}^1(A, B) = 0$，以$B$为核的每个扩张都分裂，且$E \cong A \oplus B$。
:::

::: answer chk:exto-yoneda
1. 由正合性，$B \to X_1$是到零映射的核（即$X_1$）的同构，而$X_0 \to A$也是同构。$A$的恒等映射提升到$X_0$，所以第一个连接态射把它映为$0$，且$c(X) = 0$。
2. 因为$\operatorname{Ext}_{\mathbb{Z}}^2(A, B) = 0$，所以只有一个类。
3. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$。如@ex:exto-algebras中那样，增广$P_2 \to \mathbb{Z}/2$是提升的一部分，它不是一个余边界，因为$\operatorname{Hom}(P, \mathbb{Z}/2)$的所有微分都是$0$。
:::

::: answer chk:exto-koszul
1. 在$e_1, e_2, e_3$和$e_{12}, e_{13}, e_{23}$这组基下，矩阵是
$$ \begin{pmatrix} a & b & c \end{pmatrix}, \qquad \begin{pmatrix} -b & -c & 0 \\ a & 0 & -c \\ 0 & a & b \end{pmatrix}, \qquad \begin{pmatrix} c \\ -b \\ a \end{pmatrix} . $$
2. 由$H_0 = \mathbb{Z}/2$和$H_1 = \{0, 2\} \cong \mathbb{Z}/2$，所以$2$在$\mathbb{Z}/4$上不是正则元。
3. $1 = \sum_i a_ix_i$每个$x_i$在同调上起$0$的作用，因此$1$起$0$的作用。
:::

::: answer chk:exto-global
1. 它们是$2$、$0$和$1$。
2. $k[x, y]/(x)$有分解$S \xrightarrow{x} S$。它不是投射模，因为$x$把它化为零，而$S$没有零因子。
3. 一个关于$k[x]/(x^2)$的模是关于$k[x]$的模，并且它有一个长度为$1$的自由解析。但是，这个解析的项$k[x]$不是关于$k[x]/(x^2)$的模。
:::

::: answer chk:exto-hilbert
1. 它是$0 \to S(-a) \xrightarrow{f} S$，其级数为$(1 - u^a)/(1 - u)^n$。
2. 因为$\beta_{ii} = \binom{3}{i}$，所以$1, 3, 3, 1$，其余全为$0$。
3. $\beta_{00} = 1$，$\beta_{12} = 3$和$\beta_{23} = 2$。
:::

::: answer chk:exto-kunneth
1. $H_n(C \otimes \mathbb{Z}/2) = \mathbb{Z}/2$对应$n = 0, 1, 2$，其中最后一个是$\operatorname{Tor}_1(\mathbb{Z}/2, \mathbb{Z}/2)$。在上同调中，它们是$H^0 = \mathbb{Z}$、$H^1 = 0$和$H^2 = \operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}) = \mathbb{Z}/2$。其余所有群都是$0$。
2. 它是$0$，因为$\mathbb{Z}/3$和$\mathbb{Z}/5$的张量积及$\operatorname{Tor}_1$都是$0$。
3. 平模的子模是平的，投射模的子模是投射的。所以$B$和$Z$是平坦的或投射的，并给出$H(C)$的一个长度为$1$的分解。
:::

## 练习题

::: solution exr:exto-table
使用@prop:exto-tor-z和@eq:exto-ext-cyclic。对于$(\mathbb{Z}/12, \mathbb{Z}/18)$，群$\operatorname{Tor}_0$、$\operatorname{Tor}_1$、$\operatorname{Ext}^0$和$\operatorname{Ext}^1$都同构于$\mathbb{Z}/6$。对于$(\mathbb{Z}/12, \mathbb{Z})$，我们有$\operatorname{Tor}_0 = \mathbb{Z}/12$、$\operatorname{Tor}_1 = 0$、$\operatorname{Ext}^0 = 0$和$\operatorname{Ext}^1 = \mathbb{Z}/12$。对于$(\mathbb{Z}, \mathbb{Z}/12)$，我们有$\operatorname{Tor}_0 = \operatorname{Ext}^0 = \mathbb{Z}/12$。其余所有群都是$0$。
:::

::: solution exr:exto-sums
设$Q \to N$为投射分解。则$M \otimes_R Q \cong \bigoplus_a (M_a \otimes_R Q)$作为复形成立（@prop:tnsm-direct-sums）。复形直和的核与像仍是直和，所以同调保持直和。取$M = R$时，该复形为$Q$，其中当$i > 0$时，$\operatorname{Tor}_0 = N$且$\operatorname{Tor}_i = 0$。因此，对以$J$为基的自由模，$\bigoplus_J N$在次数$0$处，$0$在其他次数处。
:::

::: solution exr:exto-koszul-two
该复形为$S \to S^2 \to S$，其中$d(e_{12}) = xe_2 - ye_1$、$d(e_1) = x$且$d(e_2) = y$。所以$d^2(e_{12}) = xy - yx = 0$。

设$M = S/(xy)$。则$H_0 = M/(x, y)M = k$。满足$xm = ym = 0$的元素$m$是$0$：若$xf$和$yf$属于$(xy)$，则$y \mid f$且$x \mid f$。所以$H_2 = 0$。由@cor:exto-koszul-tor得$H_1 = \operatorname{Tor}_1^S(k, M)$，而$M$的分解$S \xrightarrow{xy} S$给出$k$。一个循环是$ye_1$，因为$d(ye_1) = xy = 0$在$M$中。它不是边界：边界的元素是$c(xe_2 - ye_1)$，而$c$的常数项会是$-1$，从而得到$cxe_2 \neq 0$。另外，$xe_2$也是循环，属于同一个类。
:::

::: solution exr:exto-free-quotient
$\mathbb{Z}$是投射的，所以$\operatorname{Ext}^1(\mathbb{Z}, B) = 0$。所有扩张都分裂。$\mathbb{Z}/m$被$B$扩张的类构成$B/mB$的元素。所以$m$类对应$B = \mathbb{Z}$，一类对应$B = \mathbb{Q}$，$m$类对应$B = \mathbb{Z}/m$。
:::

::: solution exr:exto-filtered
设$P \to M$为平坦分解，并设$N$为模$N_\lambda$的滤过余极限。张量积保持余极限，所以$P \otimes_R N$是复形$P \otimes_R N_\lambda$的滤过余极限。由@prop:lexh-filtered，同调保持滤过余极限。所以由@thm:exto-tor-balance，$\operatorname{Tor}_i^R(M, N)$是群$\operatorname{Tor}_i^R(M, N_\lambda)$的余极限。若所有$N_\lambda$都是平坦的，则对所有$M$都有$\operatorname{Tor}_1^R(M, N) = 0$，且由@thm:exto-flat，$N$是平坦的。
:::

::: solution exr:exto-four
由@ex:exto-cyclic，$k$的群为$\mathbb{Z}/g \oplus \mathbb{Z}/(mn/g)$，其中$g = \gcd(m, n, k)$。

1. 共有两类。对$k = 0$，得到$\mathbb{Z}/2 \oplus \mathbb{Z}/4$；对$k = 1$，得到$\mathbb{Z}/8$。
2. 共有四类，且$\operatorname{Ext}^1 \cong \mathbb{Z}/4$。对$k = 0$，群是$\mathbb{Z}/4 \oplus \mathbb{Z}/4$；对$k = 1$和$k = 3$，群是$\mathbb{Z}/16$；对$k = 2$，群是$\mathbb{Z}/2 \oplus \mathbb{Z}/8$。类$k = 2$的阶是$2$，并且是唯一的。群为$\mathbb{Z}/16$的两个扩张之和：两类相同时为$k = 2$，不同时为$k = 0$。所以群是$\mathbb{Z}/2 \oplus \mathbb{Z}/8$或$\mathbb{Z}/4 \oplus \mathbb{Z}/4$。
:::

::: solution exr:exto-truncated
$k$的分解对所有$n \geq 0$都有$P_n = R$，奇数$n$时为$d_n = x$，偶数$n > 0$时为$d_n = x^2$。$\operatorname{Hom}(P, k)$的所有映射都是$0$，所以对每个$n \geq 0$，$\operatorname{Ext}_R^n(k, k) = k$。设$\pi_n \in \operatorname{Ext}^n$为增广$P_n = R \to k$的类，并令$\xi = \pi_1$，$\eta = \pi_2$。

恒等映射$P_{n+2} \to P_n$构成$\eta$上的态射$\tilde\eta\colon P \to P[2]$。所以$\pi_n\eta = \pi_{n+2}$，且$\eta^m = \pi_{2m}$和$\xi\eta^m = \pi_{2m+1}$。

$\xi$的提升$\tilde\xi\colon P \to P[1]$由$s_n\colon P_{n+1} \to P_n$组成，满足$s_0 = 1$和$s_{n-1}d_{n+1} = -d_ns_n$，因为$P[1]$的微分是$-d$。偶数$n$可取$s_n = 1$，奇数$n$可取$s_n = -x$：奇数$n$时两边都是$x^2$，偶数$n > 0$时两边都是$-x^2$。所以$\xi\xi$是$P_2 \xrightarrow{-x} P_1 \to k$的类，即为$0$。而$\eta\xi$是$P_3 \xrightarrow{1} P_2 \to k$的类，即为$\pi_3 = \xi\eta$。所以Ext代数以$\eta^m, \xi\eta^m$为基，满足$\xi^2 = 0$和$\xi\eta = \eta\xi$。这就是$k[\xi, \eta]/(\xi^2)$。
:::

::: solution exr:exto-order
$R$没有零因子，所以$x$在$R$上是单射。在$R/(x) = k[y, z]$上，另外两个元素的作用分别为$y$和$z$，它们构成正则序列。按另一顺序，$z(1 - x) \cdot y = z \cdot y(1 - x)$在$R/(y(1 - x))$中为$0$，而$y$在那里不是$0$。所以第二个元素不是单射，该序列不是正则序列。

两个Koszul复形同构，因为因子的顺序无关紧要。由@thm:exto-koszul-regular，正次数处的同调为$0$。次数$0$处为$R/(x, y(1 - x), z(1 - x)) = R/(x, y, z) = k$。
:::

::: solution exr:exto-product-ring
$R \times R'$上的模是直和$M \oplus M'$，由$R$-模和$R'$-模构成，由幂等元$(1, 0)$和$(0, 1)$给出。同态是一对同态。所以$M \oplus M'$是投射的当且仅当$M$和$M'$是投射的，分解也是一对分解。因此$\operatorname{pd}(M \oplus M') = \max(\operatorname{pd} M, \operatorname{pd} M')$。对所有对取上确界。
:::

::: solution exr:exto-two-quadrics
1. 多项式$q_1$和$q_3$不可约且不成比例，$S$有唯一分解。所以由$q_3f \in (q_1)$得$f \in (q_1)$，且$q_1, q_3$是正则序列。由@thm:exto-koszul-regular，分解为$0 \to S(-4) \to S(-2)^2 \to S$，且是最小分解。级数为$(1 - 2u^2 + u^4)/(1 - u)^4 = (1 + u)^2/(1 - u)^2$。
2. $(1 + u)^2/(1 - u)^2$的系数在$j = 0$时为$1$，在$j \geq 1$时为$(j + 1) + 2j + (j - 1) = 4j$。与$3j + 1$之差在$j \geq 1$时为$j - 1$。直线$y = z = 0$在$q_1$和$q_3$的零点集中，但$q_2 = xw$在其上不为$0$。一条直线上次数为$j$的单项式有$j + 1$个。它与三次曲线交于两点$(1 : 0 : 0 : 0)$和$(0 : 0 : 0 : 1)$，且$j - 1 = (j + 1) - 2$。
:::

::: solution exr:exto-yoneda-product
*第一部分.* 积是$\mathsf{K}$中的合成，且$\alpha \mapsto \tilde\alpha$是群同构。所以积对两个因子都是可加的。设$\gamma \in \operatorname{Ext}^r(C, D)$，并设$\tilde\beta\colon Q \to U[q]$是$\beta$上的、关于投射分解$U \to C$的提升。则$\tilde\beta[p]\tilde\alpha$是$\beta\alpha$上的。所以$(\gamma\beta)\alpha$和$\gamma(\beta\alpha)$都是$\gamma[p + q]\,\tilde\beta[p]\,\tilde\alpha$的类。$P$的单位元是$1_A$上的，所以$\alpha 1_A = \alpha$。元素$1_B$是增广$Q \to B$，它与$\tilde\alpha$的合成是$\alpha$。所以$1_B\alpha = \alpha$。

*第二部分.* 设$\varphi\colon P \to X$和$\psi\colon Q \to Y$为提升。则$\varphi_p\colon P_p \to B$和$\psi_q\colon Q_q \to C$，且由@lem:exto-yoneda-class得$c(X) = \varepsilon_p[\varphi_p]$和$c(Y) = \varepsilon_q[\psi_q]$。因为$\varphi_pd = 0$和$P_{p+j}$是投射的，所以存在$t_j\colon P_{p+j} \to Q_j$，满足$\varepsilon t_0 = \varphi_p$和$dt_j = t_{j-1}d$。

复形$Q[p]$的微分是$(-1)^pd$。所以映射$(-1)^{pj}t_j$构成$[\varphi_p]$上的态射$P \to Q[p]$。因此
$$ c(Y)c(X) = \varepsilon_p\varepsilon_q(-1)^{pq}[\psi_qt_q] . $$
另一边，$\varphi_0, \dots, \varphi_{p-1}, \psi_0t_0, \dots, \psi_{q-1}t_{q-1}, \psi_qt_q$是$Y \circ X$的提升。唯一新增的条件出现在连接处：映射$Y_0 \to B \to X_{p-1}$将$\psi_0t_0$送到$\varepsilon t_0 = \varphi_p$在$X_{p-1}$中的像，且这个像就是$\varphi_{p-1}d$。因此，$c(Y \circ X) = \varepsilon_{p+q}[\psi_qt_q]$。两个结果一致，因为
$$ \frac{(p + q)(p + q + 1)}{2} = \frac{p(p + 1)}{2} + \frac{q(q + 1)}{2} + pq . $$
:::

::: solution exr:exto-multiplicity
设$K$是$x$在$M$上的核。它是有限生成的。有限生成模具有有限长度，当且仅当包含其零化子的每个素理想都是极大的。若素理想$\mathfrak{p}$包含$K$的零化子，则$x \in \mathfrak{p}$且$M_{\mathfrak{p}} \neq 0$。由中山引理$(M/xM)_{\mathfrak{p}} \neq 0$，所以$\mathfrak{p}$是极大的。因此$K$具有有限长度。

设$T_n$是$x^n$在$M$上的核。$T_n$递增，所以对大$n$有$T_n = T$。乘以$x^n$得到满射$M/xM \to x^nM/x^{n+1}M$。元素$m$属于其核当且仅当$x^nm = x^{n+1}m'$，即$m \in T_n + xM$。所以核是$(T + xM)/xM \cong T/(T \cap xM)$。若$xm \in T$，则$m \in T_{n+1} = T$，所以$T \cap xM = xT$。由此可得
$$ \ell(M/x^{n+1}M) - \ell(M/x^nM) = \ell(x^nM/x^{n+1}M) = \ell(M/xM) - \ell(T/xT) . $$
所有这些长度都是有限的，由对$n$的归纳法证明。模$T$具有有限长度：每个$T_{i+1}/T_i$都经由$x^i$嵌入到$K$中。因此，$x$在$T$上的核$K$和余核$T/xT$具有相同的长度。最后，是$H_0(x; M) = M/xM$和$H_1(x; M) = K$。
:::

::: solution exr:exto-flat-sequences
1. $M \otimes_R N' \to M \otimes_R N$的核是$\operatorname{Tor}_1^R(M, N'') = 0$模去@eq:exto-tor-long的商。在长正合列$\operatorname{Tor}_2^R(M, N'') = 0 \to \operatorname{Tor}_1^R(M, N') \to \operatorname{Tor}_1^R(M, N) \to 0$中。因此，其中一个对所有$M$都是$0$，当且仅当另一个也是。
2. 设$Z^i$为余循环。由于$C$是无环的，故$0 \to Z^i \to C^i \to Z^{i+1} \to 0$正合。当$i$足够大时，有$Z^i = 0$。由递降归纳法和第1部分可知，所有$Z^i$都是平坦的，且这些序列在与$M \otimes_R -$作张量积后仍保持正合。因此$M \otimes_R C$由短正合序列组成，并且是无环的。
3. 设$R = \mathbb{Z}/4$且对所有$i \in \mathbb{Z}$，都有$C^i = R$，且微分$d = 2$。这是无环的。在与$\mathbb{Z}/2$作张量积后，所有微分都是$0$。
:::

::: solution exr:exto-p-inverted
设$F$以$e_0, e_1, \dots$为基，$F'$以$f_0, f_1, \dots$为基。序列
$$ 0 \to F' \to F \to \mathbb{Z}[1/p] \to 0, \qquad f_n \mapsto e_n - pe_{n+1}, \quad e_n \mapsto p^{-n} , $$
是正合的。第一个映射是单射，因为像的最后一个系数是原元素最后一个系数的$-p$倍。模去它的像后，$F$中的每个元素都是某个基元的整数倍$ae_N$，且$ap^{-N} = 0$仅当$a = 0$时成立。

所以$\operatorname{Ext}^1(\mathbb{Z}[1/p], \mathbb{Z})$是映射$(a_n) \mapsto (a_n - pa_{n+1})$在所有整数序列构成的群上的余核。把序列$(c_n)$映到$\sum_n p^nc_n \in \mathbb{Z}_p$模$\mathbb{Z}$。这是满射，因为每个$p$进整数都有这样的展开式。对$c_n = a_n - pa_{n+1}$，部分和是$a_0 - p^{N+1}a_{N+1}$，所以总和是$a_0 \in \mathbb{Z}$。反过来，设$\sum_n p^nc_n = a_0$是整数。那么$a_0 - c_0 - pc_1 - \dots - p^nc_n$是整数，且$\mathbb{Z}_p$中的$p^{n+1}$整除它，所以在$\mathbb{Z}$中也整除它。设$a_{n+1}$为商。那么对所有$n$，都有$c_n = a_n - pa_{n+1}$。所以核等于像，余核是$\mathbb{Z}_p/\mathbb{Z}$。
:::

::: solution exr:exto-whitehead
设 $A' \subseteq A$。由 @eq:exto-ext-long-first 和 @cor:exto-pid，映射 $\operatorname{Ext}^1(A, \mathbb{Z}) \to \operatorname{Ext}^1(A', \mathbb{Z})$ 是满射。因此 $\operatorname{Ext}^1(A', \mathbb{Z}) = 0$ 对每个子群成立。若 $A$ 中存在阶为 $n > 1$ 的元素，则 $\operatorname{Ext}^1(\mathbb{Z}/n, \mathbb{Z}) = \mathbb{Z}/n$ 将是 $0$。所以 $A$ 是无挠群，有限生成的无挠群是自由群。

对于可数$A$，答案是肯定的，这是斯坦因的一个定理。舍拉赫证明，通常的集合论公理无法决定具有$\aleph_1$个元素的群的问题[@shelah1974]。在哥德尔的公理$V = L$下，这样的群都是自由群。在马丁公理和连续统假设否定的情况下，存在一个非自由群。
:::

::: solution exr:exto-monomial
假设$(x_1 \cdots x_d)^t \in (x_1^{t+1}, \dots, x_d^{t+1})$。在$M = R/(x_2^{t+1}, \dots, x_d^{t+1})$中有$x_1^t(x_2 \cdots x_d)^t = x_1^{t+1}m$，对某个$m \in M$成立。元素$x_1$是$M$上的正则元，因为$x_2^{t+1}, \dots, x_d^{t+1}, x_1$是正则序列。所以$(x_2 \cdots x_d)^t \in x_1M$，即$(x_2 \cdots x_d)^t \in (x_1, x_2^{t+1}, \dots, x_d^{t+1})$。对$x_2$重复此步骤，依此类推。经过$d$步后得到$1 \in (x_1, \dots, x_d)$，矛盾。

大Cohen-Macaulay模是指一个不必有限生成的模$M$，满足$M \neq (x_1, \dots, x_d)M$，且$x_1, \dots, x_d$是它的正则序列。如果这些幂在$M$上以任意顺序也是正则的，就可以用$M$代替$R$；而这可以通过完备化做到。因此，大Cohen-Macaulay模的存在蕴含该猜想。Hochster对含域的环构造了这样的模。André对所有环证明了直接因子猜想（它等价于单项式猜想），并构造了混合特征下的大Cohen-Macaulay代数[@andre2018]。
:::

::: solution exr:exto-cycles
对于$p = 2$和$p = 3$，程序给出相同的数值$\beta_{ij}$。这里$\beta_{00} = 1$，其他非零数值在表中。

| $n$ | $\beta_{ij}$ |
| --- | --- |
| 3 | $\beta_{12} = 3$, $\beta_{23} = 2$ |
| 4 | $\beta_{12} = 4$, $\beta_{23} = 4$, $\beta_{34} = 1$ |
| 5 | $\beta_{12} = 5$, $\beta_{23} = 5$, $\beta_{35} = 1$ |
| 6 | $\beta_{12} = 6$, $\beta_{23} = 6$, $\beta_{24} = 3$, $\beta_{35} = 6$, $\beta_{46} = 2$ |
| 7 | $\beta_{12} = 7$, $\beta_{23} = 7$, $\beta_{24} = 7$, $\beta_{35} = 14$, $\beta_{46} = 7$, $\beta_{57} = 1$ |
| 8 | $\beta_{12} = 8$, $\beta_{23} = 8$, $\beta_{24} = 12$, $\beta_{35} = 24$, $\beta_{46} = 12$, $\beta_{58} = 1$ |

最后一个模是$S(-n)$，当$n = 4, 5, 7, 8$。对$n = 3$和$n = 6$，它是$S(-n)^2$。这表明$3$的倍数是例外。
:::

::: solution exr:exto-lean
群 `ZMod n`是循环群，Mathlib 计算有限循环群上乘以$m$的核。其余部分是`ZMod n`的大小，以及两个数的最大公约数与这两个数的阶。

```lean
import Mathlib

theorem card_ker (m n : ℕ) [NeZero n] :
    Nat.card {x : ZMod n // m • x = 0} = Nat.gcd m n := by
  have h := IsAddCyclic.card_nsmulAddMonoidHom_ker (G := ZMod n) m
  rw [Nat.card_zmod] at h
  rw [Nat.gcd_comm, ← h]
  rfl
```
:::
