---
title: 练习
---

::: exercise exr:bij-compositions-k {level=1}
(a) 7 分成 3 部分的组成有多少个？在 @ex:bij-compositions 的图中，哪个 7 的组成在第二个和第六个点后面画竖线？(b) 证明：$n$ 分成 $k$ 部分、每部分至少为 2 的组成有 $\binom{n - k - 1}{k - 1}$ 个。从每个部分减去 1。
:::

::: exercise exr:bij-ones-twos {level=1}
设 $f_n$ 为 $n$ 分成奇数部分的组成个数，$g_n$ 为 $n$ 分成 1 和 2 的组成个数，且 $g_0 = 1$。(a) 把每个奇数部分 $2j + 1$ 换成 1 后面跟 $j$ 个 2。证明这给出了从 $n$ 分成奇数部分的组成到以 1 开头的 $n$ 分成 1 和 2 的组成的双射，因此当 $n \ge 1$ 时 $f_n = g_{n-1}$。(b) 证明当 $n \ge 2$ 时 $g_n = g_{n-1} + g_{n-2}$，因此 $g_n$ 就是斐波那契数 $1, 1, 2, 3, 5, 8, \dots$。列出所有情况来检验 $f_5 = 5$。
:::

::: exercise exr:bij-catalan-read {level=1}
用 @sec:bij-catalan 中的映射处理 Dyck 词 $UDUUDD$。求它的二叉树、它对 $abcd$ 的加括号方式，以及它对顶点为 $0, 1, 2, 3, 4$ 的五边形的三角剖分。求它在 @fig:bij-catalan-family 中的一列。
:::

::: exercise exr:bij-cycle-small {level=1}
找出 $1, 1, -1, 0, 1, -1, 1$ 排成一圈时的好起点。像 @fig:bij-cycle-lemma 中那样画出部分和的路径，并验证好起点的个数就是这个和。
:::

::: exercise exr:bij-glaisher-small {level=1}
用 @thm:bij-glaisher 中 $k = 2$ 时的映射 $g$。(a) 求 $g(7 + 3 + 3 + 1 + 1 + 1 + 1)$。(b) 求满足 $g(\lambda) = 8 + 4 + 3 + 2$ 的划分 $\lambda$，它由奇数部分组成。
:::

::: exercise exr:bij-franklin-eight {level=1}
列出 8 分成互不相同部分的划分。用弗兰克林变换把它们配对，并按 @thm:bij-pentagonal 的说法验证 $e(8) = o(8)$。
:::

::: exercise exr:bij-rotation-three {level=1}
在@prop:bij-imo1995的证明中取$p = 3$。（a）求$\{1, 2, 5\}$和$\{3, 4, 6\}$在模3意义下的轨道。（b）列出$\{1, \dots, 6\}$的8个含3个元素且和能被3整除的子集。
:::

::: exercise exr:bij-imo1989-small {level=1}
取$n = 2$代入@prop:bij-imo1989，其中伙伴为$1, 3$和$2, 4$。列出$\{1, 2, 3, 4\}$中不含 P 的 8 种排列，并求出每种排列在证明中的映射$f$下的像。验证这 8 个像互不相同，且每个像中恰好有一对伙伴相邻。
:::

::: exercise exr:bij-ballot {level=2}
一场选举中，候选人A获得$a$票，候选人B获得$b$票，且$a > b$。选票逐张清点，顺序随机。（a）利用@prop:bij-good-words证明：在整个计票过程中，A始终严格领先的概率为$(a - b)/(a + b)$。（b）列出$a = 3$和$b = 2$时的所有顺序，并验证$1/5$。（c）将这一证明与@thm:ballot的反射法证明进行比较。
:::

::: exercise exr:bij-ternary {level=2}
三叉树是一个叶子，或是一个内部节点，其左、中、右子树各为一棵三叉树。（a）证明：有$n$个内部节点的三叉树有$2n + 1$个叶子。（b）按前序读取树：先读根节点，再读左子树、中子树、右子树。在叶子处写$1$，在内部节点处写$-2$，然后将得到的词反转。证明这给出了一个双射，把有$n$个内部节点的三叉树与由$2n + 1$个$1$和$n$个$-2$组成、所有前缀和均为正的词一一对应。（c）利用@thm:bij-cycle-lemma证明这样的树共有$\frac{1}{2n + 1} \binom{3n}{n}$棵。画出树来验证$n = 1$和$n = 2$的情形。
:::

::: exercise exr:bij-handshakes {level=2}
围绕一张圆桌坐着$2n$人，按顺序编号为$1, \dots, 2n$。他们同时成$n$对握手，且任意两条手臂不交叉。从第1人开始顺时针绕表一圈，对于其搭档在之后的人，记为$U$；对于其搭档在之前的人，记为$D$。这构成一个与长度为$2n$的Dyck词之间的双射，因此方案总数为$C_n$。画出$n = 3$时的5种情况。
:::

::: exercise exr:bij-staircase {level=2}
（a）设$k \ge 1$。证明：把$n$分成$k$个互不相同的部分的分拆数，等于把$n - \binom{k}{2}$恰好分成$k$个部分的分拆数。从图中的各行各去掉$k - 1, k - 2, \dots, 1, 0$个格子。（b）对$n = 10$和$k = 3$用两张列表验证。
:::

::: exercise exr:bij-surjection-zero {level=2}
设$m, n \ge 1$。设$X$为所有满足以下条件的对$(S, h)$的集合：其中$S \subseteq [n]$，且$h$是从$[m]$到$[n] \setminus S$的映射，其符号为$(-1)^{\lvert S \rvert}$。（a）证明这些符号之和为$\sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)^m$。（b）令$\varphi$把$[n]$中未被$h$取到的最小元素放入$S$，或者把它从$S$中取出。证明$\varphi$是一个改变符号的对合，并求出它的不动点。（c）由此推出：当$m < n$时和为 0，当$n!$时和为$m = n$。
:::

::: exercise exr:bij-subset-sums-p {level=2}
设 $p$ 为奇素数。证明：集合 $\{1, 2, \dots, p\}$ 的任意大小子集，其元素和能被 $p$ 整除的子集个数为 $(2^p - 2)/p + 2$。使用将每个元素加 1 的变换，其中 $p + 1$ 视为 1。通过列举验证当 $p = 3$ 和 $p = 5$ 取值 4 和 8 时的情形。
:::

::: exercise exr:bij-binary-partitions {level=2}
设$b(n)$是把$n$分成 2 的幂的分拆数，且$b(0) = 1$。（a）证明：当$m \ge 0$时，$b(2m + 1) = b(2m)$。利用部分 1。（b）证明：当$m \ge 1$时，$b(2m) = b(2m - 1) + b(m)$。按是否有部分 1 分类，没有部分 1 时把各部分减半。（c）计算$n \le 10$时的$b(n)$，并列出 6 的 6 种分拆。
:::

::: exercise exr:bij-compute {level=2 compute=true}
编写一个程序，用暴力方法检查本章的计数。（a）对于@prop:bij-lamps的灯，计算$n = 2, 3$和$k = n, n + 2, n + 4$时的$N$和$M$，并验证$N = 2^{k - n} M$。（b）对于@prop:bij-imo1995，数出$p = 3, 5, 7$时的好子集个数。（c）数出$n \le 10$时长度为$2n$的 Dyck 词个数，并与$\binom{2n}{n}/(n + 1)$比较。
:::

::: exercise exr:bij-chung-feller {level=3}
由$n$个字母$U$和$n$个字母$D$组成的词，是一条从高度 0 到高度 0 的路径。如果一步在起点或终点低于高度 0，就称这一步在轴下方。证明：对每个$j = 0, 1, \dots, n$，在$\binom{2n}{n}$个词中，恰好有$C_n$个词有$2j$步在轴下方。
:::

::: exercise exr:bij-imo2002 {level=3}
设$n \ge 1$，设$S$为满足$h, k \ge 0$和$h + k < n$的整数坐标点$(h, k)$的集合。$S$中的每个点是红色或蓝色，并且若$(h, k)$是红色，且$h' \le h$、$k' \le k$，则$(h', k')$是红色。类型 1 集合是由第一个坐标互不相同的$n$个蓝点组成的集合，类型 2 集合是由第二个坐标互不相同的$n$个蓝点组成的集合。证明类型 1 集合与类型 2 集合一样多 [@imo2002]。
:::

::: exercise exr:bij-even-derangements {level=3}
设$d_n$为$[n]$的偶错排数减去奇错排数。（a）在@prop:bij-derangement-recurrence的证明中跟踪排列的符号，证明：当$n \ge 2$时，$d_n = -(n - 1)(d_{n-1} + d_{n-2})$，其中$d_0 = 1$、$d_1 = 0$。（b）由此推出：当$n \ge 1$时，$d_n = (-1)^{n-1} (n - 1)$。（c）用$[4]$的 9 个错排验证$n = 4$。
:::

::: exercise exr:bij-imo1989-bonferroni {level=3}
本题给出@prop:bij-imo1989的第二个证明。设$A_i$为$\{1, \dots, 2n\}$的排列中$i$与$i + n$相邻的排列所成的集合。（a）证明$\lvert \bigcup_i A_i \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$。数一数恰好属于$t$个集合的排列在右边被计了多少次。（b）计算$\lvert A_i \rvert$和$\lvert A_i \cap A_j \rvert$，并证明在$(2n)!$个排列中，满足 P 的超过一半。
:::

::: exercise exr:bij-k-subsets-shift {level=3}
设$n \ge 2$且$1 \le k < n$，其中$\gcd(k, n) = 1$。（a）证明：对每个$r$，$\{0, 1, \dots, n - 1\}$的$k$元子集中，恰好有$\binom{n}{k}/n$个的子集和模$n$余$r$。利用把所有元素加 1（模$n$）的变换。（b）用$\{0, 1, 2, 3\}$的 2 元子集列表证明：条件$\gcd(k, n) = 1$不能去掉。
:::

::: exercise exr:bij-lamps-count {level=3}
设$M$为灯$1, \dots, n$的$k$个开关的序列中，每盏灯被切换奇数次的序列数，如@prop:bij-lamps。证明
$$ M = \frac{1}{2^n} \sum_{j=0}^{n} (-1)^j \binom{n}{j} (n - 2j)^k . $$
$n = 2$时验证$M = 8$，其中$k = 4$；$n = 3$时验证$M = 60$，其中$k = 5$。
:::

::: exercise exr:bij-hook {level=4 source=frame1954}
分拆$\lambda$的$n$的图有$n$个格子。标准填法把数$1, \dots, n$写进格子，每格一个，使得每一行从左到右递增，每一列从上到下递增。一个格子的钩是该格子、它右边同一行中的格子和它下方同一列中的格子组成；$h(c)$是钩中格子的个数。证明标准填法的个数为$n! / \prod_c h(c)$。验证形状$n + n$（两行，每行$n$个格子）得到$C_n$。
:::

## 讨论

- 在本章中，一个双射证明了一个之前由递推关系或生成函数所证明的恒等式。与朋友讨论：双射证明提供了其他证明方式所不具备的内容。以卡塔兰数和五边形定理为例。
- 用方格纸上的路径图把@thm:bij-cycle-lemma讲给朋友听，如@fig:bij-cycle-lemma。先让朋友凭观察找出好的起点，再给出证明。
- 一个小项目：在程序`examples/D11/catalan`中加入从 Dyck 词到@exr:bij-handshakes中握手方式的映射，并在所有$n \le 8$的词上验证。然后加入 Franklin 的变换，并在$n \le 50$时验证@thm:bij-pentagonal。
