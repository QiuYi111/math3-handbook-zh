---
title: 相干性定理
---

在严格幺半范畴中，所有形式态射都是恒等态射。每个幺半范畴都等价于一个严格的。所以似乎所有形式图都可交换。这里有个缺口：等价$\Lambda$是强函子，不是严格函子。它把$\alpha$映成一个态射，这个态射只在映射$\varphi$的意义下是恒等。我们必须跟踪这些映射。

## 该陈述

::: theorem thm:mlch-coherence (Mac Lane 相干定理)
设$S$是集合，$v$和$w$是$S$上的词。如果$\bar v = \bar w$，那么在自由幺半范畴$\mathcal{F}(S)$中恰有一个态射$v \to w$，而且它是同构。如果$\bar v \neq \bar w$，那么一个也没有。
:::

::: corollary cor:mlch-diagrams (形式图都可交换)
设$\mathcal{C}$是幺半范畴，$X_s$是$\mathcal{C}$的对象，其中$s \in S$。

1. 如果$f, g \colon v \to w$是形式态射，那么$f(X) = g(X)$。所以$\mathcal{C}$中每个形式图都可交换。
2. 同构$f(X) \colon v(X) \to w(X)$关于对象$X_s$自然。
:::

证明@thm:mlch-coherence的思路：

1. 存在性：我们通过把括号往右移、去掉单位，把每个词化为标准形。
2. 为证明唯一性，我们将@thm:mlch-strictification中的函子$\Lambda$作用于$\mathcal{C} = \mathcal{F}(S)$。对每个词$v$，我们构造一个同构$\varphi_v \colon N(v) \to \Lambda(v)$，其中$N(v)$仅依赖于$\bar v$。
3. 每一个生成元$f \colon v \to w$满足$\Lambda(f) \circ \varphi_v = \varphi_w$。这一性质推广到所有形式映射。
4. 所以$\Lambda(f) = \varphi_w \circ \varphi_v^{-1}$只依赖于$v$和$w$。函子$\Lambda$是忠实的，因此$f$也只依赖于$v$和$w$。

## 证明

::: proof
*Plain 词不同时没有态射。* 每个$\alpha$、$\lambda$、$\rho$的源和目标 Plain 词相同，恒等态射的逆的源和目标也是如此。这个性质对复合保持。它对$f \otimes f'$也保持，因为$\overline{v \otimes v'} = \bar v \, \bar v'$。所以每个形式态射连接的两个词 Plain 词相同。

*存在性。* 先证：对任意有限字母序列$p$和$q$，在标准形之间存在形式态射$j_{p, q} \colon r(p) \otimes r(q) \to r(p \, q)$。若$p = ()$，取$\lambda$。若$q = ()$，取$\rho$。现在设二者都非空。我们对$p$的长度作归纳。若$p = s$是单个字母，则$s \otimes r(q) = r(s \, q)$，取恒等态射。若$p = s \, p'$且$p' \neq ()$，取
$$ (s \otimes r(p')) \otimes r(q) \xrightarrow{\alpha} s \otimes (r(p') \otimes r(q)) \xrightarrow{1 \otimes j_{p', q}} s \otimes r(p' \, q) = r(p \, q) . $$
接下来我们证明每个词$v$都有形式态射$n_v \colon v \to r(\bar v)$。对单个字母和$I$，取恒等态射。对$v = u \otimes w$，取$n_v = j_{\bar u, \bar w} \circ (n_u \otimes n_w)$。所有形式态射都是同构。所以若$\bar v = \bar w$，则$n_w^{-1} \circ n_v \colon v \to w$是形式态射。

*映射$\varphi_v$。* 设$\Lambda \colon \mathcal{F}(S) \to \mathcal{D}$是@thm:mlch-strictification中的函子$\mathcal{C} = \mathcal{F}(S)$，所以$\mathcal{D} = \mathcal{E}(\mathcal{F}(S))$是严格的。对词$v$，$\bar v = s_1, \dots, s_n$，令
$$ N(v) = \Lambda(s_1) \otimes \Lambda(s_2) \otimes \dots \otimes \Lambda(s_n) , $$
且对$n = 0$，$N(v) = I$。因为$\mathcal{D}$严格，我们不需要括号，且$N(v \otimes w) = N(v) \otimes N(w)$。我们用递归定义同构$\varphi_v \colon N(v) \to \Lambda(v)$。对单个字母，$\varphi_s$是恒等映射。对词$I$，它是映射$\varphi_0 \colon I \to \Lambda(I)$。对乘积，它是
$$ \varphi_{v \otimes w} = \varphi_{v, w} \circ (\varphi_v \otimes \varphi_w) \colon N(v) \otimes N(w) \to \Lambda(v) \otimes \Lambda(w) \to \Lambda(v \otimes w) . $$ {#eq:mlch-phi-recursion}

*断言。* 对每个形式态射$f \colon v \to w$，有
$$ \Lambda(f) \circ \varphi_v = \varphi_w . $$ {#eq:mlch-claim}
两边都从$N(v) = N(w)$出发。我们先对生成元验证断言，再验证组合方式。

*结合子。* 两个括号给出
$$ \begin{aligned} \varphi_{(u \otimes v) \otimes w} &= \varphi_{u \otimes v, w} \circ (\varphi_{u, v} \otimes 1) \circ (\varphi_u \otimes \varphi_v \otimes \varphi_w) , \\ \varphi_{u \otimes (v \otimes w)} &= \varphi_{u, v \otimes w} \circ (1 \otimes \varphi_{v, w}) \circ (\varphi_u \otimes \varphi_v \otimes \varphi_w) . \end{aligned} $$
$\mathcal{D}$的结合子是恒等映射。所以@def:mcc-monoidal-functor中$\Lambda$的第一个方程是$\Lambda(\alpha_{u, v, w}) \circ \varphi_{u \otimes v, w} \circ (\varphi_{u, v} \otimes 1) = \varphi_{u, v \otimes w} \circ (1 \otimes \varphi_{v, w})$。再与$\varphi_u \otimes \varphi_v \otimes \varphi_w$复合，就得到$\alpha_{u, v, w}$的断言。@fig:mlch-ladder展示了三个字母时的这一步。

*单位映射。* 有 $\varphi_{I \otimes v} = \varphi_{I, v} \circ (\varphi_0 \otimes \varphi_v) = \varphi_{I, v} \circ (\varphi_0 \otimes 1) \circ \varphi_v$。对 @def:mcc-monoidal-functor 中代入 $\lambda = 1$ = $\mathcal{D}$ 的情形，第二个方程表明 $\Lambda(\lambda_v) \circ \varphi_{I, v} \circ (\varphi_0 \otimes 1) = 1$。因此 $\Lambda(\lambda_v) \circ \varphi_{I \otimes v} = \varphi_v$。第三个方程给出关于 $\rho_v$ 的结论。

组合。该结论对恒等式成立。如果它对$f \colon u \to v$和$g \colon v \to w$成立，则$\Lambda(g \circ f) \circ \varphi_u = \Lambda(g) \circ \varphi_v = \varphi_w$成立。如果它对$f \colon v \to w$成立，则$\Lambda(f^{-1}) \circ \varphi_w = \Lambda(f)^{-1} \circ \Lambda(f) \circ \varphi_v = \varphi_v$成立。如果它对$f \colon v \to w$和$f' \colon v' \to w'$成立，则$\varphi$的自然性给出
$$ \Lambda(f \otimes f') \circ \varphi_{v \otimes v'} = \varphi_{w, w'} \circ (\Lambda(f) \otimes \Lambda(f')) \circ (\varphi_v \otimes \varphi_{v'}) = \varphi_{w, w'} \circ (\varphi_w \otimes \varphi_{w'}) = \varphi_{w \otimes w'} . $$
每个形式态射都是按这些方式构造的，所以@eq:mlch-claim对所有情形都成立。

*唯一性。* 设 $f, g \colon v \to w$ 是形式态射。由 @eq:mlch-claim 得 $\Lambda(f) = \varphi_w \circ \varphi_v^{-1} = \Lambda(g)$。函子 $\Lambda$ 是忠实的，所以 $f = g$。
:::

::: figure fig:mlch-ladder {fig=f14-mlch-ladder width=0.95}
关于结合子的断言。两列分别是 $\varphi_v$ 和 $\varphi_w$ 的算法，其中 $v = (a \otimes b) \otimes c$，$w = a \otimes (b \otimes c)$。它们从同一对象 $N$ 出发，先把两个因子合并：左边是 $a, b$，右边是 $b, c$。最后一行是 $\Lambda(\alpha)$。外圈方块是三因子的单子函子法则，只是把严格范畴的结合子换成了单位元。
:::

::: proof
*@cor:mlch-diagrams的证明。* 由@thm:mlch-coherence，$f = g$在$\mathcal{F}(S)$中成立，因此$f(X) = \operatorname{ev}_X(f) = \operatorname{ev}_X(g) = g(X)$。形式图是$\mathcal{F}(S)$中一个图的像，而在那里，任何具有相同源和目标的两个复合都相等。

第二部分中，设 $h_s \colon X_s \to Y_s$ 为 $\mathcal{C}$ 中的态射。对词 $v$，记 $v(h) \colon v(X) \to v(Y)$ 为如下态射：每个字母换成 $h_s$，每个 $I$ 换成 $1_I$。要证 $w(h) \circ f(X) = f(Y) \circ v(h)$。当 f 是 $f = \alpha$、$\lambda$ 或 $\rho$ 时，这就是这些映射关于 $\mathcal{C}$ 的自然性。该结论对逆态射、复合以及由交换律得到的张量积都成立。
:::

再结合 @thm:mlch-strictification，这就证明了 F6 所述的一致性定理（@thm:mcc-coherence）。我们只用了五边形、三角形和凯利定理，没有用别的。

## 如何使用它

::: example ex:mlch-one-line (一行写出的等式)
在一个单子范畴中，我们比较两个从$((A \otimes I) \otimes B) \otimes C$到$A \otimes (B \otimes C)$的映射。第一个映射先一次性移除单位，然后移动括号：
$$ \alpha_{A, B, C} \circ ((\rho_A \otimes 1_B) \otimes 1_C) . $$
第二个映射先移动括号，最后再去掉单位：
$$ (1_A \otimes \lambda_{B \otimes C}) \circ (1_A \otimes \alpha_{I, B, C}) \circ \alpha_{A, I \otimes B, C} \circ (\alpha_{A, I, B} \otimes 1_C) . $$
两者都是从词 $((a \otimes I) \otimes b) \otimes c$ 到词 $a \otimes (b \otimes c)$ 的形式态射，所以由 @cor:mlch-diagrams 知它们相等。手工证明依次用到 @thm:mnct-kelly 的第一个方程、$\alpha$ 的自然性和三角形。
:::

*本卷的约定。* 从今以后，我们把 $A \otimes B \otimes C$ 写成不带括号的形式，用 $A$ 表示 $I \otimes A$ 和 $A \otimes I$。只要一致性定理允许，公式中就省略 $\alpha$、$\lambda$ 和 $\rho$。不带括号的公式，表示在需要处加上括号和形式态射后得到的任一公式。固定源和目标的括号后，由 @cor:mlch-diagrams 可知各种加法都给出同一个态射。例如，设 $f \colon A \otimes B \to C$ 和 $g \colon D \to B \otimes E$。公式
$$ (f \otimes 1_E) \circ (1_A \otimes g) \colon A \otimes D \to C \otimes E $$
有缺口：因为 $1_A \otimes g$ 止于 $A \otimes (B \otimes E)$，而 $f \otimes 1_E$ 始于 $(A \otimes B) \otimes E$。唯一能补缺的形式态射是 $\alpha_{A, B, E}^{-1}$。本章其余部分处理的是映射，所以我们仍然写出它们。

::: check chk:mlch-coherence
1. 在证明中，我们何时需要$\Lambda$是忠实的，何时需要$\mathcal{D}$是严格的？
2. $\lambda_I = \rho_I$ 是 @cor:mlch-diagrams 的一个特例吗？能否用它证明 @thm:mnct-kelly 的第三个方程？
3. 写出证明中对 $v = (a \otimes b) \otimes (c \otimes d)$ 所用的映射 $n_v$。
:::
