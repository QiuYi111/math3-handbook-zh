---
title: 答案与解法
---

## 自测

::: answer chk:ssm-simple
1. $\mathbb{Z}/6$不是单模，因为$(2)$是子模。$\mathbb{Q}[x]/(x^2 - 2)$是单模，因为$x^2 - 2$在$\mathbb{Q}$上不可约。$\mathbb{C}[x]/(x^2 + 1)$不是单模，因为$x^2 + 1 = (x - i)(x + i)$和$(x - i)/(x^2 + 1)$是除$0$外的一个真子模。
2. 不对。上三角矩阵把$e_1$变成$e_1$的倍数，因此直线$k e_1$是一个子模。
3. $\operatorname{Ann}(e_2)$ 是第二列等于 $0$ 的矩阵集合。映射 $A \mapsto A e_2$ 将 $M_2(k)$ 映射到简单模 $k^2$，因此其核是一个极大左理想。
:::

::: answer chk:ssm-schur
1. 映射$\mathbb{Z}/p \to \mathbb{Z}/q$的像的阶同时整除$p$和$q$，因此该映射是$0$。$\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p) \cong \mathbb{Z}/p$，这是一个域。
2. 该模就是域$\mathbb{Q}(\sqrt 2)$。一个$\mathbb{Q}[x]$-线性映射与$\sqrt 2$（即$x$的作用）可交换。因此它是乘以$\mathbb{Q}(\sqrt 2)$中某个元素的映射，该环是$\mathbb{Q}(\sqrt 2)$。
3. $S \cong \mathbb{C}[x]/(p)$，其中$p$不可约，因此$p = x - \lambda$。于是$x$在$S$上的作用是$\lambda$。
:::

::: answer chk:ssm-semisimple
1. $\mathbb{Z}/30 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$是半单的。$\mathbb{Z}/12$不是，因为它的子模$(3) \cong \mathbb{Z}/4$不是半单的（@prop:ssm-sub-quotient）。
2. $0 \oplus \mathbb{Z}/2$和对角线$\{(0, 0), (1, 1)\}$。
3. 否。单群的阶是素数，而$\mathbb{Q}$除了$0$以外没有有限阶元素。因此$\mathbb{Q} \neq 0$不是若干单子模的和。
:::

::: answer chk:ssm-operators
1. 是的，特征值$1$和$2$互不相同，因此$m_A = (x - 1)(x - 2)$没有平方因子。
2. 对某个$m$，有$m_N = x^m$，且由于$N \neq 0$，有$m \geq 2$。因此$m_N$有平方因子，@thm:ssm-operator适用。
3. 是。$m_A$ 整除 $x^2 + 1$，而它在 $\mathbb{R}$ 上不可约。所以 $m_A = x^2 + 1$，没有平方因子。
:::

::: answer chk:ssm-cyclic
1. $\mathbb{C}[C_3] \cong \mathbb{C}^3$ 和 $\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\omega)$，其中 $\omega$ 是 $1$ 的一个本原立方根。
2. $\mathbb{F}_3[C_3]$不是半单的，因为$3$被$3$整除。$\mathbb{F}_2[C_3] \cong \mathbb{F}_2 \times \mathbb{F}_4$是半单的。
3. $8$的因数是$1, 2, 4, 8$，所以维数为$\varphi(d) = 1, 1, 2, 4$。
:::

::: answer chk:ssm-isotypic
1. 组成部分是$\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus 0$和$0 \oplus 0 \oplus \mathbb{Z}/3$。自同态环是$M_2(\mathbb{F}_2) \times \mathbb{F}_3$。
2. $\operatorname{soc}(\mathbb{Z}/100) = (10)$，阶为$10$。$\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2) = (2) \oplus \mathbb{Z}/2$，阶为$4$。
3. $3^2 + 1^2 = 10$.
:::

::: answer chk:ssm-rings
1. $\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$是半单的。$\mathbb{Z}/12$不是，因为它的理想就是它的子群，而$\mathbb{Z}/12$不是半单的$\mathbb{Z}$-模。
2. 两个：$\mathbb{C}^2$，其中因子$\mathbb{C}$的作用为$0$；以及$\mathbb{C}$，其中$M_2(\mathbb{C})$的作用为$0$。
3. 对于一条直线$W \subseteq k^2$，行向量都落在$W$中的矩阵构成一个左理想$L_W \cong k^2$，它是单模。这些就是单左理想。于是$M_2(k) = L_{k(1,0)} \oplus L_{k(0,1)} = L_{k(1,0)} \oplus L_{k(1,1)}$。
:::

## 练习题

::: solution exr:ssm-z12
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$。群$\mathbb{Z}/4$有唯一的最小子群$(2)$。除$0$以外的两个直和项都会包含它，因此它们不能在$0$中相交。
2. 它不是半单的，因为$\mathbb{Z}/4$不是。由@prop:ssm-socle-zn可知，基座是$(2)$。$(6)$的补群的阶是$6$，而阶为$6$的唯一子群是$(2)$，它包含$(6)$。
3. 它们模其极大理想$\mathbb{Z}/12$和$(2)$及$(3)$（@prop:ssm-simple-cyclic），因此是$\mathbb{Z}/2$和$\mathbb{Z}/3$。
:::

::: solution exr:ssm-char2
当$\operatorname{char} k \neq 2$时，因子$x - 1$和$x + 1$互不相同，由@thm:rcrt-crt得到$M \cong k[x]/(x - 1) \oplus k[x]/(x + 1)$。直和项是$x + 1$和$x - 1$在$M$中的直线。当$\operatorname{char} k = 2$时，$x^2 - 1 = (x + 1)^2$有平方因子，因此由@thm:ssm-operator可知$M$不是半单的。
:::

::: solution exr:ssm-z36
$\operatorname{soc}(\mathbb{Z}/36) = (6) = (18) \oplus (12)$，其分量的阶为$2$和$3$。$\operatorname{soc}(\mathbb{Z}/6 \oplus \mathbb{Z}/36) = \mathbb{Z}/6 \oplus (6)$。其分量为$(3) \oplus (18) \cong (\mathbb{Z}/2)^2$和$(2) \oplus (12) \cong (\mathbb{Z}/3)^2$。
:::

::: solution exr:ssm-which-simple
1. $\mathbb{Q}$作为$\mathbb{Z}$上的模不是单模，因为$\mathbb{Z} \subset \mathbb{Q}$。在$\mathbb{Q}$上它是单模，其自同态环是$\mathbb{Q}$。
2. 在$k(t)$上是单模，其自同态环是$k(t)$。在$k[t]$上则不是，因为$k[t] \subset k(t)$。
3. $x$满足$x^2 - x + 1 = 0$，而该式没有实根。因此该模是$\mathbb{R}[x]/(x^2 - x + 1) \cong \mathbb{C}$，它是单模，其自同态环是$\mathbb{C}$。
:::

::: solution exr:ssm-quaternion-matrix
1. 由@prop:ssm-matrix-simple可知$\mathbb{H}^2$是单模，其实维数为$8$。
2. 由@ex:ssm-end-column可知，自同态是右乘$\mathbb{H}$中的元素，因此该环是$\mathbb{H}^{\mathrm{op}}$。映射$q \mapsto \bar q$反转乘积，因此$\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$。
3. $\dim_{\mathbb{R}} R = 16$，以及 ${}_R R = C_1 \oplus C_2$与$C_j \cong \mathbb{H}^2$。所以共有 $2$份。
:::

::: solution exr:ssm-q-c4
1. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，因此$\mathbb{Q}[C_4] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$，维数为$1, 1, 2$。
2. $x^2 + 1$在模$3$下没有根，因此$\mathbb{F}_3[C_4] \cong \mathbb{F}_3^2 \times \mathbb{F}_9$。在模$5$下，$x^4 - 1$有四个根$1, 2, 3, 4$，因此$\mathbb{F}_5[C_4] \cong \mathbb{F}_5^4$。
3. 在特征$2$下，$x^4 - 1 = (x + 1)^4$。由@prop:ssm-socle-zn可知，基座是$(x + 1)^3$张成的直线。
:::

::: solution exr:ssm-f2-dim3
半单模是不可约的$p$所对应的模$\mathbb{F}_2[x]/(p)$的直和，且各直和项在相差同构的意义下唯一（@thm:flen-krull-schmidt）。次数不超过$3$的不可约$p$有$x$、$x + 1$、$x^2 + x + 1$、$x^3 + x + 1$和$x^3 + x^2 + 1$。次数组合共有$3$种：$1 + 1 + 1$、$1 + 2$和$3$，由此得到$4 + 2 + 2 = 8$种多项式选法：

1. 次数为$1$的有三个：$\operatorname{diag}(0,0,0)$、$\operatorname{diag}(0,0,1)$、$\operatorname{diag}(0,1,1)$、$\operatorname{diag}(1,1,1)$；
2. 一个次数为$1$，一个次数为$2$：$\operatorname{diag}(0, C)$和$\operatorname{diag}(1, C)$，其中$C$是$x^2 + x + 1$的伴随矩阵；
3. 次数为$3$的一个：即$x^3 + x + 1$和$x^3 + x^2 + 1$的伴随矩阵。
:::

::: solution exr:ssm-no-nilpotent-ideal
1. 设 $x \in I$。则 $x = xe + xf$，其中 $x - xe \in I$ 和 $xf \in J$。所以 $xf \in I \cap J = 0$，且 $x = xe$。对于 $x = e$，这得到 $e^2 = e$，以及 $I = Ie \subseteq Re \subseteq I$。
2. 若$I = Re$且$I^n = 0$，则$e = e^n \in I^n = 0$，因此$I = 0$。
3. 在$T_2(k)$中，直线$kE_{12}$是一个左理想，其平方为$0$。在$\mathbb{Z}/8$中，理想$(2)$的立方为$0$。
:::

::: solution exr:ssm-submodules-count
1. 子模就是$\mathbb{F}_p$上的子空间：即$0$、整个模和$(p^2 - 1)/(p - 1) = p + 1$条直线。
2. $\mathbb{Q}[C_6] \cong S_1 \oplus S_2 \oplus S_3 \oplus S_4$，有四个单直和项，且任意两个都不同构，因为它们的零化子$(\Phi_d)$不同。子模$N$由@prop:ssm-sub-quotient可知是半单的。由@prop:ssm-isotypic，$N$是它的各同型分量的和，且每个$N_S$位于$\mathbb{Q}[C_6]$的$S$-分量中，该分量是某个$S_i$。因为$S_i$是单的，$N_S$是$0$或$S_i$。所以$N$是若干个$S_i$的和，由此得到$2^4 = 16$。该环是交换的，所以每个子模都是理想。
:::

::: solution exr:ssm-multiplicities
$M \cong (\mathbb{Z}/2)^2 \oplus (\mathbb{Z}/3)^2 \oplus (\mathbb{Z}/5)^2$，因为$\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$，依此类推。同型分量是阶整除$2$、$3$和$5$的子群，每个的重数为$2$。$v$与$2v = 0$是$(3a, 5b, 0)$，共四个元素，即$(\mathbb{Z}/2)^2$，维数为$2$，在$\mathbb{F}_2$上。由@thm:ssm-end-isotypic，$\operatorname{End}(M) \cong M_2(\mathbb{F}_2) \times M_2(\mathbb{F}_3) \times M_2(\mathbb{F}_5)$，阶为$2^4 \cdot 3^4 \cdot 5^4 = 810000$。
:::

::: solution exr:ssm-real-blocks
1. $A = \operatorname{diag}(J, J, 1)$，其中$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。
2. $S_1$ 和 $S_2$ 简单且不相合，$\operatorname{End}(S_1) \cong \mathbb{C}$ 与 @sec:ssm-schur，以及 $\operatorname{End}(S_2) = \mathbb{R}$。因此 @thm:ssm-end-isotypic 给出 $M_2(\mathbb{C}) \times \mathbb{R}$，其实维数为 $8 + 1 = 9$。与 $A$ 可交换的矩阵是 $\mathbb{R}[x]$-线性映射的 $M$，因此它们构成一个维数为 $9$ 的空间。
3. 她们是$\operatorname{diag}(B, c)$与$c \in \mathbb{R}$和$B$一个$4 \times 4$矩阵，由四个$2 \times 2$块$aI + bJ$组成。
:::

::: solution exr:ssm-c2xc2
1. 在$\mathbb{F}_3$中，$2$是单位。对于$s = \pm 1$，$u_s = (1 + sa)/2$具有$u_s^2 = u_s$、$u_1 + u_{-1} = 1$和$u_1 u_{-1} = 0$。同样的情况也适用于$v_t = (1 + tb)/2$。因此，四个乘积$u_s v_t = (1 + sa)(1 + tb)/4$是幂等元，其和为$1$，乘积为$0$。每个$u_s v_t$张成一条直线，在该直线上，$a$的作用为$s$，$b$的作用为$t$。所以$\mathbb{F}_3[G] \cong \mathbb{F}_3^4$。
2. 设$S$为一个简单子模。由于$(1 + a)^2 = 0$，$1 + a$在$S$上的核是一个既非$0$也非零的子模，因此它就是$S$。对$1 + b$也有同样的结论。所以$S$位于$G$的不动向量中，这些不动向量构成$1 + a + b + ab = (1 + a)(1 + b)$所在的直线。这条直线就是基座。它并不是整个$\mathbb{F}_2[G]$，因此$\mathbb{F}_2[G]$不是半单的。
:::

::: solution exr:ssm-socle-essential
子模$N \neq 0$有有限长度，因此$N$中除$0$外长度最小的子模是单模。它包含于$N \cap \operatorname{soc}(M)$。若$f$在极射上是单射且$\ker f \neq 0$，则$\ker f$与极射的交集包含一个非$0$的子模，这产生矛盾。$\mathbb{Z}$-模$\mathbb{Z}$的极射为$0$，因为每个子群$n\mathbb{Z} \neq 0$都包含$2n\mathbb{Z}$。
:::

::: solution exr:ssm-tensor-split
由@prop:tnsm-cc可知，$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$。两个域的乘积是两个单理想之和，因此是半单的。它的单模是$\mathbb{C}$，其中第一个因子作用，以及$\mathbb{C}$，其中第二个因子作用。代数$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$是$\mathbb{C}[x]/(x^2)$，因为$1, x$构成一组基。除$0$之外，它唯一的真理想是$(x)$，该理想没有补理想。因此它不是半单的。
:::

::: solution exr:ssm-schur1905
1. $\rho(h) \bar X \rho(h)^{-1} = \sum_g \rho(hg) X \rho(hg)^{-1} = \bar X$，因为$hg$遍历$G$。
2. 所以 $\bar X$在简单模 $\mathbb{C}^n$上是 $\mathbb{C}[G]$-线性的，且 @prop:ssm-schur-closed给出 $\bar X = cI$。每一项的迹为 $\operatorname{tr} X$，因此 $cn = |G| \operatorname{tr} X$。
3. 这里 $n = 1$，每一项是 $X$，所以 $\bar X = 4X = (4 \operatorname{tr} X / 1) I$。
:::

::: solution exr:ssm-maschke1899
1. 对于$h \in G$，$h \bar\pi h^{-1} = \frac{1}{|G|} \sum_g (hg) \pi (hg)^{-1} = \bar\pi$，所以$\bar\pi$是$k[G]$-线性的。每一项将$V$映射到$gW = W$。对于$w \in W$，$g^{-1} w \in W$，所以$g \pi g^{-1} w = w$，且$\bar\pi w = w$。
2. 所以 $\bar\pi^2 = \bar\pi$ 的像为 $W$。然后 $V = W \oplus \ker \bar\pi$，其核是一个子模。每个子模都有一个补子模，且 @thm:ssm-equivalent 成立。
3. 这里$1/|G| = 1/2$不存在。和$\pi + g \pi g^{-1}$将$1 + g$映射到$2(1 + g) = 0$，因此它不是到$W$上的投影。
:::

::: solution exr:ssm-compute
1. 维数是$\varphi(d)$，对应$n$的每个因数$d$，每个因数对应一个。例如，$n = 12$给出$1, 1, 2, 2, 2, 4$。
2. 对于$n = 1, 3, 5, \dots, 21$，这些数是$1, 2, 2, 3, 3, 2, 2, 5, 3, 2, 6$。当$n = 3, 5, 11, 13, 19$时，这个数是$2$。这些是满足条件的素数$n$：$2$模$n$的阶为$n - 1$。
3. 十六个矩阵中，有十二个使$V_A$半单。四个例外是$\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$、$\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$、$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和$\begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$。
:::

::: solution exr:ssm-lean
这是 Mathlib 中的 `LinearMap.bijective_of_ne_zero`。

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f :=
  LinearMap.bijective_of_ne_zero h
```
:::
