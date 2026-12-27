---
title: 小群方法
---

本书的许多群是半直积$G = A \rtimes H$，其中$A$为阿贝尔群：二面体群、$A_4$、$S_4$、$F_{20}$以及仿射群。对于这些群，克利福德对应关系成为完整的构造方法。$A$的特征均为线性特征，且$H$对它们进行置换。每个轨道及其稳定子群的不可约特征，共同构成$G$的不可约特征。

## 方法

设$A$是$G$的阿贝尔正规子群，$H$是一个满足$A \cap H = 1$且$AH = G$的子群。由A3可得@thm:sdp-internal-semidirect、$G \cong A \rtimes H$，且每个$g \in G$都可以写成$ah$，其中$a \in A$、$h \in H$唯一确定。令$\hat A = \operatorname{Irr}(A)$，它是由$|A|$个线性特征组成的集合（@thm:rgal-abelian-degree-one，@thm:chor-basis）。群$H$通过${}^h\lambda(a) = \lambda(h^{-1}ah)$作用在$\hat A$上。由于$A$是阿贝尔的，$A$中的每个元素都固定$\lambda$中的每个元素。所以$I_G(\lambda) = AH_\lambda$，其中$H_\lambda$是$\lambda$在$H$中的稳定子。

::: theorem thm:mck-little-group (小群方法) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
设$G = A \rtimes H$，其中$A$是阿贝尔群。设$\lambda_1, \dots, \lambda_r$为$H$作用在$\hat A$上的轨道的代表。设$H_i$是$\lambda_i$在$H$中的稳定子，并设$G_i = AH_i$。

1. 函数$\tilde\lambda_i(ah) = \lambda_i(a)$，对于$a \in A$和$h \in H_i$，是$G_i$的线性特征。
2. 对于$\rho \in \operatorname{Irr}(H_i)$，在$G_i$上定义$\tilde\rho(ah) = \rho(h)$。则$\theta_{i, \rho} = \operatorname{Ind}_{G_i}^G(\tilde\lambda_i\tilde\rho)$不可约，次数为$[H : H_i]\rho(1)$。
3. $G$的每个不可约特征都恰好是一个$(i, \rho)$的$\theta_{i, \rho}$。
:::

子群$H_i$是小群，该定理称为**小群方法**。它可追溯到 Wigner 和 Mackey [@serre1977，第8.2节]。

::: proof
第一部分中，设$a, a' \in A$和$h, h' \in H_i$。则$(ah)(a'h') = a(ha'h^{-1}) \cdot hh'$，且$\lambda_i(ha'h^{-1}) = {}^{h^{-1}}\lambda_i(a') = \lambda_i(a')$，因为$h^{-1} \in H_i$。所以$\tilde\lambda_i$是乘性的。函数$\tilde\rho$是$\rho$沿$G_i \to G_i/A \cong H_i$的提升，因此由@prop:ctab-lift可知它是不可约的。

由第6.4节，$I_G(\lambda_i) = G_i$。由@prop:mck-clifford-correspondence可知，只需证明$\rho \mapsto \tilde\lambda_i\tilde\rho$是从$\operatorname{Irr}(H_i)$到$\operatorname{Irr}(G_i \mid \lambda_i)$的双射。由于$|\tilde\lambda_i(g)| = 1$，$\tilde\lambda_i\tilde\rho$的范数等于$1$的范数$\tilde\rho$。因此$\tilde\lambda_i\tilde\rho$不可约，且其在$A$上的限制是$\rho(1)\lambda_i$。该映射是一对一的，因为$\tilde\lambda_i$没有零点。令$\eta \in \operatorname{Irr}(G_i \mid \lambda_i)$。特征$\lambda_i$在$G_i$中不变，所以$\operatorname{Res}_A\eta = e\lambda_i$由@thm:mck-clifford得出。于是$\eta' = \eta\overline{\tilde\lambda_i}$不可约，且$\eta'(a) = e = \eta'(1)$对$a \in A$成立。因此$A \subseteq \ker\eta'$（@def:ctab-kernel），且$\eta' = \tilde\rho$对某个$\rho \in \operatorname{Irr}(H_i)$成立，由@prop:ctab-lift得。故$\eta = \tilde\lambda_i\tilde\rho$。

第三部分，设$\chi \in \operatorname{Irr}(G)$。某个$\lambda \in \hat A$是$\operatorname{Res}_A\chi$的组成部分。由@thm:mck-clifford可知，这些组成部分构成一个轨道，因此$\chi$恰好覆盖一个$\lambda_i$。于是由上述双射可知，$\chi = \theta_{i, \rho}$对唯一的$\rho$成立。
:::

度数验证计数。$\lambda_i$的轨道有$[H : H_i]$个元素，所以
$$ \sum_{i, \rho}\theta_{i, \rho}(1)^2 = \sum_i [H : H_i]^2\sum_{\rho}\rho(1)^2 = \sum_i [H : H_i]^2|H_i| = |H|\sum_i [H : H_i] = |H|\,|A|, $$
这就是$|G|$，正如@cor:chor-sum-squares所要求的。

## 四个例子

二面体群。这里$D_n = C_n \rtimes \langle s \rangle$，且$s$将$\lambda_k$映到$\lambda_{-k}$（第6.3节）。当$n$为奇数时，轨道是$\{\lambda_0\}$和$(n - 1)/2$对。固定的$\lambda_0$的小群为$C_2$，给出$2$个一维特征标，每一对给出一个次数为$2$的特征标。当$n$为偶数时，$\lambda_{n/2}$也被固定。这给出$4$个一维特征标和$(n - 2)/2$个次数为$2$的特征标。当$n = 6$时，$4 + 2 \cdot 4 = 12$。

群$A_4 = V_4 \rtimes \langle (1\ 2\ 3) \rangle$。在$\hat V_4$上的轨道是$\{1\}$和$\{\mu_1, \mu_2, \mu_3\}$（第6.4节）。第一个轨道的小群是$C_3$，它有$3$个线性特征标，这些特征标给出$1, \lambda, \bar\lambda$。第二个轨道的小群是$1$，给出$\operatorname{Ind}_{V_4}^{A_4}\mu_1 = \psi$，其次数为$3$。

群$S_4 = V_4 \rtimes S_3$，其中$S_3$是点$4$的稳定子。轨道$\{1\}$的小群为$S_3$，其特征标为$1, \operatorname{sgn}$，次数为$2$的特征标提升为$1$、$\operatorname{sgn}$和$\chi_2$。轨道$\{\mu_1, \mu_2, \mu_3\}$的小群阶为$2$，它的两个特征标给出两个次数为$3 \cdot 1 = 3$的特征标，即$\chi_3$和$\chi_3'$。次数为$1, 1, 2, 3, 3$，即第4章的表。

这个群$F_{20} = T \rtimes C_4$，其$C_4 = \{x \mapsto ax\}$。如第6.3节所述，$x \mapsto ax$将特征标$\theta_c(x \mapsto x + b) = \zeta^{cb}$映到$\theta_{c/a}$。对于$a = 2$，这是$c \mapsto 3c$，即循环$1 \to 3 \to 4 \to 2 \to 1$（@fig:mck-little-group）。轨道$\{\theta_0\}$给出$C_4$的$4$个线性特征标，而其余四个特征标的轨道具有小群$1$，它给出一个次数为$4$的特征标。

::: figure fig:mck-little-group {fig=a8-mck-little-group width=0.8}
$T \cong C_5$的五个特征标$\theta_c$，标在单位圆上的值$\theta_c(x \mapsto x + 1) = \zeta^c$处。$F_{20}$中的元素$x \mapsto 2x$将$\theta_c$映到$\theta_{3c}$，箭头表示这个$4$-循环。所以$C_4$有两个轨道：$\{\theta_0\}$，其小群为$C_4$；以及其余四个特征标，其小群为$1$。
:::

## 有限域的仿射群

设$F$是一个含$q$个元素的有限域。仿射群$\operatorname{Aff}(F)$是$F$上的映射$x \mapsto ax + b$构成的群，其中$a \ne 0$，其阶为$q(q - 1)$。平移构成一个阿贝尔正规子群$A \cong (F, +)$，而映射$x \mapsto ax$构成一个补群$H \cong F^{\times}$。

::: proposition prop:mck-affine-group (仿射群) {lean="none: the statement lists the irreducible characters of the affine group of a finite field, which needs the little group method and is left to a later pass"}
设 $q \ge 3$。群 $\operatorname{Aff}(F)$有 $q - 1$个线性特征标，它们在平移下是 $1$的，还有一个度数为 $q - 1$的不可约特征标 $\psi_{q-1}$。它在 $1$处取值为 $q - 1$，在每个平移 $x \mapsto x + b$（满足 $b \ne 0$）处取值为 $-1$，在每个满足 $a \ne 1$的映射处取值为 $0$。
:::

::: proof
设$\tau$是$(F, +)$的一个不同于$1$的线性特征。由$|\hat A| = q \ge 2$可知它存在。对$c \in F$，令$\tau_c(b) = \tau(cb)$。若$\tau_c = \tau_{c'}$，其中$c \ne c'$，则对所有$b$有$\tau((c - c')b) = 1$，且$(c - c')b$遍历$F$，于是$\tau = 1$。这是错误的。因此这$q$个特征$\tau_c$互不相同，且$\hat A = \{\tau_c : c \in F\}$。

设$h$是$x \mapsto ax$，$t_b$是映射$x \mapsto x + b$。则$h^{-1}t_bh = t_{a^{-1}b}$，所以${}^h\tau_c = \tau_{c/a}$。$H$的轨道是$\{\tau_0\}$，其小群为$H$；以及由$c \ne 0$的$q - 1$个特征标$\tau_c$组成的集合，其小群为$1$。由@thm:mck-little-group可知，第一个轨道给出阿贝尔群$H$的$q - 1$个线性特征标，提升到$G$。第二个轨道给出$\psi_{q-1} = \operatorname{Ind}_A^G\tau_1$，次数为$q - 1$。

关于这些值，$A$是正规的，因此由@thm:indr-induced-character知，在$A$之外$\psi_{q-1} = 0$。映射$x \mapsto ax$代表$A$的陪集，因此由第6.2节的陪集形式$(\ast)$，
$$ \psi_{q-1}(t_b) = \sum_{a \ne 0}\tau(a^{-1}b) = \sum_{c \ne 0}\tau(c) = -1 \qquad (b \ne 0), $$
因为 $\sum_{c \in F}\tau(c) = |F|\langle \tau, 1 \rangle = 0$。
:::

对于$q = 5$，这又是$F_{20}$的表。对于$q = 7$，$\operatorname{Aff}(\mathbb{Z}/7)$的阶为$42$，有$6$个线性特征标和一个次数为$6$的特征标，且$6 \cdot 1 + 36 = 42$。该群作用在$\mathbb{Z}/7$的$7$个点上（@fig:mck-affine）。$0$的稳定子是$H$，它对其余$6$个点的作用与$F^{\times}$对自身的作用相同，没有不动点。所以该作用是双传递的，由@thm:indr-doubly-transitive知$\psi_6 = \pi - 1$。

::: figure fig:mck-affine {fig=a8-mck-affine width=0.95}
$\mathbb{Z}/7$的仿射群作用在$7$个点上。左图：平移$x \mapsto x + 1$移动每个点，构成一个$7$-循环。右图：映射$x \mapsto 3x$固定$0$，并把其余六个点按循环$1 \to 3 \to 2 \to 6 \to 4 \to 5 \to 1$移动，因为$3$生成$(\mathbb{Z}/7)^{\times}$。
:::

::: check chk:mck-little-group
1. 用小群方法求$D_4$的不可约特征标的次数。
2. 设$G = A \times H$是直积，且$A$是阿贝尔群。轨道和小群是什么？
3. $\operatorname{Aff}(F)$有多少个不可约特征？与它的类数比较。
:::
