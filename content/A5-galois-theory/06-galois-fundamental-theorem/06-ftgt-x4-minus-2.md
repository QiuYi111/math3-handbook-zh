---
title: x⁴ − 2 的分裂域
---

$x^4 - 2$关于$\mathbb{Q}$的分裂域是基本定理的标准检验。其群是阶为8的二面体群，有十个子群，其中四个不是正规子群。本节找出所有十个域，并在这些域上验证@thm:ftgt-fundamental的第3部分。

## 这个群

设$\delta = \sqrt[4]{2}$是正实根。$x^4 - 2$的根是$\delta, i\delta, -\delta, -i\delta$，所以分裂域是$L = \mathbb{Q}(\delta, i)$。由@exr:splf-x4-minus-2，它在$\mathbb{Q}$上的次数为8：先由艾森斯坦判别法得$[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$，再由$i \notin \mathbb{Q}(\delta) \subset \mathbb{R}$。作为可分多项式的分裂域，由@thm:ftgt-galois-equiv知$L$在$\mathbb{Q}$上是伽罗瓦扩张，并且对$G = \operatorname{Gal}(L/\mathbb{Q})$有$\lvert G\rvert = 8$。

一个自同构将$\delta$映射到四个根之一，并将$i$映射到$\pm i$。这样最多有8种选择，因此每种选择都会出现。设
$$ \sigma : \delta \mapsto i\delta, \ i \mapsto i, \qquad \tau : \delta \mapsto \delta, \ i \mapsto -i . $$
则 $\sigma$ 的阶为 4，$\tau$（复共轭）的阶为 2。在生成元上，$\tau\sigma\tau(\delta) = \tau\sigma(\delta) = \tau(i\delta) = -i\delta = \sigma^{-1}(\delta)$，且两边都固定 $i$。因此 $\tau\sigma\tau = \sigma^{-1}$，而 $G$ 是 @def:grp-dihedral 的二面体群 $D_4$，其元素为 $\sigma^k$ 和 $\sigma^k\tau$，其中 $0 \le k \le 3$。

这些根位于$\mathbb{C}$中一个正方形的四个顶点上，$G$对它们的作用就是这个正方形的对称变换（@fig:ftgt-x4-minus-2-square）。四分之一圈旋转是$\sigma$。四个反射是：$\tau$ 和 $\sigma^2\tau$，沿两条坐标轴；$\sigma\tau$ 和 $\sigma^3\tau$，沿两条对角线。

::: figure fig:ftgt-x4-minus-2-square {fig=a5-ftgt-x4-minus-2-square width=0.6}
四个根$x^4 - 2$位于正方形的四个顶点上。自同构$\sigma$将正方形旋转四分之一圈。复共轭$\tau$关于实轴反射，$\sigma^2\tau$关于虚轴反射，$\sigma\tau$和$\sigma^3\tau$关于对角线反射。
:::

例如，$\sigma\tau(\delta) = \sigma(\delta) = i\delta$和$\sigma\tau(i\delta) = \sigma(-i\delta) = \delta$。所以$\sigma\tau$交换$\delta$和$i\delta$，且保持它们的和$(1 + i)\delta$不变。

## 十个域

::: proposition prop:ftgt-d4 (Q(∜2, i) 的域) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
群$D_4 = \langle\sigma, \tau\rangle$有十个子群，$L = \mathbb{Q}(\delta, i)$有十个中间域。它们的对应关系如下。

| 阶 | 子群 $H$ | 域 $L^H$ | 在 $\mathbb{Q}$ 上的次数 | 正规 |
|---|---|---|---|---|
| 1 | $\{1\}$ | $L$ | 8 | 是 |
| 2 | $\langle\sigma^2\rangle$ | $\mathbb{Q}(\sqrt 2, i)$ | 4 | 是 |
| 2 | $\langle\tau\rangle$ | $\mathbb{Q}(\delta)$ | 4 | 否 |
| 2 | $\langle\sigma^2\tau\rangle$ | $\mathbb{Q}(i\delta)$ | 4 | 否 |
| 2 | $\langle\sigma\tau\rangle$ | $\mathbb{Q}((1 + i)\delta)$ | 4 | 否 |
| 2 | $\langle\sigma^3\tau\rangle$ | $\mathbb{Q}((1 - i)\delta)$ | 4 | 否 |
| 4 | $\langle\sigma^2, \tau\rangle$ | $\mathbb{Q}(\sqrt 2)$ | 2 | 是 |
| 4 | $\langle\sigma\rangle$ | $\mathbb{Q}(i)$ | 2 | 是 |
| 4 | $\langle\sigma^2, \sigma\tau\rangle$ | $\mathbb{Q}(i\sqrt 2)$ | 2 | 是 |
| 8 | $D_4$ | $\mathbb{Q}$ | 1 | 是 |

最后一列说明$H$是否在$D_4$中正规，而根据@thm:ftgt-fundamental，这等价于$L^H$关于$\mathbb{Q}$是伽罗瓦扩张。
:::

::: proof
先看子群。由拉格朗日定理，它们的阶只能是 1、2、4 或 8。每个 2 阶元素生成一个 2 阶子群。这些元素是 $\sigma^2$ 和四个反射，所以这样的子群有五个。4 阶子群要么是循环群，要么是克莱因四元群。仅有的 4 阶元素是 $\sigma$ 和 $\sigma^3$，它们生成 $\langle\sigma\rangle$。克莱因四元群由 $1$ 和三个两两交换的 2 阶元素组成。一个反射与中心元素 $\sigma^2$ 交换，也与垂直于它的轴上的反射交换，除此以外不与别的 2 阶元素交换。所以克莱因四元群是 $\{1, \sigma^2, \tau, \sigma^2\tau\}$ 和 $\{1, \sigma^2, \sigma\tau, \sigma^3\tau\}$。再加上 $\{1\}$ 和 $D_4$，一共十个。

对域而言，只需验证所列的每个域都被$H$固定，且次数为$[G : H]$。于是它包含在$L^H$中，而两者在$\mathbb{Q}$上的次数都是$[G : H]$，由@thm:ftgt-fundamental即得。取阶为 2、指数为 4 的五个子群。生成元$\sigma^2$把$\delta \mapsto -\delta$映为相反数，所以它固定$\delta^2 = \sqrt 2$和$i$。域$\mathbb{Q}(\sqrt 2, i)$的次数为 4，因为$i$不在实域$\mathbb{Q}(\sqrt 2)$中。反射$\tau$固定$\delta$，而$\sigma^2\tau$固定$i\delta$。如上所算，$\sigma\tau$固定$(1 + i)\delta$；同样地，$\sigma^3\tau$交换$\delta$与$-i\delta$，并固定$(1 - i)\delta$。$\delta$、$i\delta$、$(1 + i)\delta$、$(1 - i)\delta$在$G$作用下都有一条含四个元素的轨道，所以由@prop:ftgt-orbit-minpoly，它们的次数都是 4。极小多项式对前两个是$x^4 - 2$，对其余几个是$x^4 + 8$，因为$((1 \pm i)\delta)^4 = (\pm 2i)^2 \cdot 2 = -8$。

对于 4 阶、指数为 2 的子群：$\sigma$固定$i$；$\sigma^2$和$\tau$固定$\sqrt 2 = \delta^2$；$\sigma^2$和$\sigma\tau$固定$i\sqrt 2 = i\delta^2$，因为$\sigma\tau(\delta^2) = (i\delta)^2 = -\sqrt 2$且$\sigma\tau(i) = -i$。其中 $i$、$\sqrt 2$、$i\sqrt 2$ 各在 Q 上的次数为 2。

最后是正规性。指数为2的子群都是正规的，$\{1\}$和$D_4$也是正规的。$D_4$的中心是$\langle\sigma^2\rangle$，因此它是正规的。由$\sigma$进行共轭得到$\sigma\tau\sigma^{-1} = \sigma^2\tau$和$\sigma(\sigma\tau)\sigma^{-1} = \sigma^3\tau$，所以四个反射子群不是正规的。
:::

@fig:ftgt-x4-minus-2-lattices画出了两个格。子群格的十五条边对应域格的十五条边。一个 2 阶子群恰好包含在那些包含它的 4 阶子群中。例如，$\langle\tau\rangle$只包含在$\langle\sigma^2, \tau\rangle$中，所以$\mathbb{Q}(\delta)$恰好包含一个二次域，即$\mathbb{Q}(\sqrt 2)$。相反，$\langle\sigma^2\rangle$包含在全部三个 4 阶子群中，所以$\mathbb{Q}(\sqrt 2, i)$包含全部三个二次域。

::: figure fig:ftgt-x4-minus-2-lattices {fig=a5-ftgt-x4-minus-2-lattices width=0.98}
$D_4$的十个子群（左）和$\mathbb{Q}(\sqrt[4]{2}, i)$的十个域（右），标有$\delta = \sqrt[4]{2}$。每个域占据其对应子群的位置，边表示指数为 2 的包含关系。六个正规子群和六个在$\mathbb{Q}$上为伽罗瓦扩张的域用强调色画出。
:::

## 共轭域与商域

四个非伽罗瓦的域组成两对共轭域。由@prop:ftgt-conjugate-fields，$\sigma$把$\langle\tau\rangle$的不动域映到$\sigma\langle\tau\rangle\sigma^{-1} = \langle\sigma^2\tau\rangle$的不动域。确实，$\sigma(\mathbb{Q}(\delta)) = \mathbb{Q}(\sigma(\delta)) = \mathbb{Q}(i\delta)$。同理$\sigma((1 + i)\delta) = (i - 1)\delta = -(1 - i)\delta$，所以$\sigma$把$\mathbb{Q}((1 + i)\delta)$映到$\mathbb{Q}((1 - i)\delta)$。一个域是伽罗瓦域，当且仅当没有自同构移动它，而这四个域都被移动了。

由@thm:ftgt-fundamental的第 3 部分，伽罗瓦子域的群就是商群。对于$E = \mathbb{Q}(\sqrt 2, i)$，
$$ \operatorname{Gal}(E/\mathbb{Q}) \cong D_4/\langle\sigma^2\rangle \cong V_4 , $$
因为$D_4$中的每一个元素平方后得到$\langle\sigma^2\rangle$。限制在$E$上，将$\sigma$映射为$\sqrt 2 \mapsto -\sqrt 2$，将$i \mapsto i$映射为$\sqrt 2 \mapsto \sqrt 2$，将$\tau$映射为$i \mapsto -i$。对于$\mathbb{Q}(i)$，商群$D_4/\langle\sigma\rangle$的阶为2，限制将共轭类$\tau\langle\sigma\rangle$映射到$\mathbb{Q}(i)$上的复共轭。

次数为 4 的域在自己的子域上也有相应的群。由@prop:ftgt-galois-over-intermediate，对每个中间域$E$，$L/E$都是伽罗瓦扩张，其群为$\operatorname{Gal}(L/L^H) = H$。而且$\mathbb{Q}(\delta)$在$\mathbb{Q}(\sqrt 2)$上是伽罗瓦的，因为$\langle\tau\rangle$在$\langle\sigma^2, \tau\rangle$中指数为 2，从而是正规子群。所以伽罗瓦扩张的塔$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\delta)$不一定在底层上伽罗瓦：子群的正规性不具有传递性，伽罗瓦性也没有。

## 用机器计算格结构

@sec:ftgt-worked中的程序包，对以根的置换形式给出的群，计算完整的对应关系。

::: algorithm alg:ftgt-lattice-pair (子群与域的格结构)
1. $S \gets$所有$G$的子群，由@alg:cos-all-subgroups
2. 对于$H$在$S$中的每一个：
3. | 找到 $L^H$ 的生成元 $\beta$，并求它对 @alg:ftgt-fixed-generator 的最小多项式 $m_\beta$
4. | 若对每个$g \in G$都有$gHg^{-1} = H$，则把$H$标为正规
5. 令$E \gets$为$S$中满足下面条件的配对$H \subset H'$：两者之间没有严格介于其间的子群
6. 返回$S$（附有域）和$E$；子群向上读，域向下读。
:::

```go file=examples/A5/galois/galois.go region=pair
t := Table(G)
subs := subgroups.All(t) // alg:cos-all-subgroups of A3
out := make([]Field, len(subs))
for i, h := range subs {
    H := make([]perm.Perm, len(h))
    for j, k := range h {
        H[j] = G[k]
    }
    gen, m, _, err := FixedGenerator(G, H, roots, Candidates(len(roots)))
    if err != nil {
        return nil, nil, err
    }
    out[i] = Field{H: H, Normal: IsNormal(G, h), Gen: gen, Min: m}
}
return out, subgroups.Hasse(subs), nil
```

对于$x^4 - 2$，根按$\delta, i\delta, -\delta, -i\delta$编号，生成元为$\sigma = (0\,1\,2\,3)$和$\tau = (1\,3)$。该包的测试检查九个非平凡子群的最小多项式。其中大多数在表中列出，但对于$\langle\sigma^2\rangle$，搜索找到$\sqrt 2 + i\sqrt 2$，它是$x^4 + 16$的一个根；对于$\langle\sigma\rangle$，它找到$2i$。对于整个域，它找到$(1 + 2i)\delta$，其最小多项式为
$$ x^8 + 28x^4 + 2500 . $$
所以$L = \mathbb{Q}((1 + 2i)\sqrt[4]{2})$，这正是@thm:sepn-primitive-element保证的原始元。

::: check chk:ftgt-x4-minus-2
1. 哪个$D_4$的元素固定了$(1 - i)\delta$？它在$\mathbb{Q}$上的最小多项式是什么？
2. 列出$\mathbb{Q}(\sqrt 2)$上次数为 2 的中间域。
3. 为什么$\mathbb{Q}(i\delta)$在$\mathbb{Q}$上不是伽罗瓦扩张？说出一个移动它的自同构。
:::
