---
title: 舒尔引理
---

## 简单模之间的映射

同态的核与像都是子模。当源与目标都是单模时，两者各只有两种选择，这几乎不留余地（@fig:ssm-schur）。

::: theorem thm:ssm-schur (舒尔引理)
设$S$和$T$是单左$R$-模，$f : S \to T$是$R$-线性映射。则$f = 0$或$f$是同构。所以当$S \not\cong T$时$\operatorname{Hom}_R(S, T) = 0$，而$\operatorname{End}_R(S)$是除环。
:::

::: proof
核$\ker f$是$S$的子模，所以它是$0$或$S$。像$f(S)$是$T$的子模，所以它是$0$或$T$。若$\ker f = S$，则$f = 0$。否则$\ker f = 0$，所以由$S \neq 0$得$f(S) \neq 0$。于是$f(S) = T$，且$f$是单射且满射。

对于$S = T$，每一个非零$f \in \operatorname{End}_R(S)$都是双射的，其逆映射是$R$-线性的。因此，环$\operatorname{End}_R(S)$中的每一个非零元素都有逆元。该环不是$0$，因为$S \neq 0$的单位元不是$0$。所以它是一个除环。
:::

::: lean thm:ssm-schur
:::

这个结果是**施图姆引理**。它是模块理论中除环出现的原因。除环出现在简单模的自同态环中。

::: figure fig:ssm-schur {fig=a6-ssm-schur width=0.85}
简单模之间的映射$f : S \to T$。核是$0$和$S$这两个子模之一，像是$0$和$T$之一。要么$f$把$S$整个送到$0$（左），要么它是单射且满射（右）。
:::

::: example ex:ssm-end-column (列空间的自同态环)
设$D$是除环，$R = M_n(D)$，且$S = D^n$。对$d \in D$，令$\rho_d(v) = vd$。这个映射是$R$-线性的，因为$A(vd) = (Av)d$。反过来，设$f \in \operatorname{End}_R(S)$且$f(e_1) = w$。由$E_{11} e_1 = e_1$，我们得$w = f(E_{11} e_1) = E_{11} w$。所以对某个$d \in D$有$w = e_1 d$。每个$v$都是$A e_1$，其中$A$是第一列为$v$、其余各列为$0$的矩阵。所以$f(v) = A f(e_1) = A e_1 d = vd$，且$f = \rho_d$。现在$\rho_d \rho_{d'}(v) = v d' d$，所以$d \mapsto \rho_d$把乘法的顺序反了过来。因此$\operatorname{End}_R(D^n) \cong D^{\mathrm{op}}$，即反环（@def:lmod-opposite-ring）。
:::

## 代数闭域上的自同态

设$k$为一个域。一个$k$-代数$R$是具有从$k \to R$到$R$中心的环同态的环。那么一个$R$-模是一个$k$-向量空间，且每个$c \in k$通过一个$R$-线性映射作用于它，因为$c$与$R$可交换。所以$k$作为标量映射包含在$\operatorname{End}_R(S)$中。

::: proposition prop:ssm-schur-closed (代数闭域上的舒尔引理)
设$k$是代数闭域，$R$是$k$-代数，$S$是单$R$-模，且$\dim_k S$有限。则每个$R$-线性映射$f : S \to S$都是$c \cdot \mathrm{id}$形式，其中$c \in k$。所以$\operatorname{End}_R(S) = k$。
:::

::: proof
映射$f$是有限维空间$S \neq 0$上的$k$-线性映射。因为$k$是代数闭域，它的特征多项式有根$c \in k$。所以$f - c \cdot \mathrm{id}$不是单射。它是$R$-线性的，所以由@thm:ssm-schur可知它是$0$。
:::

::: lean prop:ssm-schur-closed
:::

$k$上的条件是必需的。在$\mathbb{R}$上，模$S = \mathbb{R}[x]/(x^2 + 1)$是$A = \mathbb{R}[x]$上的单模，因为$x^2 + 1$不可约。它的$A$-线性映射是形如$s \mapsto as$的映射，其中$a$属于交换环$S$（见@thm:lmod-end-of-r，其中$R = S$，因为$A$通过$S$作用）。所以$\operatorname{End}_A(S) \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$。这是一个严格大于$\mathbb{R}$的除环。在基$1, x$下，$x$的类的作用相当于按直角旋转$J$。与$J$可交换的映射是$a I + b J$，即$\mathbb{C}$在$M_2(\mathbb{R})$中的一个副本。

同样的情形也适用于群代数。循环群$C_3 = \langle g \rangle$通过$g s = u s$作用于$S = \mathbb{Q}[x]/(x^2 + x + 1)$，其中$u$是$x$的类。$S$中在$u$下不变的子空间是$0$，即一条直线，或$S$。一条直线$\mathbb{Q}s$会使$s$成为特征向量，而$u$没有有理特征值。所以$S$是单$\mathbb{Q}[C_3]$-模，并且$\operatorname{End}(S) \cong S \cong \mathbb{Q}(\omega)$在$\mathbb{Q}$上的维数为$2$，满足$\omega = e^{2\pi i/3}$。在$\mathbb{C}$上，算子$u$有两个特征值$\omega$和$\omega^2$，并且$\mathbb{C} \otimes_{\mathbb{Q}} S$分解为两条直线，每条直线的自同态环都是$\mathbb{C}$。

有限维的条件也是必需的。有理函数域$k(t)$在自身之上是单模，任何域都是如此。它在$k(t)$上的自同态就是$k(t)$中元素给出的乘法，而该自同态环严格大于$k$（@exr:ssm-which-simple）。

::: pitfall pit:ssm-schur-converse (逆命题不成立)
自同态环是除环的模不一定是单模。设$R = T_2(k)$是域$k$上的上三角矩阵环，$M = k^2$是列模。一个$R$-线性映射是与$E_{11}$、$E_{12}$和$E_{22}$可交换的矩阵$B$。第一个条件使$B$为对角矩阵，$B = \operatorname{diag}(a, b)$，第二个条件给出$a = b$。因此$\operatorname{End}_R(M) = k$是一个域。但$k e_1$是子模，所以$M$不是单模。
:::

::: check chk:ssm-schur
1. 当$p \neq q$时，求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/p, \mathbb{Z}/q)$；并求$\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p)$。
2. 求$\operatorname{End}_{\mathbb{Q}[x]}(\mathbb{Q}[x]/(x^2 - 2))$。
3. 设$S$是单$\mathbb{C}[x]$-模。为什么$x$在$S$上表现为一个标量？
:::
