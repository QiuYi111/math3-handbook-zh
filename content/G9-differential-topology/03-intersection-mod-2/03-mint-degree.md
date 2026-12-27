---
title: 次数
---

若$Z$是一个点，交数就是G4中定义的次数模2。边界定理于是表明：紧致流形不可缩，乘积也不可能是一个球面。

## 次数是其中的一种情形

设$X$是紧致的，$N$是连通的，两者均无边界，且具有$\dim X = \dim N$。对于连续映射$f \colon X \to N$和一点$y \in N$，集合$\{y\}$是一个闭子流形，且光滑映射与之横截相交当且仅当$y$是正则值。

::: proposition prop:mint-degree (次数与交数) {lean="none: Mathlib has no degree of a smooth map"}
在这些假设下，对所有的$y \in N$，$I_2(f, \{y\})$都相同。若$f$光滑，则它就是@def:pou-mod2-degree的次数模2。因此对连续的$f$，我们也记作$\deg_2 f = I_2(f, \{y\})$。若$N$不紧致，则$\deg_2 f = 0$。
:::

::: proof
对$y, z \in N$，选取一个光滑映射$g$，它与$f$同伦，并且横截于$\{y, z\}$。这两个点都是$g$的正则值。由@thm:pou-mod2-degree，数$\# g^{-1}(y)$与$\# g^{-1}(z)$有相同的奇偶性，它正是$g$的次数。这就给出了第一个结论。若$f$光滑，则由@cor:trnv-smooth-homotopy知$f$与$g$光滑同伦，并由同一定理知它们次数相同。若$N$不紧致，则紧集$f(X)$不是整个$N$。对$y \notin f(X)$，映射$f$横截于$\{y\}$，并且没有点映到$y$上。
:::

例如，$z \mapsto z^n$把$S^1$映到自身，若$n \neq 0$，则它在$1$上恰有$|n|$个原像，且全都是正则值。所以$\deg_2 (z^n) \equiv n \pmod 2$。由@lem:mint-constant，这对$n = 0$也成立。

::: proposition prop:mint-contractible (紧致流形不可缩) {lean="none: Mathlib has no degree of a smooth map"}
设$M$为无边界紧致连通流形，且$\dim M \geq 1$。那么$M$不可缩。若对紧致流形$W$，有$M = \partial W$，则不存在在$M$上为恒等映射的连续映射$W \to M$。
:::

::: proof
$M$的恒等映射在每一点上恰有一个原像，并且每一点都是正则值。所以$\deg_2 \operatorname{id} = 1$。若$M$可缩，恒等映射将同伦于一个常值映射，由@lem:mint-constant知该常值映射的次数为$0$。若恒等映射能延拓到$W$，由@thm:mint-boundary知它的次数将是$0$。
:::

条件$\dim M \geq 1$是必需的，因为一个点可缩。当$n \geq 2$时，后一结论说的是不存在从$D^{n}$到$S^{n-1}$的收缩。当$n = 1$时，这由介值定理得出。布劳威尔不动点定理@brouwer1911是一个推论。G4通过光滑收缩（@prop:pou-no-retraction、@thm:pou-brouwer）用计数法证明了两者，G5则用同调理论证明它们。

## 球面上的交数

::: proposition prop:mint-sphere (球面中的交) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$f \colon X \to S^n$与$Z \subset S^n$如@def:mint-intersection-number中所述，并有$\dim X \geq 1$和$\dim Z \geq 1$。那么$I_2(f, Z) = 0$。
:::

::: proof
由于$f$同伦于一个光滑映射，不妨设$f$光滑。于是$\dim X = n - \dim Z < n$，所以由@prop:pou-mini-sard，$f(X)$的测度为零，从而避开某个点$p$。空间$S^n \setminus \{p\}$与$\mathbb{R}^n$微分同胚，而在那里每个映射都同伦于常值映射。所以由@lem:mint-constant，$I_2(f, Z) = 0$。
:::

两个维数条件都是必需的。对$\dim Z = 0$，这个数可以是$f$的次数，而恒等映射的次数为$1$。对$\dim X = 0$，取一点，且$Z = S^n$。

::: example ex:mint-product (乘积不是球面)
设$M$与$N$为无边界紧致连通流形，维数分别为$m \geq 1$和$n \geq 1$。在$M \times N$中，子流形$M \times \{q\}$与$\{p\} \times N$只交于点$(p, q)$，并且在该点横截。所以
$$ (M \times \{q\}) \cdot (\{p\} \times N) = 1 . $$ {#eq:mint-product}
由@prop:mint-sphere，$M \times N$不拓扑同胚于$S^{m + n}$。同胚$h$未必光滑，因此我们按如下方式使用它。若把$M \times \{q\}$的包含映射延拓，它必同伦于常值映射，因为这经过$h$后成立，而我们可以用$h^{-1}$退回来。但这样由@lem:mint-constant知该数为$0$。

当$m = n = 1$时，这再次说明环面不是球面。对$S^2 \times S^2$和$S^4$，同样如此。两者都是单连通的，所以基本群不能区分它们。
:::

::: check chk:mint-degree
1. 设$f \colon S^2 \to S^2$为把球面上的点以两倍速度旋转的映射，即$(\theta, \varphi) \mapsto (2\theta, \varphi)$，其中$\theta$为经度。求$\deg_2 f$。
2. 设无边界且不连通的紧致流形$M$满足$\dim M \geq 1$。$M$可缩吗？
3. 设$N$是@ex:mint-product中的一点。那么$M \times N$可以是一个球面。哪一步不成立？
:::
