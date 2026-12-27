---
title: 最大亨金理论
---

计划的第二步为$\mathcal{L}^{+}$的句子重述第4章的林登鲍姆引理。我们需要把句子列成一个列表，需要最大一致性的一阶形式，也需要最大性给出的性质；现在量词有两部分。

## 见证语言的句子是可数的

::: lemma lem:henk-formulas-countable (见证语言是可数的)
设$\mathcal{L}$可数。那么$\mathcal{L}^{+}$可数，$\mathcal{L}^{+}$的句子集合也可数。因此存在一个列表$\sigma_0, \sigma_1, \sigma_2, \dots$，其中出现$\mathcal{L}^{+}$的每个句子。
:::

::: proof
由于$\mathcal{L}$可数，存在从逻辑符号和$\mathcal{L}$的符号到$\mathbb{N}$的单射$e$。按阶段递归定义$\mathcal{L}^{+}$的符号上的映射$e^{+}$。旧符号$s$得到$e^{+}(s) = 2 e(s)$。由$\mathcal{L}_n$的符号组成的串$s_1 \cdots s_k$得到数$\gamma(e^{+}(s_1), \dots, e^{+}(s_k))$，其中$\gamma$是@prop:card-finite-sequences的单射，我们用一个记号表示串$\sigma$的编号$\langle \sigma \rangle$。由$\mathcal{L}_n$的句子$\sigma$得到的见证$c_\sigma$得到$e^{+}(c_\sigma) = 2 \langle \sigma \rangle + 1$。对$n$归纳可知，$e^{+}$在$\mathcal{L}_n$的符号上是单射，因此$\sigma \mapsto \langle \sigma \rangle$在$\mathcal{L}_n$的串上是单射。于是$e^{+}$在$\mathcal{L}_{n + 1}$上是单射，因为偶数与奇数不重叠。所以$e^{+}$在$\mathcal{L}^{+}$上是单射，且$\mathcal{L}^{+}$可数。$\sigma \mapsto \langle \sigma \rangle$在$\mathcal{L}^{+}$的句子上也是单射，因此句子集合可数。它是无限的，因为它包含对每个无穷多个见证$c$的$c = c$。
:::

证明不做任何选择：$\mathcal{L}^{+}$的每个符号的编号都由一个公式给出。这对@sec:henk-consequences很重要，因为那里程序必须列出句子。

## 带见证的最大一致理论

::: definition def:henk-henkin-theory (最大一致理论与亨金理论)
设$T$是语言$\mathcal{L}'$中的理论。若$T$一致，且对$\mathcal{L}'$中每个满足$\sigma \notin T$的句子$\sigma$，理论$T \cup \{\sigma\}$都不一致，则$T$是*最大一致理论*。$\mathcal{L}'$中的理论$T$是**亨金理论**，如果对$\mathcal{L}'$的每个句子$\exists x \, \varphi$，$\mathcal{L}'$中都有一个常量符号$c$满足$T \vdash \exists x \, \varphi \to \varphi[c/x]$。
:::

::: lean def:henk-henkin-theory
:::

对$\mathcal{L}$中的每个理论$T$，$\mathcal{L}^{+}$中的理论$T \cup W$是亨金理论，因为$\mathcal{L}^{+}$的每个句子$\exists x \, \varphi$在$W$中都有它的见证公理。$\mathcal{L}^{+}$中每个更大的理论也是亨金理论。$\mathcal{L}$中的理论$T$通常不是：$\mathcal{L} = \{P\}$中根本没有常量。

::: proposition prop:henk-maximal-properties (最大一致亨金理论的性质)
设$T^{*}$是$\mathcal{L}'$中的最大一致亨金理论。对$\mathcal{L}'$中所有句子$\sigma$和$\tau$，以及$\mathcal{L}'$中每个除$x$外没有其他自由变量的公式$\varphi$：

1. 如果 $T^{*} \vdash \sigma$，那么 $\sigma \in T^{*}$；
2. $\bot \notin T^{*}$;
3. $\sigma$与$\neg \sigma$中恰好有一个在$T^{*}$内；
4. $\sigma \wedge \tau \in T^{*}$当且仅当$\sigma \in T^{*}$且$\tau \in T^{*}$；
5. $\sigma \vee \tau \in T^{*}$当且仅当$\sigma \in T^{*}$或$\tau \in T^{*}$；
6. $\sigma \to \tau \in T^{*}$当且仅当$\sigma \notin T^{*}$或$\tau \in T^{*}$；
7. $\exists x \, \varphi \in T^{*}$当且仅当对某个闭项$t$，$\varphi[t/x] \in T^{*}$；
8. $\forall x \, \varphi \in T^{*}$当且仅当对每个闭项$t$，$\varphi[t/x] \in T^{*}$。
:::

::: proof
第1到第6部分的证明同@prop:psc-maximal-properties，只是用句子代替公式。这些证明用到第3章的规则、切规则以及@prop:psc-consistent-iff中的事实，这些对理论也成立（@sec:fnd-theories）。

7. 设$\exists x \, \varphi \in T^{*}$。由于$T^{*}$是亨金理论，对某个常量$c$有$T^{*} \vdash \exists x \, \varphi \to \varphi[c/x]$，因此${\to}\mathrm{E}$给出$T^{*} \vdash \varphi[c/x]$。由第1部分，$\varphi[c/x] \in T^{*}$，且$c$是闭项。反之，设对某个闭项$t$有$\varphi[t/x] \in T^{*}$。闭项对$x$可代入，所以${\exists}\mathrm{I}$给出$T^{*} \vdash \exists x \, \varphi$，再由第1部分得$\exists x \, \varphi \in T^{*}$。
8. 若$\forall x \, \varphi \in T^{*}$，则利用项$t$的${\forall}\mathrm{E}$给出$T^{*} \vdash \varphi[t/x]$，第1部分适用。反之，假设$\forall x \, \varphi \notin T^{*}$。由第3部分，$\neg \forall x \, \varphi \in T^{*}$。由@prop:fnd-quantifier-negation的第1部分和第1部分，$\exists x \, \neg \varphi \in T^{*}$。由第7部分，对某个闭项$t$有$\neg \varphi[t/x] \in T^{*}$，因为$(\neg \varphi)[t/x] = \neg \varphi[t/x]$。由第3部分，$\varphi[t/x] \notin T^{*}$。
:::

::: lean prop:henk-maximal-properties
:::

第7和第8部分的形式与满足性定义中关于$\exists$和$\forall$的子句相同，只是用闭项代替元素。第7部分从左到右的方向需要见证。第8部分随后由第7部分推出。没有见证，第7部分不成立：在$\mathcal{L} = \{c, P\}$中，理论$\{\exists x \, P(x), \neg P(c)\}$是一致的，并且它有一个最大一致扩张，包含$\exists x \, P(x)$而不含任何句子$P(t)$（@exr:henk-no-witness）。

## 带见证的林登鲍姆引理

::: theorem thm:henk-lindenbaum (亨金理论的林登鲍姆引理)
设$\mathcal{L}$可数，$T$是$\mathcal{L}$中的一致理论。那么存在$\mathcal{L}^{+}$中的最大一致亨金理论$T^{*}$，且$T \cup W \subseteq T^{*}$。
:::

::: proof
由@thm:henk-witness-conservative，$T \cup W$一致。设$\sigma_0, \sigma_1, \dots$是@lem:henk-formulas-countable的列表，并通过递归定义$\mathcal{L}^{+}$中的理论$T_n$：
$$ T_0 = T \cup W, \qquad T_{n + 1} = \begin{cases} T_n \cup \{\sigma_n\} & \text{if } T_n \cup \{\sigma_n\} \text{ is consistent}, \\ T_n & \text{otherwise}. \end{cases} $$
设$T^{*}$是所有$T_n$的并。@thm:psc-lindenbaum的证明逐字表明，$T^{*}$一致且极大。从$T^{*}$到$\bot$的推导只有有限多个未封闭的假设，所以它们都在同一个$T_N$中。而句子$\sigma_n \notin T^{*}$没有在第$n$步加入，所以$T_n \cup \{\sigma_n\} \subseteq T^{*} \cup \{\sigma_n\}$不一致。由于$W \subseteq T^{*}$，理论$T^{*}$是亨金理论。
:::

见证从一开始就全都在，所以递归与第4章的没有变化。@fig:henk-enumeration按这一递归展示了小理论的最初几步。

::: example ex:henk-enumeration (递归的最初几步)
设$\mathcal{L} = \{P\}$，带一元关系符号$P$，并设$T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$。记$a$和$b$为$\exists x \, P(x)$和$\exists x \, \neg P(x)$的见证。由$T \cup W$，${\to}\mathrm{E}$给出$P(a)$和$\neg P(b)$。设$\mathcal{L}^{+}$的句子列表以$a = b$、$P(a)$、$P(b)$、$\forall x \, P(x)$和$\exists x \, (x = a)$开始。

- $a = b$不加入：由$a = b$和$P(a)$，${=}\mathrm{E}$给出$P(b)$，再与$\neg P(b)$一起给出$\bot$。
- $P(a)$加入，因为已有$T_1 \vdash P(a)$。
- $P(b)$不加入，因为$T_2 \vdash \neg P(b)$。
- $\forall x \, P(x)$不加入：用项$b$的${\forall}\mathrm{E}$给出$P(b)$。
- 由${=}\mathrm{I}$和${\exists}\mathrm{I}$加入$\exists x \, (x = a)$。它的见证$d$是$\mathcal{L}_2$的常量，见证公理给出$d = a$。

未被添加的句子仍然会被决定：它们的否定会出现在列表后面，并在那时被添加。在下一节的项模型中，$a$和$d$将指向同一个元素，而$b$则指向另一个元素。
:::

::: figure fig:henk-enumeration {fig=f2-henk-enumeration width=0.95}
@thm:henk-lindenbaum的$T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$的证明前五步。理论始于$T \cup W$。列表中的每一句话要么被添加（填满标记），要么被跳过（空心标记）。其理由在右侧：当理论推导出某句话的否定时，该句话就被跳过。当$\exists x \, (x = a)$出现时，其证词$d$与来自$W$的公理给出$d = a$。
:::

递推是一个定义，而不是一个程序。要判断$T_n \cup \{\sigma_n\}$是否一致，我们必须知道$\bot$不存在任何推导，而对推导的搜索通常无法证明这一点。因此$T^{*}$存在，但一般情况下无法计算它。@sec:henk-consequences将回到这一点。

::: check chk:henk-maximal
1. 设$T^{*}$如@ex:henk-enumeration所述。$\exists x \, \neg (x = a) \in T^{*}$成立吗？给出一个闭合项$t$，使其满足$\neg (t = a) \in T^{*}$。
2. 证明一个极大一致理论包含每个句子 $\sigma \vee \neg \sigma$，其中 $\sigma$ 为句子，且包含 @prop:henk-maximal-properties 的第5部分和第3部分。
3. 在第8部分的证明中，哪个方向使用了$T^{*}$是亨金理论这一性质？
:::
