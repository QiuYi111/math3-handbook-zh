---
title: 答案与解法
---

## 自我检测

::: answer chk:flen-chains
1. 它是诺特环，由@cor:flen-finitely-generated可知。它不是阿廷环，因为$2^k\mathbb{Z} \oplus 0$无限下降。
2. 链$0 \oplus 2^k\mathbb{Z}$无限下降，而@prop:flen-prufer的链$H_k \oplus 0$无限上升。
3. 选取不同的基向量$e_1, e_2, \dots$。向量$e_1, \dots, e_k$张成的子空间$V_k$不断上升。除$e_1, \dots, e_k$外所有基向量张成的子空间$W_k$不断下降。
:::

::: answer chk:flen-rings
1. 满足$a = c = 0$和$b \in B$的矩阵构成一个右理想，因为右因子把$b$乘以$c' \in \mathbb{Z}$。所以$R'$不是右诺特环。映射$\begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \mapsto \begin{bmatrix} c & b \\ 0 & a \end{bmatrix}$反转乘积，并把$R'$映到由@prop:flen-left-not-right构成的环$R$上。因此$R'$的左理想就是$R$的右理想，于是$R'$是左诺特环。
2. 左理想是$\mathbb{Z}^4$的子群，所以$M_2(\mathbb{Z})$是左诺特环。理想$M_2(2^k\mathbb{Z})$无限下降，所以它不是左阿廷环。
3. 共有四个：$kE_{12}$，$kE_{11} + kE_{12}$（第二行$0$），$kE_{12} + kE_{22}$（第一列$0$）和$T_2(k)$。若$L \ni E_{12}$含有元素$aE_{11} + dE_{22}$且$a, d \neq 0$成立，则$E_{11}$和$E_{22}$都在$L$中，从而$L = T_2(k)$。
:::

::: answer chk:flen-jordan-holder
1. 这三个列都按素因子$2, 2, 3$的次序排列：$\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$、$\mathbb{Z}/12 \supset (2) \supset (6) \supset 0$和$\mathbb{Z}/12 \supset (3) \supset (6) \supset 0$。所以共有三个。
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \supset \mathbb{Z}/2 \oplus (2) \supset 0 \oplus (2) \supset 0$，其因子为$\mathbb{Z}/2$、$\mathbb{Z}/2$和$\mathbb{Z}/2$。
3. 每个合成列对应一条线$L$：$0 \subset L \subset V$。这样的线有无穷多条，因此有无穷多个合成列。
:::

::: answer chk:flen-length
1. $72 = 2^3 \cdot 3^2$，所以$\ell = 5$，其中因子$\mathbb{Z}/2$出现三次，$\mathbb{Z}/3$出现两次。
2. $x^4 + x = x(x + 1)(x^2 + x + 1)$，且$x^2 + x + 1$在$\mathbb{F}_2$中没有根。所以长度是$3$。
3. $\ell(B) = \ell(\mathbb{Z}/4) + \ell(\mathbb{Z}/6) = 4$，且$|B| = 4 \cdot 6 = 24$。
:::

::: answer chk:flen-fitting
1. $2, 4, 8$的核依次是$(6), (3), (3)$，像依次是$(2), (4), (4)$。所以$n = 2$和$\mathbb{Z}/12 = (3) \oplus (4)$，其中$(3) \cong \mathbb{Z}/4$和$(4) \cong \mathbb{Z}/3$。
2. $A^2 = A$，秩为$1$。所以$n = 1$，$\ker A = \mathbb{Q}e_1$和$A(\mathbb{Q}^2) = \mathbb{Q}(1, 1)$。
3. 设$a/b$和$c/d$分别是两个子群中的非零元素。则$ac = cb \cdot \frac{a}{b} = ad \cdot \frac{c}{d}$是两个子群共有的非零元素。所以两个非零子群总有非零的交。
:::

::: answer chk:flen-local
1. $\mathbb{Z}/9$是局部环，$\mathfrak{m} = (3)$。$\mathbb{Z}/10$不是，因为$5 + 6 = 1$。$\mathbb{Q}[x]/(x^2 + 1)$是域，所以是局部环，$\mathfrak{m} = 0$。
2. 非单位元是 $0$、$x$、$x^2$ 和 $x + x^2$，即具有 $a_0 = 0$ 的元素。它们构成理想 $(x)$。
3. 设$N = E_{12}$，则$N^2 = 0$。对$a \neq 0$，有$(aI + bN)^{-1} = a^{-1}I - a^{-2}bN$。$bN$型元素都是幂零的，它们的和仍是这种形式。所以$R$是局部环，$\mathfrak{m} = kN$。
:::

::: answer chk:flen-krull-schmidt
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/9$. 每个 $\mathbb{Z}/p^k$ 都不可分解，因为它的子群构成一条链。
2. $V_A = \mathbb{Q}e_1 \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3 \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$。直和项并不唯一：$\mathbb{Q}(e_1 + e_2) \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3$是另一种分解方式。
3. 不对。两个非零子群$a\mathbb{Z}$和$b\mathbb{Z}$的交包含$ab \neq 0$。
:::

## 练习题

::: solution exr:flen-z360
$360 = 2^3 \cdot 3^2 \cdot 5$，所以$\ell = 6$，由@prop:flen-zn-length。因子为$\mathbb{Z}/2$出现三次、三次$\mathbb{Z}/3$和一次$\mathbb{Z}/5$。一个合成列是$\mathbb{Z}/360 \supset (2) \supset (4) \supset (8) \supset (24) \supset (72) \supset 0$。
:::

::: solution exr:flen-kx3
子模是$(x^j)/(x^3)$（$j = 0, 1, 2, 3$）的理想，它们构成一条链。所以$k[x]/(x^3) \supset (x) \supset (x^2) \supset 0$是唯一的合成列。对于$x^3 - x = x(x - 1)(x + 1)$，有两个合成列：$M \supset (x) \supset (x(x - 1)) \supset 0$和$M \supset (x - 1) \supset ((x - 1)(x + 1)) \supset 0$。
:::

::: solution exr:flen-prufer-fg
设$S$为有限子集。每个元素对某个$j$有阶$p^j$，因此对最大的这样的$j = k$有$S \subseteq H_k$。则$S$生成$H_k$的一个子群，且$H_k \neq \mathbb{Z}(p^\infty)$。
:::

::: solution exr:flen-which-finite
$\mathbb{Z}/8 \oplus \mathbb{Z}/9$的长度是$3 + 2 = 5$。其他的有无限长度。$\mathbb{Q}$具有链$2^k\mathbb{Z}$，该链永远向下延伸。$\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$和$\mathbb{Q}/\mathbb{Z}$包含$\mathbb{Z}(2^\infty)$，它不是诺特环。
:::

::: solution exr:flen-matrix-length
1. 对于$X \in R$和$C \in C_1$，$XC$的第二列是$X \cdot 0 = 0$。设$C \in C_1$的第一列为$v \neq 0$。对每一列$w$，都有一个$X$使$Xv = w$。所以$C$生成$C_1$，从而$C_1$是单模。
2. $R = C_1 \oplus C_2$，其中$C_2$是第一列为$0$的矩阵，且$C_2 \cong C_1$。所以$\ell({}_R R) = 2$。乘积$E_{ij}X$的第$j$行是$X$的第$i$行。所以左理想是由所有满足以下条件的矩阵构成的集合$L_W$：各行的行向量位于$k^2$的子空间$W$中。合成列是带一条线$W$的$0 \subset L_W \subset R$，而$\mathbb{F}_q^2$有$q + 1$条线。
:::

::: solution exr:flen-z8
1. 自同态就是乘以$a \in \mathbb{Z}/8$。当$a$为偶数时，$a^3 = 0$；当$a$为奇数时，$a$是单位。幂零元是$0, 2, 4, 6$。
2. 在$\mathbb{Z}/12$上乘以$4$满足$4^2 = 4$，所以它既不是幂零的也不是单位。@cor:flen-nilpotent-or-unit需要一个不可分解模，而$\mathbb{Z}/12 = (3) \oplus (4)$。
:::

::: solution exr:flen-fitting-matrix
$A$的行构成秩 $2$。$A^2$的行是 $0$、$0$ 和 $(-1, 2, 9)$，而 $A^3$的行是 $0$、$0$ 和 $(-3, 6, 27)$。因此，其秩为 $2, 1, 1$ 和 $n = 2$。$\ker A^2$是平面 $-a + 2b + 9c = 0$，其基为 $u = (2, 1, 0)$ 和 $Au = (3, -3, 1)$。$A^2(\mathbb{Q}^3) = \mathbb{Q}e_3$，和 $Ae_3 = 3e_3$。在基 $u, Au, e_3$下，矩阵为 $\begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 3 \end{bmatrix}$。
:::

::: solution exr:flen-t2-ideals
1. 设 $L = kX$ 与 $X = \begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$。若 $d \neq 0$，则 $E_{12}X = dE_{12}$ 不是 $X$ 的倍数。所以 $d = 0$，然后 $\begin{bmatrix} p & q \\ 0 & r \end{bmatrix} X = pX$。答案是直线 $k(aE_{11} + bE_{12})$ 与 $(a, b) \neq (0, 0)$。
2. $X \begin{bmatrix} p & q \\ 0 & r \end{bmatrix} = \begin{bmatrix} ap & aq + br \\ 0 & 0 \end{bmatrix}$. 对于 $p = r = 0$ 和 $q = 1$ 这是 $aE_{12}$，只有当 $a = 0$ 时才是 $X$ 的倍数。因此只有 $kE_{12}$ 也是右理想。
:::

::: solution exr:flen-local-examples
$\mathbb{Z}/27$是局部环，$\mathfrak{m} = (3)$。$\mathbb{Z}/12$不是，因为$4 + 9 = 1$。$\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$是局部环，$\mathfrak{m} = 0$。在$\mathbb{R}[x]/(x^2 - 1)$中，零因子$\frac{1}{2}(1 + x)$和$\frac{1}{2}(1 - x)$的和为$1$。$\mathbb{Q}[[x]]$是局部环，$\mathfrak{m} = (x)$。$M_2(k)$不是，因为$E_{11} + E_{22} = I$。
:::

::: solution exr:flen-length-lattice
1. 由@thm:modh-isomorphism-theorems和@thm:flen-length-additive的第2部分得$\ell(N + K) - \ell(K) = \ell(N) - \ell(N \cap K)$。
2. $N$的阶是$15$，$K$的阶是$10$。$N + K = (2)$的阶是$30$，且$N \cap K = (12)$的阶是$5$。所以$\ell(N + K) + \ell(N \cap K) = 3 + 1$和$\ell(N) + \ell(K) = 2 + 2$。
:::

::: solution exr:flen-noetherian-onto
1. 设 $\ker f^n = \ker f^{n+1}$，且 $x \in \ker f$。由于 $f^n$是满射，故 $x = f^n(y)$。于是 $f^{n+1}(y) = 0$，所以 $y \in \ker f^n$ 和 $x = 0$。
2. 设 $f^n(M) = f^{n+1}(M)$，且 $m \in M$。则 $f^n(m) = f^{n+1}(y)$对某个 $y$成立。所以 $f^n(m - f(y)) = 0$，且 $m = f(y)$，因为 $f^n$是单射的。
3. 在$\mathbb{Z}(p^\infty)$上，乘以$p$是满射且不单射。在$\mathbb{Z}$上，乘以$2$是单射且不满射。
:::

::: solution exr:flen-cancel
将 $M$、$N$ 和 $N'$ 用 @thm:flen-krull-schmidt 分解为不可分解模。$M \oplus N \cong M \oplus N'$ 的两个分解在同构意义下具有相同的构成成分，且乘法次数相同。去掉 $M$ 的构成成分后，$N$ 和 $N'$ 的构成成分相同。因此得到 $N \cong N'$。在例子中，映射 $(a, (x_1, x_2, \dots)) \mapsto (a, x_1, x_2, \dots)$ 是 $\mathbb{Z} \oplus \mathbb{Z}^{(\mathbb{N})} \to \mathbb{Z}^{(\mathbb{N})}$ 的同构。因此 $M \oplus N \cong M \oplus N'$，但 $\mathbb{Z} \not\cong 0$。
:::

::: solution exr:flen-local-one-minus
1. 若$R$是局部元，而$x$与$1 - x$是非单位，则其和$1$为非单位，这不成立。反之，设$a, b$为非单位，且$a + b = u$为单位。则$x = u^{-1}a$与$1 - x = u^{-1}b$均为非单位，与假设矛盾。
2. 若$R$是局部的，则@prop:flen-local-ideal给出唯一的极大左理想$\mathfrak{m}$。反之，设$L$是唯一的极大左理想。由扎恩引理，每个左理想$\neq R$都包含在一个极大左理想中，因此包含在$L$中，因为一个不含$1$的左理想链的并集不包含$1$。单位不在$L$中。令$x \notin L$，则$Rx = R$，所以$yx = 1$对某个$y$成立。

   若$1 - xy \notin L$，则$w(1 - xy) = 1$对某个$w$成立。在右边乘以$x$：$w(x - xyx) = 0$，所以$x = 0$，这是假的。因此$1 - xy \in L$。若$y \in L$，则$xy \in L$且$1 \in L$，这是假的。所以$y \notin L$，且$zy = 1$对某个$z$成立。于是$z = z(yx) = (zy)x = x$，所以$x$是单位。因此$L$是非单位的集合，两个非单位的和仍是非单位。
:::

::: solution exr:flen-length-two
具有这些因子的 $\mathbb{Z}$ 模有一个子模 $N \cong \mathbb{Z}/p$ 包含 $M/N \cong \mathbb{Z}/p$。因此有 $p^2M = 0$ 和 $|M| = p^2$，而 $M$ 是 $\mathbb{Z}/p^2$ 或 $(\mathbb{Z}/p)^2$。第一个是不可分解的，因为它的子模构成一条链；第二个则不是。对于 $k[x]$，$M$ 是 $k^2$ 与 $x$ 的作用由矩阵 $A$ 和 $A^2 = 0$ 给出。如果 $A = 0$，则有 $M \cong (k[x]/(x))^2$。如果 $A \neq 0$，则有 $M \cong k[x]/(x^2)$，它是不可分解的，因为其唯一保持 $A$ 的直线是 $\ker A$。
:::

::: solution exr:flen-remak1911
1. 阶为$4$的不可分解子群是循环群，因为$(\mathbb{Z}/2)^2$是可分解的。循环群是$\langle (1, 0) \rangle$和$\langle (1, 1) \rangle$，且二者都包含$(2, 0)$。阶为$2$的直因子不能包含$(2, 0)$，因此它是$\langle (0, 1) \rangle$或$\langle (2, 1) \rangle$。每一对都成立。
2. $\langle (0, 1) \rangle \neq \langle (2, 1) \rangle$，但两者都是 $\cong \mathbb{Z}/2$。
3. 有限阿贝尔群是长度有限的$\mathbb{Z}$-模，其子群就是它的子模。因此@thm:flen-krull-schmidt给出了不可分解因子的唯一性。
:::

::: solution exr:flen-lam2001
1. 将$a \neq 0$代入$I$。对于$b \in I$、$af(b) = f(ab) = bf(a)$，所以$f(b) = qb$与$q = f(a)/a$。如果$I = (a)$，则$qa \in (a)$，所以$q \in R$。
2. 对于$I = 6\mathbb{Z}$、$\operatorname{End}(I) \cong \mathbb{Z}$和$3 + (-2) = 1$。对于$I = (2, 1 + \sqrt{-5})$、$I^2 = (2)$。由$qI \subseteq I$得$2qR = qI^2 \subseteq I^2 = 2R$，所以$q \in R$，且$\operatorname{End}(I) \cong R$。再次对$3 + (-2) = 1$使用非单位$3$和$-2$。
3. $(2, 1), (3, 2)$ 的行列式是 $1$，因此是 $M = N_1 \oplus N_2$。$(2, 1), (0, 1)$ 的行列式是 $2$，因此 $N_1 \oplus M'$ 在 $M$ 中的索引是 $2$。$(3, 2), (0, 1)$ 的行列式是 $3$，因此 $N_2 \oplus M'$ 的索引是 $3$。该引理不适用，因为 $\operatorname{End}(M_1) \cong \mathbb{Z}$ 不是局部的。
:::

::: solution exr:flen-compute
1. 且 2. 不变因子的乘积是 $n$。因此，由 @thm:flen-length-additive 和 @prop:flen-zn-length 可知，长度是 $n$ 的素因子个数，这些因子是这些素因子的 $\mathbb{Z}/p$。$n = 128$ 有最多的群，$15$ 是 $7$ 的划分。
3. $x^{15} - 1 = (x + 1)(x^2 + x + 1)(x^4 + x + 1)(x^4 + x^3 + 1)(x^4 + x^3 + x^2 + x + 1)$ 除以 $\mathbb{F}_2$，因此长度是 $5$。除以 $\mathbb{F}_3$，再除以 $x^8 - 1 = (x - 1)(x + 1)(x^2 + 1)(x^2 + x + 2)(x^2 + 2x + 2)$，因此长度是 $5$。
:::

::: solution exr:flen-lean
指数是$3$，因为$2^3 = 8 = 0$。

```lean
example : IsNilpotent (2 : ZMod 8) := ⟨3, by decide⟩
```
:::
