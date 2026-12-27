---
title: 马尔可夫链
---

一个区域有一个城市及其郊区。每年，城市人口的10%迁移到郊区，郊区人口的20%迁移到城市，其余的人口留在原地。若$c_k$和$s_k$分别为第$k$年城市和郊区的人口比例，则
$$ \begin{bmatrix} c_{k+1} \\ s_{k+1} \end{bmatrix} = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix} \begin{bmatrix} c_k \\ s_k \end{bmatrix} . $$ {#eq:mk-city}
矩阵的第一列说明城里居民的去向：其中 0.9 的人留下，0.1 的人迁出。第二列说明郊区居民的去向。假设开始时所有人都在城里，即$(c_0, s_0) = (1, 0)$。于是各年的比例依次为$(0.9, 0.1)$、$(0.83, 0.17)$、$(0.781, 0.219)$，并趋近于$(\tfrac23, \tfrac13)$。为什么会得到这些数？从其他初始状态出发也会得到它们吗？本节用矩阵的特征值来回答。

## 随机矩阵

@eq:mk-city中矩阵每一列的元素都大于等于 0，且之和为 1，因为每个人都会去某个地方。比例向量也有这两个性质。

::: definition def:stochastic-matrix (随机矩阵)
[概率向量]{.idx}是$\mathbb{R}^n$中的一个向量，它的每个分量都大于等于 0，且之和为 1。**随机矩阵**（也叫马尔可夫矩阵）是一个$n \times n$矩阵$P$，它的每一列都是概率向量：对所有$i, j$都有$p_{ij} \ge 0$，且对每个$j$都有$p_{1j} + \dots + p_{nj} = 1$。
:::

设想有$n$种状态，编号为$1, \dots, n$：地点、天气类型、网页等。$p_{ij}$是从状态$j$一步转移到状态$i$的概率。**马尔可夫链**是一列概率向量$\mathbf{x}_0, \mathbf{x}_1, \mathbf{x}_2, \dots$，满足
$$ \mathbf{x}_{k+1} = P\mathbf{x}_k , \qquad \text{so that} \qquad \mathbf{x}_k = P^k\mathbf{x}_0 . $$ {#eq:mk-chain}
$\mathbf{x}_k$的第$i$个分量，是经过$k$步后处于状态$i$的概率。如果每个人各自按$P$中的概率转移，它也表示处于状态$i$的那部分人口比例。

设$\mathbf{1} = (1, 1, \dots, 1)$。矩阵$\mathbf{x}$的分量之和为$\mathbf{1} \cdot \mathbf{x}$，而矩阵$P$的各列之和为 1，当且仅当$\mathbf{1}^{\mathsf T}P = \mathbf{1}^{\mathsf T}$。许多概率论书采用转置的形式：把从状态$i$出发的转移概率放在第$i$行，并在右边乘以行向量。两种形式描述的是同一条马尔可夫链。本书采用按列的形式，因此$P$左乘向量，本卷中的所有矩阵都是这样作用的。

::: proposition prop:mk-probability (一条链保持为概率向量)
若$P$是随机矩阵，$\mathbf{x}$是概率向量，则$P\mathbf{x}$是概率向量。两个随机矩阵的乘积仍是随机矩阵，所以每个幂$P^k$都是随机矩阵。
:::

::: proof
$P\mathbf{x}$的每个元素都是非负数的乘积之和，所以都非负。它们的和是$\mathbf{1}^{\mathsf T}P\mathbf{x} = \mathbf{1}^{\mathsf T}\mathbf{x} = 1$。对两个随机矩阵$P$和$Q$，$PQ$的每一列都是$Q$的一列乘以$P$，由第一部分，它是一个概率向量。对$k$用归纳法，即得关于$P^k$的结论。
:::

::: lean prop:mk-probability
:::

::: example ex:mk-city (城市与郊区)
矩阵$P$就是@eq:mk-city中的矩阵，它的迹为 1.7，行列式为$0.72 - 0.02 = 0.7$。其特征多项式为$\lambda^2 - 1.7\lambda + 0.7 = (\lambda - 1)(\lambda - 0.7)$。当$\lambda = 1$时，矩阵$P - I = \begin{bmatrix} -0.1 & 0.2 \\ 0.1 & -0.2 \end{bmatrix}$的零空间由$(2, 1)$张成；当$\lambda = 0.7$时，矩阵$P - 0.7I$的零空间由$(1, -1)$张成。开始时的向量是
$$ \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac13 \begin{bmatrix} 2 \\ 1 \end{bmatrix} + \frac13 \begin{bmatrix} 1 \\ -1 \end{bmatrix}, \qquad \text{so} \qquad \mathbf{x}_k = \begin{bmatrix} 2/3 \\ 1/3 \end{bmatrix} + \frac{0.7^k}{3} \begin{bmatrix} 1 \\ -1 \end{bmatrix} $$
由@eq:eig-recurrence给出。第二项每年缩小为原来的 0.7 倍。10 年后它变为$0.028 \cdot (1, -1)/3$，此时城市人口占 67.6%。极限$(\tfrac23, \tfrac13)$与初始向量无关：每个概率向量都可写成$\tfrac13(2, 1)$加上$(1, -1)$的某个倍数，因为$(1, -1)$的分量之和为 0。
:::

## 特征值 1

在@ex:mk-city中，一个特征值是 1，另一个特征值的模更小。这对每个随机矩阵都成立。

::: theorem thm:stochastic-eigenvalue (随机矩阵的特征值)
设$P$是$n \times n$随机矩阵。则 1 是$P$的特征值，并且$P$的每个特征值$\lambda$（实数或复数）都满足$|\lambda| \le 1$。
:::

::: proof
$P - I$的行加起来等于零行，因为$\mathbf{1}^{\mathsf T}(P - I) = \mathbf{1}^{\mathsf T} - \mathbf{1}^{\mathsf T}$。所以$P - I$的行是线性相关的，$P - I$是奇异矩阵，由@thm:eigenvalue-root可知1是特征值。

设$P\mathbf{v} = \lambda\mathbf{v}$，其中$\mathbf{v} \ne \mathbf{0}$；若$\lambda$不是实数，则按复数理解。对每个$i$，由复数的三角不等式得
$$ |\lambda|\,|v_i| = \Bigl| \sum_j p_{ij}v_j \Bigr| \le \sum_j p_{ij}|v_j| . $$
把这些不等式对$i$求和。因为各列之和$\sum_i p_{ij}$为 1，所以右边相加得$\sum_j |v_j|$，从而$|\lambda| \sum_i |v_i| \le \sum_j |v_j|$。和$\sum_j |v_j|$为正，所以$|\lambda| \le 1$。
:::

第一部分的证明找到了特征值 1，却没有求出它的特征向量。$P^{\mathsf T}$的特征向量很容易求：$P^{\mathsf T}\mathbf{1} = \mathbf{1}$。真正有意思的是$P$本身的特征向量。

::: definition def:steady-state (稳态)
随机矩阵$P$的**稳态**是一个概率向量$\mathbf{q}$，满足$P\mathbf{q} = \mathbf{q}$。
:::

平稳态是对应特征值1的特征向量，且各项之和为1。如果链从$\mathbf{q}$开始，就会一直停留在那里。要求$\mathbf{q}$，需解方程$(P - I)\mathbf{q} = \mathbf{0}$，再把解的各项除以它们的和。当解的各项同号时，这种方法成立，下面的佩龙定理说明了这种情况何时发生。每个随机矩阵至少有一个平稳态，但证明需要本章以外的知识，见卷A2。

::: example ex:mk-weather (太阳、云朵和雨)
天气的简单模型有三种状态：晴、多云和雨。晴天之后，第二天是晴天、多云或雨的概率分别为0.7、0.2和0.1。多云之后，概率分别为0.3、0.6和0.1；雨天之后，概率分别为0.3、0.2和0.5。这三组概率是下面矩阵的各列：
$$ P = \begin{bmatrix} 0.7 & 0.3 & 0.3 \\ 0.2 & 0.6 & 0.2 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
@fig:markov-weather画出了这条链。对$P - I$作行约简，得到零空间，它由$(3, 2, 1)$张成，因此平稳态为$\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$。长期来看，一半的日子是晴天，六天中有一天是雨天。这里$P - 0.4I$的三列都相等，均为$(0.3, 0.2, 0.1) = 0.6\mathbf{q}$，所以$P = 0.4I + 0.6\,\mathbf{q}\mathbf{1}^{\mathsf T}$。对于概率向量$\mathbf{x}$，由此得到$P\mathbf{x} = 0.4\mathbf{x} + 0.6\mathbf{q}$，所以$P\mathbf{x} - \mathbf{q} = 0.4(\mathbf{x} - \mathbf{q})$。每天到平稳态的距离缩小为原来的0.4倍，0.4是$P$的二重特征值。@fig:markov-convergence展示了各个状态。
:::

::: figure fig:markov-weather {fig=a1-markov-weather width=0.6}
@ex:mk-weather的天气链。从状态$j$到状态$i$的每条箭头标有概率$p_{ij}$，而每个环标有次日仍是同一天气的概率。离开一个状态的所有箭头上的概率之和为1。
:::

::: figure fig:markov-convergence {fig=a1-markov-convergence width=0.6}
$\mathbb{R}^3$中的概率向量构成一个三角形，三个顶点为$(1, 0, 0)$、$(0, 1, 0)$和$(0, 0, 1)$，这里画成平面图。天气链的各个状态$\mathbf{x}_k = P^k\mathbf{x}_0$分别从每个顶点出发，沿直线移向平稳态$\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$，每一步走完剩余路程的60%。
:::

## 收敛

@ex:mk-weather的链从每个起点都收敛到$\mathbf{q}$，@ex:mk-city的链也是如此。并非每条链都如此。

::: example ex:mk-non-convergent (两条不收敛的链)
矩阵$P = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$交换两个状态。它是一个随机矩阵，其特征值为1和$-1$。从$(1, 0)$出发，链跳转到$(0, 1)$，再回到$(1, 0)$，永不收敛，尽管$(\tfrac12, \tfrac12)$是平稳态。恒等式$I$也是一个随机矩阵。每个概率向量都是$I$的平稳态，因此平稳态不唯一。在第一个链中，除1以外的特征值的模为1。在第二个链中，特征值1的特征子空间维数为2。
:::

两条链中都有永远不会消失的零：这两个矩阵无论取多少次幂，都不会使所有元素都为正。元素全为正就能排除这两种情况。

::: definition def:regular-chain (正则链)
随机矩阵$P$若某个幂$P^m$的所有元素都为正，就称为正则矩阵。它的马尔可夫链称为**正则链**。
:::

在正则链中，每个状态都能以正概率在恰好$m$步后到达每个状态。天气链是正则的，$m = 1$。$\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$的链也是正则的，$m = 2$，因为它的平方$\begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$元素全为正。

::: theorem thm:perron-positive (随机矩阵的佩龙定理)
设$P$是一个所有元素均为正的随机矩阵，则：

1. $P$恰有一个平稳态$\mathbf{q}$，且$\mathbf{q}$的所有元素都为正；
2. $P$的每个特征值$\lambda \ne 1$都满足$|\lambda| < 1$，且特征值1的代数重数为1；
3. 对每个概率向量$\mathbf{x}$，当$k \to \infty$时，向量$P^k\mathbf{x}$收敛到$\mathbf{q}$。
:::

奥斯卡·佩龙证明了一个更强的定理，适用于每个元素全为正的矩阵@perron1907。我们在这里陈述并使用这个定理，卷A2在“非负矩阵”一章中给出证明。这个定理也适用于正则链：把它应用于$P^m$，因为它的元素全为正。当$P$可对角化时，可以用第2条证明第3条，如@ex:mk-city所示。把$\mathbf{x} = c_1\mathbf{q} + c_2\mathbf{v}_2 + \dots + c_n\mathbf{v}_n$写成特征向量基下的形式。那么
$$ P^k\mathbf{x} = c_1\mathbf{q} + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n , $$ {#eq:mk-expansion}
每个特征值$\lambda_i^k \to 0$都满足$i \ge 2$的情况，因为$|\lambda_i| < 1$成立。极限$c_1\mathbf{q}$是概率向量，因为每个$P^k\mathbf{x}$都是概率向量，所以$c_1 = 1$。@eq:mk-expansion还表明：误差按$|\lambda_2|^k$的大小缩小，其中$\lambda_2$是绝对值第二大的特征值。

::: example ex:mk-two-state (每条$2 \times 2$链)
每个$2 \times 2$随机矩阵都可写成$P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$，其中$0 \le a, b \le 1$。它的迹是$2 - a - b$，行列式是$1 - a - b$，因此特征值为1和$1 - a - b$。若$a + b > 0$，则平稳态为$\mathbf{q} = (b, a)/(a + b)$，且$\mathbf{x}_k - \mathbf{q} = (1 - a - b)^k(\mathbf{x}_0 - \mathbf{q})$。链从每个起点都收敛，当且仅当$|1 - a - b| < 1$，即除去$a = b = 0$（单位矩阵）或$a = b = 1$（交换@ex:mk-non-convergent）这两种情况。
:::

## 计算稳态

对于小矩阵，用消元法解$(P - I)\mathbf{q} = \mathbf{0}$。对于大矩阵，直接迭代这条链。这就是@sec:power-method中的幂法，无需缩放，因为每个$\mathbf{x}_k$已经是概率向量。

::: algorithm alg:markov-iterate (迭代马尔可夫链)
1. 以概率向量$\mathbf{x}$开始，例如$\mathbf{x} = \mathbf{1}/n$
2. 重复：
3. $\quad \mathbf{y} \gets P\mathbf{x}$
4. $\quad$若$\sum_i |y_i - x_i| \le \varepsilon$，返回$\mathbf{y}$
5. $\quad \mathbf{x} \gets \mathbf{y}$
:::

```go file=examples/A1/markov/markov.go region=iterate
for k := 1; k <= max; k++ {
    y := Step(p, x) // the state of the next step
    if Distance(x, y) <= tol {
        return y, k
    }
    x = y
}
return x, max
```

对于正则链，@eq:mk-expansion表 明误差每步大约缩小为原来的$|\lambda_2|$倍。该方法需要约$\log \varepsilon / \log |\lambda_2|$步。对于天气链，取$\varepsilon = 10^{-10}$和$|\lambda_2| = 0.4$，约需26步。每步只需与$P$作一次乘法，对于稀疏的$P$，开销很小。

::: pitfall pit:mk-rows (行或列)
在本书中，$P$的每列之和为1，$P$作用于列向量。如果一个表的行给出从各状态出发的转移概率，使用本节公式前要先把它转置。若一个矩阵$\begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$的行和与列和都为1，就看不出这种区别。
:::

::: pitfall pit:mk-scale (缩放特征向量)
程序返回的特征值1的特征向量，长度为1，或带有负号。这两者都不是平稳态。把它除以各分量之和。
:::

::: check chk:mk-chains
1. $\begin{bmatrix} 0.5 & 0.4 \\ 0.5 & 0.4 \end{bmatrix}$是随机矩阵吗？$\begin{bmatrix} 0.6 & 0.3 \\ 0.4 & 0.7 \end{bmatrix}$呢？求出其中随机矩阵的平稳态。
2. 一个$3 \times 3$的随机矩阵的特征值为1、0.5和$-0.9$。链大约需要多少步，才能使其分布与平稳态的差距小于$10^{-6}$？
3. 为什么随机矩阵不能有特征值 2？
:::
