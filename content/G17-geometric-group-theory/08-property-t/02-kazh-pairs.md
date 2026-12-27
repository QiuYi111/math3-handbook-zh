---
title: 卡丁对
---

群$G$在复希尔伯特空间$\mathcal{H}$上的*酉表示*是一个同态$\pi$，从$G$映到$\mathcal{H}$的酉算子群。因此$\|\pi(g)v\| = \|v\|$，而$\pi(g)$的伴随是$\pi(g^{-1})$。空间的维数可以任意，也不必可分。向量$v$称为*不动向量*，如果对所有$g \in G$都有$\pi(g)v = v$。不动向量构成一个闭子空间$\mathcal{H}^G$。我们的群是离散的：不要求连续性。

::: definition def:kazh-almost-invariant (几乎不变向量)
设$S \subseteq G$有限且$\varepsilon > 0$。向量$v \neq 0$是*$(S, \varepsilon)$-不变的*，如果$\| \pi(s)v - v \| < \varepsilon \|v\|$对所有$s \in S$成立。表示$\pi$具有**几乎不变向量**，如果对每个有限$S \subseteq G$和每个$\varepsilon > 0$，它都有一个$(S, \varepsilon)$-不变向量。
:::

向量可能随$S$和$\varepsilon$变化，因为函数$f_n$依赖于@sec:kazh-opening。

::: definition def:kazh-pair (卡日丹对)
设$S \subseteq G$有限且$\varepsilon > 0$。若$G$的每个具有$(S, \varepsilon)$-不变向量的酉表示都有一个固定的非零向量$\neq 0$，则称$(S, \varepsilon)$为$G$的一个**卡日丹对**。
:::

换句话说：如果$\pi$除了$0$以外没有不动向量，那么对每个$v$，都有某个$s \in S$使$v$至少移动$\varepsilon\|v\|$。更大的$S$或更小的$\varepsilon$仍构成一个 Kazhdan 对。

::: definition def:kazh-property-t (性质 (T))
若一个群有一个卡日丹对，就说它具有**卡日丹性质 (T)**。
:::

我们并不要求$S$生成$G$。这一点随后会得出。

::: example ex:kazh-cyclic (阶为$5$的循环群)
设$1 \in \mathbb{Z}/5$按乘以$\zeta = e^{2\pi i/5}$的方式作用在$\mathbb{C}$上。它把每个单位向量移动$|\zeta - 1| = 2 \sin\frac\pi5 = 1.1756$（@fig:kazh-pair）。$\mathbb{Z}/5$的任一表示$\pi$都是算子$\pi(1)$关于特征值$\zeta^j$的特征子空间的正交和。若没有非零向量$\neq 0$被固定，则特征值$1$不出现，并且对$v$的各部分$v_j$有$\|\pi(1)v - v\|^2 = \sum_j |\zeta^j - 1|^2 \|v_j\|^2$。因此$(\{ 1 \}, 2\sin\frac\pi5)$是一个卡日丹对，而对这一集合不可能用更大的数。

对于$\mathbb{Z}/m$，相同的生成元得到$2 \sin\frac{\pi}{m}$，当$m$增大时，它趋近于$0$。对于$m \geq 4$，若使用群的所有元素，则可能得到更大的数值。
:::

::: figure fig:kazh-pair {fig=g17-kazh-pair width=0.62}
向量$v = 1$和它在$\mathbb{Z}/5$作用下的像。生成元把$v$移动$1.1756$，并且没有一个像$\neq v$落在这个半径的阴影圆盘内。其中有两个像到$v$的距离大于$\sqrt2$（虚线圆）。
:::

::: proposition prop:kazh-finite (有限群)
设$G$是有$m \geq 2$个元素的有限群。则$(G, \varepsilon)$是$\varepsilon = \sqrt{2m/(m - 1)}$的卡日丹对，且当$\varepsilon$更大时不成立。特别地，$(G, \sqrt2)$是每个有限群的卡日丹对。
:::

::: proof
设$\pi$除了$0$外没有不变向量，且$\|v\| = 1$。和$\sum_g \pi(g)v$是固定的，因此它是$0$。故
$$ \sum_{g \in G} \| \pi(g)v - v \|^2 = 2m - 2 \operatorname{Re} \Big\langle \sum_{g \in G} \pi(g)v, v \Big\rangle = 2m . $$
$g = 1$这一项是$0$。因此其余$m - 1$项中至少有一项不小于$2m/(m - 1)$。

对于第二个命题，让$G$按$(\pi(g)f)(x) = f(g^{-1}x)$作用于函数$f \colon G \to \mathbb{C}$，其中$\sum_x f(x) = 0$。不变的函数是常数，因此是$0$。令$v = \delta_1 - \frac1m$。则$\|v\|^2 = 1 - \frac1m$，且对每个$g \neq 1$有$\|\pi(g)v - v\|^2 = \|\delta_g - \delta_1\|^2 = 2$。商为$2m/(m - 1)$，对所有$g \neq 1$成立。平凡群有卡日丹对$(\{ 1 \}, \sqrt2)$，因为它的每个向量都是固定的。
:::

## 在固定向量附近

卡日丹对保证存在固定向量，但不说明它在哪里。下一个引理把它放到离起点向量很近的地方。

::: lemma lem:kazh-near (固定向量靠近)
设$(S, \varepsilon)$是$G$的一个卡日丹对，$\pi$是$\mathcal{H}$上的一个酉表示，$P$是到$\mathcal{H}^G$上的正交投影。假设$\delta \geq 0$，且对所有$s \in S$有$\|\pi(s)v - v\| \leq \delta\varepsilon\|v\|$。则
$$ \| v - Pv \| \leq \delta\|v\| , \qquad \text{and} \qquad \| \pi(g)v - v \| \leq 2\delta\|v\| \quad \text{for all } g \in G . $$
特别地，如果 $v \neq 0$ 和 $\delta < 1$，则 $Pv \neq 0$。
:::

::: proof
$\mathcal{H}^G$的补空间是不变的：如果$w \perp \mathcal{H}^G$和$u$固定，则$\langle \pi(g)w, u \rangle = \langle w, \pi(g^{-1})u \rangle = \langle w, u \rangle = 0$成立。因此，$\pi$在这个补空间上限制为一个表示（@thm:hilb-decomposition），且在此补空间上，除了$0$外没有固定的向量。令$w = v - Pv$，则$\pi(g)w - w = \pi(g)v - v$成立，因为$Pv$是固定的。由这对对象的性质，存在某个$s \in S$。
$$ \varepsilon\|w\| \leq \|\pi(s)w - w\| = \|\pi(s)v - v\| \leq \delta\varepsilon\|v\| . $$
这是第一个不等式。对于第二个不等式，$\|\pi(g)v - v\| = \|\pi(g)w - w\| \leq 2\|w\|$。
:::

所以如果$S$的元素只把$v$移动一点点，那么群的所有元素都只把$v$移动一点点。在$\mathbb{Z}$中这是不对的：$1$把$f_n$移动$\sqrt{2/n}$，而$n$把它移动$\sqrt2$。

性质 (T) 也可以不用卡日丹对来表述：$G$的每个具有几乎不变向量的表示都有一个非零固定向量$\neq 0$。这由卡日丹对推出。如果不存在这样的对，那么每个对$(S, \frac1n)$都在某个表示上失效。把所有这些表示取正交和，就得到有几乎不变向量但没有非零固定向量$\neq 0$的表示。

::: check chk:kazh-pairs
1. 对于哪些$\varepsilon$，$(\{ 1 \}, \varepsilon)$是群$\mathbb{Z}/2$的卡日丹对？与@prop:kazh-finite比较。
2. 设$(S, \varepsilon)$是$G$的一个Kazhdan对。证明$\varepsilon \leq 2$若$G \neq 1$。
3. 一个群具有卡日丹对$(S, 1)$，其表示中有一个单位向量，每个$s \in S$至多把它移动$\frac{1}{10}$。这个向量到不变向量上的投影长度至少是多少？
:::
