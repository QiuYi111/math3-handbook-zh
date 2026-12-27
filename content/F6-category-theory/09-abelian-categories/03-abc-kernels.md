---
title: 核与余核
---

本节通过泛性质定义具有零对象的范畴中态射的核与余核。核是与零态射相等的等化子，且为单态射。在预加法范畴中，一个态射是单态射当且仅当它的核为零。对于整数矩阵，Smith标准形可计算其核与余核。

## 定义

阿贝尔群同态$f \colon A \to B$的核是子群$K$，带有包含映射$k \colon K \to A$，且$f \circ k = 0$。每个满足$f \circ g = 0$的同态$g \colon W \to A$的值都在$K$中，所以对唯一的一个$u \colon W \to K$有$g = k \circ u$。这个性质不用元素就刻画了$k$到同构为止。

::: definition def:abc-kernel (核与余核)
设$\mathcal{C}$是一个有零对象的范畴，$f \colon X \to Y$是一个态射。态射$f$的**核**是一个态射$k \colon K \to X$，满足$f k = 0$，并且对每个满足$f g = 0$的态射$g \colon W \to X$，恰有一个$u \colon W \to K$满足$g = k u$。$f$的**余核**是一个态射$c \colon Y \to C$，满足$c f = 0$，并且对每个满足$h f = 0$的态射$h \colon Y \to V$，恰有一个$v \colon C \to V$满足$h = v c$。
:::

::: lean def:abc-kernel
:::

我们用$\ker f \to X$表示核，用$Y \to \operatorname{coker} f$表示余核，也用$\ker f$和$\operatorname{coker} f$表示它们的对象。$f$的核是$f$和$0 \colon X \to Y$的等化子（@def:lim-equalizer），因为$f g = 0 g$说明$f g = 0$。在$\mathsf{Ab}$中这就是@prop:lim-kernel-equalizer。余核是$f$和$0$的余等化子。所以核在唯一同构意义下唯一，和每个极限一样。核是单态射：如果$k u = k u'$，那么$g = k u$满足$f g = 0$，而$u$的唯一性给出$u = u'$。对偶地，余核是满态射。下面给出四个例子。

1. *模。* 在$\mathsf{Ab}$和$\mathsf{Mod}_R$中，$f$的核是子模$\{x : f(x) = 0\}$的包含映射，余核是商映射$B \to B / \operatorname{im} f$（@def:modh-quotient）。满足$h f = 0$的同态$h \colon B \to V$在$\operatorname{im} f$上为零，所以它恰好以一种方式通过商映射分解。
2. *群。* 在$\mathsf{Grp}$中，$f \colon G \to H$的核是通常核的包含映射。余核是商群$H \to H / N$，其中$N$是$f(G)$的正规闭包。使$f(G)$为零的同态也使$N$为零。像$f(G)$是子群，但不一定是正规子群，所以$H/N$可能比预期的要小。
3. *点集。* 在$\mathsf{Set}_\ast$中，$f \colon (X, x_0) \to (Y, y_0)$的核是原像$f^{-1}(y_0)$的包含映射，其基点是$x_0$。余核是映射$Y \to Y / f(X)$，它把$f(X)$压到基点上，并保持其他点不变。
4. *矩阵。* 在$\mathrm{Mat}_K$中，设$A \colon m \to n$是一个秩为$r$的$n \times m$阶矩阵。核是一个$m \times (m - r)$阶矩阵，它的列是$A$的零空间的一个基。余核是一个$(n - r) \times n$阶矩阵，它的行是$A^{\mathsf{T}}$的零空间的一个基。

## 核与单态射

在$\mathsf{Ab}$中，同态是单射当且仅当它的核是$0$。证明靠相减：$f(x) = f(x')$给出$f(x - x') = 0$。范畴中没有元素可减，但预加法范畴中态射可以相减。

::: proposition prop:abc-mono-kernel (单态射与核)
设$\mathcal{C}$是带零对象的范畴，设$f \colon X \to Y$。

1. 如果$f$是单态射，那么$0 \to X$是$f$的核。
2. 如果$\mathcal{C}$是预加法的，则以下命题等价：$f$是单态射；每个满足$f g = 0$的$g$都是$0$；态射$0 \to X$是$f$的核。
:::

::: proof
对第一部分，设$g \colon W \to X$，且$f g = 0$。那么$f g = f 0$，所以$g = 0$，因为$f$是单态射。因此$g$通过$0 \to X$分解，并且分解$W \to 0$是唯一的。所以$0 \to X$是$f$的核。

对第二部分，第一个命题推出第二个命题，方法和第一部分一样。假设第二个命题成立，并设$f g = f g'$。那么由双线性性有$f (g - g') = f g - f g' = 0$，所以$g - g' = 0$且$g = g'$。因此$f$是单态射。第二个命题和第三个命题等价，因为态射$g \colon W \to X$通过$0 \to X$分解当且仅当$g = 0$。
:::

::: lean prop:abc-mono-kernel
:::

没有预加法结构时第二部分不成立。在$\mathsf{Set}_\ast$中，令$f \colon \{\ast, a, b\} \to \{\ast, c\}$把$\ast$映到$\ast$，把$a$和$b$都映到$c$。基点的原像是$\{\ast\}$，所以$f$的核是$0$。但$f$不是单射，所以不是单态射。@prop:abc-mono-kernel的对偶命题说，在预加法范畴中，$f$是满态射当且仅当$Y \to 0$是$f$的余核。在$\mathsf{Ab}$中，这表示满态射就是满射，因为$B / \operatorname{im} f = 0$。

## 计算整数矩阵的核

一个 $n \times k$ 整数矩阵 $A$ 是一个同态 $\mathbb{Z}^k \to \mathbb{Z}^n$。它在 $\mathsf{Ab}$ 中的核是 $\mathbb{Z}^k$ 的子群，这个子群是自由的（@thm:snf-submodule-free）。它的余核是群 $\mathbb{Z}^n / A \mathbb{Z}^k$。由 Smith 标准形 $P A Q = D$（@thm:snf-smith）可以同时求出这两者。这里 $P$ 和 $Q$ 是可逆整数矩阵，$D$ 的对角元为 $d_1 \mid d_2 \mid \dots \mid d_r$，全部非零，其余位置为零。

::: algorithm alg:abc-kernel (整数矩阵的核与余核) {lean="none: Mathlib proves only that a Smith normal form exists and does not compute the two invertible matrices and the diagonal, and the other steps read off this form"}
1. 计算$P$、$Q$和$D = P A Q$的Smith标准形，秩为$r$
2. 令$K$为$Q$的列$r + 1, \dots, k$组成的$k \times (k - r)$矩阵
3. 设$T$为$d_i$的$d_i > 1$列表。
4. 返回$K$，作为$\ker A$的一组基，以及$\operatorname{coker} A \cong \mathbb{Z}^{n - r} \oplus \bigoplus_{d \in T} \mathbb{Z}/d$
:::

第二步中的列位于核中，因为$A Q = P^{-1} D$且$D$的第$j$列在$j > r$处为零。它们张成核。若$A x = 0$，写出$x = Q y$，然后$D y = P A x = 0$，因此$y_j = 0$对$j \le r$成立。它们是线性无关的，因为$Q$可逆。对于余核，$P$将$A \mathbb{Z}^k = A Q \mathbb{Z}^k$映射到$D \mathbb{Z}^k$，所以$\mathbb{Z}^n / A \mathbb{Z}^k \cong \mathbb{Z}^n / D \mathbb{Z}^k$，即第4步中的和。代价是Smith标准形的代价（@alg:snf-smith）。函数`KernelCokernel`调用A4的包`smith`。

```go file=examples/F6/abelian/abelian.go region=kernel
s := smith.Smith[*big.Int](smith.Int{}, smith.Ints(a))
k := len(a[0])
var ker [][]*big.Int
for j := s.Rank; j < k; j++ { // A Q e_j = P^{-1} D e_j = 0
    v := make([]*big.Int, k)
    for i := range v {
        v[i] = s.Q[i][j]
    }
    ker = append(ker, v)
}
coker := smith.StructureOf(a) // Z^{n-r} ⊕ Z/d_1 ⊕ ... ⊕ Z/d_r
```

@fig:abc-kernel 在 $2 \times 3$ 矩阵上运行该算法。

::: figure fig:abc-kernel {fig=f6-abc-kernel width=0.95}
通过Smith标准形，求整数矩阵$A$作为映射$\mathbb{Z}^3 \to \mathbb{Z}^2$的核与余核；该矩阵的各行为$(2, 4, 4)$和$(-6, 6, 12)$。左图：可逆整数矩阵$P$和$Q$满足$P A Q = D$，其中$D$的对角元为$2$和$6$，第三列为零。右图：精确序列$0 \to \mathbb{Z} \to \mathbb{Z}^3 \to \mathbb{Z}^2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/6 \to 0$。矩阵$Q$的第三列$(-2, 4, -3)$张成核，而矩阵$D$的对角元给出余核。程序验证$P A Q = D$、$\det P = 1$和$\det Q = -1$，并检查$A k = 0$，$k$的元素的最大公约数为$1$，以及$\mathbb{Z}^2 / A \mathbb{Z}^3$有$12$个类，即$A$的$2 \times 2$阶子式$36$、$48$和$24$的最大公约数。
:::

在$\mathbb{Q}$上，同一矩阵的核维数为$1$，余核为$0$，因为其秩为$2$。在$\mathbb{Z}$上，余核$\mathbb{Z}/2 \oplus \mathbb{Z}/6$记录了有理数计算所遗漏的挠部分。在$\mathbb{Z}$上的核是有理数核直线上的整数点集合，由本原向量$(-2, 4, -3)$张成。

::: check chk:abc-kernels
1. 求乘以$4$在$\mathbb{Z}/12$上的核与余核。
2. 在$\mathsf{Grp}$中，求交错群$A_3$嵌入$S_3$的余核。
3. 求整数矩阵 $\left(\begin{smallmatrix} 2 & 4 \end{smallmatrix}\right)$ 作为映射 $\mathbb{Z}^2 \to \mathbb{Z}$ 的核与余核。
:::
