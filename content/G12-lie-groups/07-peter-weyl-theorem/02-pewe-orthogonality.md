---
title: 矩阵元素
---

本章中，紧群是指具有群结构的紧度量空间$G$，其乘法与逆运算都是连续的。因此，它是一个紧拓扑群，其拓扑由度量给出。

- 紧致李群是一个紧致群，因为根据惠特尼定理，它是一个某$\mathbb{R}^N$的子流形，并且从那里取其距离（@prop:pou-compact-embedding）。
- 紧群的闭子群也是紧群。
- 可数无穷多个圆的乘积（配备度量$\sum_i 2^{-i}|z_i - w_i|$）以及$p$-进整数$\mathbb{Z}_p$都是紧群，但它们不是李群（@ex:gexp-small-subgroups）。

这样的群具有左 Haar 测度。对于李群，它就是@thm:lhaa-haar。对于其他紧群，我们直接采用@thm:rmk-haar中给出的存在性与唯一性；N6 只陈述了这一点，没有证明。我们将测度缩放到总质量为$1$，称之为$\mu_G$，并记为$dg$。因此$\int_G f \, dg$是$f$的平均值。有限多个非空开集的平移可以覆盖$G$，所以这样的集合具有正测度。

这个测度在$g \mapsto ga$和$g \mapsto g^{-1}$下都不变。对于$a \in G$，测度$A \mapsto \mu_G(Aa)$是左不变的，总质量为$1$，所以由唯一性可知它等于$\mu_G$。因此$A \mapsto \mu_G(A^{-1})$也是左不变的，同理它等于$\mu_G$。

$G$在$V$上的一个表示是连续同态$\rho \colon G \to GL(V)$，如@def:sutw-representation中所定义。这里$V$是复向量空间，维数为有限数$d_V > 0$。我们用$gv$表示$\rho(g)v$。两个表示之间的线性映射$S \colon V \to V'$若满足$S(gv) = gS(v)$，就称为$G$-映射；$V \cong V'$表示存在一个双射的$G$-映射。标量积在$G$上的平均值是一个不变标量积，依据是@thm:lhaa-averaging的证明，该证明只用到$\mu_G$。所以我们总是在$V$上选取一个不变标量积，并且对它关于第二个变量线性。如同@cor:lhaa-complete-reducibility，$V$是不可约表示的正交和。

我们需要 Schur 引理，证明见@prop:sutw-schur。设$V$和$V'$不可约，$S \colon V \to V'$是$G$-映射。$S$的核与像都是不变的，所以$S = 0$或$S$是双射。若$V = V'$，则$S$有一个特征值$c$。映射$S - cI$是$G$-映射，其核不等于$\ne \{0\}$，所以$S = cI$。

## 作为函数的矩阵元

::: definition def:pewe-matrix-coefficient (矩阵系数)
设$V$是紧群$G$的一个表示，带有不变标量积。对$v, w \in V$，函数
$$ \varphi_{v,w} \colon G \to \mathbb{C} , \qquad \varphi_{v,w}(g) = \langle v, gw \rangle $$ {#eq:pewe-coefficient}
是一个**表示的矩阵系数**，即关于$V$的矩阵系数。所有$\varphi_{v,w}$（其中$v, w \in V$）张成$\mathcal{M}(V) \subseteq C(G)$。有限多个表示的矩阵系数之和称为**代表函数**，$\mathcal{R}(G)$是全体代表函数组成的集合。
:::

::: lean def:pewe-matrix-coefficient
:::

若$e_1, \dots, e_d$是$V$的正交归一基，则$\varphi_{e_i, e_j}(g) = \langle e_i, ge_j \rangle$是矩阵$g$的第$(i, j)$个元素。这些$d^2$个元素张成$\mathcal{M}(V)$。同样，$\mathcal{M}(V)$是函数$g \mapsto \ell(gw)$的线性形式$\ell$的张成。因此它与标量积无关，且$\mathcal{M}(V) = \mathcal{M}(V')$当$V \cong V'$时成立。

::: proposition prop:pewe-algebra (代表函数) {lean="none: this library has matrix coefficients, but not the algebra that they span"}
$\mathcal{R}(G)$是连续函数的代数。它包含常数，且结合$f$后，包含$\bar f$、$f(ag)$和$f(ga)$，适用于$a \in G$，以及$f(g^{-1})$。每一个$f \in \mathcal{R}(G)$都是一个表示的一个矩阵系数$\langle v, gw \rangle$。
:::

::: proof
最后一个结论先说：$\sum_i \langle v_i, gw_i \rangle$是表示的正交和中$(v_i)$与$(w_i)$对应的矩阵系数。乘积是张量积中的矩阵系数，即$\langle v, gw \rangle\langle v', gw' \rangle = \langle v \otimes v', g(w \otimes w') \rangle$。平凡表示$\mathbb{C}$给出常数。在一组正交规范基中，让$g$通过共轭矩阵$\bar g$作用于$\mathbb{C}^d$。这就是共轭表示$\overline V$，它的矩阵元素是$V$的矩阵元素的共轭。接着是$\langle v, agw \rangle = \langle a^{-1}v, gw \rangle$和$\langle v, gaw \rangle = \langle v, g(aw) \rangle$。最后是$\langle v, g^{-1}w \rangle = \langle gv, w \rangle = \overline{\langle w, gv \rangle}$。
:::

::: example ex:pewe-circle-coefficients (圆周)
$S^1$是阿贝尔群，因此由 Schur 引理，每个$g$在不可约表示$V$上按标量作用，且$d_V = 1$。由@thm:gexp-continuous-smooth，连续同态$S^1 \to GL(1, \mathbb{C})$是光滑的。它们提升为$t \mapsto e^{ct}$，且$e^{2\pi c} = 1$给出$c = im$，其中$m \in \mathbb{Z}$。所以不可约表示是$z \mapsto z^m$。代表函数就是三角多项式$\sum_{|m| \le N} c_me^{imt}$。
:::

## 正交性

我们在$L^2(G)$上使用标量积$\langle f, h \rangle = \int_G \overline{f(g)}\,h(g) \, dg$，范数为$\lVert f \rVert$。连续函数的最大范数是$\lVert f \rVert_\infty$，且$\lVert f \rVert \le \lVert f \rVert_\infty$。

::: theorem thm:pewe-orthogonality (矩阵系数的正交性) {lean="none: this library has matrix coefficients, but not their orthogonality"}
设$V$和$V'$是紧群$G$的不可约表示。

1. 若$V \not\cong V'$，则$\mathcal{M}(V)$和$\mathcal{M}(V')$在$L^2(G)$中正交。
2. 对$v, w, v', w' \in V$
$$ \int_G \overline{\langle v, gw \rangle} \, \langle v', gw' \rangle \, dg = \frac{\langle v', v \rangle\langle w, w' \rangle}{d_V} . $$ {#eq:pewe-orthogonality}
:::

::: proof
设$v, w \in V$和$v', w' \in V'$。线性映射$A \colon V \to V'$（即$Ax = \langle w, x \rangle w'$）的平均值为
$$ \tilde A = \int_G gAg^{-1} \, dg , \qquad gAg^{-1}x = \langle w, g^{-1}x \rangle \, gw' = \langle gw, x \rangle \, gw' . $$ {#eq:pewe-mean-map}
左不变性给出$a\tilde Aa^{-1} = \tilde A$（对$a \in G$），所以$\tilde A$是$G$-映射。由于$\langle gw, v \rangle = \overline{\langle v, gw \rangle}$，@eq:pewe-orthogonality中的积分等于$\langle v', \tilde Av \rangle$。若$V \not\cong V'$，则$\tilde A = 0$。若$V = V'$，则$\tilde A = cI$。取迹得到$c \, d_V = \operatorname{tr} A = \langle w, w' \rangle$。所以积分等于$c\langle v', v \rangle$，正如所断言的。
:::

因此，对$V$的正交规范基$e_i$，$d_V^2$个函数$\sqrt{d_V} \, \langle e_i, ge_j \rangle$是正交规范的，且$\dim\mathcal{M}(V) = d_V^2$。单个矩阵元素的平均平方为$1/d_V$，这是必然的：一列的$d_V$个元素的绝对值的平方之和为$1$。

::: example ex:pewe-su2-entries ($SU(2)$的矩阵元素)
设$SU(2)$作用于$\mathbb{C}^2$，其中$g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix}$且$|a|^2 + |b|^2 = 1$。定理说明$a$、$b$、$\bar a$、$\bar b$两两正交，且$|a|^2$的平均值为$\frac12$。
:::

## 特征标

$V$的特征标是$\chi_V(g) = \operatorname{tr}(g|_V) = \sum_i \langle e_i, ge_i \rangle$，如@def:sutw-character中所定义。它是一个类函数，即$\chi_V(xgx^{-1}) = \chi_V(g)$，并且$\chi_V(e) = d_V$。我们有$\chi_{V \oplus V'} = \chi_V + \chi_{V'}$、$\chi_{V \otimes V'} = \chi_V\chi_{V'}$和$\chi_V(g^{-1}) = \overline{\chi_V(g)}$（即$\overline V$的特征标）。设$V^G$是$G$固定的向量组成的空间。

设$\widehat G$为$G$的不可约表示的同构类集合。我们从每一类中选取一个表示。对$V \in \widehat G$的求和，即是对这些表示的求和。

::: corollary cor:pewe-characters (特征标之间) {lean="none: Mathlib has the orthogonality of characters only for finite groups"}
设$G$是一个紧致群。

1. $\langle \chi_V, \chi_{V'} \rangle$是$1$对于$V = V'$和$0$对于$V \ne V'$在$\widehat G$中的表达。
2. $G$ 的表示 $U$ 是所有 $V \in \widehat G$ 对应的 $V$ 的 $m_V = \langle \chi_V, \chi_U \rangle$ 个副本之和。特别地，$\dim U^G = \int_G \chi_U \, dg$。
3. 特征标相同的两个表示同构。
4. $\int_G |\chi_U|^2 \, dg = \sum_V m_V^2$。因此，$U$不可约当且仅当这个平均值等于$1$。
:::

::: proof
1\\. 由@eq:pewe-orthogonality有$\langle \chi_V, \chi_V \rangle = \sum_{i,j} |\langle e_j, e_i \rangle|^2/d_V = 1$，另一种情形是定理的第1部分。

2\\. 把$U$写成不可约表示之和，设$m_V$是与$V$同构的那些不可约表示的个数。则$\chi_U = \sum_V m_V\chi_V$，由第1部分得$m_V$。对于平凡表示$V = \mathbb{C}$，个数$m_V$就是$\dim U^G$，因为非平凡不可约表示除$0$外没有固定向量。

3\\. 数$m_V$只依赖于$\chi_U$。

4\\. 这由$\chi_U = \sum_V m_V\chi_V$和第1部分得出。若干个整数的平方和等于$1$，当且仅当其中一个是$1$，其余都是$0$。
:::

::: example ex:pewe-adjoint ($SU(2)$的伴随表示)
$SU(2)$作用于其李代数的复化$\mathfrak{sl}(2, \mathbb{C})$。通过$SU(2) \to SO(3)$，这就是$SO(3)$在$\mathbb{C}^3$上的作用，所以$\chi(g) = \operatorname{tr} g$是实值的。由@ex:lhaa-trace，$\chi^2$的平均值为$1$。所以伴随表示不可约。
:::

::: pitfall pit:pewe-irreducible
在实数范围内，第4部分不成立。群$SO(2)$在$\mathbb{R}^2$上的作用没有不变直线，但$(2\cos t)^2$的平均值是$2$。在$\mathbb{C}$上，该空间是两条直线的和，其特征标分别为$e^{it}$和$e^{-it}$。
:::

从第6章我们使用旋转群的列表。由@thm:sutw-irreducible，对每个$m \ge 0$，$SU(2)$有一个$m + 1$维的不可约表示$V_m$，没有别的。它由$m$次齐次多项式组成，所以$-I$通过$(-1)^m$作用于它。因此$\widehat{SO(3)}$由$V_{2l}$组成，其中$l \ge 0$，维数为$2l + 1$。转角$\theta$在该空间上的特征标为
$$ \chi_{2l}(\theta) = 1 + 2\cos\theta + \dots + 2\cos l\theta = \frac{\sin(2l + 1)\frac\theta2}{\sin\frac\theta2} . $$ {#eq:pewe-chi}

::: check chk:pewe-orthogonality
1. 设$G$是阿贝尔紧群。@thm:pewe-orthogonality说明了什么？
2. 为什么每个非平凡不可约表示的每个矩阵系数都满足$\int_G \varphi \, dg = 0$？
3. 表示$U$满足$\int_G |\chi_U|^2 \, dg = 3$。它有多少个不可约部分？其中有两个同构吗？
:::
