---
title: 答案与解法
---

## 自测

::: answer chk:ftgt-group
1. 分裂域是$\mathbb{Q}(i)$，且$\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1) = \{1, \kappa\} \cong \mathbb{Z}/2$，其中复共轭$\kappa$交换$i$和$-i$。在$\mathbb{R}$上，分裂域是$\mathbb{C}$，群仍是$\{1, \kappa\}$，阶为2。
2. 复共轭把$\zeta$映到$\bar\zeta = \zeta^{-1} = \zeta^6$，所以它就是$\sigma_6$。它的阶是2，因为$6^2 = 36 \equiv 1 \pmod 7$。
3. 群 $V_4$ 在四个根上具有两个轨道 $\{\pm\sqrt 2\}$ 和 $\{\pm\sqrt 3\}$。它不是传递的，因此由第2部分可知，该多项式是可约的。
:::

::: answer chk:ftgt-fixed
1. 因为$\sqrt 6 = \sqrt 2\sqrt 3$，$\sigma\tau(a) = c_0 - c_1\sqrt 2 - c_2\sqrt 3 + c_3\sqrt 6$。这等于$a$当且仅当$c_1 = c_2 = 0$。所以不变域是$\mathbb{Q}(\sqrt 6)$。
2. $\zeta + \sigma_6(\zeta) = \zeta + \zeta^{-1} = 2\cos(2\pi/7)$。由@thm:ftgt-artin，$[L : L^H] = 2$，所以$[L^H : \mathbb{Q}] = 6/2 = 3$。
3. 对于$k = 0$和$k = 1$，这一关系给出$c_1 + c_2 = 0$和$2c_1 + 3c_2 = 0$。行列式为$3 - 2 = 1 \neq 0$，所以$c_1 = c_2 = 0$。
:::

::: answer chk:ftgt-galois
1. 是的。它是$(x^2 - 2)(x^2 + 1)$的分裂域，它的四个根$\pm\sqrt 2$和$\pm i$互不相同。
2. 设$a = \sqrt 2 + \sqrt 3 + \sqrt 6$。那么$\sigma(a) = -\sqrt 2 + \sqrt 3 - \sqrt 6$，并且$a - \sigma(a) = 2\sqrt 2 + 2\sqrt 6 \neq 0$。有理数在自同构下不变，所以$a \notin \mathbb{Q} = L^G$。
3. $\omega\theta$ 在 $S_3$ 作用下的轨道是 $\{\theta, \omega\theta, \omega^2\theta\}$，即 $x^3 - 2$ 的三个根。因此它的最小多项式是 $(x - \theta)(x - \omega\theta)(x - \omega^2\theta) = x^3 - 2$。
:::

::: answer chk:ftgt-fundamental
1. $S_3$有六个子群，所以有六个中间域，其中包括$K$和$L$。正规子群是$\{1\}$、$A_3$和$S_3$，所以其中有三个域在$K$上是伽罗瓦的：$L$、由$A_3$所固定的二次域，以及$K$。
2. $\lvert\operatorname{Gal}(L/E)\rvert = [L : E] = 12/3 = 4$.
3. $\mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}$和$\mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}$。由$\tau$和$\sigma\tau$生成的子群是整个$V_4$，所以$\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6) = L^{V_4} = \mathbb{Q}$。交集$\langle\tau\rangle \cap \langle\sigma\tau\rangle$是$\{1\}$，所以复合域是$L$。
:::

::: answer chk:ftgt-worked
1. 轨道是$\{\sqrt 2 + \sqrt 3, -\sqrt 2 + \sqrt 3\}$，和为$2\sqrt 3$。它生成$\mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}$。
2. $\theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta$，且$(-\omega^2\theta)^3 = -\omega^6\theta^3 = -2$。所以它是$x^3 + 2$的一个根。
3. $\sqrt{-7} = 2\eta + 1$，其中$\eta = \zeta + \zeta^2 + \zeta^4$，所以它被$\{1, \sigma_2, \sigma_4\}$固定。数$\cos(2\pi/7) = (\zeta + \zeta^6)/2$被$\{1, \sigma_6\}$固定。
:::

::: answer chk:ftgt-x4-minus-2
1. $\sigma^3\tau$把$\delta \mapsto \sigma^3(\delta) = -i\delta$映到$i \mapsto -i$。所以$\sigma^3\tau((1 - i)\delta) = (1 + i)(-i\delta) = (1 - i)\delta$。它的极小多项式是$x^4 + 8$，因为$((1 - i)\delta)^4 = (-2i)^2 \cdot 2 = -8$。
2. $\mathbb{Q}(\sqrt 2)$属于$\langle\sigma^2, \tau\rangle$。它的二阶子群是$\langle\sigma^2\rangle$、$\langle\tau\rangle$和$\langle\sigma^2\tau\rangle$，对应的域是$\mathbb{Q}(\sqrt 2, i)$、$\mathbb{Q}(\delta)$和$\mathbb{Q}(i\delta)$。
3. 它的子群$\langle\sigma^2\tau\rangle$不是正规子群。具体地，$\sigma(i\delta) = i \cdot i\delta = -\delta$，所以$\sigma$把$\mathbb{Q}(i\delta)$映到实数域$\mathbb{Q}(\delta)$，而后者不包含$i\delta$。
:::

::: answer chk:ftgt-consequences
1. $[L^P : \mathbb{R}] = [G : P] = 2^km/2^k = m$，且 $m$是奇数。
2. 不能。数$c = 2\cos(2\pi/7)$的极小多项式是$x^3 + x^2 - 2x - 1$（@exr:ftgt-zeta7-real）。它的分裂域是$\mathbb{Q}(c)$，即阿贝尔群$\operatorname{Gal}(\mathbb{Q}(\zeta_7)/\mathbb{Q})$的正规子群的不动域。它的次数是3，不是2的幂。
3. 取$L = \mathbb{Q}(\sqrt 2)$和$F = \mathbb{Q}(i)$。那么$L \cap F \subseteq \mathbb{R} \cap \mathbb{Q}(i) = \mathbb{Q}$，所以$[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)] = [L : \mathbb{Q}] = 2$。
:::

## 习题

::: solution exr:ftgt-x2-minus-3
在$\mathbb{Q}$上，分裂域是$\mathbb{Q}(\sqrt 3)$，次数为2，群是$\mathbb{Z}/2$，由$\sqrt 3 \mapsto -\sqrt 3$生成，它交换两个根。在$\mathbb{Q}(\sqrt 3)$上，多项式分裂，所以群是平凡群，它固定两个根。在$\mathbb{Q}(\sqrt 2)$上，多项式不可约，因为由@prop:ftgt-v4可知$\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$。所以群是$\mathbb{Z}/2$，它交换两个根，和在$\mathbb{Q}$上一样。
:::

::: solution exr:ftgt-galois-or-not
- 由@prop:ftgt-v4，$\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$是$(x^2 - 2)(x^2 - 3)$的分裂域。它是伽罗瓦的。
- $\mathbb{Q}(\sqrt[3]{5})$是实数域，而$x^3 - 5$的另两个根不是。它不是正规扩张，所以不是伽罗瓦的。
- $E = \mathbb{Q}(i, \sqrt[3]{2})$的次数为6，因为$\mathbb{Q}(\sqrt[3]{2})$是次数为3的实扩张，而$i$不是实数。如果$E$包含$\omega\sqrt[3]{2}$，它也会包含$\omega$和$2\omega + 1 = i\sqrt 3$，从而也包含$\sqrt 3$。那么$E \supseteq \mathbb{Q}(\sqrt[3]{2}, \omega, i)$的次数为12，因为由@prop:ftgt-s3的列表知$i \notin \mathbb{Q}(\sqrt[3]{2}, \omega)$。因此$E$不是正规扩张，也不是Galois扩张。
- $\mathbb{Q}(e^{2\pi i/5})$是$x^5 - 1$的分裂域，其根互不相同。伽罗瓦。
- $\mathbb{F}_9$是$x^9 - x$在$\mathbb{F}_3$上的分裂域，其根互不相同。它是Galois扩张，伽罗瓦群$\mathbb{Z}/2$由弗罗贝尼乌斯映射生成。
:::

::: solution exr:ftgt-fourth-root-2
一个自同构把$\delta$映到实域$\mathbb{Q}(\delta)$中$x^4 - 2$的一个根，即映到$\pm\delta$。两种选择都给出自同构，因此$\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q}) = \{1, \varepsilon\}$，其中$\varepsilon(\delta) = -\delta$。不变域包含$\delta^2 = \sqrt 2$。由@thm:ftgt-artin知，它在$\mathbb{Q}(\delta)$中的指数为2，因此在$\mathbb{Q}$上的次数为2，并且它就是$\mathbb{Q}(\sqrt 2)$。

四个条件均不成立。（a）和（b）：扩张不是正规的，因为缺少$i\delta$，所以它不是任何多项式的分裂域。（c）：群的阶是$2 \neq 4$。（d）：不变域是$\mathbb{Q}(\sqrt 2) \neq \mathbb{Q}$。
:::

::: solution exr:ftgt-orbit-v4
四个自同构将$\sqrt 2 + \sqrt 6$映射到$\sqrt 2 + \sqrt 6$、$-\sqrt 2 - \sqrt 6$、$\sqrt 2 - \sqrt 6$和$-\sqrt 2 + \sqrt 6$，因为$\sigma$和$\tau$都改变$\sqrt 6$的符号。这些是四个不同的数。由@prop:ftgt-orbit-minpoly可知，最小多项式是
$$ \bigl(x^2 - (\sqrt 2 + \sqrt 6)^2\bigr)\bigl(x^2 - (\sqrt 2 - \sqrt 6)^2\bigr) = (x^2 - 8 - 4\sqrt 3)(x^2 - 8 + 4\sqrt 3) = (x^2 - 8)^2 - 48 = x^4 - 16x^2 + 16 . $$
它次数为4，所以$\sqrt 2 + \sqrt 6$生成$L$。元素$\sqrt 2\sqrt 3 = \sqrt 6$被$1$和$\sigma\tau$固定，被$\sigma$和$\tau$移动。
:::

::: solution exr:ftgt-zeta7-real
复共轭把$\zeta$映到$\bar\zeta = \zeta^{-1} = \zeta^6$，所以它是$\sigma_6$，并且固定$c = \zeta + \zeta^6$。在$\sigma_a$作用下，$c \mapsto \zeta^a + \zeta^{-a} = 2\cos(2\pi a/7)$。对于$a = 1, \dots, 6$，这给出三个不同的值$c_k = \zeta^k + \zeta^{-k}$、$k = 1, 2, 3$，即命题中所述的轨道。由@prop:ftgt-orbit-minpoly知$c$的次数为3，这等于$\langle\sigma_6\rangle$的指数。所以$\mathbb{Q}(c) = L^{\langle\sigma_6\rangle}$。

轨道中各元素之和是$\zeta + \dots + \zeta^6 = -1$。三对元素的乘积是
$$ c_1c_2 = \zeta + \zeta^3 + \zeta^4 + \zeta^6, \quad c_1c_3 = \zeta^2 + \zeta^3 + \zeta^4 + \zeta^5, \quad c_2c_3 = \zeta + \zeta^2 + \zeta^5 + \zeta^6 , $$
这些乘积之和为$2(\zeta + \dots + \zeta^6) = -2$。三者的积为$c_1c_2c_3 = (\zeta + \zeta^3 + \zeta^4 + \zeta^6)(\zeta^3 + \zeta^4) = 2 + (\zeta + \dots + \zeta^6) = 1$。因此最小多项式是
$$ x^3 + x^2 - 2x - 1 . $$
:::

::: solution exr:ftgt-three-quadratics
由@ex:ftgt-compositum知，$L = \mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)$的次数为8，$G = \operatorname{Gal}(L/\mathbb{Q})$的阶为8。每个自同构把$\sqrt 2$、$\sqrt 3$、$\sqrt 5$各自映为自身或自身的相反数，这三个符号决定该自同构。因此，$G$是由8种符号变化构成的群，且$G \cong (\mathbb{Z}/2)^3$。

把$G$看作向量空间$\mathbb{F}_2^3$。指数为2的子群是某个满射同态$G \to \mathbb{Z}/2$的核，而这些同态就是$\mathbb{F}_2^3$上的7个非零线性形式。因此，指数为2的子群有7个，$L$有7个二次子域。当$d = 2, 3, 5, 6, 10, 15, 30$时，$\sqrt d$是$\sqrt 2$、$\sqrt 3$、$\sqrt 5$的乘积，所以它们都在$L$中。这些$d$中任意两个的商都不是平方数，所以七个域$\mathbb{Q}(\sqrt d)$互不相同，且它们就是全部二次子域。

测验`TestExerciseThreeQuadratics`给出`Correspondence`的根$\pm\sqrt 2, \pm\sqrt 3, \pm\sqrt 5$以及三种符号变化。它找到16个子群：1个1阶子群，7个2阶子群，7个4阶子群和1个8阶子群。对于7个4阶子群，它找出最小多项式为$x^2 + bx + c$的生成元。$b^2 - 4c$的无平方因子部分恰好是2、3、5、6、10、15和30。
:::

::: solution exr:ftgt-zeta8
$\zeta$ 是 $x^4 + 1$ 的一个根，它在 $\mathbb{Q}$ 上不可约，因此 $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$。如同在 @ex:ftgt-zeta7 中，这些自同构是 $\sigma_a \colon \zeta \mapsto \zeta^a$（对于 $a = 1, 3, 5, 7$），并且 $\sigma_a \mapsto a$ 是到 $(\mathbb{Z}/8)^\times$ 上的同构。由于当 $a$ 为奇数时 $a^2 \equiv 1 \pmod 8$，每个元素的阶至多为 2，并且该群是克莱因四元群。它的 2 阶子群是 $\langle\sigma_3\rangle$，$\langle\sigma_5\rangle$ 和 $\langle\sigma_7\rangle$。

- $\sigma_7$是复共轭。$\zeta$的轨道和是$\zeta + \zeta^7 = 2\cos(\pi/4) = \sqrt 2$。不变域是$\mathbb{Q}(\sqrt 2)$。
- $\sigma_3$：$\zeta$的轨道和是$\zeta + \zeta^3 = e^{i\pi/4} + e^{3i\pi/4} = i\sqrt 2$。不变域是$\mathbb{Q}(\sqrt{-2})$。
- $\sigma_5$把$\zeta$映到$\zeta^5 = -\zeta$，因此$\zeta$的轨道和为0，不生成任何元素。下一个幂次可行：$\sigma_5(\zeta^2) = \zeta^{10} = \zeta^2 = i$，所以$\zeta^2$的轨道是$\{i\}$，其轨道和为$i$。不变域是$\mathbb{Q}(i)$。

每个生成元共有两个共轭，即$\pm$生成元自身，因此每个域的次数为2，等于其子群的指数。
:::

::: solution exr:ftgt-x4-minus-5-over-i
令$\beta = \sqrt[4]{5}$为实数且$L = \mathbb{Q}(\beta, i)$，即$x^4 - 5$的分裂域。如@sec:ftgt-x4-minus-2中对$x^4 - 2$那样，由5处的艾森斯坦判别法，$[\mathbb{Q}(\beta) : \mathbb{Q}] = 4$，且$i \notin \mathbb{Q}(\beta) \subset \mathbb{R}$，所以$[L : \mathbb{Q}] = 8$和$[L : \mathbb{Q}(i)] = 4$。全部八种选择$\beta \mapsto i^k\beta$、$i \mapsto \pm i$都给出自同构。那些在$\mathbb{Q}(i)$上固定的自同构固定$i$，所以它们是$\sigma \colon \beta \mapsto i\beta$的幂，即$i \mapsto i$，其阶为4。所以$\operatorname{Gal}(L/\mathbb{Q}(i)) = \langle\sigma\rangle \cong \mathbb{Z}/4$。

4阶循环群有一个2阶子群，这里是$\langle\sigma^2\rangle$，满足$\sigma^2(\beta) = -\beta$。它固定$\beta^2 = \sqrt 5$；又因为$\sqrt 5 \notin \mathbb{Q}(i)$，它的不变域是$\mathbb{Q}(i, \sqrt 5)$。介于$\mathbb{Q}(i)$与$L$之间的域是$\mathbb{Q}(i)$、$\mathbb{Q}(i, \sqrt 5)$和$L$。
:::

::: solution exr:ftgt-cyclic-four
循环群$\mathbb{Z}/4$恰好有三个子群：$\{0\}$、$\{0, 2\}$和它本身。由@thm:ftgt-fundamental知，$K$与$L$之间恰有一个域，即$\{0, 2\}$的不变域。该群是阿贝尔群，所以这个子群是正规的，该域在$K$上是伽罗瓦扩张。

对于$\zeta = e^{2\pi i/5}$，群是$(\mathbb{Z}/5)^\times$，这是由2生成的4阶循环群：2的各次幂为$2, 4, 3, 1$。它的2阶子群是$\{1, 4\}$，由复共轭生成。轨道和$\eta = \zeta + \zeta^4$和$\eta' = \zeta^2 + \zeta^3$满足$\eta + \eta' = -1$和$\eta\eta' = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1$。所以它们是$x^2 + x - 1$和$\eta = (-1 + \sqrt 5)/2$的根，域是$\mathbb{Q}(\sqrt 5)$。
:::

::: solution exr:ftgt-a4-fields
$A_4$的子群如下。有$\{1\}$和$A_4$，以及三个2阶子群，分别由$(1\,2)(3\,4)$、$(1\,3)(2\,4)$和$(1\,4)(2\,3)$生成。有四个3阶子群，由3-循环生成。还有4阶克莱因群$V$，由单位元和三个双换位组成。4阶子群没有3阶元素，所以它是$V$。不存在6阶子群。6阶子群若存在，其指数为2，因此会包含每个元素的平方。每个3-循环都是某元素的平方，因为$(a\,b\,c) = (a\,c\,b)^2$，所以它也会包含全部八个3-循环，这太多了。

由@thm:ftgt-fundamental得$[L^H : K] = [A_4 : H]$。因此有：$L$，次数为12；三个次数为6的域；四个次数为4的域；一个次数为3的域，其不变群为$V$；以及$K$。共计十个域，且没有次数为2的域，因为不存在指数为2的子群。

正规子群是$\{1\}$、$V$和$A_4$。用$(1\,2\,3)$作共轭会置换三个双换位，所以2阶子群不是正规的。3阶子群是四个Sylow 3-子群，由第二Sylow定理（A3，@thm:syl-second）知它们彼此共轭，所以不是正规的。因此，在$K$上伽罗瓦的域是$L$、$L^V$和$K$。域$L^V$的伽罗瓦群是$A_4/V \cong \mathbb{Z}/3$。
:::

::: solution exr:ftgt-sylow-subfield
设$G = \operatorname{Gal}(L/K)$，其阶为$2^km$。由@thm:syl-first知，它有一个$2^k$阶子群$P$。由@thm:ftgt-fundamental知，其不变域$E = L^P$满足$[E : K] = [G : P] = m$。

对于 $S_4$，群的阶为 $24 = 2^3 \cdot 3$，$E$ 的次数为 3。它是一个 8 阶二面体群的不动域，例如可取 $P = \langle(1\,2\,3\,4), (1\,3)\rangle$。这个群的元素是 $1$、$(1\,2\,3\,4)$、$(1\,3)(2\,4)$、$(1\,4\,3\,2)$、$(1\,3)$、$(2\,4)$、$(1\,2)(3\,4)$ 和 $(1\,4)(2\,3)$。用 $(1\,2)$ 作共轭，把 $(1\,3)$ 送到 $(2\,3)$，而后者不属于 $P$。所以 $P$ 不是正规子群，$E$ 也就不是 $K$ 上的伽罗瓦扩张。
:::

::: solution exr:ftgt-lean-card-aut
```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  rw [IsGalois.card_aut_eq_finrank, h]
```
`IsGalois.card_aut_eq_finrank`说明，伽罗瓦扩张的自同构个数等于其次数，即@thm:ftgt-galois-equiv的条件（c）。改写后的目标是`Module.finrank K L = 6`，这正是`h`的假设。
:::

::: solution exr:ftgt-dedekind-embeddings
1. 每个$\sigma_i$限制为一个特征$L^\times \to M^\times$，因为它是乘法的，并且把非零元素映为非零元素。不同的同态在某些$a \neq 0$处取值不同，因为它们都把0映为0，所以这些特征互不相同。如果对所有$a \in L$均有$\sum c_i\sigma_i(a) = 0$，那么用$G = L^\times$乘@thm:ftgt-dedekind得到$c_i = 0$。
2. 设$m = [L : K]$，以$w_1, \dots, w_m$为基，并假设$n > m$。这$m$个方程$\sum_{i=1}^n \sigma_i(w_j)x_i = 0$关于$n$个未知量有一个解$x \in M^n$，满足$x \neq 0$。记$\tau$为$\sigma_i$在$K$上的公共限制。对于$a = \sum_j b_jw_j$，其中$b_j \in K$，
$$ \sum_i x_i\sigma_i(a) = \sum_j \tau(b_j)\sum_i x_i\sigma_i(w_j) = 0 . $$
这是一个非平凡关系，而第1部分已排除了它。所以$n \leq m$。
:::

::: solution exr:ftgt-rational-functions
代换$t \mapsto 1 - t$和$t \mapsto 1/t$生成$H$，所以只要它们都固定$j$就够了。在$t \mapsto 1 - t$作用下，$t^2 - t + 1 \mapsto (1 - t)^2 - (1 - t) + 1 = t^2 - t + 1$成立，并且在$t^2(t - 1)^2 \mapsto (1 - t)^2t^2$作用下也成立。所以$j$被固定。在$t \mapsto 1/t$作用下，分子变为$(t^2 - t + 1)^3/t^6$，分母变为$(1 - t)^2/t^4$。它们的商又是$j$。

所以$k(j) \subseteq L^H$。由@thm:ftgt-artin知$[L : L^H] = 6$，所以$[L : k(j)] \geq 6$。另一方面，$t$是如下多项式的根：
$$ P(X) = (X^2 - X + 1)^3 - jX^2(X - 1)^2 \in k(j)[X] . $$
第一项的次数为6，第二项的次数为4，所以$P$是次数为6的首一多项式。由于$L = k(j)(t)$，有$[L : k(j)] \leq 6$。因此$[L : k(j)] = 6 = [L : L^H]$，由塔律得到$L^H = k(j)$。
:::

::: solution exr:ftgt-normal-closure-core
$M$是$L$的生成元的各个互异最小多项式的乘积在$K$上的分裂域，而这些最小多项式都是可分离的。因此$M/K$是伽罗瓦扩张。

1. 设$N$为域$\sigma(L)$和$\sigma \in G$的复合域。则$L \subseteq N \subseteq M$。对$\tau \in G$，$\tau$把每个$\sigma(L)$映成$\tau\sigma(L)$，也就是其中另一个域，所以$\tau(N) = N$。由@prop:ftgt-conjugate-fields得$\tau\operatorname{Gal}(M/N)\tau^{-1} = \operatorname{Gal}(M/\tau(N)) = \operatorname{Gal}(M/N)$。所以$\operatorname{Gal}(M/N)$是正规的，由@thm:ftgt-fundamental的第3部分知$N/K$是伽罗瓦扩张。特别地，$N/K$是正规的。由正规闭包的定义（@def:sepn-normal-closure），在$L$与$M$之间没有关于$K$正规的真中间域。所以$N = M$。
2. 由@prop:ftgt-conjugate-fields得$\operatorname{Gal}(M/\sigma(L)) = \sigma H\sigma^{-1}$。一个自同构固定复合域$N$当且仅当它固定每个$\sigma(L)$。所以$\bigcap_\sigma \sigma H\sigma^{-1} = \operatorname{Gal}(M/N) = \operatorname{Gal}(M/M) = \{1\}$。
3. $M = \mathbb{Q}(\theta, \omega)$，其中$\theta = \sqrt[3]{2}$，而域$\sigma(L)$分别是$\mathbb{Q}(\theta)$、$\mathbb{Q}(\omega\theta)$和$\mathbb{Q}(\omega^2\theta)$。它们的复合域包含$\theta$和$\omega = \omega\theta/\theta$，所以它就是$M$。子群$H = \langle\kappa\rangle$的共轭子群为$\langle\kappa\rangle$、$\langle\rho\kappa\rangle$和$\langle\rho^2\kappa\rangle$，它们的交为$\{1\}$。
:::

::: solution exr:ftgt-finitely-many-fields
1. 设$M$是$L/K$的正规闭包。如@exr:ftgt-normal-closure-core中那样，$M/K$是伽罗瓦扩张。$L/K$的每个中间域都是$M/K$的中间域。由@thm:ftgt-fundamental知，这些中间域与有限群$\operatorname{Gal}(M/K)$的子群一一对应，因此只有有限多个。
2. 假设$V = V_1 \cup \dots \cup V_r$，其中$V_i$是真子空间，且$r$尽可能小。则$r \geq 2$。由$r$的最小性，存在$u \in V_1$，它不在任何其他$V_i$中。取$v \notin V_1$。域中的向量$v + cu$（$c$）有无穷多个，并且都不在$V_1$中，否则就有$v \in V_1$。所以其中有两个，即$v + cu$和$v + c'u$，满足$c \neq c'$，它们落在同一个$V_i$中，其中$i \geq 2$。它们的差$(c - c')u$属于$V_i$，所以$u \in V_i$，矛盾。
3. 中间域$E \neq L$是$L$的真$K$-子空间，由第1部分知它们只有有限多个。由第2部分，存在某个$\alpha \in L$不在其中任何一个里。那么$K(\alpha)$是一个中间域，且不在这些中间域之中，所以$K(\alpha) = L$。
:::

::: solution exr:ftgt-galois1846
1. 设$\sigma \in \operatorname{Gal}(f)$，并设$\pi = \pi_\sigma$。若$P(\alpha_1, \dots, \alpha_n) = 0$，则作用$\sigma$。它固定$P$的系数，所以$0 = \sigma(P(\alpha_1, \dots, \alpha_n)) = P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$。因此$\pi$是可容许的。

反过来，设$\pi$可容许。$L = K(\alpha_1, \dots, \alpha_n)$中的每个元素都形如$Q(\alpha_1, \dots, \alpha_n)$，其中$Q$是$K$上的某个多项式，因为$\alpha_i$是代数元。定义$\sigma(Q(\alpha_1, \dots, \alpha_n)) = Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$。若$Q(\alpha) = Q'(\alpha)$，则$P = Q - Q'$是一个关系式，所以$Q(\alpha_\pi) = Q'(\alpha_\pi)$，从而$\sigma$是良定义的。它保持加法与乘法，且固定$K$，所以它是$L \to L$上的域同态$K$。它是单射，且$L$在$K$上是有限维的，所以它是满射。因此$\sigma \in \operatorname{Gal}(f)$，其中$\sigma(\alpha_i) = \alpha_{\pi(i)}$，即$\pi = \pi_\sigma$。
2. 设$a = Q(\alpha_1, \dots, \alpha_n)$，并设对每个可容许的$\pi$都有$Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = a$。由第1部分，对每个$\sigma \in G = \operatorname{Gal}(f)$都有$\sigma(a) = a$。由于$L$是可分的$f$的分裂域，@thm:ftgt-galois-equiv的条件(d)给出$L^G = K$，所以$a \in K$。
:::

::: solution exr:ftgt-artin1944
每个$h' \in H$会置换因子$x - h(\gamma)$，因为$h'h$随着$h$的变化而遍历$H$。所以$h'$保持$g_H$的系数不变，且由这些系数在$K$上生成的域$F$包含于$L^H$。元素$\gamma$是$g_H \in F[x]$的根，次数为$\lvert H\rvert$，且满足$L = F(\gamma)$。因此$[L : F] \leq \lvert H\rvert = [L : L^H]$由@thm:ftgt-artin得出。由于$F \subseteq L^H$，塔律给出$F = L^H$。

由@thm:ftgt-fundamental，每个中间域$E$都形如$L^H$，其中$H = \operatorname{Gal}(L/E)$，所以它由$g_H$的系数生成。$\sigma(\gamma)$（$\sigma \in G$）互不相同，因为$\gamma$生成$L$。由@prop:ftgt-orbit-minpoly得$m_\gamma = \prod_{\sigma \in G}(x - \sigma(\gamma))$，而$g_H$是其中某些$n = [L : K]$线性因子的乘积。这样的乘积有$2^n$个，不同的域对应不同的$g_H$。所以中间域至多有$2^n$个。
:::
