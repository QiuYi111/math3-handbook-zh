---
title: 双射与双重计数
---

列出$[3]$的所有子集，按子集个数的奇偶性分类。偶数个元素的子集是$\varnothing$、$\{1, 2\}$、$\{1, 3\}$和$\{2, 3\}$。奇数个元素的子集是$\{1\}$、$\{2\}$、$\{3\}$和$\{1, 2, 3\}$。四个，再四个。这是$n = 3$的偶然吗？@fig:bijection-proof通过一个规则将两个列表对应起来：如果某个元素在集合中，则将其移出，若不在则加入。该规则会使集合的大小改变1，因此将偶数个元素的子集映射到奇数个元素的子集，反之亦然。

::: figure fig:bijection-proof {fig=d1-bijection-proof width=0.75}
$\{1, 2, 3\}$的偶数个元素的子集（左）和奇数个元素的子集（右）。每条箭头切换元素1。这些箭头将两列配对，因此两列大小相同。
:::

## 通过双射证明

::: proposition prop:cnt-even-odd (偶数子集与奇数子集)
设 $n \ge 1$。则 $[n]$ 的偶数个元素的子集个数等于奇数个元素的子集个数，均为 $2^{n-1}$。
:::

::: proof
设$E$和$O$分别为$[n]$的偶数个元素和奇数个元素的子集集合。对于子集$S$，若$1 \in S$则令$t(S) = S \setminus \{1\}$；若$1 \notin S$则令$t(S) = S \cup \{1\}$。于是$\lvert t(S) \rvert = \lvert S \rvert \pm 1$，因此$t$将$E$映射到$O$，将$O$映射到$E$。又因为两次翻转1结果不变，所以$t(t(S)) = S$。因此$t$限制在$E$上时，是从$E$到$O$的双射，其逆映射是$t$限制在$O$上。由@prop:cnt-same-size得$\lvert E \rvert = \lvert O \rvert$。这两个集合互不相交，合起来包含全部$2^n$个子集（@thm:count-subsets），因此由和法则得$\lvert E \rvert + \lvert O \rvert = 2^n$，每部分各为$2^{n-1}$。
:::

::: lean prop:cnt-even-odd
:::

证明展示了某种方法。一个**双射证明**通过两个有限集合之间的双射，说明它们大小相等，并将计数从一个我们不了解的集合转移到一个我们已知的集合。一个好的双射还能解释为何大小一致，而计算往往无法做到这一点。条件$n \ge 1$是必需的：对于$n = 0$，唯一的子集是$\varnothing$，它是偶数，且映射$t$需要元素1的存在。

::: example ex:cnt-complement-bijection (大与小的子集)
设$s(n, k)$为$[n]$的包含$k$个元素的子集个数。补集$S \mapsto [n] \setminus S$将一个$k$元子集映射到一个$(n - k)$元子集，两次应用后得到$S$。因此它是一个双射，且$s(n, k) = s(n, n - k)$。例如，$[5]$中4元素的子集个数等于1元素的子集个数，均为5。第三章说明$s(n, k)$是F1的二项式系数，见第七章。
:::

## 一组，两次计数

一个俱乐部有4名成员，开展5项活动。每位成员参加其中一些活动。@fig:double-count-matrix将事实表示为一个0和1组成的表格：第$i$行第$j$列的元素为1，当且仅当成员$i$参加活动$j$。按行统计1的个数，得到每位成员参加的活动数量；按列统计1的个数，得到每个活动参与的成员数量。两种统计方式得到的1的总数相同，因此行和与列和的总和相等。

::: figure fig:double-count-matrix {fig=d1-double-count-matrix width=0.6}
一个包含4名成员和5项活动的0和1的表格。右侧的行和与下方的列和是两个不同的列表，但它们的总和都是11，即1的个数。
:::

一个由0和1组成的表格是一种关系，依照F1第6章的定义：成员与活动之间的配对集合$R$中值为1的部分。下面的定理说明了这一点也适用于两个有限集合之间的任意关系。

::: theorem thm:double-counting (多重计数)
设$A$和$B$为有限集合，$R \subseteq A \times B$。对于$a \in A$，设$r(a)$为具有$b \in B$且满足$(a, b) \in R$的元素个数，对于$b \in B$，设$c(b)$为具有$a \in A$且满足$(a, b) \in R$的元素个数。则
$$ \sum_{a \in A} r(a) = \lvert R \rvert = \sum_{b \in B} c(b) . $$ {#eq:cnt-double}
:::

::: proof
对于$a \in A$，设$R_a = \{(a, b) \in R : b \in B\}$$R$中以$a$开头的配对。每一对属于$R$中的配对都恰好落在一个$R_a$里，因此集合$R_a$两两不交，并集为$R$。映射$(a, b) \mapsto b$是从$R_a$到满足$(a, b) \in R$的$b$所成集合的双射，所以$\lvert R_a \rvert = r(a)$。由求和法则（@thm:sum-rule）得$\lvert R \rvert = \sum_a r(a)$。同样的论证对以$b$结尾的配对给出$\lvert R \rvert = \sum_b c(b)$。
:::

::: lean thm:double-counting
:::

用**双重计数**来证明一个恒等式时，找出两边都计数的同一个集合，并以两种方式对其计数。集合$R$是整个思路的核心，因此在证明中应为其命名。

::: example ex:cnt-committees (委员会)
一个由10名成员组成的社团，每届委员会有4名成员，每位成员恰好参加6个委员会。共有多少个委员会？设$R$为成员与委员会的配对集合，其中成员在委员会中。由成员得，$\lvert R \rvert = 10 \cdot 6 = 60$。由委员会得，$\lvert R \rvert = 4c$，其中$c$是委员会的总数。因此，$c = 15$。双重计数也给出验证：有10名成员，每个委员会4人，每位成员参加5个委员会，则委员会总数为$50/4$，不是整数，因此这样的社团不存在。
:::

::: example ex:cnt-divisor-sum (除数个数之和)
设$d(k)$为$k$的正因数个数。则
$$ d(1) + d(2) + \dots + d(n) = \Bigl\lfloor \frac{n}{1} \Bigr\rfloor + \Bigl\lfloor \frac{n}{2} \Bigr\rfloor + \dots + \Bigl\lfloor \frac{n}{n} \Bigr\rfloor , $$ {#eq:cnt-divisor-sum}
其中$\lfloor x \rfloor$是$x$的整数部分。取$A = B = [n]$，令$R$为满足$(k, j)$$j$是$k$的因数的数对组成的集合。$k$这一行是$d(k)$，即$k$的因数，因此左边是$\lvert R \rvert$。$j$这一列是$[n]$中$j$的倍数，即$j, 2j, \dots, qj$，其中$q = \lfloor n/j \rfloor$，因此右边也是$\lvert R \rvert$。当$n = 6$时，左边是$1 + 2 + 2 + 3 + 2 + 4 = 14$，右边是$6 + 3 + 2 + 1 + 1 + 1 = 14$。
:::

@eq:cnt-divisor-sum右边有$n$个简单项，而左边的每一项都需要寻找因数。函数`FloorSum`在`examples/D1/enumerate/count.go`中使用了右边的表达式，测试将其与直接对每个$n$从1到500的计数进行比较。

::: pitfall pit:cnt-name-the-set (命名这个集合)
“从两个角度计数配对”要成为证明，必须明确是哪些配对。在@ex:cnt-committees中，配对（成员，委员会）成立。而配对（成员，成员）若两人共处同一个委员会，则计数的是另一类内容，由此计算结果会出错。
:::

::: check chk:cnt-double
1. 在一所学校里，30名学生每人选3门课程，每门课程有18名学生。共有多少门课程？
2. 给出一个双射，以证明 $[n]$ 中含有与 $n - 2$ 元素个数相等的子集。
3. 计算 $d(1) + \dots + d(10)$ 与 @eq:cnt-divisor-sum。
:::
