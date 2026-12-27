---
title: 欧拉有向图与德布鲁因序列
---

一扇门锁在输入最后四位数字与密码相同时开启。一名窃贼依次输入所有$10^4$种代码，需要$40000$次按键。是否存在一个更短的序列，使得每一个代码都作为连续的四位数字出现在其中？这个问题的答案来自有向图的欧拉定理。

## 欧拉回路

本节中，有向图可能有环，即从一个顶点指向自身的弧 $vv$。环会使其顶点的出度增加1，入度也增加1。

::: definition def:dig-eulerian (欧拉有向图)
一个有向图$D$的欧拉回路是恰好经过$D$中每条弧一次的闭合有向途径。如果有向图$D$存在欧拉回路，则称它为**欧拉有向图**。
:::

::: lean def:dig-eulerian
:::

$D$的底层图忽略弧的方向，并去掉环。

::: theorem thm:dig-euler-directed (有向图的欧拉定理) {lean="none: the Digraph library of Mathlib has no walks and no Euler circuits"}
设$D$是一个有至少一条弧的有向图，其底层图是连通的。则$D$存在欧拉回路当且仅当$\deg^{+}(v) = \deg^{-}(v)$对任意顶点$v$成立。
:::

::: proof
欧拉回路进入每个顶点多少次，就离开多少次，所以该条件是必要的。反过来，我们仿照@thm:euler-trail的证明，只作一处改变。从一个有弧离开的顶点$v$出发，只要有未使用的弧，就沿着它继续走。当走到顶点$w \ne v$时，用掉的进入$w$的弧比离开$w$的弧多一条。由于$\deg^{+}(w) = \deg^{-}(w)$，$w$仍有一条未使用的弧离开。所以这段走法只能在$v$停下，而且它是经过$C$的闭合途径。不在$C$上的弧在每一个顶点处仍满足$\deg^{+} = \deg^{-}$。剩余部分的每个连通分量按弧数归纳都有欧拉回路，而且它与$C$有一个公共顶点，因为底层图是连通的。再像D1中那样把这些回路拼接到$C$上。
:::

一个连通的$D$如果处处都有$\deg^{+} = \deg^{-}$，它就是强连通的，因为每条弧都在某条欧拉回路上。证明用的是希尔霍尔策算法。函数`EulerCircuit`在`examples/D3/digraph`中用栈实现该算法：它沿着未使用的弧前进；走不下去时，就把当前顶点记入回路，再退回上一步。

```go file=examples/D3/digraph/digraph.go region=euler
next := make([]int, n) // out[v][next[v]] is the first arc at v not used yet
stack := []int{start}
var circuit []int
for len(stack) > 0 {
    v := stack[len(stack)-1]
    if next[v] < len(out[v]) { // go on along an unused arc
        stack = append(stack, out[v][next[v]])
        next[v]++
    } else { // v is stuck: it is the next vertex of the circuit, read backwards
        circuit = append(circuit, v)
        stack = stack[:len(stack)-1]
    }
}
slices.Reverse(circuit)
```

输出回的回路是倒过来的：一个顶点要在没有未使用的弧离开它时才被记入，而第一个顶点最后才会遇到这种情况。

## 德布鲁因序列

固定一个由$k \ge 2$个字母组成的字母表$0, 1, \dots, k - 1$，以及一个长度$n \ge 2$。

::: definition def:dig-de-bruijn-graph (de Bruijn 图和 de Bruijn 序列)
关于$k$和$n$的**德布鲁因序列**是一个由$k^n$个字母组成的循环序列，其中每个长度为$n$的词都恰好作为$n$个连续字母出现一次，可以首尾相接着读。**德布鲁因图**$B(k, n)$以$k^{n-1}$个长度为$n - 1$的词为顶点。对每个长度为$n$的词$a_1 a_2 \dots a_n$，它有一条从$a_1 \dots a_{n-1}$到$a_2 \dots a_n$的弧。
:::

::: lean def:dig-de-bruijn-graph
:::

弧会舍去其起点的第一个字母，并在末尾添加一个字母。每个顶点的出度为$k$，对应每个添加的字母；入度为$k$，对应每个舍去的字母。该图有$k^n$条弧，对应每个长度为$n$的词。词语$0 \dots 0$和$(k-1) \dots (k-1)$携带环。@fig:dig-de-bruijn展示了$B(2, 3)$。

::: theorem thm:dig-de-bruijn (存在德布鲁因序列) {lean="none: rests on Euler's theorem for directed graphs"}
对所有$k \ge 2$和$n \ge 2$，都存在一个关于$k$和$n$的德布鲁因序列。
:::

::: proof
$B(k, n)$的底层图是连通的：从一个词$x$出发，一步一步添加$y$中的字母，经过$n - 1$步就能到达词$y$。每个顶点的出度等于入度，都是$\deg^{+} = \deg^{-} = k$。因此由@thm:dig-euler-directed，$B(k, n)$存在一个欧拉回路$e_1, e_2, \dots, e_N$，其长度为$N = k^n$。设$x_i$是$e_i$所对应词的最后一个字母。$e_i$的头部就是$e_{i+1}$的尾部，所以$e_{i+1}$对应的词是：把$e_i$对应的词去掉首字母，再在后面接上$x_{i+1}$。由归纳法，$e_i$对应的词是$x_{i-n+1} \dots x_{i-1} x_i$，其中下标按模$N$计算。每个长度为$n$的词恰好对应一条弧，因此在循环序列$x_1, \dots, x_N$中恰好出现一次。
:::

N. G. de Bruijn 于1946年计算了这些序列 [@debruijn1946]。对于 $k = 2$，这样的序列共有 $2^{2^{n-1} - n}$ 个（不计旋转）。第10章用BEST定理计算有向图的欧拉回路，得到对每个 $k$ 来说数目都是 $(k!)^{k^{n-1}} / k^n$。函数 `DeBruijn` 从回路中读出这个序列：

```go file=examples/D3/digraph/digraph.go region=debruijn
circuit := EulerCircuit(DeBruijnGraph(k, n), 0)
seq := make([]int, 0, len(circuit)-1)
for _, v := range circuit[1:] {
    seq = append(seq, v%k) // the letter that the arc into v adds
}
```

对于这把锁，关于$k = 10$和$n = 4$的德布鲁因序列有$10^4$个数字。把它前三个数字重复加到末尾，再输入，就能用$10003$次按键试遍所有密码。没有序列能做得更好，因为第三个按键之后的每一次按键最多只会结束一个新密码。

::: figure fig:dig-de-bruijn {fig=d3-dig-de-bruijn width=0.62}
德布鲁因图 $B(2, 3)$：它的顶点是长度为2的四个字，它的八条弧是长度为3的字，在 $00$ 和 $11$ 处有环。弧上的数字给出从 $00$ 出发的一条欧拉回路。这些弧的末位字母按这个顺序排列，就得到德布鲁因序列 $0\,1\,0\,1\,1\,1\,0\,0$，也就是 `DeBruijn(2, 3)` 返回的结果。
:::

::: check chk:dig-de-bruijn
1. 验证长度为3的每一个二进制词在循环序列$0\,0\,0\,1\,0\,1\,1\,1$中恰好出现一次。
2. $B(3, 2)$有多少个顶点和弧？
3. 有一个包含弧 $12$、$23$、$31$、$14$ 和 $41$ 的有向图。它有欧拉回路吗？
:::
