---
title: 计算
---

布里顿引理和合并群的正规形，变成了用栈运行的程序。

::: algorithm alg:bsth-reduce (BS(m, n) 中的布里顿约化)
输入：一个词$a^{k_0}t^{\varepsilon_1}a^{k_1} \cdots t^{\varepsilon_r}a^{k_r}$。输出：$BS(m, n)$中同一元素的一个约化词。

1. 从$a^{k_0}$开始，依次加上成对的$t^{\varepsilon_i}a^{k_i}$。
2. 每一步之前，观察目前已拼出的词末尾的$t^{\delta}a^k$。如果$\delta = 1$、$\varepsilon_i = -1$且$m$整除$k$，就把$t^{\delta}a^kt^{\varepsilon_i}$替换为$a^{kn/m}$。如果$\delta = -1$、$\varepsilon_i = 1$且$n$整除$k$，就把它替换为$a^{km/n}$。然后把末尾的$a$的幂合并起来。
:::

每步之后，这个词都是约化的，因为只有末尾才可能出现一个“压缩”。由@thm:bsth-britton可知，该元素等于$1$当且仅当输出为$a^0$。@ex:bsth-not-one中的词不变，而程序把它在$a \mapsto a^2$下的像约化到$a^0$。指数可以呈指数级增长，例如$BS(1, 2)$中的$t^rat^{-r} = a^{2^r}$。

```go file=examples/G17/trees/trees.go region=reduce
// Reduce removes all pinches from w.
func (g BS) Reduce(w Word) Word {
    r := Word{A: []int{w.A[0]}}
    for i, e := range w.T {
        k := len(r.T)
        from, to := g.N, g.M // for t^-1 a^from t = a^to
        if e == -1 {
            from, to = g.M, g.N
        }
        if k > 0 && r.T[k-1] == -e && r.A[k]%from == 0 {
            c := r.A[k] / from * to
            r = Word{r.A[:k], r.T[:k-1]}
            r.A[k-1] += c + w.A[i+1]
            continue
        }
        r = Word{append(r.A, w.A[i+1]), append(r.T, e)}
    }
    return r
}
```

::: algorithm alg:bsth-sl2 (把一个矩阵写成词)
$M \in SL(2, \mathbb{Z})$的在$M$中于$S$和$U$的正规形式。

1. 设$c$为$M$第一列中位于$a$下方的元素。只要$c \neq 0$，就把$a = qc + r$用$0 \leq |r| < |c|$除，记下商$R^qS$，并把$M$替换为$S^{-1}R^{-q}M$。
2. 最后得到$M = \pm R^q$。记下这个因子。
3. 将$R$替换为$-SU$，将$R^{-1}$替换为$-U^2S$。用$S^2 = U^3 = -I$连接相邻项，并收集符号。
:::

第一步中，第一列变为$(c, -r)$，因此$|c|$减少，算法停止。对于矩阵@ex:bsth-matrix，它给出我们 previously 找到的词。

::: check chk:bsth-computing
1. 对$BS(2, 3)$中的$t^{-1}a^3ta^2t^{-1}$，手动运行@alg:bsth-reduce。
2. 两个人用不同方式把同一个矩阵写成词，并各自把词化为正规形。他们得到什么？
:::
