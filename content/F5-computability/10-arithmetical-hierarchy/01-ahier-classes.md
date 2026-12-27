---
title: Sigma-n 和 Pi-n 关系
---

一个可枚举集的形式为$\{ x : \exists y \, R(x, y) \}$，其中$R$是可判定的。全集需要在克莱尼谓词$T$（@def:murec-t-predicate）前加上$\forall x \, \exists s$。

::: definition def:ahier-sigma-n ($\Sigma_n$和$\Pi_n$关系)
设 $n \ge 1$。关系 $R \subseteq \mathbb{N}^k$ 是一个 **$\Sigma_n$关系**，如果存在一个可判定的关系 $D \subseteq \mathbb{N}^{k + n}$ 且
$$ R(x) \iff \exists y_1 \, \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_n \; D(x, y_1, \dots, y_n) $$
对所有 $x \in \mathbb{N}^k$。这里 $n$量词交替出现，且 $\mathsf{Q}$在奇数 $n$时为 $\exists$，在偶数 $n$时为 $\forall$。一个 **$\Pi_n$关系** 是形式相同但量词从 $\forall$开始的关系。一个 **$\Delta_n$关系** 是既为 $\Sigma_n$又为 $\Pi_n$的关系。集合 $A \subseteq \mathbb{N}$是**算术集**，当且仅当它对某个 $n$为 $\Sigma_n$时成立。
:::

::: lean def:ahier-sigma-n
:::

班级$\Sigma_n$、$\Pi_n$和$\Delta_n$构成**数理层次**（@fig:ahier-opening）。将$\neg$推入量词中，可得$\Sigma_n$关系的补集是$\Pi_n$。在末尾或开头引入一个新的变量量词，表示$\Sigma_n \cup \Pi_n \subseteq \Delta_{n + 1}$。

$\Sigma_1$集是可枚举集（@thm:cenum-equivalent-forms），而$\Delta_1$集是可判定集（@thm:cenum-complement）。在$\mathbb{N}^k$上通过配对函数（@alg:rgm-pair）同样成立。一个$\Sigma_0$或$\Pi_0$关系表示一个可判定关系。

## 收缩

::: proposition prop:ahier-contraction (收缩)
1. 若$D$可判定，则$\exists y \, \exists z \, D(x, y, z) \iff \exists w \, D(x, \pi_1(w), \pi_2(w))$和$\forall y \, \forall z \, D(x, y, z) \iff \forall w \, D(x, \pi_1(w), \pi_2(w))$具有可判定的矩阵。因此，$n$交替出现的相同量词块置于一个可判定关系之前时，当第一个块是$\exists$时定义了一个$\Sigma_n$关系，当它是$\forall$时定义了一个$\Pi_n$关系。
2. 一个关系是$\Sigma_n$当且仅当它由$\mathfrak{N}$中的一个公式定义，该公式包含$n$个交替的无界量词块，第一个块为$\exists$，置于一个有界公式（@def:pa-delta-zero）之前。对于$\Pi_n$也成立，其第一个块为$\forall$。
:::

::: proof
第一部分：当$(y, z)$遍历$\mathbb{N}^2$时，等价于$w = \pi(y, z)$遍历$\mathbb{N}$，且$\pi_1$与$\pi_2$是可计算的。

第二部分从右到左：一个有界公式定义了一个可判定关系（@alg:pa-delta-zero），而第一部分将每个块合并。从左到右：设$R(x) \iff \exists y_1 \cdots \mathsf{Q} y_n \, D(x, y)$与$D$可判定。则$D$和$\neg D$是可枚举的，因此由@thm:ginc-ce-sigma-one可知存在有界$\theta$和$\theta'$，以及块$u = (u_1, \dots, u_m)$和$v = (v_1, \dots, v_l)$，使得
$$ D(x, y) \iff \mathfrak{N} \models \exists u_1 \cdots \exists u_m \, \theta(x, y, u) \iff \mathfrak{N} \models \forall v_1 \cdots \forall v_l \, \neg \theta'(x, y, v). $$
如果$\mathsf{Q}$是$\exists$，将$\exists u$块与$\theta$放于$D$的位置；如果$\mathsf{Q}$是$\forall$，将$\forall v$块与$\neg \theta'$。新块连接最后一个块，公式共有$n$块。对于$\Pi_n$的证明相同。
:::

::: lean prop:ahier-contraction
:::

在公式内部，受限公式$z + z = (x + y) \cdot S(x + y) + (y + y)$表示$z = \pi(x, y)$，并且它收缩一个块（@fig:ahier-prefixes）。

::: algorithm alg:ahier-classify (前束公式的层级)
一个形如$\mathcal{L}_A$的公式$\varphi$的等级，或“不是该形式”。

1. 去掉最前面的无界量词，直到剩余部分均为有界。如果先出现连接词，输出“不是该形式”。
2. 若无人被剥去，输出$\Delta_0$。否则数一数方块，$n$说，并且若第一个是$\exists$，则输出$\Sigma_n$；若是$\forall$，则输出$\Pi_n$。
:::

```go file=examples/F5/hier/classify.go region=classify
qs, _, err := Prefix(f)
if err != nil || len(qs) == 0 {
    return Level{}, err
}
l := Level{Sigma: qs[0].Kind == fol.Ex, N: 1}
for i := 1; i < len(qs); i++ {
    if qs[i].Kind != qs[i-1].Kind {
        l.N++ // a new block starts here
    }
}
return l, nil
```

水平仅是上界：`Classify`将$\forall y \, \exists z \, (y < z \wedge x = x)$置于$\mathbb{N}$的$\Pi_2$处。

::: figure fig:ahier-prefixes {fig=f5-ahier-prefixes width=1.0}
每个量词相同的块构成一个框。前缀$\exists \exists \forall \forall \exists$有$3$个块，且是$\Sigma_3$。
:::

## 封闭性

::: theorem thm:ahier-closure (封闭性)
设 $n \ge 1$。

1. 如果 $R \subseteq \mathbb{N}^j$ 是 $\Sigma_n$ 且 $f \colon \mathbb{N}^k \to \mathbb{N}^j$ 是完全可计算的，则 $\{ x : R(f(x)) \}$ 是 $\Sigma_n$。因此 $A \le_m B \in \Sigma_n$ 蕴含 $A \in \Sigma_n$。
2. $\Sigma_n$对$\wedge$、$\vee$、$\exists y$以及有界量词$\forall y < z$和$\exists y < z$封闭。
3. $\Pi_n$对$\wedge$、$\vee$、$\forall y$以及受限量词封闭，且$\Delta_n$对$\wedge$、$\vee$、$\neg$以及受限量词封闭。
:::

::: proof
第一部分：$D(f(x), y)$是可判定的。

第二部分中，对于$\wedge$和$\vee$：当绑定变量互不相同时，$(\exists y_1 \forall y_2 \cdots D) \wedge (\exists u_1 \forall u_2 \cdots D')$等价于$\exists y_1 \, \exists u_1 \, \forall y_2 \, \forall u_2 \cdots (D \wedge D')$，而@prop:ahier-contraction合并了这些配对。一个位于前面的$\exists y$连接了第一个块。

对于有界量词，我们通过归纳法证明$n \ge 0$，可知$\Sigma_n$和$\Pi_n$在$\forall y < z$和$\exists y < z$下封闭。对于$n = 0$，程序检查$z$种情况。令$n \ge 1$。一个$\Sigma_n$关系具有形式$\exists v \, P$，其中$P$属于$\Pi_{n - 1}$。然后
$$ \forall y < z \, \exists v \, P(x, y, v) \iff \exists s \, \forall y < z \, P(x, y, \operatorname{entry}(s, y + 1)). $$
从左到右，将见证者 $v_0, \dots, v_{z - 1}$ 编码为一个序列 $s$ (@thm:rgm-sequence-coding)。关系 $P(x, y, \operatorname{entry}(s, y + 1))$ 等于 $\Pi_{n - 1}$（由第1部分及直接补集情况 $n = 1$），同样，其 $\forall y < z$ 也由归纳假设得出。此外，$\exists y < z \, \exists v \, P \iff \exists v \, \exists y < z \, P$ 等于 $\Sigma_n$（由 $\Pi_{n - 1}$ 的归纳假设得出）。$\Pi_n$ 的情况是其对偶情况，由补集得出。

第三部分由第二部分通过补集得出。
:::

::: lean thm:ahier-closure
:::

::: check chk:ahier-classes
1. @alg:ahier-classify给出$\forall x \, \forall y \, \exists z \, \exists w \, (x + y < z \cdot w)$的水平是？
2. $\{ e : W_e \ne \emptyset \}$是$\Sigma_1$集吗？写出量词。
3. 为什么@thm:ahier-closure的证明需要序列$s$来得到$\forall y < z \, \exists v$？
:::
