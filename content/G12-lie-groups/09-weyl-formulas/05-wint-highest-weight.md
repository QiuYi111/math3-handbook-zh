---
title: 最高权重定理
---

哪些权重是最高权重？最高权重是否决定表示？

## 不可约表示的列表

::: theorem thm:wint-highest-weight (最高权重定理) {lean="none: the proof needs the Weyl character formula and the Peter-Weyl theorem, which this library has not stated yet"}
设$G$是紧连通李群，$T$是它的一个极大环面，并固定正根。将$V$映为其最高权重的映射，是从不可约表示（按同构分类）的集合$\widehat G$到$X^*(T)$中支配权重集合的双射。
:::

我们用$V(\lambda)$表示最高权重为$\lambda$的表示，用$\chi_\lambda$表示其特征。

::: proof
不同的表示具有不同的权重。最高权重$\lambda$决定了$\chi_V$在$T$的正则元素上的值（@thm:wint-character-formula）。这些正则元素在$T$中是稠密的，因为它们的补集是闭集且测度为$0$，而$\chi_V$是连续的。因此，$\lambda$决定了$\chi_V$在$T$和$G$上的值，从而确定了$V$（@cor:pewe-characters）。

*每个支配权重都会出现。* 假设一个支配权重$\lambda \in X^*(T)$不是任何$V \in \widehat G$的最高权重。我们寻找一个与@cor:pewe-class-functions矛盾的类函数。

对于在$G$上的连续类函数$F$，设
$$ \Lambda(F) = \frac{1}{|W|}\int_T F|_T\,A_\rho\,\overline{A_{\lambda + \rho}} \, dt . $$ {#eq:wint-functional}
由@eq:wint-class和@eq:wint-a-rho可知，$|F|_T A_\rho|^2$在$T$上的平均值为$|W|\,\lVert F \rVert^2$。因此由柯西-施瓦茨不等式得$|\Lambda(F)| \le \lVert F \rVert$。设$V \in \widehat G$的最高权重为$\mu$。则$\chi_VA_\rho = A_{\mu + \rho}$且$\mu \ne \lambda$，所以由@lem:wint-alternating得$\Lambda(\chi_V) = 0$。由@cor:pewe-class-functions知，存在$\chi_V$型函数的有限组合$s_n$，满足$\lVert F - s_n \rVert \to 0$。这些函数连续，且$\Lambda(s_n) = 0$。于是$|\Lambda(F)| = |\Lambda(F - s_n)| \le \lVert F - s_n \rVert \to 0$，从而对每个连续函数$F$都有$\Lambda(F) = 0$。

现在考虑对Weyl群的求和
$$ S_\lambda = \sum_{u \in W} e^{u\lambda} . $$ {#eq:wint-orbit-sum}
这是一个$T$上的连续函数，且在$W$作用下不变。由@cor:mtor-classes知，它是共轭类空间上的连续函数，因此可延拓为$G$上的连续类函数$F$。函数$S_\lambda A_\rho$的系数为整数且是反对称的。我们求$e^{\lambda + \rho}$的系数。当$u\lambda = \lambda + (\rho - w\rho) \ge \lambda$时，乘积$e^{u\lambda}e^{w\rho}$给出这一项。但$u\lambda \le \lambda$。所以$u\lambda = \lambda$且$w = e$。该系数是满足$u\lambda = \lambda$的$u \in W$的个数$k$，且$k \ge 1$。由@lem:wint-alternating得$\Lambda(F) = k \ne 0$。这就产生了矛盾。
:::

证明没有构造$V(\lambda)$。它表明，若没有它，这些特征就不构成完备系。第9.8节将$V(\lambda)$构造为$G$上的函数空间。

::: example ex:wint-lists (一些群的列表)
- *$SU(2)$。* 支配权重是满足$m \ge 0$的$m\frac\alpha2$，且$V(m\frac\alpha2) = V_m$。这是@thm:sutw-irreducible和@thm:sutw-complete的列表。
- *$SO(3)$。* 支配权重是满足$l \ge 0$的$l\alpha$。这些是可以写成$V_m$且$m = 2l$为偶数的权重。
- *$SU(3)$。* 对每对整数$a, b \ge 0$，有一个表示$V(a, b)$，其最高权重为$a\omega_1 + b\omega_2$。
- *$U(n)$。* 对每个整数序列$\lambda_1 \ge \dots \ge \lambda_n$，有一个表示。序列$(1, \dots, 1)$对应行列式，$(-1, \dots, -1)$对应其逆。
:::

设$G$是半单的。$V(\lambda)$的微分是复李代数$\mathfrak{g}_{\mathbb{C}}$的一个不可约模，其权重相同。因此它是A9的模$L(\lambda)$。代数$\mathfrak{g}_{\mathbb{C}}$对$P$的每个支配权重都有一个有限维不可约模。群只保留$X^*(T)$中的那些。由@prop:wint-lattices可知，格$X^*(T)$在$P$中的指数有限。第10章表明，这个指数是$G$的基本群的阶。

## $V(\lambda)$的权重

$V(\lambda)$的所有权$\mu$都满足$\mu \le \lambda$。权的集合在$W$作用下不变，所以对所有的$w$都有$w\mu \le \lambda$。关于$SU(3)$，见@fig:wint-weights。

::: figure fig:wint-weights {fig=g12-wint-weights width=1.0}
表示$SU(3)$的$V(1, 1)$、$V(3, 0)$和$V(2, 2)$的维数分别为$8$、$10$和$27$。这些数字是重数。在六边形中，从一层到下一层，数值增大$1$。
:::

若$\mu$是表示$U$的一个极大权重，不必是不可约的，则$V(\mu)$包含于$U$：某个不可约部分具有权重$\mu$，且其最高权重不能更大。例如，$V(\lambda) \otimes V(\mu)$包含$V(\lambda + \mu)$。$V(\lambda)$的对偶具有权重$-\mu$，对应于$V(\lambda)$的权重$\mu$。其最高权重是$-\lambda$轨道中的主导元素。对于$U(n)$，它是$(-\lambda_n, \dots, -\lambda_1)$，而对于$SU(3)$，它是$V(a, b)^* \cong V(b, a)$。

::: pitfall pit:wint-integral (关于代数的整性或关于群的整性)
$P$中的支配权还不够。设$G = SO(3)$，$\lambda = \frac\alpha2$。则$A_{\lambda + \rho}/A_\rho = e^{i\theta/2} + e^{-i\theta/2}$是$\mathfrak{t}$上的良函数，但它不是$T$上的函数：当$\theta$增加$2\pi$时，它变号。所以要检查$\lambda$在$X_*(T)$上的值，而不只是在余根上的值。
:::

::: check chk:wint-highest-weight
1. 哪些$V(\lambda)$的$U(n)$具有维数$1$？
2. 证明$\Lambda^2\mathbb{C}^4$作为$SU(4)$的表示与其对偶表示是同构的。
3. $SU(3)$的哪个不可约表示的最高权是$\rho$？它的零权空间是什么？
:::
