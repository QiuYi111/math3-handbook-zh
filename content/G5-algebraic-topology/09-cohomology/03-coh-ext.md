---
title: 自由分解、Ext 和 Tor
---

本节用$A$的自由群表示，构造群$\operatorname{Ext}(A, G)$和$\operatorname{Tor}(A, G)$。它们衡量诸如第9.2节中的类$\sigma + \tau$这样的效应。

## 自由分解

::: definition def:coh-resolution (自由分解)
阿贝尔群$A$的**自由分解**是一个正合序列
$$ 0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0 $$ {#eq:coh-resolution}
其中$F_0$和$F_1$是自由阿贝尔群。
:::

对于循环群$\mathbb{Z}/n$（$n \ge 1$），序列$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$是自由分解；图@fig:coh-resolution画出了$n = 3$的情形。

每个阿贝尔群都有一个自由分解。设$F_0$是以$A$的元素为基的自由群，设$q$把每个基元素映到它所代表的元素（@prop:modh-quotient-of-free）。由下一条命题，它的核$F_1$是自由群；这条命题把@thm:fab-subgroup-free推广到任意秩的自由阿贝尔群。

::: proposition prop:coh-subgroup-free (自由阿贝尔群的子群是自由的) {lean="none: Mathlib has this result only for free abelian groups of finite rank"}
每一个自由阿贝尔群的子群都是自由的。
:::

::: proof
设$F$是基为$(e_i)_{i \in I}$的自由群，设$H \subseteq F$是子群。对$J \subseteq I$，令$F_J$为由满足$i \in J$的$e_i$张成的子群，并令$H_J = H \cap F_J$。设$P$为所有数对$(J, B)$的集合，其中$J \subseteq I$，且$B$是$H_J$的一个基。当$J \subseteq J'$且$B \subseteq B'$时，按$(J, B) \le (J', B')$规定$P$的序。数对$(\emptyset, \emptyset)$属于$P$。

设$(J_k, B_k)$是$P$中的一个链，设$J$和$B$分别为它们的并集。$B$的任意有限子集都包含在某个$B_k$中，因此$B$线性无关。$H_J$中的每个元素都是基向量$e_i$的有限和，因此它包含在某个$F_{J_k}$中，而且是$B_k$中若干元素的和。所以$(J, B)$属于$P$，并且它是该链的上界。由佐恩引理（@thm:fld-zorn），$P$有一个极大元$(J, B)$。

假设 $J \ne I$，并选取 $i \notin J$。设 $J' = J \cup \{ i \}$，且令 $c \colon F_{J'} \to \mathbb{Z}$为 $e_i$的系数。像 $c(H_{J'})$是 $\mathbb{Z}$的一个子群，因此是 $d \mathbb{Z}$的某个 $d \ge 0$。若 $d = 0$，则 $H_{J'} = H_J$，且 $(J', B)$位于 $P$之上 $(J, B)$。若 $d > 0$，则选取 $h \in H_{J'}$满足 $c(h) = d$。对于 $x \in H_{J'}$，有 $c(x) = m d$，其中 $m$为整数，且 $x - m h$位于 $H_J$中。所以 $B \cup \{ h \}$张成 $H_{J'}$。它线性无关，因为 $c$作用于 $B$和 $c(h) \ne 0$时为零。因此 $(J', B \cup \{ h \})$位于 $P$之上 $(J, B)$。在两种情况下，$(J, B)$均不是极大子群，矛盾。故 $J = I$，且 $B$是 $H_I = H$的一组基。
:::

::: figure fig:coh-resolution {fig=g5-coh-resolution width=0.85}
自由分解$0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$。第一个映射把顶行上的每个整数（顶部行）映到中间行上它的三倍。第二个映射把$3$的倍数映到$\mathbb{Z}/3$中$\bar{0}$的类，其余整数按它们所属的类$\bar{1}$和$\bar{2}$着色。
:::

## Ext 与 Tor

设$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$为自由分解，设$G$为阿贝尔群。一个映射$f \colon F_1 \to F_0$给出$f^*(\varphi) = \varphi \circ f$，作用于到$G$的同态群$\operatorname{Hom}(\cdot, G)$上。

::: definition def:coh-ext (Ext 群)
对于自由分解$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$和阿贝尔群$G$，群
$$ \operatorname{Ext}(A, G) = \operatorname{coker} \big( r^* \colon \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G) \big) $$ {#eq:coh-ext}
是$A$和$G$的 **Ext 群**。
:::

::: definition def:coh-tor (Tor 群)
对于自由分解$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$和阿贝尔群$G$，群
$$ \operatorname{Tor}(A, G) = \ker \big( r \otimes 1 \colon F_1 \otimes G \to F_0 \otimes G \big) $$ {#eq:coh-tor}
是$A$和$G$的 **Tor 群**。
:::

序列$0 \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$是正合的：在$F_0$上使$r(F_1)$为零的映射是定义在$A$上的映射。映射$r^*$不一定是满射，而$\operatorname{Ext}$正是它不满射的程度。同样，序列$F_1 \otimes G \to F_0 \otimes G \to A \otimes G \to 0$由@lem:coh-right-exact是正合的，$\operatorname{Tor}$是$r \otimes 1$不单射的程度。

::: theorem thm:coh-ext-well-defined (Ext 和 Tor 与分解的选取无关) {lean="none: this library has not stated it yet"}
设$0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$和$0 \to F'_1 \xrightarrow{r'} F'_0 \xrightarrow{q'} A' \to 0$为自由解析，设$\alpha \colon A \to A'$为一个同态。

1. 存在映射$f_0 \colon F_0 \to F'_0$和$f_1 \colon F_1 \to F'_1$，使$q' f_0 = \alpha q$和$r' f_1 = f_0 r$成立。
2. $f_1$在$\operatorname{Ext}(\cdot, G)$和$\operatorname{Tor}(\cdot, G)$上诱导的映射不依赖于$f_0$和$f_1$的选取。
3. 当$A = A'$且$\alpha = 1$时，这些映射是同构。因此，$\operatorname{Ext}(A, G)$和$\operatorname{Tor}(A, G)$在唯一同构的意义下是良定义的，而$\alpha$诱导出映射$\alpha^* \colon \operatorname{Ext}(A', G) \to \operatorname{Ext}(A, G)$和$\alpha_* \colon \operatorname{Tor}(A, G) \to \operatorname{Tor}(A', G)$。
:::

::: proof
1. 设$(e_i)$是$F_0$的一个基。由于$q'$是满射，选取$x_i \in F'_0$使$q'(x_i) = \alpha q(e_i)$，并令$f_0(e_i) = x_i$（@thm:modh-free-universal）。于是$q' f_0 = \alpha q$在基上成立，因而在$F_0$上成立。对$y \in F_1$，有$q' f_0 r(y) = \alpha q r(y) = 0$。所以$f_0 r(y)$属于$q'$的核，而这个核是单射$r'$的像。设$f_1(y)$是满足$r' f_1(y) = f_0 r(y)$的唯一元素。这个$f_1$是一个同态。
2. 设$(g_0, g_1)$是另一种选择。则$q'(f_0 - g_0) = 0$，所以$f_0 - g_0$的取值在$r'(F'_1)$中。由于$r'$是单射，存在唯一的映射$s \colon F_0 \to F'_1$使$r' s = f_0 - g_0$。则$r' s r = (f_0 - g_0) r = r' (f_1 - g_1)$，所以$s r = f_1 - g_1$。对$\varphi \in \operatorname{Hom}(F'_1, G)$，这给出$f_1^* \varphi - g_1^* \varphi = \varphi s r = r^* (\varphi s)$，它是$r^*$的像中的一个元素。所以$f_1^*$和$g_1^*$在$\operatorname{Ext}$上一致。对$x \in \operatorname{Tor}(A, G)$，即满足$(r \otimes 1)(x) = 0$的$x \in F_1 \otimes G$，我们得到$(f_1 \otimes 1)(x) - (g_1 \otimes 1)(x) = (s \otimes 1)(r \otimes 1)(x) = 0$。此外，$f_1^*$把$r'^*$的像映入$r^*$的像，$f_1 \otimes 1$把$r \otimes 1$的核映入$r' \otimes 1$的核，因为$r' f_1 = f_0 r$。所以诱导映射存在。
3. 取从第一个分解到第二个分解的映射$(f_0, f_1)$，它们在$1_A$上一致，再取反向的映射$(g_0, g_1)$。复合映射$(g_0 f_0, g_1 f_1)$位于$1_A$之上，第一个分解的恒等映射也是。由第2部分，它们诱导出同一个映射，即恒等映射。另一种顺序同理。所以诱导映射互为逆同构。由第2部分，它们不依赖于选取。
:::

::: proposition prop:coh-ext-cyclic (循环群的 Ext) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
设$A$、$A'$和$G$为阿贝尔群，且$n \ge 1$。

1. 如果$A$是自由的，那么$\operatorname{Ext}(A, G) = 0$。
2. $\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$。特别地，$\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}) \cong \mathbb{Z}/n$，且$\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$。
3. $\operatorname{Ext}(A \oplus A', G) \cong \operatorname{Ext}(A, G) \oplus \operatorname{Ext}(A', G)$.
:::

::: proof
1. 使用分解$0 \to 0 \to A \to A \to 0$。则$\operatorname{Hom}(F_1, G) = 0$。
2. 使用分解$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$。映射$\varphi \colon \mathbb{Z} \to G$由$g = \varphi(1)$给出，因此$\operatorname{Hom}(\mathbb{Z}, G) \cong G$。在这一等同下，$r^*$是$G$上乘以$n$的乘法，因为$(\varphi \circ n)(1) = n g$。其余核为$G / n G$。对于$G = \mathbb{Z}/m$，群$G / n G$由$\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$给出，依据@lem:coh-tensor-rules。
3. 两个自由分解的直和是$A \oplus A'$的自由分解。对直和的映射$r^*$是两个映射$r^*$的直和，其余核也是它们的直和。
:::

::: proposition prop:coh-tor-cyclic (循环群的 Tor) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
设$A$、$A'$和$G$为阿贝尔群，且$n \ge 1$。

1. 如果$A$是自由的，那么$\operatorname{Tor}(A, G) = 0$。
2. $\operatorname{Tor}(\mathbb{Z}/n, G) \cong \{ g \in G : n g = 0 \}$。特别地，$\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}) = 0$，且$\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$。
3. $\operatorname{Tor}(A \oplus A', G) \cong \operatorname{Tor}(A, G) \oplus \operatorname{Tor}(A', G)$.
:::

::: proof
1. 使用满足$F_1 = 0$的分解。
2. 使用分解$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$。由@lem:coh-tensor-rules的规则1，$r \otimes 1$是$G$上乘以$n$的乘法。它的核是满足$n g = 0$的$g$所成的集合。在$\mathbb{Z}$中，该集合为$0$。在$\mathbb{Z}/m$中，设$d = \gcd(m, n)$，类$[k]$满足$n k \equiv 0 \pmod m$当且仅当$(m/d) \mid k$。这些类构成一个阶为$d$的循环子群，由$[m/d]$生成。
3. 至于$\operatorname{Ext}$，以核代替余核。
:::

一个有限生成群$A$是$\mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k$（@thm:fab-structure）。所以这两个命题给出
$$ \operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k , \qquad \operatorname{Tor}(A, \mathbb{Z}) = 0 . $$ {#eq:coh-ext-z}
对于两个循环群，$\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n)$（@prop:modh-hom-cyclic），$\mathbb{Z}/m \otimes \mathbb{Z}/n$，$\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$和$\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$都是阶为$\gcd(m, n)$（@fig:coh-ext-table）的循环群。

::: figure fig:coh-ext-table {fig=g5-coh-ext-table width=0.85}
(a) 中的群$\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$和 (b) 中的群$\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$，其中$1 \le m, n \le 6$。每个格子给出群的阶，颜色越深表示阶越大。两个网格都是$\gcd(m, n)$的表格。
:::

名字$\operatorname{Ext}$来自扩张$0 \to G \to E \to A \to 0$，$\operatorname{Ext}(A, G)$对这些扩张进行分类（@exr:coh-group-extensions）。名字$\operatorname{Tor}$来自扭性：对于有限生成群$A$，$\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$是$A$的扭子群（@exr:coh-ext-tor-cyclic）。

设$A = \mathbb{Z}^m / P \mathbb{Z}^k$，其中$P$是列向量线性无关的整数矩阵（@def:modh-presentation）。则$0 \to \mathbb{Z}^k \xrightarrow{P} \mathbb{Z}^m \to A \to 0$是自由分解，且$r^*$是$P^T$的转置。因此$\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^k / P^T \mathbb{Z}^m$，且$P^T$的不变因子是$P$的。

::: check chk:coh-ext
1. 计算 $\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$ 和 $\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$。
2. 计算 $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q})$ 和 $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$。
3. 给出$\mathbb{Z}/2 \oplus \mathbb{Z}/3$关于$F_0 = F_1 = \mathbb{Z}$的自由解析。
:::
