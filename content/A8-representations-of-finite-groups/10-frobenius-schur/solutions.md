---
title: 答案与解法
---

## 自我检测

::: answer chk:fsi-opening
1. 符号特征标的取值是$1 \times 1$矩阵$\pm 1$，它们是实矩阵。所以它是实型。
2. $D_4$的元素是$r^k$和$r^k s$，其中$0 \le k \le 3$。由于$sr^ks = r^{-k}$，每个$(r^k s)^2 = r^k r^{-k} = 1$，并且$(r^2)^2 = 1$。所以只有$r$和$r^3$的阶是$4$。
3. 由@prop:chor-constructions，$\overline{\chi}$是$V^*$的特征标。由于$\langle \overline{\chi}, \overline{\chi} \rangle = \langle \chi, \chi \rangle = 1$，由@thm:chor-irreducibility可知它是不可约的。由于$\chi$不是实值函数，故$\overline{\chi} \ne \chi$。
:::

::: answer chk:fsi-forms
1. 矩阵$\rho(r)$和$\rho(s)$是正交矩阵，所以对$g = r, s$有$\rho(g)^{\mathsf T} I \rho(g) = I$。满足$\rho(g)^{\mathsf T}\rho(g) = I$的元素$g$构成一个子群，且$r$和$s$生成$D_4$。所以$I$是不变的。
2. 这里$g$的作用是数$\chi(g)$。它是实的单位根，所以$\chi(g) = \pm 1$且$B(gu, gv) = \chi(g)^2 uv = uv$。
3. 由@prop:fsi-self-dual，非零不变形式使$\chi$为实值。复型的特征标不是实值的。
:::

::: answer chk:fsi-indicator
1. 这里$\nu(1) = \frac{1}{|G|}\sum_g 1 = 1$。
2. 写出$\chi = \sum_s m_s\chi_s$，其中$\chi_s$不可约。指示量关于$\chi$是线性的，所以由@thm:fsi-indicator，$\nu(\chi) = \sum_s m_s\nu(\chi_s)$是整数。因此$\nu(\overline{\chi}) = \overline{\nu(\chi)} = \nu(\chi)$。
3. 和是$|G|\nu(\chi)$，且由@thm:fsi-indicator得$\nu(\chi) \in \{1, 0, -1\}$。
:::

::: answer chk:fsi-square-roots
1. $S_3$的三个特征标都有$\nu = 1$，所以$r(1) = 1 + 1 + 2 = 4$。除去$1$后，剩下$3$个阶为$2$的元素，即三个对换。
2. 设$C_4 = \langle g \rangle$。$1, g, g^2, g^3$的平方是$1, g^2, 1, g^2$，所以$r = 2, 0, 2, 0$。特征标$\chi_k(g) = i^k$有$\nu = 1, 0, 1, 0$，其中$k = 0, 1, 2, 3$，因为$\chi_0$和$\chi_2$取实值，而$\chi_1$和$\chi_3$不取实值。于是$\chi_0 + \chi_2$取值$2, 0, 2, 0$，正如定理所述。
3. 每个$x \in G$恰好是一个元素$x^2$的平方根。所以$\sum_g r(g)$把每个$x$恰好计算一次。
:::

::: answer chk:fsi-real-classes
1. $D_4$的类是$\{1\}$、$\{r^2\}$、$\{r, r^3\}$、$\{s, r^2 s\}$和$\{rs, r^3 s\}$。由于$r^{-1} = r^3$且其他元素的阶至多为$2$，每个类都包含其元素的逆元。$Q_8$的类是$\{1\}$、$\{-1\}$、$\{\pm i\}$、$\{\pm j\}$和$\{\pm k\}$，以及$i^{-1} = -i$、$j^{-1} = -j$、$k^{-1} = -k$。
2. 设$C_6 = \langle g \rangle$。它是阿贝尔群，所以$g^k$的类是实类当且仅当$g^{2k} = 1$，即对$k = 0$和$k = 3$成立。特征标$\chi_m(g) = e^{2\pi i m/6}$是实值的当且仅当$e^{2\pi i m/6} = \pm 1$，即对$m = 0$和$m = 3$成立。两者各有@prop:fsi-real-count所述的这么多个。
3. $15$的阶是奇数，所以由@cor:fsi-odd-order可知只有一个，即平凡特征标。
:::

::: answer chk:fsi-real-algebra
1. $C_4$的特征标$\chi_0$和$\chi_2$是实型，$\chi_1$、$\chi_3 = \overline{\chi_1}$构成一对复型。所以$\mathbb{R}[C_4] \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$，且$1 + 1 + 2 = 4$。
2. 因子$M_{\chi_s(1)}(\mathbb{R})$的实维数是$\chi_s(1)^2$。因子$M_{\psi_t(1)/2}(\mathbb{H})$的实维数是$4(\psi_t(1)/2)^2 = \psi_t(1)^2$。因子$M_{\theta_u(1)}(\mathbb{C})$的实维数是$2\theta_u(1)^2 = \theta_u(1)^2 + \overline{\theta_u}(1)^2$。所以对不可约$\chi$求和，总和是$\sum_\chi \chi(1)^2$，由@thm:msk-regular等于$|G|$。
3. 四个线性特征标是实型，所以它们有$m_{\mathbb{R}} = 1$。特征标$\psi$是四元数型，所以$m_{\mathbb{R}}(\psi) = 2$。
:::

## 练习题

::: solution exr:fsi-cyclic-three
设 $C_3 = \langle g \rangle$。$1, g, g^2$的平方是 $1, g^2, g$。所以
$$ \nu(\chi) = \tfrac{1}{3}\bigl(\chi(1) + \chi(g^2) + \chi(g)\bigr) . $$
这是平凡特征标的$1$。对$\chi_1$它是$\frac{1}{3}(1 + \omega^2 + \omega) = 0$，对$\chi_2$它是$\frac{1}{3}(1 + \omega^4 + \omega^2) = \frac{1}{3}(1 + \omega + \omega^2) = 0$。所以类型是实型、复型和复型。
:::

::: solution exr:fsi-s4-involutions
满足$\sigma^2 = 1$的置换是不相交对换的乘积。没有对换的有$1$个，有一个对换的有$\binom{4}{2} = 6$个，有两个对换的有$3$个。所以一共有$10$个。$4$的分拆分别给出$f^{(4)} = 1$、$f^{(3, 1)} = 3$、$f^{(2, 2)} = 2$、$f^{(2, 1, 1)} = 3$和$f^{(1^4)} = 1$，总和为$10$。$S_4$的次数是$1, 1, 2, 3, 3$（@sec:ctab-small），总和为$10$。这与@cor:fsi-symmetric-involutions和@thm:fsi-square-roots一致，因为五个特征标都有$\nu = 1$。
:::

::: solution exr:fsi-s3-plane
设$\chi$是次数为$2$的特征，它在$1$、$(1\ 2)$和$(1\ 2\ 3)$类上的值分别为$2, 0, -1$。由@sec:fsi-indicator的公式，$\nu(\chi) = \frac{1}{6}(4 \cdot 2 + 2 \cdot (-1)) = 1$，因此$\chi$是实型的。

第二种方法，让$S_3$作用于顶点为$e^{2\pi i k/3}$的三角形在$\mathbb{R}^2 = \mathbb{C}$中。旋转$R$作用于@sec:fsi-opening，反射$\operatorname{diag}(1, -1)$交换顶点，它们生成一个由$6$个实矩阵组成的群，该群作用于顶点的方式为$S_3$。迹值在$1$处为$2$，在三个反射处为$0$，在两个旋转处为$2\cos(2\pi/3) = -1$。这是$\chi$，因此存在一组实矩阵作为基。
:::

::: solution exr:fsi-a4-three
在$1$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$和$(1\ 3\ 2)$类上，特征为$\psi = 3, -1, 0, 0$。由@sec:fsi-indicator的公式，$\nu(\psi) = \frac{1}{12}(4 \cdot 3 + 4 \cdot 0 + 4 \cdot 0) = 1$。

第二种方法，取顶点为$v_1 = (1, 1, 1)$、$v_2 = (1, -1, -1)$、$v_3 = (-1, 1, -1)$和$v_4 = (-1, -1, 1)$的正四面体。矩阵$\operatorname{diag}(1, -1, -1)$把$v_1, v_2, v_3, v_4$映射到$v_2, v_1, v_4, v_3$，因此它的作用是$(1\ 2)(3\ 4)$。矩阵$P$满足$P(x, y, z) = (z, x, y)$，它固定$v_1$，并把$v_2, v_3, v_4$映射到$v_3, v_4, v_2$，因此它的作用是$(2\ 3\ 4)$。这两个置换生成$A_4$。这些顶点张成$\mathbb{R}^3$，因此矩阵由它在这些顶点上的作用决定。所以，由这两个矩阵生成的矩阵群同构于$A_4$，其逆映射是$A_4$的一个实矩阵表示。该表示的特征在$1$处为$3$，在$(1\ 2)(3\ 4)$处为$\operatorname{tr}\operatorname{diag}(1, -1, -1) = -1$，在$3$-循环处为$\operatorname{tr} P = 0$。这是$\psi$，因此$\psi$是实型的。
:::

::: solution exr:fsi-self-dual-matrices
由$\rho(g)^{\mathsf T}\rho(g^{-1})^{\mathsf T} = (\rho(g^{-1})\rho(g))^{\mathsf T} = I$，得$(\rho(g)^{\mathsf T})^{-1} = \rho^*(g)$。因此$\rho(g)^{\mathsf T}M\rho(g) = M$成立当且仅当$M\rho(g) = \rho^*(g)M$成立。

在对偶基$V^*$下，元素$g$的作用为$(gf)(v) = f(g^{-1}v)$，其矩阵为$\rho(g^{-1})^{\mathsf T} = \rho^*(g)$。因此矩阵$M$若对所有$g$满足$M\rho(g) = \rho^*(g)M$，它们就是交错映射$V \to V^*$。$V^*$的特征$\overline{\chi}$的范数为$1$，因此$V^*$不可约（@thm:chor-irreducibility）。若$V$有非零不变形式，则其矩阵是非零交错映射，由 Schur 引理（A6，@thm:ssm-schur）可知它可逆，因此$V \cong V^*$。若$V \cong V^*$，则可逆交错矩阵$M$就是某个非零不变形式的矩阵。
:::

::: solution exr:fsi-form-matrices
转置 $\rho(g)^{\mathsf T}M\rho(g) = M$ 得到 $\rho(g)^{\mathsf T}M^{\mathsf T}\rho(g) = M^{\mathsf T}$。如同 @exr:fsi-self-dual-matrices 中所示，这两个方程表示 $M\rho(g) = \rho^*(g)M$ 和 $M^{\mathsf T}\rho(g) = \rho^*(g)M^{\mathsf T}$。由第一个方程得 $M^{-1}\rho^*(g) = \rho(g)M^{-1}$。所以
$$ M^{-1}M^{\mathsf T}\rho(g) = M^{-1}\rho^*(g)M^{\mathsf T} = \rho(g)M^{-1}M^{\mathsf T} . $$
因此$C = M^{-1}M^{\mathsf T}$与每个$\rho(g)$都可交换，且由 A6 的@prop:ssm-schur-closed可知$C = cI$。于是$M^{\mathsf T} = cM$。再转置一次得$M = cM^{\mathsf T} = c^2 M$。由于$M \ne 0$，$c = \pm 1$，因此$M$是对称的或反对称的，正如@prop:fsi-form-type所述。
:::

::: solution exr:fsi-odd-squares
设$|G| = m$，其中$m$为奇数。对每个$x \in G$，有$x^m = 1$，因此$x = x^{m + 1} = (x^2)^{(m + 1)/2}$。所以$x$由$x^2$确定，映射$x \mapsto x^2$是单射。由于$G$有限，它是双射。所以
$$ \nu(\chi) = \frac{1}{|G|}\sum_{x \in G}\chi(x^2) = \frac{1}{|G|}\sum_{g \in G}\chi(g) = \langle \chi, 1 \rangle . $$
对不可约的$\chi \ne 1$，由@thm:chor-orthogonality可知它$0$，因此由@thm:fsi-indicator知$\chi$是复型的。特别地，它不是实值的。
:::

::: solution exr:fsi-q8-alternating
元素$\pm 1$的平方是$1$，六个元素$\pm i$、$\pm j$、$\pm k$的平方是$-1$。由$\psi(1) = 2$和$\psi(-1) = -2$,
$$ \nu(\psi) = \tfrac{1}{8}\bigl(2 \cdot 2 + 6 \cdot (-2)\bigr) = -1 . $$
设 $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$。对于 $g = i$，矩阵 $\sigma(i)^{\mathsf T}M\sigma(i)$ 的行是 $(-a, b)$ 和 $(c, -d)$。因此在 $i$ 下的不变性给出 $a = d = 0$。对于 $g = j$，结合 $a = d = 0$，矩阵 $\sigma(j)^{\mathsf T}M\sigma(j)$ 的行是 $(0, -c)$ 和 $(-b, 0)$。因此在 $j$ 下的不变性给出 $c = -b$。形式 $i$ 和 $j$ 保持的性质，也被它们生成的群 $Q_8$ 保持。因此，不变形式是 $b\,\delta$ 的倍数 $\delta$，其矩阵的行是 $(0, 1)$ 和 $(-1, 0)$。它们是交替的，正如 @thm:fsi-indicator 所预测的。
:::

::: solution exr:fsi-a5
$(1\ 2)(3\ 4)$中元素的平方是$1$。$(1\ 2\ 3)$的平方是$(1\ 3\ 2)$，它与自身同类。$g = (1\ 2\ 3\ 4\ 5)$的平方是$(1\ 3\ 5\ 2\ 4)$，$g^2$的平方是$g^4 = g^{-1}$，它与$g$共轭，因为$g$在@thm:ctab-a5中的列是实数（@sec:fsi-real-classes）。所以平方把两个$5$-循环类互换。结合各类大小$1, 15, 20, 12, 12$，
$$ \nu(\chi) = \tfrac{1}{60}\bigl(16\chi(1) + 20\chi((1\ 2\ 3)) + 12\chi(g) + 12\chi(g^2)\bigr) . $$
对五行分别得到$\frac{1}{60}(16 + 20 + 24) = 1$、$\frac{1}{60}(48 + 0 + 12(\varphi + 1 - \varphi)) = 1$（两次）、$\frac{1}{60}(64 + 20 - 24) = 1$和$\frac{1}{60}(80 - 20 + 0) = 1$。因此五行都是实型的。由@thm:fsi-square-roots知$r(1) = 1 + 3 + 3 + 4 + 5 = 16$，因此$A_5$有$15$个阶为$2$的元素。这些是$(2, 2, 1)$型的元素：固定点有$5$种选法，其余四个点有$3$种配对方式。
:::

::: solution exr:fsi-young-real
设$W$是以形状$\lambda$的托氏胞为基的实向量空间，$S_n$置换这些基元素。其复化是$M^\lambda$，特征为$\xi^\lambda$。由@prop:symr-triangular，$\chi^\lambda$在$\xi^\lambda$中恰好出现一次。

由@cor:symr-rational，$\chi^\lambda$取整数值。因此@thm:chor-central-idempotents的中心幂等元$e = \frac{\chi^\lambda(1)}{n!}\sum_\sigma \chi^\lambda(\sigma^{-1})\sigma$属于$\mathbb{Q}[S_n] \subseteq \mathbb{R}[S_n]$。设$U = eW$。它是实子空间，且$S_n$映射它到自身，因为$e$是中心元。映射$e$由实矩阵给出，因此$e$在$M^\lambda$上的像是$U$的复张成，且$U_{\mathbb{C}} = eM^\lambda$。由@thm:chor-central-idempotents，$eM^\lambda$是$M^\lambda$中特征为$\chi^\lambda$的不可约子表示之和，且只有一个。因此$U$是特征为$\chi^\lambda$的表示的实形式，且$\chi^\lambda$是实型的。
:::

::: solution exr:fsi-every-table
测验`TestBook`在`examples/A8/indicator/indicator_test.go`中为书中的每个群建模，用@alg:ctab-dixon计算其表、用@alg:fsi-indicator计算指标，并运行@alg:fsi-count-roots。它还检验$\nu = 0$恰好在非实的行上成立，且实行的个数等于实类的个数。所有检验均通过。排序后的指标如下。

| 群 | $\nu$ |
|---|---|
| $C_6$ | $0, 0, 0, 0, 1, 1$ |
| $S_3$，$D_4$，$S_4$，$A_5$，$S_5$ | 全都为$1$ |
| $Q_8$ | $-1, 1, 1, 1, 1$ |
| $A_4$ | $0, 0, 1, 1$ |
| $F_{20}$ | $0, 0, 1, 1, 1$ |
| $\mathrm{SL}_2(\mathbb{F}_3)$ | $-1, 0, 0, 0, 0, 1, 1$ |
| $\mathrm{GL}_2(\mathbb{F}_3)$ | $0, 0, 1, 1, 1, 1, 1, 1$ |

只有$Q_8$和$\mathrm{SL}_2(\mathbb{F}_3)$有一行是四元数型的。$\mathrm{SL}_2(\mathbb{F}_3)$的次数为$1, 1, 1, 2, 2, 2, 3$，实型行是平凡行、一个次数为$2$的行和一个次数为$3$的行。满足$A^2 = I$的矩阵$A \in \mathrm{SL}_2(\mathbb{F}_3)$可对角化，特征值为$\pm 1$，其乘积为$1$，因此$A = \pm I$。所以$r(1) = 2$。次数为$3$的行是实型的，因为次数为奇数。由@thm:fsi-square-roots，对次数$2$的实行$\chi$有$2 = 1 + 3 + 2\nu(\chi)$，这迫使$\nu(\chi) = -1$。
:::

::: solution exr:fsi-lean-quaternion
```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 :=
  ⟨orderOf_xa i, xa_sq i⟩
```
引理`QuaternionGroup.orderOf_xa`说每个`xa i`的阶为$4$，而`QuaternionGroup.xa_sq`说`xa i ^ 2 = a n`。对$n = 2$，元素`a 2`的阶为$2$，所以它是$Q_8$中的元素$-1$。由`a 1`和`a 3`（它们是$\pm i$，平方也都是`a 2`），共得到$-1$的六个平方根，如$r(-1) = 6$在@sec:fsi-square-roots中。
:::

::: solution exr:fsi-indicator-trace
设$\Phi_A(T) = A^{\mathsf T}TA$，并设$E_{kl}$为矩阵单位。$A^{\mathsf T}E_{kl}A$的$(k, l)$位置是$A_{kk}A_{ll}$。因此$\Phi_A$的迹是$\sum_{k, l}A_{kk}A_{ll} = \operatorname{tr}(A)^2$。在对称矩阵上取基$E_{kk}$和$E_{kl} + E_{lk}$，其中$k < l$。系数$E_{kk}$在$\Phi_A(E_{kk})$中为$A_{kk}^2$，而$E_{kl} + E_{lk}$在$\Phi_A(E_{kl} + E_{lk})$中为$A_{kk}A_{ll} + A_{lk}A_{kl}$。因此迹是
$$ \sum_k A_{kk}^2 + \sum_{k < l}\bigl(A_{kk}A_{ll} + A_{kl}A_{lk}\bigr) = \tfrac{1}{2}\Bigl(\sum_{k, l}A_{kk}A_{ll} + \sum_{k, l}A_{kl}A_{lk}\Bigr) = \tfrac{1}{2}\bigl(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2)\bigr) . $$
映射$\Phi_A$保持对称矩阵和交错矩阵不变，因此在交错矩阵上其迹为$\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$。

设$P = \frac{1}{|G|}\sum_g \Phi_{\rho(g)}$。由$\Phi_{\rho(h)}\Phi_{\rho(g)} = \Phi_{\rho(g)\rho(h)} = \Phi_{\rho(gh)}$，对每个$h$有$\Phi_{\rho(h)}P = P$，于是$P^2 = P$。$P$的像是所有满足对每个$h$有$\Phi_{\rho(h)}T = T$的$T$，即不变形式的矩阵。投影的迹等于其像的维数。由$\operatorname{tr}\rho(g) = \chi(g)$和$\operatorname{tr}\rho(g)^2 = \chi(g^2)$，得到
$$ a = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 + \chi(g^2)\bigr), \qquad b = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 - \chi(g^2)\bigr) . $$
所以$a - b = \nu(\chi)$，而@thm:fsi-indicator的证明的最后三句完成了论证。
:::

::: solution exr:fsi-roots-center
每个$x$恰好有一个平方，所以$z = \sum_x x^2 = \sum_g r(g)\,g$。对$h \in G$，有$hzh^{-1} = \sum_x (hxh^{-1})^2 = z$，因为$x \mapsto hxh^{-1}$是双射。因此$z$是中心元。设$V$不可约，特征为$\chi$。则$z$在$V$上作为交错映射作用，由 A6 的@prop:ssm-schur-closed可知它是标量$c_\chi$。其迹为$\sum_x \chi(x^2) = |G|\nu(\chi)$，因此$c_\chi = |G|\nu(\chi)/\chi(1)$。

由@thm:chor-central-idempotents，$e_\chi$在$V$上作用为$1$，在其他不可约表示上作用为$0$。所以$z - \sum_\chi c_\chi e_\chi$在每个不可约表示上作用为$0$，因此在它们的和$\mathbb{C}[G]$上也是如此。作用于$1 \in \mathbb{C}[G]$，得到$z = \sum_\chi c_\chi e_\chi$。结合$e_\chi = \frac{\chi(1)}{|G|}\sum_g \chi(g^{-1})g$，$g$的系数为
$$ r(g) = \sum_\chi \frac{|G|\nu(\chi)}{\chi(1)} \cdot \frac{\chi(1)}{|G|}\chi(g^{-1}) = \sum_\chi \nu(\chi)\chi(g^{-1}) . $$
因为$x^2 = g$当且仅当$(x^{-1})^2 = g^{-1}$，所以我们有$r(g^{-1}) = r(g)$。因此$r(g) = \sum_\chi \nu(\chi)\chi(g)$。
:::

::: solution exr:fsi-real-count-trace
如果 $f$ 是一个类函数，那么 $Tf$ 也是，因为 $(hgh^{-1})^{-1} = hg^{-1}h^{-1}$。对于一个类 $C$，令 $1_C$ 为其指示函数。那么 $T1_C = 1_{C^{-1}}$，其中 $C^{-1}$ 是逆类的集合。因此 $T$ 对这个基进行置换，其迹是具有 $C^{-1} = C$ 的类的数量，即实类的数量。在基 $\operatorname{Irr}(G)$（@thm:chor-basis）中，$T\chi = \overline{\chi}$ 由 @prop:chor-basic 给出，而 $\overline{\chi}$ 再次是不可约的。因此 $T$ 也对这个基进行置换，其迹是实值 $\chi$ 的数量。迹与基无关。
:::

::: solution exr:fsi-quaternionic-even
1. 由@thm:fsi-real-realizable，$V$是除环$\mathbb{H}$上的左模。除环上的有限维模有基，因此$V \cong \mathbb{H}^m$，且$\dim_{\mathbb{R}} V = 4m$。所以$n = \dim_{\mathbb{C}} V = 2m$。第二种方法如下：$\chi$是实值的，因此由@prop:fsi-self-dual，$V$具有非零不变双线性型。由@thm:fsi-real-realizable，它不是对称的，所以由@prop:fsi-form-type，它是交替且非退化的。因此它的秩为$n$，并且由A2，$n$是偶数，故@thm:form-symplectic-basis。
2. 设 $E = \operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}})$。它包含标量 $i$ 和映射 $J$，后者属于 @thm:fsi-real-realizable，且为实线性映射，并与 $G$ 交换。因此，它包含 $1$、$i$、$J$、$iJ$的张成空间，包含 $\mathbb{H}$ 的一个复本。在 $V$ 的复基底 $e_1, \dots, e_n$ 中，取其实基底 $e_1, \dots, e_n, ie_1, \dots, ie_n$（属于 $V_{\mathbb{R}}$）。复矩阵 $X + iY$ 变为具有块 $X, -Y$ 和 $Y, X$ 的实矩阵，其迹为 $2\operatorname{tr} X = 2\operatorname{Re}\operatorname{tr}(X + iY)$。所以 $V_{\mathbb{R}}$ 的特征为 $2\operatorname{Re}\chi = 2\chi$，且 $(V_{\mathbb{R}})_{\mathbb{C}} \cong V \oplus V$。由 @eq:fsi-hom-complex、$\mathbb{C} \otimes E \cong M_2(\mathbb{C})$，得 $\dim_{\mathbb{R}} E = 4$ 和 $E \cong \mathbb{H}$。

   如果$V_{\mathbb{R}}$不是单的，那么由@thm:msk-maschke，它就会是$U \oplus U'$，其中$U, U' \ne 0$。沿$U'$投影到$U$上，得到幂等元$e \in E$，满足$e \ne 0, 1$。但$e(e - 1) = 0$，而除环没有零因子。所以$V_{\mathbb{R}}$是单的。
:::

::: solution exr:fsi-frobenius-schur1906
对于一个酉矩阵，$g$，$g^{-1} = g^* = \overline{g}^{\mathsf T}$，所以$(g^{\mathsf T})^{-1} = \overline{g}$。因此$g^{\mathsf T}Sg = S$等于$Sg = \overline{g}S$，其共轭为$\overline{S}\,\overline{g} = g\overline{S}$。

1. 由于$S^{\mathsf T} = S$，我们有$S^* = \overline{S}$，和$H^* = S^*\overline{S}^{\,*} = \overline{S}S = H$。对于$v \ne 0$，$v^*Hv = v^*S^*Sv = \lVert Sv \rVert^2 > 0$，因为$S$是可逆的。接下来$Hg = \overline{S}Sg = \overline{S}\,\overline{g}S = g\overline{S}S = gH$。最后$SH = S\overline{S}S = \overline{H}S$。
2. 由谱定理，$H$的特征值都为正。存在一个系数为实数的多项式$p$，它在每个特征值$\lambda$处满足$p(\lambda) = \lambda^{-1/2}$，且$K = H^{-1/2} = p(H)$是埃尔米特且正定的。于是$K$与$G$交换，由$SH = \overline{H}S$得到$SK = Sp(H) = p(\overline{H})S = \overline{K}S$。所以$S_1 = SK$满足$S_1^{\mathsf T} = K^{\mathsf T}S = \overline{K}S = SK = S_1$，且$g^{\mathsf T}S_1g = g^{\mathsf T}SgK = S_1$。此外$\overline{S_1}S_1 = \overline{S}\,\overline{K}SK = \overline{S}SK^2 = HH^{-1} = I$。
3. 设$U$是对称酉矩阵，并写成$U = X + iY$，其中$X$和$Y$是实矩阵。它们是对称的，因为$U$是对称的。由$I = U^*U = (X - iY)(X + iY) = X^2 + Y^2 + i(XY - YX)$得到$XY = YX$。由谱定理，$\mathbb{R}^n$是$X$的特征空间的直和。由于$Y$与$X$交换，它把每个特征空间映到自身，而在每个特征空间上对$Y$使用谱定理，得到实正交矩阵$O$，使得$O^{\mathsf T}XO$和$O^{\mathsf T}YO$是对角的。于是$U = ODO^{\mathsf T}$，其中$D$是对角酉矩阵，其元素为$e^{i\theta_k}$。令$D^{1/2} = \operatorname{diag}(e^{i\theta_k/2})$和$W = D^{1/2}O^{\mathsf T}$。则$W$是酉矩阵，且$W^{\mathsf T}W = OD^{1/2}D^{1/2}O^{\mathsf T} = U$。
4. 写出$S_1 = W^{\mathsf T}W$和$g' = WgW^{-1}$，一个幺正矩阵。然后
$$ g'^{\mathsf T}g' = (W^{\mathsf T})^{-1}g^{\mathsf T}W^{\mathsf T}WgW^{-1} = (W^{\mathsf T})^{-1}S_1W^{-1} = I . $$
所以$g'^{\mathsf T} = g'^{-1} = g'^*$，这意味着$\overline{g'} = g'$。所以$g'$是实数且正交的。

这是@thm:fsi-real-realizable第1部分的第二个证明，针对酉矩阵表示。
:::

::: solution exr:fsi-schur-index-q8
1. 设$I$的两行是$(0, -1)$和$(1, 0)$，并设$J$的两行是$(a, b)$和$(b, -a)$。则$I^2 = -1$，且$J^2 = (a^2 + b^2)\cdot 1 = -1$。乘积$IJ$的两行是$(-b, a)$和$(a, b)$，而$JI$的两行是$(b, -a)$和$(-a, -b)$，所以$IJ = -JI$。令$K = IJ$。则$K^2 = IJIJ = -I^2J^2 = -1$和$IJK = K^2 = -1$。这些就是关系$i^2 = j^2 = k^2 = ijk = -1$，它们给出$Q_8$的乘法表。这八个矩阵互不相同，因为用$a^2 + b^2 \ne 0$做简短计算可知$1$、$I$、$J$、$K$线性无关。所以$\pm 1$、$\pm I$、$\pm J$、$\pm K$构成$Q_8$在$F$上的一个表示。$I$、$J$和$K$的迹为$0$，所以特征标是$2, -2, 0, 0, 0$，即$\psi$。
2. 在$\mathbb{Q}(i)$中取$a = i$和$b = 0$。在$\mathbb{Q}(\sqrt{-2})$中取$a = \sqrt{-2}$和$b = 1$。在两种情况下都具有$a^2 + b^2 = -1$，所以$m_F(\psi) = 1$。
3. 设 $F \subseteq \mathbb{R}$。一个在 $F$上的表示具有特征 $\psi$，其矩阵为实矩阵，但 $\psi$具有四元数类型，因为 $\nu(\psi) = -1$。所以 $m_F(\psi) \ge 2$。由 @sec:fsi-real-algebra得 $m_F(\psi) \le \psi(1) = 2$。所以 $m_F(\psi) = 2$。在一个位于 $\mathbb{R}$的域中，方程 $a^2 + b^2 = -1$无解，因此第一部分不适用。
:::
