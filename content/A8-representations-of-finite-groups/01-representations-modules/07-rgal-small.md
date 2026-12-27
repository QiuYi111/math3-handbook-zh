---
title: 手算小群
---

我们现在找出几个小群在$\mathbb{C}$上的所有不可约表示，直到等价为止。

## 阿贝尔群

由@thm:rgal-abelian-degree-one，$C_n = \langle g \rangle$的不可约表示是一条直线，$g$在这条直线上作用为满足$\lambda^n = 1$的数$\lambda$。所以对每个$m = 0, \dots, n - 1$，都有$\lambda = \zeta^m$，且这$n$个表示两两不等价。群$C_2 \times C_2 = \{1, a, b, ab\}$有四个不可约表示，分别满足$a \mapsto \pm 1$和$b \mapsto \pm 1$。

## 这个群 $S_3$

设$V$是$S_3$的不可约表示。若$\dim V = 1$，由@prop:rgal-sign-standard知$V$是平凡表示或符号表示。现设$\dim V \ge 2$，并记$s = s_1$，于是$rs = sr^{-1}$。设$v$是$\rho(r)$的特征向量，满足$\rho(r)v = \lambda v$和$\lambda^3 = 1$，并令$w = \rho(s)v$。则
$$ \rho(r)w = \rho(rs)v = \rho(sr^{-1})v = \lambda^{-1}w, \qquad \rho(s)w = \rho(s^2)v = v. $$
所以$v$和$w$张成的子空间$U$是子表示。因为$V$不可约，$U = V$。又由$\dim V \ge 2$，向量$v$和$w$构成一组基。若$\lambda = 1$，则$r$作用为恒等映射$I$，而$s$交换$v$和$w$，所以$v + w$张成的直线是子表示，这是不可能的。因此$\lambda$等于$\omega$或$\omega^2$，且
$$ r \mapsto \begin{pmatrix} \lambda & 0 \\ 0 & \lambda^{-1} \end{pmatrix}, \qquad s \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
交换$v$和$w$后，$\lambda = \omega$变成$\lambda = \omega^2$，所以这类表示在等价意义下只有一个。三角形所在平面是不可约表示，次数为$2$（@prop:rgal-s3-irreducible），所以它就是这个表示。因此$S_3$恰好有三个不可约表示，次数分别为$1$、$1$和$2$。

## 这个群 $D_4$

同样的论证适用于$D_4$，其中$r$的阶为$4$和$srs^{-1} = r^{-1}$。@exr:rgal-linear-d4-q8找到了四个线性特征标，由$r \mapsto \pm 1$和$s \mapsto \pm 1$给出。对于任意一个次数至少为$2$的不可约$V$，向量$v$是$\rho(r)$的属于特征值$\lambda$的特征向量，$\lambda^4 = 1$和$w = \rho(s)v$张成$V$。若$\lambda = \pm 1$，则$\lambda^{-1} = \lambda$，因此$r$以标量$\lambda$作用，$v + w$的直线是一个子表示。所以$\lambda = \pm i$，两种选择均给出一个次数为$2$的表示，即@sec:rgal-examples的平方。该平方在$\mathbb{C}$上不可约：不变直线是$s = \operatorname{diag}(1, -1)$的特征线，因此是$e_1$或$e_2$的直线，而$r$将每条这样的直线映射到另一条。向量$v = (1, -i)$是$r$的属于特征值$i$的特征向量，且$sv = (1, i)$，因此该平方对应于情况$\lambda = i$。所以$D_4$有四个次数为$1$的不可约表示和一个次数为$2$的不可约表示。

## 列表完整吗？

对$S_3$和$D_4$，论证从任意一个不可约表示出发，所以列表是完整的。一般情形下，我们需要一个更好的判别方法。注意$1^2 + 1^2 + 2^2 = 6 = |S_3|$和$4 \cdot 1^2 + 2^2 = 8 = |D_4|$。第三章将证明，这在$\mathbb{C}$上总是成立，且不可约表示的个数等于共轭类的个数。

## 没有补空间的一条直线

由第二章的证明，在$\mathbb{C}$上，这些群的每个表示都是不可约表示的直和。在$\mathbb{F}_2$上，这对$C_2 = \{1, g\}$不成立。矩阵
$$ A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} $$
在$\mathbb{F}_2$上满足$A^2 = I$，所以$g \mapsto A$是$\mathbb{F}_2^2$上的表示。$e_1$张成的直线是子表示。另外两条直线分别由$e_2$和$e_1 + e_2$张成，而$A$把它们互换（@fig:rgal-triangular）。所以没有一条直线是$e_1$张成直线的补空间，$\mathbb{F}_2^2$不是不可约表示的直和。这是A6的$\mathbb{F}_2[C_2]$模，见@prop:ssm-f2-c2。第二章说明它不成立，是因为特征$2$整除$|C_2|$。

::: figure fig:rgal-triangular {fig=a8-rgal-triangular width=0.95}
矩阵$A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$作用在$\mathbb{F}_2^2$的四个点上。它固定$00$和$10$，并交换$01$和$11$。直线$\{00, 10\}$是不变的，另外两条直线$\{00, 01\}$和$\{00, 11\}$被互换，所以它们都不是不变补空间。
:::

::: check chk:rgal-small
1. 列出$C_4$在$\mathbb{C}$上的不可约表示，并指出哪些是忠实表示。
2. 在$S_3$的上述表示中，取$\lambda = \omega$，求$s r$的矩阵。
3. 求表示 $g \mapsto A$ 在 $\mathbb{F}_2$ 上的子表示。
:::
