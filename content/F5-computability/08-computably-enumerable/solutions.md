---
title: 答案与解法
---

## 自测

::: answer chk:cenum-sets
1. 是的。它是可判定的：解码$e$并查找条目$0$。
2. 若$P_{\pi_1(z)}$在$\pi_2(z)$步内对$\pi_1(z)$停止运行，则$f(z) = \pi_1(z)$，否则$f(z) = 0$。空程序$P_0$立即停止，所以$0 \in K$。
3. $f$必须是全函数，所以即使$z$不是有见证的配对，它也仍需在$A$中取一个值。
:::

::: answer chk:cenum-complement
1. 是的。它是可判定的，而可判定集都是 c.e. 的。
2. 若对$x$的这次运行要$t$步才停止，算法会在第$t$阶段返回，此时已经过$t + 1$个阶段。
3. 不是，它是$\overline{K}$（@prop:cenum-k-ce）。
:::

::: answer chk:cenum-theories
1. 对@thm:rice-church的语言不成立。句子构成一个可判定集，所以@thm:cenum-complement会使有效性成为可判定的。
2. 这个列表只会增加单词。规则3和规则4会使单词变短，所以更长的推导仍可能得到$\mathrm{MU}$，而且没有任何有限阶段能否定这一点。
3. 对$\sigma$成立，对$\neg \sigma$也成立。
:::

::: answer chk:cenum-rice-shapiro
1. 定义域包含$5$的有限函数，例如$\{ (5, 0) \}$。
2. 常函数$0$是全函数，而位于它下方的有限函数都不是常函数$0$。
3. 不是。它的补集$\{ e : W_e \text{ is infinite} \}$包含恒等函数，而恒等函数的有限部分都有有限定义域。
:::

::: answer chk:cenum-recursion
1. 每个$e$都是，因为$\varphi_{\operatorname{pad}(e)} = \varphi_e$。
2. 它对每个输入都输出自己的编号$e$。
3. 该定理比较的是函数，不是数；$f(e) = e + 1$没有不动点。
:::

::: answer chk:cenum-quines
1. 命令中包含这段文本，所以文本会比它自身更长。
2. 它忽略输入，输出$z$。
3. 模板$s$扮演$P_v$的角色；`Sprintf(s, s)`把自身的引号版本传给$s$，从而扮演$d$的角色。
:::

::: answer chk:cenum-inseparable
1. 两个问题的答案都是肯定的：$\varphi_e(e)$只有一个值；而且该集合是 c.e. 的，因为$A$是 c.e. 的。
2. 偶数。
3. 取@sec:rice-programs中的$g$，则当$e \in K$成立时，$\varphi_{g(e)}$是常函数$0$，否则为空函数。所以$g(e) \in A \cup B \iff e \in K$。
:::

## 练习题

::: solution exr:cenum-evens
1. HaltsIfEven 的定义域。2 和 3。$x \mapsto 2x$的值域，它是全函数。4.$\{ x : \exists y \, x = 2y \}$。
:::

::: solution exr:cenum-squares
$x \mapsto x^2$是全函数且可计算，所以适用形式3。若$f$严格递增，则由归纳法可知$f(n) \ge n$。因此，$x$在值域中当且仅当$x$是$f(0), \dots, f(x)$之一，而程序可以计算这一点。按递增顺序列出$K$的列表就是这样的一个$f$，因为$K$是无限的，那样$K$就可判定了。
:::

::: solution exr:cenum-injective
设$A$是某个全可计算函数$f$的值域。设$h(n) = f(m)$，其中$m$是使$f(m)$不在$h(0), \dots, h(n - 1)$中的最小者。这样的$m$存在，因为$A$是无限的，所以$h$是全函数、单射且满射到$A$上。有限的可枚举集不是这种形式，因为$\mathbb{N}$上的单射函数的值域是无限的。
:::

::: solution exr:cenum-dlo
$\mathrm{DLO}$有六个公理，使用有限语言$\{ < \}$，且由@prop:dfn-dlo-complete可知它是完备的。@prop:cenum-complete-decidable适用。
:::

::: solution exr:cenum-uniform
让 $P_c$ 在 $(a, b, x)$ 上运行 $P_a$ 和 $P_b$ 在 $x$ 上轮流执行，每次一步，当其中任何一个停止时停止。让 $u(a, b) = s^2_1(c, a, b)$。对于 $i$，让程序先在 $x$ 上运行 $P_a$，然后在 $x$ 上运行 $P_b$。
:::

::: solution exr:cenum-decidable-subset
设$A$是全可计算函数$f$的值域。设$g(0) = f(0)$，并令$g(n + 1) = f(m)$，其中$m$是使$f(m) > g(n)$成立的最小者。由于$A$是无限的，$m$存在，且$g$是全的、可计算的且严格递增。它的值域是$A$的一个无限子集，可由@exr:cenum-squares判定。
:::

::: solution exr:cenum-tot-diagonal
$\mathrm{Tot} \ne \emptyset$，所以如果它是可计算的，则它是某个全可计算函数的值域$h$。每个$\varphi_{h(x)}$都是全函数，因此$g(x) = \Phi(h(x), x) + 1$是全函数且可计算。$g$的一个索引在$\mathrm{Tot}$中，所以它等于$h(x_0)$对于某个$x_0$。然后$g(x_0) = \varphi_{h(x_0)}(x_0) + 1 = g(x_0) + 1$。
:::

::: solution exr:cenum-graph
如果$f = \varphi_e$，那么由@exr:murec-graph可知其图像是$\{ (x, y) : \exists s \, [T(e, x, s) \wedge U(s) = y] \}$，这属于第4种形式。反之，设图像是$\{ (x, y) : \exists s \, Q(x, y, s) \}$，且$Q$可判定。在$x$上，搜索$z = 0, 1, \dots$寻找满足$Q(x, \pi_1(z), \pi_2(z))$的项，并输出$\pi_1(z)$。搜索恰好在$f(x)$有定义时结束，此时输出$f(x)$，因为对每个$x$，图像中都恰有一个$y$。
:::

::: solution exr:cenum-cofinite
这个类包含恒等函数，但不包含任何有限函数，因为有限定义域的补集是无限的。由@thm:cenum-rice-shapiro可知，该索引集不是可枚举的。其补类包含空函数但不包含恒等函数，所以它也不是可枚举的。
:::

::: solution exr:cenum-self-domain
设$P_b$在$(z, x)$上运行时，若$x = z$成立就停机，否则进入循环，并令$f(z) = s^1_1(b, z)$。则$W_{f(z)} = \{ z \}$，且$f$的一个不动点$e$满足$W_e = \{ e \}$。$f(x) = x + 1$的一个不动点给出第二个$e$。
:::

::: solution exr:cenum-finite-codes
让$P_b$在$(u, x)$上解码$u$：若$x$在其定义域内，就输出$\theta_u(x)$，否则循环；并令$t(u) = s^1_1(b, u)$。所求的集合是$\{ u : u \text{ codes a finite function} \} \cap t^{-1}(A)$，其中$A$是$\mathcal{C}$的索引集。第一个集合是可判定的，第二个集合由@prop:cenum-union可知是可枚举的。
:::

::: solution exr:cenum-converse
若$\psi(x)$在某些$x \in \overline{K}$上定义，则$\psi$在$\{ x \}$上的限制是$\mathcal{C}$中的一个有限部分。反之，一个在$\mathcal{C}$成员上的函数属于$\mathcal{C}$。现在令$t(x)$为仅在$x$上有定义的函数的索引，由s-m-n定理得出。则$x \in \overline{K} \iff t(x) \in \{ e : \varphi_e \in \mathcal{C} \}$，因此该集合不是可枚举的。
:::

::: solution exr:cenum-index-inseparable
设$C$是可判定且可分离的，设$z_0$和$z_1$是常数$0$与$1$的索引。定义$f(x) = z_1$当$x \in C$成立时，否则为$f(x) = z_0$，并设有固定点$e$。若$e \in C$，则$\varphi_e(0) = 1$，因此$e$位于第二组，从而避免了$C$。若$e \notin C$，则$\varphi_e(0) = 0$，因此$e$位于第一组，该组处于$C$之内。
:::

::: solution exr:cenum-simple
$S$是可枚举的，因为该程序列出了它。每个$e$最多增加一个数，且该数大于$2e$。因此，$S$中至多有$n$个成员小于$2n + 1$，而$\overline{S}$至少包含$n + 1$个这样的数。如果$W_e$是无限的，则它包含一个大于$2e$的成员，因此$S$与$W_e$和$W_e \not\subseteq \overline{S}$相交。如果$S$是可判定的，那么$\overline{S}$将是一个无限可枚举集，包含于$\overline{S}$中。
:::

::: solution exr:cenum-kleene1938
给定$\psi$，让$P_b$在$(z, x)$上计算$\psi(z, x)$和$f(z) = s^1_1(b, z)$。固定点$e$ of $f$具有$\varphi_e(x) \simeq \varphi_{f(e)}(x) \simeq \psi(e, x)$。反之，给定$f$，对$\psi(z, x) \simeq \Phi(f(z), x)$应用Kleene的形式。
:::

::: solution exr:cenum-thompson1984
设$\psi(z, x)$在$L'$成立时为$x = L$，在$z$成立时为$x = s$，否则为$h(x)$。它是可计算的，因此@exr:cenum-kleene1938能给出$e$并伴随$\varphi_e(x) = \psi(e, x)$。由$e$编译，干净的源码$s$变为$e$本身，而后者又将$L$转换为$L'$。从此再不需要任何后门的来源。
:::

::: solution exr:cenum-compute
1. $56$成员。缺失的数字是$22$、$30$、$39$、$49$和$60$，它们的程序以循环$\mathrm{dec}(0, 1)$开头。
2. 它返回$6765$，因为测试`TestComputeExercise`进行了检验。拥有$1000$单位燃料时会失败，因为固定点会多次重新计算较小的值。
3. 一个答案保持模板在最顶层，因此无需换行添加制表符：

```text
package main

import "fmt"

var s = "package main\n\nimport \"fmt\"\n\nvar s = %q\n\nfunc main() { fmt.Printf(s, s) }\n"

func main() { fmt.Printf(s, s) }
```

`go run main.go`的输出与文件逐字节一致，`gofmt`将其原样保留。一个测试可以运行程序，并将输出与`os.ReadFile("main.go")`进行比较。
:::

::: solution exr:cenum-lean
```lean
theorem ce_and_co_ce {p : ℕ → Prop} [DecidablePred p] (h1 : REPred p)
    (h2 : REPred fun n => ¬p n) : ComputablePred p :=
  ComputablePred.computable_iff_re_compl_re.2 ⟨h1, h2⟩
```

这是@thm:cenum-complement的一个方向。
:::
