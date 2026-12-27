---
title: 答案与解法
---

## 自我检测

::: answer chk:ginc-sigma-one
1. 不，它以一个量词$\forall$开头，且该量词是有界的。但它等价于有界公式$\forall x < \bar{5} \, \exists y < \bar{6} \, (x + y = \bar{5})$，因为$y \leq 5$。
2. 是的，这是一个以$\bar{2}$为见证的真$\Sigma_1$句，而$S(\bar{2})$是数词$\bar{3}$。
3. 不。它在$\mathfrak{N}$中是假的，而在$\mathfrak{N} \models \mathsf{Q}$中。Q1甚至能反驳它。
:::

::: answer chk:ginc-definable
1. $5$：一个用于标签$\ell(0)$，其余每个$4$寄存器各一个。
2. 一个停机状态没有下一个配置。为其添加一个析取项会使一个已停机的运行继续进入任意配置，此时$\mathrm{Fin}$就会读取错误的输出。
3. 不。任何$\Sigma_1$集都由@thm:ginc-ce-sigma-one可知是可计算枚举的，而$\overline{K}$不是（@prop:cenum-k-ce）。
:::

::: answer chk:ginc-representability
1. 用两次 Q5 和一次 Q4：$a + S(S(0)) = S(a + S(0)) = S(S(a + 0)) = S(S(a))$。对于$\bar{2} + a$，Q5 的递推必须在$a$上运行，这需要归纳法。
2. 它迫使$\theta(\bar{n}, u, \bar{j})$使$u$成为$\bar{0}, \dots, \bar{j}$之一。这样$\mathsf{Q}$只需检验有限多种情况，而不必面对非标准的$u$。
3. 由$n = 3$应用第2部分，得到$x \preceq \bar{3}$或$\bar{3} \preceq x$。第一种情形下，由第1部分，$x$是$\bar{0}, \dots, \bar{3}$之一。若$x = \bar{3}$，则$\bar{0} + x = \bar{3}$；若$x = \bar{k}$且$k \leq 2$，则由@prop:pa-numerals得$\overline{2 - k} + \bar{k} = \bar{2}$。
:::

::: answer chk:ginc-halting
1. $\omega$一致性；@thm:inc-first的第2部分需要它来排除$T \vdash \neg G_T$。它还允许使用可计算枚举的公理，而不仅是可判定的公理。
2. $T$一致时，不一定如此。平局规则只是让算法对每个$T$都有定义。
3. 是的，该程序$P_{22}$永不终止，因此$22 \notin K$。
:::

::: answer chk:ginc-undecidable
1. 不。由@prop:ginc-q-essentially，它不可判定，但它有可判定的一致扩张，例如一元结构的理论。
2. 没有：$\mathsf{Q}$本质上是不可判定的（@prop:ginc-q-essentially）。
3. 在$\mathbb{Z}$中刻画$\mathbb{N}$的公式要用到平方，而且$\mathfrak{N}$的乘积必须是$\mathbb{Z}$中某个可定义运算的限制。
:::

::: answer chk:ginc-second
1. 按原样二者都不是。它是$\neg \Box \bot$，并且$\mathsf{PA}$证明$\Box \bot$等价于一个$\Sigma_1$句子（@sec:ginc-second）。因此$\mathrm{Con}_T$在$\mathsf{PA}$中等价于一个$\Pi_1$句子。
2. 是。因为$T \vdash \Box H \to H$，所以由@thm:ginc-lob得$T \vdash H$。
3. D1 和 D2 各使用两次。D3 使用一次。
:::

::: answer chk:ginc-tennenbaum
1. 要对所有$n, w \in \mathbb{N}$都有$\bar{n} < N$和$\bar{w} < N$，使得每个标准见证值都小于$N$。
2. $\bar{0}^{\mathfrak{M}}$和$\bar{1}^{\mathfrak{M}}$是固定数，且由 Q4 和 Q5 得$\overline{n + 1}^{\mathfrak{M}} = \bar{n}^{\mathfrak{M}} +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$。
3. 是的：$S^{\mathfrak{M}}(x) = x +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$。
:::

## 练习题

::: solution exr:ginc-is-sigma-one
1. $\Sigma_1$.
2. 不是$\Sigma_1$，因为有界量词$\forall$排在最前面。它等价于有界公式$\forall z < y \, \exists u < S(y) \, (u + z = y)$，因此是$\Sigma_1$公式。
3. 不是$\Sigma_1$；它等价于$\Pi_1$公式$\forall u \, \neg (u \cdot u = x)$。由于当$u \geq 1$时$u \leq u \cdot u$，它也等价于有界公式$\forall u < S(x) \, \neg (u \cdot u = x)$。
4. 它对$\mathfrak{N}$中每个$x$都成立，因此等价于$x = x$，尽管按原样它不是$\Sigma_1$。
:::

::: solution exr:ginc-composite
令$\gamma(x)$为$\exists y < x \, \exists z < x \, (\bar{1} < y \wedge \bar{1} < z \wedge x = y \cdot z)$；若分解$x = yz$满足$y, z > 1$，则$y, z < x$。它是有界的，因此$\Sigma_1$。两个句子都是有界公式，由@prop:pa-delta-zero-absolute判定：$\gamma(\overline{91})$为真，因为$91 = 7 \cdot 13$；$\gamma(\overline{13})$为假，因为$13$是质数。
:::

::: solution exr:ginc-two-plus-two
由 Q5 得$\bar{2} + \bar{2} = \bar{2} + S(\bar{1}) = S(\bar{2} + \bar{1})$，由 Q5 得$= S(S(\bar{2} + 0))$，由 Q4 得$= S(S(\bar{2}))$。最后一项是数词$\bar{4}$。
:::

::: solution exr:ginc-search
$\pi(x, y) = T(x + y) + y$，因此代码$0$到$5$是满足$x + y \leq 2$的配对，而$6$是$(3, 0)$，乘积为$0$。代码$7$是$(2, 1)$，成立。因此`Search`在$z = 7$处找到$(2, 1)$，因为测试`TestSearch`验证了这一点。另一个解$(1, 2)$的代码是$8$。
:::

::: solution exr:ginc-factorial
设$\mathrm{Fact}(x, y)$为
$$ \exists c \, \exists d \, \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \, \exists u < S(c) \, \exists v < S(c) \, (B(c, d, i, u) \wedge B(c, d, S(i), v) \wedge v = u \cdot S(i)) \wedge B(c, d, x, y) \bigr) . $$
它指出$c$和$d$编码了一个序列：该序列从$1$开始，每一步乘以$i + 1$，最后在$x$处得到$y$；这样的序列是$0!, 1!, \dots, x!$。由@thm:inc-beta可知，该序列有编码。边界$S(c)$是正确的，因为$\beta(c, d, i) \leq c$。
:::

::: solution exr:ginc-q-theorems-ce
$\mathsf{Q}$有八条公理，因此由@thm:cenum-theories可知，它的定理集是可枚举的。由@thm:ginc-undecidable的第1部分可知，它们不可判定，因为$\mathfrak{N} \models \mathsf{Q}$。那些被反驳的句子是定理在$\sigma \mapsto \neg \sigma$下的原像，因此也是可枚举的。它们不可判定，因为$\mathsf{Q} \vdash \sigma$当且仅当$\mathsf{Q}$反驳$\neg \sigma$。
:::

::: solution exr:ginc-pi-one
设$S(a) = a$和$S(b) = b$。对$y \in \mathbb{N}$设$a + y = a$和$b + y = b$，对每个$x$设$x + a = b$和$x + b = a$。设$x \cdot 0 = 0$、$a \cdot y = b$和$b \cdot y = a$，对$y \neq 0$、$0 \cdot a = 0 \cdot b = 0$；设$n \cdot a = a$、$n \cdot b = b$，对$n \geq 1$。用Q8定义$<$。在$\mathbb{N}$上的运算就是通常的运算。

Q1至Q3成立，因为$a$和$b$在$S$下不变。对Q5，当$y = a$时，两边都是$b$，因为$S(b) = b$；当$y = b$时，两边都是$a$。对Q7，当$y = a$时：若$x = n \geq 1$，则$n \cdot a + n = a + n = a$；若$x = a$，则$a \cdot a + a = b + a = b = a \cdot a$；若$x = b$，则$b \cdot a + b = a + b = a = b \cdot a$。情形$y = b$和$y \in \mathbb{N}$类似。所以这是$\mathsf{Q}$的一个模型，其中$\bar{0} + a = b \neq a$。
:::

::: solution exr:ginc-presburger-fails
它在@prop:ginc-graph处失效。没有乘法，就没有$\beta$函数，所以加法公式无法描述一整段运行。于是@thm:ginc-ce-sigma-one和@prop:ginc-rosser无从下手。事实上，$(\mathbb{N}, +)$中可定义的每个集合最终都是周期的（@prop:dfn-presburger-periodic）。所以$K$、集合$A$和$B$以及平方数在其中都不可定义。
:::

::: solution exr:ginc-self-inconsistent
如果$T$不一致，那么$\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$，这与@thm:inc-second矛盾，因为$\mathfrak{N} \models \mathsf{PA}$。从$\mathsf{PA}$出发的每个推导也是从$T$出发的推导，而$\mathsf{PA}$证明了关于代码的这一点，所以$\mathsf{PA} \vdash \neg \mathrm{Con}_{\mathsf{PA}} \to \neg \mathrm{Con}_T$。因此$T \vdash \neg \mathrm{Con}_T$。最后，$\mathrm{Con}_{\mathsf{PA}}$为真，所以$\mathfrak{N} \not\models T$。
:::

::: solution exr:ginc-lob-cases
对$\bar{0} = \bar{0}$，是的，因为$T$证明了它。对$\bot$，$\Box \bot \to \bot$是$\mathrm{Con}_T$，而@thm:ginc-lob会推出$T \vdash \bot$。对$\mathrm{Con}_T$，该定理会推出$T \vdash \mathrm{Con}_T$，与@thm:inc-second矛盾。所以只有第一个。
:::

::: solution exr:ginc-graph-sigma-one
如果$f$由$P$计算，那么$\mathrm{Graph}_P$定义它的图（@prop:ginc-graph）。反过来，一个$\Sigma_1$图由@thm:ginc-ce-sigma-one可知是可枚举的。于是$f$可计算：在$x$上，列出这个图，输出第一个满足$(x, y)$中已列出的$y$。如果$f$是处处有定义的可计算函数，那么它的图可判定：计算$f(x)$并与$y$比较。可判定的图是可枚举的，所以$f$可计算。
:::

::: solution exr:ginc-represented-computable
令$\psi$表示$f$。输入$n$时，列出$\mathsf{Q}$的定理（@thm:cenum-theories），直到出现句子$\psi(\bar{n}, \bar{m})$，然后输出$m$。在$m = f(n)$时它会出现。如果它在某个$m \neq f(n)$时出现，那么$\mathsf{Q} \vdash \bar{m} = \overline{f(n)}$，而由@prop:pa-numerals，$\mathsf{Q} \vdash \bar{m} \neq \overline{f(n)}$。这不可能，因为$\mathfrak{N} \models \mathsf{Q}$。
:::

::: solution exr:ginc-productive
这个集合是可枚举的，由@thm:cenum-theories可知，因此它有索引$i$。$T$对每个$e \in K$都证明$\kappa(\bar{e})$，且只证明真句子，所以$W_i \subseteq \overline{K}$。如果$i \in W_i$，那么$\varphi_i(i)$有定义，所以$i \in K$，矛盾。因此$i \notin W_i$，从而$i \notin K$。于是$\neg \kappa(\bar{i})$为真，而$T$不证明它。
:::

::: solution exr:ginc-lob-from-second
设$T' = T + \neg \varphi$。它是一致的，因为$T \nvdash \varphi$，并且它的公理可判定。由假设，$T' \vdash \neg \Box \varphi$，因为$T' \vdash \neg \varphi$。由形式化的演绎定理，$T' \vdash \mathrm{Con}_{T'}$。这与$T'$的@thm:inc-second矛盾。
:::

::: solution exr:ginc-godel1931
取$\mathrm{Prf}_T$如@prop:ginc-derivability中那样，令$\theta(x, y, w)$是@thm:ginc-representability的证明为它构造的有界公式，输出为$\bar{1}$。则$\Box G$蕴含$\Sigma_1$句子$\sigma = \exists x \, \exists w \, \theta(x, \overline{\ulcorner G \urcorner}, w)$，它是$\psi$的第一个合取项。如果$\sigma$为真，那么某个$x$编码$G$的一个推导。现在令$T \vdash \neg G$。那么$T \vdash \Box G$，所以$T \vdash \sigma$，由假设$\sigma$为真。因此$T \vdash G$，而$T$不一致，所以它证明假的$\Sigma_1$句子$\bar{0} = \bar{1}$。

针对这个证明所用的句子，假设更弱。设$T$是$\omega$一致的，并设$T$证明了一个假句子$\exists x \, \exists w \, \theta(x, w)$，其中$\theta$是有界的。用$x \sqsubseteq v$表示$\exists u \, (x + u = v)$，并设$\varphi(v) = \exists x \, \exists w \, (x \sqsubseteq v \wedge w \preceq v \wedge \theta(x, w))$。那么$T \vdash \exists v \, \varphi(v)$，其中$v = x + w$。如同@lem:ginc-order中那样，$\mathsf{Q}$证明了$x \sqsubseteq \bar{n}$和$w \preceq \bar{n}$使得$x$和$w$成为数字$\bar{j}, \bar{k}$，其中$j, k \leq n$。每个$\theta(\bar{j}, \bar{k})$都是假的且有界，所以对每个$n$都有$\mathsf{Q} \vdash \neg \varphi(\bar{n})$，而$T$不是$\omega$一致的。

对$T = \mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$——由@exr:ginc-self-inconsistent可知它一致——设$\theta(w)$说$w$编码$\bot$从$\mathsf{PA}$的一个推导。那么$T \vdash \exists w \, \theta(w)$。由于$\mathsf{PA}$一致，每个$\theta(\bar{n})$都为假，且$T \vdash \neg \theta(\bar{n})$。
:::

::: solution exr:ginc-tennenbaum1959
设$q_0, q_1, \dots$可计算地、不重复地列出$\mathbb{Q}$，并设$\zeta(z)$在$z \geq 0$时为$2z$，在$z < 0$时为$-2z - 1$。数字$2n$表示标准的$n$，而$2 \pi(i, \zeta(z)) + 1$表示$\mathbb{Z}$在$q_i$处的副本中的元素$z$。按$n$给偶数排序，并把它们排在奇数下面。当$q_i < q_{i'}$时，或当$i = i'$且$z < z'$时，把$(i, z)$排在$(i', z')$下面。每次比较解码两个数并比较有理数，所以这个顺序是可计算的。它的类型是$\mathbb{N}$后接$\mathbb{Q}$个$\mathbb{Z}$。
:::

::: solution exr:ginc-compute
1. 这些公式分别有$76$个、共$115$个和$78$个原子$B$，而这三个都是$\Sigma_1$。
2. 在$(2, 1)$上，运行分别用$t = 11$、$21$和$8$步。数字$d$分别有$81$、$222$和$55$位，数字$c$分别有$4891$、$29518$和$2505$位。
3. 所有检验都通过，正如`TestFormula`所确认的那样。
:::

::: solution exr:ginc-lean-beta
```lean
example : Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7 := by
  have := Nat.beta_unbeta_coe [2, 7, 1] ⟨1, by decide⟩
  simpa using this
```

`Nat.unbeta`执行@alg:ginc-witness的第2步：它找出一个列表的编码。Mathlib把配对$(c, d)$打包成一个数。
:::
