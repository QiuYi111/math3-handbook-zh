---
title: 当上同调足够时
---

## 遗传环

阿贝尔群复形等于它的各个上同调群的和，每个上同调群放在自己的次数上。原因是$\mathbb{Z}$的一个性质，第 5 章把它表述为$\operatorname{Ext}^2 = 0$。

::: definition def:dcat-hereditary (遗传环) {lean="none: the definition is left to a later pass, with the results that use it"}
一个环$R$称为（左）**遗传环**，如果每一个投射左$R$-模的子模都是投射的。
:::

如果$K \subseteq P$，其中$P$是投射的，那么$K$是投射的当且仅当$\operatorname{pd}(P/K) \leq 1$（@thm:resl-syzygy）。每个模都是这样的商模。所以$R$是遗传的当且仅当对所有$M$和$N$都有$\operatorname{Ext}_R^2(M, N) = 0$（@prop:exto-dimension）。域和主理想整环都是遗传的。环$\mathbb{Z}/4$和$k[x, y]$不是。

::: theorem thm:dcat-hereditary (遗传环上的复形) {lean="none: the proof is long and is left to a later pass"}
设$R$是遗传的，设$X$和$Y$是$R$-模复形。

1. $X \cong \bigoplus_i H^i(X)[-i]$在$\mathsf{D}(R)$中。
2. 存在一个同构
$$ \operatorname{Hom}_{\mathsf{D}(R)}(X, Y) \cong \prod\nolimits_i \operatorname{Hom}_R(H^i(X), H^i(Y)) \times \prod\nolimits_i \operatorname{Ext}_R^1(H^i(X), H^{i-1}(Y)) . $$ {#eq:dcat-hereditary-hom}
:::

::: proof
*第一部分.* 由@thm:dcat-unbounded可知，可以把$X$替换成一个各项都是投射模的复形$P$。模$B^{i+1} \subseteq P^{i+1}$是投射的，所以$d\colon P^i \to B^{i+1}$有截面。因此$P^i = Z^i \oplus L^i$，其中$d$在$Z^i$上等于$0$，并把$L^i$同构地映到$B^{i+1} \subseteq Z^{i+1}$。所以$P$是复形$L^{i-1} \to Z^i$在次数$i - 1$和$i$（@fig:dcat-hereditary）上的直和。这个箭头是单射，其余核是$H^i(P)$。所以这一块与$H^i(X)[-i]$准同构。

*第二部分.* 复形$\bigoplus_j H^j(Y)[-j]$在每个次数上只有一项，所以它也是$H^j(Y)[-j]$的积。由第一部分和@lem:dcat-coproducts可知，左边是群$\operatorname{Hom}(H^i(X)[-i], H^j(Y)[-j]) \cong \operatorname{Ext}_R^{i-j}(H^i(X), H^j(Y))$对$i$和$j$的所有值取的积。只有$i - j = 0$和$i - j = 1$给出非零群。
:::

::: figure fig:dcat-hereditary {fig=a10-dcat-hereditary width=0.95}
遗传环上的投射模复形。左边：每一项是$Z^i \oplus L^i$，微分是从$L^i$到$Z^{i+1}$中的上边界同构。右边：同一个复形，写成每项只有两项的复形之和，每个上同调模对应一项。
:::

第一部分的同构依赖于$L^i$的选取，所以它不是自然的。这就是为什么态射的第二个分量在@eq:dcat-hereditary-hom中，而上同调看不到它。对于有限秩自由群，这个证明是一个算法。

::: algorithm alg:dcat-split (分解自由群复形)
输入：一个有界复形$C$，由有限生成自由群构成，用矩阵给出。输出：对每个$i$，把$C^i$的一组基分成两部分$L^i$和$Z^i$。这里$d$把$L^{i-1}$的第$j$个基元素映到$Z^i$的第$j$个基元素的倍数$t_{ij}$。然后$H^i(C) \cong \bigoplus_j \mathbb{Z}/t_{ij}$，其中$t_{ij} = 0$表示对$Z^i$中剩下的元素。

对从最低次到最高次的$i$：

1. 求$d^i$的 Smith 标准形$pd^iq$及其秩$r$。矩阵$q$的前$r$列是$L^i$的一组基，其余各列是$Z^i$的一组基。
2. 把$d^{i-1}$写成矩阵$m$，以$L^{i-1}$的基为定义域，以$Z^i$的基为陪域。
3. 求$m$的Smith标准形，并用它来变换这两个基。
:::

```go file=examples/A10/dcat/dcat.go region=split
// The last n-r columns of q are a basis of the cocycles.
_, q, r := normal(c.D(i), c.Dim(i+1), n)
s.Rest[i], s.Cocycles[i] = columns(q, 0, r), columns(q, r, n)
// m is the differential from Rest[i-1] to Cocycles[i].
m := chcx.Mul(inverse(q, n), chcx.Mul(c.D(i-1), s.Rest[i-1], k), k)[r:]
p, v, _ := normal(m, n-r, k)
s.Cocycles[i] = chcx.Mul(s.Cocycles[i], inverse(p, n-r), n-r)
s.Rest[i-1] = chcx.Mul(s.Rest[i-1], v, k)
s.Order[i] = diagonal(chcx.Mul(p, chcx.Mul(m, v, k), k))
```

第 3 步更换了 $L^{i-1}$ 的基。这不影响上一步，因为 $d^{i-2}$ 的值落在 $Z^{i-1}$ 中，而这个空间的基没有变。给 $Z^i$ 换基也不影响下一步，因为 $d^i$ 在 $Z^i$ 上恒为 $0$。

## 两个上同调对象

现在设$\mathcal{A}$为任意有足够多内射对象或投射对象的阿贝尔范畴。一个复形离它的各阶上同调之和有多远？

::: proposition prop:dcat-two-degrees (复形的类) {lean="none: the proof is long and is left to a later pass"}
设$m \geq 1$，并设$X$是一个复形，满足$H^0(X) = A$、$H^m(X) = B$，且没有其他上同调。

1. $X$的截断三角形的第三个态射是$e(X) \in \operatorname{Hom}(B[-m], A[1]) = \operatorname{Ext}^{m+1}(B, A)$中的一个类。复形$X$在$\mathsf{D}(\mathcal{A})$中同构于$A \oplus B[-m]$，当且仅当$e(X) = 0$。
2. 设$X$是复形$X^0 \to X^1$，于是$m = 1$。那么$e(X)$作为$\operatorname{Ext}^2(B, A)$中的类，等于精确序列$0 \to A \to X^0 \to X^1 \to B \to 0$的类，至多相差一个符号。
:::

::: proof
*第1部分。* 我们有$\tau^{\le 0}X \cong A$和$\tau^{\ge 1}X \cong B[-m]$。若$e(X) = 0$，则由@prop:tria-mono-splits和@exr:tria-split得到$X \cong A \oplus B[-m]$。截断三角形关于$X$是自然的。因此，从$X$到$A \oplus B[-m]$的同构把$e(X)$映为和的类，即$0$。

*第2部分。* 设$K$是$d$的像。复形$K \to X^1$在次数$0$和$1$上是$X$的商，其核为$A$，且它与$B[-1]$拟同构。因此，$e(X)$是$0 \to A \to X \to (K \to X^1) \to 0$的三角形的第三个态射。到次数$0$的投影是从该序列到$0 \to A \to X^0 \to K \to 0$的态射。由@thm:dcat-triangulated，第三个态射与它一致。因此，$e(X)$是两个投影的复合：一个是到$(K \to X^1) \to K$的投影，另一个是第二个序列的类对应的态射。投影（至多相差符号）是$0 \to K \to X^1 \to B \to 0$的类平移$-1$所得。由@thm:dcat-ext，该复合是两个类的Yoneda积。
:::

::: example ex:dcat-z4-complex (两个环，两个答案)
设$X$是复形$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$，位于次数$0$和$1$。它的上同调在两个次数上都是$\mathbb{Z}/2$。在$\mathbb{Z}$上，由@thm:dcat-hereditary可知它同构于$\mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$。

在$\mathbb{Z}/4$上，复形$X$是有界自由模复形。因此，$\operatorname{Hom}_{\mathsf{D}(\mathbb{Z}/4)}(X, \mathbb{Z}/2[n])$是$\operatorname{Hom}^\bullet(X, \mathbb{Z}/2)$的上同调，当$n > 0$时它为$0$。对于和，我们得到$\operatorname{Ext}^n(\mathbb{Z}/2, \mathbb{Z}/2) \oplus \operatorname{Ext}^{n+1}(\mathbb{Z}/2, \mathbb{Z}/2)$，它对每个$n \geq 0$的阶都是$4$。所以$X$不是那个和，而$e(X)$是$\operatorname{Ext}^2_{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2)$中的非零元素。序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$是扩张$\mathbb{Z}/4$与自身的拼接。因此，@ex:dcat-extension中的态射$h$在$\mathbb{Z}/4$上满足$h[1]h \neq 0$。
:::

::: example ex:dcat-two-variables (两个变量)
设$R = k[x, y]$，其中$k$是域；并设$X$是复形
$$ R/(x^2, y) \to R/(x, y^2) , \qquad 1 \mapsto y , $$ {#eq:dcat-two-variables}
位于次数$0$和$1$。第一个模的基是$1, x$，第二个模的基是$1, y$。核由$x$张成，余核由$1$张成，所以$H^0(X) \cong H^1(X) \cong k$。我们用第5章的Koszul分解$K$来求$\operatorname{Ext}_R^2(k, k)$中的类。它等于$R \to R^2 \to R$，其中$de = x\,e_y - y\,e_x$，$de_x = x$，$de_y = y$。到该精确序列的一个态射是
$$ \varphi_0(1) = 1 , \qquad \varphi_1(e_x) = 0 , \quad \varphi_1(e_y) = 1 , \qquad \varphi_2(e) = x . $$
所以$e$映为核$k$的一个生成元。$\operatorname{Hom}(K, k)$的微分是$0$，所以该类不是$0$，且$X$不同构于$k \oplus k[-1]$。但在环$k[x]$和$k[y]$上，同一个复形都分裂（@fig:dcat-not-split）。
:::

::: figure fig:dcat-not-split {fig=a10-dcat-not-split width=0.95}
复形@eq:dcat-two-variables。从$H^1$的生成元出发，用$y$走一步，到达$d$的像。再沿$d$往回走，并用$x$走一步，就到达$H^0$的生成元。每一步都是$k$被$k$的扩张，而$\operatorname{Ext}_R^2(k, k)$中的类就是它们的乘积。
:::

::: check chk:dcat-hereditary
1. 哪些阿贝尔群复形在$\mathsf{D}(\mathsf{Ab})$中同构于微分全为零的复形？
2. 求$\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(X, X)$，其中$X = \mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$。
3. 设$X$满足$H^0(X) = \mathbb{Z}/2$、$H^1(X) = \mathbb{Z}/2$，且在$\mathbb{Z}/4$上没有其他上同调。这样的$X$有多少个同构类？
:::
