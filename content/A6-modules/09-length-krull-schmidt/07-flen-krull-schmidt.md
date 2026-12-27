---
title: 克鲁尔-施密特定理
---

## 定理

有限长度的模可以分解为不可分解模：如果$M$不是不可分解的，那么$M = N \oplus K$与$N, K \neq 0$，且两者长度均比@cor:flen-length-rules小。这些组成部分是否唯一？作为子模它们并不唯一：$\mathbb{Z}/2 \oplus \mathbb{Z}/2$是其三条线的两种方式之和。但就同构而言，这些组成部分是唯一的。这就是**Krull-Schmidt定理**。

::: theorem thm:flen-krull-schmidt (克鲁尔-施密特) {lean="none: the Krull-Schmidt theorem is not in Mathlib"}
设$M$的长度有限。

1. $M$是不可分解模的直和$M_1 \oplus \dots \oplus M_m$，其中$m \geq 0$。
2. 若又有$M = N_1 \oplus \dots \oplus N_n$，其中$N_j$不可分解，则$m = n$，并且把$N_j$重新排列后，对每个$i$都有$M_i \cong N_i$。
:::

证明一次交换一个项（@fig:flen-exchange）。

::: lemma lem:flen-exchange (交换引理) {lean="none: the exchange lemma needs a long induction on the summands with local endomorphism rings, which is not in Lean yet"}
设 $M = M_1 \oplus M' = N_1 \oplus \dots \oplus N_n$，其中 $\operatorname{End}_R(M_1)$是局部的，每个 $N_j$是不可分解的。则存在一个 $j$，满足 $M_1 \cong N_j$和 $M = N_j \oplus M'$。
:::

::: proof
设$\pi : M \to M_1$为沿$M'$的投影，$q_j : M \to N_j$为沿另一$N_i$的投影。对于$x \in M_1$，$x = \pi(x) = \sum_j \pi q_j(x)$。因此，$M_1$的恒等映射是映射$\pi q_j|_{M_1}$的和，这些映射是$M_1$上的内态射。在局部环中，非单位的和仍是非单位，所以某个$\alpha = \pi q_j |_{M_1}$是$M_1$上的自同构。

设$\varphi = q_j|_{M_1} : M_1 \to N_j$和$\psi = \pi|_{N_j} : N_j \to M_1$，则$\psi\varphi = \alpha$。于是$e = \varphi\alpha^{-1}\psi$是$\operatorname{End}_R(N_j)$的幂等元，因为$e^2 = \varphi\alpha^{-1}(\psi\varphi)\alpha^{-1}\psi = e$。又有$e\varphi = \varphi \neq 0$，因为$\alpha$是单射且$M_1 \neq 0$。由于$N_j$不可分解，所以$e = 1$。因此$\psi$是单射，又因为$\psi(\varphi\alpha^{-1}) = 1$而是满射。所以$\psi : N_j \to M_1$是同构。

若$y \in N_j \cap M'$，则$\psi(y) = \pi(y) = 0$，因此$y = 0$。若$x \in M_1$，则对某个$y \in N_j$有$x = \psi(y) = \pi(y)$，并且有$x = y - (y - \pi(y))$，其中$y - \pi(y) \in M'$。所以$N_j + M'$包含$M_1 + M' = M$，并且$M = N_j \oplus M'$。
:::

::: figure fig:flen-exchange {fig=a6-flen-exchange width=0.9}
交换步骤。上图：$M = M_1 \oplus M'$。下图：$M = N_1 \oplus N_2 \oplus N_3$。映射$\varphi = q_j|_{M_1}$和$\psi = \pi|_{N_j}$在自同构$\alpha = \psi\varphi$下互为逆同构，此处针对$j = 2$。则$N_2$代替了$M_1$：$M = N_2 \oplus M'$。
:::

::: proof (@thm:flen-krull-schmidt的证明)
第一部分是对$\ell(M)$作归纳，即本节开头的论证。第二部分对$m$作归纳。若$m = 0$，则$M = 0$，因此$n = 0$。设$m \geq 1$，并令$M' = M_2 \oplus \dots \oplus M_m$。模$M_1$的长度有限，因此由@thm:flen-local-endomorphisms可知$\operatorname{End}_R(M_1)$是局部环。由@lem:flen-exchange可知，存在一个$j$，使得$M_1 \cong N_j$且$M = N_j \oplus M'$。重新编号$N_i$，使得$j = 1$。于是
$$ M' \cong M/N_1 \cong N_2 \oplus \dots \oplus N_n . $$
设$\theta$是这样的同构。则$M' = M_2 \oplus \dots \oplus M_m = \theta(N_2) \oplus \dots \oplus \theta(N_n)$，这是两个不可分解模的分解。由归纳法得$m - 1 = n - 1$，并且重排顺序后，对$i \geq 2$有$M_i \cong \theta(N_i) \cong N_i$。
:::

第2部分的证明只用到每个$\operatorname{End}_R(M_i)$都是局部环这一点。Azumaya 以这种形式证明了该定理，也适用于无限直和[@azumaya1950]。

::: example ex:flen-t2-columns ($T_2(k)$的列)
设$R = T_2(k)$，即域$k$上的上三角$2 \times 2$矩阵。左乘对每一列单独作用。因此$R = C_1 \oplus C_2$是左模，其中$C_1 = kE_{11}$，$C_2 = kE_{12} + kE_{22}$。

$C_1$的维数为$1$，所以它是单模。在$C_2$中，$\begin{bmatrix} p & q \\ 0 & r \end{bmatrix}$与$bE_{12} + dE_{22}$的乘积是$(pb + qd)E_{12} + rdE_{22}$。直线$k(bE_{12} + dE_{22})$只有在$d = 0$时才是子模，因为$E_{12}$把$E_{22}$映到$E_{12}$。所以$kE_{12}$是$C_2$唯一的单子模。若$C_2 = N \oplus K$，其中$N, K \neq 0$，则$N$和$K$的长度有限，所以各自都包含一个单子模，且这两个单子模不同。因此$C_2$不可分解，但不是单模。

链$R \supset C_2 \supset kE_{12} \supset 0$给出$\ell(R) = 3$。矩阵在$kE_{12}$和$C_1$上通过$p$作用，在$C_2/kE_{12}$上通过$r$作用。这两个单模不同构，因为$E_{11}$在它们上分别作为$1$和$0$作用。由@thm:flen-krull-schmidt可知，$R$的每个分成两个不可分解左理想的分解，都有一个直和项同构于$C_1$，另一个同构于$C_2$。例如$R = k(E_{11} + E_{12}) \oplus C_2$是另一个这样的分解。
:::

## 主理想整环上的模

::: proposition prop:flen-kx-indecomposable (主理想整环上的不可分解模) {lean="none: the proof needs the primary decomposition with uniqueness for modules of finite length over a principal ideal domain, which is not in Lean yet"}
设$R$是一个不是域的主理想整环。有限长度的模$M$不可分解当且仅当$M \cong R/(p^e)$对某个素元$p$和一个$e \geq 1$成立。
:::

::: proof
由对应关系可知，$R/(p^e)$的子模是当$0 \leq i \leq e$时的$(p^i)/(p^e)$，因为包含$p^e$的理想是$(p^i)$。它们构成一条链，所以两个非零子模的交是非零子模，因此$R/(p^e)$不可分解。

反之，$M$是诺特环，所以由@thm:noeth-equivalent可知它是有限生成的。对素元$p$，链$R \supset (p) \supset (p^2) \supset \cdots$不会中断，所以$R$的长度无限，且$M$不含直和项$R$。由@thm:snf-elementary可知，$M \cong R/(q_1) \oplus \dots \oplus R/(q_l)$，其中每个$q_i$都是某个素元的幂。若$M$不可分解，则$l = 1$。
:::

对于$R = \mathbb{Z}$，@thm:flen-krull-schmidt指出有限阿贝尔群的初等因子是唯一的。对于$R = k[x]$，它给出了若尔当标准形的唯一性。设$A$是$k$上的$n \times n$矩阵，且$\chi_A$可分解。模$V_A$是$k^n$，其中$x$的作用为$A$，且该模具有有限长度，因为其子模都是子空间。它的不可分解直和项是$k[x]/((x - \lambda)^e)$，在每个直和项上$x$以若尔当块$J_e(\lambda)$（@thm:canf-jordan）的形式作用。因此，$A$的块在顺序意义下是唯一的。

::: example ex:flen-jordan-blocks (两个分块)
设$A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$。则$V_A \cong k[x]/(x^2) \oplus k[x]/(x - 1)$：第一个直和项由$e_2$和$Ae_2 = e_1$张成，第二个由$e_3$（@fig:flen-jordan-blocks）张成。这两个直和项的自同态环分别是$k[x]/(x^2)$和$k$，都是局部环。
:::

::: figure fig:flen-jordan-blocks {fig=a6-flen-jordan-blocks width=0.85}
将@ex:flen-jordan-blocks的矩阵$A$写成两个若尔当块。块$J_2(0)$作用在$e_1$和$e_2$张成的空间上，即直和项$k[x]/(x^2)$，其中$e_2 \mapsto e_1 \mapsto 0$。块$J_1(1)$作用在$e_3$张成的直线上，即直和项$k[x]/(x - 1)$，其中$e_3 \mapsto e_3$。
:::

## 当长度不是有限时

如果没有有限长度，直和项可能不唯一。设$R = \mathbb{Z}[\sqrt{-5}]$，设$I = (2, 1 + \sqrt{-5})$为@sec:proj-ideal的理想，且设$J = (3, 1 + \sqrt{-5})$。

::: proposition prop:flen-ks-fails (在$\mathbb{Z}[\sqrt{-5}]$上直和分解不唯一) {lean="none: the proof needs arithmetic in the ring ℤ[√-5] and a proof that an ideal is not principal, a long computation that is not in Lean yet"}
1. 整环的每个非零理想都是不可分解模。
2. $IJ = (1 + \sqrt{-5})$，所以$I \oplus J \cong R \oplus IJ \cong R \oplus R$。
3. $I$与$R$不同构。所以模$R^2$有两种不同的不可分解模分解，$R \oplus R$和$I \oplus J$。
:::

::: proof
第一部分，设$A$和$B$为非零理想，且有$a \in A$和$b \in B$非零。则$ab \neq 0$，且$ab \in A \cap B$。所以$A \cap B \neq 0$，于是理想永远不会是两个非零理想的直和。第二部分，$IJ$由$6$、$2(1 + \sqrt{-5})$、$3(1 + \sqrt{-5})$和$(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$生成。每个都是$1 + \sqrt{-5}$的倍数，因为$6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$。反过来，$1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in IJ$。接着，$3 - 2 = 1$，其中$3 \in J$和$2 \in I$，所以$I + J = R$。映射$(a, b) \mapsto a + b$把$I \oplus J$满射到$R$，核为$\{(x, -x) : x \in I \cap J\} \cong I \cap J$。因为$I + J = R$、$I \cap J = (I \cap J)(I + J) \subseteq IJ$和$IJ \subseteq I \cap J$，所以$I \cap J = IJ$。映射$r \mapsto (-2r, 3r)$分裂了这个序列，所以$I \oplus J \cong R \oplus IJ$。最后，由$r \mapsto r(1 + \sqrt{-5})$得到$IJ \cong R$。第三部分是@thm:proj-ideal-not-free的第二部分。
:::

@fig:flen-ks-fails展示了两种分解。模$R$是不可分解且满足诺特条件的，但不满足阿廷条件：$R \supset 2R \supset 4R \supset \cdots$。它的自同态环是$R$，不是局部环，因为$3$和$-2$都是非单位，而它们的和是$1$。因此@lem:flen-exchange不适用。

::: figure fig:flen-ks-fails {fig=a6-flen-ks-fails width=0.9}
对于$R = \mathbb{Z}[\sqrt{-5}]$，模$R^2$的两种分解。左图：$R \oplus R$。右图：$I \oplus J$，其中$I = (2, 1 + \sqrt{-5})$和$J = (3, 1 + \sqrt{-5})$都不是主理想。中间显示$I \oplus J \cong R \oplus IJ$与$IJ = (1 + \sqrt{-5}) \cong R$。四个直和项都不可分解，且$I$与$R$不同构。
:::

::: check chk:flen-krull-schmidt
1. 将$\mathbb{Z}/12 \oplus \mathbb{Z}/18$写成不可分解模的直和。
2. 设$A = \operatorname{diag}(2, 2, 3)$是$\mathbb{Q}$上的矩阵。把$V_A$写成不可分解的$\mathbb{Q}[x]$-模的直和。这些直和项作为子空间是唯一的吗？
3. $\mathbb{Z}$-模$\mathbb{Z}$是两个非零子群的直和吗？
:::
