---
title: 单位的滤过
---

由@prop:lcmp-units可知$K^\times$，若已知$U_K$。第二章定义了子群$U_K^{(n)} = 1 + \pi^n\mathcal{O}_K$。对于$n \geq 1$，我们称$U_K^{(n)}$为$K$的$n$次**高阶单位群**。$U_K^{(1)}$中的元素称为*主单位*。当$u \neq 1$时，$u \in U_K$的层级为$v_K(u - 1)$，即满足$u \in U_K^{(n)}$的最大$n$。

::: proposition prop:lcdv-filtration (滤层的各个商群) {lean="none: this library has stated only part 1, on the first quotient"}
1. 约化给出一个同构$U_K/U_K^{(1)} \cong k^\times$。
2. 对于$n \geq 1$，映射$1 + \pi^nx \mapsto \bar x$将$U_K^{(n)}/U_K^{(n + 1)}$与加法群$k$之间建立同构。
3. 若$k$有$q$个元素，则当$n \geq 1$时，$U_K^{(n)}$在$U_K$中的指数为$(q - 1)q^{n - 1}$。
4. 若$u_j \in U_K^{(n_j)}$与$n_j \to \infty$成立，则乘积$\prod_j u_j$在$U_K$中收敛。
5. 若$k$是特征为$p$的完备域，则$U_K$是所有$[a]$（其中$a \in k^\times$）构成的群与$U_K^{(1)}$的乘积。
:::

::: proof
1. 约化映射$\mathcal{O}_K \to k$把单位映满$k^\times$，其核是$U_K^{(1)}$。

2. 这个映射映满$k$，且$1 + \pi^nx \mapsto 0$恰好对应$U_K^{(n + 1)}$中的元素。它是同态，因为
$$ (1 + \pi^nx)(1 + \pi^ny) = 1 + \pi^n(x + y + \pi^nxy) . $$ {#eq:lcdv-product-level}

3. 把这些商群的阶相乘。

4. 设$P_j$为部分乘积。它们是单位，因此$\lvert P_{j + 1} - P_j \rvert = \lvert u_{j + 1} - 1 \rvert \to 0$。由完备性，它们收敛，且极限是单位，因为$U_K$是闭的。

5. 由第1部分，类$a$中的每个单位$u$都能唯一地写成$[a] \cdot u'$，其中$u' \in U_K^{(1)}$，因为$[a] \in U_K^{(1)}$仅当$a = 1$时成立。
:::

第2部分中的同构依赖于$\pi$。对于另一个素元$\varepsilon\pi$，其值乘以$\bar\varepsilon^{-n}$。@fig:lcdv-filtration展示了这串群。

::: figure fig:lcdv-filtration {fig=t5-lcdv-filtration width=0.95}
群链$U_K \supset U_K^{(1)} \supset U_K^{(2)} \supset \cdots$及其商群。第一个商群是乘法群$k^\times$，其余都是加法群$k$。当$q = 5$时，各群在$U_K$中的指数依次为$4$、$20$、$100$和$500$。
:::

## $p$次方

设$k$的特征为$p$。$U_K^{(1)}$被各高阶单位群所除得到的商群，都是由$k$的若干副本构成的，其中$p$是$0$。因此$u \mapsto u^p$必须提高每个主单位的层级。提高多少？

::: lemma lem:lcdv-p-power (各层级上的$p$次幂) {lean="none: the proof is long and is left to a later pass"}
设$k$的特征为$p > 0$，设$e = e_K$，并设$n \geq 1$为整数。

1. 若$u \in U_K$的层级为$n$，则$v_K(u^p - 1) \geq \min(pn, n + e)$，当$pn \neq n + e$时取等号。
2. 设$K$的特征为$0$，且设$n > \frac e{p - 1}$。则$u \mapsto u^p$是同构$U_K^{(n)} \to U_K^{(n + e)}$。
3. 设$K$的特征为$0$，且$n = \frac e{p - 1}$为整数。设$c \in k^\times$是$p/\pi^e$的类。则$u \mapsto u^p$把$U_K^{(n)}$映射到$U_K^{(n + e)}$。由@prop:lcdv-filtration的第2部分，它在$U_K^{(n)}$和$U_K^{(n + e)}$对下一层群的商上给出映射
$$ k \to k , \qquad a \mapsto a^p + ca . $$ {#eq:lcdv-critical-level}
:::

::: proof
1. 设 $u = 1 + x$ 与 $v_K(x) = n$。则
$$ u^p - 1 = px + \sum_{i = 2}^{p - 1} \binom pi x^i + x^p . $$ {#eq:lcdv-p-power}
第一项的赋值为$n + e$，最后一项为$pn$。若$e$有限，则中间每一项的赋值至少为$e + 2n > n + e$。若$e = \infty$，它们为$0$。所以和的赋值至少是最小值。若$pn \neq n + e$，则恰好有一项的赋值最小。

2. 该条件就是$n + e < pn$，且对所有更大的$n$也成立。由第1部分，层级为$m$的每个$u \in U_K^{(n)}$都被映到层级$m + e$。所以这个映射是单射。在各商群上它是
$$ U_K^{(m)}/U_K^{(m + 1)} \to U_K^{(m + e)}/U_K^{(m + e + 1)} , \qquad a \mapsto ca , $$
由@eq:lcdv-p-power的第一项可知，它对每个$m \geq n$都是双射$k \to k$。设$w \in U_K^{(n + e)}$。存在$u_0 \in U_K^{(n)}$，使$wu_0^{-p} \in U_K^{(n + e + 1)}$。于是存在$u_1 \in U_K^{(n + 1)}$，使$w(u_0u_1)^{-p} \in U_K^{(n + e + 2)}$，依此类推。乘积$u = u_0u_1u_2 \cdots$收敛，且$u^p = w$。

3. 现在 $pn = n + e$。对于 $x = \pi^ny$，@eq:lcdv-p-power 的首项和末项分别是 $\pi^{n + e}(p/\pi^e)y$ 和 $\pi^{pn}y^p$。其余各项都能被 $\pi^{n + e + 1}$ 整除。
:::

@fig:lcdv-p-power画出了这一规则。在临界层级$e/(p - 1)$以下，层级乘以$p$，与特征$p$的情形一样。在临界层级以上，则加上$e$。

::: figure fig:lcdv-p-power {fig=t5-lcdv-p-power width=0.95}
$u^p$相对于$u$的层级$n$的层级，其中$p = 3$、$e_K = 4$。这些点表示$\min(3n, n + 4)$。两条线在临界层级$n = e_K/(p - 1) = 2$相交。在那里，$u^3$的层级可以大于$6$，箭头标出了这一点。
:::

::: corollary cor:lcdv-p-roots ($p$次单位根) {lean="none: the proof needs the rule for the p-th power on the levels, which this library has not stated yet"}
设$K$是混合特征的域，剩余域$k$的特征为$p$，并设$e = e_K$。

1. 阶为$p$的元素$\zeta \in K$在$K^\times$中的层级为$\frac e{p - 1}$。当$n > \frac e{p - 1}$时，群$U_K^{(n)}$除$1$外没有有限阶元素。
2. $K$中含有阶为$p$的元素，当且仅当$p - 1$整除$e$，且$-c$是$k$中的$(p - 1)$次幂，其中$c$是$p/\pi^e$的类。
:::

::: proof
1. $\zeta$在$k$中的类是$x^p - 1 = (x - 1)^p$的根，所以$\zeta \in U_K^{(1)}$。设$n$是它的层级。由于$\zeta^p - 1 = 0$，引理第1部分只允许$pn = n + e$。设$u \in U_K^{(n)}$的阶有限，为$m > 1$，且$n > \frac{e}{p - 1}$。若$p$整除$m$，则$u^{m/p}$是$U_K^{(n)}$中阶为$p$的元素，这与引理第2部分矛盾。所以$p$不整除$m$，且$m$是$\mathcal{O}_K$中的单位。当$u = 1 + x$时，数$u^m - 1 = mx + \cdots$的赋值为$v_K(x) < \infty$。这是一个矛盾。

2. 若$\zeta$存在，则$n = \frac e{p - 1}$是整数，且$(\zeta - 1)/\pi^n$的类$a \neq 0$满足$a^p + ca = 0$，因此$a^{p - 1} = -c$。反之，设$n(p - 1) = e$且$a^{p - 1} = -c$。取$u \in U_K^{(n)}$属于类$a$。由引理第3部分，$u^p \in U_K^{(n + e + 1)}$。由第2部分，存在$w \in U_K^{(n + 1)}$使$w^p = u^p$。元素$u/w$的层级为$n$，它的$p$次幂为$1$。
:::

::: example ex:lcdv-roots-of-order-p (哪些域含有$p$次单位根？)
当$p$为奇数时，数$p - 1$不整除$e = 1$。所以$\mathbb{Q}_p$中没有阶为$p$的单位根。对于$p = 2$，当$\pi = 2$、$c = 1$时条件成立，我们得到$-1$。设$K$含有$\mathbb{Q}_3$，其中$e_K = 2$，并设$\pi^2 = 3\varepsilon$。则$c = \bar\varepsilon^{-1}$，且$K$含有阶为$3$的元素，当且仅当$-\bar\varepsilon$是$k$中的平方。对于$\mathbb{Q}_3(\sqrt{-3})$，可取$\varepsilon = -1$，这些元素存在。对于$\mathbb{Q}_3(\sqrt3)$，有$\varepsilon = 1$，且$-1$不是$\mathbb{F}_3$中的平方。所以这个域中没有阶为$3$的元素。
:::

::: check chk:lcdv-filtration
1. $U_K^{(3)}$在$U_K$中的指数对于$K = \mathbb{Q}_2$和对于$K = \mathbb{Q}_2(i)$分别是多少？
2. $(1 + \pi)^3$在$K = \mathbb{Q}_3(\sqrt3)$和$\pi = \sqrt3$的哪个层级？
3. 证明：当$p$为奇数时，$1 + p^2\mathbb{Z}_p$中的每个元素都是$\mathbb{Q}_p$中的$p$次幂。当$p = 2$时，结论如何？
:::
