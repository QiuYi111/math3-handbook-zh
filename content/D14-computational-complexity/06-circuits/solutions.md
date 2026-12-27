---
title: 答案与解法
---

## 自测

::: answer chk:ckts-opening
1. 奇偶性$a \oplus b \oplus c$在一位或三位比特为$1$时为$1$。因此该函数为$(a \oplus b \oplus c) \wedge \neg (a \wedge b)$。它的门包括两个$\oplus$门、一个$a \wedge b$门和一个$u \wedge \neg v$门。
2. 函数$0, 1, a, b$不需要门。其余$12$个函数各是某一种门的类型。
3. 不含变量：$2$个函数。恰含一个变量：$3 \cdot 2 = 6$。恰含两个变量：$3 \cdot 10 = 30$。因此$256 - 38 = 218$个函数依赖于全部三个变量。
:::

::: answer chk:ckts-classes
1. 一个电路或一个建议词，必须适用于某一长度的所有$x$。如果建议可以依赖于$x$，那么一个字母“$x \in A$”就够了，所有集合都会属于该类。
2. 对$n = 0$，常数是$1$；对$n = 1$，常数是$0$；对$n = 2$，门是$x_1 \oplus x_2$。
3. 字母$x_{j+1}$位于单元格$j$中。在$t$步内，磁头只能看到单元格$j \leq t$，因此$x_{t+1}$之后的字母不起作用，电路不使用这些输入。
:::

::: answer chk:ckts-machines
1. $K_1$是第$1$步之前的快照。它包含初始状态、一个空格和$x_1$，因此依赖于$x_1$。快照$K_2$依赖于$x_2$，而$K_3$依赖于$x_1$、$x_2$和$x_3$。
2. 若误差为$\frac13$，则只能得到$\frac23 - \frac16 = \frac12$，这不超过一半。若先把$M$的误差降到小于$\delta$（@thm:bppr-amplification），那么每个不超过$\frac12 - \delta$的常数都行。因此，每个小于$\frac12$的常数都足够。
3. $2^{3 \cdot 10} = 1024^3 \approx 1.07 \cdot 10^9$轮。
:::

::: answer chk:ckts-counting
1. 数字$N(n, S)$表示没有输出选择的门列表数量。如果输出可以是任意节点，则会多出一个因子$n + 2 + S$。
2. $5 < 2^k \leq 10$给出$k = 3$。于是$2^{2^k} = 256$，且$2^{n-k} = 2^{17} = 131\,072$。所以几乎所有门都属于选择部分。
3. 有一个函数大小超过$3$且最多为$6$。表格显示有$24$个大小为$4$的函数。
:::

::: answer chk:ckts-karp-lipton
1. 并集界给出$2^n \cdot \frac13$，当$n \geq 2$时它至少为$1$。因此它什么也说明不了。
2. 先看$u = 1$：对，因为$z = 10$和$z = 11$都成立。再看$u = 11$：对。所以$z = 11$。
3. 如果电路总是回答“是”，那么它对每个$x$都能通过，公式对所有$x$都为真。
:::

::: answer chk:ckts-kannan
1. 公式中的量词是“对所有$j$”。对某个$j$，测试比较一个条目，这个条目由$j$和$x$中至多一个字母算出。
2. $C'$在第二块，与$\forall$一起；$D'$在第三块，与$\exists$一起。因此，在知道$C'$时选择$D'$。
3. 第二个：$\mathrm{NP} = \mathrm{P} \subseteq \mathrm{P/poly}$。
:::

::: answer chk:ckts-depth
1. 至多$2d$位：每一层的方向，加上第一个节点的值。
2. 使用$4 \to 5$、步数至多两步的路径对应的条目为：$M_1[4, 5]$、$M_1[3, 5]$和$M_1[4, 6]$。它们都变为$0$。
3. 一个处理器必须依次计算所有门。其时间至少等于规模，而规模可能是一个高次多项式。
:::

::: answer chk:ckts-barrington
1. $x \vee y = \neg (\neg x \wedge \neg y)$。因为$\beta \alpha \beta^{-1} \alpha^{-1} = \gamma^{-1}$，列表$(x, e, \beta)$、$(y, e, \alpha)$、$(x, e, \beta^{-1})$、$(y, e, \alpha^{-1})$用$\gamma^{-1}$计算$\neg x \wedge \neg y$。对于否定，把最后一条指令改为$(y, \gamma, \alpha^{-1} \gamma)$。长度为$4$。
2. 它是$\alpha \beta \alpha^{-1} \beta^{-1}$的逆，因此它是$\gamma^{-1} = (1\,4\,5\,2\,3)$。
3. 对于一个门，我们需要其节点的列表，循环为$p$、$q$、$p^{-1}$和$q^{-1}$；对于否定，循环为$\sigma^{-1}$。这些是不同于$\sigma$的其他循环。
:::

::: answer chk:ckts-small-depth
1. $(x_1 \wedge \neg x_2 \wedge \neg x_3) \vee (\neg x_1 \wedge x_2 \wedge \neg x_3) \vee (\neg x_1 \wedge \neg x_2 \wedge x_3) \vee (x_1 \wedge x_2 \wedge x_3)$，有$2^{3-1} = 4$个合取项。
2. 按门电路进行归纳：如果一个输入从$0$变为$1$，那么没有任何节点从$1$变为$0$，因为$\wedge$和$\vee$各自的所有节点都具有这一性质。
3. $\mathrm{NC} \subseteq \mathrm{P}$，因为$\mathrm{CVP} \in \mathrm{P}$。
:::

::: answer chk:ckts-link-solvable
1. 这个群$V = \{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\}$。它是可交换的，因此其所有元素的交换子都是$e$。
2. 是的。按从左到右相乘，$p = (1\,2\,3)$和$q = (3\,4\,5)$得到$p \, q \, p^{-1} q^{-1} = (2\,3\,5)$。给每个点重新命名，就得到其他每个3-循环。所以3-循环也成立。
:::

## 练习题

::: solution exr:ckts-adder
这些数的各位分别为$a_0, \dots, a_{n-1}$和$b_0, \dots, b_{n-1}$，其中$a_0$和$b_0$是最低位。在最低位，和的数字是$a_0 \oplus b_0$，进位是$c_1 = a_0 \wedge b_0$。这些是$2$个门。在第$i \geq 1$位有进位$c_i$。计算$d = a_i \oplus b_i$和数字$d \oplus c_i$。下一个进位是$a_i, b_i, c_i$的多数。由@eq:ckts-majority可知，它是$(d \wedge (b_i \oplus c_i)) \oplus b_i$，这还需要$3$个门。所以第$i$位有$5$个门。最后的进位是最高位数字。合起来共$2 + 5(n - 1) = 5n - 3$个门。
:::

::: solution exr:ckts-all-variables
取一个计算$f$、门数最少的电路，门数为$s$。若$s = 0$，则$f$是常量或输入，所以$n = 1$成立。设$s \geq 1$。输出是一个门。除输出外，每个门都是另一个门的节点，否则可以删去它。每个输入都是某个门的节点，因为$f$依赖于它。所以至少要用$n + s - 1$个节点位置。总共有$2s$个位置。因此$n + s - 1 \leq 2s$，从而$s \geq n - 1$。
:::

::: solution exr:ckts-parity
（a）门$x_1 \oplus x_2$、$(x_1 \oplus x_2) \oplus x_3$等是$n - 1$个门。奇偶性依赖于所有变量，所以@exr:ckts-all-variables给出下界。

(b) 所有输入的合取与析取也依赖于所有变量，且$n - 1$门计算它们。

（c）对$d$作归纳可知，深度为$d$的节点最多依赖$2^d$个输入。所以深度至少为$\lceil \log n \rceil$。平衡树用$n - 1$个门就能达到这个深度。
:::

::: solution exr:ckts-undecidable
（a）对每个自然数集合$M$，由@prop:ckts-tally可知，$\{1^m : m \in M\}$属于$\mathrm{P/poly}$。集合$M$有不可数多个。机器由一个词给出，所以机器只有可数多个。

（b）对$n \geq 6$，令$f_n$为$n$个变量的函数，其规模大于$2^n / (2n)$（@thm:ckts-shannon）。令$A$为所有满足$f_n(x) = 1$、长度为$n \geq 6$的词$x$组成的集合。对每个$k$，对所有充分大的$n$，都有$2^n / (2n) > n^k + k$，所以没有多项式大小的族能判定$A$。
:::

::: solution exr:ckts-exp-hard
设$n \geq 6$，$N = 2^n$，$S = \lfloor 2^n / (2n) \rfloor$。把长度为$N$的词$w$看作$n$个变量的函数$f_w$的真值表。若没有至多用$S$个门计算$f_w$的电路，就称$w$是*难*的。由@thm:ckts-shannon知存在一个难词。令$w_n$为按词序排列的第一个难词。

设$T$是所有满足$N = 2^n$、$n \geq 6$和$|j| = n$的$\langle 1^N, j \rangle$的集合，其中$w_n$在位置$j$处的字母为$1$。这里$C$和$C'$是最多包含$S$个门的电路，$w, w'$是长度为$N$的字。条件是存在一个$w$，其在该位置具有此字母，且对于所有$C$和$w'$，存在一个$C'$，具有两个性质：$C$不计算$f_w$，而$w' \geq w$或$C'$计算$f_{w'}$。这些码的长度为$O(S \log N) = O(N)$。要检验一个电路是否计算给定的表，机器需检查$N$个点，所需时间关于$N$是多项式时间。因此$T \in \Sigma_3^p$。

由@exr:phie-p-np，$\mathrm{P} = \mathrm{NP}$推出$\mathrm{PH} = \mathrm{P}$。所以一台机器在$N$的多项式时间内判定$T$。令$A$为所有满足$|x| = n \geq 6$和$\langle 1^{2^n}, x \rangle \in T$的$x$组成的集合。一台机器写出$1^{2^n}$，并在时间$2^{O(n)}$内判定它，所以$A \in \mathrm{E}$。在长度$n$上，集合$A$就是函数$f_{w_n}$，所以每个电路都有多于$S$个门。门数是大于$S$的整数，所以它大于$2^n / (2n)$。
:::

::: solution exr:ckts-formula-depth
*叶子。* 删去不指向输出的门。其余的门有$2s$个节点位置，其中$s - 1$个放门。所以公式是一个至多有$s + 1$个叶子的树，叶子是输入或常量。若一个门有一个常量节点，就用常量、它的另一个节点或另一个节点的否定来替换这个门。否定并入下一个门的类型。这样处理后，公式中不再有常量，所有门都依赖它的两个节点，也许最后输出被否定。如果函数是常量，深度$0$就够了。

*断言。* 这种公式若有$L \leq (3/2)^j$个叶子，就有深度至多$2j$的电路，最多只差输出取反。当$L = 1$时，公式就是一个变量，深度$0$就够了。设$L \geq 2$，则$j \geq 1$。从输出向下走，总是走向叶子较多的节点，直到某个节点$G$至多有$\frac23 L$个叶子。前一个节点多于$\frac23 L$个叶子，所以$G$至少有它的一半，多于$\frac13 L$。令$F_1$和$F_0$分别为把$G$换成$1$和$0$后得到的无常量公式。它们的叶子数少于$\frac23 L$。该函数为
$$ (G \wedge F_1) \vee (\neg G \wedge F_0) . $$
对$G$作归纳，$F_1$和$F_0$都有深度至多$2(j - 1)$的电路，至多差取反，而下一个门包含这些取反。所以深度至多$2(j-1) + 2 = 2j$。

由$L \leq s + 1$，取$j = \lceil \log_{3/2} (s + 1) \rceil$，最后再取反至多增加$1$。
:::

::: solution exr:ckts-monotone-cvp
$\mathrm{MCVP} \in \mathrm{P}$，因为机器可以求值电路。为证明难解性，把$\mathrm{CVP}$归约到它（@thm:ckts-cvp，@prop:spcx-log-composition）。给定$\langle C, x \rangle$。新电路对$C$的每个节点$u$放两个节点$u^+$和$u^-$，分别取值$u$和$\neg u$。对输入$x_i$，这两个都是输入，新输入字是$x$后接所有字母取反后的字。对常量，它们就是两个常量。

对于一个门$u = o(v, w)$写出$v^1 = v^+$和$v^0 = v^-$。然后$u^+$是所有满足$o(a, b) = 1$的$(a, b)$上的项$v^a \wedge w^b$的析取，而$u^-$与$o(a, b) = 0$相同。我们为每个使用四个门$\wedge$和三个门$\vee$，未使用的空位填入常数$0$。因此每个门变成一个由$14$个门组成的块，新节点的编号明确给出。该机器只需要少数计数器，因此这种约简可在对数空间内完成。输出是$u^+$，对应于$C$的输出$u$。所有不是形式为$\langle C, x \rangle$的词都导向$\mathrm{MCVP}$之外的一个固定词。
:::

::: solution exr:ckts-bpp-advice
修正 $n$ 和 $a = a_n$。对于输入 $\langle x, a \rangle$ 与 $|x| = n$，运行 $M$ 共 $k = 18(n + 1)$ 次，每次使用新的硬币，并取多数结果。如同 @thm:bppr-amplification 的证明，具有优势 $\frac16$ 时，对于固定的 $x$，多数结果错误的概率至多为 $e^{-2k/36} = e^{-(n + 1)} < 2^{-n}$。由并集界限可知，存在一个单词 $r_n$，对于所有 $k$ 次运行中的硬币，都能对所有长度为 $n$ 的 $2^n$ 单词 $x$ 给出正确答案。取配对 $\langle a_n, r_n \rangle$ 作为建议。其长度为多项式，且确定性机器可使用硬币 $r_n$ 完成 $k$ 次运行。因此 $A \in \mathrm{P/poly}$ 由 @thm:ckts-advice 得出。对配对 $\langle x, a \rangle$ 与另一单词 $a$ 的错误不产生影响。
:::

::: solution exr:ckts-conp-advice
设$A \in \Pi_3^p$，即对某个集合$K \in \mathrm{coNP}$，有$x \in A \iff \forall u \, \exists v \; \langle x, uv \rangle \in K$，其中词$u, v$的长度是多项式。由假设，存在$D \in \mathrm{P}$、多项式$q$和词$a_m$，使得$s \in K \iff \exists t \; \langle s, \langle a_{|s|}, t \rangle \rangle \in D$。这里$t$的长度固定，是$|s|$的多项式，且可以假设$|a_m| = q(m)$。令$m$是对给定的$x$，词$\langle x, uv \rangle$的长度。

称长度为$q(m)$的词$a$为*正确*的，如果对所有长度为$m$的词$s$：$s \in K$当且仅当$\exists t \; \langle s, \langle a, t \rangle \rangle \in D$。也就是说：对所有$s$，($s \notin K$或$\exists t \dots$)且($s \in K$或$\neg \exists t \dots$)。第一个括号是$\exists$形式，第二个括号是$\forall$形式。所以“$a$正确”是$\forall \exists$形式。因此
$$ x \in A \iff \exists a \, \bigl[ a \text{ is correct, and } \forall u \, \exists v \, \exists t \; \langle \langle x, uv \rangle, \langle a, t \rangle \rangle \in D \bigr] . $$
括号中的两部分都是$\forall \exists$形式，所以$A \in \Sigma_3^p$。所以$\Pi_3^p \subseteq \Sigma_3^p$，从而由@thm:phie-collapse得$\mathrm{PH} = \Sigma_3^p$。
:::

::: solution exr:ckts-pspace
设 $A \in \mathrm{PSPACE}$。一台具有单条磁带的机器以多项式空间判定 $A$：一个单元存储所有磁带的符号以及读写头的标记。因此它停留在单元 $|j| \leq r(n)$ 内，并在 $t = 2^{r(n)}$ 步内停止，其中 $r$ 为多项式。只使用这些单元，套用 @thm:ckts-meyer 的证明。所有 $R(i, j)$ 的比特构成的集合 $B$ 现在属于 $\mathrm{PSPACE}$，因为一台机器运行 $i$ 步，并使用一个 $r(n) + 1$ 位的计数器。根据假设，多项式规模的电路判定 $B$。@thm:ckts-meyer 的证明中的公式具有形式 $\exists \forall$，因此 $A \in \Sigma_2^p$。包含关系 $\Sigma_2^p \subseteq \mathrm{PSPACE}$ 即 @exr:phie-ph-pspace。
:::

::: solution exr:ckts-nc-closed
设 $f$ 为约简，设 $|f(x)| \leq r = n^k + k$ 对 $|x| = n$ 成立。考虑所有满足以下条件的词构成的集合 $x \, 1^h \, 0^{r - h} \, 1$，即满足 $h \leq r$ 且 $f(x)$ 的第 $h$ 个字母存在且为 $1$，或满足 $|f(x)| = h$ 的词。一台机器由长度求出 $n$，计算 $f(x)$ 并计数，因此这两个集合都在 $\mathrm{L} \subseteq \mathrm{NC}^2$ 中（@thm:ckts-nl-nc）。如果固定除 $x$ 之外的所有字母，那么对每个 $h \leq r$，都得到关于 $f(x)$ 的第 $h$ 个字母的深度为 $O((\log n)^2)$ 的电路，以及测试 $|f(x)| = h$ 的电路。

设 $C_h$ 为 $B$ 和长度 $h$ 的电路，其深度为 $O((\log r)^i) = O((\log n)^i)$。$A$ 的电路如下：
$$ \bigvee_{h = 0}^{r} \bigl( |f(x)| = h \, \wedge \, C_h(\text{the letters } 1, \dots, h \text{ of } f(x)) \bigr) , $$
用平衡树实现析取。深度为 $O((\log n)^2 + (\log n)^i + \log n)$。所有部分都是对数空间一致的，因此 $A \in \mathrm{NC}^{\max(i, 2)}$。
:::

::: solution exr:ckts-matrix-product
两个矩阵乘积的元素为 $\bigoplus_{k=1}^n a_{ik} b_{kj}$。这包括一层 $\wedge$ 门 $n$，以及由 $n - 1$ 门 $\oplus$ 组成的平衡树，因此深度为 $1 + \lceil \log n \rceil$，规模为 $n^2 (2n - 1)$。矩阵乘法满足结合律。因此，由 $n - 1$ 次乘法和 $\lceil \log n \rceil$ 层组成的平衡树可计算全部 $n$ 个矩阵的乘积。其深度为 $\lceil \log n \rceil (1 + \lceil \log n \rceil)$，规模为 $(n - 1) n^2 (2n - 1)$。
:::

::: solution exr:ckts-a-four
(a) 把 $\{1, 2, 3, 4\}$ 分成两对有三种分法：$12|34$、$13|24$ 和 $14|23$。每个 $p \in A_4$ 都置换这三个对象。把这个置换记作 $h(p)$。于是 $h(pq) = h(p) h(q)$。群 $A_4$ 由 $e$、三个两两不相交的对换之积以及八个 3-循环组成。前四个元素保持每种分法不变，因此 $h(p) = e$。一个 3-循环循环地置换三个分法。所以 $h$ 的取值只能是单位元或三个对象的两个旋转之一，而它们彼此可交换。因此 $h(p \, q \, p^{-1} q^{-1}) = e$，且 $p \, q \, p^{-1} q^{-1}$ 是前四个元素之一。

(b) 设 $X$ 是这样的集合。$X$ 中的每个元素都是交换子，因此由 (a) 可知，它是两个不相交对换的乘积。这些乘积彼此可交换。所以 $X$ 中元素的每个交换子都等于 $e$，但 $e \notin X$。因此 $X$ 是空集。
:::

::: solution exr:ckts-log-advice
设 $\varphi$ 是含 $m$ 个变量的公式。对所有满足 $|u| \leq m$ 的 $u$，词 $w_u = \langle \varphi, u \, 1 \, 0^{m - |u|} \rangle$ 的长度都是 $N = 2 |\varphi| + m + 3$。因此，一个提示词 $a_N$ 适用于所有这些问题。

机器尝试所有满足 $|a| \leq c \log N + c$ 的词 $a$。这样的词少于 $2^{c+1} N^c$ 个。对每个 $a$，它执行 @thm:ckts-karp-lipton 的搜索：从空词 $u$ 开始，若 $\langle w_{u1}, a \rangle \in D$，则添加 $m$ 次字母 $1$，否则添加字母 $0$。然后检验长度为 $m$ 的词 $u$ 是否满足 $\varphi$。只要对至少一个 $a$ 成立，它就接受。

如果机器接受，则它已看到一个满足赋值。如果 $\varphi$ 可满足，那么用 $a = a_N$ 的搜索会找到一个。所用时间为多项式。因此 $\mathrm{SAT} \in \mathrm{P}$ 且 $\mathrm{P} = \mathrm{NP}$。机器不知道哪个 $a$ 是正确的，但错误的 $a$ 不能骗过它。
:::

::: solution exr:ckts-kannan-both
(a) 在证明的第一种情形中，由 @prop:phie-rules 的第 2 部分可得 $A = \mathrm{SAT} \in \mathrm{NP}$ 和 $\mathrm{NP} = \Sigma_1^p \subseteq \Sigma_2^p \cap \Pi_2^p$。在第二种情形中，有 $\mathrm{PH} = \Sigma_2^p$。类 $\mathrm{PH}$ 对补集封闭，所以 $\Pi_2^p = \Sigma_2^p$ 也成立，且 $L_k$ 同时属于两者。

(b) 假设 $\mathrm{P} = \mathrm{NP}$。那么由 @exr:phie-p-np 可得 $\Sigma_2^p = \mathrm{PH} = \mathrm{P}$。这个 $k$ 的 @thm:ckts-kannan 构成的集合 $A$ 属于 $\mathrm{P}$。但对任意 $c$，都不存在门数至多为 $c \, n^k + c$ 的电路能判定它。这与假设矛盾。
:::

::: solution exr:ckts-two-ones
当 $n = 2$ 时，该函数为 $x_1 \wedge x_2$，需要 $1$ 个门。设 $n \geq 3$，并设命题对 $n - 1$ 成立。取 $T_n$ 的一个门数最少的电路。每个门都依赖于它的两个节点，并通向输出，且其节点都不是常量，否则可以去掉一个门。在第一个门 $g$ 中，两个节点都是输入，即 $x_i$ 和 $x_j$，且 $i \neq j$。

*其中一个被再次使用。* 假设 $x_i$ 和 $x_j$ 只是 $g$ 的节点。那么该电路仅通过一个比特 $g(x_i, x_j)$ 来依赖 $(x_i, x_j)$。因此 $(x_i, x_j)$ 的四种取值至多给出其余 $n - 2 \geq 1$ 个变量的两个不同函数。但对 $T_n$，它们却给出三个：取 $00$ 得到“至少两个 1”，取 $01$ 得到“至少一个 1”，取 $11$ 得到常数 $1$。矛盾。因此，设 $x_i$ 是 $g$ 和另一个门 $h$ 的节点。

*两个门消失。* 令 $x_i = 0$。此时电路计算其余变量上的 $T_{n-1}$。门 $g$ 和 $h$ 各有一个常量节点，所以每个门要么是常量，要么是其另一个节点，要么是该节点的否定。我们把这两个门去掉。复制被替换为节点本身，否定则并入使用它的门的类型。唯一的问题是，若 $h$ 是输出门，则输出处出现否定。此时输出为 $\neg u$，其中 $u$ 是节点。节点 $u$ 是一个门，因为 $T_{n-1}$ 不是变量的否定。没有其他通向输出的门使用 $u$，所以可以把 $u$ 的类型改为它的否定。

因此 $T_{n-1}$ 有一个少两个门的电路。由归纳假设，$T_n$ 的电路至少有 $2 + 2(n - 1) - 3 = 2n - 3$ 个门。
:::

::: solution exr:ckts-compute
(a) 不。使用所有 $16$ 种类型时，对于 $256$ 个函数中的每一个，`Formulas` 给出的数值都与 `Least` 相同。

(b) 其余 $14$ 种类型的计数如下：

| 门 | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 函数 | $5$ | $27$ | $64$ | $30$ | $80$ | $32$ | $0$ | $16$ | $0$ | $2$ |

奇偶性及其否定就是需要 $9$ 个门的那两个函数。如果值可以重复使用，则只需 $6$ 个这种类型的门，每种 $\oplus$ 用三个。
:::

::: solution exr:ckts-lean
有描述的函数是 `eval` 的像，所以至多有 $|D|$ 个。加上其余函数，就得到全部 $2^{2^n}$ 个函数。

```lean
import Mathlib.Data.Fintype.BigOperators

open Finset Classical in
theorem half_hard {n : ℕ} {D : Type*} [Fintype D]
    (eval : D → (Fin n → Bool) → Bool) (h : 2 * Fintype.card D < 2 ^ 2 ^ n) :
    2 ^ 2 ^ n < 2 * #{f : (Fin n → Bool) → Bool | ∀ d, eval d ≠ f} := by
  have hall : Fintype.card ((Fin n → Bool) → Bool) = 2 ^ 2 ^ n := by simp
  have hsplit := card_filter_add_card_filter_not
    (s := (univ : Finset ((Fin n → Bool) → Bool))) (fun f => ∃ d, eval d = f)
  have hle : #{f : (Fin n → Bool) → Bool | ∃ d, eval d = f} ≤ Fintype.card D := by
    have : ({f : (Fin n → Bool) → Bool | ∃ d, eval d = f} : Finset _) = univ.image eval := by
      ext f; simp
    rw [this]
    exact card_image_le
  rw [card_univ, hall] at hsplit
  simp only [not_exists] at hsplit
  simp only [ne_eq]
  omega
```

对于 @thm:ckts-shannon，取 $D$ 为 @eq:ckts-count 所计数的 $S$ 个门的列表。
:::
