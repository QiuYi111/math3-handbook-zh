---
title: 交替
---

非确定性机为希望使其接受的玩家做出猜测。交替机为希望使其拒绝的第二个玩家做出猜测。

## 交替机

::: definition def:phie-alternating (交替机) {lean="none: Mathlib has no such machines"}
一个*交替机*是@def:tihi-ntime的非确定性机器，具有两个转移函数$\delta_0$和$\delta_1$，其状态（除$q_{\mathrm{acc}}$和$q_{\mathrm{rej}}$外）被划分为*存在态*和*全称态*。在输入$x$的情况下，一个配置的*子配置*是通过执行$\delta_0$和$\delta_1$后得到的配置。接受配置的集合是满足三个性质的最小配置集合$\mathcal{A}$：

1. 每一个状态为$q_{\mathrm{acc}}$的配置都属于$\mathcal{A}$；
2. 具有存在态的配置属于$\mathcal{A}$，当且仅当它的至少一个子配置属于$\mathcal{A}$；
3. 具有全称态的配置属于$\mathcal{A}$，当且仅当它的两个子配置都属于$\mathcal{A}$。

如果起始配置属于$\mathcal{A}$，机器就*接受*$x$。如果对每个长度为$n$的输入，每条路径都在$T(n)$步内停止，则它*使用时间*$T$。如果每条路径都停止，且至多访问$S(n)$个工作带单元，则它*使用空间*$S$。$\mathrm{ATIME}(T)$和$\mathrm{ASPACE}(S)$是交替机在时间$c \, T$内和空间$c \, S$内可判定的集合类，其中$c$为常数。设
$$ \mathrm{AP} = \bigcup_{k \geq 1} \mathrm{ATIME}(n^k) , \qquad \mathrm{AL} = \mathrm{ASPACE}(\log n) , \qquad \mathrm{APSPACE} = \bigcup_{k \geq 1} \mathrm{ASPACE}(n^k) . $$
:::

这是**交替型图灵机**（@chandrakozenstockmeyer1981）。最小集合存在：它是所有满足三个性质的集合的交集。如果所有状态都是存在性状态，则机器接受当且仅当某条路径终止于$q_{\mathrm{acc}}$。如果所有路径都终止，则在$x$上的运行构成一棵有限树，且$\mathcal{A}$从叶节点向上计算得出。

::: example ex:phie-mod-three (对数空间中能被3整除的数)
设$A$为一的个数能被$3$整除的词组成的集合。交替机使用*断言*$(i, j, r)$来工作：“字母$x_i \cdots x_{j-1}$中一的个数模$3$为$r$”。它从断言$(1, n + 1, 0)$开始。如果断言满足$j \leq i + 1$，它就读字母$x_i$（若$j = i$则什么都不读），断言正确时就接受。否则，令$h = \lfloor (i + j)/2 \rfloor$。在存在态下，机器猜出$r_1 \in \{0, 1, 2\}$；在全称态下，它从断言$(i, h, r_1)$和$(h, j, r - r_1 \bmod 3)$中选择一个。

工作带上保存$i$、$j$、$h$和$r$，共$O(\log n)$个单元。对$j - i$归纳，断言$(i, j, r)$被接受当且仅当断言正确。如果它正确，$r_1$的真实值会让两个新断言都正确。如果它错误，无论$r_1$取什么值，至少有一个新断言错误。@fig:phie-alternation展示了$x = 1011$的树。
:::

::: figure fig:phie-alternation {fig=d14-phie-alternation width=0.95}
对于$x = 1011$，@ex:phie-mod-three的游戏树。树中只画出正确的猜测，而且所有叶节点都接受，因为$1011$有三个1。
:::

## 时间与空间

::: theorem thm:phie-alternation (交替、时间与空间) {lean="none: Mathlib has no such machines"}
设$T$是时间可构造的，设$S$是空间可构造的，且$S(n) \geq \log n$。

1. $\mathrm{ATIME}(T) \subseteq \mathrm{SPACE}(T)$.
2. $\mathrm{SPACE}(T) \subseteq \mathrm{ATIME}(T^2)$.
3. $\mathrm{ASPACE}(S) = \bigcup_{c \geq 1} \mathrm{DTIME}(2^{c \, S})$.
:::

@fig:phie-square展示了通常类别的定理。对于时间可构造的$T$，有$T(n) \geq n + 1$（@def:tihi-constructible）。

::: proof
*第一部分。* 我们用$T$和$S$分别表示$T(n)$和$S(n)$。设交替机$M$在时间$c \, T$内判定$A$。确定性机$M'$按深度优先，在$x$上从叶节点向上计算$M$的树的值。一条工作带保存从起点到当前节点的选择串$b$，$b$的每个字母对应一位，记录已完成子节点的值。为了找出某个节点的配置，$M'$用其他带上的选择$b$从起点运行$M$。这次运行访问$O(T)$个单元，之后$M'$把它们擦掉。当一个节点的值确定后，$M'$回到它的父节点，对存在态节点用“或”合并各值，对全称态节点用“与”合并各值。空间为$O(T)$。

*第二部分.* 让确定性机$M$在空间$c \, T$内作出判断$A$。我们可以让$M$在接受前擦除其磁带并移动其头到单元格$0$，使其只有一个接受配置$C_{\mathrm{acc}}$。如同证明@thm:spcx-space-time所述，$M$在$x$上的一个配置是一个长度为$m = O(T)$的字；输入头的位置需要$\ell(n + 2) = O(T)$个字母表示。由@lem:spcx-configurations可知，$M$在某些$i_0 = O(T)$下最多在$2^{i_0}$步内停止。交替机$M'$在时间$O(T)$内计算$T$、$m$和$i_0$，并以交替方式运行@thm:spcx-savitch的Reach过程：

Reach($C$,$D$,$i$)：如果$i = 0$，则当$C = D$时，或者当$C$是一个配置且$D$由它一步得到时，接受。如果$i > 0$，就在存在态下猜一个长度为$m$的串$E$；然后在全称态下，在$(C, E)$和$(E, D)$之间选择，再用这一对和$i - 1$继续。

对$i$归纳，$M'$在 Reach($C$,$D$,$i$) 处接受，当且仅当$M$中存在一条从$C$到$D$的、至多$2^i$步的路径。所以$M'$在 Reach($C_{\mathrm{start}}$,$C_{\mathrm{acc}}$,$i_0$) 处接受，当且仅当$x \in A$。$i_0$层中的每一层耗时$O(m)$。在叶节点上，$M'$在时间$O(n + m)$内把输入头移到$C$中的位置，并进行比较。因此每条路径都在$O(T^2)$步内停止。

*第三部分，包含关系$\subseteq$。* 设交替机$M$在空间$c_0 S$内判定$A$。它在$x$上的配置都是同样长度的串，长度为$m = O(S)$，其中输入头的位置占用$S \geq \log n$。如@thm:spcx-space-time的证明那样，确定性机列出$M$从起点可达的至多$2^m$个配置，以及每个配置的所有子配置。它先标出状态为$q_{\mathrm{acc}}$的条目。然后反复标记：至少有一个子配置已标记的存在态条目，以及两个子配置都已标记的全称态条目，直到某一轮没有新标记为止。如果起点被标记，它就接受。

由这三条规则，被标记的条目都在$\mathcal{A}$中。反过来，被标记的条目连同列表外的所有配置具有这三条性质，因此$\mathcal{A}$中的每个条目都被标记。最多有$2^m + 1$轮，每轮耗时$2^{O(m)} + O(n)$，且$n \leq 2^{S + 1}$。所以时间为$2^{O(S)}$。

*第三部分，包含关系$\supseteq$。* 设确定性机在时间$2^{c S}$内判定$A$。我们可以取$c \geq 2$。由于$S \geq 1$和$S \geq \log n$，有$c S \geq S + 1 \geq \ell(n)$。所以$2^{c S} \geq n + 1$，而@prop:tihi-one-tape给出一台只有一条带的 F5 机器$M$，它在至多$t_0 = 2^{2 c S + d}$步内判定$A$，其中$d$是常数。$M$的运行有一张*表*：条目$R(t, j)$是$t$步后格子$j$中的符号，若带头在格子$j$上，还要加上状态。这里$0 \leq t \leq t_0$和$-t_0 \leq j \leq t_0$，运行停止后保持不变。第$0$行在格子$0, \dots, n - 1$中存放$x$，带头以初始状态位于格子$0$。由于每一步只改变带头下的格子，并把带头移动一格，所以存在函数$F$，由$M$的表给出，满足
$$ R(t, j) = F\big( R(t - 1, j - 1), \, R(t - 1, j), \, R(t - 1, j + 1) \big) , $$
其中范围外的格子都算作空白。交替机$M'$检查断言$R(t, j) = v$：

Check($t$,$j$,$v$)：如果$t = 0$，就把$v$与第$0$行比较：若$0 \leq j < n$，读取$x$中格$j$的字母；若断言正确就接受。如果$t > 0$，就在存在态下猜出满足$F(v_{-1}, v_0, v_1) = v$的条目$v_{-1}, v_0, v_1$；然后在全称态下选择$e \in \{-1, 0, 1\}$，并用 Check($t - 1$,$j + e$,$v_e$) 继续。

对$t$归纳，Check($t$, $j$, $v$) 被接受当且仅当$R(t, j) = v$。若该命题成立，则真实值使三个新命题都成立。若该命题不成立，则每个猜测都在某个位置与真实值不同$e$，因为$F$的真实值不是$v$；该$e$的命题不成立。首先$M'$猜一个单元格$j$和一个值$v$，此时头在$1$上，机器处于$M$停机的状态，并运行 Check($t_0$, $j$, $v$)。它被接受当且仅当$M$在其头读$1$时停机，即当且仅当$x \in A$。工作带用二进制保存$t$和$j$，并保存一些值，共$O(S)$个单元格。由于$S$是空间可构造的，$M'$也能在此空间内计算$t_0$。每条路径都停机，因为$t$一直下降。
:::

::: corollary cor:phie-ap (交替类) {lean="none: Mathlib has no such machines"}
$\mathrm{AP} = \mathrm{PSPACE}$，$\mathrm{AL} = \mathrm{P}$和$\mathrm{APSPACE} = \mathrm{EXP}$。
:::

::: proof
函数$T(n) = n^k + 1$是时间可构造的，正如@prop:tihi-constructible的证明中那样；对所有$k$，第1部分和第2部分给出$\mathrm{AP} = \mathrm{PSPACE}$。第3部分取$S(n) = \ell(n)$得到$\mathrm{AL} = \bigcup_c \mathrm{DTIME}(2^{c \ell(n)})$；当$n \geq 1$时，$n^c < 2^{c \ell(n)} \leq (2n)^c$成立，因此这是$\mathrm{P}$。第3部分取$S(n) = n^k + 1$得到当$c$和$k$时各类$\mathrm{DTIME}(2^{c n^k})$的并集，即$\mathrm{EXP}$（@def:tihi-exp）。
:::

::: figure fig:phie-square {fig=d14-phie-square width=0.85}
箭头为某类机器增加了交替能力。
:::

::: remark rem:phie-blocks (把量词块看作状态块)
一个集合属于$\Sigma_k^p$，当且仅当有交替机在多项式时间内判定它，且每条路径都从存在状态开始，并在存在状态与全称状态之间最多切换$k - 1$次。一个方向依次猜出$y_i$。另一方向中，$y_i$是第$i$块中各个选择的词，填到时间界限为止。
:::

::: check chk:phie-alternation
1. 在@ex:phie-mod-three中，输入$x = 1101$时，若存在节点猜$r_1 = 2$，第一个全称节点检查什么？命题$(1, 5, 0)$被接受吗？
2. 在证明的第二部分，为什么这台机器不需要栈，而萨维奇的程序需要呢？
3. @thm:phie-alternation的哪一部分给出$\mathrm{PSPACE} \subseteq \mathrm{AP}$，用的是哪个函数$T$？
:::
