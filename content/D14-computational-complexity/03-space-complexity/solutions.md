---
title: 答案与解法
---

## 自我检测

::: answer chk:spcx-opening
1. 这些数字有$10$位，因为$2^{10} = 1024$。所以$10 \cdot 30 = 300$个二进制位就够了，再多几个也无妨。
2. 如果一条路径两次经过同一个房间，就可以剪去这两次之间的部分。因此，存在一条路径，每个房间至多进入一次。它至多有$10^6 - 1$步。
3. 当它找到中间的房间$w$时，就对前半部分调用自身，再对后半部分调用自身，并打印每一部分的房间。在最底层，它打印一个房间。每一层仍然只有一个待解决的问题。
:::

::: answer chk:spcx-classes
1. 由@lem:spcx-configurations可知，至多有$(n + 2) \, 2^{10c}$种配置。机器停止运行，因此在每条路径上，确定性机器的每个配置不会重复出现，且运行时间是$O(n)$。（对于带有猜测的机器也成立，因为若某条路径出现重复，则可能无限进行下去。）
2. $M_w$可以在标记的格子上循环移动。那么$D$将不会停止，也不会决定一个集合。
3. 这两个类都是$\mathrm{PSPACE}$的子集。该定理给出了一个属于$\mathrm{SPACE}(n^2)$但不在$\mathrm{SPACE}(n)$中的集合。不过，这个集合可能属于$\mathrm{P}$，因为我们不知道是否有$\mathrm{P} \subseteq \mathrm{SPACE}(n)$。
:::

::: answer chk:spcx-log-space
1. 每走一步$G$，只要它的输入头不在位置$0$，就执行一次，因此至多执行$10^4$次。
2. 机器用两个计数器遍历所有点对$(u, v)$。对每一对，它遍历一次边列表，并查找$(u, v)$。
3. 绕图中的圈不断绕行的路径不会终止。接受路径保持不变。
:::

::: answer chk:spcx-savitch
1. 空间为$O(n^2)$。常数会改变，但类$\mathrm{SPACE}(n^2)$与该常数无关。
2. 如果问的是后半部分，那么前半部分的答案是“是”。在$E$之前的所有字符串上，两个答案不会同时为“是”。因此不需要存储其他内容。
3. 一层需要用中间三个字符串替换一个字符串，因此是$5m$个字母加一个符号。但只有$\lceil m/2 \rceil$层。所以空间大约是$2.5 m^2$，而不是$3 m^2$。阶不变。
:::

::: answer chk:spcx-counting
1. 没有至多含$i$条边、终止于该顶点的路径。因此，机器在第4行放弃该路径。
2. 列表可以有$2^m$个条目，内存仅能容纳固定数量的顶点。因此，这台机器会不断重新找到这些成员。
3. 集合$R_1$是$\{4, 5\}$，然后是$R_2 = \{2, 4, 5\}$，从$2$可知唯一的一条边连接到$4$。所以这些数字是$1, 2, 3, 3, 3, 3$。
:::

::: answer chk:spcx-tqbf
1. 第一个是假的：取$x = 0$时，我们需要$y = 1$，而这时$z = 0$会使第二个子句为假。第二个是真的：取$y = \neg x$。
2. 这总是成立的。取一个既不是 $(C, E)$ 也不是 $(E, D)$ 的数对作为 $(U, W)$。那么蕴含式的左边为假。
3. $m$层每层都有$3m$个量词，因此$3m^2 = 30\,000$。
:::

::: answer chk:spcx-games
1. I获胜。I从$s$移到$v$，II无法移动。
2. 如果$x_i = 1$，I就不能从$c_j$移到$t_i$。如果$x_i = 0$，I移到$t_i$，II不能移到$b_i$。所以当文字为假时I会赢，当文字为真时I不会赢。
3. II必须选择一个子句，因为只要有一个坏子句，II就赢。变量的个数是奇数，量词交替出现，所以轮到II在$c$处行动。
:::

::: answer chk:spcx-tree
1. 和是 $8 + 27 + 64 + 125 = 224 = 4$ 模 $5$，且 $-P(1) = -1 = 4$。对于 $x^4$，和是 $1 + 1 + 1 + 1 = 4$，但 $-P(0) = 0$。次数 $4$ 不小于 $p - 1$。
2. $db = 16$，所以 $a = 4$，$M = 4$，其上界为 $512$。
3. 块$V$属于更高一层的计算，那一层需要它原来的内容。复制会在每一层占用$db$个二进制位，而这种方法正是避免了这一点。
:::

::: answer chk:spcx-williams
1. 至多两个。要访问其块的两个邻居，读写头必须移动$2b + 1$个格子，而它只有$b$步。
2. 输入不会改变，因此机器可以随时读取它。但它必须知道哪个字母接下来出现。
3. $\sqrt T + \sqrt T \log \sqrt T$，所以$O(\sqrt T \log T)$。这差了一个数量级约为$\sqrt{\log T}$的因子。
:::

## 练习题

::: solution exr:spcx-palindromes
机器用一个计数器找出$\operatorname{bin}(n)$。对每个$i = 1, \dots, n$，它移到格子$i$，把字母$x_i$保存在状态里，再移到格子$n + 1 - i$进行比较。如果两个字母不同，就拒绝；最后接受。它需要数字$n$、$i$，以及一个记录读写头位置的计数器，每个至多有$\ell(n + 1)$位数字。对于$n = 1000$，这是三个$10$位数字，约需$30$个格子，另外再加几格用于两端。
:::

::: solution exr:spcx-addition
设$x_i$和$y_i$是位置$2^i$上的数字。进位$c_0$为$0$，而$c_{i+1} = 1$当且仅当$x_i + y_i + c_i \geq 2$。对于$i = n, n - 1, \dots, 0$，机器从头开始计算$c_i$，循环遍历位置$0, \dots, i - 1$，并用一位保存当前的进位。然后它写出$x_i + y_i + c_i$模$2$，其中$x_n = y_n = 0$。两个计数器和一个指向输入的指针就够了，所以空间为$O(\log n)$。进位不存储，而是对每一位重新计算。
:::

::: solution exr:spcx-l-complement
对于补集，交换“接受”和“拒绝”。机器在每个输入上都会停止，所以这样做是对的。对于并集和交集，依次运行$A$和$B$的机器，并在状态中保存第一个答案。空间是两个$O(\log n)$界之和。

对于$\mathrm{NL}$，第一个证明不成立。如果一台非确定性机器在$x$上既接受又拒绝，那么它接受$x$，交换之后它仍然接受。$\mathrm{NL}$的结论成立，但需要@thm:spcx-immerman-szelepcsenyi。其余两个证明都成立。
:::

::: solution exr:spcx-tqbf-values
1. 对。E取$y = x$。对于$x = 0$，第一个子句有$\neg y$，第二个子句有$\neg x$。对于$x = 1$，第一个子句有$x$，第二个子句有$y$。
2. 错。A取$x = 0$。如果E取$y = 0$，A就取$z = 0$，第一个子句为假。如果E取$y = 1$，A就取$z = 1$，第二个子句为假。
3. 错误。如果$y = 0$，A取$x = 1$。如果$y = 1$，A取$x = z = 0$。
:::

::: solution exr:spcx-two-sat
*它在$\mathrm{NL}$中。* 考虑一个最多包含两个文字的子句公式及其蕴含图。当且仅当对某个变量$x$，该图中存在从$x$到$\neg x$的路径以及从$\neg x$到$x$的路径（@prop:ckl-two-sat）时，该公式不可满足。一台对数空间的机器可以找到该图的边：若某个子句是$(\neg a \vee b)$，则存在从$a$到$b$的边（顺序不限）。子句$(a)$等价于$(a \vee a)$。非确定性机器猜测$x$，然后逐步构造两条路径，如@thm:spcx-path-nl-complete的证明所示。因此，不可满足的公式属于$\mathrm{NL}$，而可满足的公式也属于@thm:spcx-immerman-szelepcsenyi。

*它是NL难的。* 设$A \in \mathrm{NL}$。$A$的补集也属于$\mathrm{NL}$，因此存在一个对数空间归约，把$x$映射为$\langle G, s, t \rangle$，使得$x \in A$当且仅当从$s$到$t$*没有*路径。我们为每个顶点$v$取一个变量$x_v$，为每条从$u$到$v$的边取子句$(\neg x_u \vee x_v)$，再取子句$(x_s)$和$(\neg x_t)$。如果存在从$s$到$t$的路径，那么$x_s = 1$会沿路径强制$x_v = 1$，与$(\neg x_t)$矛盾。如果不存在，就对$s$能到达的顶点令$x_v = 1$，其余顶点取0。这满足所有子句。该公式可在对数空间中写出，而@prop:spcx-log-composition把这两个归约连接起来。
:::

::: solution exr:spcx-strongly-connected
*它在$\mathrm{NL}$中。* 一台机器用两个计数器遍历所有点对$(u, v)$，并为每一对猜一条路径，就像处理$\mathrm{PATH}$那样。猜错它就拒绝。

*它是NL难的。* 我们把$\mathrm{PATH}$归约到该问题。由$\langle G, s, t \rangle$，对每个顶点$v$加上边$v \to s$和$t \to v$，就得到$G'$。如果$G$中有一条从$s$到$t$的路径，那么在$G'$中，对所有$u$和$v$都有路径$u \to s \to \dots \to t \to v$。反过来，设$G'$是强连通的。那么它有一条从$s$到$t$的路径，且不重复顶点。这条路径没有使用进入$s$的新边或离开$t$的新边。所以它是$G$中的一条路径。
:::

::: solution exr:spcx-loglog
*少量空间。* 机器先检查第一个数字是不是$1$。然后对$i = 1, 2, \dots$，检查下一个数字是不是$\operatorname{bin}(i + 1)$。为此，它从最低位开始遍历各个位置$r = 1, 2, \dots$。在每个位置上，它用计数器找出两个数字各自的倒数第$r$位，并把进位保存在状态中。它在第一个错误处停止。如果它在$\operatorname{bin}(i)$之后的数字上还能工作，那么输入从$w_i$开始，因此$n \geq i$。计数器最大到$\ell(i) + 2$，需要$O(\log \ell(i)) = O(\log \log n)$个格子。

*不是正则的。* 设$n_m$为$w_m$以二进制表示时的长度。那么$n_{m+1} - n_m = 2 (\ell(m + 1) + 1)$，且它无界增长。假设有一个含$q$个状态的有限自动机判定这个集合。在一个满足$n_m \geq q$的字符串$w_m$上，它会重复某个状态，因此存在一段长度$k$的部分$1 \leq k \leq q$，可以任意多次重复。所以这个集合中有长度为$n_m, n_m + k, n_m + 2k, \dots$的字符串，而相邻长度之差至多为$q$。矛盾。
:::

::: solution exr:spcx-complete-sets
1. 通用机（@cor:tihi-universal）在$x$上模拟$M_\alpha$的$t$步，耗时为$|\alpha| + |x| + t$的多项式，因此$K_{\mathrm{P}} \in \mathrm{P}$。让$M_\alpha$在至多$n^k + k$步内判定$A$。函数$x \mapsto \langle \langle \alpha, x \rangle, 1^{n^k + k} \rangle$是一个归约。词$\alpha$是固定的，一个具有$O(\log n)$位的计数器控制这些数字。

2. 如果$\mathrm{L} = \mathrm{P}$，则$K_{\mathrm{P}} \in \mathrm{L}$。如果$K_{\mathrm{P}} \in \mathrm{L}$，则每个$A \in \mathrm{P}$都在$\mathrm{L}$中，这由@prop:spcx-log-composition得出。

3. 设$K_{\mathrm{NL}}$是所有$\langle \langle \alpha, x \rangle, 1^s \rangle$的集合，其中$N_\alpha$在$x$上接受的路径，其配置以固定编码写成$\{0, 1\}$上的词后，长度不超过$\ell(s)$。非确定性机保存一个这样的词，猜测$N_\alpha$的选择，并在输入带上的$\alpha$表中查找各步。这样的词少于$4s$个，因此它在$4s$步后停止。这些操作共使用$O(\log n)$个单元格。现在让$N_\alpha$用空间$O(\log n)$判定$A$。它的配置是长度不超过$k \, \ell(n) + k$的词，其中$k$为常数。因此我们取$s = (2n + 2)^{2k}$，对$n \geq 1$，其长度至少为这个数。

仅给$N_\alpha$的单元格数一个上界是不够的，因为$N_\alpha$的字母表可能很大。$N_\alpha$的一个单元格可能需要大约$\log |\alpha|$个模拟机的单元格。乘积$\log |\alpha| \cdot \log s$可能达到$\log^2 n$的数量级，这不是$O(\log n)$。
:::

::: solution exr:spcx-nspace-hierarchy
设$U$为如下非确定性机。对于长度为$n$的输入$w$，它标记$g(n)$个单元格。在这些单元格上，它按照@thm:spcx-hierarchy证明中的编码模拟非确定性机$N_w$在$w$上的运行，并猜测其选择。如果它需要更多单元格，或某个计数器达到$(n + 2) \, 2^{g(n)}$，它就拒绝。设$B'$为$U$判定的集合。则$B' \in \mathrm{NSPACE}(g)$。由@thm:spcx-immerman-szelepcsenyi，其补集$B$也在$\mathrm{NSPACE}(g)$中。

假设 $N$ 在空间 $c_0 f(n)$ 中判定 $B$，设 $u$ 是它的编码。取 $w = u10^j$。如同 @thm:spcx-hierarchy 的证明中那样，当 $j$ 较大时，$N$ 在 $w$ 上的路径可容纳于 $g(n)$ 个单元中。若 $N$ 接受 $w$，则由 @lem:spcx-configurations，存在步数少于 $(n + 2) \, 2^{g(n)}$ 的接受路径。因此 $U$ 接受 $w$ 当且仅当 $N$ 接受它。这说明 $w \in B'$ 当且仅当 $w \in B$，矛盾。包含关系成立，因为 $f(n) = O(g(n))$。
:::

::: solution exr:spcx-padding
设$N$判定$A \in \mathrm{NSPACE}(n)$。设$A'$为满足$x \in A$的$x' = \langle x, 1^{2^{|x|}} \rangle$组成的集合。它的元素长度$n' > 2^{|x|}$，因此$|x| < \log n'$。非确定性机用$O(\log n')$位的计数器检查输入的形式。它先验证$|x| \leq \log n'$，然后在$O(|x|)$个单元格中于$x$上运行$N$。所以$A' \in \mathrm{NL}$。

根据假设，确定性机$V$在空间$O(\log n')$内判定$A'$。要用$n = |x|$从$x$判定$A$，就在$x'$上模拟$V$，但不写入$x'$。$V$的输入头位置$i$是一个有$O(n)$位的数，位置$i$处的字母由$i$、$n$和$x$决定。$V$的工作带需要$O(\log n') = O(n)$个单元格。所以$A \in \mathrm{SPACE}(n)$。
:::

::: solution exr:spcx-mod-three-game
对于序 $\forall \exists$：E 有获胜方案当且仅当 $3$ 整除 $m$。设 $W_j$ 为这样的模 $3$ 和的集合：若还剩 $j$ 对要走，E 能从该和获胜。则 $W_0 = \{0\}$。若 A 选 $0$，则 E 可加 $0$ 或 $1$。若 A 选 $1$，则 E 可加 $1$ 或 $2$。因此 $r \in W_{j+1}$ 当且仅当 $r, r + 1$ 中有一个属于 $W_j$ 且 $r + 1, r + 2$ 中有一个属于其中。若 $W_j$ 只有一个元素 $w$，则这仅对 $r + 1 = w$ 成立。由归纳法得 $W_j = \{-j\}$。游戏从 $r = 0$ 开始，因此 E 获胜当且仅当 $m$ 能被 $3$ 整除。方案是回应 $x_{2i} = 1 - x_{2i-1}$，使每一对都加上 $1$。

对于顺序 $\exists \forall$：当且仅当 $r, r + 1$ 都在 $W_j$ 中或 $r + 1, r + 2$ 都在时，才成立 $r \in W_{j+1}$。由于 $W_0$ 只有一个元素，$W_1$ 为空，所有后续集合也都为空。因此 A 对每个 $m \geq 1$ 都有获胜策略。
:::

::: solution exr:spcx-power-sums
如果$i = 0$，和为$p \cdot 1 = 0$。设$i \geq 1$。则$\lambda = 0$对应的项为$0$。如果$p - 1$整除$i$，由费马小定理，每个其他项都是$1$，所以和为$p - 1 = -1$。否则将$i = k(p - 1) + r$写成$1 \leq r \leq p - 2$。则对$\lambda \neq 0$，$\lambda^i = \lambda^r$，由@lem:spcx-dirty-sum的证明，和为$S_r = 0$。所以当$i \geq 1$且$p - 1$整除$i$时和为$-1$，否则为$0$。

对于$P(x) = x^{p-1}$，我们写成$P(\lambda \tau + v) = \sum_i c_i \lambda^i$，其中$c_0 = v^{p-1}$，且$c_{p-1} = \tau^{p-1}$。对$\lambda \neq 0$求和得$-c_0 - c_{p-1} = -P(v) - P(\tau)$。所以对次数$p - 1$，该引理因项$-P(\tau)$而不成立。
:::

::: solution exr:spcx-squaring
1. 把每个平方用$EE$代替后，长度为$n$的表达式变为长度至多$2^n$，并给出一个具有$2^{O(n)}$个状态的非确定性自动机。一个非确定性机证明两个表达式不同：它逐个猜测词中的字母，并记录两个自动机各自的可达状态集合。如果在某个时刻恰好一个集合含有接受状态，它就接受。一个计数器在步数达到集合对的数目时让它停止。空间为$2^{O(n)}$，且不需要@thm:spcx-savitch的猜测。

2. 设$S = 2^N$，它至少为$n + 2$，对$c \geq 1$成立。配置是一个有$S$个符号的词，其中头所在的单元格用一个符号表示（状态，字母）对。这些符号与$\#$组成$\Delta$。$M$在$x$上的运行给出词$\#C_0\#C_1\#\dots$，停机后配置重复。符号$S + 1$在符号$b$之后、邻居为$a$和$c$时的值为$\varphi(a, b, c)$，其中$\varphi$是一个固定函数，且$\varphi(a, \#, c) = \#$。因此$x \notin A$当且仅当存在一个以$\#C_0\#$开头、遵循规则$\varphi$且含有拒绝状态符号的词。$E_x$是那些违反这些条件之一的词的表达式之并。用平方代替后，$E^K$的长度为$O(|E| \log K)$，这由$K$的二进制数字实现。

- *太短：*$(\Delta \cup \varepsilon)^{S+1}$。
- *开头错误：*这里$n \geq 1$。对$\#C_0$的前$n + 1$个符号$c_0 = \#, c_1, \dots, c_n$，取$\Delta^i (\Delta \setminus \{c_i\}) \Delta^*$。则$\Delta^{n+1} (\Delta \cup \varepsilon)^{S - n - 1} (\Delta \setminus \{\text{blank}\}) \Delta^*$和$\Delta^{S+1} (\Delta \setminus \{\#\}) \Delta^*$。
- *步骤错误：*对$a, b, c, d$中的所有$\Delta^* \, a b c \, \Delta^{S-1} \, d \, \Delta^*$，都有$d \neq \varphi(a, b, c)$。
- *没有拒绝：*$(\Delta \setminus R)^*$，其中$R$是含拒绝状态的符号集合。

第二项有$n + 1$个表达式，每个长度为$O(n)$，其余项的长度为$O(N)$。因此$E_x$的长度为$O(n^2)$，并且可在多项式时间内写出。它恰好描述$\Delta^*$当且仅当没有一个词满足所有条件，也即当且仅当$x \in A$。

3. 由@thm:spcx-hierarchy，存在一个集合$A \in \mathrm{SPACE}(2^n)$不在$\mathrm{SPACE}(2^{n/2})$中，其界是圆整的。一台单带机器用$2^{n+c}$个单元格判定它：输入带和工作带是同一磁带的轨道。我们固定$A$，即这台机器，以及它的字母表$\Delta$，这些来自第 2 部分。如果$\mathrm{EQ}_\Delta \in \mathrm{SPACE}(2^{n^{1/3}})$，那么我们写出$E_x$并将其与$\Delta^*$比较，从而判定$A$。由于$|E_x| = O(n^2)$，这需要空间$2^{O(n^{2/3})} = o(2^{n/2})$，矛盾。每个多项式对大的$n$都至多为$2^{n^{1/3}}$，所以对这个$\Delta$，有$\mathrm{EQ}_\Delta \notin \mathrm{PSPACE}$。该结果来自[@meyerstockmeyer1972]。
:::

::: solution exr:spcx-three-registers
我们对深度作归纳。如果$f$是变量或$1$，一条指令$R_i \leftarrow R_i + R_j \cdot f$就够了。对于$g \oplus h$，我们运行$g$的程序和$h$的程序，总共至多$2 \cdot 4^{d-1}$条指令。对于$\neg g = g \oplus 1$，我们运行$g$的程序并加上$R_i \leftarrow R_i + R_j$。

对于$g \wedge h$，设$k$为第三个数。我们依次运行四个程序，它们由归纳假设存在：
$$ R_k \mathrel{+}= R_j g , \qquad R_i \mathrel{+}= R_k h , \qquad R_k \mathrel{+}= R_j g , \qquad R_i \mathrel{+}= R_k h . $$
设$r_i, r_j, r_k$为开始时各寄存器的内容。运行完前两个程序后，有$R_k = r_k + r_j g$和$R_i = r_i + r_k h + r_j g h$。第三个程序恢复$R_k = r_k$，因为$2 r_j g = 0$。最后一个程序给出$R_i = r_i + r_j g h$。这些程序至多含$4 \cdot 4^{d-1} = 4^d$条指令。寄存器$R_j$和$R_k$保持其原值。

要计算$f$，从$R_1 = 0$和$R_2 = 1$开始，运行$i = 1$的程序，即$j = 2$。最后$R_1 = f(x)$。内存有三位，加上当前指令的编号，该编号至多有$2d + 1$位数字。由此编号和公式可找出该指令。因此在深度$O(\log n)$时，空间为$O(\log n)$。该构造来自[@benorcleve1992]，它是@sec:spcx-tree方法的早期版本。
:::

::: solution exr:spcx-one-tape-tree
1. 磁带的方块在开始时并非空白，而是机器会自行从输入磁带上读取其初始内容。设$q(i)$为区间$i$起始处的方块。区间$i$需要从$i - 1$获取状态和位置，以及方块$q(i) - 1$、$q(i)$、$q(i) + 1$。记录$i - 1$包含方块$q(i-1) - 1$、$q(i-1)$、$q(i-1) + 1$和$|q(i) - q(i-1)| \leq 1$。因此，其中最多只有一个方块缺失。这个缺失的方块来自前一个具有该方块的较早区间，或来自输入。所以至多有两个子区间。同样地，对于拥有$k$个工作磁带的机器，每个区间至多有$k + 1$个子区间。

2. 设 $b_0 = \sqrt{T \log T}$，因此 $b_0 \geq 8$。若 $b \geq b_0$，则首项足够大。设 $2 \leq b < b_0$。函数 $\frac{\log b}b$ 先上升至 $b = e$，然后下降，因此在此区间内其最小值出现在端点。它在 $2$ 和 $4$ 处均为 $\frac12$，而在 $b_0 \geq 8$ 处更小。所以
$$ \frac Tb \log b \geq T \, \frac{\log b_0}{b_0} \geq \frac{T \cdot \frac12 \log T}{\sqrt{T \log T}} = \tfrac12 \sqrt{T \log T} . $$
:::

::: solution exr:spcx-one-tape-root
设$t = c \, T(n)$为$M$步长的上界，且设$b = \lceil \sqrt t \, \rceil$。

*交叉次数很少。* 对于$0 \leq r < b$，取格子$r + qb$左侧的边界，其中$q$遍历所有整数。每走一步至多跨过带子的一条边界。因此，对$r$的$b$个取值，总交叉次数至多为$t$，所以某个$r$的交叉次数至多为$t / b \leq \sqrt t$。对这个$r$，*列表*$\Lambda$按时间顺序，从左到右记录每个被跨越的边界，以及$M$在穿越时的状态。它还标出头开始所在的片段。该列表包含$O(\sqrt t)$个来自固定字母表的符号。

*检查一个片段。* 一个片段是两条相邻边界之间的带子部分，包含$b$个格子。给定一个列表后，机器在单个片段上模拟$M$，起始内容来自输入。在起始片段中，它从$M$的第一步开始。在右侧的片段中，头从左边边界进入，处于该处列出的第一个状态。另一侧情形对称。当头从某条边界离开时，其状态必须是该边界列出的下一个状态，随后它又以再下一个状态经同一条边界返回。这样，两条边界上的穿越顺序就被确定了。若某个状态有误或缺失，或结束时还有剩余条目，或步数超过$t$，检查即失败。若$M$在此片段内停止运行，则该片段*停机*；此时结束也不得留有剩余条目。

*所有列表。* 机器遍历所有$r$以及状态数至多为$\sqrt t$的所有列表，直到所有片段都通过检查且恰有一个片段停机。它在这个片段中给出$M$的答案。这样的列表一定存在，因为好的$r$所对应的真实列表能够通过检查。

答案是正确的。一个通过检验的列表也许并非真正的列表。但通过归纳法，在真头处于某一段时，该段的模拟会执行相同的步骤。初始时这一点成立。当真头从某段以状态 $q$ 离开时，检验发现该边界下一状态为 $q$。邻接段则在相同入口处等待，因此进入状态 $q$，并保留真运行离开时的内容。于是 $M$ 在检验中停止的段上停止。这样的段只有一个，因此答案就是真正的答案。

*空间。* 列表、一个片段和计数器占用$O(\sqrt t)$个格子。所以$A \in \mathrm{SPACE}(\sqrt T)$。2026年9月25日的一篇预印本声称，对于一条磁带，空间为$T^{2/5}$，忽略$\log T$的幂次@openai2026onetape。2026年12月24日，这一声明尚未经过同行评审。
:::

::: solution exr:spcx-count-calls
这些数字是$1, 17, 273, 4369, 69\,905$。在一个内部顶点上进行一次调用，会为它的两个子节点分别进行$2 \cdot 2 \cdot (p - 1) = 16$次调用。因此，数字$N_h$满足$N_0 = 1$和$N_{h+1} = 1 + 16 N_h$，从而得到$N_h = \frac{16^{h+1} - 1}{15}$。测试`TestRegisters`对随机树以及寄存器中的随机内容进行验证。高度为$h$的树有$2^{h+1} - 1$个顶点，因此时间复杂度约为树规模的四次方。

对于$p = 3$，取函数$f(x, y) = xy$，两个叶子上的比特为$0$和$0$，以及$X = Y = 1$、$Z = 0$。取$\lambda = 1$和$\lambda = 2$时，乘积$XY$是$1$，也是$4 = 1$。于是$Z$变成$-2 = 1$，但顶点的值是$0$。次数$2$不小于$p - 1 = 2$。
:::

::: solution exr:spcx-lean-sum
对所有$x$求和（包括$x = 0$），结果是$0$：交换两个求和次序，再用幂的和公式。然后把$x = 0$这一项移到等式另一边。

```lean
import Mathlib.Algebra.Polynomial.Eval.Degree
import Mathlib.FieldTheory.Finite.Basic

open Polynomial

theorem sum_eval (p : ℕ) [Fact p.Prime] (P : (ZMod p)[X]) (h : P.natDegree < p - 1) :
    ∑ x ∈ Finset.univ.erase 0, P.eval x = -P.eval 0 := by
  have all : ∑ x : ZMod p, P.eval x = 0 := by
    simp_rw [eval_eq_sum_range]
    rw [Finset.sum_comm]
    refine Finset.sum_eq_zero fun i hi => ?_
    have hi' := Finset.mem_range.mp hi
    rw [← Finset.mul_sum, FiniteField.sum_pow_lt_card_sub_one, mul_zero]
    rw [ZMod.card]
    omega
  rw [← Finset.sum_erase_add _ _ (Finset.mem_univ 0)] at all
  exact eq_neg_of_add_eq_zero_left all
```
:::
