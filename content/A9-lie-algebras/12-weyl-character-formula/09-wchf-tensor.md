---
title: 张量积
---

由韦伊定理，$L(\lambda) \otimes L(\mu)$是模$L(\tau)$的直和。哪些$\tau$出现，各出现几次？对于$\mathfrak{sl}_2$，克莱布希－戈尔丹公式@eq:sltw-clebsch-gordan回答了这个问题。下面我们用特征标处理一般情形。

## 读出各项

设$V$是有限维模，$n_\tau$是$V$的分解中$L(\tau)$的和项个数。由特征标公式
$$ A_\rho \cdot \operatorname{ch} V = \sum_{\tau \in \Lambda^+} n_\tau A_{\tau + \rho} . $$ {#eq:wchf-decompose}
每个$A_{\tau + \rho}$恰好包含一个严格支配权，即$\tau + \rho$。所以$n_\tau$是$e^{\tau + \rho}$在$A_\rho \cdot \operatorname{ch} V$中的系数。对于张量积，我们还能说得更多。

::: lemma lem:wchf-tensor (特征标乘以交错和) {lean="none: needs the Weyl character formula and alternating sums, which Mathlib does not have"}
设$V$为有限维模块且$\mu \in \Lambda^+$。则
$$ \operatorname{ch} V \cdot A_{\mu + \rho} = \sum_{\nu} (\dim V_\nu)\, A_{\mu + \rho + \nu} , $$
其中求和遍历$V$的权$\nu$。
:::

::: proof
对于每一个$w \in W$，我们有$\operatorname{ch} V = \sum_\nu (\dim V_\nu)e^{w\nu}$，因为$w$固定了$\operatorname{ch} V$。所以左边是$\sum_w \varepsilon(w)\sum_\nu (\dim V_\nu)e^{w\nu}e^{w(\mu + \rho)}$。交换两个求和。
:::

取 $V = L(\lambda)$。由 @thm:wchf-character-formula可知左边为 $A_\rho \cdot \operatorname{ch}(L(\lambda) \otimes L(\mu))$。因此张量积的项来自点 $\mu + \rho + \nu$，其中 $\nu$遍历 $L(\lambda)$的权重（含重数）：

- 如果点位于镜面上，即对于根 $\alpha$，有 $(\mu + \rho + \nu, \alpha) = 0$，则 $A_{\mu + \rho + \nu} = 0$，此时无结果。
- 否则存在唯一的$w \in W$，使得$w(\mu + \rho + \nu)$是严格支配的。该点给$L(w(\mu + \rho + \nu) - \rho)$的计数加上$\varepsilon(w)$。

如果所有点$\mu + \nu$都是支配的，就无需修正，各和项就是$L(\mu + \nu)$。

::: example ex:wchf-clebsch-gordan (克莱布希－戈尔丹公式)
对于$\mathfrak{sl}_2$设$m \geq n \geq 0$。$V(n)$的权重是$\nu = n, n - 2, \dots, -n$。所有$m + \nu$都是$\geq 0$。因此$V(n) \otimes V(m) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n)$。这又是@thm:sltw-clebsch-gordan。
:::

## $\mathfrak{sl}_3$的小乘积

::: proposition prop:wchf-tensor-sl3 (两个张量积) {lean="none: a computation of characters of modules of sl3; needs the Weyl character formula, which Mathlib does not have"}
对于$\mathfrak{sl}_3$，
$$ \mathbb{C}^3 \otimes \mathbb{C}^3 \cong L(2, 0) \oplus L(0, 1), \qquad \mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0) . $$
维数分别是$9 = 6 + 3$和$9 = 8 + 1$。
:::

::: proof
$\mathbb{C}^3 = L(1, 0)$的权是$(1, 0)$、$(-1, 1)$和$(0, -1)$，各一次。这里$(\mathbb{C}^3)^* = L(0, 1)$，$\rho = (1, 1)$。

对于$\mu = (1, 0)$，点$\mu + \rho + \nu$是$(3, 1)$、$(1, 2)$和$(2, 0)$。最后一个点位于镜面上。前两个点严格占优，减去$\rho$后得到$(2, 0)$和$(0, 1)$。

对于$\mu = (0, 1)$，这些点是$(2, 2)$、$(0, 3)$和$(1, 1)$。第二个在镜面上。另外两个给出$(1, 1)$和$(0, 0)$。
:::

第一次分解是把张量分成对称和反对称两部分，$\mathbb{C}^3 \otimes \mathbb{C}^3 \cong S^2\mathbb{C}^3 \oplus \Lambda^2\mathbb{C}^3$（@fig:wchf-tensor-sl3）。第二次分解是把$3 \times 3$矩阵分成迹为$0$的矩阵和单位矩阵的倍数。

::: figure fig:wchf-tensor-sl3 {fig=a9-wchf-tensor-sl3 width=0.98}
左图是$\mathbb{C}^3 \otimes \mathbb{C}^3$的权，重数为$1$和$2$。它们分成对称平方$L(2, 0)$的六个权和外平方$L(0, 1)$的三个权。
:::

::: example ex:wchf-tensor-adjoint (带修正的乘积)
设$\lambda = (1, 1)$和$\mu = (1, 0)$。$L(1, 1)$的权重是六个根$\pm(2, -1)$、$\pm(-1, 2)$、$\pm(1, 1)$各一次，以及$0$两次。我们将它们加到$\mu + \rho = (2, 1)$上。

- 根$(1, 1)$和$(-1, 2)$给出严格主导点$(3, 2)$和$(1, 3)$，即$L(2, 1)$和$L(0, 2)$。
- 根$(2, -1)$、$(-2, 1)$和$(-1, -1)$对应$(4, 0)$、$(0, 2)$和$(1, 0)$，它们位于镜面上。
- 权$0$给出$(2, 1)$，重复两次，即$L(1, 0)$重复两次。
- 根$(1, -2)$给出$(3, -1)$。反射$s_2$把它送到$(2, 1)$。所以它给$L(1, 0)$的计数加上$-1$。

所以 $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$，和 $8 \cdot 3 = 15 + 6 + 3$。
:::

函数`Decompose`对`examples/A9/characters`进行分解，用到的是@eq:wchf-decompose。例如，对$\mathfrak{sl}_3$，它给出$L(1, 1) \otimes L(1, 1) \cong L(2, 2) \oplus L(3, 0) \oplus L(0, 3) \oplus 2L(1, 1) \oplus L(0, 0)$，其中$2L(1, 1)$表示两个副本。对$G_2$，它给出$L(1, 0) \otimes L(1, 0) \cong L(2, 0) \oplus L(0, 1) \oplus L(1, 0) \oplus L(0, 0)$，且$49 = 27 + 14 + 7 + 1$。

::: check chk:wchf-tensor
1. 将$L(2, 0) \otimes L(1, 0)$对$\mathfrak{sl}_3$进行分解，用加权$L(1, 0)$。
2. 设 $\lambda, \mu \in \Lambda^+$。$L(\lambda + \mu)$在$L(\lambda) \otimes L(\mu)$中出现多少次？
:::
