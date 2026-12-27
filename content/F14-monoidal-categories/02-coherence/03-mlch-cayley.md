---
title: 一个作用于自身的范畴
---

函子可以不加括号地复合：$(F \circ G) \circ H$和$F \circ (G \circ H)$是同一个函子。我们能否把幺半范畴的对象换成函子，使得$\otimes$变成复合？

## 幺半群的凯莱定理

设$M$是一个幺半群。每个$a \in M$给出映射$L_a \colon M \to M$，$L_a(x) = ax$。于是$L_a \circ L_b = L_{ab}$，且$L_a(1) = a$，所以不同的元素给出不同的映射。哪些映射$f \colon M \to M$具有形式$L_a$？恰好是满足下式的那些映射：
$$ f(xy) = f(x) \, y \qquad \text{for all } x, y \in M . $$ {#eq:mlch-equivariant}
映射$L_a$满足这一点，因为$a(xy) = (ax)y$。反过来，在@eq:mlch-equivariant中令$x = 1$。则$f(y) = f(1) \, y$，因此$f = L_a$，其中$a = f(1)$。所以$M$同构于与右乘可交换的映射构成的幺半群。在这个幺半群中，乘积就是复合。

现在我们对幺半范畴$\mathcal{C}$做同样的事。映射$f$变成函子$F \colon \mathcal{C} \to \mathcal{C}$。等式@eq:mlch-equivariant变成同构$F(X) \otimes Y \to F(X \otimes Y)$，它是数据的一部分，并且有自己的一套规则。

## 以模自函子结尾的函子

::: definition def:mlch-module-endofunctor (以模自函子结尾的函子)
设$\mathcal{C}$是一个幺半范畴。$\mathcal{C}$的*模自函子*是一对$(F, \gamma)$，由一个函子$F \colon \mathcal{C} \to \mathcal{C}$和一个自然同构$\gamma_{X, Y} \colon F(X) \otimes Y \to F(X \otimes Y)$组成，使得
$$ F(\alpha_{X, Y, Z}) \circ \gamma_{X \otimes Y, Z} \circ (\gamma_{X, Y} \otimes 1_Z) = \gamma_{X, Y \otimes Z} \circ \alpha_{F(X), Y, Z} , $$ {#eq:mlch-module-pentagon}
$$ F(\rho_X) \circ \gamma_{X, I} = \rho_{F(X)} $$ {#eq:mlch-module-unit}
对所有对象$X$、$Y$和$Z$成立。一个态射$\theta \colon (F, \gamma) \to (F', \gamma')$是自然变换$\theta \colon F \Rightarrow F'$，满足
$$ \theta_{X \otimes Y} \circ \gamma_{X, Y} = \gamma'_{X, Y} \circ (\theta_X \otimes 1_Y) $$ {#eq:mlch-module-morphism}
对所有对象$X$和$Y$成立。模自函子的范畴是$\mathcal{E}(\mathcal{C})$。
:::

@fig:mlch-module-functor展示了两条规则。第一条规则比较把$Y$和$Z$送入$F$的两种方式，它和五边形一样有五个箭头。“模”这个词来自代数：右模的映射$f$满足$f(xy) = f(x) y$。由@eq:mlch-module-morphism对两个态射分别成立可知，两个态射的复合仍是态射，所以$\mathcal{E}(\mathcal{C})$是一个范畴。

::: figure fig:mlch-module-functor {fig=f14-mlch-module-functor width=0.95}
$\gamma$的两条规则，写作$FX$表示$F(X)$，写作$XY$表示$X \otimes Y$。左图：从$((FX) Y) Z$到$F(X(YZ))$的两条路径。上路径先送入$Y$，再送入$Z$，并把括号向内移到$F$中。下路径先移动括号，然后一次性送入$YZ$。右图：送入单位再把它从$F$中取出，等同于把它从外面取出。
:::

主要的例子是：对对象$A$取$F = A \otimes -$，其中$\gamma_{X, Y} = \alpha_{A, X, Y}$。@sec:mlch-strictification验证了这些规则。

F6（@def:fnt-functor-category）的函子范畴从一个小范畴出发，因此两个函子之间的自然变换构成一个集合。这里$\mathcal{C}$可以是大的。这不会带来麻烦，因为一个态射由$\mathcal{C}$中的一个态射确定，正如满足@eq:mlch-equivariant的映射$f$由$f(1)$确定一样。

::: lemma lem:mlch-value (在单位处的值)
设$\theta \colon (F, \gamma) \to (F', \gamma')$是$\mathcal{E}(\mathcal{C})$的一个态射。则对每个对象$Y$，
$$ \theta_Y \circ F(\lambda_Y) \circ \gamma_{I, Y} = F'(\lambda_Y) \circ \gamma'_{I, Y} \circ (\theta_I \otimes 1_Y) . $$ {#eq:mlch-value}
所以，从$(F, \gamma)$到$(F', \gamma')$的两个态射若在$I$处的值相同，则它们相等。如果$\mathcal{C}$是局部小的，那么$\mathcal{E}(\mathcal{C})$也是局部小的。
:::

::: proof
$\theta$对$\lambda_Y \colon I \otimes Y \to Y$的自然性给出$\theta_Y \circ F(\lambda_Y) = F'(\lambda_Y) \circ \theta_{I \otimes Y}$。与$\gamma_{I, Y}$复合，并对$X = I$使用@eq:mlch-module-morphism。这就得到@eq:mlch-value。映射$F(\lambda_Y)$和$\gamma_{I, Y}$都是同构，所以$\theta_I$决定$\theta_Y$。于是，从$(F, \gamma) \to (F', \gamma')$中的态射到集合$\mathcal{C}(F(I), F'(I))$的映射$\theta \mapsto \theta_I$是单射。
:::

## 复合是严格的张量积

::: proposition prop:mlch-endofunctors-strict (模自函子构成一个严格幺半范畴)
设$\mathcal{C}$是一个幺半范畴。对模自函子$(F, \gamma)$和$(G, \delta)$，令
$$ (F, \gamma) \otimes (G, \delta) = (F \circ G, \varepsilon) , \qquad \varepsilon_{X, Y} = F(\delta_{X, Y}) \circ \gamma_{G(X), Y} , $$ {#eq:mlch-module-product}
对态射$\theta \colon (F, \gamma) \to (F', \gamma')$和$\kappa \colon (G, \delta) \to (G', \delta')$，令$(\theta \otimes \kappa)_X = F'(\kappa_X) \circ \theta_{G(X)}$。以恒等函子和$\gamma = 1$为单位对象，$\mathcal{E}(\mathcal{C})$是一个严格幺半范畴。
:::

::: proof
*对象的乘积。* 映射$\varepsilon_{X, Y} \colon F(G(X)) \otimes Y \to F(G(X) \otimes Y) \to F(G(X \otimes Y))$是自然同构。$\gamma$对$\delta_{X, Y}$的自然性给出$\gamma_{G(X \otimes Y), Z} \circ (F(\delta_{X, Y}) \otimes 1) = F(\delta_{X, Y} \otimes 1) \circ \gamma_{G(X) \otimes Y, Z}$。所以
$$ \begin{aligned} FG(\alpha) \circ \varepsilon_{X \otimes Y, Z} \circ (\varepsilon_{X, Y} \otimes 1) &= F\bigl( G(\alpha) \circ \delta_{X \otimes Y, Z} \circ (\delta_{X, Y} \otimes 1) \bigr) \circ \gamma_{G(X) \otimes Y, Z} \circ (\gamma_{G(X), Y} \otimes 1) \\ &= F(\delta_{X, Y \otimes Z}) \circ F(\alpha_{G(X), Y, Z}) \circ \gamma_{G(X) \otimes Y, Z} \circ (\gamma_{G(X), Y} \otimes 1) \\ &= F(\delta_{X, Y \otimes Z}) \circ \gamma_{G(X), Y \otimes Z} \circ \alpha_{FG(X), Y, Z} = \varepsilon_{X, Y \otimes Z} \circ \alpha_{FG(X), Y, Z} . \end{aligned} $$
第二步是对$(G, \delta)$使用@eq:mlch-module-pentagon，第三步是对对象$G(X)$、$Y$和$Z$应用关于$(F, \gamma)$的同一条规则。对于单位，由@eq:mlch-module-unit对$G$和$F$成立，得到$FG(\rho_X) \circ F(\delta_{X, I}) \circ \gamma_{G(X), I} = F(\rho_{G(X)}) \circ \gamma_{G(X), I} = \rho_{FG(X)}$。

*态射的乘积。* 变换$\theta \otimes \kappa$是@def:fnt-horizontal的水平复合。它满足@eq:mlch-module-morphism，因为
$$ \begin{aligned} F'(\kappa_{X \otimes Y}) \circ \theta_{G(X \otimes Y)} \circ F(\delta_{X, Y}) \circ \gamma_{G(X), Y} &= F'(\kappa_{X \otimes Y} \circ \delta_{X, Y}) \circ \theta_{G(X) \otimes Y} \circ \gamma_{G(X), Y} \\ &= F'(\delta'_{X, Y}) \circ F'(\kappa_X \otimes 1) \circ \gamma'_{G(X), Y} \circ (\theta_{G(X)} \otimes 1) \\ &= F'(\delta'_{X, Y}) \circ \gamma'_{G'(X), Y} \circ \bigl( (F'(\kappa_X) \circ \theta_{G(X)}) \otimes 1 \bigr) . \end{aligned} $$
各步依次用到$\theta$对$\delta_{X, Y}$的自然性，@eq:mlch-module-morphism对$\kappa$和$\theta$的自然性，以及$\gamma'$对$\kappa_X$的自然性。$\otimes$是一的函子，这是@thm:fnt-interchange的交换律。

*严格性。* 函子的复合是结合的，恒等函子是单位；变换的水平复合也是如此。对于第三对$(H, \zeta)$，构成三重积的两种方式都得到$F(G(\zeta_{X, Y})) \circ F(\delta_{H(X), Y}) \circ \gamma_{GH(X), Y}$。所以$\mathcal{E}(\mathcal{C})$中的乘积严格结合，单位对象是严格的单位。
:::

无论$\mathcal{C}$是什么，范畴$\mathcal{E}(\mathcal{C})$都是严格的。$\mathcal{C}$的结合子并没有丢失，它转移到了对象的数据$\gamma$中。

::: check chk:mlch-cayley
1. 在以$\{0, 1\}$为字母表的字符串幺半群中，哪些映射$f$满足$f(xy) = f(x) y$？
2. 单子范畴的哪条公理在$F = A \otimes -$和$\gamma = \alpha$下变成@eq:mlch-module-pentagon？
3. 设$\mathcal{C}$是严格的，$F = A \otimes -$满足$\gamma = 1$。$A \otimes -$与$B \otimes -$在$\mathcal{E}(\mathcal{C})$中的乘积是什么？
:::
