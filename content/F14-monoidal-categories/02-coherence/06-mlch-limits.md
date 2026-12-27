---
title: 该定理没有说明的内容
---

在一个单态范畴中，所有结合子的图都成立。人们常说这句话，但这是错误的。取 $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ 并带上 @prop:mnct-z2 的符号，假设我们已将其化为骨架形式，使得同构对象相等。令 $T$ 为对象 $K_1$。那么 $(T \otimes T) \otimes T$ 和 $T \otimes (T \otimes T)$ 都是对象 $T$。结合子 $\alpha_{T, T, T}$ 是一个从 $T \to T$ 到 $1_T$ 的映射。如果通过 $x \otimes y \mapsto xy$ 将 $K_1 \otimes K_1$ 与 $K_0$ 识别，将 $K_0 \otimes K_1$ 与 $K_1 \otimes K_0$ 与 $K_1$ 识别，那么 $\alpha_{T, T, T}$ 是乘法 $-1$。因此，当 $1 \neq -1$ 在 $K$ 中时，这两个箭头是不同的。

这不违背一致性定理。两个词 $(t \otimes t) \otimes t$ 和 $t \otimes (t \otimes t)$ 只是碰巧取值相同，这两个箭头并不是同一对词之间两个形式态射的取值。图还可能以另一种方式脱离定理：其中有一个映射不是由 $\alpha$、$\lambda$ 和 $\rho$ 构造出来的。

::: example ex:mlch-not-formal (一个非形式的图)
设 $V$ 是维数至少为 $2$ 的 $K$-空间。交换映射 $\sigma \colon V \otimes V \to V \otimes V$（$x \otimes y \mapsto y \otimes x$）是由公式给出的同构。但仍有 $\sigma \neq 1$，因为 $\sigma(e_1 \otimes e_2) = e_2 \otimes e_1$。唯一的 $a \otimes a \to a \otimes a$ 形式态射是恒等态射，所以 $\sigma$ 不是形式的。它交换两个字母，而形式态射保持顺序。交换映射需要另一些公理和另一个定理，这是第五章的内容。
:::

## 不严格的骨架

在 @ex:mlch-matrices 中，有限维空间的一个骨架是严格的。我们能否总能选取一个骨架，使其上的张量积严格满足结合律？第一个反例涉及无限集。麦克莱恩的书在约翰·艾斯贝尔的名下记载了它[@maclane1998，第七章]。

设 $\mathcal{S}$ 为所有有限或可数集合构成的范畴的一个骨架。它只有一个无限对象 $N$，我们可以取 $N = \mathbb{N}$。集合 $N \times N$ 是可数无限的。所以在 $\mathcal{S}$ 中，$N$ 与自身的每个积仍是对象 $N$，只是投影的方式有所不同。

::: proposition prop:mlch-isbell (艾斯贝尔的例子)
在 $\mathcal{S}$ 中选取乘积：对每个对象对 $A$ 和 $B$，选一个对象 $A \times B$ 及到 $A$ 和 $B$ 的投影。然后存在映射 $f, g, h \colon N \to N$，满足 $f \times (g \times h) \neq (f \times g) \times h$。所以无论怎样选取乘积和结合子，$(\mathcal{S}, \times)$ 都不是严格单子范畴。
:::

::: proof
这里 $N \times N = N$。设 $p, q \colon N \to N$ 是该积选定的投影。对 $f, g \colon N \to N$，映射 $f \times g \colon N \to N$ 是唯一满足 $p \circ (f \times g) = f \circ p$ 和 $q \circ (f \times g) = g \circ q$ 的映射。映射 $p$ 和 $q$ 都是满射，因为每一对元素都来自 $N$ 中的某个元素。

假设对所有 $f$、$g$ 和 $h$ 都有 $f \times (g \times h) = (f \times g) \times h$。我们与 $p$ 作复合。左边得到 $f \circ p$，右边得到 $(f \times g) \circ p$。由于 $p$ 是满射，因此有 $f = f \times g$。现在我们与 $q$ 作复合。左边得到 $(g \times h) \circ q$，右边得到 $h \circ q$。因此对所有 $g$ 和 $h$ 有 $g \times h = h$。综上，对所有 $f, g \colon N \to N$ 有 $f = f \times g = g$。但这不成立，因为存在不同的映射 $N \to N$。

若 $\alpha$ 是恒等映射，则其自然性就是方程 $f \times (g \times h) = (f \times g) \times h$。所以无论怎样选取，$\alpha$ 都不可能是恒等映射。
:::

::: example ex:mlch-isbell-numbers (两侧不同的一个例子)
我们选一个双射：每个满足 $k + 1 \ge 1$ 的数 $2^m (2n + 1)$ 恰好对应一对 $(m, n)$。用 $k = 2^m(2n + 1) - 1$ 表示对 $(m, n)$。于是 $0$ 表示 $(0, 0)$，$1$ 表示 $(1, 0)$，$2$ 表示 $(0, 1)$。令 $f(n) = n + 1$，$g(n) = 2n$。数 $2$ 表示 $(0, 1)$，而 $f \times g$ 把这对元素映到 $(1, 2)$。对 $(1, 2)$ 应用后得到的数是 $2 \cdot 5 - 1 = 9$。但 $f(2) = 3$，$g(2) = 4$，所以 $f \times g$ 既不是 $f$ 也不是 $g$。@fig:mlch-isbell 的左半部分显示了这一步。

现在取 $h = 1$，并再看数 $2$。对于 $f \times (g \times 1)$，我们将 $f$ 作用于 $0$，并将 $g \times 1$ 作用于 $1$。数 $1$ 表示 $(1, 0)$，而 $g \times 1$ 将其送到 $(2, 0)$，它具有数 $3$。于是我们得到 $(1, 3)$，即数 $13$。对于 $(f \times g) \times 1$，我们将 $f \times g$ 作用于 $0$，它表示 $(0, 0)$。这给出 $(1, 0)$，即数 $1$。第二个条目保持为 $1$。于是我们得到 $(1, 1)$，即数 $5$。
:::

::: figure fig:mlch-isbell {fig=f14-mlch-isbell width=0.95}
艾斯贝尔的示例，取 $f(n) = n + 1$ 和 $g(n) = 2n$。左图：列 $m$、行 $n$ 处的数字表示一对 $(m, n)$，其值为 $2^m(2n + 1) - 1$。若令 $f \times g$，则列增加 1，行加倍；所以它把 $2$ 映到 $9$。右图：在数 $2$ 处，$f$、$g$ 和 $1$ 的两种乘积。一种给出 $13$，另一种给出 $5$。
:::

## 同时严格且是骨架

第二个反例只需维数为 $1$ 的空间和一个符号。由 @thm:mlch-strictification 知，范畴 $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ 等价于一个严格范畴，也等价于一个骨架范畴，因为每个范畴都等价于自己的骨架（@thm:eqv-skeleton）。但两者不能兼得。

::: proposition prop:mlch-skeletal (严格还是骨架)
设$K$是一个特征不等于$2$的域，并设$\omega$是$\mathbb{Z}/2$的归一化的3-上闭链，满足$\omega(1, 1, 1) = -1$（见@prop:mnct-z2）。那么$\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$不与任何既严格又骨架的幺半范畴幺半等价。
:::

::: proof
设$(F, \varphi, \varphi_0)$是从$\mathcal{C} = \mathsf{Vect}_K(\mathbb{Z}/2, \omega)$到严格骨架范畴$\mathcal{D}$的幺半等价。我们证明$\omega$是一个上边缘，这与@prop:mnct-z2矛盾。

设$m_{a, b} \colon K_a \otimes K_b \to K_{a + b}$为同构$x \otimes y \mapsto xy$。由$\alpha^\omega$的定义，
$$ m_{a, b + c} \circ (1 \otimes m_{b, c}) \circ \alpha = \omega(a, b, c) \; m_{a + b, c} \circ (m_{a, b} \otimes 1) $$ {#eq:mlch-m-omega}
作为映射$(K_a \otimes K_b) \otimes K_c \to K_{a + b + c}$。令$D_a = F(K_a)$。同构$\mu_{a, b} = F(m_{a, b}) \circ \varphi_{K_a, K_b}$从$D_a \otimes D_b$到$D_{a + b}$。由于$\mathcal{D}$是骨架范畴，$D_a \otimes D_b = D_{a + b}$，且$\mu_{a, b}$是$D_{a + b}$的自同构。函子$F$是满的且忠实的，而$K_{a + b}$的自同态都是标量。所以$\mu_{a, b} = F(\beta(a, b) \cdot 1)$对唯一的$\beta(a, b) \in K^\times$成立。我们记$[t]$为$F(t \cdot 1)$，它是任意$D_a$的自同态。于是$[s] \circ [t] = [st]$。

*标量可以穿过乘积。* 我们断言，$[t] \otimes 1 = [t]$和$1 \otimes [t] = [t]$作为$D_a \otimes D_b = D_{a + b}$的自同态成立。由$\varphi$对$t \cdot 1_{K_a}$的自然性可得
$$ \mu_{a, b} \circ ([t] \otimes 1) = F(m_{a, b} \circ (t \cdot 1)) \circ \varphi_{K_a, K_b} = [t] \circ \mu_{a, b} . $$
$D_{a + b}$的所有自同态都具有形式$[s]$，因此它们可交换。消去$\mu_{a, b}$，得到第一个结论。第二个结论同理可证。

*关于$\beta$的方程。* 将$F$作用于@eq:mlch-m-omega，再与映射$\varphi$复合。利用@def:mcc-monoidal-functor的第一个方程（取$\alpha = 1$，在$\mathcal{D}$中）以及$\varphi$对映射$m$的自然性，可得
$$ \mu_{a, b + c} \circ (1 \otimes \mu_{b, c}) = [\omega(a, b, c)] \circ \mu_{a + b, c} \circ (\mu_{a, b} \otimes 1) . $$
由上面的断言，这表示$\beta(a, b + c) \, \beta(b, c) = \omega(a, b, c) \, \beta(a + b, c) \, \beta(a, b)$。所以
$$ \omega(a, b, c) = \frac{\beta(b, c) \, \beta(a, b + c)}{\beta(a + b, c) \, \beta(a, b)} , $$
而这就是$\beta$的上边缘。由@prop:mnct-z2知，若$K$的特征不是$2$，则$\omega$不是上边缘。
:::

在特征$2$下，有$-1 = 1$，所以$\omega$是常数$1$，不产生矛盾。严格的范畴@ex:mlch-graded-strict中，$T \otimes T$和单位元是两个不同的对象，符号出现在它们之间的同构$\theta$中。骨架范畴中没有容纳它的空间。

::: pitfall pit:mlch-strict
“每个幺半范畴都是严格的”只在等价意义下成立。当你要证明一个被幺半等价保持的命题时，可以把$\mathcal{C}$换成严格范畴。但你不能假设一个给定对象的范畴是严格的，也不能同时把它变成骨架范畴。
:::

::: check chk:mlch-limits
1. 在证明@prop:mlch-isbell时，为何该论证对有限集的骨架不成立？
2. 使用@ex:mlch-isbell-numbers的编号。求$(f \times g)(5)$。
3. @prop:mlch-skeletal的证明中，哪里用到了$\mathcal{D}$是严格的？哪里用到了它是骨架的？
:::
