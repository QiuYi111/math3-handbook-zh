---
title: 浮点运算中的CG
---

@sec:cgm-derivation的推导用到了残差的正交性，而舍入会破坏这种正交性。根据Paige定理（@thm:arn-paige），一旦某个Ritz值收敛，Lanczos向量就会失去正交性。由@thm:cgm-lanczos-cg可知，CG的残差就是Lanczos向量，所以CG也有这个问题。

## 延迟

@fig:cgm-finite在48阶对角矩阵上运行CG，其特征值是各种数值，$\lambda_i = 0.1 + \tfrac{i - 1}{47} (100 - 0.1) \, 0.875^{48 - i}$。它们在0.1附近密集，在100附近稀疏。对残差作完全重正交化（用来模拟精确运算）时，误差在第47步达到$10^{-8}$。不作重正交化时，CG需要90步。在水平$10^{-4}$处，步数分别是40和60。

::: figure fig:cgm-finite {fig=c3-cgm-finite width=0.85}
CG在双精度下作用于48阶的数值例对角矩阵时误差的能量范数，分别画出完全重正交化（虚线）和不重正交化的情形。达到$10^{-8}$所需步数分别为47和90。
:::

浮点运算中的CG确实收敛，但会晚一些。每当一个Ritz值收敛到某个大特征值，正交性的丧失会让该特征值的第二个副本在若干步后出现。于是@eq:cgm-ritz-poly中的多项式$p_k$会在一个特征值上占用两个或更多零点，它在别处所需的零点只好推迟出现。

## Greenbaum定理

A. Greenbaum 找到了一个能定量解释延时的模型。

::: theorem thm:cgm-greenbaum (格里纳鲍姆)
在$A x = b$上用浮点运算运行$k$步CG。存在一个对称正定矩阵$\hat A$（通常阶数更大），其特征值落在$A$的特征值附近的小区间内；还存在右端向量$\hat b$，使在$\hat A \hat x = \hat b$上作精确CG时，前$k$步的残差范数与计算得到的残差范数接近。这些区间的宽度随单位舍入误差$u$趋于0。
:::

我们不证明它；@exr:cgm-greenbaum概述了[@greenbaum1989]的证明。实验中，宽度是$u \lVert A \rVert$的一个不大的倍数。$\hat A$的许多特征值靠近$A$的某个特征值，作用就像一个紧致簇。只有当误差比@prop:cgm-cluster的$C\delta$大得多时，紧致簇才像一个特征值。这里$C$很大，所以CG在每个副本附近放一个零点，每个副本消耗一步。这就是延时。该模型还表明，@eq:cgm-minmax在小区间（而非单点）上的极小极大界在浮点运算中也成立[@meurantstrakos2006]。

@fig:cgm-greenbaum考察Lanczos矩阵$J_{120}$的特征值，该矩阵由@thm:cgm-lanczos-cg在数值例矩阵上作120步CG得到。$A$的每个特征值都有至少一个副本落在距它$10^{-8}$之内。最小的24个特征值恰好各有一个，副本数随$\lambda_i$增大，两个最大的各有7个。$\lambda_{48} = 100$的7个副本与它的距离都在$3 \cdot 10^{-13}$之内，不到30个$u \lVert A \rVert$。这120个特征值中有11个与每个$\lambda_i$的距离都超过$10^{-8}$。

::: figure fig:cgm-greenbaum {fig=c3-cgm-greenbaum width=0.85}
在数值例矩阵上运行CG所得$J_{120}$的特征值。（a）每个$\lambda_i$的$10^{-8}$邻域内的特征值个数：$i \le 24$时为1，到$i = 47, 48$时升至7。（b）$\lambda_{48} = 100$的7个副本，差值$\theta - 100$以$10^{-13}$为单位表示。
:::

## 运行过程中估计误差

残差范数计算容易，但它不是误差的能量范数。用一个简短的恒等式可以给出估计。

::: theorem thm:cgm-error-estimate (由系数得到的误差)
在精确运算中，当$k \ge 0$且$d \ge 1$时，
$$ \lVert e_k \rVert_A^{2} - \lVert e_{k + d} \rVert_A^{2} = \sum_{j = k}^{k + d - 1} \alpha_j \lVert r_j \rVert^{2} . $$ {#eq:cgm-estimate}
:::

::: proof
由$e_j = e_{j + 1} + \alpha_j p_j$，
$$ \lVert e_j \rVert_A^{2} = \lVert e_{j + 1} \rVert_A^{2} + 2 \alpha_j p_j^{\mathsf T} A e_{j + 1} + \alpha_j^{2} p_j^{\mathsf T} A p_j . $$
这里$A e_{j + 1} = r_{j + 1}$与$p_j \in \mathcal{K}_{j + 1}$正交，且$\alpha_j p_j^{\mathsf T} A p_j = \lVert r_j \rVert^{2}$。所以$\lVert e_j \rVert_A^{2} - \lVert e_{j + 1} \rVert_A^{2} = \alpha_j \lVert r_j \rVert^{2}$。对$j$求和。
:::

当$\lVert e_{k + d} \rVert_A$比$\lVert e_k \rVert_A$小得多时，该和是$\lVert e_k \rVert_A^{2}$低估的估计，且要到$d$步之后才知道。Strakoš 和 Tichý 证明，该恒等式在浮点运算中也成立，只相差小量，因为证明的每一步只用到了相邻向量之间的局部正交性[@strakostichy2002]。

::: algorithm alg:cgm-error-estimate (推迟$d$的误差估计)
1. 运行@alg:cgm-cg，并保存$\alpha_j$和$\lVert r_j \rVert^{2}$
2. 在第$k + d$步之后：$\nu_k \leftarrow \bigl( \sum_{j = k}^{k + d - 1} \alpha_j \lVert r_j \rVert^{2} \bigr)^{1/2}$
3. 当$\nu_k \le \mathrm{tol} \cdot \nu_0$时停止，并返回$x_{k + d}$
:::

```go file=examples/C3/cg/cg.go region=estimate
for k := 0; k+d <= len(alpha); k++ {
    s := 0.0
    for j := k; j < k+d; j++ {
        s += alpha[j] * rr[j]
    }
    est = append(est, math.Sqrt(s))
}
```

@fig:cgm-estimate把估计值与$d = 4$时的真实误差作了比较，模型问题取$m = 31$。估计值从不超过误差，且在误差高于$10^{-10}$时，两者之比保持在0.59到1之间。

::: figure fig:cgm-estimate {fig=c3-cgm-estimate width=0.85}
CG作用于模型问题（$m = 31$）时误差的能量范数（实线）及其估计值@eq:cgm-estimate（虚线，$d = 4$），两者都除以$\lVert e_0 \rVert_A$。估计值在误差之下，且不低于误差的0.59倍。
:::

通常的规则是在$\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$时停止。由于$\lVert e \rVert_A^{2} = r^{\mathsf T} A^{-1} r$介于$\lVert r \rVert^{2}/\lambda_n$和$\lVert r \rVert^{2}/\lambda_1$之间，
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \sqrt{\kappa} \, \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} . $$ {#eq:cgm-stop}
残差准则可能因因子$\sqrt{\kappa}$而过早停止，也可能过晚停止。C1在@pit:itm-cg-stopping中讨论过这一点。估计值@eq:cgm-estimate度量的是CG所最小化的量。

::: check chk:cgm-finite
1. 为何在斯特拉科什矩阵的大特征值处首先出现正交性损失？
2. 为什么@eq:cgm-estimate中的和是$\lVert e_k \rVert_A^{2}$的一个下界？
3. 证明两个不等式 $\lVert r \rVert^{2}/\lambda_n \le \lVert e \rVert_A^{2} \le \lVert r \rVert^{2}/\lambda_1$。
:::
