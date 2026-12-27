---
title: 本章小结
---

- 每个旋转在$SO(m)$中都共轭于一个矩阵$R(\theta_1, \dots, \theta_n)$（@prop:mtor-angles）。
- $t$的幂在环面上是稠密的，当且仅当$1, x_1, \dots, x_r$在$\mathbb{Q}$（@thm:mtor-kronecker）上线性无关。
- 极大环面包含于极大阿贝尔子代数中（@prop:mtor-maximal）。$W = N(T)/T$是有限的（@prop:mtor-weyl-finite）。
- 设$G$是紧致且连通的。映射$q(gT, t) = gtg^{-1}$的度数为$|W|$。因此每个元素都位于某个极大环面内，所有极大环面彼此共轭（@thm:mtor-conjugacy），且$\exp$是满射的。
- 环面的中心化子连通（@thm:mtor-centralizer）。$T$中共轭的元素可由$W$中的元素共轭（@prop:mtor-conjugate-in-t），而$T/W$是共轭类的空间。
- 每一个根 $\alpha$ 对应一个同态 $\varphi_\alpha \colon SU(2) \to G$，一个余根 $\alpha^\vee$ 和一个反射 $s_\alpha \in W$（@thm:mtor-su2-root）。
- $W$由反射生成，$|W|$是这些室的个数（@thm:mtor-weyl-roots）。@prop:mtor-classical给出了经典群的表格。
- 奇异元素构成一个余维至少为$3$的集合（@prop:mtor-singular-codimension）。
- 对于随机的$X$，$\operatorname{ad} X$的零空间是一个极大阿贝尔子代数（@prop:mtor-random）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R(\theta_1, \dots, \theta_n)$ | 坐标平面内旋转角度为$\theta_j$的旋转 | @sec:mtor-opening |
| $T$, $\mathfrak{t}$ | 一个极大环面及其李代数 | @sec:mtor-tori |
| $X_*(T)$, $X^*(T)$ | 共特征的格与整数权重的格 | @sec:mtor-tori |
| $e^\lambda$ | 权$\lambda$的同态$T \to U(1)$ | @sec:mtor-tori |
| $N(T)$, $W$ | $T$的正规化子，以及威耳群 $N(T)/T$ | @sec:mtor-weyl-group |
| $q$ | 映射$(gT, t) \mapsto gtg^{-1}$ | @sec:mtor-conjugacy |
| $Z_G(S)$ | $S$在$G$中的中心化子 | @sec:mtor-centralizers |
| $\Phi$, $\mathfrak{g}_\alpha$ | 根，以及$\alpha$的根空间 | @sec:mtor-roots |
| $\alpha^\vee$, $s_\alpha$ | 共轭根与$\alpha$的反射 | @sec:mtor-roots |
| $\varphi_\alpha$, $n_\alpha$ | 同态 $SU(2) \to G$ of $\alpha$, 和 $J$ 的像 | @sec:mtor-roots |
| $U_\alpha$, $K_\alpha$ | $e^\alpha$在$T$中的核，及其连通分量的中心化子 | @sec:mtor-classical |
