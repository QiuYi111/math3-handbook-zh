---
title: 答案与解法
---

## 自我检测

::: answer chk:sel-arrangements
1. 从 {总统, 秘书} 到 10 名成员的单射：$10^{\underline{2}} = 10 \cdot 9 = 90$种方法。
2. $6^{\underline{3}} = 6 \cdot 5 \cdot 4 = 120$从6个中取出3个的排列。也$7!/4! = 7 \cdot 6 \cdot 5 = 210 = 7^{\underline{3}}$从7个中取出3个的排列。
3. 最后一次上升出现在位置1处的$1 < 4$。最后一个大于1的数是位置4处的2。交换后得到2431，反转尾部得到2134。
:::

::: answer chk:sel-selections
1. $\binom{8}{3} = \frac{8 \cdot 7 \cdot 6}{6} = 56$，以及$\binom{8}{5} = 56$：补集是从$[8]$的3元子集到5元子集的一个双射。
2. 一份比萨是9种配料中的一个3元子集，因此共有$\binom{9}{3} = 84$种比萨。
3. $\binom{6}{3} = 20$.
:::

::: answer chk:sel-repetition
1. 一个包含4种硬币的5个多重集：$\binom{4 + 5 - 1}{5} = \binom{8}{3} = 56$种方法。
2. 由@cor:sel-positive，$\binom{6}{2} = 15$。
3. 一星对应第一类，两星对应第二类，四星对应第三类，零星对应第四类：$\mid \star \star \mid \star \star \star \star \mid$。
:::

::: answer chk:sel-multinomial
1. LEVEL 包含两个 L、两个 E 和一个 V，因此有 $\frac{5!}{2! \, 2! \, 1!} = 30$ 种排列。
2. $\binom{6}{2, 3, 1} = \frac{720}{2 \cdot 6 \cdot 1} = 60$.
3. 将9个不同的物体放入3个有标签的盒子中，每个盒子放3个：$\binom{9}{3, 3, 3} = \frac{9!}{3! \, 3! \, 3!} = 1680$。
:::

::: answer chk:sel-circular
1. $7! = 5040$.
2. 证明需要每个对象的$n$次变换结果各不相同。对于座位安排，这一点成立，因为固定一个人会进入$n$个不同的座位。对于单词0000，所有变换都得到相同的单词；而对于单词0101，仅出现两个不同的单词。
3. 000、001、011 和 111，因此有 4 个项链。各类的大小为 1、3、3 和 1。
:::

::: answer chk:sel-twelvefold
1. 不同球（字母），不同盒子（邮箱），每个盒子至少一个：$3! \, S(4, 3)$。将4个字母分成3个非空部分，其中有一部分为2个，因此有$S(4, 3) = \binom{4}{2} = 6$，总数为36。
2. 相同的球（硬币），不同的盒子（人），任意放置：$\binom{3 + 8 - 1}{8} = \binom{10}{2} = 45$。
3. 相同的球和盒子，每个盒子至多一个球：$[4 \le 4] = 1$。
:::

## 练习题

::: solution exr:sel-club
1. $12^{\underline{3}} = 12 \cdot 11 \cdot 10 = 1320$.
2. $\binom{12}{3} = 1320 / 6 = 220$.
3. 先选委员会，再选其主席：$220 \cdot 3 = 660$。或先选主席，再从其余11人中选2人：$12 \cdot \binom{11}{2} = 12 \cdot 55 = 660$。
:::

::: solution exr:sel-seatings
1. $6! = 720$.
2. 将安娜和本捆绑成一个整体。5个整体排成一列有$5! = 120$种方法，而捆绑内的两个元素有2种顺序，共计240种方式。
3. $5! = 120$由@prop:sel-round-table得出。
:::

::: solution exr:sel-anagrams
1. 香蕉有1个B、3个A和2个N：$\frac{6!}{1! \, 3! \, 2!} = 60$。
2. 字母组合 LETTER 包含一个 L，两个 E，两个 T 和一个 R：$\frac{6!}{2! \, 2!} = 180$。
3. 在B之后是ANANA的变体：$\frac{5!}{3! \, 2!} = 10$。
:::

::: solution exr:sel-poker
1. 选择四张牌的点数有13种方式，第五张牌从其余48张中选取：$13 \cdot 48 = 624$。
2. 选择三个不同点数（共13种选择）及其4种花色中的3种（$\binom{4}{3} = 4$），再选择一对的点数（共12种选择）及其2种花色（$\binom{4}{2} = 6$）：$13 \cdot 4 \cdot 12 \cdot 6 = 3744$。
3. 满堂红，自$3744 > 624$。三张同点与一对点所起作用不同：三张国王配两张五点，并非三张五点配两张国王。因此乘以13和12，不使用$\binom{13}{2}$。
:::

::: solution exr:sel-paths-through
1. $\binom{10}{4} = 210$由@prop:sel-lattice-paths得出。
2. 通过 $(3, 2)$ 的路径是先到 $(3, 2)$，路径包含 3 步 E 和 2 步 N，然后从 $(3, 2)$ 到 $(6, 4)$ 的路径也包含 3 步 E 和 2 步 N。乘法原理得 $\binom{5}{2} \binom{5}{2} = 100$。
3. $210 - 100 = 110$.
:::

::: solution exr:sel-nonneg-solutions
1. $\binom{4 + 10 - 1}{3} = \binom{13}{3} = 286$.
2. $\binom{9}{3} = 84$由@cor:sel-positive得出。
3. 具有$x_1 \ge 3$的解，根据$y_1 = x_1 - 3$，对应于$y_1 + x_2 + x_3 + x_4 = 7$的非负解，其数量为$\binom{10}{3} = 120$。因此，有$286 - 120 = 166$个解具有$x_1 \le 2$。
:::

::: solution exr:sel-dice
1. 一个面：6 种结果。两个面：选择出现两次的面（有 6 种方式），再选择另一个面（有 5 种方式），共 30 种结果。三个面：$\binom{6}{3} = 20$种结果。确实 $6 + 30 + 20 = 56$。
2. 一个面朝上的结果来自一次有色骰子的投掷。像 1, 1, 2 这样的结果来自三次投掷，每种颜色的骰子显示 2 就算一次。三个面朝上的结果来自 $3! = 6$。
3. $6 \cdot 1 + 30 \cdot 3 + 20 \cdot 6 = 6 + 90 + 120 = 216$.
:::

::: solution exr:sel-couples
先安排四名男子就座，旋转视为相同：$3! = 6$种方法由@prop:sel-round-table得出。这样便固定了桌子，此时四名男子之间的四个空位变成了不同的座位，四名女子填入这些空位有$4! = 24$种方法。答案是$6 \cdot 24 = 144$。
:::

::: solution exr:sel-chair-identity
设$X$为由$k$人从$n$人中选出的委员会及其成员中的主席组成的数对集合。先选委员会，再选主席：$\lvert X \rvert = \binom{n}{k} \cdot k$。先选主席，从$n$人中选，再从剩下的$n - 1$人中选其他$k - 1$名委员：$\lvert X \rvert = n \binom{n - 1}{k - 1}$。两种计数结果相等。
:::

::: solution exr:sel-no-consecutive
1. 135、136、137、146、147、157、246、247、257、357，共十个子集。
2. 由于 $a_{i+1} \ge a_i + 2$，我们得到 $b_{i+1} = a_{i+1} - i \ge a_i + 2 - i = b_i + 1$，因此 $b_i$增加。也满足 $b_1 = a_1 \ge 1$和 $b_k = a_k - k + 1 \le n - k + 1$。所以 $\{b_1, \dots, b_k\}$是 $k$-subset of $[n - k + 1]$。逆映射将 $k$-subset $\{b_1 < \dots < b_k\}$ of $[n - k + 1]$映射到 $\{b_i + i - 1\}$。其元素满足 $a_{i+1} - a_i = b_{i+1} - b_i + 1 \ge 2$和 $a_k \le n$，因此没有两个连续的元素，且这两个映射互为逆映射。
3. 由第2部分及@thm:count-combinations，得$\binom{n - k + 1}{k}$。对于$n = 7$和$k = 3$，这即是$\binom{5}{3} = 10$，如第1部分所述。
:::

::: solution exr:sel-multiset-shift
设 $c_i = a_i + i - 1$。由于 $a_{i+1} \ge a_i$，得 $c_{i+1} = a_{i+1} + i \ge a_i + i = c_i + 1$，所以 $c_i$ 互不相同且递增。又因为 $1 \le c_1$ 和 $c_k \le n + k - 1$。所以像集是 $[n + k - 1]$ 的 $k$元子集。反之，对于 $[n + k - 1]$ 的 $k$元子集 $c_1 < \dots < c_k$，令 $a_i = c_i - i + 1$。则 $a_{i+1} - a_i = c_{i+1} - c_i - 1 \ge 0$，$a_1 \ge 1$ 且 $a_k \le n$，所以 $a_1 \le \dots \le a_k$ 是 $[n]$ 上的 $k$元多重集。这两个映射互为逆映射，因此 $k$元多重集的个数为 $\binom{n + k - 1}{k}$。
:::

::: solution exr:sel-multinomial-recurrence
1. 设 $W$ 为所有词的集合，其中每个字母 $a_i$（对应下标 $i$）出现 $k_i$ 次。将 $W$ 按首字母分类。以 $a_i$ 开头的词，是 $a_i$ 后接一个长度为 $n - 1$ 的词，该词中 $a_i$ 有 $k_i - 1$ 个，$a_j$ 有 $k_j$ 个（对每个 $j \ne i$）。由 @thm:multinomial-count 可知，这样的词有 $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$ 个。再由和法则即得该恒等式。
2. 若 $k_i = 0$，则没有词以 $a_i$ 开头，因此必须舍去 $i$ 对应的那一项。约定含负数的多项式系数为 0，则该恒等式对所有满足 $n \ge 1$ 的 $k_i \ge 0$ 都成立。
3. 这里 $k = (k_1, \dots, k_m)$ 是指数列表，且 $x^k = x_1^{k_1} \cdots x_m^{k_m}$。当 $n = 0$ 时两边都等于 1。设 $n \ge 1$，并令 $s = x_1 + \cdots + x_m$。由归纳法，$s^{n-1}$ 是 $\binom{n-1}{j_1, \dots, j_m} x^{j}$ 之和，对满足 $j$ 且 $x^{j} = x_1^{j_1} \cdots x_m^{j_m}$ 的列表 $n - 1$ 求和。再乘以 $s$。项 $x^k$（其中 $k$ 是总和为 $n$ 的列表）来自 $x^{j} x_i$，当且仅当 $j$ 是由 $k$ 把其第 $k_i$ 个分量减 1 得到。因此 $s^n$ 中 $x^k$ 的系数，是对满足 $i$ 且 $k_i \ge 1$ 的 $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$ 所求之和，由第 1、2 部分，这个和等于 $\binom{n}{k_1, \dots, k_m}$。
:::

::: solution exr:sel-rooks
1. 每行恰好放置一个象棋车，第$i$行的车位于第$\sigma(i)$列，其中$\sigma$是$[8]$的一个排列。因此共有$8! = 40\,320$种方法。
2. 第一种方法：选出 $k$ 行有 $\binom{n}{k}$ 种，选出 $k$ 列有 $\binom{n}{k}$ 种，再在选出的行与列之间建立双射，有 $k!$ 种。第二种方法：选出 $k$ 行，然后从上到下，把每个选出的行对应到尚未用过的列（共 $n$ 列），有 $n^{\underline{k}}$ 种。两种方法结果相同，因为由 @thm:count-combinations 知 $\binom{n}{k} k! = n^{\underline{k}}$。例如，在 $4 \times 4$ 棋盘上放 3 个车，共有 $16 \cdot 6 = 4 \cdot 24 = 96$ 种放法。
:::

::: solution exr:sel-lex-rank
1. 以1或2开头的排列占据位置1到12。在以3开头的排列中，其尾部依次为124、142、214，等等，因此3142位于位置$12 + 2 = 14$。
2. 程序输出 51342。
3. 每个首字母对应连续 $(n - 1)!$ 个排列，因为尾部是其余 $n - 1$ 个字母的排列。所以位置 $r$ 落在从 0 开始计数的第 $\lfloor (r - 1)/(n - 1)! \rfloor$ 块中。取 $n = 5$ 和 $r = 100$：$99 = 4 \cdot 24 + 3$，所以首字母是 5，尾部在 $\{1, 2, 3, 4\}$ 的排列中位于位置 $3 + 1 = 4$。然后 $3 = 0 \cdot 6 + 3$ 得 1，$3 = 1 \cdot 2 + 1$ 得 $\{2, 3, 4\}$ 的第二个字母 3，$1 = 1 \cdot 1 + 0$ 得 $\{2, 4\}$ 的第二个字母 4，剩下的就是 2。因此该排列是 51342。
:::

::: solution exr:sel-injections-lean
```lean
import Mathlib

example : Fintype.card (Fin 3 ↪ Fin 8) = 336 := by
  rw [Fintype.card_embedding_eq, Fintype.card_fin, Fintype.card_fin]
  rfl

theorem card_injections (k n : ℕ) :
    Fintype.card (Fin k ↪ Fin n) = n.descFactorial k := by
  simp [Fintype.card_embedding_eq]
```
在第一个证明中，重写将目标转化为`Nat.descFactorial 8 3 = 336`，Lean 通过计算来检验。
:::

::: solution exr:sel-burnside
1. 若 $t_r(w) = v$，则 $t_{r - r_0}(w) = t_{-r_0}(t_r(w)) = t_{-r_0}(v) = w$，因为 $t_{-r_0}$ 抵消 $t_{r_0}$。反过来同理。所以把 $w$ 变成 $v$ 的变换，就是满足 $t_s(w) = w$ 的 $r_0 + s$，共有 $\operatorname{st}(w)$ 个。这 $n$ 个变换按它们得到的词 $t_r(w)$ 分组，分类依据遍历 $C$ 的 $\lvert C \rvert$ 个词，而每个词对应 $\operatorname{st}(w)$ 个变换。所以 $n = \lvert C \rvert \operatorname{st}(w)$。
2. 设 $P$ 为满足 $t_r(w) = w$ 的数对 $(r, w)$ 的集合。按 $r$ 计数得 $\lvert P \rvert = \sum_r \operatorname{fix}(r)$。按 $w$ 计数得 $\lvert P \rvert = \sum_w \operatorname{st}(w) = \sum_w n / \lvert C_w \rvert$，其中 $C_w$ 是词 $w$ 所在的项链。按项链分组：每个项链 $C$ 贡献 $\lvert C \rvert \cdot n / \lvert C \rvert = n$。所以 $\lvert P \rvert = n N$，其中 $N$ 是项链的个数，且 $N = \frac1n \sum_r \operatorname{fix}(r)$。
3. 设 $g = \gcd(r, n)$。条件 $w_{i+r} = w_i$ 对所有 $i$ 成立，推出：只要 $j - i$ 是 $r$ 模 $n$ 的倍数，就有 $w_i = w_j$。由贝祖恒等式（F1 第 8 章），$r$ 模 $n$ 的倍数恰好就是 $g$ 模 $n$ 的倍数。所以词在模 $g$ 的每个$g$个剩余类上必须取相同的字母，而每个类可任取一种颜色。因此 $\operatorname{fix}(r) = k^g$。
4. 对于$n = 4$：$\frac14 (2^4 + 2^1 + 2^2 + 2^1) = \frac{24}{4} = 6$，如同@fig:necklace-rotations。对于$n = 6$：$\frac16 (2^6 + 2 + 2^2 + 2^3 + 2^2 + 2) = \frac{84}{6} = 14$。
5. 对于$r = 0$，$\operatorname{fix}(0) = k^p$。对于$1 \le r < p$，$\gcd(r, p) = 1$和$\operatorname{fix}(r) = k$。所以共有$\frac1p \bigl(k^p + (p - 1) k\bigr) = \frac{k^p - k}{p} + k$个项链。这个数是整数，因此$p$整除$k^p - k$。这是费马小定理，通过计数证明。
:::
