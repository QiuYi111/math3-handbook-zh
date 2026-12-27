---
title: 可解的五次多项式
---

有些在$\mathbb{Q}$上的五次多项式可以用根式求解。多项式$x^5 - 2$就是一个例子，其群为$F_{20}$（@prop:kumm-x5-minus-2）。本节将找出不可约五次多项式可能具有的所有群，并据此判断哪些五次多项式是可用根式求解的。

## 传递子群

::: definition def:quin-transitive-subgroup (传递子群)
子群$G$为$S_n$的**传递子群**，当它在$\{1, \dots, n\}$上作用是传递的：对任意$i$和$j$，存在$\sigma \in G$使得$\sigma(i) = j$成立。
:::

::: lean def:quin-transitive-subgroup
:::

$n$次不可约多项式的伽罗瓦群是$S_n$的传递子群（给根编号后，见@prop:ftgt-transitive）。重新编号会把$G$换成共轭$\pi G \pi^{-1}$，所以多项式的群在$S_n$中只确定到共轭。

为命名$S_5$的子群，对点$0, 1, 2, 3, 4$编号，并将它们读作$\mathbb{Z}/5$的元素。具有$a \in (\mathbb{Z}/5)^\times$和$b \in \mathbb{Z}/5$的映射$k \mapsto ak + b$构成一个阶为20的群$F_{20}$。该群包含以下子群：

- 平移$k \mapsto k + b$，即由$(0\ 1\ 2\ 3\ 4)$生成的循环群$C_5$；
- 这些映射$k \mapsto \pm k + b$，一个阶为10的二面体群$D_5$，一个正五边形顶点为$0, \dots, 4$的对称性；
- 所有 $F_{20}$ 由平移生成，$k \mapsto 2k$ 是 4-循环 $(1\ 2\ 4\ 3)$。

::: theorem thm:quin-transitive-s5 ($S_5$的所有传递子群) {lean="none: the statement is a classification of subgroups of S_5 up to conjugacy, a computation left to a later pass"}
$S_5$的每一个传递子群都与$C_5$、$D_5$、$F_{20}$、$A_5$和$S_5$中的恰好一个共轭，它们的阶分别为5、10、20、60和120。前三个是可解群，而$A_5$和$S_5$不是。
:::

::: proof
设$G$是传递的。0 的轨道有 5 个点，由轨道–稳定子定理（@thm:act-orbit-stabilizer）知 5 整除$\lvert G\rvert$。由于 25 不整除 120，$G$的西罗 5-子群$P$的阶为 5，且$P$由 5-轮换生成。对$G$作共轭，可设$P = C_5$。由西罗第三定理（@thm:syl-third），$G$的西罗 5-子群个数$n_5$满足$1 \bmod 5$，并整除$\lvert G\rvert/5$，从而整除 24。所以$n_5$是 1 或 6。

假设$n_5 = 1$。则$P$是$G$的正规子群，所以$G$属于$P$在$S_5$中的正规化子$N$。群$S_5$有 24 个五循环，每个 5 阶子群含 4 个，因此这样的子群共有 6 个。它们彼此共轭（@thm:syl-second），所以$N$的指数为 6，阶为 20。每个映射$k \mapsto ak + b$都把平移映为平移，因此$F_{20} \subseteq N$，再由阶得$N = F_{20}$。商群$F_{20}/C_5$是 4 阶循环群，由$k \mapsto 2k$的像生成。因此介于$C_5$与$F_{20}$之间的子群是$C_5$、$D_5$和$F_{20}$，指数分别为 4、2 和 1。

假设 $n_5 = 6$。则 6 整除 $\lvert G\rvert$，因为 $n_5$是 $G$中的一个指数。由 5 可得 $30 \mid \lvert G\rvert$，所以 $\lvert G\rvert$为 30、60 或 120。阶为 60 的子群的指数为 2，因此它是正规子群，且它为 $A_5$（@cor:alt-normal-sn）。若 $\lvert G\rvert = 30$，则 $G \cap A_5$的阶为 30 或 15。阶为 30 的情况在 $A_5$中指数为 2，而简单群 $A_5$（@thm:alt-a5-simple）的正规子群不可能有指数为 2。阶为 15 的群由 Sylow 定理可知是循环群，而 $A_5$中没有阶为 15 的元素。因此 $\lvert G\rvert = 30$是不可能的。

五个群的阶各不相同，所以没有两个是共轭的。在$F_{20}$中，链$\{e\} \subseteq C_5 \subseteq F_{20}$的商群分别是$C_5$和$C_4$，所以$F_{20}$及其子群都是可解群。群$A_5$和$S_5$不可解（@thm:solv-sn）。
:::

@fig:quin-s5-transitive用树状图画出一个根的固定域所对应的五个群。若$\alpha$是一个根，$G$是其群，则域$\mathbb{Q}(\alpha)$的度为 5，分裂域$L$的度为$\lvert G\rvert$，因此$[L : \mathbb{Q}(\alpha)]$为 1、2、4、12 或 24。

::: figure fig:quin-s5-transitive {fig=a5-quin-s5-transitive width=0.9}
$S_5$的五个传递子群（按共轭分类），按包含关系排列。每个群旁标出其阶数，以及以该群为群的五次多项式的度$[L : \mathbb{Q}(\alpha)]$。三个带阴影的群包含于$F_{20}$，是可解群。$A_5$和$S_5$不是。
:::

::: proposition prop:quin-f20-solvable (可解的五次多项式) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
设$f \in \mathbb{Q}[x]$不可约且次数为5。则$f$能由根式求解当且仅当它的伽罗瓦群与$F_{20}$的一个子群共轭。
:::

::: proof
由@thm:kumm-criterion可知，$f$能用根式求解当且仅当它的群$G$是可解群。由@thm:quin-transitive-s5可知，$G$与五个群中的一个共轭，其中可解的群为$C_5$、$D_5$和$F_{20}$，这些群属于$F_{20}$。
:::

## 三个可解的五次多项式

多项式$x^5 - 2$的群为$F_{20}$，这是最大的可解情形（@prop:kumm-x5-minus-2）。它的根为$\alpha\zeta^k$，其中$\alpha = \sqrt[5]{2}$，$\zeta = e^{2\pi i/5}$。给根$\alpha\zeta^k$编号为$k \in \mathbb{Z}/5$。满足$\alpha \mapsto \alpha\zeta^b$和$\zeta \mapsto \zeta^a$的自同构把根$k$送到根$ak + b$，这是$F_{20}$的一个元素。

五次多项式$h = x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$的五个实根为$c_k = 2\cos(2\pi k/11)$，其中$k = 1, \dots, 5$。它是$c_1 = \zeta_{11} + \zeta_{11}^{-1}$在$\mathbb{Q}$上的极小多项式，其中$\zeta_{11} = e^{2\pi i/11}$。其分裂域$\mathbb{Q}(c_1)$是分圆域$\mathbb{Q}(\zeta_{11})$的实子域，次数为 5，其群是$(\mathbb{Z}/11)^\times$对$\{\pm 1\}$的商群。该商群是 5 阶循环群，所以$h$的群是$C_5$。自同构$\zeta_{11} \mapsto \zeta_{11}^2$把$c_k$送到$c_{2k}$，其中读作$c_{-k} = c_k$。因此它把下标变为$1 \to 2 \to 4 \to 3 \to 5 \to 1$，这是一个 5-循环（@fig:quin-cos11）。

::: figure fig:quin-cos11 {fig=a5-quin-cos11 width=0.95}
五次多项式$x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$。左图：其图像及其五个实根$2\cos(2\pi k/11)$。右图：11 次单位根，按复共轭两两配对，其中$c_k = \zeta^k + \zeta^{-k}$，$\zeta = e^{2\pi i/11}$。映射$\zeta \mapsto \zeta^2$把这五对根循环置换：$1 \to 2 \to 4 \to 3 \to 5$。
:::

第三个例子是$f = x^5 - 5x + 12$。它不可约，因为$f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10$在素数 5 处是艾森斯坦的。它有一个实根，约为$-1.8421$，还有两对非实根。其判别式（@def:cgal-discriminant）为$64\,000\,000 = 8000^2$，是一个平方数，其群为$D_5$，@ex:cgal-sextic-four中的判别式和六次预解式说明了这一点。所以这个五次多项式可以用根式求解，只是把根写出来需要一页嵌套根式。

这里复共轭是两个对换的乘积。如果它和一个 5-循环一起生成$D_5$，而不是$S_5$。所以@thm:quin-prime-two-nonreal中“恰有两个非实根”的假设是必要的。

## 伽罗瓦准则

伽罗瓦给出了素数次数的一个判别法，无需提到群名 [@galois1846]。我们在 5 次的情形证明它。

::: theorem thm:quin-galois-prime (5 次情形的伽罗瓦准则) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
设$f \in \mathbb{Q}[x]$是不可约的 5 次多项式，分裂域为$L$。下列各条件等价。
1. $f$在$\mathbb{Q}$上可以用根式求解。
2. 对$f$的任意两个不同根$\alpha$和$\beta$，有$L = \mathbb{Q}(\alpha, \beta)$。
3. 对$f$的某两个不同根$\alpha$和$\beta$，有$L = \mathbb{Q}(\alpha, \beta)$。
:::

::: proof
设$G$是群，作用在根上。假设（1）。由@prop:quin-f20-solvable，可以给根编号为$\mathbb{Z}/5$，使得$G \subseteq F_{20}$。满足$k \mapsto ak + b$的映射若有两个不动点$k \neq l$，则有$a(k - l) = k - l$，从而$a = 1$，进而$b = 0$。所以$G$中只有单位元固定两个根。由基本定理（@thm:ftgt-fundamental），$G$中固定$\mathbb{Q}(\alpha, \beta)$的子群就是同时固定$\alpha$和$\beta$的元素之集，即$\{e\}$。因此$\mathbb{Q}(\alpha, \beta) = L$，这就是（2）。

陈述（2）直接推出（3）。假设（3）成立。则$[L : \mathbb{Q}] = [\mathbb{Q}(\alpha, \beta) : \mathbb{Q}(\alpha)]\,[\mathbb{Q}(\alpha) : \mathbb{Q}] \le 4 \cdot 5 = 20$，因为$\beta$是$f/(x - \alpha)$的一个四次根，关于$\mathbb{Q}(\alpha)$。所以$\lvert G\rvert \le 20$，且由@thm:quin-transitive-s5可知，该群是$C_5$、$D_5$或$F_{20}$中的一个，至多相差共轭。它是可解群，从而得到（1）。
:::

例如$x^5 - 4x + 2$，域$\mathbb{Q}(\alpha, \beta)$的度为 20，而$L$的度为 120。在可解情形下，每个根都是任意另外两个根的有理函数。伽罗瓦证明了对每个素数次数$p$，把$F_{20}$换成$\mathbb{Z}/p$上映射$k \mapsto ak + b$构成的群（阶为$p(p - 1)$）后结论同样成立。

::: check chk:quin-solvable
1. 列出 $D_5$ 的元素作为 $k \mapsto \pm k + b$ 到 $\mathbb{Z}/5$ 的映射，并将 $k \mapsto -k$ 写成循环表示。
2. 为什么$S_4$作用于$\{1, 2, 3, 4\}$在$S_5$内的部分，不是$S_5$的传递子群？
3. 不可约五次方程的群的阶为 10。该五次方程能用根式求解吗？$L = \mathbb{Q}(\alpha, \beta)$ 是否适用于两个根的情形？
:::
