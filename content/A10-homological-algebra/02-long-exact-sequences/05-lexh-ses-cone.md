---
title: 短正合序列是一个锥
---

## 比较

设 $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ 是复形的短正合序列。那么 $C$ 是 $f$ 的余核。它与 $f$ 的锥通过一个态射相联系：
$$ \varphi\colon \operatorname{cone}(f) \to C, \qquad \varphi(a, b) = gb . $$ {#eq:lexh-phi}
它与微分可交换，因为 $g(fa + db) = dgb$。

::: proposition prop:lexh-ses-cone (锥与商) {lean="none: the proof is long and is left to a later pass"}
对于一个阿贝尔范畴中复形的短正合序列，$\varphi\colon \operatorname{cone}(f) \to C$是准同构。
:::

::: proof
$\varphi$ 是满射，因为 $g$ 是满射。它的核由满足 $gb = 0$ 的 $(a, b)$ 组成，即形如 $b = fa'$ 的元素，其中 $a'\colon X \to A^i$ 唯一。所以 $(a, a') \mapsto (a, fa')$ 是从 $\operatorname{cone}(1_A)$ 到 $\ker \varphi$ 的同构；由 $d(a, fa') = (-da,\ f(a + da'))$，它与微分交换。由 @ex:lexh-cones，$\operatorname{cone}(1_A)$ 可缩，所以 $\ker \varphi$ 无环。$0 \to \ker\varphi \to \operatorname{cone}(f) \to C \to 0$ 的长正合序列表明 $\varphi$ 是拟同构。
:::

对于$n\colon C \to C$，这是@ex:lexh-cones关于$\operatorname{cone}(n)$具有$C/nC$上同调的断言。

## 一个符号

现在$H^i(C)$有两个到$H^{i+1}(A)$的态射：连接态射$\delta$，以及通过锥的$H^i(\pi) H^i(\varphi)^{-1}$。它们不相等。

::: proposition prop:lexh-triangle-sign (三角形的符号) {lean="none: the proof is long and is left to a later pass"}
对于一个阿贝尔范畴中复形的短正合序列，
$$ \delta \circ H^i(\varphi) = -H^i(\pi) . $$ {#eq:lexh-sign}
所以复合 $H^i(C) \cong H^i(\operatorname{cone}(f)) \to H^{i+1}(A)$ 是 $-\delta$。
:::

::: proof
设 $(a, b)\colon X \to \operatorname{cone}(f)^i$ 是一个上循环。那么 $da = 0$ 且 $fa + db = 0$。$C$ 的上循环 $\varphi(a, b) = gb$ 有提升 $b$，并且 $db = f(-a)$。由 @prop:lexh-delta-formula，$\delta[gb] = -[a] = -H^i(\pi)[(a, b)]$。乘上覆盖之后，每个到 $H^i(\operatorname{cone}(f))$ 的态射都是某个上循环的类。
:::

::: example ex:lexh-sign (三元域上的符号)
设 $A = \mathbb{F}_3[-1]$；设 $B$ 在次数 $0$ 和 $1$ 上为 $\mathbb{F}_3 \xrightarrow{1} \mathbb{F}_3$，且 $C = \mathbb{F}_3$ 在次数 $0$。次数 $1$ 中的包含映射 $f$ 与次数 $0$ 中的商映射 $g$ 构成短正合序列。令 $c = 1$。它的提升是 $b = 1$，并且 $db = 1$，所以 $\delta[1] = [1]$。$\operatorname{cone}(f)$ 在次数 $0$ 中的上循环是一对 $(a, b)$，满足 $a + b = 0$。送到 $c = 1$ 的那个是 $(-1, 1)$，并且 $\pi(-1, 1) = -1$。在 $\mathbb{F}_3$ 中，有 $-1 \neq 1$。
:::

这本书保留了$\pi$，并将符号放入比较中。@exr:lexh-negative研究了另一种选择，$-\pi$。

## 在每一阶都分裂的序列

$\varphi$在什么情况下是同伦等价？在@ex:chcx-no-inverse中不是：在度数$0$的序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$中，态射$\varphi$是准同构$P \to \mathbb{Z}/2$，但它在$\mathsf{K}(\mathsf{Ab})$中没有逆。

::: definition def:lexh-split (逐次分裂序列) {lean="none: the definition is left to a later pass, with the results that use it"}
加法范畴中的**逐次分裂序列**由复形态射 $A \xrightarrow{f} B \xrightarrow{g} C$ 以及对每个 $i$ 的态射 $s^i\colon C^i \to B^i$ 和 $r^i\colon B^i \to A^i$ 组成，满足
$$ rf = 1, \qquad gs = 1, \qquad gf = 0, \qquad rs = 0, \qquad fr + sg = 1 . $$ {#eq:lexh-split}
:::

所以每个$B^i$都是双积$A^i \oplus C^i$，但$s$和$r$不一定与微分交换。在阿贝尔范畴中，若每个$g^i$都有一个截面$s^i$，则短正合序列就具有这种形式。此时$r^i$由$fr = 1 - sg$决定。当$C^i$是投射对象，或当$A^i$是内射对象时，这种情况总是成立。锥的序列@eq:lexh-cone-ses在每一维都分裂，具有$s(a) = (a, 0)$和$r(a, b) = b$。

::: theorem thm:lexh-split-cone (逐维分裂的序列与锥) {lean="none: the proof is long and is left to a later pass"}
设$A \xrightarrow{f} B \xrightarrow{g} C$连同$s$和$r$为加法范畴中的一个逐维分裂序列。令
$$ \theta = r\,d\,s\colon C^i \to A^{i+1} . $$ {#eq:lexh-theta}

1. $\theta\colon C \to A[1]$是一个复形的态射。在阿贝尔范畴中$H^i(\theta) = \delta$。
2. $\varphi\colon \operatorname{cone}(f) \to C$是同伦等价。其逆是$\psi(c) = (-\theta c,\ sc)$，且$\varphi\psi = 1$。
3. $\varphi\iota = g$ 和 $\pi\psi = -\theta$。
:::

::: proof
首先我们将$d$与$s$和$r$进行比较。我们有$g(ds - sd) = dgs - d = 0$。所以$ds - sd = (fr + sg)(ds - sd) = fr(ds - sd) = frds$，因为$rs = 0$。也就是说
$$ ds = sd + f\theta . $$ {#eq:lexh-ds}
同样地，$(rd - dr)f = 0$，所以$rd - dr = (rd - dr)sg = rdsg$，且
$$ rd = dr + \theta g . $$ {#eq:lexh-rd}

*第一部分.* 对@eq:lexh-ds作用$d$。于是$0 = d^2s = dsd + f d\theta = (sd + f\theta)d + fd\theta = f(\theta d + d\theta)$。由于$rf = 1$，得$\theta d = -d\theta$，而$-d$是$A[1]$的微分。若$c$是上循环，则$sc$是$c$的提升，且$dsc = f\theta c$。因此由@prop:lexh-delta-formula得$\delta[c] = [\theta c]$。

*第二部分.* 态射$\psi$与微分交换：
$$ d\psi(c) = \bigl(d\theta c,\ -f\theta c + dsc\bigr) = \bigl(-\theta dc,\ sdc\bigr) = \psi(dc) . $$
又$\varphi\psi = gs = 1$。对于另一个复合，令$h(a, b) = (rb, 0)$。于是
$$ \begin{aligned} (dh + hd)(a, b) &= (-drb,\ frb) + \bigl(r(fa + db),\ 0\bigr) \\ &= (a + \theta gb,\ frb) = (a, b) - (-\theta gb,\ sgb) = (1 - \psi\varphi)(a, b) , \end{aligned} $$
其中我们使用了@eq:lexh-rd和$frb = b - sgb$。

*第三部分.* 两个方程都来自定义。
:::

因此在$\mathsf{K}(\mathcal{A})$中，序列$A \to B \to C$连同$-\theta\colon C \to A[1]$与序列$A \to B \to \operatorname{cone}(f) \to A[1]$同构。符号即@prop:lexh-triangle-sign中的符号。@exr:lexh-not-split说明了$\theta$如何判定该序列作为复形序列是否分裂。

## 圆柱体

如果把目标的复形换成与它同伦等价的复形，那么每个态射都可以成为某个逐维分裂序列的第一个态射。

::: definition def:lexh-cylinder (态射的圆柱体) {lean="none: Mathlib has no the mapping cylinder of a morphism of complexes"}
设$f\colon A \to B$是加法范畴中复形间的态射。形态$f$的**圆柱**是复形$\operatorname{cyl}(f)$，其
$$ \operatorname{cyl}(f)^i = A^i \oplus A^{i+1} \oplus B^i, \qquad d(a, a', b) = (da - a',\ -da',\ fa' + db) . $$ {#eq:lexh-cylinder}
:::

::: proposition prop:lexh-cylinder (圆柱与圆锥) {lean="none: the statement uses the mapping cylinder of a morphism of complexes, which Mathlib does not have"}
令$k(a) = (a, 0, 0)$，$j(b) = (0, 0, b)$，$q(a, a', b) = fa + b$。则$d^2 = 0$在$\operatorname{cyl}(f)$中成立，且$k$、$j$和$q$是复形态射，满足$qk = f$和$qj = 1$。态射$q\colon \operatorname{cyl}(f) \to B$是同伦等价，其逆为$j$。存在逐维分裂序列
$$ A \xrightarrow{\ k\ } \operatorname{cyl}(f) \xrightarrow{\ (a, a', b) \mapsto (a', b)\ } \operatorname{cone}(f) . $$ {#eq:lexh-cylinder-sequence}
:::

::: proof
$d^2(a, a', b)$的第一个分量是$d(da - a') + da' = 0$，另两个分量是锥的相应分量。又$qd(a, a', b) = fda - fa' + fa' + db = dq(a, a', b)$，关于$k$和$j$的陈述是直接的。令$h(a, a', b) = (0, -a, 0)$。于是
$$ (dh + hd)(a, a', b) = (a,\ da,\ -fa) + (0,\ -da + a',\ 0) = (a,\ a',\ -fa) = (1 - jq)(a, a', b) . $$
该序列由$s(a', b) = (0, a', b)$和$r(a, a', b) = a$分裂。
:::

@fig:lexh-cylinder画出三个复形。对序列@eq:lexh-cylinder-sequence，有$\theta(a', b) = rds(a', b) = -a'$。所以$-\theta = \pi$，与上面的符号一致。在拓扑中，映射$X \to Y$的圆柱把$X \times [0, 1]$沿一端粘到$Y$上，而锥把另一端缩成一点。

::: figure fig:lexh-cylinder {fig=a10-lexh-cylinder width=0.95}
$f$的圆柱及其商，对应从线段$A$到线段$B$的态射。左图：圆柱的顶部包含$A$，底部包含$B$。右图：对$A$的商是锥。
:::

::: check chk:lexh-ses-cone
1. 设$f\colon A \to B$在$\mathsf{Ch}(\mathcal{A})$中是单态射，且是拟同构，其中$\mathcal{A}$是阿贝尔范畴。$B/f(A)$的上同调是什么？
2. 在@thm:lexh-split-cone中，设$s$与微分交换。$\theta$和$\delta$是什么？
3. 对$f\colon 0 \to B$和$f\colon A \to 0$，分别描述$\operatorname{cyl}(f)$。
:::
