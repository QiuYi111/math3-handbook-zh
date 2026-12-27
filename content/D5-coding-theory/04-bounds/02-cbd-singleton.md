---
title: Singleton 界
---

第一个界比较删去每个词的一部分后得到的码字。它对任何字母表都成立。

::: theorem thm:cbd-singleton (Singleton 界)
对于$1 \le d \le n$和$q \ge 2$，
$$ A_q(n, d) \le q^{n - d + 1} . $$ {#eq:cbd-singleton}
所以每个满足$k \ge 1$的$[n, k, d]_q$码都满足$k + d \le n + 1$。这就是 **Singleton 界**。
:::

::: proof
设$C$是长度为$n$的码，任意两个码字之间的距离至少为$d$。删除每个码字的最后$d - 1$个坐标（@fig:cbd-singleton）。若两个不同码字删除后变得相同，则它们只在被删的$d - 1$个坐标上不同，距离将小于$d$。因此删短后的词是长度为$n - d + 1$的互不相同的词，至多有$q^{n - d + 1}$个。线性码有$q^k$个码字，所以$k \le n - d + 1$。
:::

::: lean thm:cbd-singleton
:::

::: figure fig:cbd-singleton {fig=d5-cbd-singleton width=1}
四元码的九个词按列写出。该码是$[4, 2, 3]_3$码。删去$d - 1 = 2$个坐标后，这些词仍互不相同。这里$\mathbb{F}_3$上的每个有序对都出现一次，所以该码达到了这个界。
:::

A1 的汉明码满足$k + d = 4 + 3 = 7$，而该界允许 8。对二元码来说，这个界偏弱。它给出$A_2(10, 5) \le 64$，而真实值是 12 [@best1978]。

## 达到该界的码

::: definition def:cbd-mds (MDS 码)
一个满足$M = q^{n - d + 1}$的$(n, M, d)_q$码称为**最大距离可分码**，即 MDS 码。对满足$k \ge 1$的线性$[n, k, d]_q$码，它是 MDS 码当且仅当$d = n - k + 1$。
:::

::: lean def:cbd-mds
:::

整个空间$\mathbb{F}_q^n$（$d = 1$）是 MDS 码，重复码$[n, 1, n]_q$也是。对$n \ge 2$，坐标和为零的词构成 MDS 码$[n, n - 1, 2]_q$。这三类码对每个$q$都存在，称为平凡 MDS 码。四元码是另一个例子。第七章中，里德-所罗门码对每个维数给出一族 MDS 码，码长可达$q$。

::: proposition prop:cbd-mds-columns (MDS码与列) {lean="none: the four conditions on columns, information sets and the check matrix need a long chain of equivalences"}
设$C$为一个$[n, k]_q$码，具有$1 \le k \le n$和生成矩阵$G$。下列条件等价。

1. $C$是一个MDS码。
2. $G$的任意$k$列都线性无关。
3. 每个含$k$个位置的集合都是$C$的信息集。

若$k \le n - 1$成立，且$H$是$C$的校验矩阵，那么下列条件也与它们等价。

4. $H$的任意$n - k$列都线性无关。
:::

::: proof
设$S$是含$k$个位置的集合，设$G_S$是由$G$在$S$处的列组成的$k \times k$矩阵。码字$mG$在$S$处的各项为$m G_S$。$S$中的列线性无关，当且仅当$G_S$可逆，这正是信息集的定义。所以 2 和 3 等价。

由 Singleton 界，$C$是 MDS 码当且仅当$d \ge n - k + 1$。这意味着没有非零码字含$k$个或更多的零。所以$C$是 MDS 码当且仅当：对每个含$k$个位置的集合$S$，$m G_S = 0$只对$m = 0$成立。这说明每个$G_S$都可逆，所以 1 和 2 等价。

由@thm:lcod-columns，$d$是$H$的线性相关列的最少个数。所以$d \ge n - k + 1$当且仅当$H$的任意$n - k$列都线性无关，从而 1 和 4 等价。
:::

所以，MDS 码的任一码字中，任意$k$个符号都确定其余$n - k$个符号。若擦除了$n - k$个符号，无论在哪些位置，都能重新算出它们。存储系统利用这一性质。

::: proposition prop:cbd-mds-dual (MDS 码的对偶码) {lean="none: rests on prop:cbd-mds-columns"}
设$1 \le k \le n - 1$。一个$[n, k]_q$码$C$是 MDS 码当且仅当$C^{\perp}$是 MDS 码。
:::

::: proof
对偶码是$[n, n - k]_q$码，且$1 \le n - k \le n - 1$。$C$的校验矩阵$H$是$C^{\perp}$的生成矩阵。由@prop:cbd-mds-columns的第 4 条，$C$是 MDS 码当且仅当$H$的任意$n - k$列都线性无关。对维数为$n - k$的码$C^{\perp}$应用第 2 条，同样的条件说明$C^{\perp}$是 MDS 码。
:::

$k$的条件是必需的，因为当$k = n$时，对偶码是$\{0\}$，它没有最小距离。

::: proposition prop:cbd-binary-mds (二元 MDS 码) {lean="none: rests on thm:lcod-systematic"}
设 $n \ge 1$。长度为$n$的二元线性 MDS 码是重复码$[n, 1, n]$、全空间$[n, n, 1]$，以及当$n \ge 2$时的偶重码$[n, n - 1, 2]$。
:::

::: proof
我们看到这些码是MDS码。对于$n = 1$，唯一具有$k \ge 1$的码是$\mathbb{F}_2$，即重复码，同时也是整个空间。设$n \ge 2$，设$C$为一个维度为$k$的MDS码。

若$k = 1$，则非零码字的权为$d = n$，所以$C$是重复码。若$k = n$，则$C = \mathbb{F}_2^n$。设$2 \le k \le n - 1$。前$k$个位置是信息集，所以$C$有生成元矩阵$[\, I_k \mid A \,]$。每行的权至少为$d = n - k + 1$。每行在前$k$个位置中恰有一个 1，所以它在$A$中的$n - k$个元素都是 1。前两行之和是权为 2 的非零码字。所以$n - k + 1 \le 2$，只剩下$k = n - 1$。于是$A$是一列全 1，每行的权为 2，且$C$属于偶重码。两者维数都是$n - 1$，所以它们相等。
:::

对于$n = 2$，重复码和偶权码是相同的码$\{00, 11\}$。

## 一个MDS码最长可以有多长？

对于固定的$q$和$k$，MDS 码的长度是有限的。MDS 猜想源于 B. Segre 在 1955 年提出的一个问题。它说：在$\mathbb{F}_q$上、维数为$2 \le k \le q$的线性 MDS 码，其长度至多为$q + 1$，除非$q$为偶数且$k = 3$或$k = q - 1$。在例外情形下，长度至多为$q + 2$。当$k = 1$时没有限制，因为存在重复码。MDS 猜想的大部分内容是 S. Ball 的定理。

::: proposition prop:cbd-ball-mds (球面定理，陈述如下) {lean="none: the theorem of Ball on MDS codes is not in Mathlib; the proof is long"}
设$q = p^h$，其中$p$为素数，$h \ge 1$，且设$2 \le k \le p$。每一个维度为$k$、定义在$\mathbb{F}_q$上的线性MDS码的长度至多为$q + 1$。
:::

当$q = p$时，这涵盖了所有满足$2 \le k \le q$的$k$，所以该猜想在素域上成立[@ball2012]。证明超出了本卷的方法范围。注释中对其他域有更多说明。

::: check chk:cbd-singleton
1. 当$n = 10$且$d = 4$时，Singleton 界允许的最大$k$是多少？二元线性码能否达到它？
2. 求一个参数为$[4, 2, 3]$、在$\mathbb{F}_5$上的 MDS 码，并给出它的生成元矩阵。
3. 设$C$是二元$[n, k]$码，且$2 \le k \le n - 2$。为什么某个$k$元位置集不是信息集？
:::
