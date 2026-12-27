---
title: 柯尼希定理
---

第六章定义了基数族的和与积（@def:crd-family-sum）。对于基数族$(\kappa_i)_{i \in I}$，其中$|K_i| = \kappa_i$，和$\sum_i \kappa_i$是不交并$\bigcup_i \{i\} \times K_i$的大小，积$\prod_i \kappa_i$是乘积$\prod_i K_i$的大小。柯尼希定理比较和与积。

::: theorem thm:cof-konig (柯尼希定理)
设$(\kappa_i)_{i \in I}$和$(\lambda_i)_{i \in I}$为基数族，且对每个$i \in I$有$\kappa_i < \lambda_i$。则
$$\sum_{i \in I} \kappa_i < \prod_{i \in I} \lambda_i.$$
:::

::: proof
取集合$K_i$和$L_i$，使$|K_i| = \kappa_i$和$|L_i| = \lambda_i$。令$S = \bigcup_i \{i\} \times K_i$和$P = \prod_i L_i$。

首先，任何函数$F : S \to P$都不是满射。设$F : S \to P$。对每个$i$，集合$D_i = \{F(i, k)(i) : k \in K_i\} \subseteq L_i$是$K_i$的像。所以$|D_i| \le \kappa_i < \lambda_i$，且$L_i \setminus D_i$非空。由选择公理，对每个$i$选取$d(i) \in L_i \setminus D_i$。于是$d \in P$。对每个$(i, k) \in S$，$d(i) \ne F(i, k)(i)$，所以$d \ne F(i, k)$。因此$d$不在$F$的值域中。

其次，假设$g : P \to S$是单射。每个$L_i$非空，所以由选择公理，$P$非空。于是$g$有左逆（@def:left-inverse），即从$S$到$P$的满射。这与第一部分矛盾。所以$|P| \le |S|$不成立。由选择公理，任意两个基数都可比较（@thm:cho-equivalence），所以$|S| < |P|$。
:::

::: lean thm:cof-konig
:::

这就是**柯尼希定理**。证明是对角线论证：点$d$在位置$i$上与$F(i, k)$不同，正如康托尔集在位置$x$上与$f(x)$不同。@fig:cof-konig-diagonal展示了对有限族的论证。

::: figure fig:cof-konig-diagonal {fig=f3-cof-konig-diagonal width=0.6}
$\kappa = (1, 2, 2)$和$\lambda = (2, 3, 3)$的柯尼希对角线。每一行都是和集某个元素的像，即积中的一个元组。拼图$i$的各行在列$i$中至多使用$\kappa_i$个值，已加阴影。新元组$d$在列$i$中取拼图$i$在该列未使用的值，所以$d$与每一行都不同。
:::

康托尔定理是一个特例。

::: proposition prop:cof-cantor-special (由柯尼希定理推出康托尔定理)
对每个基数$\kappa$，$\kappa < 2^\kappa$。
:::

::: proof
设$I$是大小为$\kappa$的集合，对每个$i \in I$，令$\kappa_i = 1$和$\lambda_i = 2$。和$\sum_{i \in I} 1$是$I \times \{0\}$的大小，即$\kappa$。积$\prod_{i \in I} 2$是$I$到$2$的函数集合的大小，即$2^\kappa$（@def:crd-power）。柯尼希定理给出$\kappa < 2^\kappa$。
:::

::: lean prop:cof-cantor-special
:::

这个证明使用了选择公理，而F1中康托尔的证明没有使用（@cor:card-power-larger）。假设$\kappa_i < \lambda_i$不能减弱为$\kappa_i \le \lambda_i$。对于$\kappa = \lambda = (2, 2)$，和与积都是$4$。对于$\kappa_n = \lambda_n = 1$且$n < \omega$，和是$\aleph_0$，积是$1$。

## 有限集合族

对于有限的自然数族，柯尼希定理的证明是一次计算。它不需要选择公理，因为每个$L_i$都是自然数集，都有最小元素。

::: algorithm alg:cof-konig-finite (有限族的对角点)
输入：自然数$\kappa_i < \lambda_i$，其中$i < n$；以及从和到积的映射$F$：对于$j < \kappa_i$，$F(i, j)$是一个元组，其第$k$个分量小于$\lambda_k$。输出：积中的一个元组$d$，它不在$F$的值域中。

对每个$i < n$，标出$F(i, j)(i)$的值，其中$j < \kappa_i$，并令$d(i)$为小于$\lambda_i$的最小未标记值。
:::

至多标出$\kappa_i$个值，所以$d(i) \le \kappa_i < \lambda_i$。

```go file=examples/F3/cof/cof.go region=konig
// Diagonal takes sizes kappa[i] < lambda[i] and a map f from the disjoint sum of the kappa[i] to the product of
// the lambda[i]: for j < kappa[i], f(i, j) is a tuple whose entry k is below lambda[k]. It returns a tuple of the
// product that f misses: entry i avoids entry i of each of the kappa[i] tuples f(i, j).
func Diagonal(kappa, lambda []int, f func(i, j int) []int) []int {
    d := make([]int, len(kappa))
    for i := range kappa {
        used := make([]bool, lambda[i])
        for j := 0; j < kappa[i]; j++ {
            used[f(i, j)[i]] = true
        }
        v := 0
        for used[v] { // stops below lambda[i], since at most kappa[i] values are used
            v++
        }
        d[i] = v
    }
    return d
}
```

测试对四个小族分别在所有映射上运行该算法。对于$\kappa = (1, 2)$和$\lambda = (2, 3)$，和有$3$个元素，积有$6$个，所以共有$6^3 = 216$个映射。每种情形下，元组$d$都不在映射的值域中。测试还检查了2000个随机的族和映射。

::: check chk:cof-konig
1. 设$\kappa = (1, 1)$和$\lambda = (2, 2)$，使$F(0, 0) = (0, 1)$和$F(1, 0) = (0, 0)$。求@alg:cof-konig-finite的元组$d$。
2. 求$\kappa = (1, 2, 3)$与$\lambda = (2, 3, 4)$的和及积。
3. 说出@thm:cof-konig的证明中用到选择公理的三个地方。
:::
