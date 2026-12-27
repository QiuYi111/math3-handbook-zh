---
title: 多边形表和斯佩特模块
---

形状为$\lambda$的表洛伊德张成$M^\lambda$。对一个表图的列群上的表洛伊德进行带符号的和，得到一个在列群作用下变号的向量。这些向量张成我们想要的模。

## 多项表式

对于一个表$t$，置
$$ \kappa_t = \sum_{q \in C_t} \varepsilon(q)\, q , $$
群代数中的一个元素$\mathbb{C}[S_n]$。它作用于$S_n$的每一个表示上。

::: definition def:ytab-polytabloid (多项表式)
设$t$为形状为$\lambda$的杨表。$t$的**多表列向量**是向量
$$ e_t = \kappa_t\{t\} = \sum_{q \in C_t} \varepsilon(q)\, \{qt\} $$
的$M^\lambda$。
:::

::: lean def:ytab-polytabloid
:::

这个和中的表格项$\{qt\}$是互不相同的。确实，$\{qt\} = \{q't\}$意味着$q^{-1}q' \in R_t$，且$q^{-1}q' \in C_t$，所以$q = q'$，因为$R_t \cap C_t = 1$。因此$e_t \ne 0$，且$\{t\}$在$e_t$中的系数是$1$。@fig:ytab-polytabloid展示了情况$t = 12|3$。它的列是$\{1, 3\}$和$\{2\}$，所以$C_t = \{1, (1\ 3)\}$和
$$ e_{12|3} = \{12|3\} - \{23|1\} , $$
其中$\{ab|c\}$是行分别为$\{a, b\}$和$\{c\}$的托布利德。

::: figure fig:ytab-polytabloid {fig=a8-ytab-polytabloid width=0.95}
形状为$t = 12|3$的表$(2, 1)$，其列群为$C_t = \{1, (1\ 3)\}$，其多表loid为两个表loid的带符号和$e_t$。交换第一列数字的对换$(1\ 3)$得到带有符号$-1$的表loid。
:::

::: lemma lem:ytab-polytabloid-action (对多表板的作用) {lean="none: the proof is long and is left to a later pass"}
设$t$为一个杨表，且$\sigma \in S_n$。

1. $\sigma e_t = e_{\sigma t}$.
2. 如果$q \in C_t$，那么$\kappa_t q = \varepsilon(q)\kappa_t$和$e_{qt} = \varepsilon(q)e_t$。
:::

::: proof
1. 由@sec:ytab-opening的第一条性质可知，$q \mapsto \sigma q\sigma^{-1}$是从$C_t$到$C_{\sigma t}$的双射，且映射至$\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$。因此$\sigma\kappa_t\sigma^{-1} = \kappa_{\sigma t}$，且$\sigma e_t = \sigma\kappa_t\sigma^{-1}\{\sigma t\} = \kappa_{\sigma t}\{\sigma t\} = e_{\sigma t}$。
2. 当$p$遍历$C_t$时，$pq$和$\varepsilon(p) = \varepsilon(pq)\varepsilon(q)$也随之变化，因此$\kappa_t q = \sum_p \varepsilon(p)\,pq = \varepsilon(q)\kappa_t$成立。同样地，以$qp$代替$pq$，则有$q\kappa_t = \varepsilon(q)\kappa_t$。由第1部分可知，$e_{qt} = q\kappa_t\{t\} = \varepsilon(q)\kappa_t\{t\} = \varepsilon(q)e_t$成立。
:::

## 斯佩奇模块

::: definition def:ytab-specht (Specht 模块)
**Specht模块** $S^\lambda$是$M^\lambda$中由所有形状为$\lambda$的杨表$t$的多项式表板$e_t$张成的子空间。
:::

::: lean def:ytab-specht
:::

由@lem:ytab-polytabloid-action的第一部分可知，$S^\lambda$是$M^\lambda$的一个子模。由于$S_n$在形状为$\lambda$的表图上是传递的，因此任一多项表图均可生成它：$S^\lambda$由固定$t$时的$\sigma e_t = e_{\sigma t}$张成。所以$S^\lambda$是一个循环模。每个$e_t$在表图基底下具有整数坐标。

有三个形状是熟悉的。

- 对于$\lambda = (n)$，列群是$1$，所以$e_t = \{t\}$，而$S^{(n)} = M^{(n)}$是平凡模。
- 对于$\lambda = (1^n)$，一个托布洛伊德是一个表图，且$C_t = S_n$。对每一个$\sigma$，$\sigma \in C_t$，因此$\sigma e_t = e_{\sigma t} = \varepsilon(\sigma)e_t$由@lem:ytab-polytabloid-action得出。所以$S^{(1^n)}$是$e_t$的行，带有符号特征。
- 对于 $\lambda = (n - 1, 1)$，找出第二行中带有 $k$ 的托利多，其基向量为 $v_k$（属于 $\mathbb{C}^n$）。如果 $t$ 的第一列是 $a, b$，则为 $C_t = \{1, (a\ b)\}$ 和 $e_t = v_b - v_a$。这些向量张成坐标和为 $0$ 的向量，因此 $S^{(n - 1, 1)}$ 是 @prop:rgal-sign-standard 的标准表示。

在这三种情况下，$S^\lambda$的特征是$\chi^\lambda$，由@prop:symr-conjugate决定。对于$(2, 2)$，@exr:symr-column-sums的模是$S^{(2, 2)}$，其特征是$\chi^{(2, 2)}$。下一节证明这对每一个$\lambda$都成立。

::: check chk:ytab-specht
1. 将$e_t$表示为$t = 13|2$的带符号托布利德之和。
2. 在形状为 $(3, 2)$ 的表图 $t$ 对应的 $e_t$ 中有多少个托布利德？对于形状为 $(2, 2, 1)$ 的情况呢？
3. 证明 $e_{12|3} + e_{23|1} + e_{31|2} = 0$。
:::
