---
title: 幺半群对象
---

本节定义单子范畴中的幺半群。幺半群、环、代数、拓扑幺半群以及第8章的单子都是例子。

## 定义

幺半群$M$的公理（@def:cat-monoid）是映射之间的等式：乘法是映射$\mu \colon M \times M \to M$，单位是映射$\eta \colon 1 \to M$，结合律说两个映射$(M \times M) \times M \to M$相等。这些等式在每个单子范畴中都有意义。

::: definition def:mcc-monoid-object (幺半群对象)
设$\mathcal{C}$是一个单子范畴。$\mathcal{C}$中的一个**幺半群对象**$(M, \mu, \eta)$是一个对象$M$，带有态射$\mu \colon M \otimes M \to M$和$\eta \colon I \to M$，使得
$$ \mu \circ (\mu \otimes 1_M) = \mu \circ (1_M \otimes \mu) \circ \alpha_{M, M, M} , \qquad \mu \circ (\eta \otimes 1_M) = \lambda_M , \qquad \mu \circ (1_M \otimes \eta) = \rho_M . $$
幺半群对象的态射$f \colon (M, \mu, \eta) \to (N, \mu', \eta')$是一个态射$f \colon M \to N$，满足$f \circ \mu = \mu' \circ (f \otimes f)$和$f \circ \eta = \eta'$。
:::

::: lean def:mcc-monoid-object
:::

第一个方程是结合律，如@fig:mcc-monoid-object所示；另外两个是单位律。在对称单子范畴中，当$\mu \circ \sigma_{M, M} = \mu$成立时，幺半群对象称为交换的。

::: figure fig:mcc-monoid-object {fig=f6-mcc-monoid-object width=0.95}
幺半群对象的结合性图，以及环$\mathbb{Z}/6$作为$(\mathsf{Ab}, \otimes, \mathbb{Z})$中的幺半群对象。左图：对于乘法为$\mu \colon M \otimes M \to M$的幺半群对象$M$，把$M \otimes M$简记为$M M$，从$(M M) M$到$M$的两条路径相等。单位$\eta \colon I \to M$还满足另外两个涉及单位同构的方程。右图：环$\mathbb{Z}/6$的乘法表。映射$(a, b) \mapsto a b$是双线性的，所以它是一个同态$\mu \colon \mathbb{Z}/6 \otimes \mathbb{Z}/6 \to \mathbb{Z}/6$，单位是$\eta(1) = 1$。程序对所有元素检验双线性、结合律和单位律。它还通过公式$\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$检验$\mathbb{Z}/6 \otimes \mathbb{Z}/6$有六个元素，并检验生成元$1 \otimes 1$的阶是$6$。
:::

::: theorem thm:mcc-monoid-objects (四个范畴中的幺半群对象)
1. $(\mathsf{Set}, \times, 1)$中的幺半群对象就是幺半群。
2. $(\mathsf{Ab}, \otimes, \mathbb{Z})$中的幺半群对象就是环。
3. $(\mathsf{Vect}_K, \otimes, K)$中的幺半群对象就是$K$上的代数。
4. $(\mathsf{Top}, \times, 1)$中的幺半群对象就是拓扑幺半群，即乘法连续的幺半群。

在每种情况下，幺半群对象的态射就是同态，在第4部分中是连续的同态。
:::

::: proof
1. 映射$\mu \colon M \times M \to M$是一个二元运算，映射$\eta \colon 1 \to M$是一个元素$e = \eta(\ast)$。在元素$((a, b), c)$处，@def:mcc-monoid-object的结合律表示为$(a b) c = a (b c)$。在$(\ast, a)$处，第一个单位律表示为$e a = a$，第二个给出$a e = a$。所以幺半群对象就是幺半群。对$f$的两个条件说明$f(a b) = f(a) f(b)$和$f(e) = e'$。
2. 由阿贝尔群张量积的泛性质，同态$\mu \colon M \otimes M \to M$是一个双可加映射$M \times M \to M$，即对两侧的加法都满足分配律的乘法。同态$\eta \colon \mathbb{Z} \to M$由元素$1_M = \eta(1)$给出。结合律在生成元$(a \otimes b) \otimes c$上成立，当且仅当乘法是结合的。第一个单位律在$1 \otimes a$上表示为$1_M a = a$，并由双可加性推得它对所有$n \otimes a$成立。所以幺半群对象就是带单位元的环，其态射是环同态。
3. 同样的论证（改用$K$上的双线性映射）给出$M$上的一个结合的双线性乘法，带有单位元$1_M = \eta(1)$。这就是$K$上的一个代数。
4. 第一部分的论证成立。从点出发的映射是连续的，因此唯一新增的条件是$\mu$连续。
:::

::: lean thm:mcc-monoid-objects
:::

交换单体对象就是交换单体、交换环和交换代数。因为$\mathbb{Z}/6 \otimes \mathbb{Z}/6$是由生成元$1 \otimes 1$生成的循环群，群$\mathbb{Z}/6$上的环结构由$k = \mu(1 \otimes 1)$给出，而它必须是单位元。@fig:mcc-monoid-object展示了$k = 1$的情形。

一个松散的单子函子$(F, \varphi, \varphi_0)$把单体对象$(M, \mu, \eta)$映为单体对象$(F(M), F(\mu) \circ \varphi_{M, M}, F(\eta) \circ \varphi_0)$，对公理的检验可以说明这一点。下面给出三个实例。

1. @prop:mcc-free-strong的自由向量空间函子把单体$M$映为代数$K^{(M)}$，其乘法为$e_m e_n = e_{m n}$。对于群$G$，这就是$G$的群代数。
2. 遗忘函子$\mathsf{Vect}_K \to \mathsf{Set}$把$K$上的代数映为其乘法单体。
3. @sec:mcc-coherence的强单子函子$M \mapsto M \times -$把单体$M$映为$\mathsf{Set}$的自函子中的一个单体对象，即一个单子。

## 单子作为单体对象

带有$F \otimes G = F \circ G$的自函子$[\mathcal{C}, \mathcal{C}]$构成一个严格单子范畴（@sec:mcc-monoidal）。其中的单体对象是带有自然变换$\mu \colon T \circ T \Rightarrow T$和$\eta \colon 1_{\mathcal{C}} \Rightarrow T$的函子$T \colon \mathcal{C} \to \mathcal{C}$。

::: theorem thm:mcc-endofunctor-monads (单子是单体对象)
设$\mathcal{C}$为一个范畴。三元组$(T, \eta, \mu)$是$\mathcal{C}$（@def:mnd-monad）上的单子，当且仅当$(T, \mu, \eta)$是$([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$中的单体对象。
:::

::: proof
单子范畴是严格的，因此$\alpha$、$\lambda$和$\rho$都是恒等。态射的乘积是水平复合，其中$(\theta \ast \psi)_X = F'(\psi_X) \circ \theta_{G(X)}$用于$\theta \colon F \Rightarrow F'$和$\psi \colon G \Rightarrow G'$（@def:fnt-horizontal）。所以
$$ (\mu \otimes 1_T)_X = T(1_{T(X)}) \circ \mu_{T(X)} = \mu_{T(X)} , \qquad (1_T \otimes \mu)_X = T(\mu_X) . $$
同样地有$(\eta \otimes 1_T)_X = \eta_{T(X)}$和$(1_T \otimes \eta)_X = T(\eta_X)$。在对象$X$处，@def:mcc-monoid-object的三个方程变为
$$ \mu_X \circ \mu_{T(X)} = \mu_X \circ T(\mu_X) , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} , \qquad \mu_X \circ T(\eta_X) = 1_{T(X)} , $$
这些是@def:mnd-monad的法则。两个自然变换在它们的分量相等时被认为是相等的，因此两组条件一致。
:::

::: lean thm:mcc-endofunctor-monads
:::

“单子是自函子范畴中的一个幺半群”这句话的含义就是这样的。@fig:mcc-endofunctors展示了幺半群$M$的单子$T = M \times -$的结合律，这由上面的第三个实例给出。它的乘法是$\mu_X(m, (n, x)) = (m n, x)$，单位是$\eta_X(x) = (e, x)$。

::: figure fig:mcc-endofunctors {fig=f6-mcc-endofunctors width=0.95}
单子是自函子范畴中以复合为张量积的单体对象，这里以幺半群$M$的单子$T = M \times -$为例。左图：$\mu \colon T T \to T$作为单体对象的结合律，其中$T T$是复合$T \circ T$。态射$\mu \otimes 1_T$是水平复合$\mu T$，而$1_T \otimes \mu$是$T \mu$。右图：集合$X = \{a, b\}$上关于加法的单子$T = M \times -$（在$\mathsf{Set}$上），对应$M = \mathbb{Z}/3$。三阶路径$T T T(X)$中的元素$(1, (2, (0, a)))$在两条路径上都变为$(0, a)$。程序在$T T T(X)$的全部$54$个元素上检查两条路径，以及以$\eta(x) = (0, x)$为单位的单位律。它还遍历了$\{0, 1, 2\}$上的全部$3^9$个二元运算。单子律恰好对其中$11$个运算成立，即那些以$0$为单位元的结合运算。
:::

图的最后一项检查在小规模情形下展示了逆命题。第8章的列表单子也是单体对象，它的乘法把一个列表的列表展平。

::: check chk:mcc-monoid-objects
1. 找出$(\mathsf{Set}, \times, 1)$中对象是含两个元素的集合的全部单体对象（同构意义下）。
2. 写出幺半群$M = \{1, x\}$（满足$x^2 = 1$）的代数$K^{(M)}$，并求它在基上的乘法。
3. 对于单子$T = M \times -$（其中$M = \mathbb{Z}/3$），计算元素$(2, (2, (1, b)))$上的$\mu_X \circ T(\mu_X)$。
:::
