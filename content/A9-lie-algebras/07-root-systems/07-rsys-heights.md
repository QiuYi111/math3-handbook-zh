---
title: 正根与高度
---

固定$\Phi$的一个基$\Delta$，其正根为$\Phi^+$。现在我们反过来，从$\Delta$构造出所有的根。

## 逐个添加简单根

::: proposition prop:rsys-add-simple (由简单根得到正根)
设$\beta \in \Phi^+$。

1. 若$\beta \notin \Delta$，则存在$\alpha \in \Delta$满足$(\beta, \alpha) > 0$。对每一个这样的$\alpha$，$\beta - \alpha$和$s_\alpha(\beta)$均为正根。
2. 存在允许重复的简单根$\alpha_{i_1}, \dots, \alpha_{i_k}$，使得$\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$成立，且每一个部分和$\alpha_{i_1} + \dots + \alpha_{i_j}$在满足$1 \leq j \leq k$的条件下都是一个根。
3. 存在简单根$\alpha, \alpha'_1, \dots, \alpha'_p$，其中$p \geq 0$，且$\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha)$。
:::

::: proof
把$\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$写成整数形式，其中$k_\alpha \geq 0$。

1. 我们有$0 < (\beta, \beta) = \sum k_\alpha(\beta, \alpha)$。所以存在某个$\alpha \in \Delta$使$(\beta, \alpha) > 0$成立。设$\alpha$是这样的简单根。由于$\beta$是正根且不是简单根，所以$\beta \neq \pm\alpha$。由@cor:rsys-difference，$\beta - \alpha$是根；由（R3），$s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$也是根。由（R2），$\beta$不是$\alpha$的倍数。所以存在$\alpha' \in \Delta$，满足$\alpha' \neq \alpha$和$k_{\alpha'} > 0$。$\alpha'$在这两个根中的系数仍为$k_{\alpha'} > 0$。由（B2）知它们都是正根。

2. 我们对整数$n = \sum k_\alpha \geq 1$用归纳法。若$\beta \in \Delta$，和只有一项，这也包括$n = 1$的情形。否则，由第1部分得到正根$\beta - \alpha$，它的系数和是$n - 1$。由归纳假设，它是若干简单根之和，且所有部分和都在$\Phi$中。最后再加上$\alpha$。

3. 我们用同样的归纳法。若$\beta \in \Delta$，取$p = 0$。否则按第1部分选取$\alpha$。正根$s_\alpha(\beta)$的系数和更小，因为$\langle\beta, \alpha\rangle > 0$。由归纳假设，它等于$s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha'')$，其中用到的是简单根。对两边都作用$s_\alpha$。
:::

::: lean prop:rsys-add-simple
:::

第一部分需要两次使用（R2）：一次用于差值，一次用于第二个正系数。

由第3部分，简单根和它们的反射确定了$\Phi$。负根也能得到，因为$-\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}s_\alpha(\alpha)$。所以我们能从$\Delta$算出$\Phi$。

::: algorithm alg:rsys-closure (由简单根确定根系)
输入：根系$\Phi$的一个基$\Delta$。输出：$\Phi$。

1. 将简单根列成一个列表。
2. 对于列表中的每一个$\beta$以及每一个$\alpha \in \Delta$，计算$s_\alpha(\beta)$。如果结果是新的，则将其添加到列表中。
3. 当列表中的每一个元素都已处理完毕时停止，并返回该列表。
:::

列表中的所有向量由（R3）知都是根，所以列表是有限的，算法会停止。最终列表包含$\Delta$，并且对每个$s_\alpha$（其中$\alpha \in \Delta$）都不变。所以由第3部分，它包含所有正根，也包含负根。

```go file=examples/A9/rootsys/rootsys.go region=closure
for i := 0; i < len(roots); i++ {
    for _, a := range simple {
        r := Reflect(roots[i], a) // s_a applied to the root
        if !found[r.key()] {
            found[r.key()] = true
            roots = append(roots, r)
        }
    }
}
```

## 高度

::: definition def:rsys-height (高度)
设 $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ 为一个根。根 $\beta$ 相对于 $\Delta$ 的**高度**是 $\operatorname{ht}(\beta) = \sum_{\alpha \in \Delta} k_\alpha$。
:::

::: lean def:rsys-height
:::

高度是非零整数，正根的高度恰好为正。简单根的高度是$1$，没有其他根的高度是它：系数和为$1$的正根就是简单根。由@prop:rsys-add-simple的第2部分，高度为$k$的根是由高度为$k - 1$的根再加一个简单根得到的。所以从$1$到最大高度的每个高度都会出现。

::: definition def:rsys-root-lattice (根格)
$\Phi$的**根格**$Q$是所有$\sum_{\beta \in \Phi} n_\beta\beta$的集合，其中$n_\beta$为整数。
:::

::: lean def:rsys-root-lattice
:::

它是$E$的子群。由（B2），$Q$的每个元素都是$\Delta$的整系数线性组合；由（B1），这些系数是唯一的。所以$Q$由任意一组基的坐标中取整数的点组成。高度可以延拓为一个同态$Q \to \mathbb{Z}$。对$\mu \in Q$和$\alpha \in \Phi$，有$\langle\mu, \alpha\rangle \in \mathbb{Z}$，因为它对$\mu$是线性的。所以$s_\alpha(Q) = Q$。对李代数来说，$Q$包含伴随模的权。

## $G_2$的正根

首先我们证明@ex:rsys-g2-coordinates中的根$\alpha_1$和$\alpha_2$构成一组基。取$\gamma = \tfrac13(-1, -4, 5)$。

| $\beta$ | $\alpha_1$ | $\alpha_2$ | $-\varepsilon_1 + \varepsilon_3$ | $-\varepsilon_2 + \varepsilon_3$ | $\varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $(\beta, \gamma)$ | $1$ | $1$ | $2$ | $3$ | $4$ | $5$ |

所有都是正整数，所以两个正根之和的值至少是$2$。因此$\alpha_1$和$\alpha_2$都不是这样的和，二者都在$\Delta(\gamma)$中。这组基有两个元素，所以它就是$\{\alpha_1, \alpha_2\}$。由于$(\alpha_1, \gamma) = (\alpha_2, \gamma) = 1$，这些值就是高度。

::: example ex:rsys-g2-positive (由两个整数得到$G_2$的全部正根)
设$\alpha_1$和$\alpha_2$是简单根，$\langle\alpha_1, \alpha_2\rangle = -1$，$\langle\alpha_2, \alpha_1\rangle = -3$，如@ex:rsys-g2-coordinates所示。由@prop:rsys-add-simple的第2部分，把$\alpha_1$和$\alpha_2$加在高度为$k$的根上，就得到高度为$k + 1$的根。对高度为$k$的根$\beta \neq \alpha_i$，设$r$和$q$是它沿$\alpha_i$的根链的个数。由较小的高度可知$r$，由@prop:rsys-strings可知$q = r - \langle\beta, \alpha_i\rangle$。所以$\beta + \alpha_i$是根，当且仅当$r > \langle\beta, \alpha_i\rangle$。

| $\beta$ | 高度 | $r$、$\langle\beta, \alpha_1\rangle$ | $\beta + \alpha_1$ | $r$、$\langle\beta, \alpha_2\rangle$ | $\beta + \alpha_2$ |
| --- | --- | --- | --- | --- | --- |
| $\alpha_1$ | $1$ | | 不，由 (R2) | $0$, $-1$ | 根 |
| $\alpha_2$ | $1$ | $0$, $-3$ | 根 | | 否，由 (R2) |
| $\alpha_1 + \alpha_2$ | $2$ | $1$, $-1$ | 根 | $1$, $1$ | 否 |
| $2\alpha_1 + \alpha_2$ | $3$ | $2$, $1$ | 根 | $0$, $0$ | 否 |
| $3\alpha_1 + \alpha_2$ | $4$ | $3$, $3$ | 否 | $0$, $-1$ | 根 |
| $3\alpha_1 + 2\alpha_2$ | $5$ | $0$, $0$ | 否 | $1$, $1$ | 否 |

没有高度为$6$的根，所以也不会有更高的高度。六个正根的高度是$1, 1, 2, 3, 4, 5$，加上它们的负根，共得十二个根。
:::

计算只用到了两个整数。同样的步骤适用于每个根系。所以基的整数$\langle\alpha_i, \alpha_j\rangle$决定了所有根作为简单根的线性组合。第9章把这些整数汇集到一个矩阵中，并用它来分类根系。

## 正根的排序

对于$\beta, \beta' \in \Phi^+$，若我们能通过逐次添加单根，从$\beta$到达$\beta'$，每步只加一个根，则记为$\beta \preceq \beta'$。允许零步。这在$\Phi^+$上构成一个偏序。由定义，它具有自反性和传递性；又因每一步使高度增加$1$，故具有反对称性。同理，$\beta'$覆盖$\beta$当且仅当$\beta' - \beta \in \Delta$成立。所以，哈斯图（@def:hasse-diagram）以高度为各层，@prop:rsys-add-simple的第2部分说明每个根都位于某个单根之上。@fig:rsys-heights-g2在$G_2$中展示了这一点。

::: figure fig:rsys-heights-g2 {fig=a9-rsys-heights-g2 width=0.5}
$G_2$正根的哈斯图，左侧为高度。每条线旁标注所添加的单根。
:::

::: check chk:rsys-heights
1. 求$A_2$和$B_2$的正根及其高度。
2. $\mathfrak{sl}_{n+1}$的根系以$\alpha_i = \varepsilon_i - \varepsilon_{i+1}$为基（第7.9节证明了这一点）。对$i < j$，$\varepsilon_i - \varepsilon_j$的高度是多少？
3. $2\alpha_1 + 2\alpha_2$是否在$G_2$的根格中？它是根吗？
:::
