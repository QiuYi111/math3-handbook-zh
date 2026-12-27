---
title: 局部引理
---

该引理给每个事件$A_i$一个权重$x_i$，取值在$[0, 1)$中，作为考虑其邻居后该事件概率的上界。Erdős 和 Lovász 证明了对称形式@erdoslovasz1975。下文的一般形式以及@cor:lll-symmetric中的常数$e$见@spencer1977。

## 一般引理

以下定理是**洛瓦斯局部引理**。

::: theorem thm:lll-general (洛瓦斯局部引理) {lean="none: the local lemma is not in Mathlib; the induction on conditional probabilities is long"}
设$A_1, \dots, A_n$为事件，其事件依赖图为$D$，并设$\Gamma(i)$为$i$在$D$中的邻居集合。假设有实数$x_1, \dots, x_n$属于$[0, 1)$，满足
$$ \mathbb{P}(A_i) \le x_i \prod_{j \in \Gamma(i)} (1 - x_j) \qquad \text{for each } i \in [n] . $$ {#eq:lll-general}
则（原文此处截断）
$$ \mathbb{P}\Big( \bigcap_{i=1}^{n} A_i^c \Big) \ge \prod_{i=1}^{n} (1 - x_i) > 0 . $$ {#eq:lll-product}
:::

::: proof
对$S \subseteq [n]$，记$C_S = \bigcap_{j \in S} A_j^c$，其中$C_\emptyset$为整个样本空间。我们对$s \ge 0$用归纳法证明两个命题。

(a) 对每个满足$|S| = s$的$S$，$\mathbb{P}(C_S) \ge \prod_{j \in S} (1 - x_j)$。

(b) 对每个满足$|S| = s$的$S$和每个$i \notin S$，$\mathbb{P}(A_i \mid C_S) \le x_i$。

$s = 0$时，(a) 即$1 \ge 1$，(b) 即$\mathbb{P}(A_i) \le x_i$，这由@eq:lll-general推出，因为每个因子$1 - x_j$至多等于 1。设$s \ge 1$，并假设 (a) 和 (b) 对所有更小的规模成立。

(a) 的证明。写出$S = \{j_1, \dots, j_s\}$和$S_t = \{j_1, \dots, j_{t-1}\}$。对集合$S_t$应用 (a)，可知每个$C_{S_t}$都有正概率。由乘法法则（@prop:cp-multiplication-rule）以及集合$S_t$的 (b) 可得，
$$ \mathbb{P}(C_S) = \prod_{t=1}^{s} \mathbb{P}\big( A_{j_t}^c \mid C_{S_t} \big) \ge \prod_{t=1}^{s} (1 - x_{j_t}) . $$

(b) 的证明。设$|S| = s$和$i \notin S$。将$S$分成$S_1 = S \cap \Gamma(i)$和$S_2 = S \setminus S_1$。当$j \in S_2$时，事件$A_j$不是$i$的邻接事件。因为@def:lll-dependency-graph，所以得到$\mathbb{P}(A_i \cap C_{S_2}) = \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$。若$S_1 = \emptyset$，则得到$\mathbb{P}(A_i \mid C_S) = \mathbb{P}(A_i) \le x_i$。设$S_1 = \{j_1, \dots, j_r\}$且$r \ge 1$。由 (a) 可知，对$S$和$S_2$，$C_S$与$C_{S_2}$都是正概率事件，并且$C_S \subseteq C_{S_2}$。所以
$$ \mathbb{P}(A_i \mid C_S) = \frac{\mathbb{P}(A_i \cap C_S)}{\mathbb{P}(C_S)} \le \frac{\mathbb{P}(A_i \cap C_{S_2})}{\mathbb{P}(C_S)} = \frac{\mathbb{P}(A_i)}{\mathbb{P}(C_S \mid C_{S_2})} . $$
由乘法法则，
$$ \mathbb{P}(C_S \mid C_{S_2}) = \prod_{t=1}^{r} \mathbb{P}\big( A_{j_t}^c \mid C_{S_2 \cup \{j_1, \dots, j_{t-1}\}} \big) \ge \prod_{t=1}^{r} (1 - x_{j_t}) , $$
对集合$S_2 \cup \{j_1, \dots, j_{t-1}\}$应用 (b)。这些集合的元素个数小于$s$，且不含$j_t$。取@eq:lll-general，则
$$ \mathbb{P}(A_i \mid C_S) \le \frac{x_i \prod_{j \in \Gamma(i)} (1 - x_j)}{\prod_{j \in S_1} (1 - x_j)} \le x_i , $$
因为集合关系满足$S_1 \subseteq \Gamma(i)$，其他因子也都至多为 1。

当$S = [n]$时，(a) 式就是@eq:lll-product。由于每个$x_i < 1$，这个乘积为正。
:::

界限@eq:lll-product通常随$n$呈指数级减小。所以，该引理证明了好的点存在，但随机试验可能需要尝试很多次才能找到一个。@sec:lll-moser-tardos给出了一种快速搜索方法。

::: example ex:lll-ring-weights (环的权重)
在@ex:lll-ring中，每个事件的概率为$1/8$，且有两个邻接事件。对所有$i$取$x_i = 1/3$，则
$$ x_i \prod_{j \in \Gamma(i)} (1 - x_j) = \frac{1}{3} \Big( \frac{2}{3} \Big)^2 = \frac{4}{27} \approx 0.148 \ge \frac{1}{8} , $$
由@thm:lll-general可得$\mathbb{P}(\text{no edge is monochromatic}) \ge (2/3)^8 \approx 0.039$。对$2^{24}$种染色进行精确计数，可得$(7^8 + 1)/2^{24} \approx 0.344$。
:::

## 对称引理

当所有事件都有相同的上界$p$，且次数至多为$d$时，取相等的权重可以得到一个简短的条件。

::: corollary cor:lll-symmetric (对称局部引理) {lean="none: rests on thm:lll-general"}
设$A_1, \dots, A_n$的依赖图是一个事件图，其中每个顶点的度至多为$d$。再对每个$i$设$\mathbb{P}(A_i) \le p$。若
$$ e \, p \, (d + 1) \le 1 , $$ {#eq:lll-symmetric}
然后 $\mathbb{P}\big( \bigcap_{i} A_i^c \big) > 0$。
:::

::: proof
若$d = 0$，取$x_i = p$，其至多为$1/e < 1$。@eq:lll-general中的乘积为空，条件成立。设$d \ge 1$，对所有$i$取$x_i = 1/(d + 1)$。由于对实数$t$有$1 + t \le e^t$，故有$(1 + 1/d)^d \le e$。所以
$$ x_i \prod_{j \in \Gamma(i)} (1 - x_j) \ge \frac{1}{d + 1} \Big( \frac{d}{d + 1} \Big)^d = \frac{1}{(d + 1) (1 + 1/d)^d} \ge \frac{1}{e (d + 1)} \ge p . $$
在两种情况下都适用@thm:lll-general。
:::

函数$x (1 - x)^d$在区间$[0, 1]$上于$x = 1/(d + 1)$处取得最大值$d^d / (d + 1)^{d + 1}$。所以在权重相等时，一般引理给出的结果略大于@eq:lll-symmetric：它只要求$p \le d^d / (d + 1)^{d + 1}$。在@ex:lll-ring中，$d = 2$且$p = 1/8$，所以不等式@eq:lll-symmetric不成立，因为$3e/8 \approx 1.02$。当$d^d/(d+1)^{d+1} = 4/27$时，条件成立，而这正是@ex:lll-ring-weights中的计算。

::: remark rem:lll-shearer (Shearer的界限)
J. B. Shearer 找到了最好的对称条件 [@shearer1985]。设$d \ge 2$。若一个事件依赖图的每个顶点的度至多为$d$，且每个事件的概率至多为$p$，并且
$$ p < \frac{(d - 1)^{d - 1}}{d^d} , $$
那么，以正概率，没有事件发生。对于更大的$p$，存在一些事件，它们的依赖图如此，并且其中至少有一个必然发生。当$d = 1$时，阈值是$1/2$：一个事件$A$及其补事件的概率各为$1/2$，且二者必有一个发生。
:::

由于$(1 + 1/(d - 1))^{d - 1} < e$，Shearer 的界大于$1/(ed)$，因此对$d \ge 2$，条件$e p d \le 1$就足够。当$d \to \infty$时，他的界是$(1 + o(1))/(ed)$。所以@eq:lll-symmetric中的常数$e$不能换成更小的常数。@fig:lll-region把各种条件与并界做了比较。

::: figure fig:lll-region {fig=d4-lll-region width=1}
对数尺度上$1 \le d \le 1000$的对称局部引理。阴影区域是$p \le 1/(e(d + 1))$（@cor:lll-symmetric）。实线是等权重下的一般引理的最优界$d^d/(d + 1)^{d + 1}$（@thm:lll-general）。虚线是$d \ge 2$时 Shearer 的界$(d - 1)^{d - 1}/d^d$（@rem:lll-shearer）。点线$p = 1/1000$是 1000 个事件的并界；当$d \le 366$时，阴影区域高于这条线。
:::

## 负相关

在有些应用中，事件与其非邻接事件并不独立，但避开非邻接事件后，它们发生的可能性会降低。@thm:lll-general的证明只有一处用到了独立性，即等式$\mathbb{P}(A_i \cap C_{S_2}) = \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$。在那里，不等式$\le$就足够了，由此得到下面的形式 [@erdosspencer1991]。

::: proposition prop:lll-lopsided (倾斜的局部引理) {lean="none: rests on the proof of thm:lll-general"}
设$A_1, \dots, A_n$为事件，$D$是$[n]$上的图，其邻接集合为$\Gamma(i)$。假设
$$ \mathbb{P}\Big( A_i \;\Big|\; \bigcap_{j \in S} A_j^c \Big) \le \mathbb{P}(A_i) $$
对每个$i$和每个$S \subseteq [n] \setminus (\Gamma(i) \cup \{i\})$，当$\mathbb{P}\big( \bigcap_{j \in S} A_j^c \big) > 0$时，都有如下关系。若$[0, 1)$中的$x_1, \dots, x_n$满足@eq:lll-general，则@eq:lll-product成立。
:::

::: proof
重复@thm:lll-general的证明。在 (b) 的证明中，当$S = S_2$时，这个假设给出$\mathbb{P}(A_i \cap C_{S_2}) \le \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$，其余部分相同。
:::

对随机排列，@sec:lll-beyond使用了这一形式。

::: check chk:lll-statement
1. 有一百个事件，每个的概率为$1/40$，每个至多依赖于其他 8 个事件。并界能否表明，以正概率没有事件发生？@cor:lll-symmetric能表明吗？
2. 在@thm:lll-general的证明中，哪里用到了每个$x_i$都小于 1？
3. 找出两个事件$A$和$B$，它们的依赖图只有一条边，$\mathbb{P}(A) = \mathbb{P}(B) = 0.3$且$\mathbb{P}(A^c \cap B^c) = 0.4$。再与最佳等权重下@thm:lll-general的界比较。
:::
