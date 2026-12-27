---
title: p进赋值的证明
---

本节证明@thm:tors-nagell-lutz。工具是$p$-进赋值，它衡量素数$p$整除有理数分子或分母的次数。

## 有理数的赋值

T1 定义了$v_p(n)$，其中$n$为非零整数（@def:cheb-valuation）。对于非零有理数$r = m/n$，规定$v_p(r) = v_p(m) - v_p(n)$，其值与$r$的表示方式无关，并规定$v_p(0) = \infty$。写成$r = p^i u$，其中$u$的分子与分母与$p$互素。则$i = v_p(r)$，并
$$ v_p(rs) = v_p(r) + v_p(s) , \qquad v_p(r + s) \geq \min(v_p(r), v_p(s)) , $$
第二个法则中，当$v_p(r) \neq v_p(s)$时取等号。当$v_p(r - s) \geq m$时，我们记作$r \equiv s \pmod{p^m}$。本节中固定$p$，并记$v = v_p$。

::: lemma lem:tors-denominators (分母的形态)
设 $E : y^2 = x^3 + ax + b$ 与 $a, b \in \mathbb{Z}$，且设 $(x, y) \in E(\mathbb{Q})$。若 $v(x) < 0$，则 $v(x) = -2j$ 与 $v(y) = -3j$ 对某个整数 $j \geq 1$ 成立。若 $v(x) \geq 0$，则 $v(y) \geq 0$。
:::

::: proof
设 $v(x) = -i < 0$。则 $v(x^3) = -3i$，而 $v(ax) \geq -i$ 和 $v(b) \geq 0$。所以 $v(x^3 + ax + b) = -3i$，且 $2v(y) = -3i$。因此 $i$为偶数，$i = 2j$，且 $v(y) = -3j$。若 $v(x) \geq 0$，则 $v(y^2) = v(x^3 + ax + b) \geq 0$，所以 $v(y) \geq 0$。
:::

所以有理点具有最简形式的$x = m/e^2$和$y = n/e^3$，其中$e > 0$：这是计划的第一步。对于$k \geq 1$，令
$$ E(p^k) = \{ O \} \cup \{ (x, y) \in E(\mathbb{Q}) : v_p(x) \leq -2k \} . $$ {#eq:tors-filtration-def}
属于$E(p^j) \setminus E(p^{j+1})$的点恰好满足$v(x) = -2j$；称$j$为它的层级。不在$E(p)$中的点层级为0。

## 滤过定理

在$O$附近，坐标$x$和$y$较大。更好的坐标是
$$ t = \frac{x}{y} , \qquad s = \frac{1}{y} . $$
将$y^2 = x^3 + ax + b$除以$y^3$得到方程
$$ s = t^3 + ats^2 + bs^3 . $$ {#eq:tors-ts-curve}
用射影坐标表示，$t = X/Y$和$s = Z/Y$，所以这个坐标图包含所有满足$Y \neq 0$的点，而$O = [0 : 1 : 0]$就是原点$(0, 0)$。点$-P$的坐标是$(-t, -s)$。层级为$j \geq 1$的点满足$v(t) = j$和$v(s) = 3j$，层级为0的点满足$v(s) \leq 0$或$y = 0$。

::: theorem thm:tors-filtration (按分母的滤过)
设$E : y^2 = x^3 + ax + b$，其中$a, b \in \mathbb{Z}$且$4a^3 + 27b^2 \neq 0$。设$p$为任意素数，并设$k \geq 1$。令$t(P) = x/y$对满足$P \neq O$的$P \in E(p)$有定义，并令$t(O) = 0$。

1. $E(p^k)$是$E(\mathbb{Q})$的子群，且$E(\mathbb{Q}) \supseteq E(p) \supseteq E(p^2) \supseteq \cdots$。
2. 对于$P_1, P_2 \in E(p^k)$，$t(P_1 + P_2) \equiv t(P_1) + t(P_2) \pmod{p^{5k}}$。
3. $E(p)$中唯一有限阶的点是$O$。
:::

::: proof
设$P_1 = (t_1, s_1)$和$P_2 = (t_2, s_2)$属于$E(p^k)$。若其中一个是$O$，或$P_2 = -P_1$，则第1、2部分成立，因为$t(-P) = -t(P)$。因此假设它们都不是$O$，且$P_2 \neq -P_1$。

第一步：直线。将两个点的方程@eq:tors-ts-curve相减，并整理项：
$$ (s_1 - s_2)\, U = (t_1 - t_2)\, V , \quad U = 1 - at_1(s_1 + s_2) - b(s_1^2 + s_1s_2 + s_2^2) , \quad V = t_1^2 + t_1t_2 + t_2^2 + as_2^2 . $$
由于$v(t_i) \geq k$和$v(s_i) \geq 3k$，$U$中1之后的各项的赋值至少为$4k$。因此$v(U) = 0$和$U \neq 0$。若$t_1 = t_2$，则得到$s_1 = s_2$和$P_1 = P_2$。

令$\alpha = V/U$。若$P_1 \neq P_2$，则$t_1 \neq t_2$，且$\alpha$是过这两个点的直线的斜率$(s_1 - s_2)/(t_1 - t_2)$。若$P_1 = P_2$，对@eq:tors-ts-curve作隐函数求导，得到切线斜率$(3t_1^2 + as_1^2)/(1 - 2at_1s_1 - 3bs_1^2)$，它也等于$V/U$。两种情况下都有$v(\alpha) \geq 2k$。直线为$s = \alpha t + \beta$，其中$\beta = s_1 - \alpha t_1$，且$v(\beta) \geq 3k$。

第2步：第三个点。把$s = \alpha t + \beta$代入@eq:tors-ts-curve。得到关于$t$的三次方程，其最高两个系数是
$$ (1 + a\alpha^2 + b\alpha^3)\, t^3 + (2a\alpha\beta + 3b\alpha^2\beta)\, t^2 + \cdots = 0 . $$
首项系数的赋值为 0，所以它不为 0。因此该直线与$E$在$[X : 0 : Z]$处没有交点，因为这样的点需要$Z = \alpha X$和$(1 + a\alpha^2 + b\alpha^3)X^3 = 0$。三个交点都在这个坐标图内，且三次方程的根为$t_1$、$t_2$和第三个根$t_3$，按@def:cubc-multiplicity重数计算。因此该直线与$E$交于$P_1$、$P_2$和$P_3 = (t_3, \alpha t_3 + \beta)$，且由@exr:glaw-collinear-sum有$P_1 + P_2 + P_3 = O$。根的和为
$$ t_1 + t_2 + t_3 = -\frac{2a\alpha\beta + 3b\alpha^2\beta}{1 + a\alpha^2 + b\alpha^3} , $$
且它的赋值至少为$v(\alpha\beta) \geq 5k$。

第3步：求和。于是由$t_3 = -(t_1 + t_2) + w$和$v(w) \geq 5k$得$v(t_3) \geq k$，而$s_3 = \alpha t_3 + \beta$满足$v(s_3) \geq 3k$。若$s_3 = 0$，则由@eq:tors-ts-curve得$t_3 = 0$，且$P_3 = O$。否则$P_3$满足$y = 1/s_3$和$v(y) < 0$，所以$P_3$属于$E(p)$，层级为$v(t_3) \geq k$。两种情形下都有$P_3 \in E(p^k)$，且由$P_1 + P_2 = -P_3 \in E(p^k)$有
$$ t(P_1 + P_2) = -t_3 = t_1 + t_2 - w \equiv t_1 + t_2 \pmod{p^{5k}} . $$
这证明了第2部分。把$-P \in E(p^k)$换成$P \in E(p^k)$，就也证明了第1部分。

第4步：无扭点。设$P \in E(p)$，$P \neq O$，且其阶有限，为$n$；又设$k$为其层级，所以$v(t(P)) = k$。由第2部分和归纳法，对每个$m \geq 1$都有$t(mP) \equiv m\,t(P) \pmod{p^{5k}}$。

若$p \nmid n$，则$0 = t(nP) \equiv n\,t(P)$，所以$v(n\,t(P)) \geq 5k$。但$v(n\,t(P)) = k < 5k$，矛盾。

若$p \mid n$，则$Q = (n/p)P$的阶为$p$，且由第1部分知它属于$E(p)$。设$k'$为其层级。则$0 = t(pQ) \equiv p\,t(Q) \pmod{p^{5k'}}$，所以$1 + k' \geq 5k'$。这对$k' \geq 1$是不可能的。
:::

证明从未除以 2 或除以 3，所以它也适用于$p = 2$和$p = 3$。质数 2 需要这样的谨慎处理。对$E(2)$中的$P$，设其层级为$k$，第2部分给出$t(2P) \equiv 2t(P) \pmod{2^{5k}}$，所以$2P$的层级为$k + 1$。

@fig:tors-filtration展示了$P = (3, 5)$的倍数在$y^2 = x^3 - 2$上的层级。例如，$2P = (129/100, -383/1000)$在$p = 2$和$p = 5$处的层级都是 1。

::: figure fig:tors-filtration {fig=t4-tors-filtration width=0.75}
$nP$的层级$k$，对$P = (3, 5)$在$y^2 = x^3 - 2$上、$n \leq 12$上。上图：$p = 2$，此时把偶数倍加倍会使层级升高 1。下图：$p = 5$，此时层级只在$10P = 5 \cdot 2P$处升高。在两个素数处，奇数倍的层级都是 0。
:::

这一规律来自第2部分。在$p = 2$处，$t(2Q) \equiv 2t(Q)$使$t$的赋值升高 1，所以$2P$、$4P$、$8P$的层级分别为 1、2、3。在$p = 5$处，加倍不改变层级，而$t(5Q) \equiv 5t(Q)$使其升高：$10P = 5(2P)$的层级为 2。

## 纳格尔-卢茨定理的证明

::: proof (@thm:tors-nagell-lutz的证明)
设$P = (x, y)$具有有限阶。第一步是@lem:tors-denominators。

步骤2和3。若$v_p(x) < 0$对素数$p$成立，则$P \in E(p)$由@lem:tors-denominators得出，且$P \neq O$。这与@thm:tors-filtration的第3部分矛盾。因此$v_p(x) \geq 0$对每一个$p$成立，且$x$为整数。由引理可知$v_p(y) \geq 0$对每一个$p$成立，所以$y$也是整数。

第4步。设$y \neq 0$。则$P \neq -P$，所以$2P \neq O$，且$2P$的阶有限。对$2P$应用第2步和第3步，数$X = x(2P)$是整数。由@eq:tors-double-x得$x^4 - 2ax^2 - 8bx + a^2 = 4y^2X$。把它和$x^3 + ax + b = y^2$代入@eq:tors-identity：
$$ D = y^2 \left( 4X(3x^2 + 4a) - (3x^3 - 5ax - 27b) \right) . $$
括号内的数是整数，所以 $y^2 \mid D$。
:::

::: check chk:tors-proof
1. $v_2(3/40)$和$v_5(3/40)$是什么？
2. 点$2P = (129/100, -383/1000)$在$y^2 = x^3 - 2$中位于$E(p)$，对于哪些素数$p$？
3. 在@thm:tors-filtration的证明第4步中，为何阶为$p$的点会给出$1 + k' \geq 5k'$？
:::
