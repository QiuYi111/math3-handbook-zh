---
title: 标准基底
---

表板生成$S^\lambda$，但共有$n!$个，且远非线性无关。本节说明，标准表的表板构成一组基。线性无关性来自表板上的一个序，生成性则来自一些关系，这些关系可以改写任意表板。

## 表板的支配关系

设$\{t\}$是形状$\lambda$的表板，$k = 1, \dots, n$。令$m_{ik}(t)$为$\{t\}$前$i$行中不超过$\le k$的数的个数。若对所有$i$和$k$都有$m_{ik}(s) \ge m_{ik}(t)$，则称$\{s\}$支配$\{t\}$，记作$\{s\} \trianglerighteq \{t\}$。若所有这些数都相同，则每行的数相同，所以$\{s\} = \{t\}$。因此这是一个偏序，当$\{s\} \trianglerighteq \{t\}$且$\{s\} \ne \{t\}$时记作$\{s\} \triangleright \{t\}$。位于较高行的小数使表板较大。@fig:ytab-dominance-tabloids展示了形状$(2, 2)$的六个表板的序。

::: figure fig:ytab-dominance-tabloids {fig=a8-ytab-dominance-tabloids width=0.95}
形状$(2, 2)$的六个表板的支配序，较大的表板在上方，每条边表示一个覆盖关系。表板$\{12|34\}$最大，$\{34|12\}$最小。表板$\{14|23\}$和$\{23|14\}$不可比较。
:::

::: lemma lem:ytab-dominance-tabloids (表板的支配关系) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
设$t$是一个形状为$\lambda$的杨表。

1. 若$k < l$，且$k$位于$\{t\}$中比$l$更低的行，则$(k\ l)\{t\} \triangleright \{t\}$。
2. 若$t$是标准表，且$q \in C_t$，$q \ne 1$，则$\{qt\} \triangleleft \{t\}$。
:::

::: proof
1. 设$l$位于第$a$行，$k$位于第$b$行，$a < b$，并令$s = (k\ l)t$。对$r < k$和$r \ge l$，$\le r$在$s$和$t$中位于相同的行。对$k \le r < l$，$k$从第$b$行上移到第$a$行，其他$\le r$不动。所以对$a \le i < b$，有$m_{ir}(s) = m_{ir}(t) + 1$，对其他$i$，有$m_{ir}(s) = m_{ir}(t)$。
2. 若表中同一列里较大的数位于较小的数上方，则称这两个数构成一个逆序。我们按$s$的逆序个数对$s = qt$归纳证明这一断言。$s$各列中的数集与$t$各列中的数集相同。若$s$没有逆序，则其各列递增，所以$s = t$，$q = 1$。否则，$s$的某列中有两个相邻方格，$l$在$k$上方，且$k < l$。交换它们得到$s' = (k\ l)s = (k\ l)q\,t$，其中$(k\ l)q \in C_t$，逆序数少一个。由第1部分，$\{s\} \triangleleft \{s'\}$。由归纳，$\{s'\} \trianglelefteq \{t\}$，当$s' = t$时取等号。所以$\{s\} \triangleleft \{t\}$。
:::

所以对标准$t$，表板$\{t\}$在$e_t$中以系数$1$出现，且$e_t$的所有其他表板都严格位于它下方。

## Garnir 关系

对整数集合$A$，令$S_A$为固定所有其他数的$A$的置换群。

::: proposition prop:ytab-garnir (Garnir 关系) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
设$t$是形状$\lambda$的杨表。设$A$是$t$第$j$列中的数集，$B$是第$j + 1$列中的数集，且$|A| + |B| > \lambda'_j$。让$\pi$遍历$S_A \times S_B$在$S_{A \cup B}$中左陪集的一组代表元。则
$$ \sum_\pi \varepsilon(\pi)\, e_{\pi t} = 0 . $$ {#eq:ytab-garnir}
:::

::: proof
置入 $G = S_{A \cup B}$ 和 $G^- = \sum_{\sigma \in G}\varepsilon(\sigma)\sigma$。令 $q \in C_t$。在 $qt$ 中，$A$ 的数值仍位于 $j$ 列，$B$ 的数值位于 $j + 1$ 列，每项位于不同的行。这两列最多有 $\lambda'_j$ 行。从 $|A| + |B| > \lambda'_j$ 起，某一行的 $qt$ 同时包含一个 $a \in A$ 和一个 $b \in B$。置换 $(a\ b)$ 位于 $G$ 且固定 $\{qt\}$。如同 @lem:ytab-submodule 的第一部分，将 $G$ 按 $\{1, (a\ b)\}$ 的陪集划分，得到 $G^-\{qt\} = 0$。因此 $G^-e_t = \sum_q \varepsilon(q)G^-\{qt\} = 0$。现在令 $H = S_A \times S_B$ 和 $H^- = \sum_{h \in H}\varepsilon(h)h$。则 $G^- = \sum_\pi \varepsilon(\pi)\pi H^-$。由于 $H \subseteq C_t$，@lem:ytab-polytabloid-action 给出 $H^-e_t = \sum_h \varepsilon(h)^2 e_t = |H|e_t$。因此 $0 = G^-e_t = |H|\sum_\pi \varepsilon(\pi)\pi e_t$，即 @eq:ytab-garnir。
:::

每一个恒等式@eq:ytab-garnir都是一个**加尼尔关系**。当$t$的一行存在下降时，就使用它。让$t$的列递增，并令$t(i, j) > t(i, j + 1)$。取$A$为第$j$列从第$i$行往下的一组数，取$B$为第$j + 1$列从第$1$行到第$i$行的一组数。则$|A| + |B| = \lambda'_j + 1$，且$B$中的每一个数都小于$A$中的每一个数。
$$ t(1, j + 1) < \dots < t(i, j + 1) < t(i, j) < t(i + 1, j) < \cdots . $$
一个$S_A \times S_B$的陪集由移动到$A$位置的集合固定。因此，我们可以取$\pi$为将集合$A' \subseteq A$与大小相同的集合$B' \subseteq B$互换的置换。术语$\pi = 1$是$e_t$，关系通过其他项表示为$e_t$。@fig:ytab-garnir展示了情形$t = 12|43$，其中包含$A = \{4\}$和$B = \{2, 3\}$。$(2\ 4)$和$(3\ 4)$的项给出$e_{12|43} = e_{14|23} + e_{12|34}$。对$14|23$的第二列进行排序得到$e_{14|23} = -e_{13|24}$，所以
$$ e_{12|43} = e_{12|34} - e_{13|24} . $$

::: figure fig:ytab-garnir {fig=a8-ytab-garnir width=0.95}
一步化为标准形状$(2, 2)$。表图$12|43$在其第二行有下降$4 > 3$。Garnir关系对$A = \{4\}$和$B = \{2, 3\}$通过标准表图$12|34$和$13|24$写出其多项式表图。
:::

## 基础

::: theorem thm:ytab-standard-basis (标准基底) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
形状为$\lambda$的标准杨表的极表$e_t$（$t$遍历这些标准杨表）构成$S^\lambda$的一组基。每个极表都是它们整数系数的线性组合。
:::

::: proof
独立性。标准表图具有递增的行，因此由其表类唯一确定，不同的标准表图$t_1, \dots, t_m$具有不同的表类。设$\sum_k c_k e_{t_k} = 0$包含某些$c_k \ne 0$。在所有$t_k$中，那些具有$c_k \ne 0$的，选出一个，比如$t_1$，使其$\{t_1\}$最大。根据@lem:ytab-dominance-tabloids的第2部分，$e_{t_k}$的每一个表类都是$\trianglelefteq \{t_k\}$。因此，$\{t_1\}$不会出现在其他具有$c_k \ne 0$的$e_{t_k}$中，因为否则将与$\{t_1\} \triangleleft \{t_k\}$的最大性矛盾。它在该和中的系数是$c_1 \ne 0$，这产生矛盾。

张成。由@lem:ytab-polytabloid-action，$e_{qt} = \pm e_t$对$q \in C_t$成立。因此每个多项式表象都是$\pm e_t$对一个列严格递增的表$t$的。对于这样的$t$和$k \le n$，令$c_{jk}(t)$为前$j$列中$\le k$的个数。若$c_{jk}(s) \ge c_{jk}(t)$对所有$j, k$成立，且其中至少有一个是严格不等，则记为$[s] \triangleright [t]$。假设某个$e_t$不是标准多项式表象的整数线性组合，且选取这样的$t$使其$[t]$最大。则$t$不是标准的，因此某行存在下降点。应用上述Garnir关系：$e_t = -\sum_{\pi \ne 1}\varepsilon(\pi)e_{\pi t}$，且$e_{\pi t} = \pm e_s$，其中$s$对$\pi t$的列进行排序。表$\pi t$交换列$j$中的$A' \subseteq A$与列$j + 1$中的$B' \subseteq B$，其中$|A'| = |B'| \ge 1$以及$B'$中的每一个数都小于$A'$中的每一个数。对每个$k$，列$j$获得的$\le k$数量不少于其失去的数量，且对$k = \max B'$而言获得更多。列$j$与$j + 1$共同保持其元素集合，其余列也保持不变。因此$c_{jk}(s) \ge c_{jk}(t)$对所有$k$成立，且对$k = \max B'$有严格不等，其余$c_{ik}$不变，而$[s] \triangleright [t]$成立。由$t$的选择，每个$e_s$都是标准多项式表象的整数线性组合，于是$e_t$也是，矛盾。
:::

::: corollary cor:ytab-dimension ($\chi^\lambda$的次数) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$\dim S^\lambda = \chi^\lambda(1) = f^\lambda$是形状为$\lambda$的标准表格的数量。在标准多表板所构成的基底下，每一个$\sigma \in S_n$作用于$S^\lambda$，通过一个整数矩阵。
:::

::: proof
第一个结论由@thm:ytab-standard-basis和@thm:ytab-irreducible得出。对于第二个结论，$\sigma e_t = e_{\sigma t}$是一个多项式表列，其坐标为整数，由@thm:ytab-standard-basis可知。
:::

这就是扬的自然表示。它将@cor:ytab-rational从有理矩阵改进为整数矩阵。

## 计算矩阵

独立性的证明也给出了坐标。将一个表写成行的字词$1, 2, \dots, n$。若$\{s\} \triangleright \{t\}$，则在不同行中第一个数$k$，$m_{ik}$的定义表明$k$在$\{s\}$中更高。因此，$\{s\}$的字词在字典序中更小。故对于$v = \sum_t c_t e_t$在标准$t$上的情况，表$v$的最小字词是$\{t\}$，对应某个$t$，满足$c_t \ne 0$，且其在$v$中的系数为$c_t$。

::: algorithm alg:ytab-specht (一个Specht模块的矩阵)
一个划分 $\lambda$ 的 $n$ 和 $\sigma \in S_n$。输出：在标准多表板基底下，矩阵 $\sigma$ 在 $S^\lambda$ 上的表示。

1. 列出具有@alg:ytab-standard的标准表图。
2. 对于每个标准$t$，在表格基底下取$v = e_{\sigma t}$。重复：取$v$的最小字典序表格$\{s\}$，将其系数$c$记为$s$处的坐标，并从$v$中减去$ce_s$，直到$v = 0$。
3. $e_{\sigma t}$的坐标构成$t$的列。
:::

```go file=examples/A8/young/young.go region=specht
for len(w) > 0 {
    top := ""
    for k := range w {
        if top == "" || k < top {
            top = k
        }
    }
    s, ok := index[top]
    if !ok {
        panic("young: the vector is not in the Specht module")
    }
    c := w[top]
    x[s] = c
    for k, a := range Polytabloid(std[s]) {
        w[k] -= c * a
        if w[k] == 0 {
            delete(w, k)
        }
    }
}
```

对于$S^{(2, 1)}$，以$e_{12|3}, e_{13|2}$为基底，该程序找出
$$ (1\ 2) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
包装的检验检查了$n \le 4$这些矩阵的乘法是否符合置换关系，以及$n \le 5$它们的迹是否等于$\chi^\lambda$。

::: check chk:ytab-basis
1. $\{13|24\} \trianglerighteq \{14|23\}$？$\{14|23\} \trianglerighteq \{23|14\}$？
2. 将$e_{21|3}$以$e_{12|3}, e_{13|2}$为基表示。
3. 计算两个矩阵乘积的迹，并与$\chi^{(2, 1)}$在$3$循环下的值进行比较。
:::
