---
title: Galois 扩张
---

在二次域中，所有位于$p$上的素数具有相同的$e$和相同的$f$。在$\mathbb{Q}(\sqrt[3]{2})$中，这一点对$p = 5$不成立。区别在于，二次域是$\mathbb{Q}$上的伽罗瓦扩张。在伽罗瓦扩张中，群把$p$上的各个素数互相置换，而固定其中一个素数的子群包含数$e$和$f$。

## 群置换各个素数

设$L/K$为数域的伽罗瓦扩张，其群为$G$。对于$\sigma \in G$，有$\sigma(\mathcal{O}_L) = \mathcal{O}_L$，因为$\sigma$保持$\mathbb{Z}$上的首一多项式不变。若$\mathfrak{P}$是$L$中位于$\mathfrak{p}$上方的素理想，则$\sigma\mathfrak{P}$也是，因为$\sigma$固定$\mathfrak{p}$中的元素。

::: theorem thm:ramk-transitive (位于同一个素数上方的各个素理想互相共轭)
设$L/K$是伽罗瓦扩张，其群为$G$，并设$\mathfrak{p}$是$K$的一个素理想。对于$L$中位于$\mathfrak{p}$上方的任意两个素理想$\mathfrak{P}$和$\mathfrak{P}'$，存在$\sigma \in G$使得$\sigma\mathfrak{P} = \mathfrak{P}'$成立。位于$\mathfrak{p}$上方的所有素理想具有相同的分歧指数$e$和相同的剩余次数$f$。若其个数为$g$，则
$$ efg = [L : K] . $$ {#eq:ramk-efg}
:::

::: proof
假设$\mathfrak{P}'$不是$\sigma\mathfrak{P}$中的任何素数。由中国剩余定理，存在$x \in \mathcal{O}_L$，使得$x \equiv 0$模$\mathfrak{P}'$成立，且$x \equiv 1$模每个$\sigma\mathfrak{P}$成立。范数$y = \prod_{\sigma \in G}\sigma(x)$属于$\mathcal{O}_K$，且是$x$的倍数。因此$y \in \mathfrak{P}' \cap \mathcal{O}_K = \mathfrak{p} \subseteq \mathfrak{P}$。由于$\mathfrak{P}$是素理想，某个$\sigma(x)$属于$\mathfrak{P}$。于是$x \in \sigma^{-1}\mathfrak{P}$，这与$x \equiv 1$矛盾。

现在令$\sigma\mathfrak{P} = \mathfrak{P}'$。我们对$\mathfrak{p}\mathcal{O}_L$的分解应用$\sigma$。理想$\mathfrak{p}\mathcal{O}_L$不变，因此$\mathfrak{P}$和$\mathfrak{P}'$的指数相同。又$\sigma$诱导出同构$\mathcal{O}_L/\mathfrak{P} \cong \mathcal{O}_L/\mathfrak{P}'$，它保持$\mathcal{O}_K/\mathfrak{p}$不变。所以剩余次数相等。则@eq:ramk-fundamental为$gef = [L : K]$。
:::

::: lean thm:ramk-transitive
:::

因此，在$5$上方，一个满足$f = 1$的素数与一个满足$f = 2$的素数并存，就证明了$\mathbb{Q}(\sqrt[3]{2})$不是$\mathbb{Q}$上的伽罗瓦扩张。

## 分解与惯性

::: definition def:ramk-decomposition (分解群与惯性群)
设$L/K$是伽罗瓦扩张，其群为$G$，并设$\mathfrak{P}$是$L$中位于$\mathfrak{p}$上方的一个素理想。$\mathfrak{P}$的**分解群**是
$$ D(\mathfrak{P}) = \{\sigma \in G : \sigma\mathfrak{P} = \mathfrak{P}\} . $$
**素数$\mathfrak{P}$的惯性群**是
$$ I(\mathfrak{P}) = \{\sigma \in G : \sigma(x) \equiv x \pmod{\mathfrak{P}} \text{ for all } x \in \mathcal{O}_L\} . $$
:::

::: lean def:ramk-decomposition
:::

$I(\mathfrak{P})$中的一个元素把$\mathfrak{P}$映到$\mathfrak{P}$，因此$I(\mathfrak{P}) \subseteq D(\mathfrak{P})$。由@thm:ramk-transitive可知，$\mathfrak{P}$的轨道有$g$个元素，所以$\lvert D(\mathfrak{P}) \rvert = \lvert G \rvert/g = ef$。对于$\tau \in G$，由定义可得
$$ D(\tau\mathfrak{P}) = \tau D(\mathfrak{P})\tau^{-1} , \qquad I(\tau\mathfrak{P}) = \tau I(\mathfrak{P})\tau^{-1} . $$ {#eq:ramk-conjugate-groups}
所以素数$\mathfrak{p}$只把这些群确定到共轭的程度。在阿贝尔扩张中，它们只依赖于$\mathfrak{p}$。

设$k = \mathcal{O}_K/\mathfrak{p}$和$\ell = \mathcal{O}_L/\mathfrak{P}$。$D(\mathfrak{P})$中的一个元素作用于$\ell$，并固定$k$。这是一个同态$D(\mathfrak{P}) \to \operatorname{Gal}(\ell/k)$，其核为$I(\mathfrak{P})$。特别地，$I(\mathfrak{P})$在$D(\mathfrak{P})$中是正规子群。我们用$L^D$和$L^I$表示这两个群的不动域。

::: proposition prop:ramk-decomposition (这两个群各自的作用)
设$D = D(\mathfrak{P})$和$I = I(\mathfrak{P})$，并设$e$和$f$属于$\mathfrak{P}$中位于$\mathfrak{p}$上方的那部分。

1. 同态$D \to \operatorname{Gal}(\ell/k)$是满射。因此$\lvert D \rvert = ef$、$\lvert I \rvert = e$，并且$D/I$是阶为$f$的循环群。
2. 素数$\mathfrak{P} \cap L^D$在$\mathfrak{p}$上的分歧指数为$1$，剩余次数为$1$，且$\mathfrak{P}$是$L$中位于其上方的唯一素数。
3. 素数$\mathfrak{P} \cap L^D$在$L^I$中惰性，剩余次数为$f$，而$\mathfrak{P} \cap L^I$在$L$中完全分歧，分歧指数为$e$。
:::

::: lean prop:ramk-decomposition
:::

证明见@exr:ramk-decomposition，并附完整解答。@fig:ramk-tower展示了结果。在从$K$到$L$的上升过程中，素数$\mathfrak{P}$的三个数依次出现：首先是素数的个数，然后是剩余次数，最后是分歧指数。

::: figure fig:ramk-tower {fig=t2-ramk-tower width=0.95}
左边是$\mathfrak{P}$的分解域和惯性域构成的塔，并标出每一步的$e$和$f$。右边是$x^3 - 2$的分裂域中位于$2$上方的素数。这里$g = 1$，$f = 2$，$e = 3$。
:::

::: pitfall pit:ramk-decomposition-field
第2部分讨论$L^D$的一个素数，而不是全部素数。一般情况下，$\mathfrak{p}$在$L^D$中不会完全分裂。在下一个例子中，对于$p = 5$，$L^D$是一个三次域，其中$5$是一个范数为$5$的素数和一个范数为$25$的素数的乘积。素数$\mathfrak{P} \cap L^D$是第一个这样的素数。
:::

::: example ex:ramk-s3 (x³ − 2 的分裂域)
设$\theta = \sqrt[3]{2}$，$\omega = \zeta_3$和$L = \mathbb{Q}(\theta, \omega)$。群$G$是$S_3$，A5、@prop:ftgt-s3列出了$\mathbb{Q}$与$L$之间的域。我们从$\mathbb{Q}(\theta)$和$\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$中的形状求出$e$、$f$和$g$，因为$e$和$f$在塔中是乘法的。

| $p$ | $e$ | $f$ | $g$ | $D$ | $I$ |
| --- | --- | --- | --- | --- | --- |
| 5 | 1 | 2 | 3 | 阶$2$ | $1$ |
| 7 | 1 | 3 | 2 | $A_3$ | $1$ |
| 31 | 1 | 1 | 6 | $1$ | $1$ |
| 2 | 3 | 2 | 1 | $S_3$ | $A_3$ |
| 3 | 6 | 1 | 1 | $S_3$ | $S_3$ |

- 对于$p = 5$，在$\mathbb{Q}(\theta)$中有一个素元满足$f = 2$，另有一个满足$e = f = 1$。因此$f$是偶数，且$\lvert D \rvert = ef$是偶数。如果$D$等于$S_3$，那么$5$上只有一个素元，但$\mathbb{Q}(\theta)$有两个。所以$\lvert D \rvert = 2$。$L$的三个素元的分解群是三个阶为$2$的子群。
- 对于$p = 7$我们有$f = 3$在$\mathbb{Q}(\theta)$中，且$7$在$\mathbb{Q}(\omega)$中分解，因此得到$3 \mid f$和$2 \mid g$。
- 素数$31$在两个域中均完全分解，而$L$是它们的复合域。因此它在$L$（@exr:ramk-composite）中也完全分解。
- 对于$p = 2$，在$\mathbb{Q}(\theta)$中有$e = 3$，在$\mathbb{Q}(\omega)$中有$f = 2$。对于$p = 3$，在第一个域中有$e = 3$，在第二个域中有$e = 2$。所以在两种情况下都有$6 \mid ef$。
:::

## 子域

分解群也能告诉我们非伽罗瓦域中域的结构。这对域$E$及其在伽罗瓦闭包中的情况很有用。

::: proposition prop:ramk-split-subfield (子域中的完全分裂) {lean="none: the criterion for a subfield needs a count of primes by double cosets of the Galois group, which Mathlib does not have"}
设$L/K$是伽罗瓦扩张，伽罗瓦群为$G$，设$K \subseteq E \subseteq L$，并设$H = \operatorname{Gal}(L/E)$。则$K$的素理想$\mathfrak{p}$在$E$中完全分裂，当且仅当对$L$中每个位于$\mathfrak{p}$之上的素理想$\mathfrak{P}$，都有$D(\mathfrak{P}) \subseteq H$。如果$L$是$E$在$K$上的伽罗瓦闭包，那么$\mathfrak{p}$在$E$中完全分裂，当且仅当它在$L$中完全分裂。
:::

::: proof
设$\mathfrak{P}$是$L$中位于$\mathfrak{p}$之上的素理想，并设$\mathfrak{q} = \mathfrak{P} \cap E$。$\mathfrak{P}$在$L/E$中的分解群是$D(\mathfrak{P}) \cap H$，因此它的阶为$e(\mathfrak{P}/\mathfrak{q})f(\mathfrak{P}/\mathfrak{q})$。由@eq:ramk-tower-ef可得
$$ e(\mathfrak{q}/\mathfrak{p})f(\mathfrak{q}/\mathfrak{p}) = [D(\mathfrak{P}) : D(\mathfrak{P}) \cap H] . $$ {#eq:ramk-subfield}
这等于$1$当且仅当$D(\mathfrak{P}) \subseteq H$。每个位于$\mathfrak{p}$之上的$E$的素理想都具有形式$\mathfrak{P} \cap E$。这就证明了第一个结论。

由@eq:ramk-conjugate-groups可知，对每个$\mathfrak{P}$都成立的条件是说，对每个$\tau \in G$，群$D(\mathfrak{P})$都包含在$\tau H\tau^{-1}$中。这些群的交在$G$中是正规的，其固定域是包含$E$的$K$的最小伽罗瓦扩张。如果这个扩张是$L$，那么这个交是$1$。所以$D(\mathfrak{P}) = 1$，即$e = f = 1$在$L$中成立。
:::

::: check chk:ramk-galois
1. 一个$\mathbb{Q}$的伽罗瓦扩张的次数为$6$，且$p$在其中分歧。列出@eq:ramk-efg允许的三元组$(e, f, g)$。
2. 设$L = \mathbb{Q}(i, \sqrt5)$。求$2$和$5$上素理想的$D$和$I$。
3. 对于@ex:ramk-s3中的$p = 7$，$L^D$是什么？$7$在其中如何分解？
:::
