---
title: 权重图
---

## 重数

设$V$是$\mathfrak{sl}_2$上的有限维模。对$\lambda \in \mathbb{C}$，设$n_\lambda$是$\lambda$作为$h$在$V$上的特征多项式的根的重数；若$\lambda$不是根，则取$n_\lambda = 0$。当$h$在$V$上可对角化时，$n_\lambda = \dim V_\lambda$。当$V$是不可约模的直和时，就是这种情况；这可由@thm:sltw-classification的基看出。第2.7节表明每个$V$都是这样的和，所以这两个数最终总是一致的。

::: proposition prop:sltw-symmetric (权重是整数，对称且单峰。) {lean="none: needs the classification of the modules of sl2 of finite dimension, which Mathlib does not have"}
设$V$是$\mathfrak{sl}_2(\mathbb{C})$上的有限维模。则$n_\lambda = 0$，除非$\lambda$是整数。对所有整数$\lambda$，有$n_{-\lambda} = n_\lambda$和$n_\lambda \ge n_{\lambda + 2}$，只要$\lambda \ge -1$。
:::

::: proof
若$V \ne 0$，取维数最小的非零子模$V_1$，它不可约。在$V/V_1$中重复这一步骤，如此继续。这样得到一串子模$0 = V_0 \subset V_1 \subset \dots \subset V_r = V$，每个商$V_j/V_{j-1}$都不可约；所以由@thm:sltw-classification，对某个整数$m_j \ge 0$有$V_j/V_{j-1} \cong V(m_j)$。

取$V_1$的一组基，把它扩充为$V_2$的一组基，如此继续。在这组基下，$h$的矩阵是块上三角的，其中$h$在$V_j/V_{j-1}$上的矩阵是第$j$个对角块。所以$h$在$V$上的特征多项式是各模$V(m_j)$上特征多项式的乘积。$V(m_j)$的根是$m_j, m_j - 2, \dots, -m_j$，每个根的重数都是$1$。所以
$$ n_\lambda = \#\{ j : \lvert \lambda \rvert \le m_j \text{ and } m_j - \lambda \text{ is even} \} $$ {#eq:sltw-count-strings}
对于整数$\lambda$，以及所有其他$\lambda$的情况为$n_\lambda = 0$。右边的表达式在$\lambda$变为$-\lambda$时不变。若$\lambda \ge -1$，则$\lvert \lambda \rvert \le \lvert \lambda + 2 \rvert$，因此每一个对$\lambda + 2$有效的$j$也对$\lambda$有效。
:::

所以沿偶权重方向，重数上升到权重$0$然后下降。沿奇权重方向，重数上升到$-1$，在$-1$和$1$处相等，然后下降。一个先上升后下降、允许相等的相邻项的有限序列称为单峰的。两种奇偶性不混合：在$V(4) \oplus V(1)$中，权重$4, 3, 2, 1, 0$的重数为$1, 0, 1, 1, 1$。

## 读出各个和项

::: definition def:sltw-weight-diagram (权重图)
有限维模$V$在$\mathfrak{sl}_2$上的[权重图]{.idx}是一行整数，每个整数$\lambda$上方叠放$n_\lambda$个点。
:::

::: lean def:sltw-weight-diagram
:::

@fig:sltw-weight-diagram给出了一个例子。设$V$是不可约模的直和，并设$a_m$是同构于$V(m)$的和项的个数。那么，将每个和项所对应的一个$j$代入@eq:sltw-count-strings，就得到$n_m = a_m + a_{m+2} + a_{m+4} + \dots$对$m \ge 0$的结果，所以
$$ a_m = n_m - n_{m+2} \qquad (m \ge 0) . $$ {#eq:sltw-multiplicity}
特别是，这些数$a_m$仅依赖于$V$，而不依赖于它作为和的写法。

::: figure fig:sltw-weight-diagram {fig=a9-sltw-weight-diagram width=0.8}
维数为$14$的模的权重图。权重从$-4$到$4$的重数为$1, 0, 3, 1, 4, 1, 3, 0, 1$。位于$0$和$1$上方的实心点是@cor:sltw-count所计数的点。
:::

::: corollary cor:sltw-count (和项的个数) {lean="none: needs the decomposition of a module of sl2 into irreducible parts, which Mathlib does not have"}
设$\mathfrak{sl}_2(\mathbb{C})$上的有限维模$V$是不可约模的直和。和项的个数是$\dim V_0 + \dim V_1$。
:::

::: proof
$V(m)$的权重为$m, m - 2, \dots, -m$，每个权重的重数为$1$。若$m$为偶数，则$0$是$V(m)$的权重，而$1$不是。若$m$为奇数，则$1$是权重，而$0$不是。所以每个和项给$\dim V_0 + \dim V_1$恰好增加$1$。
:::

::: example ex:sltw-read-diagram (切割一个图示)
对于@fig:sltw-weight-diagram的图，有$n_4 = 1$、$n_3 = 0$、$n_2 = 3$、$n_1 = 1$和$n_0 = 4$。公式@eq:sltw-multiplicity给出
$$ a_4 = 1, \qquad a_3 = 0, \qquad a_2 = 3 - 1 = 2, \qquad a_1 = 1 - 0 = 1, \qquad a_0 = 4 - 3 = 1 . $$
各项为 $V(4)$，$V(2)$出现两次，$V(1)$和$V(0)$（@fig:sltw-strings）。维度相加得 $5 + 3 + 3 + 2 + 1 = 14$，项数为 $n_0 + n_1 = 4 + 1 = 5$。
:::

::: figure fig:sltw-strings {fig=a9-sltw-strings width=0.8}
把@fig:sltw-weight-diagram的图切分成若干条弦，每个和项占一行。有$1$条长度为$5$的弦，$2$条长度为$3$的弦，$1$条长度为$2$的弦，$1$条长度为$1$的弦。该模是$V(4) \oplus V(2) \oplus V(2) \oplus V(1) \oplus V(0)$。
:::

我们也可以先取掉最长的弦。这可以判断一组数是否不对应任何模。

::: algorithm alg:sltw-decompose (从权重读出和项)
输入：重数$n_\lambda$，其中$\lambda$为整数，只有有限多个重数不为$0$。输出：和项$V(m)$的个数$a_m$，或者回答没有模具有这些重数。

1. 设$M$为满足$n_\lambda \ne 0$的最大的$\lvert \lambda \rvert$，如果没有就取$0$。
2. 对于$m = M, M - 1, \dots, 0$：置$a_m = n_m$。若$a_m < 0$，回答“否”并停止。从$n_m, n_{m-2}, \dots, n_{-m}$中减去$a_m$。
3. 若还有某个$n_\lambda$不为$0$，则回答“否”。否则输出这些数$a_m$。
:::

```go file=examples/A9/sl2/decompose.go region=decompose
for m := top; m >= 0; m-- {
    n := left[m] // the number of summands V(m)
    if n < 0 {
        return nil, false
    }
    if n > 0 {
        out[m] = n
    }
    for w := m; w >= -m; w -= 2 {
        left[w] -= n // take off n strings
    }
}
```

任何模的重数都是若干条弦的和，由@eq:sltw-count-strings可知。对于这样的输入，当步骤 2 到达$m$时，顶部权重较大的弦已经消失，$m$处剩下的是从这里开始的弦的数目。经过$m = 0$后，所有弦都已消失，步骤 3 什么也没找到。所以算法不会回答“否”，而“否”这个答案是对的。如果算法最后得到数字$a_m \ge 0$，那么这个输入就是$a_m$个$V(m)$在所有$m$上的直和的图。

::: check chk:sltw-weight-diagrams
1. 不可约直和的模，其权重$4, 2, 0, -2, -4$的重数为$1, 2, 2, 2, 1$。求各个直和项。
2. 是否存在一个有限维模，其权重为$3, 1, 1, -1, -3$？
3. $V(5) \oplus V(4) \oplus V(4)$有多少个直和项？用@cor:sltw-count检验。
:::
