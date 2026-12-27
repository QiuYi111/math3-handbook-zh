---
title: 有界全称量词
---

合取、析取和$\exists$保持一种丢番图关系（@prop:mrdp-closure）。一个有界的全称量词$\forall k \le y$是若干个$y + 1$条件的合取，但$y$是变量，因此这个合取的长度没有固定值。有界量词定理通过中国剩余定理将所有证伪合并到一个数中。戴维斯、普特南和罗宾逊证明了它对指数丢番图关系成立[@davisputnamrobinson1961]，戴维斯给出了以下纯粹的丢番图形式[@davis1973]。

::: theorem thm:mrdp-bounded (有界量词定理) {lean="none: the proof is long and is left to a later pass"}
设$P(y, u, k, x_1, \dots, x_m, a_1, \dots, a_n)$是整系数多项式。则关系
$$ R(y, u, a) \iff \forall k \, (1 \le k \le y \to \exists x_1 \le u \cdots \exists x_m \le u \; P(y, u, k, x, a) = 0) $$
在$\mathbb{N}^{2 + n}$上是丢番图的。
:::

::: proof
设$C$为$P$的所有系数绝对值之和，设$D$为其次数，设$Q = C (y + u + a_1 + \cdots + a_n + 1)^D + y + u$。对于$k \le y$和$x_i \le u$，每个单项式在绝对值上至多为$(y + u + \sum a_i + 1)^D$，因此$|P(y, u, k, x, a)| < Q$。我们证明$R(y, u, a)$成立当且仅当存在$c, t, e_1, \dots, e_m$。

1. $t = Q!$,
2. $1 + c t = \prod_{k = 1}^{y} (1 + k t)$,
3. 对$i = 1, \dots, m$，$1 + c t$整除$\prod_{j = 0}^{u} (e_i - j)$，
4. $1 + c t$在$\mathbb{Z}$中整除$P(y, u, c, e_1, \dots, e_m, a)$。

假设(1)至(4)成立，并固定$k$，满足$1 \le k \le y$。设$p$是$1 + kt$的一个素因子。由于$t = Q!$，有$p > Q$，所以$p \nmid t$。由(2)得$p \mid 1 + ct$，所以$ct \equiv -1 \equiv kt \pmod p$，从而$c \equiv k \pmod p$。设$x_i$为$e_i$除以$p$的余数。由(3)知，对某个$j \le u < p$有$p \mid e_i - j$，所以$x_i = j \le u$。由(4)得$P(y, u, k, x, a) \equiv P(y, u, c, e, a) \equiv 0 \pmod p$。由于$|P(y, u, k, x, a)| < Q < p$，所以$P(y, u, k, x, a) = 0$。

反过来，假设$R(y, u, a)$，且对每个$k$都有见证$x_{k, i} \le u$。令$t = Q!$。由于$\prod_k (1 + kt) \equiv 1 \pmod t$，(2)定义了$c$。各模数$1 + kt$两两互素：若一个素数整除$1 + kt$和$1 + lt$且$k < l$，则它整除$l(1 + kt) - k(1 + lt) = l - k < Q$，从而整除$t$，这是不可能的。又有$ct \equiv kt \pmod{1 + kt}$和$\gcd(t, 1 + kt) = 1$，所以$c \equiv k \pmod{1 + kt}$。由中国剩余定理，可选取$e_i$，使得对每个$k$都有$e_i \equiv x_{k, i} \pmod{1 + kt}$。于是$1 + kt$整除(3)中乘积的因子$e_i - x_{k, i}$，且$P(y, u, c, e, a) \equiv P(y, u, k, x_k, a) = 0 \pmod{1 + kt}$。由于各模数两两互素，它们的乘积$1 + ct$同时整除这两边，从而得到(3)和(4)。

每个条件都是丢番图的。在(1)中，$Q$是$y, u, a$的多项式，而$t = Q!$由@prop:mrdp-binomial可知是丢番图的。(2)中的乘积形如$\prod_{k = 1}^{y} (a + bk)$，其中$a = 1$和$b = t \ge 1$。(3)中的乘积在$e_i \le u$时等于$0$，在$e_i > u$时等于$(u + 1)! \binom{e_i}{u + 1}$。整除关系是丢番图的（@sec:mrdp-problem）。在$\mathbb{Z}$中，它表示存在$f, g \in \mathbb{N}$使$P = (1 + ct)(f - g)$成立；把负项移到另一边后，这就成了一个等式，再由@prop:mrdp-closure把各部分合并。
:::

@fig:mrdp-bounded展示了玩具关系$\forall k \, (1 \le k \le 3 \to \exists x \; x = k^2)$的填充，其中用$t = 6$代替了$Q!$，后者实在太大了，画不出来。

::: figure fig:mrdp-bounded {fig=f5-mrdp-bounded width=1.0}
把$k = 1, 2, 3$的见证$1, 4, 9$（满足$x = k^2$）打包，取$t = 6$。各模数为$7, 13, 19$，而$1 + 6c = 1729$给出$c = 288$，它对这些模数分别同余于$1, 2, 3$。见证数$e = 1681$对这些模数分别同余于$1, 4, 9$，所以$1729 \mid e - c^2$，一个条件代替了三个。
:::

Go 包中的 `Pack` 计算 $c$ 和 $e$。

对见证数的界$u$可以去掉，并且$k$可以从$0$开始。

::: corollary cor:mrdp-bounded (有界全称量词) {lean="none: the proof needs the bounded quantifier theorem, which this library has not stated yet"}
如果$R(k, y, a) \subseteq \mathbb{N}^{2 + n}$是丢番图的，那么$\{ (y, a) : \forall k \le y \; R(k, y, a) \}$也是丢番图的。
:::

::: proof
设$R(k, y, a) \iff \exists x \, P(k, y, a, x) = 0$。若$\forall k \le y \, R(k, y, a)$，取$u$为对$k = 0, \dots, y$所选各见证数中最大的一个。于是$\forall k \le y \, R$成立当且仅当$\exists u \, \forall k \le y \, \exists x \le u \, P = 0$。令$y' = y + 1$，$k' = k + 1$；则$k'$取遍$1, \dots, y'$，且$P(k' - 1, y' - 1, a, x)$是关于$y', k', x, a$的多项式。应用@thm:mrdp-bounded，再消去$u$和$y'$。
:::

戴维斯在1953年证明了每个可枚举集都具有形式$\{ a : \exists y \, \forall k \le y \, \exists x \, P(a, k, y, x) = 0 \}$，这就是他的正规型[@davis1953]。由推论可知，一旦指数运算成为丢番图的，有界的$\forall$就无妨了。戴维斯、普特南和罗宾逊在1961年证明了每个可枚举集都是指数丢番图的[@davisputnamrobinson1961]。罗宾逊在1952年已经证明，只要有一个指数增长的丢番图关系，就能使$m = n^k$成为丢番图的[@robinson1952]。马蒂亚谢维奇在1970年找到了这样一个关系：$v = F_{2u}$，其中$F$是斐波那契数[@matiyasevich1970]。

::: check chk:mrdp-bounded
1. 在证明中，为何$1 + kt$的每一个质因数都必须大于$Q$？
2. 用$t = 6$和$y = 3$，验证$c = 288$满足$c \equiv 3 \pmod{19}$。
3. 为何证明需要界限 $u$？
:::
