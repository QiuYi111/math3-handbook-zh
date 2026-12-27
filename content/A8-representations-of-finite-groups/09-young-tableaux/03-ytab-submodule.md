---
title: 子模定理
---

本节证明$S^\lambda$在特征$\chi^\lambda$下不可约。詹姆斯的证明使用了$M^\lambda$上的一个内积以及第八章中关于行和列的引理。该证明不需要特征值。

## 一个在置换模块上的内积

给$M^\lambda$赋予使表板成为正交归一基的内积：
$$ \Big\langle \sum_{\{s\}} a_{\{s\}}\{s\}, \sum_{\{s\}} b_{\{s\}}\{s\} \Big\rangle = \sum_{\{s\}} a_{\{s\}}\overline{b_{\{s\}}} . $$
每个 $\sigma \in S_n$ 对托布利德进行置换，因此 $\langle \sigma u, \sigma v \rangle = \langle u, v \rangle$ 和 $\langle \sigma u, v \rangle = \langle u, \sigma^{-1}v \rangle$ 也是如此。当 $q$ 遍历 $C_t$ 时，$q^{-1}$ 也遍历 $\varepsilon(q^{-1}) = \varepsilon(q)$。因此
$$ \langle \kappa_t u, v \rangle = \langle u, \kappa_t v \rangle \qquad (u, v \in M^\lambda) . $$ {#eq:ytab-self-adjoint}
对于一个子模$U$，其正交补$U^\perp$是一个子模，且$M^\lambda = U \oplus U^\perp$（@cor:msk-unitary-complement）。

## 兰兰的子模定理

::: lemma lem:ytab-submodule (子模定理) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
设$t$是一个形状为$\lambda$的杨表。

1. 设 $s$ 是形状为 $\mu$ 的 $n$ 的一个杨表。如果 $s$ 的某一行中的两个数位于 $t$ 的同一列，则 $\kappa_t\{s\} = 0$。如果 $\mu = \lambda$ 且 $s$ 的某一行中没有两个数位于 $t$ 的同一列，则 $\kappa_t\{s\} = \pm e_t$。
2. 对于每一个$u \in M^\lambda$，$\kappa_t u$都是$e_t$的倍数。
3. 每个子模 $U$ ของ $M^\lambda$ 包含 $S^\lambda$ 或包含于 $(S^\lambda)^\perp$。
:::

::: proof
1. 设$a$和$b$位于$s$的同一行，并位于$t$的同一列。则$\tau = (a\ b)$位于$C_t$，且$\tau\{s\} = \{s\}$。设$p_1, \dots, p_m$是$\{1, \tau\}$在$C_t$中左陪集的代表元。由于$\varepsilon(p_i\tau) = -\varepsilon(p_i)$，
$$ \kappa_t = \sum_i \varepsilon(p_i)\,p_i(1 - \tau), \qquad \kappa_t\{s\} = \sum_i \varepsilon(p_i)\,p_i(\{s\} - \tau\{s\}) = 0 . $$
现在设$\mu = \lambda$，且$s$的同一行中没有两个数位于$t$的同一列。由@lem:symr-row-column的第2部分，对每个$i$，$s$的第$i$行中的数位于$t$的第$1, \dots, \lambda_i$列，每列一个。所以$t$的第$c$列中，$s$的每一行$1, \dots, \lambda'_c$各有一个数。让$q \in C_t$在每一列中把$s$第$i$行的数移到第$i$行。则$qt$和$s$的行相同，所以$\{s\} = q\{t\}$。由@lem:ytab-polytabloid-action，$\kappa_t\{s\} = \kappa_t q\{t\} = \varepsilon(q)e_t$。
2. 将$u$表示为表型的组合，并将第1部分应用于每一个表型。
3. 首先假设$\kappa_t u \ne 0$对某个$u \in U$和某个表$t$成立。由第2部分可知，$\kappa_t u = ce_t$满足$c \ne 0$。由于$U$是子模，故$\kappa_t u \in U$，因此$e_t \in U$。那么$U$包含每一个$\sigma e_t = e_{\sigma t}$，所以$S^\lambda \subseteq U$。否则，对所有$u \in U$和所有$t$都有$\kappa_t u = 0$。由@eq:ytab-self-adjoint知，$\langle u, e_t \rangle = \langle u, \kappa_t\{t\} \rangle = \langle \kappa_t u, \{t\} \rangle = 0$。因此$U \subseteq (S^\lambda)^\perp$。
:::

## 斯佩克特模块是不可约模块

::: theorem thm:ytab-irreducible (Specht 模是不可约的) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
设$\lambda$和$\mu$是$n$的划分。

1. $S^\lambda$是不可约的。
2. 如果存在非零同态$S^\lambda \to M^\mu$，则$\lambda \trianglerighteq \mu$。
3. $S^\lambda$的特征是$\chi^\lambda$。因此，$S^\lambda$两两不等价，且$S_n$的每一个不可约表示都恰好与其中之一等价。
:::

::: proof
1. 设$U$是$S^\lambda$的一个子模。由@lem:ytab-submodule的第3部分，$U = S^\lambda$，或$U \subseteq S^\lambda \cap (S^\lambda)^\perp = 0$。
2. 设$\theta: S^\lambda \to M^\mu$为非零同态。在第二个直和项上取值为$0$，把它延拓到$M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$。$e_t$张成$S^\lambda$，所以对某个$t$，有$\theta(e_t) \ne 0$，且$\theta(e_t) = \theta(\kappa_t\{t\}) = \kappa_t\theta(\{t\})$。把$\theta(\{t\})$写成形状$\mu$的表板之和。则对其中的某个$\{s\}$，有$\kappa_t\{s\} \ne 0$。由@lem:ytab-submodule的第1部分，$s$的同一行中没有两个数位于$t$的同一列。由@lem:symr-row-column的第1部分，用$s$替换它的填充$t$，得到$\lambda \trianglerighteq \mu$。
3. 设$\psi^\lambda$是$S^\lambda$的特征标。若$\psi^\lambda$是$\xi^\mu$的成分，则由 Maschke 定理，$M^\mu$有同构于$S^\lambda$的子模，且第2部分给出$\lambda \trianglerighteq \mu$。所以若$\psi^\lambda = \psi^\nu$，则$S^\nu \subseteq M^\nu$给出$\lambda \trianglerighteq \nu$，同样$\nu \trianglerighteq \lambda$，从而$\lambda = \nu$。现在按字典序递减排列划分，只要$\nu \triangleright \lambda$（@sec:symr-dominance），$\nu$就排在$\lambda$之前。假设对所有排在$\lambda$之前的$\nu$，都有$\psi^\nu = \chi^\nu$。由于$S^\lambda \subseteq M^\lambda$，$\psi^\lambda$是$\xi^\lambda$的成分。由@prop:symr-triangular，它是$\chi^\lambda$，或者是满足$\nu \triangleright \lambda$的$\chi^\nu$。第二种情况下有$\psi^\lambda = \chi^\nu = \psi^\nu$与$\nu \ne \lambda$，这是不可能的。所以对所有$\lambda$都有$\psi^\lambda = \chi^\lambda$。最后的断言由@thm:symr-irreducibles推出。
:::

所以$M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$，其中$S^\lambda$承载$\chi^\lambda$，$(S^\lambda)^\perp$承载$\xi^\lambda - \chi^\lambda$。当$\lambda = (2, 1)$时，$M^{(2, 1)} = \mathbb{C}^3$，且$S^{(2, 1)}$是坐标和为$0$的平面，其补空间是$(1, 1, 1)$所张成的直线。

## 有理矩阵

::: corollary cor:ytab-rational (有理表示) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$S_n$在$\mathbb{C}$上的每个不可约表示都等价于由有理数矩阵给出的表示。
:::

::: proof
由@thm:ytab-irreducible，只需处理$S^\lambda$。表板生成$S^\lambda$，所以其中一些$e_{t_1}, \dots, e_{t_d}$构成一组基。设$A$是以它们在表板基下的坐标为列的矩阵；它有整数元素，秩为$d$。选取$A$的$d$行使它们构成可逆矩阵$A_0$。对$\sigma \in S_n$，向量$\sigma e_{t_k} = e_{\sigma t_k}$有整数坐标$b$，且$b = Ac$是它在这个基下的坐标$c$。则$c = A_0^{-1}b_0$，其中$b_0$取$b$的所选行。由 Cramer 法则，$c$是有理数。
:::

本节证明在$\mathbb{Q}$上逐字成立，内积相同。在特征为$p$的域上，内积在$S^\lambda$上可能为零，定理第1部分可能不成立，第11章研究这样的域（@exr:ytab-submodule-field）。

::: check chk:ytab-submodule
1. 设 $t = 12|3$ 和 $s = 13|2$。计算 $\kappa_t\{s\}$，并验证 @lem:ytab-submodule 的第1部分。
2. 利用@thm:ytab-irreducible的第2部分，证明$M^{(2, 2)}$没有与$S^{(2, 1, 1)}$同构的子模。
3. 求$(S^\lambda)^\perp$，其中$\lambda = (n - 1, 1)$。
:::
