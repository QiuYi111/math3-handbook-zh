---
title: 硬度与全局方法
---

到目前为止的保证都是局部的。本节将说明为何更强的保证并不便宜，然后介绍两种能够找到全局最小值的方法，但需要付出代价。

## 局部极小性很难判断

对称矩阵$D$若对每一个$x \ge 0$都满足$x^{\mathsf T} D x \ge 0$，则称为共正矩阵。每个半正定矩阵都是共正的，每个元素非负的矩阵也是共正的。

::: theorem thm:ncvx-local-min-hard (穆尔蒂和卡巴迪) {lean="none: Mathlib has no theory of NP hardness"}
设$D$为一个对称$n \times n$矩阵，其元素均为整数。下列问题都是NP难的：

1. 判断$0$是否为$x^{\mathsf T} D x$在$x \ge 0$约束下的局部极小值点；
2. 判断$0$是否为四次多项式$p(y) = \sum_{i, j} d_{ij} y_i^2 y_j^2$在$\mathbb{R}^n$上的局部极小值点。
:::

K. G. Murty 和 S. N. Kabadi 在1987年证明了这一点 [@murty1987]。这两个问题都问的是：$D$是否为共正矩阵。函数$q(x) = x^{\mathsf T} D x$对$s > 0$满足$q(sx) = s^2 q(x)$。因此，在集合$x \ge 0$上，$q \ge 0$在$0$附近成立当且仅当$q \ge 0$在整个集合上成立；且$0$是局部极小值点当且仅当$D$是共正的。对于第二个问题，令$x_i = y_i^2$：每个$x \ge 0$都可由这种方式得到，$p(y) = q(x)$，且$p$是四次齐次函数。难点在于归约。从一个子集和问题的实例出发，Murty 和 Kabadi 构造出一个多项式规模的矩阵$D$，使得$D$恰在该实例有解时不是共正的。

共正性不是用特征值来检验的。以$(0, 1)$和$(1, 0)$为行的矩阵是共正的，因为对$x \ge 0$有$x^{\mathsf T} D x = 2 x_1 x_2 \ge 0$，但它的特征值是$\pm 1$。

在$y = 0$处，多项式$p$的梯度和海森矩阵都为零，所以$0$是二阶平稳点。因此，除非 P = NP，否则没有任何一种运行时间为数据规模的多项式时间的方法，能判断多项式的各个二阶平稳点中哪些是局部极小点。

## 单变量情形下的全局方法

为了证明一个全局最小值，方法需要知道$f$最多能变化多快。设$f \colon [a, b] \to \mathbb{R}$满足利普希茨条件$\lvert f(x) - f(y) \rvert \le L \lvert x - y \rvert$。于是每个值$f(x_i)$都给出下界$f(x) \ge f(x_i) - L \lvert x - x_i \rvert$，它是以$(x_i, f(x_i))$为顶点的锥。

::: definition def:ncvx-piyavskii (Piyavskii算法)
设$f$在$[a, b]$上为L-利普希茨连续，且$x_1, \dots, x_k$是$[a, b]$上的点。这些点的锯齿形为
$$ \ell_k(x) = \max_{1 \le i \le k} \big( f(x_i) - L \lvert x - x_i \rvert \big) \le f(x) . $$ {#eq:ncvx-sawtooth}
**Piyavskii算法**在$a$和$b$处计算$f$，然后在当前锯齿的最小值点处计算。当已找到的最好值与锯齿的最小值之差不超过$\varepsilon$时，算法停止。
:::

::: lean def:ncvx-piyavskii
:::

$\ell_k$的最小值是$\min f$的下界，所以停止时，已找到的最好值与$\min f$之差不超过$\varepsilon$。这是局部方法无法给出的保证。

最小值点很容易找到。把各点排序，设$x_i < x_{i+1}$是相邻的两点，其函数值为$f_i$和$f_{i+1}$。在$[x_i, x_{i+1}]$上，这两个邻点的锥高于其他点的锥。对于$j < i$，由利普希茨条件得$f_j - L(x - x_j) = f_j - L(x_i - x_j) - L(x - x_i) \le f_i - L(x - x_i)$，右侧的点同理。两个锥相交于该间隔的最小值点：
$$ x = \frac{x_i + x_{i+1}}{2} + \frac{f_i - f_{i+1}}{2L} , \qquad \ell_k(x) = \frac{f_i + f_{i+1}}{2} - \frac{L (x_{i+1} - x_i)}{2} . $$ {#eq:ncvx-sawtooth-min}
该方法用第二个公式比较各间隔，并分割取值最小的间隔。

::: algorithm alg:ncvx-piyavskii (Piyavskii算法) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：$[a, b]$上的函数$f$，利普希茨常数$L$和容差$\varepsilon > 0$。
1. 将$f$代入$a$和$b$进行求值。
2. 重复：
3. | 设$f_{\mathrm{best}}$为已找到的最小值，在点$x_{\mathrm{best}}$处取得
4. | 在排序后的点中，求使@eq:ncvx-sawtooth-min取最小值$\ell$的间隔$[x_i, x_{i+1}]$
5. | 若 $f_{\mathrm{best}} - \ell \le \varepsilon$，返回 $x_{\mathrm{best}}$ 和 $f_{\mathrm{best}}$
6. | 用@eq:ncvx-sawtooth-min求该间隔的最小值点$x$，并在此点计算$f$
:::

函数`Piyavskii`把各点连同其函数值一起保持有序：

```go file=examples/C4/nonconvex/nonconvex.go region=piyavskii
xbest, fbest = nodes[0].x, nodes[0].y
for _, q := range nodes {
    if q.y < fbest {
        xbest, fbest = q.x, q.y
    }
}
lower, s := math.Inf(1), 0
for i := 0; i+1 < len(nodes); i++ {
    l := (nodes[i].y+nodes[i+1].y)/2 - L*(nodes[i+1].x-nodes[i].x)/2
    if l < lower {
        lower, s = l, i
    }
}
if fbest-lower <= eps {
    return xbest, fbest, lower, pts
}
x := (nodes[s].x+nodes[s+1].x)/2 + (nodes[s].y-nodes[s+1].y)/(2*L)
nodes = append(nodes, node{x, f(x)})
sort.Slice(nodes, func(i, j int) bool { return nodes[i].x < nodes[j].x })
pts = append(pts, x)
```

@fig:ncvx-piyavskii展示了一个有三个局部极小值的函数的锯齿形。

::: figure fig:ncvx-piyavskii {fig=c4-ncvx-piyavskii width=1}
Piyavskii算法用于$[2.7, 7.5]$上的函数$f(x) = \sin x + \sin(10x/3)$，取$L = \frac{13}{3}$，分别在$3$、$6$和$12$次求值之后。该函数有三个局部极小值，全局最小值$-1.8996$位于$x = 5.1457$处。每个子图显示$f$、其下方的锯齿$\ell_k$以及已求值的点。新点总在最低的齿上。经过$12$次求值后，有一个点与极小值点的距离不超过$0.03$。
:::

::: proposition prop:ncvx-piyavskii-count (Piyavskii算法的求值次数) {lean="none: the count of evaluations and the matching lower bound need a long argument on the runs of the method"}
设$f$在$[a, b]$上是 L-利普希茨连续的，且$0 < \varepsilon < L(b - a)$。

1. Piyavskii算法在少于$L(b - a)/\varepsilon + 1$次求值后停止，得到的值与$\min f$相差不超过$\varepsilon$。
2. 设一种方法根据此前得到的值来选择每个求值点，并返回所找到的最小值。若它对每个 L-利普希茨的$f$都返回与$\min f$相差不超过$\varepsilon$的值，则它在$f = 0$上至少需要$L(b - a)/(2\varepsilon)$次求值。
:::

以下是证明的思路，具体细节见@exr:ncvx-piyavskii-count-proof。

1. 设新点$x$在水平线$\ell$处分割间隔$[x_i, x_{i+1}]$。该方法没有停止，所以$\ell < f_{\mathrm{best}} - \varepsilon \le f_i - \varepsilon$。由@eq:ncvx-sawtooth-min得$L(x - x_i) = f_i - \ell > \varepsilon$，同理得$L(x_{i+1} - x) > \varepsilon$。所以加入第三个点后，相邻点之间的距离都大于$\varepsilon/L$，点的总数少于$L(b - a)/\varepsilon + 1$。只有两个点时，该界也成立，因为$\varepsilon < L(b - a)$。
2. 在$f = 0$上，设该方法计算$m$个点。如果两个相邻点的距离大于$2\varepsilon/L$，就在它们之间放一个深度大于$\varepsilon$的锥，其余位置取零。这个函数是 L-利普希茨的，并且在方法用到的每个点上都为零。因此方法在这个函数上用相同的点，并返回$0$，比它的最小值大超过$\varepsilon$。对长度大于$\varepsilon/L$的端点间隔也同样成立。所以$b - a \le 2m \varepsilon/L$。

所以，在最坏情况下，Piyavskii算法除因子$2$外是最优的。在$f = 0$上取$L = 1$和$\varepsilon = 10^{-3}$，它把每个间隔都二分，在$513$次求值后停止，介于界限$500$和$1001$之间（`TestPiyavskiiConstant`）。大多数函数更容易。对于$[0, 1]$上的$f(x) = \cos(20\pi x) + (x - 0.62)^2$，它有十个局部极小值，取$L = 65$，则分别需要$139$、$251$和$483$次求值，对应$\varepsilon = 10^{-2}$、$10^{-3}$和$10^{-4}$（`TestPiyavskiiTen`）。最坏情况下的界限$L/(2\varepsilon)$为$3250$、$32500$和$325000$，因为该方法只在较低的极小值附近细分。

## 维数灾难

在$n$个变量的情形下，同样的论证需要$n$次方的代价。

::: proposition prop:ncvx-lower-bound-dimension (全局最小化需要指数多的求值次数) {lean="none: the adversary argument over all methods needs a long construction that Mathlib does not have"}
设$L > 0$和$\varepsilon > 0$，且$M$是满足$M < L/(2\varepsilon)$的正整数。设一种方法在立方体$[0, 1]^n$中小于$M^n$个点上计算$f$，并返回找到的最好值。那么立方体上存在 L-利普希茨函数$f$，使得返回值比$\min f$大超过$\varepsilon$。
:::

::: proof
在$f = 0$上运行该方法。把立方体切成$M^n$个小立方体，边长为$1/M$。所用的点少于$M^n$个，所以某个小立方体的内部不含这些点。设$c$为该小立方体的中心，令$f(x) = \min \big( 0, L \lVert x - c \rVert - L/(2M) \big)$。这个函数是 L-利普希茨的，在以$c$为中心、半径为$1/(2M)$的开球外为零，而这个开球在小立方体内部。所以$f$在$f = 0$上方法用到的每个点处都为零。一种根据此前得到的值选择每个点的方法，在$f$上用相同的点，并返回$0$。但$\min f = -L/(2M) < -\varepsilon$。
:::

取$L = 1$、$\varepsilon = 10^{-2}$和$n = 10$，则$M = 49$：没有这样的方法能以少于$49^{10} \approx 8.0 \times 10^{16}$次求值保证最小值在$10^{-2}$以内。同样的鼓包也难倒多起点法，即从许多随机起点运行局部方法：一个起点落在给定小立方体中的概率为$M^{-n}$。

## 分支定界法

有些问题具有全局方法可以利用的结构：定义域的每一部分都有一个容易计算的下界。**分支定界法**把定义域分成若干部分（分支），并丢弃那些下界不优于目前找到的最好点的部分。Piyavskii的锯齿就是一种下界，在多变量情形下常用凸松弛作为下界。A. H. Land 和 A. G. Doig 于1960年为整数规划提出了这种方法，以线性规划作为松弛[@land1960]。

考虑整数规划
$$ \text{maximize} \quad 5x_1 + 4x_2 \quad \text{subject to} \quad x_1 + x_2 \le 5 , \quad 10x_1 + 6x_2 \le 45 , \quad x_1, x_2 \ge 0 \text{ integers} . $$ {#eq:ncvx-integer-program}
它的可行集是有限个点组成的集合，不是凸的。去掉$x$为整数的条件，就得到线性规划（@def:lpsx-linear-program），即松弛问题。它的可行集包含所有整数点，所以对于最大化问题，它的最优值是一个上界。

::: algorithm alg:ncvx-branch-bound (整数规划的分支定界法) {lean="none: the routine solves relaxations in floating point, and Mathlib has no specification for its output"}
一个整数规划问题，用于最大化，其变量具有$\mathrm{lo} \le x \le \mathrm{hi}$的取值范围。
1. 设最好值$v^* = -\infty$，并把没有额外界限的根节点放入栈
2. 当栈非空时：
3. | 从栈中取出一个节点，求解它的松弛问题，得到值$v$和解$x$
4. | 若松弛问题无可行解，或 $v \le v^*$，则舍去该节点
5. | 否则，如果$x$是整数，就设$v^* = v$并保留$x$
6. | 否则，选一个$x_j$不为整数的$j$，把两个子节点$x_j \ge \lceil x_j \rceil$和$x_j \le \lfloor x_j \rfloor$入栈
7. 返回保留的 $x$ 和 $v^*$
:::

函数`BranchBound`用第五章的两阶段单纯形法（@alg:lpsx-two-phase）在有理数上精确求解每个松弛问题：

```go file=examples/C4/nonconvex/nonconvex.go region=branch-bound
it := stack[len(stack)-1]
stack = stack[:len(stack)-1]
x, v, ok := relax(A, b, c, it.lo, it.hi)
nd := Node{Parent: it.parent, Lo: it.lo, Hi: it.hi, Feas: ok, X: x, Value: v}
id := len(tree)
j := -1
switch {
case !ok:
    nd.Fate = "infeasible"
case value != nil && v.Cmp(value) <= 0:
    nd.Fate = "bound"
default:
    for k := 0; k < n && j < 0; k++ {
        if !x[k].IsInt() {
            j = k
        }
    }
    if j < 0 {
        nd.Fate = "integer"
        best, value = x, v
    } else {
        nd.Fate = "branch"
    }
}
tree = append(tree, nd)
if j >= 0 {
    fl := new(big.Int).Quo(x[j].Num(), x[j].Denom()).Int64() // ⌊x_j⌋, as x_j > 0
    down, up := append([]int64(nil), it.hi...), append([]int64(nil), it.lo...)
    down[j], up[j] = fl, fl+1
    stack = append(stack, item{id, up, it.hi}, item{id, it.lo, down}) // x_j ≤ ⌊v⌋ is popped first
}
```

在@eq:ncvx-integer-program上，这棵树有五个节点，@fig:ncvx-branch-bound画出的是（`TestBranchBound`）。根松弛的解为$(\frac{15}{4}, \frac54)$，值为$\frac{95}{4}$，所以在$x_1$处分支。子节点$x_1 \le 3$给出整数点$(3, 2)$，值为$23$。子节点$x_1 \ge 4$给出$(4, \frac56)$，值为$\frac{70}{3} > 23$，所以在$x_2$处分支。它的子节点$x_2 \le 0$给出$(\frac92, 0)$，值为$\frac{45}{2} \le 23$，被界舍去；它的子节点$x_2 \ge 1$不可行。最优解为$(3, 2)$，值为$23$。把根的解取整得到$(4, 1)$，不可行；其下方最近的可行整数点$(3, 1)$的值为$19$。

::: figure fig:ncvx-branch-bound {fig=c4-ncvx-branch-bound width=1}
分支定界法用于@eq:ncvx-integer-program。(a) 松弛问题的多边形、它的整数点、松弛问题的最优解$(\frac{15}{4}, \frac54)$，以及第一次分支的两个部分$x_1 \le 3$和$x_1 \ge 4$。(b) 按深度优先搜索的树，先访问子节点$x_j \le \lfloor x_j \rfloor$。每个节点显示其松弛问题的值和结局：分支、整数、被界$23$排除，或不可行。
:::

好的界和好的节点顺序决定树的大小。最坏情况下，树是指数级的。

::: check chk:ncvx-hard
行$(1, -1)$和$(-1, 1)$组成的矩阵是共正的吗？行$(1, -3)$和$(-3, 1)$组成的矩阵呢？用$L = 2$在$[0, 1]$上对$f(x) = \lvert x - 0.5 \rvert$运行皮亚夫斯基算法：找出前两次计算后的锯齿，以及第三个点。
:::
