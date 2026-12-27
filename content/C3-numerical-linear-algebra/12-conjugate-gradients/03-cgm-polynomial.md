---
title: 能量范数与多项式
---

CG 的最优性是关于向量的结论。本节把它改写成关于多项式的结论，下一节再求解这个多项式问题。

## 残差多项式

属于$\mathcal{K}_k(A, b)$的向量都可写成$q(A) b$，其中$q$是次数小于$k$的多项式。若$b = A x^{*}$，其误差为
$$ x^{*} - q(A) b = \bigl( I - A q(A) \bigr) x^{*} = p(A) e_0 , \qquad p(\lambda) = 1 - \lambda q(\lambda) . $$
与第 11 章一样，设$\mathcal{P}_k^0$为次数不超过$k$、满足$p(0) = 1$的实多项式$p$的集合。每个$p \in \mathcal{P}_k^0$都可以这样得到，所以最优性@eq:cgm-pythagoras表明$\lVert e_k \rVert_A = \min_{p \in \mathcal{P}_k^0} \lVert p(A) e_0 \rVert_A$。这是@prop:itm-cg-polynomial的前一半，其中 C1 用$\mathcal{P}_k$表示$\mathcal{P}_k^0$。

记$e_0 = \sum_i c_i u_i$，其中$u_i$是$A$的正交归一特征向量。则
$$ \lVert p(A) e_0 \rVert_A^{2} = \sum_{i = 1}^{n} \lambda_i c_i^{2} \, p(\lambda_i)^{2} . $$ {#eq:cgm-weighted}
所以 CG 求解的是以特征值为自变量的多项式加权最小二乘问题，权重为$\lambda_i c_i^{2}$。C1 的界@eq:itm-cg-minmax把加权和换成最大的$p(\lambda_i)^{2}$：
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \min_{p \in \mathcal{P}_k^0} \max_{i} \lvert p(\lambda_i) \rvert . $$ {#eq:cgm-minmax}
右边与$b$无关。对每个$k$，都存在一个使等号成立的起点，所以@eq:cgm-minmax是只用特征值的位置（@greenbaum1997）所能得到的最佳界。

## 零点就是 Ritz 值

步骤$k$的多项式$p_k$，结合$e_k = p_k(A) e_0$，具有简洁的描述。由@eq:cgm-galerkin可知，$r_k = p_k(A) b$是$v_{k + 1}$的倍数。第10章已证明$v_{k + 1}$是$\pi_k(A) v_1$的倍数，其中$\pi_k$是Lanczos矩阵的特征多项式（@sec:arn-lanczos）。当$k$小于$b$的最小多项式的次数时，向量$p(A) b$可唯一确定一个次数不超过$k$的多项式。因此，$p_k$是$\pi_k$的倍数，而$p_k(0) = 1$则确定了该多项式。
$$ p_k(\lambda) = \frac{\pi_k(\lambda)}{\pi_k(0)} = \prod_{j = 1}^{k} \Bigl( 1 - \frac{\lambda}{\theta_j^{(k)}} \Bigr) , $$ {#eq:cgm-ritz-poly}
其中$\theta_1^{(k)}, \dots, \theta_k^{(k)}$是第$k$步的 Ritz 值，即$J_k$的特征值。CG 把它多项式的零点放在 Ritz 值上。当某个 Ritz 值接近一个特征值时，@eq:cgm-weighted中对应的项几乎被消去。@sec:cgm-superlinear用到了这一点。

## 终止

若$A$有$d$个不同的特征值，则以所有特征值为零点的多项式属于$\mathcal{P}_d^0$，且@eq:cgm-minmax给出$e_d = 0$。这是@cor:itm-cg-distinct。当$e_0$仅沿$d$个特征值有分量时，同样成立。对于$2 \times 2$矩阵，CG在两步内结束，如@fig:cgm-conjugate所示。

实际中$n$很大，而$d$接近$n$，因此终止性没有终止前的收敛速度那么重要。若没有特征值，离散集合$\{\lambda_i\}$上的最小值很难计算。如果我们只知道这些特征值位于区间$[a, b]$内，且$a > 0$，就可以用整个区间上的最小值来界定该集合上的最小值。这正是下一节要讨论的问题。

::: check chk:cgm-polynomial
1. 为何对每一个余式多项式都成立$p(0) = 1$？
2. 当$e_0$光滑，且对大的$\lambda_i$而言$c_i$较小时，@eq:cgm-weighted中的哪些特征值影响甚微？
3. 求 CG 在$\theta_1^{(1)} = \delta_1$中@exr:cgm-hand的$2 \times 2$例中$p_1$的值。
:::
