---
title: 任意环上的左模
---

从现在起，环$R$有$1$，但不必是交换环，如A4，@def:rng-ring所论。我们主要考虑的环是矩阵环$M_n(k)$、四元数环$\mathbb{H}$以及向量空间的自同态环。模的定义需要做一个选择：标量从哪一侧作用。

## 定义

::: definition def:lmod-left-module (左模)
设$R$是一个环。**左模**（$R$上的左模，或左$R$-模）是一个阿贝尔群$(M, +)$，带有一个乘积$R \times M \to M$，记作$(r, m) \mapsto rm$，使得对所有$r, s \in R$和$m, n \in M$：

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:lmod-left-module
:::

公理与A4@def:modh-module中的逐字相同。新之处在于$rs$和$sr$可能不同，而公理3规定了顺序：要用$rs$作用，先用$s$作用，再用$r$作用。符号法则的证明相同（A4，@prop:modh-signs）。当需要指明环时，我们写作${}_R M$。除非另有说明，本书中“模”指左模。

子模、商模和同态如A4中所定义，@sec:lmod-carry-over检验了哪些性质仍然成立。环$R$通过左乘法成为自身的左模，其子模就是它的左理想，即满足$I$（对所有$r \in R$）的子群$rI \subseteq I$。

## 矩阵作用于列向量

::: example ex:lmod-columns (列向量是矩阵环上的模)
设$k$是域，$R = M_n(k)$。列向量$k^n$构成一个左$R$-模，其乘积$Av$就是矩阵与列向量的乘积。公理3是结合律$(AB)v = A(Bv)$。子模只有$0$和$k^n$。事实上，设$N$是一个包含非零向量$v \neq 0$的子模。对每个$w \in k^n$，存在矩阵$A$使$Av = w$：若$v_j \neq 0$，就取第$j$列为$w/v_j$、其余各列全为$0$的矩阵。所以$w \in N$，从而$N = k^n$。
:::

同样的列向量也可以看作更小环上的模。在上三角$2 \times 2$矩阵的环$T_2(k)$上，$k^2$的子模是$0$、$\langle e_1 \rangle$和$k^2$，因为$\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} e_1 = ae_1$。在标量矩阵构成的子环$aI$上，这就是向量空间$k^2$，当$k$无限时，有无穷多个子模。环越小，子模越多。

环$M_n(k)$也是自身的左模。它的各列分别起作用：对$A, X \in M_n(k)$，$AX$的第$j$列等于$A$乘以$X$的第$j$列。所以$M_n(k)$是$n$个子模$L_1, \dots, L_n$的直和，其中$L_j$是除第$j$列外全为零的矩阵集合，每个$L_j$都是$k^n$的一个副本。这些是$M_n(k)$的左理想，但不是双边理想，因为在右边相乘会把列移到别的位置。

## 群代数

有限群通过矩阵作用于向量空间，正如正多边形的旋转作用于平面一样。一个环包含了所有这些作用。

::: definition def:lmod-group-algebra (群代数)
设$G$为有限群，$k$为一个域。**群代数**$k[G]$是$k$上的向量空间，其基为$G$，因此其元素是形式和$\sum_{g \in G} a_g g$，其中$a_g \in k$。其乘法通过分配律扩展了$G$的乘法：
$$ \Bigl(\sum_{g} a_g g\Bigr)\Bigl(\sum_{h} b_h h\Bigr) = \sum_{g, h} a_g b_h \, gh . $$
:::

::: lean def:lmod-group-algebra
:::

$G$的乘法单位元就是$k[G]$中的$1$，而$k$作为$1$的倍数包含在$k[G]$中。$k[G]$的结合律来自$G$的结合律，所以$k[G]$是$k$上维数为$|G|$的环。当$G$是阿贝尔群时，它是交换环。对于循环群$C_n = \langle g \rangle$，映射$k[x] \to k[C_n]$（其中$x \mapsto g$）是满射，其核为$(x^n - 1)$，所以$k[C_n] \cong k[x]/(x^n - 1)$。

::: proposition prop:lmod-group-action (群代数上的模) {lean="none: this library has only the direction from a representation to a module"}
设$G$为有限群，$k$为一个域。左$k[G]$-模等同于一个在$k$上的向量空间$V$，并带有群同态$\rho: G \to \mathrm{GL}(V)$。这两种结构通过$gv = \rho(g)v$和$\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g)v$相互关联。
:::

::: proof
设$V$是$k[G]$-模。它是$k \subseteq k[G]$上的向量空间，每个$g$通过线性映射$\rho(g)$作用；这是因为由公理1有$g(av + w) = a(gv) + gw$，且$ga = ag$在$k[G]$中成立。公理3给出$\rho(gh) = \rho(g)\rho(h)$，公理4给出$\rho(1) = I$。因此$\rho(g)\rho(g^{-1}) = I$，每个$\rho(g)$都可逆，且$\rho$是到$\mathrm{GL}(V)$中的群同态。

反过来，给定$\rho$，定义$\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g) v$。公理1、2和4显然成立。对于公理3，由分配律，只需取两个基元素$g$和$h$，此时公理3就是$\rho(gh)v = \rho(g)\rho(h)v$。
:::

同态$\rho: G \to \mathrm{GL}(V)$就是$G$的一个表示，这正是A8的主题。所以$G$在$k$上的表示就是$k[G]$-模，其子模是被每个$\rho(g)$映到自身的子空间。

::: example ex:lmod-group-modules (小群代数上的模)
1. $C_2 = \{1, g\}$。一个$k[C_2]$-模就是向量空间$V$配上一个线性映射$T = \rho(g)$，使得$T^2 = I$。在$k = \mathbb{F}_2$上，模$k[C_2]$本身带有交换两个坐标的$T$，它只有一个被$T$固定的直线$\langle 1 + g \rangle$，而且这条直线没有补子模。在特征不为2时，$V$分解成特征子空间（@exr:lmod-c2-modules）。
2. $C_3 = \langle g \rangle$作用在$\mathbb{R}^2$上，$g$是旋转$2\pi/3$角。它只有子模$0$和$\mathbb{R}^2$（@exr:lmod-rotation-c3）。模$\mathbb{R}[C_3]$本身有两个值得注意的子模。一个是直线$\langle 1 + g + g^2 \rangle$，$C_3$中的每个元素在其上都作用为恒等。另一个是平面$\{a_0 + a_1 g + a_2 g^2 : a_0 + a_1 + a_2 = 0\}$，$g$在适当基下在其上作用为这一旋转（@fig:lmod-group-action）。两者都是子模，因为乘以$g$都把各自映到自身。
3. $S_3$通过置换坐标作用在$k^3$上，这使$k^3$成为$k[S_3]$-模。直线$L = \langle (1, 1, 1) \rangle$和平面$P = \{v : v_1 + v_2 + v_3 = 0\}$是子模。若$k$的特征不是3，则$k^3 = L \oplus P$。若特征是3，则$(1, 1, 1)$属于$P$，因此$L \subset P$，且$k^3$不是$L \oplus P$。
:::

::: figure fig:lmod-group-action {fig=a6-lmod-group-action width=0.9}
左图：群 $C_3$作用于 $\mathbb{R}^2$，生成元 $g$是绕 $2\pi/3$的旋转；一个向量及其两个像构成等边三角形。右图：模 $\mathbb{R}[C_3] = \mathbb{R}^3$中，$g$循环置换坐标轴。它分解为过 $(1, 1, 1)$的直线，该直线被 $g$固定，以及平面 $x + y + z = 0$，在此平面上 $g$的作用相当于左图的旋转。
:::

二元特征和三元特征中的失败并非偶然。A8 证明了马舒克定理：当$k$的特征不整除$|G|$时，每一个$k[G]$-模的子模都有补模，第10章也陈述了这一点。

## 四元数与韦尔代数

A4 第1.2节中的四元数$\mathbb{H}$是一个环，其中每个非零元素都有逆元，即除环。它们通过左乘作用于自身，并通过 A4 中的复矩阵作用于$\mathbb{C}^2$：$q = z + wj$（其中$z, w \in \mathbb{C}$）通过$\begin{pmatrix} z & w \\ -\bar w & \bar z \end{pmatrix}$作用。除环$D$上的左模称为$D$上的向量空间，@sec:lmod-free表明它的基所含元素个数与域上的情形相同。

最后一个例子是多项式上的算子环。设$k$是一个域，在$k[x]$上令$X$表示乘以$x$，$\partial$表示导数$d/dx$。由乘积法则，$\partial(xf) = f + x\partial f$，所以
$$ \partial X - X \partial = 1 . $$ {#eq:lmod-weyl}

::: definition def:lmod-weyl-algebra (韦尔代数)
**韦尔代数**$A_1(k)$是$\operatorname{End}_k(k[x])$中由$k$、$X$和$\partial$生成的子环。它的元素是系数为多项式的微分算子$\sum_{i} f_i(x) \partial^i$，而$k[x]$是左$A_1(k)$-模。
:::

::: lean def:lmod-weyl-algebra
:::

$X$与$\partial$的任意乘积，在把每个$\partial$都移到右边（利用@eq:lmod-weyl）后，都具有这种形式。

::: proposition prop:lmod-weyl-no-finite (韦尔代数没有小模)
设$k$是特征为0的域。每一个非零左$A_1(k)$-模在$k$上的维数都是无限的。
:::

::: proof
设$V$是维数为$n$的模，$P$和$Q$分别是$\partial$和$X$作用在它上面的矩阵。由@eq:lmod-weyl得$PQ - QP = I$。$PQ - QP$的迹是$0$，$I$的迹是$n$。所以$n = 0$在$k$中成立；由于特征为0，故$n = 0$。
:::

::: lean prop:lmod-weyl-no-finite
:::

::: pitfall pit:lmod-order (因子的顺序)
在左模中，$(rs)m$表示“先做$s$，再做$r$”。规则$(rs)m = s(rm)$定义的是右模（@sec:lmod-right）。列$k^n$满足第一条规则，但不满足第二条。
:::

::: check chk:lmod-left
1. 在$k[C_3]$中，计算$(1 + g)(1 - g + g^2)$。
2. 求出$T_2(\mathbb{F}_2)$-模$\mathbb{F}_2^2$的所有子模，并验证共有三个。
3. 证明：导数不是$k[x]$-模$k[x]$的模同态。
:::
