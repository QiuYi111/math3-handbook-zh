---
title: 单子的代数
---

$T(X)$的一个元素是$X$的元素构成的形式表达式：一个列表、一个子集，或一个可能缺失的值。代数在$X$中对这些表达式求值。本节说明：列表单子的代数是幺半群，幂集单子的代数是完备格。

## 定义

::: definition def:mnd-algebra (单子的代数)
设$(T, \eta, \mu)$为$\mathcal{C}$上的单子。$T$的**代数**是一对$(X, a)$，由一个对象$X$和一个态射$a \colon T(X) \to X$（称为结构映射）组成，使得
$$ a \circ \eta_X = 1_X , \qquad a \circ \mu_X = a \circ T(a) . $$
代数的态射$f \colon (X, a) \to (Y, b)$是具有$f \circ a = b \circ T(f)$的态射$f \colon X \to Y$。
:::

::: lean def:mnd-algebra
:::

第一条定律说明：对单个元素求值，会得到该元素本身。第二条定律说明：嵌套表达式可以用两种方式求值：先用$\mu_X$压平再求值，或先对内层表达式求值，再对外层求值。@fig:mnd-algebra展示了这两条定律在$\mathbb{Z}/3\mathbb{Z}$上的加法情形。

::: figure fig:mnd-algebra {fig=f6-mnd-algebra width=0.95}
列表单子的代数的两条定律，以群$\mathbb{Z}/3\mathbb{Z}$为例，结构映射为加法。结构映射$a$将一个$\mathbb{Z}/3\mathbb{Z}$元素列表映为其和。左图：单位律$a \circ \eta = 1$，作用于元素$2$，$\eta$将它映到列表$[2]$。右图：结合律$a \circ \mu = a \circ T(a)$，作用于列表的列表$[[1, 2], [\,], [2, 2]]$。沿$T(a)$，各成员相加得$[0, 0, 1]$；沿$\mu$，扁平列表$[1, 2, 2, 2]$的和为$7 = 1$（在$\mathbb{Z}/3\mathbb{Z}$中），所以两条路径都得到$1$。程序对$3$个元素检验单位律，对$65641$个长度至多$3$、成员数至多$3$的列表的列表检验结合律。
:::

下面给出四个实例。最后两个在@exr:mnd-maybe-algebras和@exr:mnd-action-algebras中证明。

1. *自由代数。* 对每个对象$X$，对$(T(X), \mu_X)$是一个代数。它的两条定律分别是单子的左单位律和结合律。对于$f \colon X \to Y$，映射$T(f)$是代数同态$(T(X), \mu_X) \to (T(Y), \mu_Y)$，这是由$\mu$的自然性得到的。
2. *闭元素。* 对于偏序集上的闭包算子$c$，代数是满足$c(x) \le x$的元素$x$，因此$c(x) = x$。这些代数就是闭元素。在@fig:mnd-closure中，它们是$5$个闭集。
3. *带基点的集合。* maybe 单子的代数是一个映射$a \colon X + 1 \to X$。单位律迫使对$x \in X$有$a(x) = x$，所以$a$由点$a(\ast)$给出。代数同态是保持这些点的映射。
4. *带作用的集合。* $G \times -$的代数是一个映射$a \colon G \times X \to X$，满足$a(e, x) = x$和$a(gh, x) = a(g, a(h, x))$。这是$G$在$X$上的群作用。代数同态是满足$f(g x) = g f(x)$的映射$f$。

## 列表与幺半群

::: theorem thm:mnd-list-monoids (列表代数是幺半群)
设$(X, a)$为列表单子的代数。则$X$以单位$e = a([\,])$和乘法$x y = a([x, y])$构成幺半群，且$a([x_1, \dots, x_n]) = x_1 x_2 \cdots x_n$。每个幺半群都恰好由一个代数以这种方式得到。代数同态就是幺半群同态。
:::

::: proof
证明用到列表的列表$L$的结合律$a(\mu_X(L)) = a(T(a)(L))$，以及单位律$a([x]) = x$。取$L = [[x, y], [z]]$。则$\mu_X(L) = [x, y, z]$和$T(a)(L) = [x y, z]$，所以$a([x, y, z]) = (x y) z$。对于$L = [[x], [y, z]]$，同样的步骤给出$a([x, y, z]) = x (y z)$。因此乘法是结合的。对于$L = [[\,], [x]]$，得到$a([x]) = a([e, x])$，所以$x = e x$。同样，$L = [[x], [\,]]$给出$x = x e$。

对于$n \ge 1$，取$L = [[x_1, \dots, x_{n-1}], [x_n]]$。该定律给出$a([x_1, \dots, x_n]) = a([x_1, \dots, x_{n-1}]) \, x_n$。对$n$归纳可知，$a$将每个列表映为其元素的乘积，空列表映为$e$。所以代数由其幺半群决定。@exr:mnd-list-monoids表明，幺半群的乘法映射满足这两条定律。

设$f \colon (X, a) \to (Y, b)$为代数同态。方程$f \circ a = b \circ T(f)$在$[\,]$和$[x, y]$处给出$f(e) = e$和$f(x y) = f(x) f(y)$。反之，幺半群同态保持$n$个元素的乘积，因此对每个列表$w$都有$f(a(w)) = b(T(f)(w))$。
:::

::: lean thm:mnd-list-monoids
:::

所以，列表单子的代数范畴与幺半群范畴$\mathsf{Mon}$在范畴同构的意义下相同。下面给出三个实例。

1. $\mathbb{Z}/3\mathbb{Z}$在加法下给出@fig:mnd-algebra的结构映射。
2. 集合$\{0, 1\}$在乘法下给出一个映射，它将一个列表映射到$1$，当该列表的所有项都是$1$时。空列表映射到$1$。
3. 对于集合$S$，自由代数$(S^\ast, \mu_S)$是自由幺半群，乘法是拼接。

## 子集与完备格

对于幂集单子，代数$a \colon \mathcal{P}(X) \to X$的结合律为
$$ a\Bigl(\bigcup \mathcal{A}\Bigr) = a(\{a(A) : A \in \mathcal{A}\}) $$
其中$\mathcal{A}$是$X$的任意子集族。单位律为$a(\{x\}) = x$。

::: proposition prop:mnd-power-set-algebras (幂集代数是完备格) {lean="none: the order from the algebra map, the least upper bounds, the converse and the morphisms each need a separate argument with the associative law on families of sets, over 150 lines in all"}
设$(X, a)$为幂集单子的代数。当$a(\{x, y\}) = y$时，规定$x \le y$。则$\le$是$X$上的偏序，且$a(A)$是$A$的最小上界，所以$X$是完备格。反之，每个满足$a(A) = \sup A$的完备格都是代数。代数同态是保持所有最小上界的映射。
:::

::: proof
我们证明第一部分。这个关系是自反的，因为$a(\{x, x\}) = a(\{x\}) = x$。它具有反对称性，因为$x \le y$和$y \le x$推出$y = a(\{x, y\}) = x$。对于传递性，设$x \le y$和$y \le z$。对两个集合$\{\{x, y\}, \{z\}\}$和$\{\{x\}, \{y, z\}\}$应用结合律，它们的并集都是$\{x, y, z\}$：
$$ a(\{a(\{x, y\}), z\}) = a(\{x, y, z\}) = a(\{x, a(\{y, z\})\}) . $$
左边是$a(\{y, z\}) = z$，右边是$a(\{x, z\})$。所以$x \le z$。

设 $A \subseteq X$。对 $x \in A$，集合 $\{\{x\}, A\}$ 的并集是 $A$，所以 $a(A) = a(\{x, a(A)\})$，且 $x \le a(A)$。设 $u$ 是 $A$ 的上界。集合 $\{\{x, u\} : x \in A\} \cup \{\{u\}\}$ 和集合 $\{A, \{u\}\}$ 的并集都是 $A \cup \{u\}$。第一组给出 $a(A \cup \{u\}) = a(\{u\}) = u$，因为 $a(\{x, u\}) = u$。第二组给出 $a(A \cup \{u\}) = a(\{a(A), u\})$。所以 $a(\{a(A), u\}) = u$，即 $a(A) \le u$。因此 $a(A)$ 是 $A$ 的最小上界。每个子集都有最小上界的偏序集称为完备格（@prop:lim-complete-lattice）。逆命题和态射是 @exr:mnd-power-set-algebras。
:::

@fig:mnd-power-set 是 $\{a, b\}$ 上的自由代数：即以并为最小上界的格 $(\mathcal{P}(X), \subseteq)$。下面给出三个实例。

1. 链$\{0 < 1 < 2\}$与$a(A) = \max A$和$a(\varnothing) = 0$构成一个代数。
2. $\mathbb{R}$ 的闭集按包含关系构成一个完备格 $X$。它的最小上界是并集的闭包，所以对于闭集族 $\mathcal{A}$，有 $a(\mathcal{A}) = \overline{\bigcup \mathcal{A}}$。
3. 带有 $a(A) = \sup A$ 和 $a(\varnothing) = -\infty$ 的扩展实数直线 $[-\infty, \infty]$ 是一个代数。

## 计数有限集上的代数

对于有若干个点的集合上的单子，包 `monad` 列出 $\{0, \dots, n - 1\}$ 上的代数。单位律在 $\eta_X$ 的像上固定了 $a$ 的取值，所以只有 $a$ 的其余取值可以自由选取。

::: algorithm alg:mnd-algebras (一个有限集上的单子的代数)
1. 设 $t = |T(X)|$，并对每个 $x \in X$ 令 $a(\eta_X(x)) = x$
2. 对 $a \colon T(X) \to X$ 的其余取值的每一种选择
3. | 计算 $T(a) \colon T(T(X)) \to T(X)$ 的表
4. | 若 $a(\mu_X(s)) = a(T(a)(s))$ 对应每个 $s \in T(T(X))$，记录 $a$
5. 返回记录的映射
:::

::: lean alg:mnd-algebras
:::

步骤 2 中至多有 $n^{t - n}$ 种选择，每种需要 $O(|T(T(X))|)$ 步。对于有 $3$ 个点的集合上的 maybe 单子，它找出 $3$ 种选择基点的方式。对于有 $2$ 个点的集合上的幂集单子，它找出 $2$ 种把集合排序成链的方式。对于 $3$ 个点上的 $\mathbb{Z}/2 \times -$，它找出 $\mathbb{Z}/2$ 在 $3$ 元集上的 $4$ 种作用。列表单子是无限的，所以函数 `ListAlgebras` 只使用长度不超过 $3$ 的列表，在有 $2$ 个点的集合上它找出 $4$ 个幺半群。下面是步骤 4 的测试。

```go file=examples/F6/monad/monad.go region=algebras
Ta := T.Map(a, n) // T(a): T(T(X)) → T(X)
for s := range mu {
    if a[mu[s]] != a[Ta[s]] { // a ∘ μ = a ∘ T(a)
        return
    }
}
out = append(out, append([]int{}, a...))
```

::: check chk:mnd-algebras
1. $\{0, 1, 2\}$ 上的哪种幺半群结构给出满足 $a(w) = \max w$ 和 $a([\,]) = 0$ 的列表代数？
2. 对于幂集单子，$(\mathbb{N}, \max)$ 是代数吗？结构映射为 $a(\varnothing) = 0$？为什么是或为什么不是？
3. 证明：闭包算子的闭元素在偏序集中存在的最大下界下封闭。
:::
