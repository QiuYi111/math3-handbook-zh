---
title: 小空间里的树
---

一个长表达式就是一棵树。求它的值时，先求出各部分的値，再把它们合起来。这需要多少内存？

::: definition def:spcx-tree-evaluation (树求值问题) {lean="none: Mathlib has no such trees"}
设$b, d \geq 1$，且$h \geq 0$。我们取一棵有根的树，其中从根出发的每条路径至多有$h$条边，每个顶点$u$有$d_u \leq d$个子节点$u_1, \dots, u_{d_u}$，按固定顺序排列。叶节点$u$有一个*值*$v_u \in \{0, 1\}^b$。其他每个顶点$u$都有一个函数$f_u$，它以$d_u$个长度为$b$的字为参数，该顶点的值是
$$ v_u = f_u(v_{u_1}, \dots, v_{u_{d_u}}) \in \{0, 1\}^b . $$
**树求值问题**要求求出根的值。
:::

一个顶点的*名称*是从根到它途中各子节点编号的列表。树可以用两种方式给出。第一种是把树作为输入的一部分，每个叶节点给一个字，每个函数$f_u$给一张表。这样机器在输入带上读这些数据，不把它们存起来。第二种是由机器计算这些数据：由$u$的名称，机器求出$d_u$；若$u$是叶节点，还求出$u$的值。由名称和字$a_1, \dots, a_{d_u}$，机器求出$f_u(a_1, \dots, a_{d_u})$。第一种情况是第二种情况的特例。

通常的方法是先访问第一个孩子，找到它的值并保留它，然后访问第二个孩子，依此类推。在每一个$h$层级，最多可以有$d - 1$个值等待。因此需要多达$h (d - 1) b$位元，再加上当前顶点名称所需的一些额外位元。J. Cook 和 I. Mertz 提出了一种方法，其中所有层级的值共享同一块内存@cookmertz2024。这样一来，每个层级仅需$O(\log(db))$位元。

## 正在使用的寄存器

设$p$是素数，一个寄存器存放$\mathbb{F}_p$中的一个元素，即模$p$的数的域中的元素。假设我们所有的寄存器都在使用中：它们存着别人的数据。我们可以在计算过程中改动它们，但结束时每个寄存器都必须恢复原来的内容。我们借用化学中的催化剂来称呼这种寄存器：催化剂参与反应，但结束时保持不变。我们称这样的寄存器为**催化寄存器**[@buhrman2014]。它有什么用？

假设一个顶点在两个子节点处的值分别是$a$和$b$，各是一个二进制位。我们想把$f(a, b)$加到寄存器$Z$上。另外两个寄存器$X$和$Y$里存着未知的数$\tau_1$和$\tau_2$。我们把$a$加到$X$上，把$b$加到$Y$上。现在它们分别存着$\tau_1 + a$和$\tau_2 + b$；不知道$\tau_1$和$\tau_2$，谁也无法从中读出$a$和$b$。下一个引理给出一种办法。我们做$p - 1$次，每次用$\tau_1$和$\tau_2$的另一个倍数，未知部分就会抵消。

::: lemma lem:spcx-dirty-sum (未知部分抵消了) {lean="none: Mathlib has the sums of the powers in FiniteField.sum_pow_lt_card_sub_one, but not this form for polynomials"}
设$p$为一个素数，设$P$为定义在$m$个变量上的$\mathbb{F}_p$中的多项式，且总次数小于$p - 1$。则对所有$\tau, v \in \mathbb{F}_p^m$
$$ \sum_{\lambda = 1}^{p - 1} P(\lambda \tau + v) = -P(v) . $$
:::

::: proof
固定$\tau$和$v$时，值$P(\lambda \tau + v)$是关于$\lambda$的多项式，次数至多为$p - 2$。把它写成$\sum_{i=0}^{p-2} c_i \lambda^i$。在$\lambda = 0$时，我们看到$c_0 = P(v)$。因此，这个和是$\sum_i c_i S_i$，其中$S_i = \sum_{\lambda=1}^{p-1} \lambda^i$。

我们有$S_0 = p - 1 = -1$。设$1 \leq i \leq p - 2$。多项式$X^i - 1$在域$\mathbb{F}_p$中至多有$i$个根，而有$p - 1 > i$个元素不等于$0$。所以存在$g \neq 0$使$g^i \neq 1$。当$\lambda$遍取所有不等于$0$的元素时，$g \lambda$也如此。所以$S_i = g^i S_i$，由此得到$S_i = 0$。只剩下项$c_0 S_0 = -P(v)$。
:::

对于比特而言，总存在一个多项式，在四个比特对上与$f$一致，且每个变量的次数最多为$1$：
$$ f(0,0)(1 - x)(1 - y) + f(0,1)(1 - x)y + f(1,0)x(1 - y) + f(1,1)xy . $$
它的总次数至多为 $2$，因此素数 $p = 5$ 足够大。

::: example ex:spcx-registers (三个寄存器)
设 $p = 5$。孩子们拥有比特 $1$ 和 $0$，以及 $f(x, y) = x + y - 2xy$，其中 $1$ 当两个比特不同时成立。寄存器中保存着 $X = 3$、$Y = 1$ 和 $Z = 2$。对于每一个 $\lambda = 1, 2, 3, 4$，我们将 $X$ 和 $Y$ 乘以 $\lambda$，相加比特，从 $Z$ 中减去 $f(X, Y)$，然后返回。值 $f(X, Y)$ 是 $2, 1, 3, 3$，其总和为 $9 = -1$。因此 $Z$ 经过 $2, 0, 4, 1, 3$，最后它保存着 $2 + 1 = 3$。寄存器 $X$ 和 $Y$ 再次保存着 $3$ 和 $1$（@fig:spcx-registers）。
:::

::: figure fig:spcx-registers {fig=d14-spcx-registers width=0.95}
@ex:spcx-registers模$5$的三个寄存器。每一列代表一个时刻，时间从左到右推进。每一轮中，$X$和$Y$发生变化并回到原来的值。只有$Z$在轮次之间发生变化。阴影单元格是在上一步写入的。
:::

对于一棵较大的树，我们没有子节点的值。但我们可以通过相同的方法，将它们加到$X$和$Y$中，再往下一层处理。然后$X$是目标，而其他两个寄存器$Y$和$Z$被使用，并在返回时保持不变。在Go中：

```go file=examples/D14/space/space.go region=add
// Add adds s times the value of t to the register z, modulo P. The other two
// registers x and y are in use. At the end they have their old values.
func (m *Registers) Add(t *Tree, s, x, y, z int) {
    m.Calls++
    if t.Left == nil {
        m.R[z] = m.mod(m.R[z] + s*t.Bit)
        return
    }
    for l := 1; l < m.P; l++ {
        m.R[x], m.R[y] = m.mod(l*m.R[x]), m.mod(l*m.R[y])
        m.Add(t.Left, 1, y, z, x)
        m.Add(t.Right, 1, x, z, y)
        m.R[z] = m.mod(m.R[z] - s*t.poly(m.R[x], m.R[y]))
        m.Add(t.Right, -1, x, z, y)
        m.Add(t.Left, -1, y, z, x)
        m.R[x], m.R[y] = m.mod(m.inverse(l)*m.R[x]), m.mod(m.inverse(l)*m.R[y])
    }
}
```

整棵树无论多高，都只使用三个寄存器。每个开放层只需要一个数值$\lambda$和循环中的位置。但每个内点的调用会为它的子节点生成$4 \cdot 4 = 16$次调用。因此，高度为$2$的完整树需要$1 + 16 + 16^2 = 273$次调用，高度为$3$的树需要$4369$次调用。

## 一个小型质数

对于较大的$b$和$d$，次数增加，因此需要更大的素数。

::: lemma lem:spcx-primes (许多小质数) {lean="none: Mathlib has the bound for the binomial coefficient in Nat.four_pow_le_two_mul_self_mul_centralBinom, but not this count"}
对于每个整数$m \geq 1$，至多有$\frac{m}{\log(2m)}$个素数不超过$2m$。
:::

::: proof
看二项式系数 $\binom{2m}{m} = \prod_{i=1}^{m} \frac{m+i}{i}$。每个因数至少为 $2$，所以 $\binom{2m}{m} \geq 2^m$。

设$q$为质数，设$q^e$为能整除$\binom{2m}{m} = \frac{(2m)!}{m! \, m!}$的最大$q$的幂。在$1, \dots, N$中，有$\lfloor N / q^i \rfloor$个$q^i$的倍数。因此，$q$恰好能整除$N!$$\sum_{i \geq 1} \lfloor N/q^i \rfloor$次，且
$$ e = \sum_{i \geq 1} \Bigl( \Bigl\lfloor \frac{2m}{q^i} \Bigr\rfloor - 2 \Bigl\lfloor \frac{m}{q^i} \Bigr\rfloor \Bigr) . $$
每一项是$0$或$1$，若$q^i > 2m$则为$0$。因此$e$至多等于具有$q^i \leq 2m$的$i \geq 1$的个数，从而得到$q^e \leq 2m$。对于$q > 2m$，我们有$e = 0$。

设$\pi$为不超过$2m$的素数个数。则$2^m \leq \binom{2m}{m} \leq (2m)^{\pi}$。取对数得$m \leq \pi \log(2m)$。
:::

对于$m = 1000$，该引理保证在$2000$以内至少有$92$个素数，因为$1000 / \log 2000 \approx 91.2$。事实上共有$303$个。在第5章和第10章中，它一次给出多个素数：对每个$k \geq 1$以及所有足够大的$n$，在$n^k$与$n^{k+2}$之间至少有$n$个素数。借助$m = \lfloor \frac12 n^{k+2} \rfloor$，它能计数超过$n^k + n$个素数。

## 定理

该方法适用于所有树结构。

::: theorem thm:spcx-cook-mertz (库克和梅尔茨) {lean="none: Mathlib has no space classes"}
让机器$F$从输入$x$计算树的数据，在空间$\sigma$中进行。它给出数值$b$、$h$和$d \geq 2$，如@def:spcx-tree-evaluation所示。从顶点的名称$u$出发，它给出数值$d_u$，如果$u$是叶节点，则给出$u$的值。从名称和$a_1, \dots, a_{d_u} \in \{0, 1\}^b$出发，它给出单词$f_u(a_1, \dots, a_{d_u})$。然后，确定性机器在空间内计算根节点的值。
$$ O(db + h \log(db) + \sigma) . $$
如果树的输入长度为$N$，且对每个$f_u$都有一个表格，则空间为$O(db + h \log(db) + \log N)$。
:::

证明将所有值表示为$\mathbb{F}_p$上的向量，将函数表示为多项式。然后一个过程会将顶点的值添加到两个寄存器块中的一个，并将另一个返回。

::: proof
*第一步，向量。* 设 $a = \lceil \log(db) \rceil$ 和 $M = \lceil db / a \rceil$。由于 $db \geq 2$，我们有 $a \geq 1$、$M \leq db$ 和 $2^a \leq 2db$。我们将一个长度为 $db$ 位的字切分为 $M$ 个长度为 $a$ 位的部分，最后一部分用零补齐。将每部分视为一个 $H = \{0, 1, \dots, 2^a - 1\}$ 进制的数。因此，一个字变成 $H^M$ 中的一个向量，我们将其看作 $\mathbb{F}_p^M$ 中的向量。对于 $y \in \{0, 1\}^b$ 和 $1 \leq j \leq d$，设 $e_j(y) \in H^M$ 为该字在 $b$ 位中第 $j$ 部分处为 $y$、其余部分均为零的向量。则字 $a_1 a_2 \dots a_d$ 的向量是和 $e_1(a_1) + \dots + e_d(a_d)$，因为没有两个项在相同位置上有 $1$。

*第二步，多项式。* 设$u$为一个顶点，其子节点为$1 \leq j \leq d$和$1 \leq r \leq M$。对于$z \in H^M$，取$z$单词前$d_u$部分中的$a_1, \dots, a_{d_u}$个词。设$F_{u,j,r}(z)$为$e_j(f_u(a_1, \dots, a_{d_u}))$的第$r$项。若$u$的子节点少于$d$个，则$z$的其余部分无影响。该多项式
$$ P_{u,j,r}(Z_1, \dots, Z_M) = \sum_{z \in H^M} F_{u,j,r}(z) \prod_{i=1}^{M} \; \prod_{c \in H, \, c \neq z_i} \frac{Z_i - c}{z_i - c} $$
同意$F_{u,j,r}$关于$H^M$的观点，因为对于$Z \in H^M$，其乘积为$1$，若$z = Z$成立；否则为$0$。它在每个变量上的次数最多为$2^a - 1$。因此其总次数最多为$M (2^a - 1) < 2 (db)^2$。

我们需要一个素数 $p$ 与 $p - 1 \geq 2(db)^2$。设 $K = 2(db)^2 + 1 \geq 9$。由 @lem:spcx-primes 与 $m = K^2$ 可知，不超过 $2K^2$ 的素数至少有 $\frac{K^2}{1 + 2 \log K}$ 个。这多于 $K$，因为 $1 + 2 \log K < K$ 对于 $K \geq 9$ 成立。因此存在一个素数 $p$ 满足 $K < p \leq 2K^2$。我们取最小的一个，并通过试除法，用 $O(\log(db))$ 位的数来寻找它。也满足 $p > 2^a$，所以 $H$ 中的不同数在 $\mathbb{F}_p$ 中也不同，这些分数是有意义的。

*第3步，过程。* 该机器有两组 $V$ 和 $W$，每组包含 $M$ 个寄存器。过程 $\operatorname{Add}(u, j, s, V, W)$ 与 $s = 1$ 或 $s = -1$ 的作用是：将 $s \, e_j(v_u)$ 加到 $W$ 上，最后 $V$ 保留其原始内容。如果 $u$ 是叶子节点，则将 $s \, e_j(v_u)$ 加到 $W$ 上，并不使用 $V$。如果 $u$ 有子节点 $u_1, \dots, u_{d_u}$，则对每个 $\lambda = 1, \dots, p - 1$ 执行以下操作：

- (a) 将$V$替换为$\lambda V$；
- (b) 对 $i = 1, \dots, d_u$ 执行 $\operatorname{Add}(u_i, i, 1, W, V)$；
- (c) 对寄存器$W_r$执行$r = 1, \dots, M$减去$s \, P_{u,j,r}(V)$的操作；
- (d) 对 $i = 1, \dots, d_u$ 调用 $\operatorname{Add}(u_i, i, -1, W, V)$；
- （e）将$V$替换为$\lambda^{-1} V$。

在通话中，积木的角色发生改变：孩子们给$V$添加，而$W$是正在使用的积木。

我们通过归纳树的高度来说明其效果$u$。设$\tau$为$V$在开始时的内容，设$v = \sum_i e_i(v_{u_i})$为子节点值的向量。经过（a）和（b）后，$V$成立$\lambda \tau + v$，且$W$在（b）之后与之前相同。在（c）中，块$V$不变。经过（d）后，它满足$\lambda \tau$，经过（e）后又满足$\tau$。因此在整个轮次中，寄存器$W_r$获得
$$ -s \sum_{\lambda=1}^{p-1} P_{u,j,r}(\lambda \tau + v) = s \, P_{u,j,r}(v) , $$
由@lem:spcx-dirty-sum，因为次数小于$p - 1$。由于$v \in H^M$，这等于$s$倍的$r$项的$e_j(v_u)$，正如所要求的。

机器初始时两个区块都为零，并调用$\operatorname{Add}(\text{root}, 1, 1, V, W)$。然后$W$中保存了$e_1(v_{\text{root}})$，其二进制位即为答案。

*第4步，计数。* 两个块各有 $2M$ 个寄存器，每个寄存器有 $O(\log p) = O(\log(db))$ 位。由于 $M \leq \frac{db}{a} + 1$ 和 $a \geq \log(db)$，总共是 $O(db)$ 位。栈中为每个未关闭的调用保存一个数字 $\lambda$，子调用的编号 $i$，以及 (b) 或 (d) 的符号。这需要 $O(\log p + \log d) = O(\log(db))$ 位，最多支持 $h + 1$ 个未关闭的调用。其他数据均由栈推导得出。数字 $i$ 构成当前顶点的名称，数字 $j$ 和符号 $s$ 位于上一层，层级指示目标块。

在（c）中，机器遍历所有$z \in H^M$，每个$Ma = O(db)$位对应$z$。对于每一个$z$，它调用$F$，传入$u$的名称以及$z$的部分，空间为$\sigma$。乘积、求和、模$p$的逆元和计数器需要$O(\log(db))$位。加起来总共是$O(db + h \log(db) + \sigma)$。机器停止运行，因为每个循环都是有限的，且深度最多为$h$。

如果树的输入长度为$N$，则机器从根节点开始沿$u$的名称前进，并指向输入。它查找一个比特或表中的一个条目。这需要$\sigma = O(\log N)$个单元格用于指针，除了名称和词语$a_1, \dots, a_{d_u}$之外的部分已计入。
:::

对于每个内点有$d$个子节点的树，一个表有$2^{db}$个条目，因此$db \leq \log N$。若所有叶节点的深度为$h$，则也$h \leq \log N$。因此，大小为$N$的此类树需要空间$O(\log N \cdot \log \log N)$，而传统方法需要$O(\log^2 N)$。S. Cook 等人曾将该问题提出作为一组属于$\mathrm{P}$但不属于$\mathrm{L}$的集合的候选 [@cook2012]。截至2026年12月24日，尚不清楚它是否属于$\mathrm{L}$。

::: check chk:spcx-tree
1. 取$p = 5$和$P(x) = x^3$。检验@lem:spcx-dirty-sum在$\tau = 1$和$v = 1$下的情况。为何在$P(x) = x^4$中当使用$\tau = 1$和$v = 0$时会失效？
2. 一棵树有$d = 2$和$b = 8$。求$a$、$M$，以及左右度的上界$2(db)^2$。
3. 为什么过程在（d）中需要一次$s = -1$的调用？它能否保存一份$V$的副本？
:::
