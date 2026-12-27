---
title: 机器计算类群
---

七种计算有一个规律：列出素数，寻找关系，简化群。简化是关于$\mathbb{Z}$的线性代数，程序可以完成这一过程。本节的问题是，这样的程序能证明什么。

## 关系矩阵

设$\mathfrak{p}_1, \dots, \mathfrak{p}_k$是类能生成$\operatorname{Cl}(K)$的素理想，例如范数不超过$M_K$的素数。映射
$$ \mathbb{Z}^k \to \operatorname{Cl}(K), \qquad (e_1, \dots, e_k) \mapsto [\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}] $$
是满射同态。设$\Lambda$为它的核。$\Lambda$中的元素是@prop:fcls-generators的关系，并且$\mathbb{Z}^k/\Lambda \cong \operatorname{Cl}(K)$。

::: definition def:fcls-relation-matrix (关系矩阵)
**类群的关系矩阵**$\operatorname{Cl}(K)$是一个有$k$列的整数矩阵，它的行生成所有关系构成的群$\Lambda$，这些关系是生成元$[\mathfrak{p}_1], \dots, [\mathfrak{p}_k]$之间的关系。
:::

::: lean def:fcls-relation-matrix
:::

A3 部分计算$\mathbb{Z}^k$对矩阵的行生成的子群的商。如果该矩阵的 Smith 标准形的对角元为$d_1 \mid d_2 \mid \dots \mid d_k$，记作$D$，则商为$\mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_k$（@thm:fab-smith，@alg:fab-structure）。对于$\mathbb{Q}(\sqrt{-30})$，其中素理想$\mathfrak{p}_2$、$\mathfrak{p}_3$、$\mathfrak{p}_5$，由@ex:fcls-minus-30的关系可得
$$ A = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \\ 1 & 1 & 1 \end{pmatrix}, \qquad D = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{pmatrix}, $$
该群是$\mathbb{Z}/2 \times \mathbb{Z}/2$，如@fig:fcls-relations所示。

::: figure fig:fcls-relations {fig=t2-fcls-relations width=0.9}
从元素得到$\mathbb{Q}(\sqrt{-30})$的群。左边每个元素对应一行$\mathfrak{p}_2$、$\mathfrak{p}_3$、$\mathfrak{p}_5$的指数。矩阵的史密斯标准形对角线为$1, 2, 2$，元素$1$给出一个平凡因子。
:::

## 一次搜索所证明的

程序以我们的方式寻找关系。它遍历坐标较小的元素 $\alpha$，并保留那些满足 $(\alpha)$ 是 $\mathfrak{p}_i$ 乘积的元素。但通过这种方式找到的关系生成了 $\Lambda$ 的一个子群 $\Lambda'$，而搜索过程本身并不能告诉我们 $\Lambda' = \Lambda$。

::: proposition prop:fcls-search (搜索得到的关系) {lean="none: the proposition works with the lattice of relations of the class group, which Mathlib does not have"}
设$\Lambda' \subseteq \Lambda$是由我们已知的关系生成的子群，设$G = \mathbb{Z}^k/\Lambda'$。

1. 群 $\operatorname{Cl}(K)$是群 $G$的一个商群。若 $G$是有限的，则 $h_K$整除 $\lvert G \rvert$。
2. 设$G$为有限的。则$G \cong \operatorname{Cl}(K)$通过上述映射成立当且仅当对于$G$中每一个阶为素数的元素，由$e \in \mathbb{Z}^k$给出，理想$\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}$不是主理想的。
:::

::: proof
映射$G \to \operatorname{Cl}(K)$是良定义的，因为$\Lambda' \subseteq \Lambda$，且它是满射。这是第一部分。对于第二部分，设$N$是这个映射的核。如果$N$非平凡，则它是一个有限群，包含一个素数阶元素（@thm:act-cauchy），该元素对应一个主理想。如果$N$是平凡的，则除了$0$之外，$G$中的任何元素都不对应主理想。
:::

搜索给出了上半部分的工作，第二部分则告诉我们下半部分还剩下什么。对于$\mathbb{Q}(\sqrt{-14})$，已知关系给出一个阶为$4$的循环群，其唯一的素数阶元素是$2c$（加法记法）。这就是为什么在@ex:fcls-minus-14中检验一个理想就足够了。对于$\mathbb{Z}/2 \times \mathbb{Z}/2$，有三个阶为$2$的元素，我们检验了三个理想。

::: algorithm alg:fcls-class-group (满射到类群的群) {lean="none: the algorithm rests on the generators and the lattice of relations of the class group, which Mathlib does not have"}
输入：环$\mathcal{O}_K$，以$\mathbb{Z}[x]/(F)$给出；一个界，使范数不超过该界的素数生成$\operatorname{Cl}(K)$；以及搜索大小$s$。输出：这些素数、坐标在$\{-s, \dots, s\}$中的元素所给的关系，以及商群$G$的秩和不变因子。

```go file=examples/T2/classgroup/classgroup.go region=group
// Group returns the primes of norm at most bound, the relations that the
// elements with coordinates at most size give, and the invariant factors
// d_1 | d_2 | ... of Z^k modulo the relations. free is the rank of the free
// part, and it is 0 when enough relations were found. The class group is a
// quotient of this group, so the product of the factors is an upper bound
// for the class number.
func Group(r ideals.Ring, bound float64, size int64) (ps []ideals.Ideal, rel [][]int64, free int, factors []int64) {
    ps = Primes(r, bound)
    if len(ps) == 0 {
        return ps, nil, 0, nil // no generators: the group is trivial
    }
    elements(r.N(), size, func(x ideals.Elem) {
        if e, ok := Factor(r, r.New(x), ps); ok && !slices.ContainsFunc(rel, func(f []int64) bool { return slices.Equal(e, f) }) {
            rel = append(rel, e)
        }
    })
    if len(rel) == 0 {
        return ps, rel, len(ps), nil
    }
    free, big := smith.Structure(smith.FromInts(rel))
    for _, d := range big {
        factors = append(factors, d.Int64())
    }
    return ps, rel, free, factors
}
```
:::

函数`Primes`和`Factor`在范数较小的理想中找出素理想，并用第3章的理想运算把它们约去。对于域$\mathbb{Q}(\sqrt[3]{7})$和坐标上限$2$，程序在$5$个素数之间找到了$29$个关系，得到群$\mathbb{Z}/3$。我们用$3$个元素得到了同一个群。

@alg:fcls-class-group的结果是一个上界：若秩为$0$，则$h_K$整除诸因子的乘积。若上界为$M_K$，秩为$0$，乘积为$1$，则$h_K = 1$得证。其余情形都要用@prop:fcls-search的第二部分，因此我们需要检验主理想的方法。

## 这个理想是主理想吗？

证明范数为$n$的理想$\mathfrak{a}$不是主理想，有两种方法。第一种是用同余排除范数$\pm n$，如$\mathbb{Q}(\sqrt{10})$和$\mathbb{Q}(\sqrt[3]{7})$的情形。这种方法简短，但未必有这样的同余。第二种是检验所有大小有界的元素，这种方法总是有效。在虚二次域中，范数是一个正定二次型，所以范数为$n$的元素只有有限多个。实二次域中有大于$1$的单位，因为佩尔方程有解（@thm:pell-existence），这样的单位能帮上忙。

::: lemma lem:fcls-real-generator (大小有界的生成元) {lean="none: Mathlib has no bound for a generator of a principal ideal in a real quadratic field through the fundamental unit"}
设$K \subset \mathbb{R}$为实二次域，$\varepsilon > 1$是$\mathcal{O}_K$中的单位，$\mathfrak{a}$是范数为$n$的主理想。则$\mathfrak{a}$有生成元$\gamma$，满足$\lvert \gamma \rvert < \sqrt{n\varepsilon}$和$\lvert \gamma' \rvert \leq \sqrt{n\varepsilon}$，其中$\gamma'$是共轭。特别地，$\lvert \gamma - \gamma' \rvert < 2\sqrt{n\varepsilon}$。
:::

::: proof
设$\gamma_0$是一个生成元。对任意$j \in \mathbb{Z}$，数$\varepsilon^j\gamma_0$也是生成元。区间$[\varepsilon^j\sqrt{n/\varepsilon}, \varepsilon^{j+1}\sqrt{n/\varepsilon})$覆盖所有正数，所以存在$\gamma = \varepsilon^j\gamma_0$使$\sqrt{n/\varepsilon} \leq \lvert \gamma \rvert < \sqrt{n\varepsilon}$成立。由$\lvert \gamma\gamma' \rvert = n$得$\lvert \gamma' \rvert = n/\lvert \gamma \rvert \leq \sqrt{n\varepsilon}$。最后一条是三角不等式。
:::

对$\gamma = x + y\sqrt d$这给出$\lvert y \rvert\sqrt d < \sqrt{n\varepsilon}$，所以只剩下有限多个$y$，而对其中每一个，$x^2 = dy^2 \pm n$至多有四个解。在$\mathbb{Q}(\sqrt{82})$中，任何同余都不能证明我们想要的结论，@exr:fcls-sqrt-82用的是引理。这个引理需要任意一个大于$1$的单位，而T1用$\sqrt d$的连分数找到这样一个单位。对更高次的域，第7章的单位定理起着$\varepsilon$的作用。

所以对二次域，程序能判断两个理想是否同类：$[\mathfrak{a}] = [\mathfrak{b}]$当且仅当$\mathfrak{a}\mathfrak{b}'$是主理想，其中$\mathfrak{b}'$是共轭理想，因为$\mathfrak{b}\mathfrak{b}' = (\operatorname{N}\mathfrak{b})$（@lem:idfn-conjugate）。我们软件包中的函数`Classes`遍历所有范数不超过$M_K$的理想，每类保留一个。由@thm:fcls-finite，没有遗漏任何类，所以这个列表的长度是$h_K$。若@alg:fcls-class-group的群$G$具有这个阶，则由@prop:fcls-search得$G \cong \operatorname{Cl}(K)$。这就证明了答案。若$G$是无限的或更大，说明搜索范围太小，我们把它加倍。这个过程终会停止。群$\Lambda$是有限生成的，每个关系都是来自$\mathcal{O}_K$的两个元素的关系之差，因为$\alpha = (\alpha\beta)/\beta$中有合适的$\beta$，其生成的理想是我们这些素数的乘积。

在$243$个满足$\lvert d \rvert \leq 200$的二次域中，有$40$个用大小$2$就够了，$110$个用大小$4$，$202$个用大小$8$，$242$个用大小$16$。最后一个域需要大小$32$。第8章的约化形式算出的类数与此相同，而约化形式并不涉及理想。

## 更大的判别式

@fig:fcls-growth给出了满足$-1000 < d_K < 0$的$305$个虚二次域的类数。最大值是$h_K = 36$，出现在$d_K = -959$。接下来是$-839$处的$33$，$-791$处的$32$，以及$-719$和$-911$处的$31$。但$d_K = -163$的类数为$h_K = 1$。第8章再次画出这些域，用二次型数它们的类。这里我们标出类数能被$3$整除的域，下一节的@thm:fcls-cubes对这些域没有说明。

::: figure fig:fcls-growth {fig=t2-fcls-growth width=0.9}
横轴为$-1000 < d_K < 0$、纵轴为$\sqrt{\lvert d_K \rvert}$的虚二次域类数。深色点是满足$3 \mid h_K$的$84$个域。曲线为$h = \sqrt{\lvert d_K\rvert}$。高度为$1$的最后一个点是$d_K = -163$。
:::

判别式很大时，我们的方法很慢，因为小于$M_K$的素数个数按$\sqrt{\lvert d_K\rvert}$的规模增长，最多差一个对数因子。若广义黎曼假设成立，则范数不超过$12(\log\lvert d_K\rvert)^2$的素数生成$\operatorname{Cl}(K)$[@bach1990]。处理大域的程序用这样更小的界和随机关系，并同时计算单位[@cohen1993，第6.5节]。在单独检验消除这一假设之前，它们的答案都依赖这个假设。

::: check chk:fcls-machine
1. 设两个生成元满足关系 $(2, 1)$ 和 $(0, 3)$，且无其他已知关系。计算 $G$。为证明 $G \cong \operatorname{Cl}(K)$，必须检验哪些理想？
2. 搜索得到因子$2, 6$。哪些类数是可能的？
3. 为什么当搜索表明$G$是平凡群时，就不需要后半部分？
:::
