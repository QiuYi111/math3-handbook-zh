---
title: Verma 模
---

设$\lambda \in H^*$。我们从一条直线出发，$\mathfrak{b}$通过$\lambda$作用在其上，并让$\mathfrak{g}$的其余部分尽可能自由地作用。

## 构造

设$\mathbb{C}_\lambda$为向量空间$\mathbb{C}$，其中$h \in H$作用为数$\lambda(h)$，$\mathfrak{n}^+$作用为$0$。这是$\mathfrak{b}$上的一个模。两个数可交换，因此条件是：对每个满足$x, y \in \mathfrak{b}$的括号$[x, y]$，其作用为$0$。由@lem:hwm-triangular知该括号属于$\mathfrak{n}^+$，故条件成立。

由@prop:pbw-modules可知，$\mathbb{C}_\lambda$是$U(\mathfrak{b})$上的左模。由@cor:pbw-injective可知，$U(\mathfrak{b})$是$U(\mathfrak{g})$的子代数。因此，$U(\mathfrak{g})$通过乘法是$U(\mathfrak{b})$上的右模，也是其自身的左模。

::: definition def:hwm-verma (Verma 模) {lean="none: Mathlib has no Verma modules"}
设$\lambda \in H^*$。最高权重为$\lambda$的 **Verma 模** 是$\mathfrak{g}$-模
$$ M(\lambda) = U(\mathfrak{g}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda, \qquad x(u \otimes z) = xu \otimes z \quad \text{for } x \in \mathfrak{g} . $$ {#eq:hwm-verma}
记$v_\lambda = 1 \otimes 1$。
:::

这是从$U(\mathfrak{b})$到$U(\mathfrak{g})$的标量扩张。在@def:tnsm-extension-of-scalars中，这些环是可交换的。对于不可交换的环，@prop:tnsm-bimodule给出$U(\mathfrak{g})$在左因子上的作用。在张量积中，元素$w \in U(\mathfrak{b})$可以换到另一边：
$$ uw \otimes 1 = u \otimes w \cdot 1 . $$ {#eq:hwm-change-sides}

## 一个基

张量积可以是$0$，尽管两个因子都不是。PBW定理表明在这里这种情况不会发生。

::: proposition prop:hwm-verma-free (Verma 模的基) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
设$\lambda \in H^*$，并设$y_1, \dots, y_N$为@sec:hwm-highest中$\mathfrak{n}^-$的基。

1. $U(\mathfrak{g})$是自由右$U(\mathfrak{b})$-模，以有序单项式$y^a = y_1^{a_1} \cdots y_N^{a_N}$为基。
2. $M(\lambda)$是自由$U(\mathfrak{n}^-)$-模，秩为$1$，基为$v_\lambda$。因此向量$y^av_\lambda$是$M(\lambda)$在$\mathbb{C}$上的基。
3. $M(\lambda)$是最高权重为$\lambda$的最高权模，由最高权向量$v_\lambda$生成。
:::

::: proof
1. 在$U(\mathfrak{g})$的基@eq:hwm-pbw-order中，每个元素都是乘积$y^aw$，其中$w = h_1^{b_1} \cdots x_N^{c_N}$遍历$U(\mathfrak{b})$的 PBW 基。因此$U(\mathfrak{g})$的每个元素都是和$\sum_a y^aw_a$，其中$w_a \in U(\mathfrak{b})$唯一，除有限个外都为$0$。这就是该命题。

2. 由第1部分，$U(\mathfrak{g}) = \bigoplus_a y^aU(\mathfrak{b})$，且$w \mapsto y^aw$是右模$U(\mathfrak{b}) \to y^aU(\mathfrak{b})$的同构。由@prop:tnsm-direct-sums和@prop:tnsm-unit，
$$ M(\lambda) \cong \bigoplus_a \bigl(U(\mathfrak{b}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda\bigr) \cong \bigoplus_a \mathbb{C}, $$
其中$y^a \otimes 1$对应于和项$a$中的数$1$。因此向量$y^a \otimes 1 = y^av_\lambda$是$M(\lambda)$的基。映射$U(\mathfrak{n}^-) \to M(\lambda)$，$u \mapsto uv_\lambda$，把 PBW 基$y^a$映到这个基上，所以它是双射。

3. 由第2部分及$a = 0$，$v_\lambda \neq 0$。对满足$h \in H$和$x \in \mathfrak{n}^+$的元素，@eq:hwm-change-sides给出$hv_\lambda = 1 \otimes \lambda(h) = \lambda(h)v_\lambda$和$xv_\lambda = 1 \otimes 0 = 0$。又由$u \otimes z = zuv_\lambda$，所以$v_\lambda$生成$M(\lambda)$。
:::

第2部分说明：对每个$\lambda$，$M(\lambda)$都是无限维的，对$\lambda = 0$也成立。

## 泛性质

::: proposition prop:hwm-verma-universal (从 Verma 模出发的映射) {lean="none: Mathlib has no Verma modules"}
设$V$是$\mathfrak{g}$-模，并设$v \in V_\lambda$满足$\mathfrak{n}^+v = 0$。恰有一个同态$\varphi : M(\lambda) \to V$满足$\varphi(v_\lambda) = v$，其像为$U(\mathfrak{g})v$。因此，每个最高权重为$\lambda$的最高权模都同构于$M(\lambda)$的一个商模。
:::

::: proof
一个同态满足$\varphi(uv_\lambda) = u\varphi(v_\lambda) = uv$。因此至多有一个这样的同态，其像为$U(\mathfrak{g})v$。为证存在性，考虑映射$U(\mathfrak{g}) \times \mathbb{C}_\lambda \to V$，$(u, z) \mapsto zuv$。由对$v$的假设，每个$w \in \mathfrak{b}$作用在$v$上的数与作用在$1 \in \mathbb{C}_\lambda$上的数相同。因此这对每个$w \in U(\mathfrak{b})$都成立，且$(uw, z)$与$(u, w \cdot z)$的像相同。由@thm:tnsm-universal知存在加法映射$\varphi$，满足$\varphi(u \otimes z) = zuv$。它对每个$u' \in U(\mathfrak{g})$都满足$\varphi(u'u \otimes z) = u'\varphi(u \otimes z)$，因此是同态。还有$\varphi(v_\lambda) = v$。

若$V$是由$v$生成的最高权模，则$\varphi$是满射，且$V \cong M(\lambda)/\operatorname{Ker} \varphi$。
:::

特别地，非零同态$M(\mu) \to V$对应于$V$中权重为$\mu$的最高权向量。我们在@sec:hwm-sl2和@sec:hwm-limits中用这个结果处理$V = M(\lambda)$。

## 计数

基$y^av_\lambda$由权重向量构成。要找出某个权重的重数，我们统计指数向量。

::: definition def:hwm-partition-function (Kostant 分拆函数)
对$\gamma \in H^*$，设$p(\gamma)$是满足$a_\beta \geq 0$且$\sum_{\beta \in \Phi^+} a_\beta\beta = \gamma$的整数族$(a_\beta)_{\beta \in \Phi^+}$的个数。函数$p$是$\Phi^+$的**Kostant 分拆函数**。
:::

::: lean def:hwm-partition-function
:::

所以由全零族得$p(0) = 1$，且若$\gamma \notin Q^+$，则$p(\gamma) = 0$。

::: corollary cor:hwm-verma-dims (权重空间的维数) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
对所有 $\lambda \in H^*$ 和 $\gamma \in Q^+$，都有 $\dim M(\lambda)_{\lambda - \gamma} = p(\gamma)$。在最高权模 $V$ 中，其最高权为 $\lambda$，则 $\dim V_{\lambda - \gamma} \leq p(\gamma)$。
:::

::: proof
向量$y^av_\lambda$的权重为$\lambda - \gamma$，带有$\gamma = \sum_j a_j\beta_j$。由@prop:hwm-verma-free可知，这些向量构成$M(\lambda)$的一组基，其中$p(\gamma)$个向量的权重为$\lambda - \gamma$。在$V$中，相同的单项式通过@thm:hwm-structure张成。
:::

::: example ex:hwm-partition-a2 ($\mathfrak{sl}_3$的分区函数)
正根为 $\alpha_1$、$\alpha_2$ 和 $\alpha_1 + \alpha_2$。设 $\gamma = a\alpha_1 + b\alpha_2$ 为整数 $a, b \geq 0$。若 $\alpha_1 + \alpha_2$ 出现 $c$ 次，则 $\alpha_1$ 出现 $a - c$ 次，且 $\alpha_2$ 出现 $b - c$ 次。所以 $c$ 可为 $0, 1, \dots, \min(a, b)$，且
$$ p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1 . $$ {#eq:hwm-partition-a2}
在$\lambda$下方的这条线上，当$a = b$时，重数为$1, 2, 3, \dots$（@fig:hwm-verma-sl3）。这些重数无界增长。
:::

::: figure fig:hwm-verma-sl3 {fig=a9-hwm-verma-sl3 width=0.85}
$\mathfrak{sl}_3$的一个 Verma 模在最高权$\lambda$附近的权重及各权重的重数。这些权重在$\lambda$处张成一个角为$120$度的锥。在中线上，$\lambda - k(\alpha_1 + \alpha_2)$的重数为$k + 1$。从中线上的任一点出发，沿方向$-\alpha_1$和$-\alpha_2$，重数保持不变。
:::

对于其他代数，我们通过逐个添加正根来计算$p$。设$p_k$表示仅使用$\beta_1, \dots, \beta_k$的家族数量。一个用于$\gamma$的家族要么使用$\beta_k$零次，要么是使用一个额外$\beta_k$的$\gamma - \beta_k$的家族。所以
$$ p_k(\gamma) = p_{k-1}(\gamma) + p_k(\gamma - \beta_k), \qquad p_N = p . $$ {#eq:hwm-recursion}

::: algorithm alg:hwm-verma-dims (一个Verma模中的维度)
输入：正根（写成它们在$\alpha_1, \dots, \alpha_\ell$上的系数向量），以及一个整数向量$m$，其分量$\geq 0$。输出：对每个系数不超过$m$的系数的$\gamma \in Q^+$，给出$p(\gamma)$。

1. 把$p(0) = 1$和$p(\gamma) = 0$代入方框中其他$\gamma$的位置。
2. 对于每一个正根$\beta$，按字典序遍历方框。如果$\gamma - \beta$没有负系数，则将$p(\gamma - \beta)$加到$p(\gamma)$上。
3. 返回表格 $p$。
:::

在第2步中，$\gamma - \beta$出现在$\gamma$之前。因此它的条目已经具有新值，正如@eq:hwm-recursion所要求的。在列表中，`box`是向量的字典序列表，而`sub`返回差值以及其条目的是否为$\geq 0$。

```go file=examples/A9/weights/weights.go region=vermadims
p, box := newTable(m)
p.values[0].SetInt64(1) // the family of zeros
for _, beta := range positive {
    for k, g := range box {
        if d, ok := sub(g, beta); ok { // one more copy of beta
            p.values[k].Add(p.values[k], p.At(d...))
        }
    }
}
return p
```

对于$B_2$，设$\alpha_1$为长简单根，$\alpha_2$为短简单根。正根为$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$。算法给出了$p(a\alpha_1 + b\alpha_2)$的值，见下表。

| | $b = 0$ | $b = 1$ | $b = 2$ | $b = 3$ | $b = 4$ | $b = 5$ |
|---|---|---|---|---|---|---|
| $a = 0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $a = 1$ | $1$ | $2$ | $3$ | $3$ | $3$ | $3$ |
| $a = 2$ | $1$ | $2$ | $4$ | $5$ | $6$ | $6$ |

## 不可约商

由@thm:hwm-structure可知，$M(\lambda)$有一个最大子模$N(\lambda)$。我们记作
$$ L(\lambda) = M(\lambda)/N(\lambda) . $$ {#eq:hwm-irreducible}

::: theorem thm:hwm-classification (不可约最高权模) {lean="none: Mathlib has no Verma modules and no irreducible highest weight modules"}
1. 对于每一个$\lambda \in H^*$，$L(\lambda)$是最高权为$\lambda$的不可约最高权模。
2. 每一个最高权为$\lambda$的不可约最高权模都同构于$L(\lambda)$。
3. 如果 $L(\lambda) \cong L(\mu)$，那么 $\lambda = \mu$。
:::

::: proof
1. $N(\lambda)$是极大子模，因此$L(\lambda)$不可约。它由$v_\lambda$的像$\overline{v}$生成。这个像不是$0$，因为$v_\lambda \notin N(\lambda)$。它的权重为$\lambda$，且$\mathfrak{n}^+$将其消去。

2. 设$V$为这样的模。由@prop:hwm-verma-universal知，对子模$K$有$V \cong M(\lambda)/K$，且$K$是极大的，因为$V$不可约。由@thm:hwm-structure知，$K = N(\lambda)$。

3. 设$\psi : L(\lambda) \to L(\mu)$为一个同构。则$\lambda$是$L(\mu)$的权重，因此$\lambda \leq \mu$由@thm:hwm-structure得出。由$\psi^{-1}$可得$\mu \leq \lambda$。所以$\lambda = \mu$。
:::

这回答了@sec:hwm-opening中关于最高权模的第一个问题：最高权决定了不可约模。对于$\mathfrak{sl}_2$，我们可以完全描述$N(\lambda)$。

::: check chk:hwm-verma
1. 对于$\mathfrak{sl}_3$计算$\dim M(\lambda)_{\lambda - \gamma}$，对于$\gamma = 4\alpha_1 + 2\alpha_2$列出单项式$y^av_\lambda$，对于$\gamma = \alpha_1 + \alpha_2$。
2. $L(0)$是什么？$N(0)$有哪些权重？
:::
