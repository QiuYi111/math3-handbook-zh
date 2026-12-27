---
title: Burnside 定理
---

A3 把 Burnside 定理表述为@thm:solv-burnside，并把证明留到本卷。本节给出证明。再加一步，就能把共轭类引理变成一个判别单群的判据：若一个类（共轭类）的大小是某个素数的幂，且大于$1$，则该群不是单群。然后用归纳法和 A3 中的两个 Sylow 事实完成证明。

## 素数幂大小的类

::: theorem thm:bpq-prime-power-class (素数幂大小的类) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
设 $p$ 为质数且 $k \ge 1$。若有限群 $G$ 有一个类含 $p^k$ 个元素，则 $G$ 不是单群。
:::

::: proof
假设$G$是单群，$g$属于大小为$|C| = p^k$的共轭类$C$。由于$|C| > 1$，所以$g \notin Z(G)$和$g \ne 1$。因此$G$不是阿贝尔群，正规子群$Z(G)$也不等于$G$。由于$G$是单群，所以$Z(G) = 1$。

设 $\chi \in \operatorname{Irr}(G)$与$\chi \ne 1$，设 $\rho$是特征为$\chi$的表示。其核是一个正规子群（@prop:ctab-kernel）。它不是$G$，因为$\chi$是不可约且非平凡的。所以$\ker\chi = 1$，且$\rho$是一一对应的。

现在再设$p \nmid \chi(1)$成立。则$\gcd(|C|, \chi(1)) = 1$，所以由@thm:bpq-class-lemma得$\chi(g) = 0$或$|\chi(g)| = \chi(1)$。在第二种情形下，由@prop:chor-basic第4部分得$\rho(g) = cI$。于是$\rho(g)$与每个$\rho(h)$都可交换；又因为$\rho$是单射，$g$与每个$h$都可交换。这推出$g \in Z(G) = 1$，矛盾。因此，对每个满足$p \nmid \chi(1)$的$\chi \ne 1$，都有$\chi(g) = 0$。

$1$与$g$的列向量由@thm:ctab-column-orthogonality可知相互正交，且平凡特征对应项为$1$。所以
$$ 0 = \sum_{\chi \in \operatorname{Irr}(G)} \chi(1)\chi(g) = 1 + \sum_{\chi \ne 1,\ p \mid \chi(1)} \chi(1)\chi(g) . $$
除以$p$。则$-1/p$是若干个乘积$(\chi(1)/p)\,\chi(g)$的和，其中$\chi(1)/p$是整数。这是由@prop:bpq-character-values和@thm:bpq-ring得出的代数整数。但$-1/p$是有理数且不是整数，与@prop:bpq-rational矛盾。
:::

群$A_5$是单群，它的共轭类大小$15, 20, 12, 12$不是素数幂，不符合定理的要求。群$A_4$的共轭类大小是$1, 3, 4, 4$，大小为$3$的共轭类与$1$一起构成正规子群$V_4$。

证明也说明了正规子群的来源。取$G = S_4$和$g = (1\ 2)(3\ 4)$，其共轭类有$3$个元素，所以$p = 3$。特征标$\chi \ne 1$满足$3 \nmid \chi(1)$的是$\operatorname{sgn}$和$\chi_2$。两者在$g$处取值均为$\chi(1)$，所以$g$在两个表示中都作用为单位元。因此$g$位于核中：$\ker \operatorname{sgn} = A_4$和$\ker \chi_2 = V_4$。这些是除$1$以外的非平凡正规子群。证明中的列关系读作
$$ 1 \cdot 1 + 1 \cdot 1 + 2 \cdot 2 + 3 \cdot (-1) + 3 \cdot (-1) = 0 . $$
这里度数为$3$的两个特征给出$-6$，它是$3$的倍数，其余三个特征给出$6$。在单群中，度数为$3 \nmid \chi(1)$的特征仅给出平凡特征的项$1$，且$1$不是$3$的倍数。

## 定理

::: theorem thm:bpq-burnside (Burnside 的 $p^a q^b$ 定理) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
设$p$和$q$为质数，$a, b \ge 0$。阶为$p^aq^b$的每个群都是可解群。
:::

这就是**伯恩赛德$p^a q^b$定理**，是本章的里程碑。

::: proof
我们对$|G|$作归纳。阶为$1$的群是可解群。设$|G| = p^aq^b > 1$，并假定定理对此类阶中所有更小的阶成立。若$G$是阿贝尔群，则它是可解群。所以设$G$不是阿贝尔群。只需找到一个正规子群$N$，满足$1 \ne N \ne G$。这样$N$和$G/N$的阶都是形如$p^{a'}q^{b'}$的数，且小于$|G|$，所以由归纳假设它们可解。再由A3，@thm:solv-closure第3部分，可知$G$可解。

若 $a = 0$ 或 $b = 0$，则 $G$ 是一个 $p$-群或 $q$-群。由 A3、@prop:act-p-group-center 可知其中心不是 $1$。中心不是 $G$，因为 $G$ 不是阿贝尔群。因此 $N = Z(G)$ 成立。

设$a, b \ge 1$。由A3，@thm:syl-first，所以$G$有阶为$q^b$的子群$Q$。它的中心不等于$1$，因此选取$g \in Z(Q)$使$g \ne 1$。$Q$的每个元素都与$g$可交换，所以$Q \le C_G(g)$。设$C$是$g$的共轭类。由A3，@prop:act-class-size、$|C| = [G : C_G(g)]$，且它整除$[G : Q] = p^a$。

若$|C| = 1$，则$g \in Z(G)$。所以$Z(G) \ne 1$，从而$N = Z(G)$同前面一样可行。若$|C| = p^k$且$k \ge 1$，则由@thm:bpq-prime-power-class知$G$不是单群。由于$G \ne 1$，这就得到正规子群$N$，满足$1 \ne N \ne G$。
:::

我们在两个群上验证这个证明。对阶为$2^2 \cdot 3$的$A_4$，取$q = 3$和$Q = \langle (1\ 2\ 3) \rangle$，令$g = (1\ 2\ 3)$。则$C_G(g) = Q$且$|C| = 12/3 = 4 = 2^2$。所以$A_4$不是单群，事实上$V_4$是正规子群。对阶为$2^3 \cdot 3$的$S_4$，取$q = 2$和Sylow$2$-子群$Q \cong D_4$。它的中心由两个对换的乘积生成，该元素在$S_4$中的共轭类有$3$个元素。所以这一步用到$p = 3$，正如@thm:bpq-prime-power-class之后的例子所示。

@fig:bpq-proof展示了本章的结果如何汇入这个证明。度数整除阶的定理是旁支：类引理不用它，但类引理用了同一节关于中心特征的结果。只有右边的群论内容来自A3。

::: figure fig:bpq-proof {fig=a8-bpq-proof width=0.95}
本章结果导出伯恩赛德定理。一条箭头从一个结果指向使用它的结果。为使图示清晰，大多数后续对@thm:bpq-ring和@prop:bpq-rational的使用未画出。左侧的方框涉及代数整数，中间的方框涉及特征标，右侧的方框是A3中关于中心和西罗子群的事实。
:::

结合A3、@lem:solv-simple，定理说的是：一个非阿贝尔单群的阶至少含三个素因子。这就是@fig:bpq-orders陈述的内容。$A_5$的阶$60 = 2^2 \cdot 3 \cdot 5$含三个素因子，而A3的@thm:alt-a5-simple表明三个就够了。

::: check chk:bpq-milestone
1. $72$、$100$、$120$、$200$和$360$中，@thm:bpq-burnside涵盖了哪些阶？
2. 群$S_4$的共轭类大小是$1, 6, 3, 8, 6$。哪些共轭类的大小是大于$1$的素数幂？它们各自生成哪个正规子群？
3. 在@thm:bpq-burnside的证明中，为何将$g$置于$Q$的中心，而不是作为任意阶为$q$的元素？
:::
