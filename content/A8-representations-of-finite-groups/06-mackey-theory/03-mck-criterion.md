---
title: 麦凯的不可约性判别法
---

当诱导特征标的范数为$1$时，它是不可约的。取$K = H$，由@cor:mck-intertwining可以把范数写成按双陪集$HsH$求和的形式，每一项都是不小于$0$的整数。所以范数等于$1$当且仅当有一项等于$1$，其余各项都是零。

## 判别法

对$s \in G$，令$H_s = H \cap sHs^{-1}$。如果一个群上的两个类函数的内积为$0$，就称它们不相交。对于特征标，这意味着它们没有共同的不可约成分。

::: theorem thm:mck-criterion (麦凯的不可约性判别法) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
设$\psi$是$H$的特征标。那么$\operatorname{Ind}_H^G\psi$不可约，当且仅当下面两条都成立：

1. $\psi$是不可约的；
2. 对每个满足$s \in G$的$s \notin H$，特征标$\operatorname{Res}_{H_s}{}^s\psi$和$\operatorname{Res}_{H_s}\psi$不相交。
:::

我们称这个为**麦凯不可约性判别法**。

::: proof
设$s \notin H$。则$HsH \ne H$，且对每个$S$都有$H \backslash G/H$。所以我们可以选取$1 \in S$的一组代表元$s \in S$，满足@cor:mck-intertwining和$K = H$。取$\varphi = \psi$中的那个元素，由
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \psi \rangle_H + \sum_{t \in S,\ t \ne 1}\langle \operatorname{Res}_{H_t}{}^t\psi, \operatorname{Res}_{H_t}\psi \rangle_{H_t}. $$
每一项都是两个特征标的内积，所以由$0$，它是至少为@cor:chor-multiplicity的整数。第一项至少为$1$，因为$\psi \ne 0$。

假设$\operatorname{Ind}\psi$不可约。那么和等于$1$（@thm:chor-irreducibility），所以$\langle \psi, \psi \rangle = 1$，其余每一项都是$0$，包括$t = s$对应的那一项。这就得到了条件1和2。

反过来，假设条件1和2成立。固定一个满足$S$的集合$1 \in S$。每个满足$t \in S$的$t \ne 1$都在$H$之外，所以由条件2，它对应的项是$0$。由条件1，第一项是$1$。所以范数是$1$，从而$\operatorname{Ind}\psi$不可约。
:::

实际操作中，我们检查每个双陪集（除$H$外）中的一个$s$是否满足条件2。证明表明这样做已足够。

第一个例子中，$H$不是正规子群。设$H = \{1, (1\ 2)\}$在$S_3$中，并设$\varepsilon$为它的符号特征标。对$s = (1\ 3)$，有$sHs^{-1} = \{1, (2\ 3)\}$，所以$H_s = 1$。在平凡群上，两个限制都是平凡特征标，它们不相交。所以$\operatorname{Ind}\varepsilon$是可约的，这与第5章的结果一致：$\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$。对每个满足$\psi$的$H_s = 1$（对某个$s \notin H$），情况也是如此：诱导特征标是可约的。

## 正规子群

当$H$是正规子群时，对每个$H_s = H$都有$s$，判别法就变成了对共轭${}^s\psi$的检验，而它们是$H$的特征标（第6.2节）。

::: proposition prop:mck-normal-criterion (正规子群的判别法) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
设$H$是$G$的正规子群，$\psi$是$H$的特征标。那么$\operatorname{Ind}_H^G\psi$不可约，当且仅当$\psi$不可约，且对每个满足${}^s\psi \ne \psi$的$s \in G$，都有$s \notin H$。
:::

::: proof
因为$H$是正规子群，所以$sHs^{-1} = H$，且$H_s = H$。若$\psi$不可约，那么${}^s\psi$也不可约，而两个不可约特征标不相交当且仅当它们不同（@thm:chor-orthogonality）。所以@thm:mck-criterion中的条件2是说：对${}^s\psi \ne \psi$有$s \notin H$。
:::

满足$s$的${}^s\psi = \psi$构成一个子群，它包含$H$，即第6.4节的惯性群。命题说，如果$\psi$不可约，那么$\operatorname{Ind}\psi$不可约当且仅当这个子群是$H$。这就是@exr:indr-normal-restriction的断言。

## 三个例子

二面体群。设$D_n = \langle r, s \rangle$作用于$n$边形，线性特征标为$\lambda_k(r^j) = \zeta^{jk}$，是$C_n = \langle r \rangle$的特征标，其中$\zeta = e^{2\pi i/n}$。由于$s^{-1}rs = r^{-1}$，
$$ {}^s\lambda_k(r^j) = \lambda_k(r^{-j}) = \lambda_{-k}(r^j), $$
所以${}^s\lambda_k = \lambda_{-k}$。它与$\lambda_k$不同，当且仅当$2k \not\equiv 0 \pmod n$。所以对这些$\operatorname{Ind}\lambda_k$，$k$是不可约的，这正是第5章通过计算范数得到的结果。对$n = 5$，反射把$\lambda_1$与$\lambda_4$配对，把$\lambda_2$与$\lambda_3$配对，只固定$\lambda_0$（@fig:mck-criterion）。

::: figure fig:mck-criterion {fig=a8-mck-criterion width=0.8}
$\lambda_k$的五个线性特征标$C_5$画成单位圆上的值$\lambda_k(r) = \zeta^k$。$s$的反射$D_5$把$\lambda_k$映到$\lambda_{-k}$，即它关于实轴的镜像。两对$\{\lambda_1, \lambda_4\}$和$\{\lambda_2, \lambda_3\}$给出两个次数为$2$的不可约特征标，而固定点$\lambda_0$一个也不给出。
:::

四元数群。设$Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$，并设$H = \langle i \rangle$，它是阶为$4$的正规子群。设$\lambda$是$H$的忠实特征标，满足$\lambda(i) = i$。由于$j^{-1}ij = -i$，
$$ {}^j\lambda(i) = \lambda(-i) = -i \ne \lambda(i). $$
所以$\operatorname{Ind}_H^{Q_8}\lambda$是不可约的，次数为$2$。它是$2$的次数为$Q_8$的特征标，其中的记法见@prop:ctab-d4-q8。

阶为$20$的群。在$F_{20}$中，即$x \mapsto ax + b$上形如$\mathbb{Z}/5$的映射，设$T$为平移，满足$\theta(x \mapsto x + b) = \zeta^b$，其中$\zeta = e^{2\pi i/5}$。设$s$为$x \mapsto 2x$。那么$s^{-1}(x \mapsto x + 1)s$是$x \mapsto x + 3$，因为$3 \cdot 2 = 6 \equiv 1$。所以${}^s\theta(x \mapsto x + 1) = \zeta^3 \ne \zeta$。满足$x \mapsto ax + b$的映射$a \ne 1$把$\theta$送到这样的特征标：它在$\zeta^{a^{-1}}$处的取值是$x \mapsto x + 1$，与$\theta$不同。所以$\operatorname{Ind}_T^{F_{20}}\theta$是不可约的，次数为$4$，即第5章中表格的最后一行。

::: check chk:mck-criterion
1. 设$H$是$2$中指数为$G$的子群。证明$\operatorname{Ind}_H^G\psi$不可约，当且仅当$\psi$不可约，且对某个${}^s\psi \ne \psi$有$s \notin H$。
2. 在$D_6$中，$k$对哪些$\operatorname{Ind}_{C_6}^{D_6}\lambda_k$是不可约的？
3. 设$H \ne G$且$\psi = 1$。证明$\operatorname{Ind}_H^G 1$一定不可约。
:::
