---
title: 韦伊特征公式
---

第11章为有限维不可约模赋予了名称，即它的最高权重。它并未说明该模的大小。图@fig:wchf-opening显示了$\mathfrak{sl}_3$的维度。

::: figure fig:wchf-opening {fig=a9-wchf-opening width=0.8}
不可约 $\mathfrak{sl}_3$-模 $L(a, b)$ 的维数，该模写作主导权重 $a\omega_1 + b\omega_2$。图中显示所有满足 $a + b \leq 4$ 的数对，以及 $(3, 3)$。两条箭头表示基本权重。
:::

$1, 3, 6, 8, 10, 15, 27, 64$ 是某个多项式在 $a$ 和 $b$ 处的值。本章对每个半单李代数证明这类公式。它来自一个更强的结果：$L(\lambda)$ 所有权重的重数是两个韦伊群上的和之商的系数。分母对每个 $\lambda$ 都相同，它也是正根上的乘积。

## 目标

学完本章后，你可以：

- 将模的特征表示为环中的元素，并进行求和与张量积的运算；
- 求韦伊向量，并证明分母恒等式；
- 描述包络代数的中心如何作用于最高权模；
- 由上而下利用弗雷德霍尔公式计算重数；
- 用Casimir元素证明Weyl特征公式。
- 计算每一个有限维不可约模块的维数；
- 用科斯坦公式求单个重数，并分解张量积。

## 预备知识

从第11章需要权重格 $\Lambda$、主导权重 $\Lambda^+$、Verma 模 $M(\lambda)$、它们的商模 $L(\lambda)$ 和分拆函数 $p$。第5章给出 Casimir 元素和韦伊定理（@thm:ssla-weyl）。从第6章需要 $H^*$ 上的形式，从第8章需要韦伊群 $W$ 在室（chambers）上的作用。第10章给出包络代数 $U(\mathfrak{g})$。第2章提供 $\mathfrak{sl}_2$ 的模 $V(m)$。从 A4 部分用到多项式环，以及整环中非零元素的乘积不为 $0$ 这一事实。

## 约定

沿用第11章的约定。所有向量空间都在 $\mathbb{C}$ 上，$\mathfrak{g} \neq 0$ 是有限维半单李代数。固定 Cartan 子代数 $H$、根 $\Phi$、基 $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ 和正根 $\Phi^+$。根的张成空间是 $E$。单反射为 $s_1, \dots, s_\ell$。根格 $Q$ 是 $\sum k_i\alpha_i$（其中 $k_i \in \mathbb{Z}$）的集合，$Q^+$ 是其中所有 $k_i \geq 0$ 的子集。若 $\lambda - \mu \in Q^+$，即若 $\lambda - \mu$ 是单根之和（@eq:hwm-order），记作 $\mu \leq \lambda$。

$H^*$ 上的形式 $(\,\cdot\,,\,\cdot\,)$ 来自 Killing 形式（@eq:rtsp-form-dual）。它在 $E$ 上正定，且 $W$ 保持它。对 $v \in E$ 令 $\lvert v\rvert^2 = (v, v)$。对根 $\alpha$，有 $\langle\mu, \alpha\rangle = 2(\mu, \alpha)/(\alpha, \alpha) = \mu(h_\alpha)$。

用 $1$ 表示 $W$ 的恒等元。单根的编号与第9章一致，遵循布尔巴基的约定。秩为二时，用 $(a, b)$ 表示 $a\omega_1 + b\omega_2$。对于 $B_2$，根 $\alpha_1$ 是长根；对于 $G_2$，它是短根。
