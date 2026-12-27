---
title: 酉群
---

对于$U(n)$，特征是 symmetric 多项式，每个权空间继续分解，直到只剩一维空间。

## 特征

对于$\lambda = (\lambda_1, \dots, \lambda_n)$，我们记$|\lambda| = \lambda_1 + \dots + \lambda_n$。这个和可以是负数。

::: proposition prop:wint-schur ($U(n)$的特征) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
设$\lambda_1 \ge \dots \ge \lambda_n$为整数。

1. 若$z_1, \dots, z_n \in U(1)$互不相同，则
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_n)) = \frac{\det\big( z_j^{\lambda_k + n - k} \big)}{\det\big( z_j^{n - k} \big)} . $$ {#eq:wint-schur}
2. 对于$c \in U(1)$我们有$\chi_\lambda(cg) = c^{|\lambda|}\chi_\lambda(g)$。对于$k \in \mathbb{Z}$，最高权重为$(\lambda_1 + k, \dots, \lambda_n + k)$的表示是$V(\lambda) \otimes \det^k$。
3. 若$\lambda_n \ge 0$，则$\chi_\lambda$是关于$z_1, \dots, z_n$的对称齐次多项式，次数为$|\lambda|$，其系数为整数$\ge 0$。
:::

::: proof
*第一部分。* 权$\rho$的分量是$\frac{n + 1}2 - k$。设$\delta = (n - 1, \dots, 1, 0)$。则$\delta - \rho = \frac{n - 1}2(1, \dots, 1)$，且$W$固定这个向量。因此$A_{\lambda + \delta}$和$A_\delta$分别是同一个无零点函数的$A_{\lambda + \rho}$倍和$A_\rho$倍，所以商不变。这里$W$是各分量的所有置换构成的群，一个对换是一个反射。所以$\det(w)$是置换的符号，交错和$A_{\lambda + \delta}$就是定义$\det(z_j^{\lambda_k + n - k})$的那个和。

*第二部分.* 将$z_j$替换为$cz_j$。分子获得因子$c^{|\lambda| + |\delta|}$，分母获得因子$c^{|\delta|}$。如果我们把$k$加到所有$\lambda_j$上，那么分子获得因子$(z_1 \cdots z_n)^k$。

*第三部分。* 设$\mu$是$V(\lambda)$的支配权。则$\mu \le \lambda$，所以$|\mu| = |\lambda|$和$\mu_1 + \dots + \mu_{n-1} \le \lambda_1 + \dots + \lambda_{n-1}$。因此$\mu_n \ge \lambda_n \ge 0$。所以$\mu$的所有分量都$\ge 0$，且这对$\mu$的整个轨道都成立。其余由@eq:wint-character-sum给出。
:::

对于$\lambda_n \ge 0$，这些多项式称为 Schur 多项式。例如，当$n = 3$时
$$ \chi_{(2,1,0)} = z_1^2z_2 + z_1^2z_3 + z_2^2z_1 + z_2^2z_3 + z_3^2z_1 + z_3^2z_2 + 2z_1z_2z_3 . $$

## 从$U(n)$到$U(n-1)$

设$n \ge 2$，并设$U(n - 1)$是$U(n)$中形如$\operatorname{diag}(h, 1)$的矩阵组成的子群。

::: theorem thm:wint-branching (分支规则) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
在$U(n - 1)$下，$U(n)$的表示$V(\lambda)$是各$V(\mu)$的直和，其中
$$ \lambda_1 \ge \mu_1 \ge \lambda_2 \ge \mu_2 \ge \dots \ge \mu_{n-1} \ge \lambda_n , $$ {#eq:wint-interlace}
每个出现一次。
:::

::: proof
令$z_n = 1$代入@eq:wint-schur，并设$z_1, \dots, z_{n-1}$互不相同且不为$1$。令$l_k = \lambda_k + n - k$，则$l_1 > \dots > l_n$。矩阵$(z_j^{l_k})$的最后一行是$(1, \dots, 1)$。对$k = 1, \dots, n - 1$，用列$k + 1$减去列$k$。这不改变行列式，此时最后一行变为$(0, \dots, 0, 1)$。列$k < n$中的其他元素是
$$ z_j^{l_k} - z_j^{l_{k+1}} = (z_j - 1)\sum_{p = l_{k+1}}^{l_k - 1} z_j^p . $$
从每行提取因子$z_j - 1$，并利用行列式对每一列的线性性质：
$$ \det\big( z_j^{l_k} \big)_{j, k \le n} = \prod_{j < n} (z_j - 1) \cdot \sum_{p_1, \dots, p_{n-1}} \det\big( z_j^{p_k} \big)_{j, k < n} , \qquad l_{k+1} \le p_k < l_k . $$
写出$p_k = \mu_k + (n - 1) - k$。则对$p_k$的条件说明了$\lambda_{k+1} \le \mu_k \le \lambda_k$，即@eq:wint-interlace。对于$\lambda = 0$，唯一的项是$\mu = 0$。因此，@eq:wint-schur的分母是该乘积乘以$\det(z_j^{n - 1 - k})_{j, k < n}$。商是
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_{n-1}, 1)) = \sum_\mu \chi_\mu(\operatorname{diag}(z_1, \dots, z_{n-1})) . $$ {#eq:wint-branch}
两边都连续，因此这在$U(n - 1)$的整个环面上成立。一个特征决定表示（@cor:pewe-characters）。
:::

对所有$z \in U(1)^n$，@prop:wint-schur的后半部分（取$c = z_n$）给出
$$ \chi_\lambda(z_1, \dots, z_n) = \sum_\mu z_n^{|\lambda| - |\mu|}\,\chi_\mu(z_1, \dots, z_{n-1}) . $$ {#eq:wint-branch-weight}

我们再次限制在$U(n - 2)$以及依此类推直到$U(1)$，其中所有不可约表示都是一维的。

::: definition def:wint-gelfand-tsetlin (模式)
顶部行为$\lambda = (\lambda_1, \dots, \lambda_n)$的 **Gelfand-Tsetlin 模式** 是一个整数三角形，各行长度依次为$n, n - 1, \dots, 1$，第一行是$\lambda$，并且任意相邻两行满足@eq:wint-interlace。
:::

::: lean def:wint-gelfand-tsetlin
:::

所以$V(\lambda)$的维数是顶部为$\lambda$的图案的个数。根据@eq:wint-branch-weight，行依次为$r_n = \lambda, r_{n-1}, \dots, r_1$的图案属于权为$\mu$的向量，
$$ \mu_k = |r_k| - |r_{k-1}| , \qquad |r_0| = 0 . $$ {#eq:wint-pattern-weight}
$\mu$的重数是具有该权重的模式的数量。@thm:wint-branching中的$V(\mu)$两两不同。因此链$U(1) \subset \dots \subset U(n)$决定了直线，而$V(\lambda)$有一个正交基，该基包含每个模式的一个向量，且在乘以因子的意义下是唯一的。

::: example ex:wint-patterns (8维表示)
对于$\lambda = (2, 1, 0)$，第二行$(p, q)$满足$2 \ge p \ge 1 \ge q \ge 0$。由此得到$V(2, 1)$、$V(2, 0)$、$V(1, 1)$和$V(1, 0)$，以及$8 = 2 + 3 + 1 + 2$（@fig:wint-pattern）。在$SU(3)$处，权$(1, 1, 1)$为$0$，所以这是@ex:wint-characters的$8$维表示。
:::

::: figure fig:wint-pattern {fig=g12-wint-pattern width=1.0}
顶部行为$(2, 1, 0)$的八个图案，按第二行分成四组。各组是$U(2)$下$V(2, 1, 0)$的组成部分，维数分别为$2$、$3$、$1$和$2$。每个图案下方标有它的权。权$(1, 1, 1)$出现两次。
:::

## 张量幂的组成部分

群$W$置换$\theta_1, \dots, \theta_n$，所以
$$ (e^{\theta_1} + \dots + e^{\theta_n})\,A_{\lambda + \rho} = \sum_{w, j} \det(w)\,e^{w(\lambda + \rho) + w\theta_j} = \sum_{j=1}^n A_{\lambda + \theta_j + \rho} . $$ {#eq:wint-add-box}
如果$\lambda + \theta_j$不是支配的，那么$\lambda_{j-1} = \lambda_j$。这时一个对换固定$\lambda + \theta_j + \rho$，所以这一项为$0$。所以
$$ V(\lambda) \otimes \mathbb{C}^n \cong \bigoplus_j V(\lambda + \theta_j) , \qquad \text{for all } j \text{ with } \lambda + \theta_j \text{ dominant} . $$ {#eq:wint-pieri}
从$\lambda = 0$开始，重复$k$次。每一步使一个分量增加$1$，且只经过支配权。从$0$到$\lambda$这样的走法的个数$f^\lambda$，就是$V(\lambda)$在$(\mathbb{C}^n)^{\otimes k}$中的重数。由@eq:wint-squares
$$ M_k(n) = \sum_{|\lambda| = k, \, \lambda_n \ge 0} (f^\lambda)^2 . $$ {#eq:wint-paths}
对于$n = 3$和$k = 4$，$f^\lambda$对$\lambda = (4, 0, 0)$、$(3, 1, 0)$、$(2, 2, 0)$和$(2, 1, 1)$的值分别为$1$、$3$、$2$和$3$。所以$M_4(3) = 1 + 9 + 4 + 9 = 23$。平均数计的就是这些。

::: check chk:wint-unitary
1. 将$U(3)$的表示$V(1, 0, -1)$限制到$U(2)$。与@fig:wint-pattern比较。
2. 顶部行为$(1, 1, 0, 0)$的图案有多少个？这是$U(4)$的哪个表示？
3. 由@eq:wint-paths求$M_3(2)$。
:::
