---
title: 完备化
---

空间$\mathbb{Q}$不完备，但它位于完备空间$\mathbb{R}$之中，并且每个实数都是有理数的极限。本节说明，每个度量空间都能以同样的方式嵌入一个完备空间，而且这个更大的空间在等距意义下是唯一的。

::: definition def:cmpl-completion (完备化)
一个度量空间$X$的**完备化**是另一个完备的度量空间$\widehat{X}$，并带有一个等距嵌入$\iota \colon X \to \widehat{X}$，其像$\iota(X)$在$\widehat{X}$中稠密。
:::

::: lean def:cmpl-completion
:::

所以$\mathbb{R}$，加上$\mathbb{Q}$，是$\mathbb{Q}$的完备化。更一般地，若$X$是完备空间$Y$的一个子集，则其闭包$\overline{X}$由@thm:cmpl-closed-subspace可知也是完备的，且$X$在其中稠密。因此，$\overline{X}$加上包含关系是$X$的完备化。这给出了$(0, 1)$的完备化，即$[0, 1]$，以及$\{ 1/n : n \ge 1 \}$的完备化，即在原集合上添加点$0$后的集合。完备空间就是其自身的完备化。

当没有现成的更大完备空间时，我们来构建一个。这个想法来自@fig:cmpl-opening：一个空隙由那些趋近于它的柯西序列所确定。两个柯西序列趋近于同一个空隙，当它们项之间的距离趋于$X$，例如两个@fig:cmpl-completion-classes序列的情况。因此，我们将柯西序列的类作为新点，当两个序列属于同一类时，它们项之间的距离趋于$0$。所以，我们把柯西序列的类当作新点，当两个序列在同一个类中时，它们项之间的距离趋于$0$。

::: figure fig:cmpl-completion-classes {fig=n3-cmpl-completion-classes width=1}
有理数的两个柯西序列相对于$n$：$\sqrt 2$从下方逼近，其近似值$a_n$用点表示；$b_n = a_n + 10^{1-n}$从上方逼近，用圆圈表示。差值$b_n - a_n$趋于$0$，因此这两个序列等价。从$n = 3$起，在这个尺度上点和圆圈重叠。在$\mathbb{Q}$的完备化中，它们都代表同一个点：$\sqrt 2$。
:::

## 构造

设$(X, d)$为一个度量空间，$\mathcal{C}$为$X$中柯西序列的集合。我们需要一个引理。

::: lemma lem:cmpl-distance-limit (柯西序列的距离)
如果$(x_n)$和$(y_n)$是$X$中的柯西序列，那么实数$d(x_n, y_n)$构成一个柯西序列，因此有极限。
:::

::: proof
由反三角不等式（@prop:ms-reverse-triangle）两次使用，
$$ |d(x_m, y_m) - d(x_n, y_n)| \le |d(x_m, y_m) - d(x_n, y_m)| + |d(x_n, y_m) - d(x_n, y_n)| \le d(x_m, x_n) + d(y_m, y_n) . $$
当$m$和$n$足够大时，右边小于$\varepsilon$。因此$(d(x_n, y_n))$是实数中的一个柯西序列，并由柯西准则收敛。
:::

::: lean lem:cmpl-distance-limit
:::

在$\mathcal{C}$上定义关系$(x_n) \sim (y_n)$，当$d(x_n, y_n) \to 0$时成立。该关系自反且对称，并由三角不等式$d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$可知它具有传递性。因此它是一个等价关系（@def:equivalence-relation）。设$\widehat{X} = \mathcal{C}/{\sim}$为商集（@def:quotient-set），记$[x_n]$为$(x_n)$的等价类。对两个等价类规定
$$ \widehat{d}\big([x_n], [y_n]\big) = \lim_{n \to \infty} d(x_n, y_n) . $$ {#eq:cmpl-completion-metric}
该极限由@lem:cmpl-distance-limit得出。它不依赖于所选取的序列类：如果$(x'_n) \sim (x_n)$，则$|d(x'_n, y_n) - d(x_n, y_n)| \le d(x'_n, x_n) \to 0$，且在第二处同样成立。因此，$\widehat{d}$是关于序列类对的良定义函数，依照@prop:well-defined-quotient-map。最后，令$\iota(x)$为常数序列$x, x, x, \dots$的类。

::: theorem thm:cmpl-completion-exists (完备化的存在性与唯一性)
设$X$为一个度量空间。

1. 函数$\widehat{d}$是$\widehat{X}$上的一个度量，$(\widehat{X}, \widehat{d})$配备映射$\iota$是$X$的完备化。
2. 若$(Y, j)$是$X$的另一个完备化，则存在唯一的等距映射$\varphi$，把$\widehat{X}$映满$Y$，并满足$\varphi \circ \iota = j$。
:::

::: proof
我们证明第一部分。由$d$的规则取极限，可得$\widehat{d}$满足度量的规则：$\widehat{d} \ge 0$，它是对称的，且每一项满足三角不等式，因此极限也满足。若$\widehat{d}([x_n], [y_n]) = 0$，则$d(x_n, y_n) \to 0$，所以这两个类相等。映射$\iota$是等距嵌入，因为$\widehat{d}(\iota(x), \iota(y)) = \lim d(x, y) = d(x, y)$。

$\iota$的像是稠密的。设$\xi = [x_n]$和$\varepsilon > 0$，并选取$N$，使$d(x_m, x_n) < \varepsilon$对$m, n \ge N$成立。对于$m \ge N$，
$$ \widehat{d}(\iota(x_m), \xi) = \lim_{n \to \infty} d(x_m, x_n) \le \varepsilon . $$ {#eq:cmpl-iota-limit}
所以以$2\varepsilon$为半径、以$\xi$为中心的球与$\iota(X)$相交，事实上在$\iota(x_m) \to \xi$处与$\widehat{X}$相交。

空间 $\widehat{X}$是完备的。设 $(\xi_k)$是$\widehat{X}$中的一个柯西序列。由于$\iota(X)$是稠密的，我们可以选取$x_k \in X$使得$\widehat{d}(\iota(x_k), \xi_k) < 1/k$成立。然后
$$ d(x_k, x_l) = \widehat{d}(\iota(x_k), \iota(x_l)) < \tfrac1k + \widehat{d}(\xi_k, \xi_l) + \tfrac1l , $$
所以$(x_k)$是$X$中的柯西序列。设$\xi$为它的等价类。由@eq:cmpl-iota-limit得$\iota(x_k) \to \xi$，因此$\widehat{d}(\xi_k, \xi) < 1/k + \widehat{d}(\iota(x_k), \xi) \to 0$。所以$\xi_k \to \xi$。

第二部分由下一节的延拓定理得出，我们将在那里证明它。
:::

::: lean thm:cmpl-completion-exists
:::

证明说明了新点是什么。等价类$\xi = [x_n]$是$\widehat{X}$中点$\iota(x_n)$的极限，因此$X$中每个柯西序列都在$\widehat{X}$中收敛到它所定义的等价类。空间$X$完备，当且仅当$\iota$是满射，也就是说，每个等价类都包含一个常数序列。

::: example ex:cmpl-completions (完备化)
1. $(0, 1)$的通常度量下的完备化是$[0, 1]$。新增的点是$0$，即$(1/n)$的类，以及$1$，即$(1 - 1/n)$的类。
2. 带有度量$|\arctan x - \arctan y|$的$\mathbb{R}$的完备化增加两个点，即$(n)$和$(-n)$的类。映射$x \mapsto \arctan x$是把这个空间等距嵌入到完备空间$[-\tfrac{\pi}{2}, \tfrac{\pi}{2}]$的稠密子集$(-\tfrac{\pi}{2}, \tfrac{\pi}{2})$上的映射，所以这个完备化是完备空间。
3. 在一致距离下，$[a, b]$上的多项式在完备空间$C[a, b]$中稠密（魏尔斯特拉斯逼近定理，@thm:weierstrass-approximation）。因此它们的完备化是$C[a, b]$。
4. $C[0, 1]$在$L^1$距离下的完备化是一个新空间。第13章把其中的点等同于可积函数的等价类。
:::

该构造把$\widehat{X}$表示为序列的等价类的集合，这与把空间中的空隙填补起来的直观图景相去甚远。定理的第二部分表明，只有这个图景才是关键：任意两个完备化都相差一个在$X$的副本上保持不动的等距映射。实际中，人们通过找出一个完备空间，使$X$作为稠密子集嵌入其中，来得到完备化，正如各例所示；而该构造只是用来保证这样的空间存在。

::: check chk:cmpl-completion
1. 求$\mathbb{Q} \cap [0, 1]$的完备化，以及带有通常距离的集合$\{ 2^{-n} : n \ge 0 \}$的完备化。
2. 在构造中，证明$\iota(x) = \iota(y)$仅对$x = y$成立。
3. 设$(x_n)$是$X$的一个柯西序列，$(x_{n_k})$是其一个子列。证明$[x_{n_k}] = [x_n]$。
:::
