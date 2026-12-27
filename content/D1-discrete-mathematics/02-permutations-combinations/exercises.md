---
title: 练习
---

::: exercise exr:sel-club {level=1}
一个俱乐部有12名成员。

1. 有多少种方法可以选出一名主席、一名秘书和一名财务负责人，三人互不相同？
2. 有多少种方法可以选出一个3人委员会？
3. 有多少种方法可以选出一个三人委员会，其中一人担任主席？
:::

::: exercise exr:sel-seatings {level=1}
6个朋友去看电影。

1. 他们坐在一排6个座位上，有多少种坐法？
2. 如果兰兰和本必须挨着坐，有多少种坐法？
3. 他们围圆桌坐下，旋转后相同的坐法算一种，有多少种坐法？
:::

::: exercise exr:sel-anagrams {level=1}
1. BANANA 有多少种字母排列？
2. LETTER 有多少种字母排列？
3. BANANA 的字母排列中，以 B 开头的有多少种？
:::

::: exercise exr:sel-poker {level=2}
一手扑克牌是从52张牌中取出的5张牌，这52张牌分属4种花色，一共有13个点数。

1. 四条是同一点数的4张牌，再加一张别的牌。四条的手牌有多少种？
2. 葫芦（满堂红）是同一点数的3张牌，再加另一点数的2张牌。葫芦手牌有多少种？
3. 假设每种手牌出现的可能性相同，这两种手牌哪种更可能出现？
:::

::: exercise exr:sel-paths-through {level=2}
考虑从$(0, 0)$到$(6, 4)$的格路。

1. 一共有多少条？
2. 其中有多少条经过点$(3, 2)$？
3. 其中有多少条不经过$(3, 2)$？
:::

::: exercise exr:sel-nonneg-solutions {level=2}
考虑方程 $x_1 + x_2 + x_3 + x_4 = 10$。

1. 它有多少个非负整数解？
2. 有多少个正整数解？
3. 有多少个非负整数解满足$x_1 \le 2$？（提示：先数满足$x_1 \ge 3$的解，再用补集把它减掉。）
:::

::: exercise exr:sel-dice {level=2}
三颗普通的骰子有 56 种结果（@ex:sel-dice），而三颗不同颜色的骰子有 216 种结果。

1. 按出现的不同点数个数把56种结果分成1个、2个、3个三组。每组各有多少种结果？
2. 取每组中的一种结果，有多少种有颜色的投掷方式能得到它？
3. 验证三组加起来正好是$216$种有颜色的投掷方式。
:::

::: exercise exr:sel-couples {level=2}
四对夫妇围着一张圆桌坐，旋转后相同的坐法算一种。男女要交错而坐，有多少种坐法？（提示：先安排男士入座，再把女士放进空位。）
:::

::: exercise exr:sel-chair-identity {level=2}
用两种方法数：从$n$个人中选出一个$k$人委员会并指定一名主席。以此证明在 $1 \le k \le n$ 时，$k \binom{n}{k} = n \binom{n-1}{k-1}$。
:::

::: exercise exr:sel-no-consecutive {level=3}
如果$[n]$的一个子集对任何$i$都不同时包含$i$和$i + 1$，就说其中没有两个连续的元素。

1. 列出$[7]$中没有两个连续元素的三元子集。
2. 设$\{a_1 < a_2 < \dots < a_k\}$是$[n]$的一个$k$元子集，且其中没有两个连续元素。令$b_i = a_i - (i - 1)$。证明$\{b_1, \dots, b_k\}$是$[n - k + 1]$的一个$k$元子集，并且这个映射是双射。
3. 得出共有$\binom{n - k + 1}{k}$个这样的子集。
:::

::: exercise exr:sel-multiset-shift {level=3}
给出@thm:stars-and-bars的另一个证明。把$[n]$上的一个$k$元重集写成$a_1 \le a_2 \le \dots \le a_k$，映射到$\{a_1, a_2 + 1, a_3 + 2, \dots, a_k + k - 1\}$。证明这是从$[n]$上的$k$元重集到$[n + k - 1]$的$k$元子集的双射。
:::

::: exercise exr:sel-multinomial-recurrence {level=3}
1. 设$k_1, \dots, k_m \ge 1$的和是$n$。按词的首字母来数词，证明
$$ \binom{n}{k_1, \dots, k_m} = \sum_{i = 1}^{m} \binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m} . $$
2. 解释当有些$k_i$等于0时会有什么变化。
3. 对$n$进行归纳来证明多项式定理（@thm:sel-multinomial-theorem），写出$(x_1 + \cdots + x_m)^n = (x_1 + \cdots + x_m)^{n-1} (x_1 + \cdots + x_m)$，并用第1部分。
:::

::: exercise exr:sel-rooks {level=3}
车能攻击同一行或同一列上的棋子。如果棋盘上的车没有两个在同一行或同一列，就称它们互不攻击。

1. 在$8 \times 8$棋盘上放8个互不攻击的车，有多少种放法？
2. 用两种方法证明：在$n \times n$棋盘上放$k$个互不攻击的车，放法数是$\binom{n}{k}^2 k!$，也是$\binom{n}{k} n^{\underline{k}}$，并验证两种结果相同。
:::

::: exercise exr:sel-lex-rank {level=2 compute=true}
用`examples/D1/permutations`中现成的`NextPermutation`，按字典序列出$[n]$的所有排列，并从1开始编号。

1. 3142 在$n = 4$的列表中排第几？
2. 在$n = 5$的列表中，第100个排列是什么？
3. 排列$r$以字母$1 + \lfloor (r - 1) / (n - 1)! \rfloor$开头，是因为在所有可能的排列中，该字母在字典序下排在最前。利用这一点，可手动求解第2部分的答案。
:::

::: exercise exr:sel-injections-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，`α ↪ β`是从`α`到`β`的单射的函数类型，而`Nat.descFactorial n k`就是$n^{\underline{k}}$。定理`Fintype.card_embedding_eq`说明`Fintype.card (α ↪ β) = (Fintype.card β).descFactorial (Fintype.card α)`。

1. 证明从`Fin 3`到`Fin 8`的单射有 336 个。
2. 写出@thm:count-injections在`Fin k ↪ Fin n`时的命题并证明它。
:::

::: lean exr:sel-injections-lean
:::

::: exercise exr:sel-burnside {level=4 source=burnside1897}
修正 $n \ge 1$ 和 $k \ge 1$，令 $X$ 为长度为 $n$、使用 $k$ 种颜色的词的集合，各位置编号为 $0, \dots, n - 1$。对于 $0 \le r < n$，变换 $t_r$ 将词 $w$ 映射为一个新词，该词在位置 $i + r$（模 $n$）处的字母为 $w_i$。一个项链是词在变换作用下的等价类，如第 5 节所述。令 $\operatorname{fix}(r)$ 为具有 $t_r(w) = w$ 的词的数量，$\operatorname{st}(w)$ 为具有 $r$ 且满足 $t_r(w) = w$ 的词的数量。

1. 设$w$、$v$是同一个项链里的两个词，并设$t_{r_0}(w) = v$。证明：$t_r(w) = v$当且仅当$t_{r - r_0}(w) = w$，其中$r - r_0$取模$n$。由此推出$\operatorname{st}(w) \cdot \lvert C \rvert = n$，其中$C$是$w$所在的项链。
2. 用两种方法数满足$t_r(w) = w$的对$(r, w)$， hereby 证明伯恩赛德引理：项链的个数是
$$ \frac{1}{n} \sum_{r = 0}^{n - 1} \operatorname{fix}(r) . $$
3. 证明$\operatorname{fix}(r) = k^{\gcd(r, n)}$，其中规定$\gcd(0, n) = n$。（提示：$t_r(w) = w$表示对一切$i$都有$w_i = w_{i + r}$，下标取模$n$；于是位置$i$和$j$被迫放同一个字母，恰好当$i \equiv j$模$\gcd(r, n)$时。）
4. 数出用两种颜色、分别有4颗珠子和6颗珠子的项链各有多少个，并与@fig:necklace-rotations比较。
5. 设$p$为质数。证明有$(k^p - k)/p + k$个由$p$颗珠子组成的、使用$k$种颜色的项链，从而推得$p$整除$k^p - k$。
:::

## 讨论

- 用密码锁和领奖台这两个例子，向朋友解释$26^3$和$26 \cdot 25 \cdot 24$有什么不同。
- @thm:count-combinations的证明要除以$k!$，而第3节的骰子说明除法可能会出错。讨论这两种情况的相同点和不同点。
- 在@fig:twelvefold-way中选一个格子，编一道来自日常生活的题，使它正好对应这个格子。请同伴找出是哪个格子。
- 把$\binom{n}{k}$定义成公式$\binom{n}{k} = n! / (k! \, (n-k)!)$好，还是定义成帕斯卡法则好？讨论哪种定义使什么更容易。
- 讨论为什么即使已有公式可以给出排列的总数，列出所有排列的程序仍然有用。
