---
title: 答案与解法
---

## 自我检测

::: answer chk:artw-matrix-rings
1. 六．由@prop:artw-left-ideals可知，它们与$\mathbb{F}_3^2$的子空间相匹配：$0$，整个空间以及$(9 - 1)/2 = 4$条直线。
2. 行中第三个元素均为$0$的矩阵，即其第三列是$0$。
3. $\mathbb{Z}/6$不是单环，因为$(2)$是除$0$之外的真理想。$\mathbb{Z}/7$是域，所以是单环。
:::

::: answer chk:artw-simple-rings
1. 由@prop:artw-matrix-ideals，它就是$n$中所有元素的最大公因数$M_2(n\mathbb{Z})$，所以是$M_2(3\mathbb{Z})$。
2. 由@thm:artw-matrix-simple，$M_3(\mathbb{H})$是单环。$M_2(\mathbb{Z}/4)$不是，因为$M_2(2\mathbb{Z}/4)$是除$0$之外的真理想。
3. 它用到了$PX - XP$中的$m f_m \neq 0$，以及$f$的$\deg f$阶导数是非零常数。在特征$p$下，这两点都不成立：$\partial^p X - X \partial^p = p \partial^{p-1} = 0$，且$(x^p)' = 0$。
:::

::: answer chk:artw-wedderburn
1. $n = 3$，$D \cong \mathbb{H}$。极小左理想是第一列$\mathbb{H}^3$，又$E \cong \mathbb{H}^{\mathrm{op}}$，所以$E^{\mathrm{op}} \cong \mathbb{H}$。
2. $R \cong M_n(D)$，且单模$D^n$满足$n \dim_k D = 6$。于是$36 = n^2 \dim_k D = 6n$，所以$n = 6$，$D = k$。
3. $E = \operatorname{End}_R(R) \cong R^{\mathrm{op}}$，而由转置得$M_2(\mathbb{Q})^{\mathrm{op}} \cong M_2(\mathbb{Q})$。
:::

::: answer chk:artw-artin-wedderburn
1. 三个：$\mathbb{C}$自身（维数为$1$），以及两个因子$M_3(\mathbb{C})$各自的两个列模$\mathbb{C}^3$。两个$\mathbb{C}^3$不同构，因为不同的因子分别零化它们。
2. 由@cor:artw-closed，$5 = \sum n_i^2$，所以$5 = 1 + 1 + 1 + 1 + 1$或$5 = 4 + 1$。它是$\mathbb{C}^5$或$\mathbb{C} \times M_2(\mathbb{C})$。
3. @thm:artw-artin-wedderburn中满足$r = 1$的环，即$M_n(D)$，也就是单阿廷环。
:::

::: answer chk:artw-nilpotent
1. $(6) = \{0, 6\}$，因为$6^2 = 36 \equiv 0$。$\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$是半单的。
2. 对于$x \in L$，$xa = 3x$，因为$x E_{12} = 0$和$x E_{22} = x$。所以$La = 3L = L$。然后$e = a/3 = \begin{bmatrix} 0 & 1/3 \\ 0 & 1 \end{bmatrix}$在$L$和$ea = 3e = a$中。
3. 不是，因为它不是阿廷环：$(x) \supsetneq (x^2) \supsetneq \dots$。它是整环，所以除$0$外没有幂零理想。
:::

::: answer chk:artw-group-algebras
1. $x^8 - 1 = \Phi_1 \Phi_2 \Phi_4 \Phi_8$，所以$\mathbb{Q}[C_8] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i) \times \mathbb{Q}(\zeta_8)$。在$\mathbb{R}$上，实根$\pm 1$给出$\mathbb{R}^2$，其余$6$个根组成$3$对共轭对，所以$\mathbb{R}[C_8] \cong \mathbb{R}^2 \times \mathbb{C}^3$。
2. 共轭类的个数等于因子的个数，$4$。$G$不是阿贝尔的，因为$\mathbb{C}[G]$不可交换。
3. 一个共轭类是$\{1\}$，所以$\mathbb{C}[G]$有一个因子$\mathbb{C}$。若有两个共轭类，则$12 = 1 + n^2$，而$11$不是平方数。
:::

::: answer chk:artw-commutative
1. 在$\mathbb{Q}$上，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$给出$\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$。在$\mathbb{C}$上，它分解为四个一次因式，从而得到$\mathbb{C}^4$。
2. $x^2 + 1$在$\mathbb{F}_3$上不可约，因为$-1$不是模$3$的平方，所以该环是域$\mathbb{F}_9$。在$\mathbb{F}_2$上，$x^2 + 1 = (x + 1)^2$，因此$x + 1$是非零幂零元，该环不是半单环。
3. 当且仅当$n$无平方因子时成立。此时$\mathbb{Z}/n$是若干域$\mathbb{F}_p$的乘积。若$p^2 \mid n$，则$n/p$是非零幂零元。
:::

## 练习

::: solution exr:artw-q-m2q
1. 简单模是$\mathbb{Q}$，其中$M_2(\mathbb{Q})$的作用为$0$；还有$\mathbb{Q}^2$，其中$\mathbb{Q}$的作用为$0$。两者的自同态环都是$\mathbb{Q}$。
2. 以${}_R R = \mathbb{Q} \oplus C_1 \oplus C_2$中的$C_j$为基，它们分别是$M_2(\mathbb{Q})$的各列向量，每一列都同构于$\mathbb{Q}^2$。由维数得到$1 + 2 + 2 = 5$。
:::

::: solution exr:artw-m3h
$\dim_{\mathbb{R}} R = 9 \cdot 4 = 36$。简单模是$S = \mathbb{H}^3$，即各列向量，其中$\dim_{\mathbb{R}} S = 12$。由@thm:artw-matrix-simple得$\operatorname{End}_R(S) \cong \mathbb{H}^{\mathrm{op}}$，再由$q \mapsto \bar q$得$\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$。共有$36 / 12 = 3$个拷贝，每列对应一个。
:::

::: solution exr:artw-c-c4
$\mathbb{C}[C_4] \cong \mathbb{C}[x]/(x^4 - 1)$，且$x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$的根互不相同，所以由@thm:artw-commutative得$\mathbb{C}^4$。幂等元是$e = \frac{1}{4}(1 - ix - x^2 + ix^3)$。于是$xe = \frac{1}{4}(i + x - ix^2 - x^3) = ie$，所以$x^k e = i^k e$。因此$e \cdot e = \frac{1}{4}(1 - i \cdot i - i^2 + i \cdot i^3) e = \frac{1}{4}(1 + 1 + 1 + 1) e = e$。
:::

::: solution exr:artw-which-simple
$M_3(\mathbb{F}_5)$和$\mathbb{H}$都是单模且半单（@thm:artw-matrix-simple）。$\mathbb{Z}/7 \times \mathbb{Z}/7$是半单的，但不是单模，因为有理想$\mathbb{Z}/7 \times 0$。$T_2(\mathbb{Q})$两者都不是，因为$\mathbb{Q} E_{12}$是幂零双边理想（@thm:artw-no-nilpotent）。$A_1(\mathbb{Q})$是单模但不半单，因为它不是阿廷环（@prop:artw-weyl-simple）。$\mathbb{Z}$两者都不是。
:::

::: solution exr:artw-m2z-ideals
1. $4, 6, 10$的最大公因数是$2$，所以@prop:artw-matrix-ideals给出$M_2(2\mathbb{Z})$。
2. $BA$的各行是$A$各行的整数线性组合，因此$L$是左理想。对于$A = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix} \in L$，$A E_{21} = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$有行$(2, 0) \notin \mathbb{Z}(1, 2)$。
3. 对每个条目模$n$约化，得到一个满的环同态$M_2(\mathbb{Z}) \to M_2(\mathbb{Z}/n)$，其核为$M_2(n\mathbb{Z})$。它的理想是$M_2(m\mathbb{Z})/M_2(n\mathbb{Z})$，其中$m \mid n$，所以它恰在$n$为素数时是单环。
:::

::: solution exr:artw-r-c3
$\mathbb{R}[C_3] \cong \mathbb{R}[x]/(x^3 - 1)$，并且$x^3 - 1 = (x - 1)(x^2 + x + 1)$的第二个因式在$\mathbb{R}$上不可约。所以由@thm:artw-commutative得$\mathbb{R} \times \mathbb{C}$。取$e = \frac{1}{3}(1 + x + x^2)$，有$xe = e$和$e^2 = \frac{1}{3}(1 + x + x^2) e = e$。另一个幂等元是$1 - e = \frac{1}{3}(2 - x - x^2)$。在$\mathbb{C}$上三个根互不相同，所以$\mathbb{C}[C_3] \cong \mathbb{C}^3$，并且$\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)$。
:::

::: solution exr:artw-d4-q8
1. $r^2$是中心元，所以$e_\pm = \frac{1}{2}(1 \pm r^2)$是中心幂等元。在$\mathbb{R}[D_4] e_+$中$r^2 = 1$，而这就是$\mathbb{R}[C_2 \times C_2] \cong \mathbb{R}^4$。矩阵$\rho(r)$和$\rho(s)$满足$\rho(r)^4 = \rho(s)^2 = I$与$\rho(s)\rho(r)\rho(s)^{-1} = \rho(r)^{-1}$，并且$\rho(r)^2 = -I$。所以$\rho$在$\mathbb{R}[D_4] e_-$上有定义。由于$e_- r^2 = -e_-$，这个环由$e_-$、$e_- r$、$e_- s$、$e_- rs$张成，所以其维数至多为$4$。它的像包含$I$、$\rho(r)$、$\rho(s)$和$\rho(rs) = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，这些是$M_2(\mathbb{R})$的一组基。所以$\mathbb{R}[D_4] e_- \cong M_2(\mathbb{R})$。
2. 如同@thm:artw-sum-of-squares的证明中那样，类和构成中心的一组基。这些类是$\{1\}$、$\{r^2\}$、$\{r, r^3\}$、$\{s, sr^2\}$和$\{sr, sr^3\}$，所以这组基是$1$、$r^2$、$r + r^3$、$s + sr^2$、$sr + sr^3$。$\mathbb{R}^4 \times M_2(\mathbb{R})$的中心是$\mathbb{R}^4 \times \mathbb{R} I$，其维数同样是$5$。
:::

::: solution exr:artw-center-mnd
设$A$为中心元。由对一切$i, j$成立的$A E_{ij} = E_{ij} A$可知，$A$中非对角线的元素为$0$，对角线元素相等，所以$A = cI$。由$A (dI) = (dI) A$知，$c$与每个$d \in D$可交换。反之，这样的$cI$是中心元。对于域，同构$M_n(D) \cong M_m(D')$把中心$D$映到中心$D'$上，所以$D \cong D'$。比较关于中心的维数，得到$n^2 = m^2$。
:::

::: solution exr:artw-q-c3c3
由@alg:artw-blocks可知，$C_3 \times C_3$有$8$个阶为$3$的元素，因此$a_3 = 8/2 = 4$。$C_9$有$2$个阶为$3$的元素和$6$个阶为$9$的元素，因此$a_3 = 1$且$a_9 = 6/6 = 1$。第一个环有$5$个简单因子，第二个环有$3$个，因此它们在@thm:artw-artin-wedderburn上不同。在$\mathbb{C}$上，这两个群都是阶为$9$的阿贝尔群，因此这两个代数都是$\mathbb{C}^9$。
:::

::: solution exr:artw-brauer-fails
1. 对于$A \in R$，由于$A$是上三角矩阵，有$A E_{11} = a_{11} E_{11}$和$A E_{13} = a_{11} E_{13}$。所以这两条线都是左理想；它们维数为$1$，因此极小。
2. $\mathbb{Q} E_{11} = R E_{11}$中$E_{11}^2 = E_{11}$，并且$R(1 - E_{11})$是补空间。对于$L = \mathbb{Q} E_{13}$，$L^2 = 0$。由@sec:artw-nilpotent开头的论证，有补空间的左理想是$Re$，其中$e^2 = e \in L$，所以$e = e^2 = 0$。因此$L$没有补空间。第一行满足$L^2 \neq 0$，正如@lem:artw-brauer所要求的那样；而第二行表明这个条件不能去掉。
:::

::: solution exr:artw-weyl-char-p
由归纳法，$\partial X^m - X^m \partial = m X^{m-1}$。对于$m = p$，这是$0$，所以$X^p$与$\partial$及$X$都可交换，因而它是中心元。在$k[x]$上，$X^p$是乘以$x^p$的映射，它不是$0$，所以$X^p \neq 0$在$A$中。在$k[x]/(x^p)$上这些算子有定义，因为$\frac{d}{dx}(x^p g) = x^p g'$，而$X^p$的作用为$0$。所以双边理想$A X^p$在那里作用为$0$，而$1$不是。因此$A X^p \neq A$。
:::

::: solution exr:artw-central-idempotents
设$I$为双边理想，$e_i$是$R_i$的单位元。则$e_i I \subseteq I \cap R_i$是$R_i$的双边理想，所以它是$0$或$R_i$。由于$x = \sum e_i x$，$I = \prod_{i \in S} R_i$，其中$S = \{i : e_i I \neq 0\}$。中心幂等元$e$在简单环$R_i$中的分量$e e_i$是中心且幂等的，所以$R_i e e_i$是$0$或$R_i$。在第二种情形下，对某个$r$有$e_i = r e e_i$，且$e e_i = e_i (e e_i) = r (e e_i)^2 = r e e_i = e_i$，因为$R_i$的单位元是$e_i$。所以$e e_i$是$0$或$e_i$。因此$e = \sum_{i \in S} e_i$；它恰好不能表示为两个正交非零中心幂等元之和，当且仅当$|S| = 1$。
:::

::: solution exr:artw-dim8
1. 由@cor:artw-closed，$8 = \sum n_i^2$，其中$n_i \leq 2$。由此得到$\mathbb{C}^8$、$\mathbb{C}^4 \times M_2(\mathbb{C})$和$M_2(\mathbb{C})^2$。
2. 平凡模给出$\mathbb{C}[G]$的一个因子$\mathbb{C}$，而$M_2(\mathbb{C})^2$没有。阿贝尔的$G$给出交换的$\mathbb{C}[G]$，所以它是$\mathbb{C}^8$，出现在$C_8$、$C_4 \times C_2$和$C_2^3$的情形。
:::

::: solution exr:artw-end-infinite
$gf$和$fg$的秩至多为$f$的秩，而和的秩不超过各秩之和，所以$I$是双边理想。它包含投影到$\langle v_1 \rangle$的算子，但不包含恒等映射。设$J_m = \{f : f(W_m) = 0\}$，这是左理想，因为$(gf)(W_m) = 0$。把$W_m$映为零、在其余$v_j$上为恒等映射的映射属于$J_m$而不属于$J_{m+1}$。因此$J_0 \supsetneq J_1 \supsetneq \dots$不会终止。
:::

::: solution exr:artw-wedderburn1908
1. 设$I^a = 0$，$J^b = 0$。由$a + b - 1$个$I \cup J$中元素构成的乘积，至少有$a$个因子在$I$中，或至少有$b$个在$J$中。由于$I$和$J$都是二边的，乘积属于$I^a$或$J^b$，所以$(I + J)^{a + b - 1} = 0$。于是维数最大的幂零理想$N$包含所有幂零理想。
2. 若$(I/N)^m = 0$，则对$N^t = 0$有$I^m \subseteq N$和$I^{mt} = 0$，所以$I \subseteq N$。由@thm:artw-no-nilpotent后的注记，$A/N$除$0$外没有幂零左理想。由于$A/N$维数有限，它是阿廷环，于是@thm:artw-no-nilpotent适用。
3. $N = k E_{12}$是双边理想，且$N^2 = 0$。幂零理想的每个元素都是幂零元，而幂零上三角矩阵的对角线元素为$0$，所以它属于$k E_{12}$。因此$N$是最大的幂零理想，且$A/N \cong k \times k$，即对角线。
:::

::: solution exr:artw-artin1927
1. 链终止了，所以对某个$r$有$Ra^m = Ra^{m+1}$和$a^m = ra^{m+1}$。于是$(1 - ra)a^m = 0$，且$a^m \neq 0$，所以$ra = 1$。另外，$r \neq 0$有左逆$s$，所以$s = s(ra) = a$，且$a$是单位。
2. 幂零左理想由幂零元组成，所以它是$0$。由@thm:artw-no-nilpotent和@thm:artw-artin-wedderburn，$R \cong \prod M_{n_i}(D_i)$。对$n \geq 2$，每个$n_i = 1$，因为$E_{12}$是$M_n(D)$中的非零幂零元。
3. $\mathbb{Z}$不是阿廷环，因为$(2) \supsetneq (4) \supsetneq \dots$。
:::

::: solution exr:artw-compute
1. 例如$n = 8$给出$1, 1, 2, 4$和$(2, 3)$，$n = 12$给出$1, 1, 2, 2, 2, 4$和$(2, 5)$，$n = 24$给出$1, 1, 2, 2, 2, 4, 4, 8$和$(2, 11)$。这里$a$是$1$或$2$，即$x^n - 1$的实根个数。
2. 在$\mathbb{Q}$上有$d(n)$个因数，即约数的个数；在$\mathbb{R}$上有$a + (n - a)/2$个。它们只在$n = 1, 2, 3, 4, 6$时相等，即当$n$满足：对每个$d \mid n$，都有$\varphi(d) \leq 2$。
3. $a_d$的数值对应$d = 1, 2, 4, 8, 16$，是$(1, 1, 1, 1, 1)$对应$C_{16}$，$(1, 3, 2, 2, 0)$对应$C_8 \times C_2$，$(1, 3, 6, 0, 0)$对应$C_4 \times C_4$，$(1, 7, 4, 0, 0)$对应$C_4 \times C_2^2$，以及$(1, 15, 0, 0, 0)$对应$C_2^4$。它们彼此不同，因此@thm:artw-artin-wedderburn中的唯一性将这些环区分开来。
:::

::: solution exr:artw-lean
实例`IsSimpleRing.matrix`给出了每个单环上的结果，而域是单环。

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := inferInstance
```
:::
