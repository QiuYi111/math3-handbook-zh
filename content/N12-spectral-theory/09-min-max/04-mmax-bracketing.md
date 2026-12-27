---
title: 狄利克雷与诺伊曼夹逼
---

把一个区域切成若干方块。在切割线上施加狄利克雷条件会使特征值升高，施加诺伊曼条件则会使特征值降低。这些方块已知（@ex:qfrm-box，@prop:qfrm-neumann-box），因此可以夹逼出整个区域的计数函数。

设$R_1, \ldots, R_m$为$\mathbb{R}^n$中互不相交的开方块，且设$W$为$\bar R_1 \cup \cdots \cup \bar R_m$的内部。则$W \setminus (R_1 \cup \cdots \cup R_m)$包含在有限多个超平面中，是零测集，并且由限制有$L^2(W) = L^2(R_1) \oplus \cdots \oplus L^2(R_m)$。设
$$ N_D(\lambda) = \sum_{j=1}^m N(\lambda, -\Delta_{R_j}) , \qquad N_N(\lambda) = \sum_{j=1}^m N(\lambda, -\Delta^N_{R_j}) . $$

::: theorem thm:mmax-bracketing (狄利克雷-诺伊曼夹逼)
1. 如果$U \subset \mathbb{R}^n$是开集且包含每一个$R_j$，则$N_D(\lambda) \le N(\lambda, -\Delta_U)$。
2. 如果$U$是开集且$U \subset W$，那么$N(\lambda, -\Delta_U) \le N_N(\lambda)$。
3. 如果$W$是方块$R$，那么$N_D(\lambda) \le N(\lambda, -\Delta_R) \le N(\lambda, -\Delta^N_R) \le N_N(\lambda)$。
:::

::: proof
*第一部分.* 设$L_j \subset Q_{R_j}$为$-\Delta_{R_j}$的特征值小于$\lambda$的特征向量张成的空间，因此$\dim L_j = N(\lambda, -\Delta_{R_j})$（见@thm:qfrm-dirichlet-compact）。把其中的函数在$0$上取零来延拓，$L_j$中的函数就属于$Q_U$，形式也相同（见@prop:qfrm-domain-inclusion）。它们的和$u = u_1 + \cdots + u_m$（$u_j \in L_j$）构成子空间$L \subset Q_U$，维数为$N_D(\lambda)$，因为支撑互不相交。对$u \ne 0$，
$$ q_U(u) = \sum_j q_{R_j}(u_j) < \lambda \sum_j \lVert u_j \rVert^2 = \lambda \lVert u \rVert^2 , $$
因为对$u_j \ne 0$有$q_{R_j}(u_j) < \lambda \lVert u_j \rVert^2$，这由@lem:mmax-glazman的证明得到。由格拉兹曼引理得$N(\lambda, -\Delta_U) \ge N_D(\lambda)$。

*第二部分.* 由@cor:mmax-monotone和@eq:mmax-counting-mu的第2部分，有$N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_W)$。设$L \subset Q_W$为子空间，满足对$u \in L$、$u \ne 0$有$q_W(u) < \lambda \lVert u \rVert^2$。每个$u \in Q_W \subset H^1(W)$都限制到$u_j = u|_{R_j} \in H^1(R_j)$，即$-\Delta^N_{R_j}$的形式域；又因为切割是零测集，
$$ q_W(u) = \int_W |\nabla u|^2 = \sum_j \int_{R_j} |\nabla u_j|^2 . $$
设$P_j$为$-\Delta^N_{R_j}$的谱投影$E((-\infty, \lambda))$，其秩为$N(\lambda, -\Delta^N_{R_j})$。若$\dim L > N_N(\lambda)$，则映射$u \mapsto (P_1 u_1, \ldots, P_m u_m)$在$L$上的核非零，核中有一个$u \ne 0$，对每个$j$，由@eq:mmax-form-measure都有$\int_{R_j} |\nabla u_j|^2 \ge \lambda \lVert u_j \rVert^2$。相加得$q_W(u) \ge \lambda \lVert u \rVert^2$，这不可能。因此$\dim L \le N_N(\lambda)$，由格拉兹曼引理得$N(\lambda, -\Delta_W) \le N_N(\lambda)$。

*第三部分.* 第一个不等式是第1部分取$U = R$的情形。$R$的诺伊曼拉普拉斯算子在$H^1(R) \supset Q_R$上的形式是$\int_R |\nabla u|^2$，所以在形式意义下$-\Delta^N_R \le -\Delta_R$，由此得到第二个不等式。第三个不等式是第2部分的论证，把$Q_W$换成$H^1(R)$。
:::

在形式意义下，定理说的是$\bigoplus_j (-\Delta^N_{R_j}) \le -\Delta^N_R \le -\Delta_R \le \bigoplus_j (-\Delta_{R_j})$：这就是**狄利克雷-诺伊曼夹逼**（@fig:mmax-bracketing）。第1、2部分适用于任意有界开集$U$：取边长为$h$的网格立方体，凡是落在$U$内的立方体，以及凡是与$U$相交的立方体。由此导出韦伊定律（@exr:mmax-weyl-box）。

::: figure fig:mmax-bracketing {fig=n12-mmax-bracketing width=0.95}
单位正方形被切成四个边长为$\frac12$的正方形。(a) 在切割线和边界（粗线）上施加狄利克雷条件，形式域缩小，特征值升高。(b) 在切割线和边界（虚线）上不加条件，特征值降低。正方形的狄利克雷拉普拉斯算子介于两者之间。
:::

::: example ex:mmax-four-squares (单位正方形分成四块)
把$R = (0, 1)^2$切成边长为$\frac12$的四个正方形。由@ex:qfrm-box和@prop:qfrm-neumann-box，正方形的狄利克雷特征值是$\pi^2 (j^2 + k^2)$，其中$j, k \ge 1$，诺伊曼特征值是$j, k \ge 0$；每一块的特征值相同，只是把$\pi^2$换成$4\pi^2$。设$\lambda = 100$，则$\lambda / \pi^2 \approx 10.13$，$\lambda / (4\pi^2) \approx 2.53$：

- 每块有一个狄利克雷特征值低于 $100$，由 $(1, 1)$可知，故得 $N_D = 4$；
- 六个来自$(1, 1)$、$(1, 2)$、$(2, 1)$、$(2, 2)$、$(1, 3)$、$(3, 1)$；
- 正方形的诺伊曼拉普拉斯算子有十三个：这六个，再加上$(0, 0)$、$(1, 0)$、$(0, 1)$、$(2, 0)$、$(0, 2)$、$(3, 0)$、$(0, 3)$；
- 每块有四个诺伊曼特征值低于$100$，来自$(0, 0)$、$(1, 0)$、$(0, 1)$、$(1, 1)$，所以$N_N = 16$。

所以$4 \le 6 \le 13 \le 16$，正如第3部分所说。一块的第一个特征值$8\pi^2$，是正方形的第四个特征值，因此当$\lambda$略高于$8\pi^2$时，$N_D(\lambda) = N(\lambda, -\Delta_R) = 4$（插图@fig:mmax-counting）。
:::

::: figure fig:mmax-counting {fig=n12-mmax-counting width=0.95}
@ex:mmax-four-squares的计数函数，$\lambda \in [0, 400]$：$N_D$（最低），$N$是正方形的狄利克雷拉普拉斯算子，$N_N$（最高），虚线是韦伊项$\lambda / (4\pi)$。(a) 四块，边长$\frac12$。(b) 十六块，边长$\frac14$。在$\lambda$的这个范围内，夹逼界较弱；当$\lambda$很大时，两个界都趋近$\lambda / (4\pi)$（@exr:mmax-weyl-box）。
:::

::: check chk:mmax-bracketing
1. 求$(0, 2)$切成$(0, 1)$和$(1, 2)$时的$N_D(\lambda)$和$N_N(\lambda)$，并在$\lambda = 50$处检验第3部分。
2. 为什么不能用第3部分，由各块的诺伊曼算子得到正方形第一个狄利克雷特征值的下界？
:::
