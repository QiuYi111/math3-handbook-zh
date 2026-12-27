---
title: 计算
---

电脑可以以两种方式使用本章内容。对于有公式的函数，它可以找出所有临界点及其索引。对于仅在网格顶点上已知的函数，没有导数，但存在由箭头构成的梯度，以及临界单元的复合结构。

## 函数在环面上的所有临界点

设$f$是定义在$\mathbb{R}^2/(2\pi\mathbb{Z})^2$上的三角多项式，它是若干项的和$a \cos(jx + ky + \varphi)$。某一项的二阶与三阶导数在范数下的大小至多为$|a|(j^2 + k^2)$和$|a|(j^2 + k^2)^{3/2}$。设$B$和$L$分别为所有项的上述上界之和。因此$\nabla f$的Lipschitz常数为$B$，Hessian矩阵$H$在算子范数下的Lipschitz常数为$L$。我们记$s(m)$为$H(m)$的最小特征值的绝对值。

::: algorithm alg:mrse-critical-points (三角多项式的临界点)
$f$以及最大深度。从正方形$[0, 2\pi]^2$开始。

1. 设$m$为正方形的中心，$R$为$m$到一个顶点的距离。若$|\nabla f(m)| > BR$，则舍去该正方形。
2. 若$s(m) > 6LR$，则设$T(x) = x - H(m)^{-1}\nabla f(x)$。若$|T(m) - m| > \frac32 R$，则去掉平方项。否则，从$m$开始迭代$T$，将极限$p$加入列表，除非它已存在，并记录$H(m)$的索引。
3. 在所有其他情况下，将正方形分成四份，分别处理每一部分。如果深度用尽，则报错停止。

临界点及其索引。测试：$c_0 - c_1 + c_2 = 0$。
:::

*为何正确。* 若平方区域包含一个临界点 $q$，则 $|\nabla f(m)| \leq B|m - q| \leq BR$，因此步骤1不会遗漏任何临界点。在步骤2中，设 $x$位于以 $m$为中心、半径为 $3R$的圆盘内。在此区域内，有 $\lVert H(x) - H(m) \rVert \leq 3LR < \frac12 s(m)$。因此，$T$的导数，即 $I - H(m)^{-1}H(x)$，其范数小于 $\frac12$。$T$的不动点就是 $f$的临界点。若该平方区域包含其中一个，比如 $q$，则
$$ |T(m) - m| \leq |T(m) - T(q)| + |q - m| \leq \tfrac12 R + R . $$
所以第二个测试没有临界点。如果$|T(m) - m| \leq \frac32 R$，则$T$将圆盘映射到自身，因为$|T(x) - m| \leq \frac12 \cdot 3R + \frac32 R$。因此由压缩原理可知，在圆盘内恰好存在一个临界点$p$，且每一步误差减半。海森矩阵在圆盘内没有特征值$0$，所以其索引在$p$和$m$处相同。

*为何终止。* 设$f$为一个莫尔斯函数。则$\nabla f$与$s$无公共零点。因此$|\nabla f|/B$与$s/(6L)$的最大值在环面上有正的最小值，且平方后小于$R$的区域不会再被切割。函数$\cos x$具有临界点的圆，程序因此以错误结束。

```go file=examples/G9/morse/trig.go region=critical
// CriticalPoints returns all critical points of f on the torus. It fails if
// a square of the given depth passes neither test.
func (f TrigPoly) CriticalPoints(depth int) ([]Critical, error) {
    b2, l3 := f.bounds()
    var list []Critical
    var search func(x, y, h float64, depth int) error
    search = func(x, y, h float64, depth int) error {
        r := h * math.Sqrt2
        g1, g2, a, b, c := f.jet(x, y)
        if math.Hypot(g1, g2) > b2*r {
            return nil // no critical point in the square
        }
        if smin(a, b, c) > 6*l3*r {
            det := a*c - b*b
            step := func(u, v float64) (float64, float64) {
                g1, g2, _, _, _ := f.jet(u, v)
                return u - (c*g1-b*g2)/det, v - (a*g2-b*g1)/det
            }
            u, v := step(x, y)
            if math.Hypot(u-x, v-y) > 1.5*r {
                return nil
            }
            for i := 0; i < 50; i++ {
                u, v = step(u, v)
            }
            list = add(list, Critical{u, v, f.Value(u, v), index(a, b, c)})
            return nil
        }
        if depth == 0 {
            return ErrDegenerate
        }
        for _, s := range [4][2]float64{{-1, -1}, {-1, 1}, {1, -1}, {1, 1}} {
            if err := search(x+s[0]*h/2, y+s[1]*h/2, h/2, depth-1); err != nil {
                return err
            }
        }
        return nil
    }
    err := search(math.Pi, math.Pi, math.Pi, depth)
    return list, err
}
```

对于$\cos x + \cos y$，程序找出数值$1, 2, 1$。对于具有@ex:mrse-torus的环，结合$R = 1$和$r = 0.4$，它找出表中$\sin\alpha = 0.15$、$0.7$和$1$的四个值，误差低于$10^{-12}$。计算使用了近似数值，因此这并非证明。对$\chi$的测试将找到一个丢失的点。

## 由箭头组成的梯度

现在设$K$为一个有限胞复形，例如由正方形构成的表面，其胞链群为$C_k$，并带有$k$-胞的基。对于一个$k$-胞$\sigma$和一个$(k-1)$-胞$\tau$，设$[\sigma : \tau]$为$\tau$在$\partial\sigma$中的系数。

::: definition def:mrse-discrete (离散梯度) {lean="none: Mathlib has no discrete Morse theory"}
一个**离散梯度**在$K$上是若干对$(\tau, \sigma)$的单元格，每对包含$\dim\sigma = \dim\tau + 1$和$[\sigma : \tau] = \pm 1$。每个单元格最多出现在一对中，且不存在闭合路径。一条*路径*是集合中不同对$(\tau_1, \sigma_1), (\tau_2, \sigma_2), \dots, (\tau_l, \sigma_l)$的序列，满足$[\sigma_i : \tau_{i+1}] \neq 0$对所有$i$成立，当且仅当$l \geq 2$和$[\sigma_l : \tau_1] \neq 0$时称为*闭合路径*。不在任何一对中的单元格称为*临界点*。
:::

我们以箭头从$\tau$指向$\sigma$来表示一对，如@fig:mrse-discrete所示。路径沿着箭头前进，且向下延伸。

::: figure fig:mrse-discrete {fig=g9-mrse-discrete width=0.95}
(a) 环面上的$6 \times 6$方格网格，带有离散梯度。相对的两边粘合在一起。临界胞腔是一个顶点、两条边和一个正方形。(b) 从临界正方形出发，有两条路径通向每个临界边。它们的符号相反，因此边界为$0$。
:::

对于一个临界$k$-胞$\sigma$和一个临界$(k-1)$-胞$\tau$，考虑所有具有$[\sigma : \tau_1] \neq 0$和$[\sigma_l : \tau] \neq 0$的路径，以及当$[\sigma : \tau] \neq 0$时的空路径。令$n(\sigma, \tau) \in \mathbb{Z}$为这些路径权重的和。
$$ [\sigma : \tau_1] \cdot \prod_{i=1}^{l} \bigl( -[\sigma_i : \tau_i] \, [\sigma_i : \tau_{i+1}] \bigr) , \qquad \tau_{l+1} = \tau , $$ {#eq:mrse-path-weight}
其中空路径的权重为$[\sigma : \tau]$。

::: theorem thm:mrse-discrete (临界细胞群) {lean="none: Mathlib has no discrete Morse theory"}
设$M_k$是临界$k$-胞的自由阿贝尔群。映射$\sigma \mapsto \sum_\tau n(\sigma, \tau)\, \tau$使$M$成为一个链复形，且$H_k(M) \cong H_k(K; \mathbb{Z})$对所有$k$成立。
:::

::: proof
令$L_k$由作为一对中偏下胞腔的$k$-胞腔张成，$U_k$由作为偏上胞腔的那些张成。于是$C_k = M_k \oplus U_k \oplus L_k$。令$A \colon U_{k+1} \to L_k$为$\partial$再复合上到$L_k$的投影，并对每一对$(\tau, \sigma)$令$P \colon L_k \to U_{k+1}$为$P(\tau) = [\sigma : \tau]\, \sigma$。那么
$$ AP(\tau) = \tau - N(\tau) , \qquad N(\tau) = -\sum_{\tau' \neq \tau} [\sigma : \tau] \, [\sigma : \tau'] \, \tau' , $$
其中$\tau'$遍历下层单元。$N^i(\tau)$的一项属于$i + 1$对的路径。不存在闭合路径，因此路径中的对均不相同，且对大的$i$有$N^i = 0$。故$AP$可逆。映射$P$也可逆，且有$A^{-1} = P \sum_i N^i$。

设 $E_k = U_k + \partial U_{k+1} \subseteq C_k$。这是 $C$ 的一个子复流形。我们断言 $C_k = M_k \oplus E_k$，且 $E$ 没有上同调。给定 $x \in C_k$，减去 $\partial A^{-1}(l)$，其中 $l$ 是 $x$ 在 $L_k$ 中的部分。其余部分位于 $M_k \oplus U_k$。因此 $C_k = M_k + E_k$。若 $u + \partial u' \in M_k$ 与 $u \in U_k$ 和 $u' \in U_{k+1}$，则其在 $L_k$ 中的部分是 $A(u') = 0$。所以 $u' = 0$，且 $u \in M_k \cap U_k$ 是 $0$。对于上同调，设 $u + \partial u' \in E_k$ 是一个循环。则 $\partial u = 0$，因此 $A(u) = 0$ 且 $u = 0$。循环 $\partial u'$ 是 $E$ 中的一个边界。

由长正合序列$C \to C/E$诱导了同调的同构。临界胞腔是$C/E$的一个基。对于一个临界$\sigma$，令$l$为$\partial\sigma$在$L$中的部分。模去$E$后，$\partial\sigma$是$M$中$\partial\sigma - \partial P\sum_i N^i(l)$的部分。当我们写出这个表达式时，每一项属于一条路径，其系数是@eq:mrse-path-weight。
:::

临界胞的个数满足@thm:mrse-inequalities中的不等式，证明相同。对于正则CW复形，Forman进一步证明了：$K$同伦等价于一个CW复形，其中每个临界$k$-胞对应一个$k$-胞 [@forman1998]。我们不证明这一点。

## 从高度出发的离散梯度

设$K$是一个由正方形组成的闭合曲面。每个正方形的四个顶点各不相同，且任意两个顶点之间至多有一条边相连。设$h$是定义在顶点上的函数，其取值互不相同。每条边和每个正方形都属于其最高顶点。对于每个顶点$v$，我们考虑属于它的边和正方形。

::: algorithm alg:mrse-discrete-gradient (顶点处值的配对)
一个由正方形组成的表面$K$，其顶点上有不同的数字$h(v)$。对每个顶点$v$执行以下操作。

1. 如果没有任何一条边属于$v$，则$v$保持为关键。否则，将$v$与它最低邻边配对，并称这条边为*已完成*。
2. 有些正方形$v$没有配对，其恰好有一条边属于$v$且未完成：将其与这条边配对，并称这条边为已完成。
3. 如果$v$的一条边尚未完成，就选取另一端最低的那条边。它仍保持临界状态。把它标记为已完成，然后转到步骤 2。

输出：配对结果。没有配对的正方形是临界的。
:::

*为何不存在闭合路径。* 胞腔$\tau_{i+1}$位于$\sigma_i$中，而$\sigma_i$和$\tau_i$属于同一个顶点。因此，最高顶点不能沿路径向上延伸。在闭合路径中，所有胞腔都应属于同一个顶点$v$。路径不能使用$v$所在的那一对及其边，因为这条边的另一端更低。当属于$v$的正方形得到它的伙伴$\tau$时，它在$v$处的另一条边已经完成。因此，沿着路径，边是越来越早完成的，路径无法闭合。

在$v$处向下的边分成若干组：如果两条相邻边所在的正方形属于$v$，它们就属于同一组。如果$v$周围的所有边和正方形都属于$v$，就有一个临界正方形，这是极大值的离散形式。如果有$g \geq 1$个组，且并非所有正方形都属于$v$，就有$g - 1$条临界边。普通鞍点有$g = 2$个，猴鞍有$g = 3$个。临界胞的数量给出$\chi(K)$，就像莫尔斯函数的情形一样。

下一个函数在临界胞复形中计算$\partial\sigma$。它把@thm:mrse-discrete的证明写成了程序：只要出现较低的胞腔$\tau$，它就减去$\tau$的伙伴的边界的若干倍。

```go file=examples/G9/morse/discrete.go region=boundary
// Boundary returns the boundary of the critical cell s in the complex of the
// critical cells: the signed numbers of paths to each critical cell.
func (k *Complex) Boundary(pair []int, s int) map[int]int {
    chain := map[int]int{} // the coefficients that wait
    var queue []int
    push := func(cell, times int) {
        for _, f := range k.Bd[cell] {
            chain[f.Cell] += times * f.Sign
            queue = append(queue, f.Cell)
        }
    }
    push(s, 1)
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        c, up := chain[t], pair[t]
        if c == 0 || up < 0 {
            continue
        }
        if k.Dim[up] < k.Dim[t] {
            delete(chain, t) // t is the upper cell of a pair
            continue
        }
        for _, f := range k.Bd[up] {
            if f.Cell == t {
                push(up, -c*f.Sign) // now the coefficient of t is 0
                break
            }
        }
    }
    for t, c := range chain {
        if c == 0 {
            delete(chain, t)
        }
    }
    return chain
}
```

这些测试在由$20 \times 20$个正方形构成的环面、克莱因瓶和盒子表面上取随机高度。临界胞很多：在第一个例子中有$73$个顶点、$118$条边和$45$个正方形。由它们的复形得到的同调给出环面的贝蒂数$1, 2, 1$和盒子的贝蒂数$1, 0, 1$，这符合预期。对于克莱因瓶，贝蒂数在$\mathbb{Z}/2$上为$1, 2, 1$，在$\mathbb{Z}/3$上为$1, 1, 0$。对于稍作偏移的光滑高度$\cos x + 1.1\cos y$，在$40 \times 40$个正方形上只有四个临界胞。

::: check chk:mrse-computing
1. 在@alg:mrse-critical-points的第 2 步中，检验$s(m) > 6LR$可以换成$s(m) > 0$。会出什么问题？
2. 一个圆由$n$个顶点和$n$条边组成。构造一个离散梯度，使它有一个临界顶点和一条临界边。为什么不可能没有临界胞？
3. 网格上两个顶点的高度相同。怎样才能照样使用@alg:mrse-discrete-gradient？
:::
