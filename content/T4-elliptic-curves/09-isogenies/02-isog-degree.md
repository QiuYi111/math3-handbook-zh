---
title: 同态的次数
---

第六章通过其第一个坐标的次数来度量一个内射。同样的度量方法适用于每一个同态。

::: definition def:isog-degree (同态的次数)
设$\phi : E \to E'$是一个是同态，且@eq:isog-form，将$r = u/v$写成$u, v \in \overline{K}[x]$互素的形式。是同态的**次数**$\phi$为$\deg \phi = \max(\deg u, \deg v)$。当$r' \neq 0$时，该是同态称为*分离的*，否则称为*非分离的*。我们记$\deg 0 = 0$。
:::

对于作用在$\mathbb{F}_q$上的内射，这是@def:ecff-degree。三个例子：

1. 弗罗贝尼乌斯自同态具有 $r = x^q$，因此 $\deg \varphi = q$，且 $r' = 0$。它不可分离。
2. $y^2 = x^3 - x$的2-同构具有$r = (x^2 - 1)/x$，次数为2，以及$r' = 1 + 1/x^2 \neq 0$。它是分离的。
3. 对于$[2]$在@eq:isog-curve处，切线在$P$处的斜率为$f'(x)/(2y)$，且该切线所截出的三次方程的三个根之和为$\lambda^2 - a_2$。所以
$$ x(2P) = \frac{f'(x)^2 - 4(2x + a_2)f(x)}{4f(x)} . $$ {#eq:isog-duplication}
分子的首项是$9x^4 - 8x^4 = x^4$，在根$e$处$f$的值为$f'(e)^2 \neq 0$，因此分子与分母互素。故得$\deg[2] = 4$。对于简写形式，分子是$x^4 - 2ax^2 - 8bx + a^2$，如第六章所述。

## 度作为域的度

一个同源 $\phi$ 与 @eq:isog-form 给出一个映射 $\phi^* : \overline{K}(E') \to \overline{K}(E)$，它将 $r$ 替换为 $x$，并将 $ys$ 替换为 $y$。它保持 $y^2 = g(x)$，因为 $(ys)^2 = g(r)$，所以它是域的单射同态，其像为 $\overline{K}(r, ys)$。

::: lemma lem:isog-field-degree (该次数是域扩张的次数)
设$\phi : E \to E'$和$\psi : E' \to E''$为同源。则
$$ [\overline{K}(E) : \phi^*\overline{K}(E')] = \deg \phi . $$
复合$\psi\phi$是一个同源，且$\deg(\psi\phi) = \deg \psi \cdot \deg \phi$。
:::

::: proof
由@lem:aclo-rational-degree，$[\overline{K}(x) : \overline{K}(r)] = \deg \phi$，故$[\overline{K}(E) : \overline{K}(r)] = 2\deg \phi$。其次，$ys$不在$\overline{K}(x)$中，因为$s \neq 0$，所以它也不在$\overline{K}(r)$中。它的平方$g(r)$在$\overline{K}(r)$中。因此$[\overline{K}(r, ys) : \overline{K}(r)] = 2$，再由塔律得$[\overline{K}(E) : \overline{K}(r, ys)] = \deg \phi$。

这个复合映射是一个有理映射，它将$O$映到$O''$，其第一个坐标为$r_\psi(r_\phi)$。一个非常数的有理函数$r_\phi$在$\overline{K}$上是超越的。因此，对每个$c \in \overline{K}$都有$u_\psi(r_\phi) - c\,v_\psi(r_\phi) \neq 0$，且$r_\psi(r_\phi)$不是常数。故$\psi\phi$是同源，且$(\psi\phi)^* = \phi^*\psi^*$。在塔$\overline{K}(E) \supseteq \phi^*\overline{K}(E') \supseteq \phi^*\psi^*\overline{K}(E'')$中，上层步骤的次数为$\deg \phi$。下层步骤是$\overline{K}(E') \supseteq \psi^*\overline{K}(E'')$在$\phi^*$下的像，因此其次数为$\deg \psi$。
:::

## 可分性

::: lemma lem:isog-inseparable (不可分同源)
设$\phi$为同源，其中$r = u/v$如@def:isog-degree所述。若$r' = 0$，则$p > 0$，$u' = v' = 0$，且$p$整除$\deg \phi$。
:::

::: proof
由$r' = (u'v - uv')/v^2 = 0$得$u'v = uv'$。因此$u$整除$u'v$；又因$\gcd(u, v) = 1$，它也整除$u'$。由于$\deg u' < \deg u$，必有$u' = 0$。同理，$v' = 0$。若$p = 0$，则$u$和$v$都是常数，$r$也是常数，这是不可能的。因此$p > 0$，由@prop:sepn-inseparable-form得$u = u_1(x^p)$和$v = v_1(x^p)$，其中$\deg \phi = p\max(\deg u_1, \deg v_1)$。
:::

在特征 0 中，每个同源都是可分的。下一个定理说明，次数为$d$的可分同源是$d$对 1 的。

::: theorem thm:isog-kernel-degree (核与次数)
设$\phi : E \to E'$为同源。

1. $\phi$将$E(\overline{K})$满射到$E'(\overline{K})$上，每条纤维$\phi^{-1}(Q)$都是$\ker \phi$的陪集。
2. $\#\ker \phi \leq \deg \phi$，当且仅当$\phi$可分时取等号。
:::

::: proof
我们直接引用以下结论：当$P \neq O$且$v(x(P)) \neq 0$时，$x(\phi(P)) = r(x(P))$；当$v(x(P)) = 0$时，$\phi(P) = O'$[@silverman2009，第 II.2 节]。

设$d = \deg \phi$。设$A$由所有满足$a \in \overline{K}$且满足$g(a) = 0$或$\deg(u - av) < d$的元素组成。向$A$中加入每个$r(x_0)$，其中$x_0$是$f$的根、是$s$的极点，或当$u'v - uv' \neq 0$时是$u'v - uv'$的根。这个集合是有限的：对$\deg(u - av)$的条件至多只排除$u$与$v$首项系数之比。取$Q = (a, b) \in E'(\overline{K})$满足$a \notin A$，于是$b \neq 0$。

设$x_1, \dots, x_k$为$u - av$的互异根。至少有一个根，因为$\deg(u - av) = d \geq 1$；并且$v(x_i) \neq 0$，因为$u$与$v$互素。满足$\phi(P) = Q$的点$P$不是$O$，且有$v(x(P)) \neq 0$，所以$r(x(P)) = a$，并且对某个$i$有$x(P) = x_i$。反之，设$y_i^2 = f(x_i)$，则$y_i \neq 0$。于是$\phi(x_i, \pm y_i) = (a, \pm y_is(x_i))$，且由@eq:isog-form得$(y_is(x_i))^2 = g(a) = b^2 \neq 0$。因此两个点中恰有一个映到$Q$，且$\#\phi^{-1}(Q) = k$。

$\phi$的像是子群，它包含所有满足$a \notin A$的点。若缺少某点$Q$，就会有一个在像之外、形如$Q + \phi(E(\overline{K}))$的无限陪集，这与$A$的有限性矛盾。因此$\phi$是满射。若$\phi(P_0) = Q$，则$\phi(P) = Q$当且仅当$P - P_0 \in \ker \phi$，所以纤维是$P_0 + \ker \phi$。特别地，$\#\ker \phi = k$。

若$\phi$可分，则$u - av$的重根$x_0$会满足$u(x_0) = av(x_0)$和$u'(x_0) = av'(x_0)$。于是$(u'v - uv')(x_0) = 0$，故$a = r(x_0) \in A$，而这一点已被排除。所以$k = d$。若$\phi$不可分，则由@lem:isog-inseparable得$u' = v' = 0$，故$(u - av)' = 0$，且$u - av$的每个根都是重根。于是$k \leq d/2 < d$。
:::

由此可见，同源的核是有限的。弗罗贝尼乌斯自同态的次数为$q$，且核平凡，因此它在$E(\overline{\mathbb{F}}_q)$上是双射。$[2]$的核由$O$和两个点$(e, 0)$、$\deg[2] = 4$组成，所以$[2]$可分。

## 同源的常数

对于满足@eq:isog-form的同源，令$c_\phi = r'/s \in \overline{K}(x)$。对$y^2 = x^3 - x$的 2 次同源，得到$c_\phi = 1$；对$[-1]$，得到$-1$；对$[i]$，得到$-1/i = i$。

::: lemma lem:isog-differential (同源的常数)
设$\phi, \psi : E \to E'$和$\chi : E' \to E''$为同源。

1. $c_\phi$是$\overline{K}$中的常数，且$\phi$可分当且仅当$c_\phi \neq 0$。
2. $c_{\chi\phi} = c_\chi c_\phi$.
3. 若$\phi + \psi \neq 0$，则$c_{\phi + \psi} = c_\phi + c_\psi$。
:::

::: proof
陈述 1 中的第二条断言成立，因为$s \neq 0$。对于陈述 2，复合映射的第一个坐标为$r_\chi(r_\phi)$，第二个坐标为$ys_\phi\,s_\chi(r_\phi)$，因此由链式法则得
$$ c_{\chi\phi} = \frac{r_\chi'(r_\phi)\,r_\phi'}{s_\phi\,s_\chi(r_\phi)} = c_\chi(r_\phi)\,c_\phi . $$
一旦已知$c_\chi$是常数，这就化为$c_\chi c_\phi$。陈述 1 中的常数性以及和法则 3，我们直接引用。在[@silverman2009，第 III.5 节]中，$c_\phi$是$\phi$乘以不变微分$dx/(2y)$所得的因子。它是常数，因为解析微分构成一维空间；该书在命题 III.5.1 之前已指出这一点。该书的定理 III.5.2 证明了和法则。
:::

由于$c_{[1]} = 1$，且对$n \neq 0$有$[n] \neq 0$，由和法则经归纳得$c_{[n]} = n$，并且$c_{[-n]} = c_{[-1]}c_{[n]} = -n$。因此，$[n]$可分当且仅当$p \nmid n$。在$\mathbb{F}_q$上，弗罗贝尼乌斯自同态满足$c_\varphi = 0$。设$r$和$s$为整数，且$p \nmid r$。若$s = 0$，则$r + s\varphi = [r]$可分。若$s \neq 0$且$r + s\varphi = 0$，则$s\varphi = [-r]$，但$c_{s\varphi} = c_{[s]}c_\varphi = 0$和$c_{[-r]} = -r \neq 0$。故$r + s\varphi \neq 0$，由和法则得$c_{r + s\varphi} = r \neq 0$。因此$r + s\varphi$可分。这与@thm:isog-kernel-degree一起证明了@prop:ecff-degree的 (b) 部分。

::: check chk:isog-degree
1. 求$[-1]$和$[i]$的次数，并说明每个是否可分。
2. 在$\mathbb{F}_3$上，$[3]$可分吗？已知$\deg[3] = 9$，@thm:isog-kernel-degree对$\#E[3]$说明了什么？
3. 设$\phi$的次数为 3，$\psi$的次数为 5。若两者都可分，则$\#\ker(\psi\phi)$是多少？
:::
