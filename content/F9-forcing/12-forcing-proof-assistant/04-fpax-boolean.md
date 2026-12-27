---
title: 带布尔值的集合
---

取有两个原子的代数$\mathbb{B} = \{0, a, b, 1\}$，因此$b = \neg a$。现在再画树，并在每条边上写一个$\mathbb{B}$的元素。像@fig:fpax-boolean-tree中那样，令$\sigma = \{(\emptyset, a)\}$，$\check{1} = \{(\emptyset, 1)\}$，$\tau = \{(\emptyset, 1), (\check{1}, b)\}$。一条边是一个承诺：“$\emptyset$是$\sigma$的元素，值为$a$”。$\sigma$是$\tau$的元素吗？

::: figure fig:fpax-boolean-tree {fig=f9-fpax-boolean-tree width=0.7}
代数$\{0, a, b, 1\}$上的名称$\sigma$和$\tau$。每个元素的值标在其边上。在$\check{1}$的下方还有一条边。
:::

设想两个世界，$a$和$b$。在世界$a$中，$\sigma$和$\tau$都是$\{\emptyset\}$，所以$\sigma \notin \tau$。在世界$b$中，我们有$\sigma = \emptyset$和$\tau = \{\emptyset, 1\}$，所以$\sigma \in \tau$。命题$\sigma \in \tau$的值应为$b$。本节通过在$\mathbb{B}$中计算来求这个值，这种方法也适用于没有原子的代数，那里没有世界。

## 定义

设$\mathbb{B}$为完备布尔代数（@def:fpos-complete-algebra），且$0 \ne 1$。我们用$x \Rightarrow y$表示$\neg x \vee y$。有一条规则会一直用到：
$$ z \le (x \Rightarrow y) \quad \text{if and only if} \quad z \wedge x \le y . $$ {#eq:fpax-implies}
若$z \wedge x \le y$，则$z = (z \wedge x) \vee (z \wedge \neg x) \le y \vee \neg x$。反方向类似。我们还用到第4.6节的法则$x \wedge \bigvee S = \bigvee \{x \wedge s : s \in S\}$。

::: definition def:fpax-boolean-valued-model (布尔值模型)
一个*$\mathbb{B}$-名称*是由对$(\pi, a)$组成的集合，其中$\pi$是一个$\mathbb{B}$-名称，且$a \in \mathbb{B}$。所有$\mathbb{B}$-名称构成的类记作$\mathbf{V}^{\mathbb{B}}$。对$\mathbb{B}$-名称，我们在$\mathbb{B}$中定义其*值*：
$$ \lVert \pi \in \tau \rVert = \bigvee_{(\rho, b) \in \tau} b \wedge \lVert \pi = \rho \rVert, \qquad \lVert \sigma \subseteq \tau \rVert = \bigwedge_{(\pi, a) \in \sigma} \bigl( a \Rightarrow \lVert \pi \in \tau \rVert \bigr) , $$ {#eq:fpax-values}
以及$\lVert \sigma = \tau \rVert = \lVert \sigma \subseteq \tau \rVert \wedge \lVert \tau \subseteq \sigma \rVert$。对逻辑符号，令$\lVert \bot \rVert = 0$，令$\lVert \varphi \to \psi \rVert$为$\lVert \varphi \rVert \Rightarrow \lVert \psi \rVert$，令$\lVert \forall x\, \varphi(x) \rVert$为对所有$\tau \in \mathbf{V}^{\mathbb{B}}$取$\lVert \varphi(\tau) \rVert$的下确界。装备了这些值的类$\mathbf{V}^{\mathbb{B}}$是$\mathbb{B}$上的**布尔值模型**。
:::

其他符号按第12.3节那样缩写。由此得到$\lVert \neg \varphi \rVert = \neg \lVert \varphi \rVert$、$\lVert \varphi \wedge \psi \rVert = \lVert \varphi \rVert \wedge \lVert \psi \rVert$，以及表示“或”的并运算$\lVert \exists x\, \varphi(x) \rVert = \bigvee_\tau \lVert \varphi(\tau) \rVert$。

*这个定义是否良定？* $\sigma = \tau$的值只需要$\pi = \rho$在$\pi, \rho \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$上的值。两个层级中较大的那个变小了，正如@eq:fnam-levels那样，所以@thm:absm-recursion适用。对所有名称取下确界，是对一个类取下确界，但这些值构成$\mathbb{B}$的子集，而它是集合。关于公式的规则是在 ZFC 之外进行递归：每个公式$\varphi$都有自己可定义函数。

::: example ex:fpax-membership (σ ∈ τ 的值)
对于上面的名称，我们需要两个等式。空名称没有条目，所以$\lVert \emptyset \subseteq \sigma \rVert = 1$，$\lVert \sigma = \emptyset \rVert = \lVert \sigma \subseteq \emptyset \rVert = (a \Rightarrow 0) = b$。对于$\check{1}$，我们得到$\lVert \sigma \subseteq \check{1} \rVert = (a \Rightarrow 1) = 1$和$\lVert \check{1} \subseteq \sigma \rVert = (1 \Rightarrow \lVert \emptyset \in \sigma \rVert) = a$。因此$\lVert \sigma = \check{1} \rVert = a$。现在$\lVert \sigma \in \tau \rVert = (1 \wedge \lVert \sigma = \emptyset \rVert) \vee (b \wedge \lVert \sigma = \check{1} \rVert) = b \vee (b \wedge a) = b$。这就是两个世界给出的答案。
:::

在类型论中，名称是一棵树外加一个函数，该函数给出每条分支上的值。

```lean
universe u

inductive BSet (B : Type u) : Type (u + 1)
  | mk (ι : Type u) (name : ι → BSet B) (val : ι → B)

namespace BSet

variable {B : Type u} [CompleteBooleanAlgebra B]

def eq : BSet B → BSet B → B
  | mk _ s p, mk _ t q =>
    (⨅ i, p i ⇨ ⨆ j, q j ⊓ (s i).eq (t j)) ⊓ ⨅ j, q j ⇨ ⨆ i, p i ⊓ (s i).eq (t j)

def mem (x : BSet B) : BSet B → B
  | mk _ t q => ⨆ j, q j ⊓ x.eq (t j)

end BSet
```

如果$B$只有元素$0$和$1$，那么这就又是第12.2节的定义。@exr:fpax-reflexive的解答给出了关于这些对象的第一条定理。

## 等式的基本法则

在第12.3节中，等式定律是规则。这里等式是一个函数，我们必须证明它的定律。

::: proposition prop:fpax-bvm-equality (等式的性质)
设$\sigma, \tau, \rho$为$\mathbb{B}$-名。

1. $\lVert \sigma = \sigma \rVert = 1$，且对每个$(\pi, a) \in \sigma$有$a \le \lVert \pi \in \sigma \rVert$。
2. $\lVert \sigma = \tau \rVert = \lVert \tau = \sigma \rVert$.
3. $\lVert \sigma = \tau \rVert \wedge \lVert \tau = \rho \rVert \le \lVert \sigma = \rho \rVert$.
4. $\lVert \sigma = \tau \rVert \wedge \lVert \sigma \in \rho \rVert \le \lVert \tau \in \rho \rVert$.
5. $\lVert \sigma = \tau \rVert \wedge \lVert \rho \in \sigma \rVert \le \lVert \rho \in \tau \rVert$.
6. 对每个公式$\varphi(x)$有$\lVert \sigma = \tau \rVert \wedge \lVert \varphi(\sigma) \rVert \le \lVert \varphi(\tau) \rVert$，其中可以包含其他名称。
:::

::: proof
*第1部分。* 我们对$\sigma$的层级作归纳。设$(\pi, a) \in \sigma$。由归纳假设得$\lVert \pi = \pi \rVert = 1$，因此$\lVert \pi \in \sigma \rVert \ge a \wedge \lVert \pi = \pi \rVert = a$。这就是第二个论断。它给出每个条目的$(a \Rightarrow \lVert \pi \in \sigma \rVert) = 1$。所以$\lVert \sigma \subseteq \sigma \rVert = 1$。

*第2部分。* 定义是对称的。

*第3部分。* 我们对三个层级中最大的那个作归纳。设$c = \lVert \sigma = \tau \rVert \wedge \lVert \tau = \rho \rVert$。我们要证明$c \le \lVert \sigma \subseteq \rho \rVert$。由@eq:fpax-implies只需对每个$(\pi, a) \in \sigma$证明$c \wedge a \le \lVert \pi \in \rho \rVert$。由$c \le \lVert \sigma \subseteq \tau \rVert$得$c \wedge a \le \lVert \pi \in \tau \rVert$，而它是各项$b \wedge \lVert \pi = \upsilon \rVert$与$(\upsilon, b) \in \tau$的并。因此只需对每个$(\upsilon, b) \in \tau$证明$c \wedge b \wedge \lVert \pi = \upsilon \rVert \le \lVert \pi \in \rho \rVert$。由$c \le \lVert \tau \subseteq \rho \rVert$得$c \wedge b \le \lVert \upsilon \in \rho \rVert$。因此
$$ c \wedge b \wedge \lVert \pi = \upsilon \rVert \le \bigvee_{(\xi, d) \in \rho} d \wedge \lVert \pi = \upsilon \rVert \wedge \lVert \upsilon = \xi \rVert \le \bigvee_{(\xi, d) \in \rho} d \wedge \lVert \pi = \xi \rVert = \lVert \pi \in \rho \rVert . $$
第二步是对$\pi, \upsilon, \xi$用归纳假设。所以$c \le \lVert \sigma \subseteq \rho \rVert$。如果我们交换$\sigma$和$\rho$，由第2部分可知$c$不变，于是得到$c \le \lVert \rho \subseteq \sigma \rVert$。

第4部分。左边是元素$a \wedge \lVert \tau = \sigma \rVert \wedge \lVert \sigma = \pi \rVert$与$(\pi, a) \in \rho$的合。由第3部分可知，每个元素至多为$a \wedge \lVert \tau = \pi \rVert \le \lVert \tau \in \rho \rVert$。

*第五部分。* 左侧是元素 $\lVert \sigma = \tau \rVert \wedge a \wedge \lVert \rho = \pi \rVert$ 与 $(\pi, a) \in \sigma$ 的合。这里 $\lVert \sigma = \tau \rVert \wedge a \le \lVert \pi \in \tau \rVert$ 根据 $\lVert \sigma \subseteq \tau \rVert$ 的定义。由第4部分可知，$\lVert \rho = \pi \rVert \wedge \lVert \pi \in \tau \rVert \le \lVert \rho \in \tau \rVert$。

*第六部分.* 我们对公式进行归纳。设 $e = \lVert \sigma = \tau \rVert$。公式 $\bot$ 两边的值均为 $0$。对于 $x \in \rho$、$\rho \in x$、$x = \rho$ 和 $\rho = x$，该命题是第 2 到第 5 部分中的某一部分。在 $x \in x$ 和 $x = x$ 中，我们逐个替换一个位置。

对于$\varphi \to \psi$，设$c = e \wedge \lVert \varphi(\sigma) \to \psi(\sigma) \rVert$。把$\sigma$和$\tau$互换后，对$\varphi$的假设给出$c \wedge \lVert \varphi(\tau) \rVert \le \lVert \varphi(\sigma) \rVert$。所以$c \wedge \lVert \varphi(\tau) \rVert \le \lVert \psi(\sigma) \rVert \wedge e \le \lVert \psi(\tau) \rVert$。现在使用@eq:fpax-implies。

对于$\forall y\, \varphi(y, x)$，把每个名称$\pi$代入$y$的位置时，假设都成立。所以$e \wedge \bigwedge_\pi \lVert \varphi(\pi, \sigma) \rVert$位于每个$\lVert \varphi(\pi, \tau) \rVert$之下，从而也位于它们的交之下。
:::

受名称约束的量词只需要该名称的条目。

::: lemma lem:fpax-bounded (限定量词)
对每个公式$\varphi(x)$和每个$\mathbb{B}$名$\sigma$，
$$ \lVert \exists x \in \sigma\ \varphi(x) \rVert = \bigvee_{(\pi, a) \in \sigma} a \wedge \lVert \varphi(\pi) \rVert, \qquad \lVert \forall x \in \sigma\ \varphi(x) \rVert = \bigwedge_{(\pi, a) \in \sigma} \bigl( a \Rightarrow \lVert \varphi(\pi) \rVert \bigr) . $$
:::

::: proof
第一个值是$\bigvee_\rho \lVert \rho \in \sigma \rVert \wedge \lVert \varphi(\rho) \rVert$，其中$\rho$取遍所有名称。由条目得到的名称$\rho = \pi$给出“$\ge$”，因为$a \le \lVert \pi \in \sigma \rVert$。对于“$\le$”，设$\rho$为任意名称。那么$\lVert \rho \in \sigma \rVert \wedge \lVert \varphi(\rho) \rVert$是$a \wedge \lVert \rho = \pi \rVert \wedge \lVert \varphi(\rho) \rVert$在满足$(\pi, a) \in \sigma$时的并。其中每一个都不超过$a \wedge \lVert \varphi(\pi) \rVert$，由@prop:fpax-bvm-equality的第6部分可知。第二个公式可由第一个公式对$\neg \varphi$得出；见@exr:fpax-bounded。
:::

所以$\lVert \sigma \subseteq \tau \rVert$是公式$\forall x \in \sigma\ (x \in \tau)$的值，我们的记号是一致的。

## 第5章的名称

一个$\mathbb{P}$-名是@def:fnam-name的一个集合，其中的元素是一对$(\pi, p)$，并带有一个条件$p$。一个$\mathbb{B}$-名在$p$的位置上放的是$\mathbb{B}$中的一个元素。现在设$\mathbb{B} = \operatorname{RO}(\mathbb{P})$，映射$e: \mathbb{P} \to \mathbb{B}$来自@thm:fpos-completion。对于一个$\mathbb{P}$-名$\sigma$，令$\sigma^e = \{(\pi^e, e(p)) : (\pi, p) \in \sigma\}$。反方向，一个$\mathbb{B}$-名$\sigma$给出$\mathbb{P}$-名$\sigma_- = \{(\pi_-, p) : (\pi, a) \in \sigma,\ e(p) \le a\}$。元素$a$变成所有这样的条件的集合：它们保证该条件至少为$a$。

::: proposition prop:fpax-forcing-values (强迫与值)
设$\mathbb{P}$为偏序集，$\mathbb{B} = \operatorname{RO}(\mathbb{P})$，并设$\varphi(\sigma)$是含有$\mathbb{P}$-名$\sigma$的公式。那么

1. $p \Vdash^* \varphi(\sigma)$ 当且仅当 $e(p) \le \lVert \varphi(\sigma^e) \rVert$；
2. $\lVert \varphi(\sigma^e) \rVert$是所有满足$p \Vdash^* \varphi(\sigma)$的$e(p)$的并。
:::

对$\varphi$中多个名称，结论同样成立。@def:fnam-star的子句写成“在$p$下方稠密”（当值有并时）和“对每个$q \le p$”（当出现符号$\Rightarrow$时）。第2部分由第1部分推出，因为$\mathbb{B}$的每个元素都是它下方$e(p)$的并。完整的证明见@exr:fpax-supremum。对于$M[G]$中的陈述，我们知道的结果是@prop:fnam-boolean-rules的第1部分。@fig:fpax-dictionary对两种说法作了比较。

::: figure fig:fpax-dictionary {fig=f9-fpax-dictionary width=0.9}
第5章的用语和本节的用语。最后一行没有对应项：在布尔值模型中，没有人选取滤子。
:::

最后一行是主要区别。类$\mathbf{V}^{\mathbb{B}}$不需要可数模型$M$，且它无法判定$a$与$\neg a$之间的关系。

## 一个程序

在有限代数上，我们可以计算所有有限名称的值。

::: algorithm alg:fpax-values (有限代数上的布尔值)
输入：有限布尔代数上的有限$\mathbb{B}$-名$\sigma$和$\tau$。输出：$\sigma = \tau$和$\sigma \in \tau$的值。

1. 对于$\sigma \in \tau$：从$v = 0$开始。对每一个$(\rho, b) \in \tau$，将$v$替换为$v \vee (b \wedge \lVert \sigma = \rho \rVert)$。
2. 对于$\sigma \subseteq \tau$：从$v = 1$开始。对每一个$(\pi, a) \in \sigma$，将$v$替换为$v \wedge (a \Rightarrow \lVert \pi \in \tau \rVert)$。
3. 对于$\sigma = \tau$：取$\sigma \subseteq \tau$和$\tau \subseteq \sigma$的值的交。
:::

该程序位于`examples/F9/boolean`。它将代数中的一个元素表示为一个原子集合，存储在数字的二进制位中。其函数`All`和`Some`计算@lem:fpax-bounded的两个值。

```go file=examples/F9/boolean/boolean.go region=values
// Eq gives the value of the statement s = t.
func (B Algebra) Eq(s, t Name) uint64 { return B.Sub(s, t) & B.Sub(t, s) }

// Sub gives the value of the statement that each element of s is an element of t.
func (B Algebra) Sub(s, t Name) uint64 {
    return B.All(s, func(x Name) uint64 { return B.In(x, t) })
}

// In gives the value of the statement s in t.
func (B Algebra) In(s, t Name) uint64 {
    return B.Some(t, func(x Name) uint64 { return B.Eq(s, x) })
}
```

这些测试检验@prop:fpax-bvm-equality的定律。第二个测试取第5.9节中由五个条件构成的偏序集，其完备化有三个原子。一个原子属于某个语句的值，当且仅当第5.9节的程序对这个原子的泛型滤子判定该语句为真。

::: check chk:fpax-boolean
1. 对@ex:fpax-membership中的名称，计算$\lVert \emptyset \in \sigma \rVert$和$\lVert \tau = \check{1} \rVert$。
2. 找出一个$\mathbb{B}$-名$\rho \ne \emptyset$，满足$\lVert \rho = \emptyset \rVert = 1$。
3. 设 $\mathbb{B} = \{0, 1\}$。说明名称所代表的集合。
4. 在命题的第3部分中，为什么是对最大层级作归纳，而不是对$\sigma$的层级作归纳？
:::
