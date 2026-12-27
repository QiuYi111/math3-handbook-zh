---
title: 均衡集合
---

有限集$X$上的集合系统是一列$X$的子集$\mathcal{S} = (S_1, \dots, S_m)$。它是一个超图（@def:fmm-hypergraph），其边可以重复或为空。我们称$X$的元素为点。通常$X = [n] = \{1, \dots, n\}$，这时该系统就是一个由零和一组成的$m \times n$矩阵，如@fig:dsc-opening所示。

::: definition def:dsc-discrepancy (偏差)
设$\mathcal{S} = (S_1, \dots, S_m)$是定义在有限非空集合$X$上的集合族，满足$m \ge 1$。一种染色是映射$\chi \colon X \to \{-1, 1\}$。对集合$S \subseteq X$，令
$$ \chi(S) = \sum_{j \in S} \chi(j) , $$ {#eq:dsc-set-sum}
且$\chi(\emptyset) = 0$。$\chi$在$\mathcal{S}$上的**偏差**是$\operatorname{disc}(\mathcal{S}, \chi) = \max_i \lvert \chi(S_i) \rvert$，而$\mathcal{S}$的偏差是
$$ \operatorname{disc}(\mathcal{S}) = \min_{\chi} \operatorname{disc}(\mathcal{S}, \chi) , $$
在所有$2^{\lvert X \rvert}$种染色中取的最小值。
:::

::: lean def:dsc-discrepancy
:::

$\chi(S)$ 是 $S$ 中颜色为 $+1$ 的点数减去颜色为 $-1$ 的点数。因此 $\chi(S) \equiv \lvert S \rvert \pmod 2$，且任意奇数个点的集合在每种染色下都有 $\lvert \chi(S) \rvert \ge 1$。在 D1 中，符号 $\chi(G)$ 表示一个图的色数。在本章中，$\chi$ 始终表示一种符号染色，$\chi(S)$ 是 @eq:dsc-set-sum 的和。

::: example ex:dsc-intervals (区间)
设$n \ge 1$，设$\mathcal{S}$为所有满足$1 \le a \le b \le n$的区间$\{a, a + 1, \dots, b\}$组成的系统。交替染色$\chi(j) = (-1)^{j+1}$使每个区间的和为 0 或$\pm 1$，因为符号成对抵消。每个单点区间的和为$\pm 1$。因此$\operatorname{disc}(\mathcal{S}) = 1$，尽管该系统有$n(n + 1)/2$个集合。
:::

若集合$S$的所有点都同色，则$\lvert \chi(S) \rvert = \lvert S \rvert$。这把偏差与第一章的性质 B（@def:fmm-property-b）联系了起来。

::: remark rem:dsc-property-b (小偏差蕴含性质 B)
若对每个$i$都有$\operatorname{disc}(\mathcal{S}) < \lvert S_i \rvert$，那么最优染色不会使任何集合单色，因此该超图具有性质 B。性质 B 的要求要低得多。对$S_1 = [n]$和$S_2 = \{1, 2\}$（其中$n \ge 2$），令$\chi(1) = 1$，且对$j \ge 2$令$\chi(j) = -1$，这样的染色不会使任何集合单色，但$\chi(S_1) = 2 - n$。
:::

## 随机着色

每个$\chi(j)$独立地以概率$1/2$取$+1$或$-1$。对集合$S$，和$\chi(S)$的均值为0，方差为$\lvert S \rvert$。霍夫丁不等式给出大和的概率上界，并集界则同时处理所有集合。

::: theorem thm:dsc-random (随机着色) {lean="none: Chernoff bounds for `±1` sums in counting form are not in Mathlib"}
设$\mathcal{S} = (S_1, \dots, S_m)$是$[n]$上的集合系统，满足$n, m \ge 1$，并且设
$$ t = \sqrt{2 n \ln(2m)} . $$ {#eq:dsc-random-bound}
均匀随机着色$\chi$以正概率对每个$i$都有$\lvert \chi(S_i) \rvert \le t$。因此$\operatorname{disc}(\mathcal{S}) \le \sqrt{2 n \ln(2m)}$。特别地，$n$个点上的$n$个集合，其偏差至多为$\sqrt{2 n \ln(2n)}$。
:::

::: proof
固定一个集合$S = S_i$。若$S = \emptyset$，则$\chi(S) = 0$。否则$\chi(S)$是$\lvert S \rvert$个独立项的和，这些项的取值在$[-1, 1]$中且均值为0。令$s > 0$。Hoeffding不等式（@thm:hoeffding）结合$b_j - a_j = 2$得出
$$ \mathbb{P}(\chi(S) \ge s) \le \exp \left( - \frac{2 s^2}{4 \lvert S \rvert} \right) \le \exp \left( - \frac{s^2}{2n} \right) , $$
以及对$\mathbb{P}(\chi(S) \le -s)$有相同的上界。和$\chi(S)$是整数。因此$\chi(S) > t$意味着$\chi(S) \ge s$，其中$s = \lfloor t \rfloor + 1 > t$。这里$t > 0$，因为$2m \ge 2$。因此
$$ \mathbb{P} \bigl( \lvert \chi(S) \rvert > t \bigr) \le 2 \exp \left( - \frac{s^2}{2n} \right) < 2 \exp \left( - \frac{t^2}{2n} \right) = 2 e^{-\ln(2m)} = \frac{1}{m} . $$
由并集界限（@thm:union-bound），至少有一个集合满足$\lvert \chi(S_i) \rvert > t$的概率小于$m \cdot (1/m) = 1$。因此，以正概率没有任何集合满足。对于$m = n$，该界限为$\sqrt{2 n \ln(2n)}$。
:::

::: pitfall pit:dsc-strict (并集界需要严格不等式)
没有取整这一步时，证明只能得到$\mathbb{P}(\lvert \chi(S) \rvert > t) \le 1/m$，并集界也只能说明坏集合的概率至多为1。这什么都证明不了。步骤$s = \lfloor t \rfloor + 1$使不等式变为严格。
:::

@fig:dsc-random将该上界与随机集合系统的随机着色作比较。该上界约为均值的两倍。随机系统中的一个随机集合约有$n/2$个点，因此其和的标准差约为$\sqrt{n/2}$，而证明使用的是$\sqrt{n}$。

::: figure fig:dsc-random {fig=d4-dsc-random width=1}
$n$个集合在$n$个点上的随机系统，其中$n = 10, 20, \dots, 200$，每个“集合—点”对以概率$1/2$构成关联（种子1）。每个系统进行20次均匀随机着色。图中点表示$\operatorname{disc}(\mathcal{S}, \chi)$的均值和20个值中的最小值，曲线是@thm:dsc-random的上界$\sqrt{2 n \ln(2n)}$。当$n = 200$时，均值为$24.85$，最小值为17，上界为$48.95$。全部400个值都位于该曲线下方。
:::

## 随机着色作为一个程序

该证明给出了一个算法：不断随机着色，直到有一个着色满足上界。

::: algorithm alg:dsc-random (随机着色)
1. 设 $t = \sqrt{2 n \ln(2m)}$
2. 均匀随机选取一种着色$\chi$，并对每个$i$计算$\chi(S_i)$
3. 若$\lvert \chi(S_i) \rvert \le t$对每一个$i$成立，则返回$\chi$；否则转至步骤2
:::

循环以概率1结束。用$\sqrt{2 n \ln(4m)}$代替$t$后，每次抽取失败的概率小于$1/2$，因此抽取次数的均值小于2。`examples/D4/discrepancy`中的函数`ColorRandom`会在给定次数后停止。

```go file=examples/D4/discrepancy/discrepancy.go region=random
for k := 0; k < tries; k++ {
    x = RandomColoring(s.N, rng)
    if float64(s.Disc(x)) <= bound {
        return x, true
    }
}
```

该测试检验`ColorRandom`在20个随机系统（每个系统有100个集合，点集有100个点）上，是否在100次抽取内满足上界$32.55$。

::: check chk:dsc-opening
1. 设$n = 5$，$S_1 = \{1, 2, 3\}$，$S_2 = \{3, 4, 5\}$，$S_3 = \{1, 5\}$。求$\operatorname{disc}(\mathcal{S})$。
2. 对于$n = m = 100$，计算@thm:dsc-random给出的上界。将其与$n$比较，后者是可能的最大和。
3. 为什么@thm:dsc-random的证明使用$\lvert S \rvert \le n$？如果能对$\lvert S \rvert$得到更好的上界，会在哪里起作用？
:::
