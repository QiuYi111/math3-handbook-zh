---
title: 小样本空间
---

去除随机性的第二种方法是检查所有结果。均匀选取$n$个比特会产生$2^n$种结果，这太多了。但许多证明只用到部分独立性，保留这部分独立性的样本空间可以小得多。

## 有限独立性

::: definition def:drnd-k-wise (k 重独立性)
设$k \ge 1$是整数。若同一概率空间上的随机变量$X_1, \dots, X_n$的任何至多$k$个变量组成的子族都相互独立（如@def:independent-random-variables所述），则称它们**k 重独立**。
:::

::: lean def:drnd-k-wise
:::

当$k = 2$时，这叫两两独立；当$k \ge n$时，它等价于整个族相互独立。两两独立并不保证相互独立（@prop:pairwise-not-mutual）。

如果证明中用到的每个均值最多涉及$k$个变量，那么它只需要$k$重独立性。例如，各边的端点取值成对独立且均匀时，每条边被割断的概率仍是$1/2$，且@eq:drnd-cut-mean-zero成立。

**小样本空间**是点数很少（通常只是$n$的多项式）的样本空间，其中的随机变量具有所需的独立性。它把证明变成算法：列出所有点，保留最好的一个。并行计算机可以同时检查所有点。N. 阿隆、L. 巴巴伊和 A. 伊泰，以及 M. 卢比利用这一点求最大独立集，得到快速并行算法[@alonbabaiitai1986; @luby1986]。

## 两两独立的比特

设$B_1, \dots, B_b$为独立的均匀比特。对非空集合$S \subseteq [b]$令
$$ Y_S = \sum_{i \in S} B_i \bmod 2 , $$ {#eq:drnd-parity}
这是$S$中各位的奇偶性。@fig:drnd-pairwise列出了$b = 3$时的这些比特。

::: proposition prop:drnd-pairwise-bits (两两独立的比特) {lean="none: a finite but long computation of the joint laws"}
设$b \ge 1$。对每个非空集合$S \subseteq [b]$，定义$2^b - 1$个比特$Y_S$。这些比特两两独立，且每个都在$\{0, 1\}$上均匀取值。它们的样本空间有$2^b$个点。当$b \ge 2$时，它们不三重独立。
:::

::: proof
设$S \ne \emptyset$和$i \in S$。已知除$B_i$外的所有比特，$Y_S$等于$B_i$加上一个固定数模2，因此$Y_S$是均匀分布的。设$T \ne S$非空；由对称性，设$i \in S \setminus T$。已知除$B_i$外的所有比特，$Y_T$为固定值，$Y_S$是均匀分布的，因此对所有$u, v \in \{0, 1\}$，
$$ \mathbb{P}(Y_S = u, Y_T = v) = \frac12 \mathbb{P}(Y_T = v) = \frac14 = \mathbb{P}(Y_S = u) \, \mathbb{P}(Y_T = v) . $$
这个空间由$B_1, \dots, B_b$组成，共有$2^b$个点。对于$b \ge 2$，$Y_{\{1\}} = Y_{\{2\}} = 0$迫使$Y_{\{1, 2\}} = 0$成立，因此这三个比特以概率$1/4$全为0，而不是$1/8$。
:::

::: figure fig:drnd-pairwise {fig=d4-drnd-pairwise width=1}
@prop:drnd-pairwise-bits的样本空间为$b = 3$。8行是$(B_1, B_2, B_3)$的取值，7列是非空$S \subseteq \{1, 2, 3\}$的比特$Y_S$；深色格子表示为1。每列有四个1。任意两列在恰好2行中显示每一对00、01、10、11。$\{1, 2\}$列是$\{1\}$列与$\{2\}$列模2相加的结果。
:::

给顶点$v$赋以边$Y_S$，其中$S$是$v$以二进制表示时1位的位置集合。取满足$2^b > n$的最小整数$b$，则顶点$1, \dots, n$获得互不相同的非空集合，空间共有$2^b \le 2n$个点。函数`EnumerationCut`检验所有情况，并在时间$O(n(n \log n + m))$内找到至少$m/2$条边的割，因为集合$S$的奇偶性最多需要$\log_2 n + 1$步。该方法比@alg:drnd-max-cut慢，但测试彼此独立。图@ex:indep-max-cut展示了在彼得森图上的此类搜索过程。

## 域上的多项式

对于较大的 $k$，多项式构成一个样本空间。设 $p$ 为一个素数。模 $p$ 的余数构成一个域 $\mathbb{F}_p$（@def:field）。固定 $k$ 使得 $1 \le k \le p$ 成立。选取系数 $a_0, \dots, a_{k-1}$，它们在 $\mathbb{F}_p$ 中独立且均匀分布，并让
$$ f(x) = a_0 + a_1 x + \dots + a_{k-1} x^{k-1} , \qquad X_c = f(c) \quad \text{for } c \in \mathbb{F}_p . $$ {#eq:drnd-poly-space}
样本空间是$p^k$系数向量的集合，配备均匀分布。

::: theorem thm:drnd-polynomial-space (多项式样本空间) {lean="none: needs interpolation over `𝔽_p` turned into independence; the proof is long"}
设 $p$ 为质数，$1 \le k \le p$。由@eq:drnd-poly-space得到的$p$个随机变量$X_0, \dots, X_{p-1}$是$k$-wise 独立的，且每个变量在$\mathbb{F}_p$上均匀分布。它们的样本空间有$p^k$个点。
:::

::: proof
首先，$\mathbb{F}_p$上的非零多项式$g$次数为$d$，至多有$d$个根，这可以用对$d$的归纳法证明。若$c$是一个根，则作除法得$g(x) = (x - c) h(x)$，其中$h$的次数为$d - 1$。每个其他根都是$h$的根，因为域中没有零因子。

设$c_1, \dots, c_k$为$\mathbb{F}_p$中互不相同的元素，考虑将系数$(a_0, \dots, a_{k-1})$映射到值$(f(c_1), \dots, f(c_k))$的映射。若两个系数向量产生相同的值，则它们的差是一个次数小于$k$的多项式，有$k$个根$c_1, \dots, c_k$。因此该差为0，映射是单射。它将有$p^k$个元素的集合映射到有$p^k$个元素的集合，所以是双射。因此，每个值向量$(v_1, \dots, v_k)$都恰好来自一个系数向量，且
$$ \mathbb{P}(X_{c_1} = v_1, \dots, X_{c_k} = v_k) = p^{-k} . $$
现在设$I$是$l \le k$个$\mathbb{F}_p$的元素组成的集合。由于$k \le p$，我们可以向$I$中添加$k - l$个元素。对新增变量的取值求和，可知$I$中的变量以概率$p^{-l}$取每一个向量值。对于$l = 1$，每个$X_c$都是均匀分布的，因此联合概率是各个$l$概率的乘积$1/p$。
:::

::: algorithm alg:drnd-kwise-space (多项式样本空间)
1. 对每一行$r = 0, \dots, p^k - 1$，把$r$的$p$进制数字作为系数$a_0, \dots, a_{k-1}$
2. 用霍纳法则计算$f(c)$模$p$的值，针对$c = 0, \dots, p - 1$。
3. 将$p$的值保存为第$r$行
:::

函数`PolySpace`构建了该空间；其主要步骤为：

```go file=examples/D4/derandom/derandom.go region=kwise-space
space := make([][]int, rows)
for r := range space {
    coef := make([]int, k)
    for j, q := 0, r; j < k; j++ {
        coef[j] = q % p
        q /= p
    }
    space[r] = make([]int, p)
    for x := 0; x < p; x++ {
        value := 0
        for j := k - 1; j >= 0; j-- {
            value = (value*x + coef[j]) % p
        }
        space[r][x] = value
    }
}
```

该测试验证：对于$p = 7$和$k = 3$，每个变量三元组都以恰好一种取值组合出现在一行中。对于$n$个变量，取一个素数$p \ge n$，并使用$X_0, \dots, X_{n-1}$。A. Joffe 在1974年给出了这一构造[@joffe1974]。图@fig:drnd-polynomials展示了$p = 5$和$k = 2$时的空间。

::: figure fig:drnd-polynomials {fig=d4-drnd-polynomials width=1}
@thm:drnd-polynomial-space的空间，对应$p = 5$和$k = 2$：在$\mathbb{F}_5$上的25条直线$f(x) = a_0 + a_1 x$。(a) 满足$f(1) = 2$的5条直线，用它们在$x = 0, \dots, 4$处的取值表示；在其他每个点上，每种取值恰好出现一次。(b) 对每个$u, v \in \mathbb{F}_5$，满足$(f(1), f(3)) = (u, v)$的直线数量：25个格子每个都填1。
:::

## 两两独立的搜索

第二章证明：平均度为$d \ge 1$（@thm:altr-independent）的图中有至少$n/(2d)$个顶点的独立集。证明中随机选取一个顶点集，并删去其中每条边的一个端点。这里只涉及顶点对，所以两两独立就够了。

::: proposition prop:drnd-independent-set (借助两两独立性找独立集) {lean="none: rests on thm:drnd-polynomial-space and a search algorithm"}
设$G$是有$n \ge 1$个顶点、$m$条边、平均度为$d = 2m/n \ge 1$的图。设$p \ge n$为素数。在$p^2$个点上搜索，能在时间$O(p^2 (n + m))$内找到$G$中顶点数超过$n/(2d) - 1/8$的独立集。
:::

::: proof
命名顶点 $0, \dots, n-1$；它们是 $\mathbb{F}_p$ 中互异的元素。选择 $a, b$ 在 $\mathbb{F}_p$ 中保持一致，并令 $X_v = a + b v \bmod p$。由 @thm:drnd-polynomial-space 与 $k = 2$ 可知，$X_v$ 两两独立且均匀分布。令 $r$ 为最接近于 $p/d$ 的整数，因此 $0 \le r \le p$，并令 $S = \{ v \colon X_v < r \}$。每个顶点以概率 $q = r/p$ 出现在 $S$ 中，每两个顶点同时出现在 $S$ 中的概率为 $q^2$。令 $e(S)$ 为两端均在 $S$ 中的边的数量。则
$$ \mathbb{E}\big[ \lvert S \rvert - e(S) \big] = nq - mq^2 = \frac{n}{2d} - \frac{nd}{2} \left( q - \frac1d \right)^2 . $$
这里$\lvert q - 1/d \rvert = \lvert r - p/d \rvert / p \le 1/(2p)$，且$nd = 2m \le n(n-1) < p^2$。所以平均值大于$n/(2d) - 1/8$，存在某个点$(a, b)$使$\lvert S \rvert - e(S) > n/(2d) - 1/8$。在$S$中，每条边的两端删去一端。剩下的是一个至少有$\lvert S \rvert - e(S)$个顶点的独立集。搜索检查$p^2$个点，每个点用时$O(n + m)$。
:::

根据伯特兰公设，存在一个素数$p$满足$n \le p \le 2n$，因此时间是$O(n^2 (n + m))$。

::: check chk:drnd-kwise
1. 写出$b = 2$的@prop:drnd-pairwise-bits的样本空间的4行。
2. 对于$p = 3$和$k = 2$，@thm:drnd-polynomial-space的空间中有多少个点？其中有多少个点同时具有$X_0 = 1$和$X_2 = 0$？
3. 为什么@thm:drnd-polynomial-space的证明需要$k \le p$？
:::
