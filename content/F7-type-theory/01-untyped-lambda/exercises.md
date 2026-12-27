---
title: 练习
---

::: exercise exr:ulc-free-variables {level=1}
对每个项，画出它的树，像@fig:ulc-tree那样把每个绑定出现连到它的$\lambda$，并找出它的自由变量和它的规模。哪些项是闭项？

1. $\lambda x.x y(\lambda y.y x)$
2. $(\lambda x.x x)(\lambda y.y z)x$
3. $x(\lambda x.\lambda y.x z)y$
4. $\lambda x.\lambda y.y(\lambda z.z x)$
:::

::: exercise exr:ulc-reduce-k {level=1}
每次做一步β归约，把$(\lambda x.\lambda y.x)a b$和$(\lambda x.\lambda y.y)a b$化到规范形。然后按正常顺序归约$S K K a$，其中$S$和$K$与@sec:ulc-beta-eta中相同，并说明项$S K K$相当于哪个函数。
:::

::: exercise exr:ulc-indices {level=1}
1. 把$\lambda x.\lambda y.x(\lambda z.z y)$、$\lambda x.(\lambda y.y x)(\lambda z.x z)$和$Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$翻译成德布鲁因索引。
2. 把$\lambda.\lambda.0\,(\lambda.2\,1\,0)$和$(\lambda.0\,0)(\lambda.\lambda.1)$翻译回有名字的项。
:::

::: exercise exr:ulc-alpha {level=1}
判断哪些对是α等价的，先用@def:ulc-alpha判断，再用@def:ulc-de-bruijn的翻译判断。

1. $\lambda x.\lambda y.x y(\lambda z.z)$和$\lambda y.\lambda x.y x(\lambda x.x)$
2. $\lambda x.\lambda y.x y z$和$\lambda z.\lambda y.z y x$
3. $\lambda x.x(\lambda x.x)$和$\lambda y.y(\lambda x.y)$
4. $\lambda x.\lambda x.x$和$\lambda y.\lambda x.x$
:::

::: exercise exr:ulc-rename {level=2}
用@def:ulc-substitution计算每个代换，并在每个$\lambda$处说出适用的是哪一条。

1. $(\lambda y.x y)[x := y z]$
2. $(\lambda x.\lambda y.x y z)[z := x y]$
3. $(\lambda y.y(\lambda x.x y))[x := y]$
:::

::: exercise exr:ulc-develop {level=2}
1. 证明对每个项$M$，都有$M \Rightarrow M^*$。
2. 计算 $M^*$ 对 $M = \Omega$、对 $M = (\lambda x.(\lambda y.y x)z)w$ 和 对 $M = (\lambda x.x x x)(\lambda x.x x x)$ 的值。
3. 设$M = (\lambda x.x x)(\lambda y.(\lambda z.z)y)$。证明$M^*$不在规范形中，且$M^{**}$是$M$的规范形。
:::

::: exercise exr:ulc-weak-not-strong {level=2}
1. 给出一个弱规范化但不强规范化的闭项。
2. 证明：强规范化项的每个子项也都是强规范化的。
3. 证明第2部分对弱规范化项不成立。
4. 给出强规范化项$M$和$N$，使得$M N$不是弱规范化的。
:::

::: exercise exr:ulc-eta {level=2}
证明@prop:ulc-eta-confluent的第一个断言：若$M \to_\eta N_1$且$M \to_\eta N_2$，则$N_1 = N_2$，或者存在$P$，使得$N_1 \to_\eta P$且$N_2 \to_\eta P$。先证明一个η步不改变自由变量的集合。
:::

::: exercise exr:ulc-substitution-lemma-fails {level=2}
举例说明去掉条件$x \notin \operatorname{FV}(L)$后@thm:ulc-substitution-lemma不成立，并找出证明中用到该条件的地方。
:::

::: exercise exr:ulc-twenty {level=2 compute=true}
手动按正常顺序和应用顺序，归约@sec:ulc-strategies的表中第5、13、19行，并核对表中的步数。然后用包中的命令`ulc`打印正常顺序的迹来核对你的归约，用标志`-a`打印应用顺序的迹来核对。
:::

::: exercise exr:ulc-lean-shift {level=2 lean=true}
在 Lean 中，把带索引、没有命名变量的项定义为归纳类型`Tm`，构造子为`var`、`lam`和`app`；把@def:ulc-shift的移位$\mathrm{shift}^1_c$定义为函数`Tm.shift (c : Nat) : Tm → Tm`。验证当$M = 0\,(\lambda.0\,1)$时，$\mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)$成立，其中用到`rfl`。然后定义项的大小，并证明移位不改变它。
:::

::: lean exr:ulc-lean-shift
:::

::: exercise exr:ulc-substitution-alpha {level=3}
证明@thm:ulc-substitution-lemma开头所述的两个事实。

1. 若$x \notin \operatorname{FV}(M)$，则$M[x := N] = M$（按树来看）。
2. 如果 $M =_\alpha M'$，那么 $M[x := N] =_\alpha M'[x := N]$。

并证明当$x \in \operatorname{FV}(M)$时，$\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$。
:::

::: exercise exr:ulc-de-bruijn-proof {level=3}
证明@thm:ulc-de-bruijn的第2部分。选取$M$的绑定变量，使它们既不同于$x$，也不同于$N$的自由变量。然后对$M$作归纳，证明对$M$的绑定变量名组成的任意列表$\Gamma$（长度为$k$），都有$\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$。
:::

::: exercise exr:ulc-triangle-proof {level=3}
证明@lem:ulc-parallel的第3部分：若$M \Rightarrow M'$和$N \Rightarrow N'$，则$M[x := N] \Rightarrow M'[x := N']$。首先证明$M \Rightarrow M'$蕴含$\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$。
:::

::: exercise exr:ulc-church-rosser-proof {level=3}
当$M$和$N$有共同的后继项时，记作$M \downarrow N$。证明$\downarrow$是等价关系，并且包含$\to_\beta$。由此得出@prop:ulc-unique-normal-form的第1部分。然后证明：若$M =_\beta N$，且$N$是规范形，则$M \twoheadrightarrow_\beta N$。
:::

::: exercise exr:ulc-nu {level=3}
1. 一棵每个节点都有有限个子节点且从根节点出发没有无穷路径的树是有限的。证明这一点。
2. 由此得出：对每个$M \in \mathrm{SN}$，$\nu(M)$存在；并且当$M \to_\beta N$时，$\nu(M) > \nu(N)$。
3. 由@fig:ulc-opening证明：$\nu((\lambda x.x x)((\lambda y.y)z)) = 3$。
:::

::: exercise exr:ulc-church1941 {level=4 source=church1941}
在λI演算中，只有当$x \in \operatorname{FV}(M)$时，$\lambda x.M$才是项。丘奇1930年代的演算有这个限制；他的书把λI演算和完整演算放在一起讲[@church1941]。

1. 证明$K$不是λI项，$I$和$\Omega$是λI项，而$(\lambda x.y)\,\Omega$不是。
2. 证明一个β步将一个λI项变为一个λI项，并不改变其自由变量的集合。
3. 证明在λI演算中，一个β步绝不会删掉一个还能再归约的子项：若$(\lambda x.M) N$是λI项，且$N$有无限归约，则$M[x := N]$也有无限归约。
4. @prop:ulc-omega第2部分的项和@sec:ulc-strategies的表中第6行的项都是弱规范化但不强规范化的。结合第3部分，说明为什么它们各自都需要一个λI演算中不允许的$\lambda$。
:::

::: exercise exr:ulc-takahashi {level=4 source=takahashi1995}
高桥的方法也适用于其他规则系统。组合逻辑的项由变量和两个常量$\mathsf{K}$与$\mathsf{S}$经应用构造而成，步$\mathsf{K} P Q \to P$和$\mathsf{S} P Q R \to P R(Q R)$可以在项中的任意位置进行。为这些项定义并行归约和完全展开，证明三角性质，并得出这些步是合流的。
:::
