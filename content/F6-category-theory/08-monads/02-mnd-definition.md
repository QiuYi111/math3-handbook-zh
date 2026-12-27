---
title: 单子与余单子
---

本节定义任意范畴上的单子及其对偶，即余单子。在偏序集上，单子就是闭包算子。每个伴随都给出一个单子，自由幺半群伴随给出列表单子。

## 定义

::: definition def:mnd-monad (单子)
设$\mathcal{C}$是一个范畴。在$\mathcal{C}$上的**单子**是一个三元组$(T, \eta, \mu)$，由一个函子$T \colon \mathcal{C} \to \mathcal{C}$和两个自然变换$\eta \colon 1_{\mathcal{C}} \Rightarrow T$与$\mu \colon T \circ T \Rightarrow T$组成，使得对每个对象$X$都有
$$ \mu_X \circ T(\mu_X) = \mu_X \circ \mu_{T(X)} , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} = \mu_X \circ T(\eta_X) . $$
变换$\eta$是单位，$\mu$是乘法。第一个方程是结合律，其余两个是单位律。
:::

::: lean def:mnd-monad
:::

单子是一个函子$T$，带有两个自然变换；其法则比较从$T(T(T(X)))$和$T(X)$出发的态射。@fig:mnd-laws画出了列表的法则。

::: figure fig:mnd-laws {fig=f6-mnd-laws width=0.95}
单子的单位律与结合律，以列表单子在$X = \{a, b\}$上的情况为例。左图：单位律$\mu \circ \eta_T = 1 = \mu \circ T(\eta)$，作用于列表$[a, b]$。单位$\eta_T$包裹整个列表，$T(\eta)$包裹每个元素，$\mu$把两者都展开回$[a, b]$。右图：结合律$\mu \circ T(\mu) = \mu \circ \mu_T$，作用于列表的列表的列表。映射$T(\mu)$展开每个成员，$\mu_T$展开外层，两条路径都得到$[a, b, a, b]$。程序在$15$个长度不超过$3$的列表上检查单位律，并在$3307$个列表的列表的列表上检查结合律，每一层的成员数都不超过$2$。
:::

有三个实例如下。

1. @sec:mnd-examples中的列表单子、maybe 单子和作用单子都是$\mathsf{Set}$上的单子。
2. 具有$\eta = 1$和$\mu = 1$的恒等函子，是任意范畴上的恒等单子。
3. 设$M$是一个幺半群，单位元为$e$。那么，$T(X) = M \times X$连同$\eta_X(x) = (e, x)$和$\mu_X(m, (n, x)) = (mn, x)$是$\mathsf{Set}$上的一个单子。该单子的法则就是$M$的法则。对于群$M = G$，这就是作用单子。

包`monad`通过表格存储有限集上的单子。包含$n$个元素的集合是$\{0, \dots, n - 1\}$，该包的大小为$T(X)$，包含$\eta_X$和$\mu_X$的表格，以及针对每个映射$f$的$T(f)$表格。@alg:mnd-laws检验三条法则。

::: algorithm alg:mnd-laws (有限集上的单子法则)
1. 设$t = |T(X)|$。计算表格$\eta_X$、$\mu_X$、$\eta_{T(X)}$、$T(\eta_X)$、$\mu_{T(X)}$和$T(\mu_X)$。
2. 如果$\mu_X \circ \eta_{T(X)} \ne 1$在$T(X)$的$t$个元素上成立，就停止：左单位律不成立。
3. 如果 $\mu_X \circ T(\eta_X) \ne 1$，停止：右单位律不成立
4. 如果$\mu_X \circ T(\mu_X) \ne \mu_X \circ \mu_{T(X)}$在$T(T(T(X)))$上成立，就停止：结合律不成立。
5. 返回 true
:::

::: lean alg:mnd-laws
:::

步骤2和步骤3各需$O(t)$步，步骤4需$O(|T(T(T(X)))|)$步。对于在$2$个点上的幂集单子，$t = 4$且$|T(T(T(X)))| = 2^{16}$。函数`CheckLaws`还会检查小集合之间所有映射的自然性。以下是三条法则。

```go file=examples/F6/monad/monad.go region=laws
t := T.Size(n)
mu, eta := T.Mult(n), T.Unit(n)
if !equal(then(T.Unit(t), mu), identity(t)) { // μ ∘ η_T = 1
    return fmt.Errorf("monad: the left unit law fails on %d points", n)
}
if !equal(then(T.Map(eta, t), mu), identity(t)) { // μ ∘ T(η) = 1
    return fmt.Errorf("monad: the right unit law fails on %d points", n)
}
left := then(T.Map(mu, t), mu) // μ ∘ T(μ) on T(T(T(X)))
right := then(T.Mult(t), mu)   // μ ∘ μ_T on T(T(T(X)))
if !equal(left, right) {
    return fmt.Errorf("monad: the associative law fails on %d points", n)
}
```

## 余单子

把箭头反过来。在$\mathcal{C}$上的**余单子**是一个三元组$(T, \varepsilon, \delta)$，由函子$T \colon \mathcal{C} \to \mathcal{C}$和自然变换$\varepsilon \colon T \Rightarrow 1_{\mathcal{C}}$与$\delta \colon T \Rightarrow T \circ T$组成，满足
$$ T(\delta_X) \circ \delta_X = \delta_{T(X)} \circ \delta_X , \qquad \varepsilon_{T(X)} \circ \delta_X = 1_{T(X)} = T(\varepsilon_X) \circ \delta_X . $$
在$\mathcal{C}$上的余单子就是在对偶范畴$\mathcal{C}^{\mathrm{op}}$上的单子。以下是三个实例。

1. 拓扑$X$的内部是一个作用于$X$的子集偏序集上的余单子，因为$\mathrm{int}(A) \subseteq A$和$\mathrm{int}(A) \subseteq \mathrm{int}(\mathrm{int}(A))$。
2. 在$\mathsf{Top}$上，令$T(X)$为具有离散拓扑的$X$。恒等映射$T(X) \to X$是连续的，且它是$\varepsilon_X$。映射$\delta_X$是$T(X)$的恒等映射。
3. 在$\mathsf{Set}$上，固定一个集合$A$。那么$T(X) = X \times A$连同$\varepsilon_X(x, a) = x$和$\delta_X(x, a) = ((x, a), a)$是一个余单子。映射$T(X) \to Y$是一个$X \to Y$的映射，它可以读取$A$中的一个值。

## 一个偏序集上的单子

偏序集$P$是一个范畴：当$x \le y$（@def:cat-preorder）时，恰有一个态射$x \to y$。回想一下，$P$上的闭包算子是一个单调映射$c$，满足$x \le c(x)$和$c(c(x)) = c(x)$。

::: proposition prop:mnd-closure-operator (在偏序集上的单子是闭包算子。)
设$P$是一个偏序集。$P$上的单子就是一个单调映射$c \colon P \to P$，使得对每个$x$都有$x \le c(x)$和$c(c(x)) \le c(x)$。这样的映射满足$c(c(x)) = c(x)$，因此是闭包算子。
:::

::: proof
函子$c \colon P \to P$是对象上的映射，它把$x \le y$送到$c(x) \le c(y)$，因为每个同态集至多有一个元素。自然变换$1 \Rightarrow c$是一族态射$x \to c(x)$，它存在当且仅当对所有$x$都有$x \le c(x)$，且此时它唯一。自然性方块交换，因为端点相同的两个态射相等。同样，自然变换$c \circ c \Rightarrow c$存在当且仅当对所有$x$都有$c(c(x)) \le c(x)$。三条法则都是端点相同的态射之间的等式，所以成立。最后，由$x \le c(x)$在元素$c(x)$处可得$c(x) \le c(c(x))$，所以$c(c(x)) = c(x)$。
:::

::: lean prop:mnd-closure-operator
:::

有三个实例如下。

1. 设$X$是一个拓扑空间。在偏序集$(\mathcal{P}(X), \subseteq)$上，闭包运算$A \mapsto \overline{A}$满足$A \subseteq \overline{A}$和$\overline{\overline{A}} = \overline{A}$。它保持有限并集，所以是单调的（@thm:tsp-closure-axioms）。因此，每个库拉托夫斯基闭包算子都是$\mathcal{P}(X)$上的单子。@fig:mnd-closure展示了$3$个点上的一个例子。
2. 设$G$是一个群。将子集$A$映射到它生成的子群$\langle A \rangle$的映射是$(\mathcal{P}(G), \subseteq)$上的一个单子。它是子集与子群之间的伽罗瓦对偶的闭包算子（@prop:adj-galois-closure）。
3. 在偏序集$(\mathbb{R}, \le)$上，向上取整映射$x \mapsto \lceil x \rceil$是一个单子，因为$x \le \lceil x \rceil$且$\lceil \lceil x \rceil \rceil = \lceil x \rceil$。

::: figure fig:mnd-closure {fig=f6-mnd-closure width=0.85}
$3$个点上的一个拓扑的闭包运算，作为$8$个子集的偏序集上的单子。空间$X = \{a, b, c\}$的开集是$\varnothing$、$\{a\}$、$\{b\}$、$\{a, b\}$和$X$，所以它的闭集是$X$、$\{b, c\}$、$\{a, c\}$、$\{c\}$和$\varnothing$。子集的偏序集用哈斯图表示，闭集用颜色标出，从$3$个不是闭集的集合各画一条虚线箭头指向其闭包。单位是$A \subseteq \mathrm{cl}(A)$，乘法是$\mathrm{cl}(\mathrm{cl}(A)) \subseteq \mathrm{cl}(A)$。程序检查$\mathrm{cl}$是否单调并满足这两个性质，以及代数（即满足$\mathrm{cl}(A) \subseteq A$的集合$A$）是否正好是这$5$个闭集。
:::

## 从伴随关系得到的单子

设$F \dashv G$为伴随，其中$F \colon \mathcal{C} \to \mathcal{D}$，$G \colon \mathcal{D} \to \mathcal{C}$。其单位为$\eta \colon 1 \Rightarrow G F$，余单位为$\varepsilon \colon F G \Rightarrow 1$。它们满足三角恒等式$\varepsilon_{F(X)} \circ F(\eta_X) = 1$和$G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$（@thm:adj-unit-counit）。

::: theorem thm:mnd-from-adjunction (伴随的单子)
设$F \dashv G$是一个伴随，其单位为$\eta$，余单位为$\varepsilon$，其中$F \colon \mathcal{C} \to \mathcal{D}$。则$T = G F$以单位$\eta$和乘法$\mu_X = G(\varepsilon_{F(X)})$构成$\mathcal{C}$上的一个幺半群。对偶地，$F G$以余单位$\varepsilon$和$\delta_Y = F(\eta_{G(Y)})$构成$\mathcal{D}$上的一个余幺半群。
:::

::: proof
族$\mu_X = G(\varepsilon_{F(X)})$关于$X$是自然的。对于$f \colon X \to X'$，$\varepsilon$在态射$F(f)$处的自然性给出$\varepsilon_{F(X')} \circ F G F(f) = F(f) \circ \varepsilon_{F(X)}$。应用$G$得到$\mu_{X'} \circ T(T(f)) = T(f) \circ \mu_X$。

左单位律是$Y = F(X)$处的第二个三角恒等式：
$$ \mu_X \circ \eta_{T(X)} = G(\varepsilon_{F(X)}) \circ \eta_{G(F(X))} = 1_{G(F(X))} . $$
右单位律是将$G$应用于第一个三角恒等式：
$$ \mu_X \circ T(\eta_X) = G(\varepsilon_{F(X)}) \circ G(F(\eta_X)) = G(\varepsilon_{F(X)} \circ F(\eta_X)) = 1 . $$
对于结合律，将$\varepsilon$的自然性应用于态射$\varepsilon_{F(X)} \colon F G F(X) \to F(X)$。这给出$\varepsilon_{F(X)} \circ F G(\varepsilon_{F(X)}) = \varepsilon_{F(X)} \circ \varepsilon_{F G F(X)}$。应用$G$得到
$$ \mu_X \circ T(\mu_X) = G(\varepsilon_{F(X)}) \circ G(\varepsilon_{F G F(X)}) = \mu_X \circ \mu_{T(X)} . $$
余单子部分的证明与此相同，只需交换$\eta$和$\varepsilon$的角色。@exr:mnd-from-adjunction将其写出。
:::

::: lean thm:mnd-from-adjunction
:::

下面给出三个实例。

1. *列表。* 设$F \colon \mathsf{Set} \to \mathsf{Mon}$将$S$映到自由幺半群$S^\ast$，并设$G$遗忘。则$G F(S) = S^\ast$，且$\eta_S(s) = [s]$。余单位$\varepsilon_M$将幺半群$M$的元素列表相乘。在$M = S^\ast$处，它将列表的列表拼接起来，因此$\mu_S$将其压平。这就是列表单子。
2. *Maybe。* 设$F$将集合$X$映到带基点的集合$(X + 1, \ast)$，并设$G$遗忘基点。带基点集合之间的映射$X + 1 \to Y$就是一个映射$X \to Y$，因为$\ast$必须映到基点。余单位$\varepsilon_{(Y, y_0)} \colon G(Y) + 1 \to Y$在$Y$上是恒等映射，并将$\ast$映到$y_0$。在$F(X)$处，它把两个新点合并起来。这就是 maybe 单子。
3. *离散空间。* 对于$D \dashv U$（@prop:adj-discrete-indiscrete），$U D(S) = S$，且$\eta$和$\mu$都是恒等映射。在$\mathsf{Set}$上的单子是恒等单子。在$\mathsf{Top}$上的余单子$D U$是上面的第二个余单子。

@sec:mnd-examples中的两个单子也来自伴随。作用单子来自自由$G$-集$G \times X$和遗忘函子。幂集单子来自自由完备并半格，如@sec:mnd-algebras所示。偏序集之间的伽罗瓦连接$f \dashv g$给出闭包算子$g \circ f$，它是该伴随的单子。

::: check chk:mnd-definition
1. 伴随$- \times Y \dashv (-)^Y$在$\mathsf{Set}$上的单子$G F$是什么？写出$\eta_X$。
2. 在偏序集$\{0 < 1 < 2\}$上，满足$c(0) = 1$、$c(1) = 1$和$c(2) = 2$的映射$c$是单子吗？满足$c(0) = 2$、$c(1) = 1$和$c(2) = 2$的映射呢？
3. 对于自由群伴随，描述$\mu_S$在词的列表上的作用。
:::
