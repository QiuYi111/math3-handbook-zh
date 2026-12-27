---
title: 在生成元上检验独立性
---

在P1中，当第一个随机变量的每一个事件与第二个随机变量的每一个事件相互独立时，这两个随机变量是独立的。在有限样本空间中，可以通过计数来验证这一点。在一般样本空间中，事件的数量太多，无法逐一检查，本节将说明只需检查一个较小的事件族即可。

::: example ex:indep-two-dice (两枚骰子，所有事件对)
掷两枚公平骰子，值分别为$X$和$Y$，结果$(x, y)$共$36$种，等可能。关于$X$的事件形如$\{X \in a\}$，其中$a$是$\{1, \ldots, 6\}$的子集，因此共有$2^6 = 64$个。同样，关于$Y$的事件也有$64$个。程序检查所有由关于$X$的事件和关于$Y$的事件组成的事件对$(A, B)$，看是否满足$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$。结果所有$4096$对都通过。

和$X + Y$取$2$到$12$的值，因此关于它的事件共有$2^{11} = 2048$个。在关于$X$的事件与关于$X + Y$的事件组成的$64 \cdot 2048 = 131072$对中，只有 26320 对成立。这包括某个事件是$\varnothing$或$\Omega$的对，因为这些对总是成立。这两个事件族不独立：$\mathbb{P}(X = 6, X + Y = 2) = 0$，且$\mathbb{P}(X = 6) \, \mathbb{P}(X + Y = 2) = \frac16 \cdot \frac1{36}$。

现在只取$i = 1, \ldots, 6$时的$6$个事件$\{X \le i\}$，以及$6$个事件$\{Y \le j\}$。对这$36$对，检验只需一行：$\mathbb{P}(X \le i, Y \le j) = \frac{ij}{36} = \frac{i}{6} \cdot \frac{j}{6}$。本节的定理说明，这$36$对已经给出了全部$4096$对。
:::

```go file=examples/P3/zeroone/zeroone.go region=dice
for a := 0; a < 64; a++ {
    for b := 0; b < 64; b++ {
        na, nb, nab := 0, 0, 0 // counts out of 36
        for x := range 6 {
            for y := range 6 {
                inA, inB := a>>x&1 == 1, b>>y&1 == 1
                if inA {
                    na++
                }
                if inB {
                    nb++
                }
                if inA && inB {
                    nab++
                }
            }
        }
        total++
        if 36*nab == na*nb { // P(A ∩ B) = P(A) P(B), times 36^2
            indep++
        }
    }
}
```

@fig:indep-generators画出乘法法则中的事件，共涉及$36$种结果，并画出矩形$\{X \le i\} \cap \{Y \le j\}$，它们构成一个 π-系统。

::: figure fig:indep-generators {fig=p3-indep-generators width=1.0 panels=2}
两枚骰子的$36$种结果。(a) 事件$\{X \in \{2, 5\}\} \cap \{Y \in \{1, 3, 4\}\}$有$6$个格子，且$\frac{6}{36} = \frac26 \cdot \frac36$。(b) $(i, j) = (2, 2)$、$(4, 3)$和$(6, 5)$时的矩形$\{X \le i\} \cap \{Y \le j\}$。两个这样的矩形的交集仍是这种矩形，因此它们构成一个 π-系统，其概率为$\frac{i}{6} \cdot \frac{j}{6}$。
:::

## 独立的σ-代数

第一章给每个随机元素$X$关联了关于$X$的事件的 σ-代数$\sigma(X)$（@def:pspace-generated）。独立性是这些 σ-代数的性质，其定义就是 P1 中对事件的定义，每个 σ-代数中各取一个事件。

::: definition def:indep-sigma-algebras (独立的σ-代数)
设$(\Omega, \mathcal{F}, \mathbb{P})$为概率空间，设$(\mathcal{F}_i)_{i \in I}$为$\mathcal{F}$的一族子 σ-代数。若对每个有限集$J \subseteq I$和$j \in J$时的每个事件选择$A_j \in \mathcal{F}_j$，都有（下式），则该族称为**独立的 σ-代数族**。
$$ \mathbb{P}\Big( \bigcap_{j \in J} A_j \Big) = \prod_{j \in J} \mathbb{P}(A_j) . $$ {#eq:indep-product-rule}
随机元素$(X_i)_{i \in I}$独立，是指 σ-代数$\sigma(X_i)$独立。事件类$(\mathcal{C}_i)_{i \in I}$若各自是$\mathcal{F}$的子集，且对每个有限集$J$和每种选择$A_j \in \mathcal{C}_j$，@eq:indep-product-rule都成立，则它们是独立的。
:::

对随机变量，这就是 P1 中独立随机变量的定义，@def:independent-random-variables，因为$\sigma(X)$是由 Borel 集$B$对应的事件$\{X \in B\}$组成的族。对事件，$A_1, A_2, \ldots$在@def:mutually-independent意义下相互独立，当且仅当 σ-代数$\{\varnothing, A_i, A_i^c, \Omega\}$独立，见@prop:cp-independent-complements。索引集$I$可以是无限的，但每个条件只涉及有限多个事件。

## π-系统就够了

@ex:indep-two-dice中的矩形构成一个 π-系统。第一章证明了，概率由它在生成该 σ-代数的 π-系统上的取值唯一确定（@thm:pspace-law-unique）。同样的论证，结合 N6 中的 π-λ 定理（@thm:salg-pi-lambda），证明了独立性只需在 π-系统上检验。

::: theorem thm:indep-pi-system (在 π-系统上检验独立性)
设$(\mathcal{P}_i)_{i \in I}$为事件类，每一类均为π系统。若类$\mathcal{P}_i$相互独立，则σ-代数$\sigma(\mathcal{P}_i)$相互独立。
:::

::: proof
固定有限集$J \subseteq I$。我们证明@eq:indep-product-rule对$A_j \in \sigma(\mathcal{P}_j)$、$j \in J$成立，并逐一将类$\mathcal{P}_j$替换为其 σ-代数。

固定 $j_0 \in J$ 和事件 $A_j \in \mathcal{P}_j$，其中 $j \in J \setminus \{j_0\}$，并令 $C = \bigcap_{j \ne j_0} A_j$。设 $\mathcal{D}$ 为满足 $\mathbb{P}(A \cap C) = \mathbb{P}(A) \prod_{j \ne j_0} \mathbb{P}(A_j)$ 的事件 $A$ 组成的类。则：

1. $\Omega \in \mathcal{D}$，因为满足 $j \in J \setminus \{j_0\}$ 的类 $\mathcal{P}_j$ 满足 @eq:indep-product-rule，它们构成更小的有限族；
2. 若 $A \in \mathcal{D}$，则 $\mathbb{P}(A^c \cap C) = \mathbb{P}(C) - \mathbb{P}(A \cap C)$，且步骤 1 给出 $\mathbb{P}(C) = \prod_{j \ne j_0} \mathbb{P}(A_j)$，所以 $A^c \in \mathcal{D}$；
3. 若 $A_1, A_2, \ldots$ 互不相交且都属于 $\mathcal{D}$，则 $A = \bigcup_n A_n \in \mathcal{D}$，这由两边应用可数可加性得到。

所以 $\mathcal{D}$ 是 Dynkin 系统，或称 λ 系统（@def:salg-dynkin）。由假设，它包含 π 系统 $\mathcal{P}_{j_0}$。由 π-λ 定理，$\mathcal{D}$ 包含 $\sigma(\mathcal{P}_{j_0})$。

所以$\sigma(\mathcal{P}_{j_0})$和$\mathcal{P}_j$对于$j \ne j_0$是独立的。每个类仍然是一个π系统，因此同样的步骤适用于$J$的下一个索引。经过$|J|$步后，每个$\mathcal{P}_j$都被替换为$\sigma(\mathcal{P}_j)$。
:::

每个有限子族都需要这个假设，因为证明的第 1 步使用了较小的族。如果 $\Omega$ 属于每个 $\mathcal{P}_i$，就像矩形的情形，那么整个族的条件就包含较小族的条件。

事件 $\{X \le x\}$，其中 $x \in \mathbb{R}$，构成一个 π 系统，并生成 $\sigma(X)$。因此该定理给出 P1 中用分布函数表示的独立判据（@exr:indep-joint-cdf）：实值随机变量 $X_1, \ldots, X_n$ 相互独立，当且仅当
$$ \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n) = \prod_{k=1}^{n} \mathbb{P}(X_k \le x_k) \quad \text{for all } x_1, \ldots, x_n \in \mathbb{R} . $$
对于第 1 章中的抛硬币，柱集 $\{X_1 = b_1, \ldots, X_n = b_n\}$ 的概率是 $2^{-n}$，所以 $\mathbb{P}(X_1 = b_1, \ldots, X_n = b_n) = \prod_{i \le n} \mathbb{P}(X_i = b_i)$。对于一个子族 $J \subseteq \{1, \ldots, n\}$，对 $J$ 之外的坐标取值求和，乘积法则对 $J$ 也成立。每个类 $\{\varnothing, \{X_i = 0\}, \{X_i = 1\}, \Omega\}$ 都是一个生成 $\sigma(X_i)$ 的 π 系统。因此由该定理，@prop:pspace-three-models 中三个模型的抛掷相互独立。

## 独立族分块

独立序列可以分块，就像 P1 的猴子例子（@ex:cp-monkey）那样。每个块生成一个 σ 代数。

@fig:indep-grouping 展示了十二个随机变量的这种分块。

::: figure fig:indep-grouping {fig=p3-indep-grouping width=1.0}
独立序列中的变量 $X_1, \ldots, X_{12}$，被分成块 $\{1, 2, 3\}$、$\{4, 5\}$、$\{6, \ldots, 9\}$ 和 $\{10, 11, 12\}$。每个块生成一个 σ 代数。由 @thm:indep-grouping，这四个 σ 代数相互独立。
:::

::: theorem thm:indep-grouping (分组引理)
设$(\mathcal{F}_i)_{i \in I}$为独立的σ-代数，且$(I_k)_{k \in K}$是$I$的不相交子集。定义$\mathcal{G}_k = \sigma\big(\bigcup_{i \in I_k} \mathcal{F}_i\big)$。则σ-代数$(\mathcal{G}_k)_{k \in K}$相互独立。
:::

::: proof
设 $\mathcal{P}_k$ 是满足 $i_1, \ldots, i_m$ 互不相同、且 $A_{i_1} \cap \cdots \cap A_{i_m}$ 属于 $I_k$ 与 $A_{i_l} \in \mathcal{F}_{i_l}$ 的有限交集组成的类。两个这样的集合的交集仍是其中之一，因为先将下标相同的集合合并，而每个 $\mathcal{F}_i$ 对交集封闭。所以 $\mathcal{P}_k$ 是 π 系统，且它生成 $\mathcal{G}_k$，因为它包含每个 $\mathcal{F}_i$，其中 $i \in I_k$。

取有限集 $L \subseteq K$，并对每个 $k \in L$ 取一个集合 $B_k \in \mathcal{P}_k$。每个 $B_k$ 都是来自不同 $\mathcal{F}_i$ 的事件之交，其中 $i \in I_k$，且块 $I_k$ 互不相交。所以这些事件都来自不同的 σ 代数，对 $\mathcal{F}_i$ 应用 @eq:indep-product-rule 得
$$ \mathbb{P}\Big( \bigcap_{k \in L} B_k \Big) = \prod_{k \in L} \prod_{l} \mathbb{P}(A_{i_l}) = \prod_{k \in L} \mathbb{P}(B_k) . $$
所以这些类$\mathcal{P}_k$是独立的，且@thm:indep-pi-system完成了证明。
:::

一个块的函数对该块的 σ 代数可测。所以对独立序列 $X_1, X_2, \ldots$，变量 $X_1 + X_2 + X_3$、$\max(X_4, X_5)$ 和 $\limsup_n X_n$ 相互独立，因为它们分别用到互不相交的块 $\{1, 2, 3\}$、$\{4, 5\}$ 和 $\{6, 7, \ldots\}$。最后一个变量需要无限块：$\limsup_n X_n$ 与 $X_1, \ldots, X_5$ 无关，且它对 $\sigma(X_6, X_7, \ldots)$ 可测。

::: pitfall pit:indep-overlap (块必须互不相交)
块 $\{1, 2\}$ 和 $\{2, 3\}$ 共享位置 $2$，分组引理并不涉及它们。对公平比特 $B_1, B_2, B_3$，和 $B_1 + B_2$ 与 $B_2 + B_3$ 不独立：$\mathbb{P}(B_1 + B_2 = 2, B_2 + B_3 = 0) = 0$，而每个因子是 $\frac14$。@sec:indep-borel-cantelli 中的游程事件也以这种方式重叠，所以它们的证明必须处理这些重叠。
:::

::: check chk:indep-generators
1. 在两个骰子上，事件$\{X \text{ is even}\}$和$\{X + Y = 7\}$是否独立？σ-代数$\sigma(X)$和$\sigma(\mathbf{1}\{X + Y = 7\})$是否独立？
2. 为何@thm:indep-pi-system需要每个$\mathcal{P}_i$是π系统？给出两个独立的类，而它们的σ-代数却不独立。提示：使用P1中XOR例子的三个事件。
3. 对于一个独立的序列$X_1, X_2, \ldots$，当两个级数都收敛时，$\sum_{n \ge 1} X_{2n}$和$\sum_{n \ge 1} X_{2n - 1}$是否独立？
:::
