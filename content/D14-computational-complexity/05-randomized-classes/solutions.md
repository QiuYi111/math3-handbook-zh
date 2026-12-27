---
title: 答案与解法
---

## 自我检测

::: answer chk:bppr-opening
1. $Dr$的每个元素都等于$r_1 + r_2 + r_3$。只有当$r = (0, 0, 0)$时，它才等于$0$。所以凭一个向量发现不了错误。
2. 对固定的$r \neq 0$，存在矩阵$D \neq 0$，使$Dr = 0$成立。知道$r$的对手可以选这样的$D$，得到$C = AB - D$。
3. 在$r_j$的十个取值中，至多有一个会使$(Dr)_i = 0$。因此测试检出错误的概率至少为$\frac{9}{10}$。
:::

::: answer chk:bppr-classes
1. 需要。运行机器$7$次，只要有一次接受就接受。漏掉一个$x \in A$的概率至多为$0.9^7 = 0.478\ldots < \frac12$。
2. 对$\mathrm{BPP}$和$\mathrm{ZPP}$：交换“接受”和“拒绝”两个答案。对$\mathrm{RP}$，两种接受条件不同。对$\mathrm{PP}$，值$\frac12$被分到了错误的一边。
3. 由马尔可夫不等式，其概率至多为$\frac{1}{10}$。
:::

::: answer chk:bppr-amplify
1. 误差至多为$\exp(-2k \cdot \frac{1}{16}) = e^{-k/8}$。当$k = 81$时，这小于$e^{-10}$。
2. 霍夫丁不等式需要独立变量。使用相同的硬币进行所有试验都会得到相同的结果，投票不会产生任何变化。
3. $Y = A$ 和 $N = \overline{A}$。
:::

::: answer chk:bppr-identity
1. 兰兰的门$x$，$x \times x$的平方，再平方一次，加上最后的门与$x$的和，得到$x^8 + x$。
2. 对于每个非零多项式，其常数项为$0$，例如$x_1$。
3. 模$1$的值始终为$0$，所以这一轮什么也找不到。定理不受影响，因为证明只统计$k$是质数且不整除$v$的轮次。
:::

::: answer chk:bppr-sigma-two
1. 若缺失的词是$a$，那么两个移位恰好漏掉同一个词，当且仅当$a \oplus u_1 = a \oplus u_2$，也就是$u_1 = u_2$。这样的情形共有$16$组，而$256$对移位共有这么多组。
2. 对于集合内的点，有$2^m \cdot m^{-m} < 1$；对于集合外的点，有$m \cdot |S_x| < 2^m$。
3. 该定理给出$\mathrm{NP} \subseteq \mathrm{BPP} \subseteq \Pi_2^p$。但$\mathrm{NP} \subseteq \Pi_2^p$没有任何前提也成立：在量化前缀中加一个$\forall$，其管辖部分不使用这个变量的取值。
:::

::: answer chk:bppr-walks
1. 矩阵的四个元素都是$1$，特征值为$2$和$0$。所以$\lambda(G) = 0$。
2. 矩阵只对无向图对称。间隙的证明用到标准正交的特征向量和平方和。另外，在有向图中，从可以到达$t$的顶点出发的随机游走可能离开该集合。
3. 一个块从上一个块结束的位置开始，而这个起点可以是$C$中的任意顶点。
:::

::: answer chk:bppr-expanders
1. $e(S, V) = d |S|$ 恰好成立，因为第一个界限中的根是 $0$。这便是 $d$-正则图的定义。
2. 否。第二个特征值$2 \cos \frac{2 \pi}{n}$趋于$2$，所以$\lambda / d$趋于$1$。
3. $n = 3$。九个顶点的编号是$0, \dots, 8$，以及$s_0 = s_1 = s_2 = s_3 = 2$、$s_4 = 1$。
:::

::: answer chk:bppr-gabber-galil
1. 在行中：$(0, 1)$、$(2, 1)$和两个$(1, 1)$，因为$2y + 1 = 3 \equiv 0$。在列中：$(1, 0)$、$(1, 2)$和两个$(1, 1)$。
2. 在$F(0, 0) = 0$中。点$(0, 0)$在所有映射下都映到自身，给它赋什么权重都没有帮助。
3. 只有最后一种情形的第1项大于$3.525$。此时$K(z) = \frac{3}{\sqrt 2} \cos \alpha + \frac{2}{\sqrt 2} \cos \beta$，所以$\alpha$和$\beta$接近$0$。这些点正是$|a|$和$|b|$相对$n$很小的点。
:::

::: answer chk:bppr-coins
1. 硬币数$L$至多为$3 \log n$，因此至多运行$n^3$次。
2. 共有$2^{(\log n)^2} = n^{\log n}$个硬币串，耗时约为$n^{\log n + 2}$。这比任何多项式都大。
3. 本章的定理推不出这一点。$\mathrm{PIT}$属于$\mathrm{coRP}$，但不知它是否对$\mathrm{BPP}$完备。
:::

::: answer chk:bppr-link-mixing
1. 它是$1$。一步之后，分布变成均匀分布。在时刻$0$，距离为$\frac12 > \frac14$。
2. 没有自环时，$G$可以是二分图，例如一条边，或一个偶数长度的环。这时随机游走每步都换到另一侧，其分布永远不会接近均匀分布。
:::

## 练习题

::: solution exr:bppr-freivalds-error
1. 在@prop:bppr-freivalds的证明中，固定除$r_j$以外的所有元素。$r_j$的$2^b$个取值中，至多有一个使$(Dr)_i = 0$成立。因此测试漏检错误的概率至多为$2^{-b}$。
2. 一次测试要做$3n^2$次乘法，即$3 \cdot 10^6$次，而做$30$次测试要做$9 \cdot 10^7$次。两者的误差都至多为$2^{-30}$。但取$b = 30$时，$Br$和$A(Br)$中的数多出$30$个二进制位。在字长为$64$位的计算机上，只要这些数还放得进一个字，取较大的$b$做一次测试就更快。
:::

::: solution exr:bppr-rp-closure
设机器为$M_A$和$M_B$。做并集时，让两台机器各自用新的随机位运行，只要有一台接受就接受。一个$x \in A \cup B$至少以概率$\frac12$被其中一台接受。不在两集合中的$x$永远不会被接受。

做交集时，让$M_A$运行两次，$M_B$也运行两次。只要$M_A$至少有一次接受，且$M_B$至少有一次接受，就接受。对于$x \in A \cap B$，这件事发生的概率至少为$\frac34 \cdot \frac34 = \frac{9}{16} > \frac12$。如果$x$不在某个集合里，则接受该集合的机器永远不会接受。
:::

::: solution exr:bppr-bpp-complement
交换接受态和拒绝态。对于$\mathrm{BPP}$，接受概率变成$1 - q$，而$q \geq \frac23$和$q \leq \frac13$也互换角色。对于$\mathrm{ZPP}$，答案“？”保持不变，另外两个答案仍然从不出错。

对于$\mathrm{RP}$，新机器总是接受$x \notin A$，但也可能以不超过$\frac12$的概率接受$x \in A$。对于$\mathrm{PP}$，新机器接受$x \notin A$的概率至少为$\frac12$，但定义要求比$\frac12$更多。
:::

::: solution exr:bppr-runs
误差最多为 $e^{-2k/36} = e^{-k/18}$。我们需要 $\frac{k}{18} \geq 9 \ln 10 = 20.72\ldots$，因此得到 $k \geq 373.02$。所以 $374$ 次运行就足够了。

函数`VoteError`给出精确的误差值。当奇数$k$时，误差随$k$增大而减小；误差至多为$10^{-9}$的最小奇数$k$是$305$。测试`TestVote`验证了这一点。
:::

::: solution exr:bppr-weak-rp
1. 运行机器$n$次，只要有一次接受就接受。当$x \in A$时，所有次运行都拒绝的概率至多为$\bigl( 1 - \frac1n \bigr)^n \leq \frac1e < \frac12$。一个$x \notin A$永远不会被接受。
2. 取$n^c$次运行。于是$\bigl( 1 - n^{-c} \bigr)^{n^c} \leq \frac1e$。
3. 大约需要$2^n$次运行，这不是多项式时间。事实上，$\mathrm{NP}$中的每个集合都有一台机器，它从不错误接受，并且对每个属于该集合的输入，接受概率至少为$2^{-q(n)}$，其中$q$是某个多项式：只需选一个带随机位的证书。
:::

::: solution exr:bppr-zpp-root
1. 共有$\frac{p - 1}{2}$个不是平方的数，它们都小于$p \leq 2^\tau$。因为$\tau$最小，且$p$是奇数，所以$2^\tau < 2p$。当$p = 3$时，$2^\tau = 4$，概率为$\frac14$。当$p \geq 5$时，概率大于$\frac{p - 1}{4p} \geq \frac15$。每种情况下都至少为$\frac16$。
2. 机器先检验$p$是否为质数（多项式时间[@agrawal2004]），再用$a^{(p - 1)/2} \equiv 1$检验$a$是否是非零平方。若不满足，就拒绝。然后它最多随机选$z$试$4$次，每次用幂$z^{(p - 1)/2}$检验所选的$z$。如果没有一次选得好，就回答“？”；这种情况的概率至多为$\bigl( \frac56 \bigr)^4 = 0.482\ldots < \frac12$。若选到好的$z$，就用Tonelli算法求出平方根$b$。两个平方根是$b$和$p - b$。它取较小的一个，并查看第$i$位的数字。这个答案永远正确。
3. 直到第一次选到好的$z$为止，所需选择次数的均值至多为$6$。所以期望时间至多是做一次选择并检验所需时间的六倍，再加上其余部分的时间。
:::

::: solution exr:bppr-np-in-bpp
$\mathrm{RP} \subseteq \mathrm{NP}$总是成立。多项式时间归约下$\mathrm{RP}$封闭，所以对另一方向的包含，只需证明$\mathrm{SAT} \in \mathrm{RP}$[@ko1982]。

设$M$是判定$\mathrm{SAT} \in \mathrm{BPP}$的机器，并设$\varphi$有$m \geq 1$个变量。通过足够多次运行的多数表决（次数为关于$m$的多项式），得到机器$M'$，它对下面每个问题的误差至多为$\frac{1}{2m}$。

新机器依次给变量赋值。当$x_1, \dots, x_{i - 1}$已经赋好值时，它问$M'$：把这些值代入，并使$x_i = 1$后，公式是否可满足。若回答“是”，就设$x_i = 1$；否则设$x_i = 0$。最后计算$\varphi$在该赋值下的值，仅当它成立时才接受。

如果$\varphi$不可满足，机器从不接受。设$\varphi$可满足。如果$M'$的$m$次回答都正确，那么每一步后公式仍然可满足，最后的赋值就是满足赋值。考虑第一个答错的问题。它之前的问题都与无误差运行相同，因此是$m$个固定公式。所以由并合界，出现错误回答的概率至多为$m \cdot \frac{1}{2m} = \frac12$。
:::

::: solution exr:bppr-pp-complement
1. 设$2^m$个硬币字中恰有$N$个引导$M$接受。新机器以概率$q' = \frac{N}{2^m} \bigl( 1 - 2^{-m} \bigr)$接受。若$x \in A$，则$N \geq 2^{m - 1} + 1$，且
$$ q' \geq \Bigl( \frac12 + 2^{-m} \Bigr) \bigl( 1 - 2^{-m} \bigr) = \frac12 + 2^{-m - 1} - 2^{-2m} > \frac12 , $$
因为$m + 1 < 2m$。若$x \notin A$，则$N \leq 2^{m - 1}$且$q' \leq \frac12 (1 - 2^{-m}) < \frac12$。
2. 将新机器的两个答案互换。它以概率$1 - q'$接受$x$。这严格大于$\frac12$当且仅当$x \notin A$。硬币少于两枚的机器可以多投两枚不用的硬币。
:::

::: solution exr:bppr-promise
1. *在$\mathrm{prBPP}$中。* 使用硬币的机器在$x$上模拟$M$至多$t$步，它所需的硬币从自身硬币中取用$M$。它把$M$的状态、读写头位置和访问过的格子合并成一个字。在$t$步内，$M$每条带最多访问$t$个格子，所以这个字的长度是$|\langle M, x, 1^t \rangle|$的多项式。每一步它查询$M$的表，并把整个字重写，耗时关于该长度是多项式。若$M$在此时间内接受，它就接受；否则拒绝。其概率就是$Y$和$N$定义中的概率，时间关于$\langle M, x, 1^t \rangle$的长度是多项式。

*一个归约。* 设$(Y', N')$属于$\mathrm{prBPP}$，有机器$M$在$p(n)$步内停机。函数$x \mapsto \langle M, x, 1^{p(|x|)} \rangle$可在多项式时间内计算，因为$M$固定，而$p$是一个多项式。它将$Y'$映入$Y$，并将$N'$映入$N$。
2. 用于集合$Y$的机器必须以至少$\frac23$的概率拒绝*所有*其他词，包括这样的词$\langle M, x, 1^t \rangle$：在$M$上接受它的概率为$\frac12$或$0.6$。模拟器接受这类词的概率为$\frac12$或$0.6$。
:::

::: solution exr:bppr-bpp-bpp
包含关系$\mathrm{BPP} \subseteq \mathrm{BPP}^A$成立，因为机器可以不提问。设$M$是一台带预言机的机器，它用预言机$A$在时间$p(n)$内判定$B$。多数投票把它的错误率降到至多$\frac16$；@thm:bppr-amplification的证明对带预言机的机器同样成立。于是设$M$具有这个错误率，时间仍记为$p(n)$。

设$M_A$是判定$A \in \mathrm{BPP}$的机器。通过多项式次运行的投票，对每个长度不超过$p(n)$的问题，错误率至多为$\frac{1}{6 p(n)}$。新机器在$x$上模拟$M$。需要向预言机提问时，它改用这次投票的结果。

固定$M$的硬币。答案正确时，$M$最多提$p(n)$个问题，这些问题都是固定的词。若投票中有答案出错，第一个出错的答案对应其中某个问题。由并集界，这种情况的概率至多为$p(n) \cdot \frac{1}{6 p(n)} = \frac16$。所以新机器出错的概率至多为$\frac16 + \frac16 = \frac13$，从而$B \in \mathrm{BPP}$。
:::

::: solution exr:bppr-mixing-same
1. 平均值是$\frac{e(S, S)}{|S|}$。由@lem:bppr-mixing取$T = S$，
$$ e(S, S) \leq \frac{d |S|^2}{n} + \lambda |S| \Bigl( 1 - \frac{|S|}{n} \Bigr) . $$
除以$|S|$：平均值至多为$\lambda + (d - \lambda) \frac{|S|}{n}$。
2. 每个顶点的边数为$\frac{24}{5} = 4.8$。界为$5.325 + \frac{8 - 5.325}{5} = 5.86$。
3. 设$S$为完全子图的$m$个顶点组成的集合。平均值为$m - 1$。所以$m \bigl( 1 - \frac{d - \lambda}{n} \bigr) \leq \lambda + 1$，且
$$ m \leq \frac{(\lambda + 1) \, n}{n - d + \lambda} . $$
当$n$很大时，这约为$\lambda + 1$。
:::

::: solution exr:bppr-diameter
1. 由@lem:bppr-converge可知，从$u$出发走$t$步后位于$v$的概率至少为$\frac1n - \sigma^t > 0$。所以存在一条$t$步的路径。
2. 设$t$为满足$t > \frac{\ln n}{\ln(1/\sigma)}$的最小整数。则$\sigma^t < \frac1n$，且$t \leq \frac{\ln n}{\ln(1/\sigma)} + 1$。距离至多为一条路径的长度。
3. 由@thm:bppr-gabber-galil和@lem:bppr-converge可以取$\sigma = \frac{5 \sqrt 2}{8} = 0.88388$。用$\ln 10^6 = 13.816$和$\ln \frac1\sigma = 0.12343$求得商为$111.9$。所以这一百万个顶点中有两个的距离至多为$112$。
:::

::: solution exr:bppr-independent
1. @lem:bppr-mixing的第一个界取$T = S$和$e(S, S) = 0$，得到$\frac{d |S|^2}{n} \leq \lambda |S| \bigl( 1 - \frac{|S|}{n} \bigr)$。对$S \neq \emptyset$，两边除以$|S|$：$(d + \lambda) \frac{|S|}{n} \leq \lambda$。
2. 当$\lambda = 5.3254$时，界为$25 \cdot \frac{5.3254}{13.3254} = 9.99$，所以$|S| \leq 9$。顶点$(x, y)$属于$G_5$，它有自环当且仅当$2y$、$2y + 1$、$2x$或$2x + 1$模$5$等于$0$，即当$x$或$y$等于$0$或$2$。所以只有满足$x, y \in \{1, 3, 4\}$的九个顶点可能在$S$中。搜索这九个顶点的所有子集可知，最大值为$4$，例如$(1, 3)$、$(1, 4)$、$(3, 1)$、$(4, 1)$。
:::

::: solution exr:bppr-matching
1. 设$x_1, \dots, x_m$为特征值，并设$E(t) = \prod_j (1 + x_j t) = \sum_k e_k t^k$。作为关于$t$的形式幂级数，
$$ \frac{E'(t)}{E(t)} = \sum_j \frac{x_j}{1 + x_j t} = \sum_{i \geq 1} (-1)^{i - 1} p_i \, t^{i - 1} , \qquad p_i = \sum_j x_j^i , $$
而$\sum_j x_j^i$是$X^i$的迹。比较$E'(t) = E(t) \cdot \sum_i (-1)^{i-1} p_i t^{i-1}$中$t^{k - 1}$的系数。
2. 令$E_k = k! \, e_k$。将恒等式两边乘以$(k - 1)!$：
$$ E_k = \sum_{i = 1}^k (-1)^{i - 1} \frac{(k - 1)!}{(k - i)!} \, E_{k - i} \, p_i , \qquad E_0 = 1 . $$
所有因子都是整数。电路用$O(m^4)$个门计算$X^2, \dots, X^m$，再计算迹$p_i$，然后用$O(m^2)$个乘积计算$E_1, \dots, E_m$。这些整数因子至多为$m^m$，二进制位数是$O(m \log m)$。每个因子都是通过反复加倍和加一，从常数$1$经$O(m \log m)$个门算出的。所以电路规模关于$m$是多项式，且$E_m = m! \, e_m = m! \det X$。
3. 设$G$有$m$个顶点。把它的 Tutte 矩阵的元素，即$0$或$\pm x_{ij}$，输入电路。输出是$m! \det T(G)$。由@thm:gmx-tutte-matrix可知，它非零当且仅当$G$有完美匹配。所以$G \mapsto C_G$是可在多项式时间内计算的归约，把没有完美匹配的图归约到$\mathrm{PIT}$。由@thm:bppr-pit可知，这些图的集合属于$\mathrm{coRP}$，有完美匹配的图的集合属于$\mathrm{RP}$。

@alg:gmx-tutte-test通过模素数消元来计算秩，因为模素数时可以作除法。这要快得多。恒等式检验不用除法，也不需要已知的素数；除了小电路之外，它不利用行列式的任何性质。
:::

::: solution exr:bppr-gap-diameter
1. 在证明@lem:bppr-walk-gap的上界部分，取一条从$a$到$b$的最短路径。该路径有$l \leq \Delta$条边，且$\frac1n \leq l (d - \mu)$。因此$d - \mu \geq \frac{1}{n \Delta}$。此部分无需引入环。
2. 对于单位特征向量$f$，下端的公式为$d + \mu \geq 2 \sum_v \ell_v f_v^2 \geq 2$。所以
$$ \lambda(G) \leq d - \min \Bigl( 2, \frac{1}{n \Delta} \Bigr) = d - \frac{1}{n \Delta} . $$
3. 这个图是$(m - 1)$-正则的，有$2m$个顶点。*距离。* 设$w$和$w'$是两部分的另外的顶点。在同一部分中，唯一没有边相连的顶点对是$u, v$或$u', v'$，距离为$2$。路径$w, u, u', w'$的长度为$3$，$u, u', w', v'$和$v, v', w', u'$也如此。其他顶点对更近。$w$到$w'$的距离为$3$，因为每条路径必须经过$uu'$或$vv'$。所以$\Delta = 3$。

*间隙。* 在第一部分取$f = 1$，在第二部分取$f = -1$。这与$\mathbf{1}$正交，且$\|f\|^2 = 2m$。在@eq:bppr-dirichlet中，只有边$uu'$和$vv'$起作用，每条边贡献$4$。因此$\langle (d I - A) f, f \rangle = 8$。将$f$写成除第一个外的特征向量所构成的基下的表达式。则$\frac{8}{2m}$是数值$d - \mu$的加权平均，因此某个$d - \mu$不超过$\frac4m$。
:::

::: solution exr:bppr-lower-bound
A. Nilli[@nilli1991]对第二大特征值给出了更强的界。下面的计数足以得到$\lambda$，即最大绝对值。

*闭路径。* 固定顶点$v$，取$k \geq 1$。$A^{2k}$在$(v, v)$处的元素是从$v$到$v$的长度为$2k$的路径数，这里路径是边组成的序列。我们可以找到很多这样的路径。取一个由$2k$个符号组成的序列，其中有$k$个“前进”和$k$个“后退”，并且在每个前缀中“后退”的个数都不超过“前进”的个数。这样的序列个数是卡塔兰数$C_k = \frac{1}{k + 1} \binom{2k}{k}$。路径维护一个栈，存放已经“前进”使用过、还没“后退”用回的边。遇到“后退”时，它再次使用栈顶的边，并把它弹出；遇到“前进”时，它使用当前顶点上不是栈顶的一条边，并把它压入栈。至少有$d - 1$种选择。结束时栈为空，路径回到$v$。这对自环和平行边也成立。

从边的序列中我们可以确定符号：一步是“回退”当且仅当它使用栈的顶部边。因此不同的选择会产生不同的路径，且入口至少为 $C_k (d - 1)^k$。

*迹.* $A^{2k}$的迹是所有特征值上的$\mu^{2k}$之和。所以
$$ d^{2k} + (n - 1) \lambda^{2k} \geq n \, C_k (d - 1)^k . $$
设$k$为满足$d^{2k} \leq n$的最大整数。对于$n \geq d^2$，有$k \geq 1$。则$C_k (d - 1)^k \geq 2$，因为$d \geq 3$，且
$$ \lambda^{2k} \geq C_k (d - 1)^k - \frac{d^{2k}}{n} \geq C_k (d - 1)^k - 1 \geq \frac12 C_k (d - 1)^k . $$
$\binom{2k}{k}$ 是 $\binom{2k}{i}$ 这些 $2k + 1$ 数的和为 $4^k$ 的最大值。因此，$C_k \geq \frac{4^k}{(k + 1)(2k + 1)}$，和
$$ \lambda \geq 2 \sqrt{d - 1} \; \bigl( 2 (k + 1)(2k + 1) \bigr)^{-1/(2k)} . $$
当$n$增大时，$k$无界增长，最后一个因子趋于$1$。它只依赖于$n$和$d$，记作$1 - \varepsilon_n$。当$n < d^2$时，取$\varepsilon_n = 1$。
:::

::: solution exr:bppr-eigenvalues
`OtherEigenvalue`作为`examples/D14/random`的函数给出了@fig:bppr-eigenvalues的值。其中一些值是：

| $n$ | $2$ | $4$ | $6$ | $7$ | $8$ | $9$ | $10$ | $16$ | $20$ | $40$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $\lambda(G_n)$ | $4$ | $4.828$ | $5.545$ | $5.777$ | $5.623$ | $5.850$ | $5.894$ | $6.054$ | $6.145$ | $6.356$ |

它们并不总是递增：$n = 8$的值小于$n = 7$的值。在不超过$40$的范围内，最大值是$6.358$，出现在$n = 39$处，而此时界$5 \sqrt 2$为$7.071$。
:::

::: solution exr:bppr-lean
变量$X_i - \mathbb{E}[X_i]$相互独立，各自落在一个长度为$1$的区间内，因此对霍夫丁引理应用常数$\frac14$。$X_i$之和不小于$\frac k2$，则新变量之和不小于$k(\frac12 - p)$。

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory

theorem vote_error {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hind : iIndepFun X μ) (hm : ∀ i, Measurable (X i))
    (h01 : ∀ i ω, X i ω ∈ Set.Icc (0 : ℝ) 1) (p : ℝ) (hp : p ≤ 1 / 2)
    (hX : ∀ i, μ[X i] ≤ p) (k : ℕ) :
    μ.real {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ≤
      Real.exp (-2 * k * (1 / 2 - p) ^ 2) := by
  have hshift (c : ℕ → ℝ) : iIndepFun (fun i ω => X i ω - c i) μ :=
    hind.comp (fun i x => x - c i) (fun i => measurable_id.sub_const (c i))
  have hind' : iIndepFun (fun i ω => X i ω - μ[X i]) μ := hshift fun i => μ[X i]
  have hsub : ∀ i < k,
      HasSubgaussianMGF (fun ω => X i ω - μ[X i]) ((‖(1 : ℝ) - 0‖₊ / 2) ^ 2) μ :=
    fun i _ => hasSubgaussianMGF_of_mem_Icc (hm i).aemeasurable (.of_forall (h01 i))
  have hε : 0 ≤ (k : ℝ) * (1 / 2 - p) := mul_nonneg k.cast_nonneg (by linarith)
  have key := HasSubgaussianMGF.measure_sum_range_ge_le_of_iIndepFun hind' hsub hε
  have hc : (((‖(1 : ℝ) - 0‖₊ / 2) ^ 2 : NNReal) : ℝ) = 1 / 4 := by
    push_cast
    norm_num
  rw [hc] at key
  have hset : {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ⊆
      {ω | (k : ℝ) * (1 / 2 - p) ≤ ∑ i ∈ Finset.range k, (X i ω - μ[X i])} := by
    intro ω hω
    have hsum : ∑ i ∈ Finset.range k, μ[X i] ≤ k * p := by
      simpa using Finset.sum_le_card_nsmul (Finset.range k) (fun i => μ[X i]) p (fun i _ => hX i)
    simp only [Set.mem_ofPred_eq, Finset.sum_sub_distrib] at hω ⊢
    linarith
  refine (measureReal_mono hset).trans (key.trans (le_of_eq ?_))
  congr 1
  rcases Nat.eq_zero_or_pos k with rfl | hk
  · simp
  · have hk' : (0 : ℝ) < k := Nat.cast_pos.mpr hk
    rw [div_eq_iff (by positivity)]
    ring
```
:::
