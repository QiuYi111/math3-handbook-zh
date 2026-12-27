---
title: 代数的张量积
---

## 一个交换环上的代数

::: definition def:tnsm-algebra (交换环上的代数)
设$R$是交换环。**环上的代数**$R$，即**$R$-代数**，是一个环$A$，带有环同态$\iota : R \to A$，其像在$A$的中心里：对所有$r \in R$和$a \in A$，有$\iota(r)a = a\iota(r)$。$R$-代数之间的同态$A \to B$是环同态$f$，对所有$r$满足$f(\iota_A(r)) = \iota_B(r)$。
:::

::: lean def:tnsm-algebra
:::

$R$-代数$A$是由$ra = \iota(r)a$给出的$R$-模，其乘法是$R$-双线性的，因为$\iota(r)$是中心的。反过来，带结合双线性乘法及单位元$1$的$R$-模是$R$-代数，取$\iota(r) = r1$。

例如$\mathbb{C}$（作为$\mathbb{R}$上的代数）、$R[x]$、$M_n(R)$（取$\iota(r) = rI$），以及@def:lmod-group-algebra的群代数$k[G]$。交换环的同态$\varphi : R \to S$使$S$成为$R$-代数。

## 张量积上的乘积

::: theorem thm:tnsm-algebra (两个代数的张量积)
设$A$和$B$是交换环$R$上的代数。

1. 恰好存在一个$R$-双线性积在$A \otimes_R B$上。
$$ (a \otimes b)(a' \otimes b') = aa' \otimes bb' . $$ {#eq:tnsm-algebra-product}
有了它，$A \otimes_R B$是单位元为$1 \otimes 1$的$R$-代数。这就是$A$和$B$的**代数张量积**。
2. 映射$A \to A \otimes_R B$，$a \mapsto a \otimes 1$和$B \to A \otimes_R B$，$b \mapsto 1 \otimes b$都是$R$-代数同态，它们的像互相交换。如果$A$和$B$交换，那么$A \otimes_R B$也交换。
3. 设$A$、$B$、$C$交换，$f : A \to C$和$g : B \to C$是$R$-代数同态。存在唯一的$R$-代数同态$h : A \otimes_R B \to C$满足$h(a \otimes b) = f(a)g(b)$。
:::

::: proof
1. 固定$a'$和$b'$，双线性映射$(a, b) \mapsto aa' \otimes bb'$由@thm:tnsm-universal给出$A \otimes_R B$上的一个$R$-线性映射$\mu_{a', b'}$。映射$(a', b') \mapsto \mu_{a', b'}$也是$R$-双线性的，给出一个$R$-线性映射$w' \mapsto \mu_{w'}$。令$ww' = \mu_{w'}(w)$。此乘积是$R$-双线性的，满足@eq:tnsm-algebra-product，且唯一，因为纯张量生成$A \otimes_R B$。

$(ww')w''$ 和 $w(w'w'')$ 对每个变量都是可加的，且在纯张量上等于 $aa'a'' \otimes bb'b''$，因此其乘积是结合的。同样地，$1 \otimes 1$ 是单位元，而双线性性给出了分配律。

2. 映射$a \mapsto a \otimes 1$和$b \mapsto 1 \otimes b$是可加且可乘的，并将$\iota(r)$映射到$r(1 \otimes 1)$。它们的像互相交换，因为$(a \otimes 1)(1 \otimes b) = a \otimes b = (1 \otimes b)(a \otimes 1)$。对于可交换的$A$和$B$，$ww'$和$w'w$是双线性的，并且在纯张量上一致，因此它们相等。

3. 映射$(a, b) \mapsto f(a)g(b)$是$R$-双线性的，所以@thm:tnsm-universal给出一个$R$-线性映射$h$，满足$h(a \otimes b) = f(a)g(b)$。由于$C$是交换的，
$$ h\bigl((a \otimes b)(a' \otimes b')\bigr) = f(aa')g(bb') = f(a)g(b) \cdot f(a')g(b') = h(a \otimes b)\,h(a' \otimes b') . $$
由双线性，处处有$h(ww') = h(w)h(w')$，并且有$h(1 \otimes 1) = 1$。任何这样的$h$都满足$h(a \otimes b) = h(a \otimes 1)h(1 \otimes b) = f(a)g(b)$，所以$h$唯一。
:::

::: lean thm:tnsm-algebra
:::

$A$是$R$-代数，它的基变换$S \otimes_R A$是$S$-代数，和@ex:tnsm-gaussian-mod-p中的$\mathbb{Z}[i]/(p)$一样。

::: example ex:tnsm-polynomials (两个多项式环)
对域$k$，第3部分用于$k[x]$和$k[y]$到$k[x, y]$的包含映射，得到$h(x^i \otimes y^j) = x^i y^j$。由@prop:tnsm-direct-sums，$x^i \otimes y^j$构成$k[x] \otimes_k k[y]$的基，$h$把它们映到$k[x, y]$的单项式基。所以
$$ k[x] \otimes_k k[y] \cong k[x, y] . $$
同样的论证给出：对每个交换$R$-代数$A$，$A \otimes_R R[y] \cong A[y]$。
:::

## 矩阵代数

第3部分要求代数交换，所以这里用 A2 的克罗内克积（@def:tp-kronecker）给出映射。

::: proposition prop:tnsm-matrix-algebras (矩阵代数)
设$k$是域。映射$\kappa : M_m(k) \otimes_k M_n(k) \to M_{mn}(k)$（其中$\kappa(A \otimes B) = A \otimes B$），即克罗内克积，是$k$-代数的同构。
:::

::: proof
克罗内克积对$(A, B)$是双线性的，所以由@thm:tnsm-universal得$\kappa$存在。由@prop:tp-kronecker-rules的规则1可得
$$ \kappa\bigl((A \otimes B)(C \otimes D)\bigr) = \kappa(AC \otimes BD) = AC \otimes BD = (A \otimes B)(C \otimes D) , $$
所以由双线性，$\kappa$是乘法的，且$\kappa(I_m \otimes I_n) = I_{mn}$。由@def:tp-kronecker，$\kappa(E_{ij} \otimes E_{kl})$是第$(i - 1)n + k$行第$(j - 1)n + l$列的矩阵单位。这恰好给出$M_{mn}(k)$的每个矩阵单位一次，所以$\kappa$把源（@thm:tnsm-free）的基$E_{ij} \otimes E_{kl}$映为基。
:::

::: lean prop:tnsm-matrix-algebras
:::

例如，$(E_{12} \otimes E_{21})(E_{21} \otimes E_{11}) = E_{11} \otimes E_{21}$。在@fig:tnsm-kronecker中，这写成$E_{23}E_{31} = E_{21}$，位于$M_4(k)$中。

::: figure fig:tnsm-kronecker {fig=a6-tnsm-kronecker width=0.8}
矩阵基的同构$M_2(k) \otimes M_2(k) \cong M_4(k)$。$4 \times 4$矩阵中第$r$行第$c$列的单元格，是该单元格标签的像。位于位置$(i, j)$的块，以其自身色调，包含四个张量$E_{ij} \otimes E_{kl}$。
:::

## 复数的两份副本

两个域的张量积不必仍是域。

::: proposition prop:tnsm-cc (代数 $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$)
映射 $\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C} \times \mathbb{C}$ 与 $\psi(z \otimes w) = (zw, z\bar w)$ 是 $\mathbb{R}$-代数的同构。这些元素
$$ e_1 = \tfrac{1}{2}(1 \otimes 1 - i \otimes i), \qquad e_2 = \tfrac{1}{2}(1 \otimes 1 + i \otimes i) $$
是幂等元，满足$e_1 + e_2 = 1 \otimes 1$和$e_1e_2 = 0$，以及$\psi(e_1) = (1, 0)$、$\psi(e_2) = (0, 1)$。
:::

::: proof
映射$f(z) = (z, z)$和$g(w) = (w, \bar w)$是$\mathbb{R}$-代数的同态，因此@thm:tnsm-algebra的第3部分说明$\psi(z \otimes w) = f(z)g(w)$是同态。在实基上它给出
$$ \psi(1 \otimes 1) = (1, 1), \quad \psi(1 \otimes i) = (i, -i), \quad \psi(i \otimes 1) = (i, i), \quad \psi(i \otimes i) = (-1, 1) . $$
第一个与最后一个数的差的一半和和的一半分别给出$\psi(e_1) = (1, 0)$和$\psi(e_2) = (0, 1)$。中间两个数也以同样的方式给出$(i, 0)$和$(0, i)$。因此$\psi$是满射，故为同构，因为两边在$\mathbb{R}$上的维数均为$4$。于是$e_1$和$e_2$具有所述性质，因为它们的像具有这些性质。
:::

::: lean prop:tnsm-cc
:::

@fig:tnsm-cc展示了$\psi$的两个坐标。由于$\psi$是映射到$\mathbb{C} \times \mathbb{C}$的环同构，$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$存在零因子：$(i \otimes 1 - 1 \otimes i)(i \otimes 1 + 1 \otimes i) = -1 \otimes 1 + 1 \otimes 1 = 0$。

::: figure fig:tnsm-cc {fig=a6-tnsm-cc width=0.9}
兰兰给出四个基张量和两个幂等元的$\psi(z \otimes w) = (zw, z\bar w)$坐标。（a）第一个坐标$zw$。（b）第二个坐标$z\bar w$。张量$1 \otimes 1$和$i \otimes i$在（b）中相同，在（a）中相反，因此它们差的一半是$e_1$，在（a）中为$1$，在（b）中为$0$。它们和的一半是$e_2$。
:::

::: check chk:tnsm-algebras
1. 证明 $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}[x] \cong \mathbb{Q}[x]$ 是环。
2. $M_4(k)$的哪个矩阵单位是$\kappa(E_{21} \otimes E_{12})$？
3. 计算 $\psi(i \otimes 1 - 1 \otimes i)$ 和 $\psi(i \otimes 1 + 1 \otimes i)$，并验证它们的乘积是 $0$。
:::
