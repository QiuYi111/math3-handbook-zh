---
title: 有解保证的搜索问题
---

每个$N \geq 2$都是素数的乘积，所以寻找因子的问题总是有解。本节说明这类问题很可能不是NP难的。首先我们需要短的证明来证明一个数是素数。

## 素数的证书

由费马小定理可知，对每个素数 $b^{p-1} \equiv 1 \pmod p$ 和每个满足 $p$ 不整除 @thm:fermat-little 的 $b$，有 $p$。19世纪，É. Lucas知道，只要知道一个 $g$ 以及 $p - 1$ 的素因子，就能证明 $p$ 是素数。1975年，V. R. Pratt注意到，如果每个素因子都具有同样的证明形式，那么这种证明会很简短 [@pratt1975]。通过根的个数计算可知，总存在一个合适的 $g$。

::: lemma lem:npcr-generator (模一个素数的生成元) {lean="none: reverse_lucas_primality is Part 2"}
设$p$是素数。

1. 次数为$d$的整系数多项式，若其首项系数不能被$p$整除，则它在模$p$的剩余类中至多有$d$个根。
2. 对每个整除$p - 1$的素数$q$，都存在一个$g$，满足$g^{p-1} \equiv 1$和$g^{(p-1)/q} \not\equiv 1 \pmod p$。
:::

::: proof
1. 对$d$作数学归纳。当$d = 0$时，没有根。设$d \geq 1$，并设$r$是$F$模$p$的一个根。对每个$i$，差值$X^i - r^i$都是$X - r$的倍数。因此$F(X) - F(r) = (X - r) \, G(X)$，其中$G$是整系数多项式，次数为$d - 1$，且首项系数相同。若$s$是另一个根，则$p$整除$(s - r) \, G(s)$，但不整除$s - r$。由欧几里得引理（@thm:euclid-lemma）可知，$s$是$G$的根。所以$F$至多有$1 + (d - 1)$个根。

2. 当$p = 2$时取$g = 1$。否则，设$q$是$p - 1$的一个素因子，设$q^e$是能整除$p - 1$的$q$的最高次幂。由第1部分可知，$X^{(p-1)/q} - 1$至多有$\frac{p-1}q < p - 1$个剩余类是根。因此存在$b_q$，使得$p$不整除$b_q^{(p-1)/q} \not\equiv 1$。设$c_q = b_q^{(p-1)/q^e}$。则
$$ c_q^{\,q^e} \equiv 1 \quad \text{and} \quad c_q^{\,q^{e-1}} \not\equiv 1 \pmod p . $$ {#eq:npcr-prime-power-order}
设$g$为所有整除$p - 1$的素因子$q$对应的$c_q$之积。则$g^{p-1} \equiv 1$。现固定$q$。对每个其他素因子$q'$，指数$\frac{p-1}q$仍是$q'$的完整次幂的倍数，所以$c_{q'}^{(p-1)/q} \equiv 1$。因此$g^{(p-1)/q} \equiv c_q^{(p-1)/q} = a^s$，其中$a = c_q^{\,q^{e-1}}$，且$s = \frac{p-1}{q^e}$。若它等于$1$，则$a^s \equiv 1$且$a^q \equiv 1$。由于$q$不整除$s$，存在整数$i, j$满足$is + jq = 1$，于是$a \equiv (a^s)^i (a^q)^j \equiv 1$，这与@eq:npcr-prime-power-order矛盾。
:::

::: proposition prop:npcr-pratt (普拉特证书) {lean="none: in Mathlib as lucas_primality"}
设$M \geq 2$，并设$g$是整数，对每个整除$M - 1$的素数$q$，都有$g^{M-1} \equiv 1$和$g^{(M-1)/q} \not\equiv 1 \pmod M$。则$M$是素数。
:::

::: proof
设$k \geq 1$是使$g^k \equiv 1 \pmod M$成立的最小指数。带余除法表明，$k$整除$M - 1$。若$k < M - 1$，则某个素数$q$整除$\frac{M-1}k$，所以$k$整除$\frac{M-1}q$，于是$g^{(M-1)/q} \equiv 1$，矛盾。因此$k = M - 1$，且各幂$g^0, g^1, \dots, g^{M-2}$模$M$互不相同。它们是$M - 1$个剩余类，且没有一个是$0$。所以除$0$外，每个剩余类都是$g$的幂，且有逆元。若$d$是$M$的因数，且$1 < d < M$，则它在模$M$下没有逆元。所以$M$是素数。
:::

因数$q$必须是素数。所以每个奇素数$q$都有自己的证书，依此类推。这给出了一棵素数树。设$\nu(p)$为它的节点数，其中素数$2$不需要节点。我们断言：$\nu(p) \leq \log p$对每个奇素数$p$成立。若$p - 1$的奇素因子（计重数）为$q_1, \dots, q_k$，则$2 q_1 \cdots q_k \leq p - 1$。由归纳法得$\nu(p) \leq 1 + \sum_i \log q_i \leq 1 + \log \frac{p-1}2 < \log p$。每个节点存放$p$、$g$和$p - 1$的因数，共占$O(\log p)$位。所以整个证书共有$O(\log^2 p)$位。幂用反复平方计算，因此验证耗时是$\log p$的多项式。

## 因式分解

设$\mathrm{FACTOR}$是所有这样的数对$\langle N, d \rangle$的集合：满足$N \geq 1$，且$N$有因数$e$满足$1 < e \leq d$。数用二进制表示。

::: proposition prop:npcr-factoring (因式分解对两个答案都有简洁的证明。) {lean="none: not in Mathlib"}
$\mathrm{FACTOR} \in \mathrm{NP} \cap \mathrm{coNP}$。如果$\mathrm{FACTOR}$是 NP-完全的，那么$\mathrm{NP} = \mathrm{coNP}$。
:::

::: proof
*回答“是”。*证书是$e$。验证者做除法。

*回答“否”。*证书由素数$p_1, \dots, p_k$组成，满足$N = p_1 \cdots p_k$，并且每个素数各有一份普拉特证书。验证者做乘法，检查证书，并检查是否所有$p_i > d$成立。由于$k \leq \log N$，这一切都在多项式时间内完成。对每个$N \geq 2$，由@lem:npcr-generator存在一份证书。它证明答案是“否”：每个$N$的因数$e > 1$都有素因子，由唯一分解定理（@thm:fundamental-theorem-arithmetic），这个素因子是$p_i$之一。所以$e \geq p_i > d$。当$N = 1$时，答案总是“否”。

*NP-完全性。*假设每个$A \in \mathrm{NP}$都可通过某个$f$归约到$\mathrm{FACTOR}$。同一个$f$把$A$的补集归约到$\mathrm{FACTOR}$的补集，而后者属于$\mathrm{NP}$。所以$\mathrm{coNP} \subseteq \mathrm{NP}$，再取补集得$\mathrm{NP} \subseteq \mathrm{coNP}$。
:::

::: example ex:npcr-10403 (没有小于等于100的因数)
我们证明$\langle 10\,403, 100 \rangle \notin \mathrm{FACTOR}$。证书以$10\,403 = 101 \cdot 103$开头，且两个因数都大于$100$。

| 素数 $p$ | $p - 1$ | $g$ | $g^{(p-1)/q}$ 模 $p$ 的幂 |
| --- | --- | --- | --- |
| $101$ | $2^2 \cdot 5^2$ | $2$ | $2^{50} \equiv 100$, $2^{20} \equiv 95$ |
| $5$ | $2^2$ | $2$ | $2^2 \equiv 4$ |
| $103$ | $2 \cdot 3 \cdot 17$ | $5$ | $5^{51} \equiv 102$, $5^{34} \equiv 56$, $5^6 \equiv 72$ |
| $3$ | $2$ | $2$ | $2^1 \equiv 2$ |
| $17$ | $2^4$ | $3$ | $3^8 \equiv 16$ |

每行还要检查$g^{p-1} \equiv 1$，`examples/D14/npsets/pratt.go`也是如此。证书有$O(\log^2 N)$位数字，但试除法可能需要$\sqrt N$步。
:::

## TFNP类

::: definition def:npcr-tfnp (类 TFNP) {lean="none: not in Mathlib"}
设$R$是可以在多项式时间内判定的一组词对，设$p$为一个多项式。假设对于每一个$x$，都存在一个$y$，满足$|y| \leq p(|x|)$和$(x, y) \in R$。**类TFNP**包含所有此类$R$的搜索问题：给定$x$，找出某个$y$，满足$|y| \leq p(|x|)$和$(x, y) \in R$。

$R$的一个*求解器*是把每个$x$映射到这样一个$y$的函数。搜索问题$R$是*NP-难的*，如果存在一台机器$M$，它能借助$R$的任意求解器$s$，在多项式时间内判定$\mathrm{SAT}$，且对所有求解器用同一个时间界。它可以写出词$x$，并一步得到答案$s(x)$。
:::

因式分解属于$\mathrm{TFNP}$：取“一个数及其素因子列表”这样的数对，并附带证书。一般地，解的存在性由某个定理保证。

::: example ex:npcr-odd-vertex (另一个奇度顶点)
在有限图中，奇度顶点的个数是偶数。所以，如果已知一个奇度顶点，就还有另一个。设顶点是长度为$n$的词。输入包含一台小型机器，用来计算一个顶点的邻居列表，以及一个以按键次数计的时间界。只计列表中的前两个词，并且一条边只有在两端互相指认对方时才成立。于是该图由路径和圈组成，奇度顶点是路径的端点。我们可以像@fig:npcr-tfnp中那样，从已知的端点走到另一个端点。但这条路径可能有几乎$2^n$个顶点，目前还不知道多项式时间的做法。如果输入不是这种形式，或给定的顶点不是奇度顶点，那么每个词都算作一个解。所以该问题属于$\mathrm{TFNP}$。
:::

::: figure fig:npcr-tfnp {fig=d14-npcr-tfnp width=0.8}
由$4$位词（共$16$个）构成的图，其中每个顶点至多有两个邻居。已知顶点$0000$的度为$1$，其路径的另一端$1101$是一个解。第二条路径的两个端点也是解，但从$0000$出发走永远找不到它们。
:::

::: proposition prop:npcr-tfnp (TFNP中的问题可能不是NP难的。) {lean="none: not in Mathlib"}
如果$\mathrm{TFNP}$中某个问题是 NP-难的，那么$\mathrm{NP} = \mathrm{coNP}$。
:::

::: proof
设$R$为该问题，对应多项式$p$，设$M$借助$R$的任意求解器判定$\mathrm{SAT}$。我们为不可满足的公式给出证书。$\varphi$的证书是一列答案$y_1, \dots, y_k$。验证者用$M$运行$\varphi$。当$M$提出第$i$个问题$x_i$时，验证者检查$|y_i| \leq p(|x_i|)$和$(x_i, y_i) \in R$，若$x_i = x_l$之前问过，还检查$y_i = y_l$。然后它用答案$y_i$继续运行。若所有检查都通过，且$M$说明$\varphi$不可满足，则接受。这一过程在多项式时间内完成。

如果$\varphi$不可满足，取任意求解器$s$。其解答列表构成一个证书。反之，设验证器接受某个列表。这些解答属于某个求解器，因为每个其他词都有解。使用这个求解器$M$可得到正确答案。因此$\varphi$不可满足。

所以$\mathrm{SAT}$的补集属于$\mathrm{NP}$，和前面一样，可得$\mathrm{NP} = \mathrm{coNP}$。
:::

此命题及类$\mathrm{TFNP}$归功于 N. Megiddo 和 C. H. Papadimitriou [@megiddopapadimitriou1991]。

搜索问题之间的*归约*把输入映射为输入，把解映射回解，两者都在多项式时间内完成。Papadimitriou 的类$\mathrm{PPAD}$[@papadimitriou1994a]包含所有能归约到@ex:npcr-odd-vertex的带方向边版本的搜索问题。每个顶点至多有一条入边和一条出边，已知一个没有入边的起点，要求找出另一个终点。

J. F. Nash 证明了每个有限博弈都有均衡：一组随机策略的选择，使得任一玩家单独改变策略时都不会获益。C. Daskalakis、P. W. Goldberg 和 C. H. Papadimitriou [@daskalakis2009]，以及 X. Chen、X. Deng 和 S.-H. Teng [@chendengteng2009]，对两人博弈证明了寻找均衡是$\mathrm{PPAD}$-完全的。对三个或更多玩家，人们求一个好的近似解，因为数值可能不是有理数。这里不给出证明。截至2026年12月24日，这类问题是否有多项式时间算法仍是未知的。

@prop:npcr-tfnp的证明可以相对化：验证者运行$M$并检验数对，两者都可以使用预言机。

::: check chk:npcr-tfnp
1. 验证用$g = 3$和@prop:npcr-pratt不能证明$13$是素数。用$g = 2$能证明吗？
2. 为什么@prop:npcr-tfnp的证明中的验证者必须检查相同的问题得到相同的答案？
3. 在如@ex:npcr-odd-vertex那样的图中，按同样的论证，“找出从已知顶点出发的路径的另一端”这个问题是否属于$\mathrm{TFNP}$？
:::
