---
title: 答案与解法
---

## 自我检查

::: answer chk:fnd-forall
1. 假设$[\forall x \, P(x)]^1$。用项$f(c)$对${\forall}\mathrm{E}$得到$P(f(c))$，${\to}\mathrm{I}^1$即得结论。项$f(c)$不含变量，因此是可代入的。
2. 是的，这是从$\forall x \, R(x, x)$出发的一个推导。对项$y$使用${\forall}\mathrm{E}$，而$y$在未闭合的假设中不自由，因此可以对$y$使用${\forall}\mathrm{I}$。
3. 项$y$在$\exists y \, R(x, y)$中不能替代$x$。在$\mathbb{N}$中，将$R$读作$<$，该假设为真，而$\exists y \, (y < y)$为假。
:::

::: answer chk:fnd-exists
1. 对于$\exists x \, R(x, c)$：$\varphi = R(x, c)$，项为$t = c$。对于$\exists x \, R(x, x)$：$\varphi = R(x, x)$，项为$t = c$。两者中都有$\varphi[c/x] = R(c, c)$。
2. 对假设$[\forall y \, R(x, y)]^1$使用${\exists}\mathrm{E}$。用项$x$对${\forall}\mathrm{E}$得到$R(x, x)$，再对$\varphi = R(x, x)$、$t = x$使用${\exists}\mathrm{I}$得到$\exists x \, R(x, x)$。其中$x$是约束变量，该子推导没有其他未闭合的假设。
3. 不行。${\exists}\mathrm{E}$要消去的假设是$\varphi$本身，这里是$P(x) \wedge Q(x)$，而不是$P(z) \wedge Q(z)$。要使用$z$，先用@prop:fnd-renaming推出$\exists z \, (P(z) \wedge Q(z))$。
:::

::: answer chk:fnd-equality
1. ${=}\mathrm{I}$给出$f(f(x)) = f(f(x))$。对$x = y$和公式$f(f(x)) = f(f(z))$使用${=}\mathrm{E}$，并附上标记$z$，得到$f(f(x)) = f(f(y))$。对于第二个结论，@prop:fnd-equality-derived的第2部分给出$t = v$，第1部分给出$v = t$。
2. 取标记$z$：$R(x, z)$给出$R(x, y)$，$R(z, z)$给出$R(y, y)$。公式$R(z, x)$给出的是$R(y, x)$。
3. ${=}\mathrm{I}$给出$x = x$。对$\varphi = (x = y)$使用${\exists}\mathrm{I}$，将$y$的项取为$x$，得到$\exists y \, (x = y)$；再对$x$使用${\forall}\mathrm{I}$即得结论，期间没有未闭合的假设。
:::

::: answer chk:fnd-practice
1. 对项$x$使用两次${\forall}\mathrm{E}$得到$R(x, x)$，${\forall}\mathrm{I}$得到$\forall x \, R(x, x)$。对于第二个结论，用$[R(x, x)]^1$实施${\exists}\mathrm{E}$：对$\varphi = R(x, y)$使用${\exists}\mathrm{I}$，将$y$的项取为$x$，得到$\exists y \, R(x, y)$；再用项$x$实施${\exists}\mathrm{I}$，得到$\exists x \, \exists y \, R(x, y)$。
2. $\mathrm{RAA}^1$位于${\forall}\mathrm{I}$上方，并消去$\neg \varphi$。因此在${\forall}\mathrm{I}$的前提中，$\neg \varphi$没有未闭合，那里唯一的未闭合假设是$\neg \exists x \, \neg \varphi$，其中$x$是约束变量。
3. 新公理经一步${\forall}\mathrm{E}$得到$y \cdot e = y$，而步骤${\wedge}\mathrm{E}$被消去。其余部分相同。
:::

::: answer chk:fnd-soundness
1. 最后一步：归纳假设在见证元$a$下给出$P(x)$在$s(x \mid a)$中成立；由于$x$在$P(x)$中自由出现，相干引理不能将其转移到$s$。取$P = \{0\}$和$s(x) = 1$时，假设$\exists x \, P(x)$成立，而$P(x)$不成立。
2. 论域为$\{0, 1\}$，$P = \{0\}$且$s(x) = 1$。
3. 替换引理要求所代换的项是可代入的。若不满足该条件，@sec:fnd-equality中的例子会给出真前提和假结论$\forall y \, P(y)$。
:::

::: answer chk:fnd-theories
1. 对$\exists x \, \neg P(x)$的假设$[\neg P(x)]^1$使用${\exists}\mathrm{E}$：${\forall}\mathrm{E}$给出$P(x)$，${\to}\mathrm{E}$给出$\bot$。然后${\exists}\mathrm{E}^1$得到$\bot$，其中$x$不是自由变量。
2. 它是一致的，因为每个有两个元素的结构都是它的模型（@cor:fnd-consistent-if-model）。它推不出$\forall x \, \forall y \, (x = y)$，因为该句子在同一个模型中为假。
3. 若 $T \vdash \sigma$，则 ${\to}\mathrm{E}$ 与 $\neg \sigma$ 推出 $T \cup \{\neg \sigma\} \vdash \bot$。反之，$\neg \sigma$ 这个句子的 @thm:fnd-deduction 推出 $T \vdash \neg \sigma \to \bot$，且 RAA 推出 $T \vdash \sigma$。
:::

::: answer chk:fnd-checking
1. `(allI {∀y ∃x R(x, y)} (exE 1 {∃x R(x, y)} (hyp 0 {∃x ∀y R(x, y)}) (exI {∃x R(x, y)} (allE {R(x, y)} (hyp 1 {∀y R(x, y)})))))`
2. 在根节点处、访问叶子之前：`nd: exE on x breaks the eigenvariable condition: x is free in the conclusion P(x)`。
3. 对于$P(x)$和$P(y)$，项为$y$。对于$R(x, x)$和$R(c, y)$，没有项：$x$的两处分别需要$c$和$y$。
:::

## 练习题

::: solution exr:fnd-derive-basic
1. 由该假设，对项$x$使用${\forall}\mathrm{E}$，再与${\wedge}\mathrm{E}$，得到$P(x)$，${\forall}\mathrm{I}$得到$\forall x \, P(x)$；对$Q$同理，${\wedge}\mathrm{I}$把它们合并。未闭合的假设是一个句子。
2. ${\wedge}\mathrm{E}$和${\forall}\mathrm{E}$得到$P(x)$和$Q(x)$，${\wedge}\mathrm{I}$得到$P(x) \wedge Q(x)$；由于该假设是句子，${\forall}\mathrm{I}$可以使用。
3. 对假设使用${\vee}\mathrm{E}$。第一种情形：对假设$[P(x)]^2$使用${\exists}\mathrm{E}$：${\vee}\mathrm{I}$给出$P(x) \vee Q(x)$，再对项$x$使用${\exists}\mathrm{I}$得到$\exists x \, (P(x) \vee Q(x))$，其中$x$是约束变量。第二种情形相同。
4. 假设$[\exists x \, P(x)]^1$，对假设$[P(x)]^2$使用${\exists}\mathrm{E}$：${\forall}\mathrm{E}$给出$P(x) \to Q(c)$，${\to}\mathrm{E}$给出$Q(c)$。变量$x$在$Q(c)$中以及在另一个未闭合假设$\forall x \, (P(x) \to Q(c))$中都不是自由变量。然后${\to}\mathrm{I}^1$。
:::

::: solution exr:fnd-find-fault
1. 项$y$在$\exists y \, R(x, y)$中不能替代$x$。反模型：$\mathbb{N}$，其中将$R$读作$<$。
2. 第一个${\forall}\mathrm{I}$：$x = c$是开放的，$x$在其中是自由的。结论是一个句子；它在$\{0, 1\}$中于$c = 0$为假，在$x = 0$处。
3. 第一种情形中的步骤${\forall}\mathrm{I}$：$P(x)$在那里是未闭合的。反模型：$\{0, 1\}$，其中$P = \{0\}$且$Q = \{1\}$。
:::

::: solution exr:fnd-exists-forall
${=}\mathrm{I}$给出$x = x$，对项$x$使用${\exists}\mathrm{I}$得到$\exists x \, (x = x)$。对于第二个结论，对项$z$使用两次${\forall}\mathrm{E}$得到$R(z, z)$。对$\varphi = R(y, z)$使用${\exists}\mathrm{I}$，将$y$的项取为$z$，得到$\exists y \, R(y, z)$；再对$\varphi = \exists y \, R(y, x)$使用${\exists}\mathrm{I}$，将$x$的项取为$z$，即得结论。这里$y$不能作为第一个项，因为它在$\forall y \, R(x, y)$中不能替代$x$。在两个结论中，步骤${\exists}\mathrm{I}$都把变量当作元素使用。在空论域中，每个$\exists$句子为假，每个$\forall$句子为真。
:::

::: solution exr:fnd-equality-basic
1. 对项$f(c)$和$c$使用${\forall}\mathrm{E}$得到$f(f(c)) = f(c)$和$f(c) = c$。对$f(c) = c$和$\varphi = (f(f(c)) = x)$使用${=}\mathrm{E}$得到$f(f(c)) = c$。
2. ${\forall}\mathrm{E}$配合项$c$及${\to}\mathrm{E}$配合$P(c)$推出$c = e$。无需使用${=}\mathrm{E}$的任何步骤。
3. 假设$[x = y]^1$；@prop:fnd-equality-derived的第1部分给出$y = x$，其中$\varphi = (z = x)$。接着对$y$和$x$分别使用${\to}\mathrm{I}^1$和${\forall}\mathrm{I}$，没有未关闭的假设。
:::

::: solution exr:fnd-negation-laws
第2部分：假设$[\forall x \, \varphi]^1$，并对$\exists x \, \neg \varphi$使用${\exists}\mathrm{E}$，配合$[\neg \varphi]^2$；${\forall}\mathrm{E}$给出$\varphi$，${\to}\mathrm{E}$给出$\bot$。然后由${\to}\mathrm{I}^1$得证。第4部分：假设$[\exists x \, \varphi]^1$，配合$[\varphi]^2$使用${\exists}\mathrm{E}$；${\forall}\mathrm{E}$给出$\neg \varphi$，${\to}\mathrm{E}$给出$\bot$，然后由${\to}\mathrm{I}^1$得证。两种情况中，$\bot$没有自由变量，另一个未关闭的假设是一个以$x$为约束变量的公式。$\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$是第2部分交换假设后的形式。对于最后一个断言，对$[\neg \varphi]^1$使用归谬法，按@prop:fnd-quantifier-negation的第1部分从$\neg \exists x \, \neg \varphi$得到$\varphi$，再由${\forall}\mathrm{I}$得证。
:::

::: solution exr:fnd-exists-monotone
假设$[\forall x \, (\varphi \to \psi)]^1$和$[\forall x \, \varphi]^2$；${\forall}\mathrm{E}$用两次，${\to}\mathrm{E}$给出$\psi$，${\forall}\mathrm{I}$给出$\forall x \, \psi$，因为$x$在两个假设中都是约束变量；然后由${\to}\mathrm{I}^2$和${\to}\mathrm{I}^1$得证。对于第二个断言，假设$[\forall x \, (\varphi \to \psi)]^1$和$[\exists x \, \varphi]^2$，并对$[\varphi]^3$使用${\exists}\mathrm{E}$：由${\forall}\mathrm{E}$、${\to}\mathrm{E}$和${\exists}\mathrm{I}$得到$\exists x \, \psi$，其中以及假设1中，$x$都是约束变量。反模型：$\{0, 1\}$，其中$P = \{0, 1\}$，$Q = \{0\}$。则$\exists x \, Q(x)$为真，所以前提成立，而$P(1) \to Q(1)$不成立。
:::

::: solution exr:fnd-equality-rules
1. 在假设$[\varphi[t/x]]^1$下，${=}\mathrm{E}$给出$\varphi[u/x]$，并由${\to}\mathrm{I}^1$得证。反向，@prop:fnd-equality-derived的第1部分给出$u = t$，而${=}\mathrm{E}$同样适用。然后${\wedge}\mathrm{I}$。
2. ${\exists}\mathrm{E}$配合$[\forall y \, (y = x)]^1$。${\forall}\mathrm{E}$配合项$u$和$v$给出$u = x$和$v = x$，@prop:fnd-equality-derived给出$u = v$。${\forall}\mathrm{I}$可用于$v$和$u$，因为这两项在假设中都不是自由的，并给出$\forall u \, \forall v \, (u = v)$，其中$x$不是自由的。在${\exists}\mathrm{E}^1$之后，重命名（@prop:fnd-renaming，两次）给出$\forall x \, \forall y \, (x = y)$。若在${\exists}\mathrm{E}$内部对$x$使用${\forall}\mathrm{I}$，就会破坏条件。
3. ${\forall}\mathrm{E}$配合项$c$和$e$给出$f(c) = f(e) \to c = e$，然后${\to}\mathrm{E}$。
:::

::: solution exr:fnd-countermodel
1. $\mathbb{N}$，其中$R(x, y)$读作$x > y$：每个$y$都有$y + 1 > y$，且没有$x$有$x > x$。
2. $\{0, 1\}$，其中$P = \{0\}$，$Q = \{1\}$。
3. $\{0, 1\}$，其中$P = \{0\}$。
4. $\mathbb{N}$，其中$f(0) = 0$和$f(n) = n - 1$适用于$n \geq 1$：每个$x$都是$f(x + 1)$，且有$f(0) = f(1)$和$0 \neq 1$。在有限论域中，到论域上的满射都是一一的，所以反模型必须是无限的。
:::

::: solution exr:fnd-inverse-unique
假设$[y \cdot x = e \wedge x \cdot z = e]^1$。G2和${\forall}\mathrm{E}$给出$y \cdot e = y$和$e \cdot z = z$，G1给出$(y \cdot x) \cdot z = y \cdot (x \cdot z)$。用标记$w$，${=}\mathrm{E}$的步骤是：$x \cdot z = e$在$(y \cdot x) \cdot z = y \cdot w$中，得到$(y \cdot x) \cdot z = y \cdot e$；$y \cdot x = e$在$w \cdot z = y \cdot e$中，得到$e \cdot z = y \cdot e$；$y \cdot e = y$在$e \cdot z = w$中，得到$e \cdot z = y$；$e \cdot z = z$在$w = y$中，得到$z = y$。对称性给出$y = z$。然后${\to}\mathrm{I}^1$，${\forall}\mathrm{I}$用三次；未关闭的假设G1和G2是句子。未使用G3。
:::

::: solution exr:fnd-prenex-derive
1. 从左到右：${\wedge}\mathrm{E}$，${\forall}\mathrm{E}$，${\wedge}\mathrm{I}$和${\forall}\mathrm{I}$，这是允许的，因为假设中没有自由的$x$。从右到左：${\forall}\mathrm{E}$和${\wedge}\mathrm{E}$给出$\varphi$和$\psi$，然后对$\varphi$使用${\forall}\mathrm{I}$。没有用归谬法。
2. 从左到右：假设$[\varphi]^1$，${\exists}\mathrm{I}$和${\to}\mathrm{E}$给出$\psi$，然后${\to}\mathrm{I}^1$，最后${\forall}\mathrm{I}$，因为$x$在$\exists x \, \varphi \to \psi$中不是自由的。从右到左是@exr:fnd-derive-basic一般形式下的第4部分。没有用归谬法。
3. 从左到右需要归谬法。对$\psi$用排中律。若$\psi$，则$\exists x \, \varphi$，再对$[\varphi]$使用${\exists}\mathrm{E}$，配合${\to}\mathrm{I}$且无需释放假设，得到$\psi \to \varphi$，然后${\exists}\mathrm{I}$。若$\neg \psi$，则$[\psi]$给出$\bot$和$\varphi$，于是$\psi \to \varphi$，并配合项$x$使用${\exists}\mathrm{I}$，这里用到了论域非空。从右到左：对$[\psi \to \varphi]$使用${\exists}\mathrm{E}$，然后与$[\psi]$、${\to}\mathrm{E}$和${\exists}\mathrm{I}$一起使用。没有用归谬法。

这些是@lem:fol-prenex-rules作为推演时的步骤。
:::

::: solution exr:fnd-compute
第3部分是`(allI {∀x ¬P(x)} (impI 1 {¬P(x)} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)})))))`；另外两部分在包的测试文件里。函数$q$是递归定义的：$q(D)$是各前提的最大$q$，再在`allI`或`exE`的步骤上加$1$。其值为$1$，$2$和$1$。若要破坏条件，删去第3部分中的步骤`impI`：在`(allI {∀x ⊥} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)}))))`中，叶$P(x)$未关闭，检查器报告`nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)`。
:::

::: solution exr:fnd-soundness-rules
1. 可靠。若$\mathfrak{A} \models \forall x \, \varphi [s]$和$a \in A$，则$\mathfrak{A} \models \varphi [s(x \mid a)]$；由@thm:fol-substitution配合项$y$和赋值$s(y \mid a)$，而该赋值与$s(x \mid a)$在$\varphi$的自由变量上一致，得到$\mathfrak{A} \models \varphi[y/x] [s(y \mid a)]$。
2. 可靠。${\exists}\mathrm{E}$情形的证明用见证$a$和赋值$s(y \mid a)$，而@thm:fol-substitution把$\varphi [s(x \mid a)]$变成$\varphi[y/x] [s(y \mid a)]$，因为$y$在$\exists x \, \varphi$中不是自由的。
3. 不可靠：@ex:fnd-exists-faulty。
:::

::: solution exr:fnd-deduction-free
1. $\{P(x)\}^{\forall} = \{\forall x \, P(x)\}$能推出自身。空集以自身作为$\varnothing^{\forall}$，且$P(x) \to \forall x \, P(x)$在$\{0, 1\}$中，配合$P = \{0\}$和$s(x) = 0$时不成立，所以它没有推演。
2. 句子的闭包就是该句子本身，所以$(\Gamma \cup \{\sigma\})^{\forall} = \Gamma^{\forall} \cup \{\sigma\}$，且@thm:fnd-deduction适用。
3. 在所有赋值下满足$\gamma$的结构也满足其闭包。所以它是$\Gamma^{\forall}$的模型，且@thm:fnd-soundness在每个赋值下给出$\varphi$。
:::

::: solution exr:fnd-renaming
1. ${\forall}\mathrm{E}$配合项$y$给出$\varphi[y/x]$，这是可代入的，因为$y$不出现在$\varphi$中；再由${\forall}\mathrm{I}$对$y$使用，得到$\forall y \, \varphi[y/x]$；$y$在$\forall x \, \varphi$中不是自由的。反向：${\forall}\mathrm{E}$配合项$x$给出$\varphi[y/x][x/y] = \varphi$，再对$x$使用${\forall}\mathrm{I}$。$\exists$方面，对$x$使用${\exists}\mathrm{E}$（配合$[\varphi]$），以及配合项$x$使用${\exists}\mathrm{I}$；反向，对$y$使用${\exists}\mathrm{E}$（配合$[\varphi[y/x]]$），以及配合项$y$使用${\exists}\mathrm{I}$。
2. 由$\vdash \varphi \to \psi$和假设$\forall x \, \varphi$，${\forall}\mathrm{E}$、${\to}\mathrm{E}$和${\forall}\mathrm{I}$给出$\forall x \, \psi$。$\exists$方面，使用${\exists}\mathrm{E}$和${\exists}\mathrm{I}$。$\varphi \to \psi$的推演没有未关闭的假设，所以没有条件失效。
3. 对$\varphi$作归纳：联结词情形用命题替换，量词情形用第1部分和第2部分。
:::

::: solution exr:fnd-drinker-intuitionistic
在$w_0$处唯一的元素是$a$，所以$w_0$强迫饮者公式，当且仅当它强迫$D(a) \to \forall y \, D(y)$。它强迫$D(a)$，但不强迫$\forall y \, D(y)$，因为$b$在$w_1$的论域中，而$D(b)$在那里不是事实。所以$w_0$不强迫该公式，根据Kripke模型的可靠性定理，它没有直觉主义推演。双重否定在$w_0$处被强迫：$w_1$强迫$D(b) \to \forall y \, D(y)$，因为$w_1$之上没有世界强迫$D(b)$。所以$w_0$之上的每个世界之上都有一个世界强迫饮者公式，且没有世界强迫它的否定。
:::

::: solution exr:fnd-hilbert
1. H1到H3如第3章所述。Q1由${\forall}\mathrm{E}$和${\to}\mathrm{I}$得出。Q2：假设$\forall x \, (\psi \to \varphi)$和$\psi$；${\forall}\mathrm{E}$和${\to}\mathrm{E}$给出$\varphi$，而${\forall}\mathrm{I}$是允许的，因为$x$在两个假设中都不是自由的。E1由${=}\mathrm{I}$得出，E2由${=}\mathrm{E}$配合$\varphi$和标记$z$得出。
2. 对Hilbert推演作归纳，假言推理用${\to}\mathrm{E}$，概括用${\forall}\mathrm{I}$，后者没有未关闭的假设需要释放。
3. 一般化从$P(x)$推出$\forall x \, P(x)$。在自然演绎中，@cor:fnd-countermodel连同$P = \{0\}$（在$\{0, 1\}$中）和$s(x) = 0$成立。
4. 对推导进行归纳，如同@thm:pnd-deduction。在从$\varphi$一般化到$\forall x \, \varphi$的步骤中，归纳假设给出$\sigma \to \varphi$，一般化得到$\forall x \, (\sigma \to \varphi)$，而 Q2 适用，因为$x$在$\sigma$中不是自由的，从而得到$\sigma \to \forall x \, \varphi$。
:::

::: solution exr:fnd-gentzen
1. 从$\varphi$到$\forall x \, \varphi[x/a]$的变式中的一步，在$a$上变成${\forall}\mathrm{I}$，得到$\forall a \, \varphi$，接着对@prop:fnd-renaming重命名；对$a$的条件相同。变式中${\exists}\mathrm{E}$的一步，变成把$\exists x \, \varphi[x/a]$重命名为$\exists a \, \varphi$，并对$a$应用我们的${\exists}\mathrm{E}$。
2. 把每个约束出现改名为列表$x, y, \dots$中未在别处出现的变量，把每个自由变量改名为列表$a, b, \dots$中的变量。然后在量词规则需要的地方加上重命名步骤。我们的规则条件能推出变式的条件，因为重命名保持“在开放假设中自由”。
3. 在交换推导中，公式依次为$\exists x \, \forall y \, \varphi$、$\forall y \, \varphi$、$\varphi$、$\exists x \, \varphi$和$\forall y \, \exists x \, \varphi$，每一个都是假设或结论的子公式。饮者推导中包含$\forall y \, D(y) \vee \neg \forall y \, D(y)$和$\neg \exists y \, \neg D(y)$，它们不是$\exists x \, (D(x) \to \forall y \, D(y))$的子公式的实例。
:::

::: solution exr:fnd-vandalen
对$\varphi$归纳，同时对所有$t$和$u$成立。原子情形就是该规则。对于$\varphi = \neg \chi$，由$t = u$和$\neg \chi[t/x]$假设$\chi[u/x]$，用$u = t$由归纳假设得到$\chi[t/x]$（由对称性，如@prop:fnd-equality-derived那样使用${=}\mathrm{E}_{\mathrm{at}}$），并得到$\bot$。其他联结词类似。对于$\varphi = \forall y \, \chi$，当$y$不在$t$或$u$中时（重命名允许这样做），${\forall}\mathrm{E}$取项$y$给出$\chi[t/x]$，归纳假设给出$\chi[u/x]$。于是允许对$y$应用${\forall}\mathrm{I}$，因为$y$在$t = u$和$\forall y \, \chi[t/x]$中都不自由。情形$\exists$对$y$和${\exists}\mathrm{I}$应用${\exists}\mathrm{E}$。
:::
