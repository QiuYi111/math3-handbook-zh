---
title: MRDP定理
---

所有部分都已就绪。下面的第一个证明沿用第9章的公式，第二个证明沿用第1章的机器。

## 基于$\Sigma_1$公式的证明

::: proof (@thm:mrdp-mrdp的证明)
设$A \subseteq \mathbb{N}^k$是可枚举的。由@thm:ginc-ce-sigma-one，$A$可由一个公式$\exists y_1 \cdots \exists y_n \, \varphi$定义，其中$\varphi$有界（@def:pa-delta-zero）。由于@prop:mrdp-closure允许存在量词，只需证明每个有界公式都定义一个丢番图关系。

用$\neg \forall z < t \, \psi \equiv \exists z < t \, \neg \psi$及其对偶，以及德摩根定律，把每个否定向内推。结果得到一个有界公式，其中$\neg$只出现在原子公式前面。我们对这类公式作归纳，证明每个公式都定义一个由其自由变量决定的丢番图关系。$\mathcal{L}_A$（@def:pa-language）中的项表示系数属于$\mathbb{N}$的多项式。

原子公式与否定原子公式。$s = t$是丢番图的，$s < t$也是丢番图的，因为$\exists w \, (s + w + 1 = t)$成立。于是$s \ne t$是$s < t \vee t < s$，而$\neg (s < t)$是$t < s \vee s = t$。

$\wedge$、$\vee$和$\exists z < t$。前两个是@prop:mrdp-closure，而$\exists z < t \, \psi$是$\exists z \, (z < t \wedge \psi)$。

$\forall z < t \, \psi$。设$\psi$定义了丢番图关系$R(z, b)$，其中$b$列出其余自由变量。那么$\forall z < t \, \psi$成立，当且仅当$t = 0$，或者存在$y$，使得$y + 1 = t$且$\forall z \le y \, R(z, b)$。由@cor:mrdp-bounded可知，后一个关系是丢番图的；代入多项式$t$后，它仍然是丢番图的。
:::

由@thm:mrdp-ce可知，递归可枚举集恰好就是丢番图集。这个定理是本书的里程碑。第1章问计算机能做什么，第6章发现了停机问题；现在的答案又回到希尔伯特在1900年提出的一个关于整数的问题。由@thm:mrdp-tenth可知，没有任何程序能判定一个整系数多项式方程是否有解。这一证明历时七十年，分为四步（@fig:mrdp-history）。

::: figure fig:mrdp-history {fig=f5-mrdp-history width=1.0}
从希尔伯特1900年的问题到该定理的时间线：戴维斯在1953年给出范式，朱莉娅·罗宾逊在1952年提出假设。戴维斯、普特南和罗宾逊于1961年证明，递归可枚举集是指数丢番图集；马蒂亚谢维奇于1970年证明了罗宾逊的假设。后来的论文在1976年给出了素多项式，在1984年给出了寄存器证明。
:::

## 寄存器机的证明

琼斯与马蒂亚谢维奇把寄存器机的一整段运行写成了几个大数的数字 [@jonesmatiyasevich1984]。他们的证明避开了公式和有界量词定理。

程序$I_1, \dots, I_n$（@def:rgm-program）处于「标准形式」，当且仅当它没有$\mathrm{halt}$，且每个$\mathrm{dec}(r, k)$的跳转$k$都位于$1, \dots, n + 1$内。每个程序都可以化为标准形式，且停机的输入不变。把$\mathrm{halt}$换成$\mathrm{dec}(z, n + 1)$，其中寄存器$z$在该程序中从未被使用；并把所有跳到$1, \dots, n$之外的跳转改为跳到$n + 1$。于是，运行在@def:rgm-configuration时停机，当且仅当它到达第$n + 1$行。

固定一段运行，它有$s$步，各步的配置为$(\ell_t; r_{0, t}, \dots, r_{m, t})$，并取底数$B = 2^K$。把每一步$t$放在位置$B^t$：令$I = \sum_{t \le s} B^t$，$R_j = \sum_t r_{j, t} B^t$；当$r_{j, t} > 0$时，令$Z_j$在第$1$位上的数字为1；当$\ell_t = i$时，令$L_i$在第$1$位上的数字为1。对于满足$\mathrm{dec}(r, k)$的行$i$，当$\ell_t = i$且$r_{r, t} > 0$时，令$M_i$在第$1$位上的数字为1，并令$X_i = L_i + Z_r - 2 M_i$。

::: proposition prop:mrdp-register (运行的算术化) {lean="none: the proof codes a run of a register machine in digits, and it is long"}
设$I_1, \dots, I_n$是标准形式的程序，其寄存器为$R_0, \dots, R_m$，设$x \in \mathbb{N}^k$，其中$x_j = 0$对$j = 0$成立，对$j > k$也成立。在输入$x$上的运行到达第$n + 1$行，当且仅当存在$s$、$K$、$B$、$I$、$R_j$、$Z_j$、$L_i$、$M_i$和$X_i$，使得

1. $B = 2^K$、$B / 2 > n + 1$和$B / 2 > x_j$对每一个$j$成立；
2. $1 + (B - 1) I = B^{s + 1}$;
3. $R_j \preceq (B/2 - 1) I$;
4. $L_i, Z_j, M_i, X_i \preceq I$;
5. $L_1 + \cdots + L_{n + 1} = I$ 和 $L_{n + 1} = B^s$；
6. 对每个满足$\mathrm{dec}(r, k)$的行$i$，$L_i + Z_r = 2 M_i + X_i$成立；
7. $(B/2) Z_j \preceq R_j + (B/2 - 1) I \preceq (B/2) Z_j + (B/2 - 1) I$;
8. $L_j = [j = 1] + B S_j$，其中$S_j$在$\mathrm{inc}$位于$i = j - 1$处时加上$L_i$，在$\mathrm{dec}$位于$i = j - 1$处时加上$M_i$，并对每个位于$i$处的$\mathrm{dec}(r, j)$加上$L_i - M_i$；
9. $R_j + B \sum M_i \equiv x_j + B R_j + B \sum L_i \pmod{B^{s + 1}}$，其中对满足$\mathrm{dec}$的行$i$，左边是$R_j$，右边是$\mathrm{inc}(j)$。
:::

::: proof
若运行经过$s$步后到达第$n + 1$行，就取上面这些数，使$B / 2 > n + 1$和$B / 2 > x_j + s$对所有$j$成立，于是$R_j$的每一位都小于$B/2$。这时每个条件都逐位成立。（2）是等比级数求和。（6）就是$[\ell] + [r > 0] = 2 [\ell \wedge r > 0] + [\text{exactly one}]$。（7）说明：数字$r_{j, t} + B/2 - 1$的第$K - 1$位为1，当且仅当$r_{j, t} > 0$。（8）说明第$t + 1$步从哪里来，（9）说明$r_{j, t + 1} + [\text{dec}] = r_{j, t} + [\text{inc}]$和$r_{j, 0} = x_j$。

我们只简述逆命题；细节见 [@jonesmatiyasevich1984]。由 (2)，这些数的数字位于位置$0, \dots, s$处。由 (4) 和 (5)，每个位置$t$在$L_i$中恰好有一个数字为$1$的$i$；记作$\ell_t$。由 (3)，$R_j$的数字小于$B/2$，由 (1)，每个$x_j$也如此。所以 (7) 和 (9) 中的和没有进位，而 (1) 对 (8) 也起同样作用。于是 (7) 使$Z_j$成为$r_{j, t} > 0$的指示函数，(6) 使$M_i$成为$\ell_t = i$和$r_{r, t} > 0$的指示函数。对$t$作归纳，保持不变量：每一步$t$处的格局是$(\ell_t; r_{0, t}, \dots)$，由 (8) 和 (9) 得到第$t + 1$步。由 (5)，在第$s$步到达第$n + 1$行。
:::

::: proof (@thm:mrdp-mrdp的第二种证明)
设$A \subseteq \mathbb{N}^k$是递归可枚举的。由@def:cenum-ce可知，它是某个部分可计算函数的定义域，因此有一个程序恰好只在$A$中的输入上停机（@def:rgm-computable）。把它化为标准形式。在@prop:mrdp-register中，由@prop:mrdp-binomial可知$\preceq$是丢番图的；由@thm:mrdp-exponential可知$2^K$和$B^{s + 1}$是丢番图的。其余条件都是多项式方程和同余式，未知数的个数只取决于该程序。因此$A$是某个丢番图关系的投影，@prop:mrdp-closure就完成了证明。
:::

::: algorithm alg:mrdp-arithmetize (一次运行的数)
输入：一个标准形式的程序、一个输入$x$，以及一个步数上限。

1. 运行该程序。如果它在步数上限内没有到达第$n + 1$行，就停止。
2. 取满足$B/2 > n + 1$且$B/2 > x_j + s$的最小的$K$，然后按各位数字构造每个数，从第$s$步开始。
3. 检查@prop:mrdp-register中的条件（1）至（9）。
:::

Go 包中的`Arithmetize`执行这些步骤。`EvenNormal`是程序$\mathrm{dec}(1, 4)$、$\mathrm{dec}(1, 2)$、$\mathrm{dec}(2, 1)$，它恰好只在偶数输入上到达第$4$行。对输入$4$，它需要$s = 7$步，因此$K = 5$，$B = 32$（@fig:mrdp-register）。改动$R_1$的一位数字会破坏条件（9），`Check`会报告这一点。

::: figure fig:mrdp-register {fig=f5-mrdp-register width=1.0}
`EvenNormal`在输入$4$上的运行，每一步$t = 0, \dots, 7$占一列，底数为$B = 32$。行$R_1$的数字是$4, 3, 2, 2, 1, 0, 0, 0$，所以$R_1 = 1116260$。行$L_1, L_2, L_3, L_4$标出每一步所在的行，$Z_1$、$M_1$、$X_1$分别满足条件（6）和（7）。
:::

::: check chk:mrdp-theorem
1. 在第一个证明中，哪一步使用了有界量词定理？
2. 在@fig:mrdp-register中，读出$L_1$和$M_1$的数字。
3. 标准形式为什么要用一个程序从未使用的寄存器？
:::
