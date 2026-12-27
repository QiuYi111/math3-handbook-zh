---
title: Kleisli 范畴与 Eilenberg-Moore 范畴
---

每个伴随都给出一个单子。本节反过来讲：每个单子都来自一个伴随，事实上来自两个。Kleisli 范畴只使用自由代数，Eilenberg-Moore 范畴使用所有代数。在具有给定单子的伴随中，这两个分别是最小和最大的。

## 克莱西利范畴

::: definition def:mnd-kleisli (Kleisli 范畴)
设$(T, \eta, \mu)$是定义在$\mathcal{C}$上的单子。**克莱西利范畴**$\mathcal{C}_T$的对象是$\mathcal{C}$的对象。$\mathcal{C}_T$中的态射$X \to Y$是$\mathcal{C}$中的态射$f \colon X \to T(Y)$。$f \colon X \to T(Y)$与$g \colon Y \to T(Z)$的复合是
$$ g \circ_T f = \mu_Z \circ T(g) \circ f , $$
而 $X$ 的恒等态射是 $\eta_X$。
:::

::: lean def:mnd-kleisli
:::

范畴的法则由单子的法则推出。对于 $f \colon X \to T(Y)$，$\eta$ 的自然性和左单位律给出 $f \circ_T \eta_X = \mu_Y \circ T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$。右单位律给出 $\eta_Y \circ_T f = \mu_Y \circ T(\eta_Y) \circ f = f$。对于 $h \colon Z \to T(W)$，$\mu$ 的自然性和结合律给出
$$ h \circ_T (g \circ_T f) = \mu_W \circ \mu_{T(W)} \circ T(T(h)) \circ T(g) \circ f = \mu_W \circ T(\mu_W \circ T(h) \circ g) \circ f = (h \circ_T g) \circ_T f . $$

下面给出三个实例。在每个实例中，Kleisli 态射都是带有效果的映射：它可能失败，可能有多个值，也可能有一个值的列表。

::: proposition prop:mnd-maybe-partial (把部分函数看作 Kleisli 态射)
maybe 单子的 Kleisli 范畴同构于集合与部分函数构成的范畴 $\mathsf{Par}$。该函子在对象上是恒等映射，并把 $f \colon X \to Y + 1$ 理解为在 $x$ 处有定义、值为 $f(x) \ne \ast$ 的部分函数。
:::

::: proof
从$X$到$Y$的每个部分函数都恰好来自一个映射$X \to Y + 1$，因此该函子在每个 hom-set 上都是双射。恒等元$\eta_X$是包含映射$X \to X + 1$，后者处处有定义。设$f \colon X \to Y + 1$和$g \colon Y \to Z + 1$。映射$T(g)$在$Y$上等于$g$，并把$\ast$送到外侧的新点，而$\mu_Z$将两个新点合并。因此，当$f(x) \in Y$时$(g \circ_T f)(x)$为$g(f(x))$，当$f(x) = \ast$时为$\ast$。这是部分函数的复合：当$f$在$x$处有定义且$g$在$f(x)$处有定义时，它在$x$处有定义。
:::

::: lean prop:mnd-maybe-partial
:::

@fig:mnd-kleisli 用这种方式计算部分函数的一个复合。

::: figure fig:mnd-kleisli {fig=f6-mnd-kleisli width=0.95}
maybe 单子在 $X = \{0, 1, 2, 3\}$ 上时，两个部分映射的 Kleisli 复合。左图：$f \colon X \to X + 1$ 把 $0, 1, 3$ 送到 $1, 3, 0$，把 $2$ 送到新点 $\star$；$g \colon X \to X + 1$ 把 $0, 2, 3$ 送到 $2, 3, 1$，把 $1$ 送到 $\star$。映射 $T(g)$ 在 $g$ 的基础上把 $\star \mapsto \star$ 加上去，扩展了它；$\mu$ 把两个新点合并。右图：复合 $\mu \circ T(g) \circ f$ 就是部分映射的复合。它在 $4$ 个点中的 $2$ 个点上有定义，其中 $1 \mapsto 1$，$3 \mapsto 2$。程序用两种方式计算这个复合，并检查二者一致。它检查从 $X$ 到 $X + 1$ 的所有 $625$ 个映射在 Kleisli 范畴中的恒等律，也检查其中任意两个映射之间关于 $f$ 的结合律。
:::

另外两个实例如下。

1. *关系。* 一个映射 $f \colon X \to \mathcal{P}(Y)$ 是从 $X$ 到 $Y$ 的关系 $R_f = \{(x, y) : y \in f(x)\}$。Kleisli 复合将 $x$ 映射到 $\bigcup_{y \in f(x)} g(y)$。因此，当某个 $y$ 同时具有 $(x, y) \in R_f$ 和 $(y, z) \in R_g$ 时，得到 $z \in (g \circ_T f)(x)$。这是关系的复合，因此幂集单子的 Kleisli 类是集合和关系构成的类别 $\mathsf{Rel}$。
2. *列表。* 一个映射 $f \colon X \to Y^\ast$ 给出每个输入的值列表。复合运算将 $g$ 应用于 $f(x)$ 的每一个元素，并将这些列表连接起来。对于 $f(1) = [2, 3]$、$g(2) = [5]$ 和 $g(3) = [6, 7]$，复合运算将 $1$ 映射到 $[5, 6, 7]$。

包 `monad` 按 @alg:mnd-kleisli 复合 Kleisli 态射。

::: algorithm alg:mnd-kleisli (有限集上的 Kleisli 复合)
1. 计算 $T(g) \colon T(Y) \to T(T(Z))$ 的表和 $\mu_Z$ 的表
2. 对每一个 $x \in X$
3. | 令 $h(x) = \mu_Z(T(g)(f(x)))$
4. 返回 $h$
:::

::: lean alg:mnd-kleisli
:::

除步骤 1 的表格外，代价是 $O(|X|)$ 步，而步骤 1 的表格代价为 $O(|T(Y)| + |T(T(Z))|)$。下面就是循环。

```go file=examples/F6/monad/monad.go region=kleisli
Tg := T.Map(g, T.Size(k)) // T(g): T(Y) → T(T(Z))
mu := T.Mult(k)           // μ: T(T(Z)) → T(Z)
h := make([]int, len(f))
for x, y := range f {
    h[x] = mu[Tg[y]]
}
```

## Eilenberg-Moore 范畴

::: definition def:mnd-eilenberg-moore (Eilenberg-Moore 范畴)
设$T$是定义在$\mathcal{C}$上的单子。**Eilenberg-Moore范畴**$\mathcal{C}^T$以$T$的代数为对象，以代数间的态射为态射。遗忘函子$U^T \colon \mathcal{C}^T \to \mathcal{C}$将$(X, a)$映射到$X$。
:::

::: lean def:mnd-eilenberg-moore
:::

由 @sec:mnd-algebras，列表单子的 Eilenberg-Moore 范畴是 $\mathsf{Mon}$，maybe 单子的 Eilenberg-Moore 范畴是带基点集合的范畴。幂集单子的 Eilenberg-Moore 范畴是完备格的范畴，其中的态射保持最小上界。

::: theorem thm:mnd-eilenberg-moore (每个单子都来自一个伴随。)
设$T$是作用于$\mathcal{C}$上的单子。

1. 满足 $F^T(X) = (T(X), \mu_X)$ 和 $F^T(f) = T(f)$ 的函子 $F^T \colon \mathcal{C} \to \mathcal{C}^T$ 左伴随于 $U^T$。单位是 $\eta$，在 $(Y, b)$ 处的余单位是 $b$，$F^T \dashv U^T$ 的单子是 $T$。
2. 满足 $F_T(X) = X$ 和 $F_T(f) = \eta_Y \circ f$ 的函子 $F_T \colon \mathcal{C} \to \mathcal{C}_T$ 左伴随于 $G_T \colon \mathcal{C}_T \to \mathcal{C}$，其单位和余单位分别为 $G_T(Y) = T(Y)$ 和 $G_T(g) = \mu_Z \circ T(g)$。$F_T \dashv G_T$ 的单子是 $T$。
:::

::: proof
1. 对 $(T(X), \mu_X)$ 是 @sec:mnd-algebras 的自由代数，$T(f)$ 是代数同态。结合律 $b \circ \mu_Y = b \circ T(b)$ 说明 $b \colon (T(Y), \mu_Y) \to (Y, b)$ 是代数同态。对于代数同态 $h \colon (Y, b) \to (Y', b')$，余单位的自然性就是 $h \circ b = b' \circ T(h)$，这正是定义。三角恒等式是 $\mu_X \circ T(\eta_X) = 1$ 和 $b \circ \eta_Y = 1$，分别是右单位律和代数的单位律。由 @thm:adj-unit-counit，这是一个伴随。它的单子是 $U^T F^T = T$，单位是 $\eta$，乘法是 $U^T(\mu_X) = \mu_X$。
2. 函子$F_T$保持复合运算，因为$F_T(g) \circ_T F_T(f) = \mu \circ T(\eta) \circ T(g) \circ \eta \circ f = \eta \circ g \circ f$由单位律和$\eta$的自然性得出。函子$G_T$保持复合运算，因为$G_T(g \circ_T f) = \mu \circ T(\mu) \circ T(T(g)) \circ T(f) = \mu \circ T(g) \circ \mu \circ T(f)$由结合律和$\mu$的自然性得出。两者都保持恒等，因为$F_T(1_X) = \eta_X$和$G_T(\eta_X) = \mu_X \circ T(\eta_X) = 1$。同态集$\mathcal{C}_T(F_T(X), Y)$和$\mathcal{C}(X, G_T(Y))$都是态射集$X \to T(Y)$。用单位和余单位表示，单位是$\eta_X$，$Y$处的余单位是$1_{T(Y)}$，它被视为一个 Kleisli 态射$T(Y) \to Y$。三角恒等式是$1_{T(X)} \circ_T (\eta_{T(X)} \circ \eta_X) = \eta_X$和$\mu_Y \circ \eta_{T(Y)} = 1$。对于$g \colon Y \to T(Y')$，余单位的自然性说明$\mu_{Y'} \circ T(g) = \mu_{Y'} \circ \eta_{T(Y')} \circ \mu_{Y'} \circ T(g)$，这正是左单位律。最后，$G_T F_T(f) = \mu_Y \circ T(\eta_Y) \circ T(f) = T(f)$和$G_T(1_{T(X)}) = \mu_X$。
:::

::: lean thm:mnd-eilenberg-moore
:::

## Kleisli 是初始的，Eilenberg-Moore 是终态的

固定一个在$\mathcal{C}$上的单子$T$。考虑所有满足$F \colon \mathcal{C} \to \mathcal{D}$且其单子为$T$的伴随对$F \dashv G$。@thm:mnd-eilenberg-moore给出了其中两个，而@fig:mnd-adjunctions说明了它们与其他伴随对的关系。

::: figure fig:mnd-adjunctions {fig=f6-mnd-adjunctions width=0.85}
Kleisli 伴随、Eilenberg–Moore 伴随，以及与$F \dashv G$具有同一单子$T$的伴随，由两个比较函子连接。三个伴随$F_T \dashv G_T$、$F \dashv G$和$F^T \dashv U^T$都具有$\mathcal{C}$上的单子$T$。比较函子$L$从 Kleisli 范畴$\mathcal{C}_T$到$\mathcal{D}$，比较函子$K$从$\mathcal{D}$到 Eilenberg–Moore 范畴$\mathcal{C}^T$。它们满足$L \circ F_T = F$、$G \circ L = G_T$、$K \circ F = F^T$和$U^T \circ K = G$。程序在至多有$3$个点的集合之间的所有对象和态射上，对 maybe 单子验证了这四个等式，其中$\mathcal{D}$是指标集的范畴。
:::

::: theorem thm:mnd-initial-terminal (克莱利是初始的，埃伦伯格-莫里斯是终态的。) {lean="none: this library has the comparison functor, but not its uniqueness and not the functor from the Kleisli category"}
设$F \dashv G$是一个伴随，其单位是$\eta$，余单位是$\varepsilon$，单子是$T$，其中$F \colon \mathcal{C} \to \mathcal{D}$。

1. 恰好存在一个函子$K \colon \mathcal{D} \to \mathcal{C}^T$，满足$U^T \circ K = G$和$K \circ F = F^T$。它是$K(Y) = (G(Y), G(\varepsilon_Y))$和$K(h) = G(h)$。
2. 恰好存在一个函子$L \colon \mathcal{C}_T \to \mathcal{D}$，满足$G \circ L = G_T$和$L \circ F_T = F$。它是$L(X) = F(X)$，且$L(f) = \varepsilon_{F(Y)} \circ F(f)$，其中$f \colon X \to T(Y)$。
:::

函子$K$是伴随关系的**比较函子**。

::: proof
我们证明第一部分，第二部分是@exr:mnd-initial-terminal。首先，$K(Y)$是一个代数。单位律$G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$是一个三角恒等式。$\varepsilon$在态射$\varepsilon_Y$上的自然性给出$\varepsilon_Y \circ \varepsilon_{F G(Y)} = \varepsilon_Y \circ F G(\varepsilon_Y)$。应用$G$得到结合律。
$$ G(\varepsilon_Y) \circ \mu_{G(Y)} = G(\varepsilon_Y) \circ T(G(\varepsilon_Y)) . $$
对于$h \colon Y \to Y'$，$\varepsilon$在$h$处的自然性给出$G(h) \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(G(h))$，所以$G(h)$是代数间的态射。因此$K$是一个函子，且$U^T \circ K = G$。另外$K(F(X)) = (T(X), G(\varepsilon_{F(X)})) = (T(X), \mu_X) = F^T(X)$，以及$K(F(f)) = T(f)$。

为证明唯一性，设$K'$是一个具有这两个性质的函子。则$K'(h) = G(h)$，且对某个结构映射$b$有$K'(Y) = (G(Y), b)$。函子$K'$将$\varepsilon_Y \colon F(G(Y)) \to Y$映为代数间的态射$G(\varepsilon_Y) \colon (T(G(Y)), \mu_{G(Y)}) \to (G(Y), b)$，因为$K' F = F^T$。所以$G(\varepsilon_Y) \circ \mu_{G(Y)} = b \circ T(G(\varepsilon_Y))$。在右侧与$T(\eta_{G(Y)})$复合。左边由右单位律变为$G(\varepsilon_Y)$。右边由三角恒等式变为$b \circ T(G(\varepsilon_Y) \circ \eta_{G(Y)}) = b$。所以$b = G(\varepsilon_Y)$且$K' = K$。
:::

以下是三个实例。

1. 对于自由幺半群伴随，$K(M)$是由$M$构成的集合，带有将列表乘开的映射。由@thm:mnd-list-monoids，$K \colon \mathsf{Mon} \to \mathsf{Set}^T$是范畴的同构。
2. 对于@sec:mnd-definition所示的有尖点集合，$K(Y, y_0)$是可能代数，具有$a(\ast) = y_0$。再次，$K$是同构。这里$L$将一个部分函数$X \to Y$映射为映射$X + 1 \to Y + 1$，该映射将$\ast$以及其未定义的点都映射到$\ast$。
3. 对于$\mathsf{Top}$上的$D \dashv U$，单子是恒等单子。集合$X$上唯一的代数是$(X, 1_X)$，所以$\mathsf{Set}^T = \mathsf{Set}$且$K = U$。这个$K$不是满的：从$\{0, 1\}$上的离散拓扑到平凡拓扑的恒等映射不连续。所以$K$不是等价（@thm:eqv-criterion）。

::: check chk:mnd-kleisli
1. 在幂集单子的Kleisli范畴中，$X$作为关系时的恒等态射是什么？
2. 对于列表单子，设$f(x) = [x, x]$和$g(x) = [x, x + 1]$是$\mathbb{N}$上的函数。计算$(g \circ_T f)(0)$和$(f \circ_T g)(0)$。
3. 对于自由群伴随，群$G$对应的代数$K(G)$是什么？
:::
