---
title: $\mathbb{R}^n$中的点列
---

$\mathbb{R}^n$中点的序列$(\mathbf{x}_k)$对每个$k \ge 1$给出一个点$\mathbf{x}_k$。每个点有$n$个坐标，所以这个序列就是$n$个数列并排在一起。我们记作$\mathbf{x}_k = (x_{k,1}, \dots, x_{k,n})$。极限的定义与N1相同，只是用范数代替绝对值。

::: definition def:top-sequence-limit ($\mathbb{R}^n$中序列的极限)
$\mathbb{R}^n$中点的序列$(\mathbf{x}_k)$收敛于$\mathbf{a} \in \mathbb{R}^n$，记作$\mathbf{x}_k \to \mathbf{a}$，如果对每个$\varepsilon > 0$，都存在一个$N$，使得对所有$k \ge N$都有$\lVert \mathbf{x}_k - \mathbf{a} \rVert < \varepsilon$。
:::

::: lean def:top-sequence-limit
:::

换句话说，距离$\lVert \mathbf{x}_k - \mathbf{a} \rVert$趋于0，且这些点最终位于每个球$B(\mathbf{a}, \varepsilon)$内。N1的证明（@thm:limit-unique）表明极限是唯一的：若有两个极限$\mathbf{a}$和$\mathbf{b}$，则$\lVert \mathbf{a} - \mathbf{b} \rVert \le \lVert \mathbf{a} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{b} \rVert \to 0$。由@thm:norms-equivalent可知，最大范数或1-范数给出相同的收敛序列和相同的极限。

::: proposition prop:coordinatewise-convergence (按坐标收敛)
$\mathbb{R}^n$中的序列$(\mathbf{x}_k)$收敛于$\mathbf{a}$，当且仅当对每个坐标$i = 1, \dots, n$都有$x_{k,i} \to a_i$。
:::

::: proof
对每个$i$，由@eq:rn-coordinate-bound得$|x_{k,i} - a_i| \le \lVert \mathbf{x}_k - \mathbf{a} \rVert$。所以如果$\mathbf{x}_k \to \mathbf{a}$，由夹逼定理（@thm:squeeze），每个坐标都收敛。反之，欧几里得范数不超过1-范数（@eq:rn-norm-inequalities），所以
$$ \lVert \mathbf{x}_k - \mathbf{a} \rVert \le |x_{k,1} - a_1| + \dots + |x_{k,n} - a_n| . $$
如果每个坐标都收敛，则右边是$n$个趋于0的序列之和，因此趋于0，由夹逼定理得$\mathbf{x}_k \to \mathbf{a}$。
:::

::: lean prop:coordinatewise-convergence
:::

::: example ex:top-sequence-limits ($\mathbb{R}^3$中的极限)
序列$\mathbf{x}_k = \big( 1/k, \ k/(k + 1), \ 2^{-k} \big)$收敛于$(0, 1, 0)$，因为三个坐标分别收敛到0、1和0。序列$\mathbf{y}_k = \big( 1/k, (-1)^k \big)$在$\mathbb{R}^2$中发散：其第二个坐标没有极限。它的点在靠近$(0, 1)$和靠近$(0, -1)$的两个区域之间跳跃。
:::

当@prop:coordinatewise-convergence成立时，极限的N1规则适用（@thm:limit-algebra）。若$\mathbf{x}_k \to \mathbf{a}$，则$\mathbf{y}_k \to \mathbf{b}$和$c_k \to c$在$\mathbb{R}$中成立，于是$\mathbf{x}_k + \mathbf{y}_k \to \mathbf{a} + \mathbf{b}$、$c_k \mathbf{x}_k \to c\mathbf{a}$和$\mathbf{x}_k \cdot \mathbf{y}_k \to \mathbf{a} \cdot \mathbf{b}$成立。这些序列的每一坐标都是数列收敛序列的和或积。

## 闭集与极限

闭集有一个序列检验法，实际应用中这是最常用的一种。

::: proposition prop:top-closed-sequences (闭集包含其极限点)
设 $A \subseteq \mathbb{R}^n$。

1. 点$\mathbf{a}$属于闭包$\overline{A}$，当且仅当$\mathbf{a}$是$A$中某个点列的极限。
2. 集合$A$是闭集当且仅当$A$中每一收敛序列的极限点都在$A$中。
:::

::: proof
1. 若$\mathbf{a} \in \overline{A}$，则每个球$B(\mathbf{a}, 1/k)$都含有$A$中的点$\mathbf{x}_k$，且$\lVert \mathbf{x}_k - \mathbf{a} \rVert < 1/k$，因此$\mathbf{x}_k \to \mathbf{a}$。反之，若$\mathbf{x}_k \to \mathbf{a}$满足$\mathbf{x}_k \in A$，则对充分大的$k$，每个球$B(\mathbf{a}, r)$都含有对应的点$\mathbf{x}_k$，因此与$A$相交，从而$\mathbf{a} \in \overline{A}$。
2. 由第一部分可知，$A$中收敛序列的极限点是$\overline{A}$中的点。这些点全部位于$A$中，当且仅当$\overline{A} \subseteq A$成立，即当$A = \overline{A}$成立。由@prop:top-interior-closure可知，这意味着$A$是闭集。
:::

::: lean prop:top-closed-sequences
:::

例如，单位球面$\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$是闭集。若$\lVert \mathbf{x}_k \rVert = 1$且$\mathbf{x}_k \to \mathbf{a}$，则由反三角不等式（@exr:rn-reverse-triangle）得$\lVert \mathbf{x}_k \rVert \to \lVert \mathbf{a} \rVert$，所以$\lVert \mathbf{a} \rVert = 1$。同样，每个集合$\{\mathbf{x} : \mathbf{a} \cdot \mathbf{x} = b\}$都是闭集，因此超平面是闭集。集合$\{(x, y) : 0 < x \le 1\}$不是闭集：点$(1/k, 0)$在其内，但其极限点$(0, 0)$不在其中。

## 柯西序列

$\mathbb{R}^n$中的序列$(\mathbf{x}_k)$是[柯西序列]{.idx}，如果对每个$\varepsilon > 0$，都存在一个$N$，使得对所有$k, l \ge N$都有$\lVert \mathbf{x}_k - \mathbf{x}_l \rVert < \varepsilon$。这个定义没有指明极限，这正是它的用处：我们只用序列的项就能检验它。

::: proposition prop:top-cauchy-complete (柯西序列收敛)
$\mathbb{R}^n$中的每一个柯西序列都收敛。
:::

::: proof
由@eq:rn-coordinate-bound得$|x_{k,i} - x_{l,i}| \le \lVert \mathbf{x}_k - \mathbf{x}_l \rVert$，所以每个坐标序列$(x_{k,i})_k$都是数列中的柯西序列。由N1中的柯西准则（@thm:cauchy-criterion），它收敛于某个$a_i$。由@prop:coordinatewise-convergence得$\mathbf{x}_k \to (a_1, \dots, a_n)$。
:::

::: lean prop:top-cauchy-complete
:::

第八章利用这个命题将映射的逆表示为一串近似值的极限，而无需预先知道该极限。

::: check chk:top-sequences
1. 求$\mathbf{x}_k = \big( (k + 1)/(2k), \ (1 - 1/k)^2 \big)$的极限。
2. 用数列说明集合$\{(x, y) : x^2 + y^2 < 1\}$不是闭集。
:::
