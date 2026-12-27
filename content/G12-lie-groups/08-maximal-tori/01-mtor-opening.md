---
title: 旋转的角度
---

设$R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$。对角度$\theta_1, \dots, \theta_n$，令$R(\theta_1, \dots, \theta_n)$为对角线上分块为$R(\theta_1), \dots, R(\theta_n)$的矩阵。当阶数为奇数时，末尾还多出一个块，即数$1$。所以$R(\theta_1, \dots, \theta_n)$属于$SO(2n)$或$SO(2n + 1)$。具体是哪一个，取决于上下文。

::: proposition prop:mtor-angles (旋转的角度) {lean="none: the proof is long and is left to a later pass"}
1. 设$m = 2n$或$m = 2n + 1$。对每个$Q \in SO(m)$，存在$P \in SO(m)$和角，使得$P^{-1}QP = R(\theta_1, \dots, \theta_n)$。
2. 设$m = 2n + 1$。那么$R(\theta_1, \dots, \theta_n)$和$R(\theta'_1, \dots, \theta'_n)$在$SO(m)$中共轭，当且仅当它们的角在打乱顺序、改变符号以及加上$2\pi$的整数倍之后相同。
:::

::: proof
*第一部分。* 正交矩阵是正规矩阵。由@cor:spec-real-normal-form可知，存在一组标准正交基，使得$Q$在这组基下的分块只含阶为$1$和$2$的块。阶为$1$的块是$\pm 1$，阶为$2$的块是正交矩阵，它们有两个非实的特征值，所以形如$R(\theta)$。由于$\det Q = 1$，取值为$-1$的项有偶数个。其中两项构成一个块$R(\pi)$，两项$1$构成一个块$R(0)$。如果$m$是奇数，就剩下一项$1$，我们把它放在末尾。基向量就是某个正交矩阵$P$的列。如果$\det P = -1$，就把第一列变号，这样$\theta_1$就变成$-\theta_1$。当$m = 1$时，没有什么需要证明。

*第二部分。* $R(\theta_1, \dots, \theta_n)$的特征值是$1$以及成对的$e^{\pm i\theta_1}, \dots, e^{\pm i\theta_n}$。共轭矩阵有相同的特征值，重数也相同。去掉一个特征值$1$后，其余特征值确定这些成对的结构，而这些成对的结构又确定角度，至多差顺序和符号。反过来，交换两个坐标平面的矩阵对四个基向量作了两次交换，所以其行列式为$1$。设$D$为对角矩阵，它在一个平面的第二个位置上取$-1$，在最后一个位置上取$-1$，其余位置取$1$。那么$\det D = 1$，而且用$D$作共轭会改变一个角度的符号。
:::

::: example ex:mtor-shift (循环移位)
设$Q\mathbf{e}_j = \mathbf{e}_{j+1}$，其中下标$0, \dots, 4$按$5$取模。所以$(Qv)_j = v_{j-1}$。对$k = 1, 2$，令$c_k$和$s_k$为坐标分别是$\cos(2\pi jk/5)$和$\sin(2\pi jk/5)$的向量。记$\varphi = 72^\circ \cdot k$，由加法公式得
$$ Qc_k = \cos\varphi \; c_k + \sin\varphi \; s_k , \qquad Qs_k = -\sin\varphi \; c_k + \cos\varphi \; s_k . $$ {#eq:mtor-shift}
向量$c_1, s_1, c_2, s_2$和$(1, 1, 1, 1, 1)$互相垂直。所以$Q$与$R(72^\circ, 144^\circ)$共轭。正方形$Q^2$的角是$144^\circ$和$288^\circ$，即$-72^\circ$模$360^\circ$。由@prop:mtor-angles可知，$Q$与$Q^2$共轭。确实，坐标的置换$j \mapsto 2j$把一个移位变换变成另一个。
:::

对于$\mathbb{R}^5$，数对$(\theta_1, \theta_2)$的各种变式构成一个群：两种顺序，四种符号选择，共八种。它们是正方形$|\theta_1| \le \pi$的对称，其中$|\theta_2| \le \pi$。这是本章的第一个韦伊群。$SO(5)$的一个共轭类是三角形$\pi \ge \theta_1 \ge \theta_2 \ge 0$上的一个点。

::: pitfall pit:mtor-even (偶数维)
第二部分对偶数$m$不成立。在$\mathbb{R}^4$中令$A = R(90^\circ, 90^\circ)$和$B = R(90^\circ, -90^\circ)$。对于$D = \operatorname{diag}(1, 1, 1, -1)$，我们有$DAD^{-1} = B$。假设也满足$gAg^{-1} = B$，其中$g \in SO(4)$。那么$D^{-1}g$与$A$可交换。由于$A^2 = -I$，映射$D^{-1}g$关于复结构$A$在$\mathbb{R}^4$上的复结构是复线性的。因此其实行列式是复行列式的绝对值的平方，且为正数。但$\det(D^{-1}g) = -1$。在偶数维情况下，不存在最后一个向量可以取第二种符号，因此符号成对改变。
:::

本节利用矩阵的特征值。本章其余部分在每个紧连通群中寻找相同的对象$G$。它们是一个与每个共轭类相交的环面$T$，一个作用于$T$的有限群$W$，以及类的集合$T/W$。

::: check chk:mtor-opening
1. 一个旋转绕轴$u$转过$\theta$，作用于$\mathbb{R}^3$。另一个旋转绕同一轴转过$-\theta$。它们在$SO(3)$中是否共轭？
2. 映射$-I$在$\mathbb{R}^4$上旋转了哪些角度？
3. 在$SO(4)$中共轭允许两个角度发生哪些变化？共有多少种？
:::
