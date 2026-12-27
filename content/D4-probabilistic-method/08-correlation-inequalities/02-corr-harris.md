---
title: 哈里斯不等式
---

在乘积测度下，每个点$[n]$都是一枚独立的硬币。当一枚硬币出现正面时，两个递增函数会同步增长，证明过程逐枚硬币进行处理。

## 不等式

下面这个定理是**哈里斯不等式**。它的最后一条是关于集合族的陈述，由克莱特曼给出；整个定理也称为哈里斯-克莱特曼不等式。

::: theorem thm:corr-harris (哈里斯不等式)
设$n \ge 0$，设$p = (p_1, \dots, p_n)$，其中每个$p_i$都落在$[0, 1]$内，又设$\mathbb{E}$是@eq:corr-product在乘积测度$\mu_p$下的均值。设$f, g \colon \mathcal{P}([n]) \to \mathbb{R}$同时递增或同时递减。则
$$ \mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g] . $$ {#eq:corr-harris}
特别地，对$[n]$的子集的两个上集或两个下集$\mathcal{A}, \mathcal{B}$，有$\mu_p(\mathcal{A} \cap \mathcal{B}) \ge \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$，于是
$$ 2^n \, |\mathcal{A} \cap \mathcal{B}| \ge |\mathcal{A}| \, |\mathcal{B}| . $$ {#eq:corr-kleitman}
:::

::: proof
先设$f$和$g$都是递增函数。我们对$n$作归纳。当$n = 0$时，唯一的集合是$\emptyset$，两个函数都是常数，@eq:corr-harris取等号。

设$n \ge 1$，并假设定理对$n - 1$成立。记$q = p_n$，并设$\mathbb{E}'$为$\mathcal{P}([n - 1])$在$\mu_{p'}$下的均值，其中$p' = (p_1, \dots, p_{n-1})$。对每个$S \subseteq [n - 1]$，令
$$ f_0(S) = f(S) , \quad f_1(S) = f(S \cup \{n\}) , \quad g_0(S) = g(S) , \quad g_1(S) = g(S \cup \{n\}) . $$
这四个函数在$\mathcal{P}([n - 1])$上都是递增的，且$f_0 \le f_1$、$g_0 \le g_1$，因为$f$和$g$递增。由@eq:corr-product，对每个$S \subseteq [n - 1]$都有$\mu_p(S) = (1 - q) \, \mu_{p'}(S)$和$\mu_p(S \cup \{n\}) = q \, \mu_{p'}(S)$。所以
$$ \mathbb{E}[fg] = (1 - q) \, \mathbb{E}'[f_0 g_0] + q \, \mathbb{E}'[f_1 g_1] \ge (1 - q) \, a_0 b_0 + q \, a_1 b_1 , $$
这里用了归纳假设，其中$a_j = \mathbb{E}'[f_j]$、$b_j = \mathbb{E}'[g_j]$。又有$a_0 \le a_1$、$b_0 \le b_1$，以及$\mathbb{E}[f] = (1 - q) a_0 + q a_1$、$\mathbb{E}[g] = (1 - q) b_0 + q b_1$。展开乘积：
$$ (1 - q) a_0 b_0 + q a_1 b_1 - \big( (1 - q) a_0 + q a_1 \big) \big( (1 - q) b_0 + q b_1 \big) = q (1 - q) (a_1 - a_0)(b_1 - b_0) \ge 0 . $$
上面两式推出@eq:corr-harris。

如果$f$和$g$递减，那么$-f$和$-g$递增，于是由@eq:corr-harris对$f$和$g$有$\mathbb{E}[(-f)(-g)] \ge \mathbb{E}[-f] \, \mathbb{E}[-g]$。对两个上集或两个下集，取$f = \mathbf{1}_{\mathcal{A}}$和$g = \mathbf{1}_{\mathcal{B}}$，便有$fg = \mathbf{1}_{\mathcal{A} \cap \mathcal{B}}$。对@eq:corr-kleitman，取每个$p_i = 1/2$，于是$\mu_p(\mathcal{A}) = |\mathcal{A}|/2^n$，再乘以$4^n$。
:::

::: lean thm:corr-harris
:::

@fig:corr-harris展示这两个步骤。第一步在每一半上应用定理。第二步比较两半的均值，这些均值对$f$保持同序，对$g$也保持同序。当$n = 1$时，第一步是等号，第二步就是全部证明：$\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] = p_1 (1 - p_1) \big(f(\{1\}) - f(\emptyset)\big)\big(g(\{1\}) - g(\emptyset)\big)$。

::: figure fig:corr-harris {fig=d4-corr-harris width=1}
$n = 3$在均匀测度下的归纳步骤。左侧菱形放的是不含$3$的集合，右侧放的是在它们中加入$3$后得到的相同集合；虚线把$S$与$S \cup \{3\}$连接起来。每个点画的是$(f, g)$，对应的两个值是：由$\{1\}$生成的上集的指示函数$f$，以及至少含两个元素的集合的指示函数$g$；另一个指示函数记为$\{2, 3\}$。这里$\mathbb{E}'[f_0] = 1/2$，$\mathbb{E}'[g_0] = 1/4$，$\mathbb{E}'[f_1] = \mathbb{E}'[g_1] = 3/4$，两个步骤写作$\mathbb{E}[fg] = 1/2 \ge 11/32 \ge 5/16 = \mathbb{E}[f] \, \mathbb{E}[g]$。
:::

一个递增函数和一个递减函数则方向相反。

::: proposition prop:corr-decreasing (一个增函数和一个减函数)
设$\mu_p$如@thm:corr-harris所述，设$f$递增，设$g$递减。则$\mathbb{E}[fg] \le \mathbb{E}[f] \, \mathbb{E}[g]$。特别地，上集$\mathcal{A}$与下集$\mathcal{D}$满足$\mu_p(\mathcal{A} \cap \mathcal{D}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{D})$。
:::

::: proof
函数$-g$是递增的，因此@thm:corr-harris得出$\mathbb{E}[f \cdot (-g)] \ge \mathbb{E}[f] \, \mathbb{E}[-g]$。乘以$-1$。对于这些函数族取$f = \mathbf{1}_{\mathcal{A}}$和$g = \mathbf{1}_{\mathcal{D}}$。
:::

::: lean prop:corr-decreasing
:::

这解释了@fig:corr-opening。

::: pitfall pit:corr-not-increasing (一个非单调的族)
哈里斯不等式要求两个族朝同一方向单调。在$\mathcal{P}([2])$的均匀测度下，恰含点$1, 2$中一个点的集合族$\mathcal{A}$有$\mu(\mathcal{A}) = 1/2$。上集$\mathcal{B} = \{[2]\}$有$\mu(\mathcal{B}) = 1/4$，但$\mathcal{A} \cap \mathcal{B} = \emptyset$。
:::

## 许多递增事件

上集的交集仍是上集，因此该定理可推广至多个事件。

::: corollary cor:corr-harris-product (许多递增事件)
设$\mu_p$如@thm:corr-harris所述，设$k \ge 1$，且设$\mathcal{A}_1, \dots, \mathcal{A}_k$为$[n]$子集的上集。则
$$ \mu_p\Big( \bigcap_{i=1}^{k} \mathcal{A}_i \Big) \ge \prod_{i=1}^{k} \mu_p(\mathcal{A}_i) \quad \text{and} \quad \mu_p\Big( \bigcap_{i=1}^{k} \mathcal{A}_i^c \Big) \ge \prod_{i=1}^{k} \big( 1 - \mu_p(\mathcal{A}_i) \big) , $$ {#eq:corr-harris-product}
其中$\mathcal{A}_i^c = \mathcal{P}([n]) \setminus \mathcal{A}_i$。第一个不等式对下集也同样成立。
:::

::: proof
我们对 $k$进行归纳；对于 $k = 1$，两者均为等式。设 $k \ge 2$。家族 $\mathcal{B} = \mathcal{A}_1 \cap \dots \cap \mathcal{A}_{k-1}$是上闭集，因此 @thm:corr-harris推出 $\mu_p(\mathcal{B} \cap \mathcal{A}_k) \ge \mu_p(\mathcal{B}) \, \mu_p(\mathcal{A}_k)$。归纳假设对 $\mu_p(\mathcal{B})$从下方给出了界限。同样的步骤也适用于下闭集，因为下闭集的交集仍是下闭集。补集 $\mathcal{A}_i^c$是下闭集，且满足 $\mu_p(\mathcal{A}_i^c) = 1 - \mu_p(\mathcal{A}_i)$，由此得到第二个不等式。
:::

::: lean cor:corr-harris-product
:::

第二个不等式从下方界定了没有$\mathcal{A}_i$发生的概率。不同于局部引理（@thm:lll-general），它不需要对依赖关系作出任何条件。第九章将其与贾森不等式结合使用。

::: example ex:corr-no-triangle (G(6, 1/2) 中没有三角形)
对顶点的全部$\binom{6}{3} = 20$个三元组，设$\mathcal{A}_i$为该三元组在$G(6, 1/2)$中张成三角形的事件。每个$\mathcal{A}_i$都是递增事件，概率为$1/8$。由@cor:corr-harris-product，图中没有三角形的概率至少为$(7/8)^{20} \approx 0.069$。由@ex:corr-g6得到的精确值是$1 - 26979/32768 = 5789/32768 \approx 0.177$。这些事件不独立：共享一条边的两个三角形更容易同时出现。
:::

## 用程序求精确均值

当$n$较小时，程序可以精确检验@eq:corr-harris，方法是对全部$2^n$集合求和。程序把集合存成位掩码，第$i$位对应点$i + 1$。函数是一个含$2^n$个数的列表，族是一个含$2^n$个真值的列表。

::: algorithm alg:corr-exact-mean (对全部子集求精确均值)
1. 从空集上的权重$1$开始
2. 对于每一个点$i$，依次将前面$i$个点的集合$S$替换为两个集合：$S$的权重乘以$1 - p_i$，以及$S \cup \{i\}$的权重乘以$p_i$。
3. 对全部$2^n$个集合，求权重与$f$、与$g$、与$fg$的乘积之和
4. 返回 $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$
:::

在处理点 $i$ 的步骤后，权重是第一个点的子集上的乘积测度，由 @eq:corr-product 给出。该工作的量级为 $2^n$。

```go file=examples/D4/correlation/correlation.go region=product-weights
w := make([]float64, 1<<len(p))
w[0] = 1
for i, q := range p {
    for s := 0; s < 1<<i; s++ { // the sets inside {0, ..., i-1}
        w[s|1<<i] = w[s] * q // the same set with i added
        w[s] *= 1 - q        // the same set without i
    }
}
```

要检验这个定理，我们需要随机的上集。一种简单的方法是取几个随机集合，以及所有在它们之上的集合。

::: algorithm alg:corr-random-upset (由一个随机极小元素族生成的上集)
1. 抽取$k$个随机集合，每个集合中每个点出现的概率为$q$，各点相互独立，然后标记这些集合
2. 对每个点$i$，以及按位掩码升序对每个包含$i$的集合$S$，当$S \setminus \{i\}$被标记时，标记$S$
3. 返回被标记集合构成的家族
:::

对$|I|$进行归纳：步骤2处理完$I$中的点后，一个集合被标记，当且仅当它包含一个抽出的集合，并且只在$I$中的点上与该集合不同。因此结果是由抽出的集合生成的上集。当$k \le 0$时，该家族为空。

```go file=examples/D4/correlation/correlation.go region=random-upset
up := make([]bool, 1<<n)
for j := 0; j < k; j++ {
    s := 0 // a random set, as a bitmask
    for i := 0; i < n; i++ {
        if rng.Float64() < q {
            s |= 1 << i
        }
    }
    up[s] = true
}
for i := 0; i < n; i++ {
    for s := range up {
        if s&(1<<i) != 0 && up[s&^(1<<i)] {
            up[s] = true // s holds a smaller set of the family
        }
    }
}
```

在@fig:corr-exact中，例如当一个抽出的集合为空时，间隙就是$0$，因为此时一个上集就是整个$\mathcal{P}([10])$。测试包抽取$1000$对随机上集，每对均用随机乘积测度，并检查每个间隙至少为$-10^{-12}$，以便留出舍入的余地。

::: figure fig:corr-exact {fig=d4-corr-exact width=1}
从@alg:corr-random-upset生成的$[10]$的子集中抽取两百对随机上集$\mathcal{A}, \mathcal{B}$，其中$k$在$\{1, \dots, 8\}$上均匀分布，且$q = 0.3$（种子为8）。每个点的横坐标是$\mu(\mathcal{A}) \, \mu(\mathcal{B})$，纵坐标是$\mu(\mathcal{A} \cap \mathcal{B})$，均在均匀测度下精确计算得到。没有点位于对角线下方；有$49$个间隙为$0$，最大的间隙是$3/16$。
:::

::: check chk:corr-harris
1. @thm:corr-harris的证明中为何使用了测度是乘积这一性质？
2. 检验@eq:corr-kleitman在$n = 2$、$\mathcal{A} = \{S : 1 \in S\}$和$\mathcal{B} = \{S : 2 \in S\}$时是否成立。什么时候取等号？
3. 在$G(n, p)$中，事件“图是连通的”与“图中没有三角形”是正相关还是负相关？
:::
