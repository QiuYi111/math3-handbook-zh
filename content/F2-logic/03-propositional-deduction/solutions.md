---
title: 答案与解法
---

## 自测

::: answer chk:pnd-why
1. $2^{30}$行，多于$10^9$。理由：如果合取式为真，那么它的每一部分都为真，而$p_1$就是其中一部分。
2. 只有$p \to q$属于L。其余两个是关于公式的元语言断言。
3. 性质3不成立：系统从无前提推出$\bot$，而$\bot$不是$\emptyset$的推论。性质1、2和4可以成立，例如对于只有一条规则“从无前提推出任意公式”的系统。
:::

::: answer chk:pnd-trees
1. 可以，由@def:pnd-derivation的第1步可得。它表明$p \vdash p$成立，且对每个包含$p$的$\Gamma$都有$\Gamma \vdash p$。
2. 它表明，对每个包含$p$和$q$的$\Gamma$，都有$\Gamma \vdash p \wedge q$成立。
3. 不能。规则${\to}\mathrm{I}^1$消去$p$，但其前提中有开对$(q, 1)$且$q \neq p$，所以第2步的条件不满足。
:::

::: answer chk:pnd-and-implies
1. 假设$[\varphi]^1$和$[\psi]^2$。${\wedge}\mathrm{I}$给出$\varphi \wedge \psi$，再与$(\varphi \wedge \psi) \to \chi$一起由${\to}\mathrm{E}$给出$\chi$。然后${\to}\mathrm{I}^2$给出$\psi \to \chi$，${\to}\mathrm{I}^1$给出$\varphi \to (\psi \to \chi)$。
2. 由$[\varphi \wedge \psi]^1$，${\wedge}\mathrm{E}$给出$\varphi$，${\to}\mathrm{I}^1$给出第一个公式。由两片叶子$[\varphi]^1$，${\wedge}\mathrm{I}$给出$\varphi \wedge \varphi$，${\to}\mathrm{I}^1$同时消去这两片叶子。
3. ${\wedge}\mathrm{E}$（两种形式），大前提为$\varphi \wedge \psi$；${\to}\mathrm{E}$，大前提为$\varphi \to \psi$（小前提为$\varphi$）；${\vee}\mathrm{E}$，大前提为$\varphi \vee \psi$；以及${\bot}\mathrm{E}$，大前提为$\bot$。RAA 位于$\bot$行，但它并非如此。
:::

::: answer chk:pnd-or-negation
1. 假设$[\neg (p \vee q)]^1$。以$p$为起点，${\vee}\mathrm{I}$给出$p \vee q$，${\to}\mathrm{E}$给出$\bot$。然后${\to}\mathrm{I}^1$给出$\neg \neg (p \vee q)$。
2. 在$\varphi \vee \psi$上使用${\vee}\mathrm{E}^{1, 2}$。在情况$[\varphi]^1$中，${\to}\mathrm{E}$与$\neg \varphi$相乘得到$\bot$，而${\bot}\mathrm{E}$得到$\psi$。情况$[\psi]^2$是叶$\psi$。规则${\bot}\mathrm{E}$处理情况$\varphi$。
3. 可以。第2步的条件是对每个前提单独检查的：标签1在第一种情形中消去$\varphi$，在第二种情形中消去$\psi$。
:::

::: answer chk:pnd-classical
1. 假设$[\neg \neg \neg \varphi]^1$和$[\varphi]^2$。由$[\neg \varphi]^3$和$\varphi$得到$\bot$，再由${\to}\mathrm{I}^3$得到$\neg \neg \varphi$。用$\neg \neg \neg \varphi$作用于${\to}\mathrm{E}$得到$\bot$。然后${\to}\mathrm{I}^2$给出$\neg \varphi$，${\to}\mathrm{I}^1$给出该公式。
2. 假设$[\neg \psi]^1$和$[\neg \varphi]^2$。${\to}\mathrm{E}$与$\neg \varphi \to \psi$结合得到$\psi$，与$\neg \psi$结合则得到$\bot$。$\mathrm{RAA}^2$得到$\varphi$，${\to}\mathrm{I}^1$得到$\neg \psi \to \varphi$。步骤$\mathrm{RAA}^2$需要运用反证法；步骤${\to}\mathrm{I}^2$替代之，则仅能得到$\neg \neg \varphi$。
3. 是的。根据@def:pnd-intuitionistic，只少了RAA；而${\bot}\mathrm{E}$是直觉主义逻辑的九条规则之一。
:::

::: answer chk:pnd-derived-rules
1. $$ \dfrac{\dfrac{\neg \psi \quad \dfrac{\varphi \to \psi \quad [\varphi]^1}{\psi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 $$
2. 把@prop:pnd-move-assumption从左到右的方向用两次：由$\varphi, \psi \vdash \varphi \wedge \psi$得到$\varphi \vdash \psi \to \varphi \wedge \psi$，再由它得到$\vdash \varphi \to (\psi \to \varphi \wedge \psi)$。
3. 不成立。令$\Gamma = \{p_1, p_2, \dots\}$，且$\varphi = p_1 \wedge \dots \wedge p_{11}$。用${\wedge}\mathrm{I}$走十步得到$\Gamma \vdash \varphi$。任一有十个公式的子集$\Gamma_0$都会漏掉某个$p_i$且$i \leq 11$。使$p_i$为假、其余变元为真的赋值满足$\Gamma_0$但不满足$\varphi$，所以由第四章的可靠性定理有$\Gamma_0 \nvdash \varphi$。
:::

::: answer chk:pnd-hilbert
1. 取H1，及$\varphi = p \to q$和$\psi = r$。
2. 由$\varphi \to \psi$、$\psi \to \chi$和$\varphi$，第$\varphi$、$\varphi \to \psi$、$\psi$、$\psi \to \chi$、$\chi$行构成一个希尔伯特推导，其中对第3行和第5行用了假言推理。@thm:pnd-deduction把$\varphi$移到右边。
3. 不行。在证明@thm:pnd-hilbert-equivalent时，由H1、H2和假言推理构成的希尔伯特推导会转成一个用@ex:pnd-h1、@ex:pnd-h2和${\to}\mathrm{E}$而不含RAA的自然演绎推导。于是$\vdash_{\mathrm{i}} \neg \neg p \to p$会成立，而@sec:pnd-classical指出这是错误的。
:::

::: answer chk:pnd-checking
1. 如`(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))`所示，即@sec:pnd-checking中的文本。
2. 一处错误：假设$q$带有标签1，这会消去$p$。
3. 不对。第3行位于第2、3行打开的框内，而该框在第4行打开新框之前就已关闭。第5行位于该框之外，而一行只能引用本框或其外层框中的行。
:::

## 练习题

::: solution exr:pnd-derive-basic
1. 由$[p \wedge q]^1$，${\wedge}\mathrm{E}$给出$p$，${\vee}\mathrm{I}$给出$p \vee q$，${\to}\mathrm{I}^1$给出该公式。
2. 假设$[q]^1$和$[p]^2$。${\to}\mathrm{E}$在$p \to (q \to r)$和$p$上得到$q \to r$，且结合$q$可得$r$。然后${\to}\mathrm{I}^2$得到$p \to r$，而${\to}\mathrm{I}^1$得到$q \to (p \to r)$。
3. 假设$[p \to q]^1$、$[q \to r]^2$和$[p]^3$。连用两次${\to}\mathrm{E}$先给出$q$，再给出$r$。接着${\to}\mathrm{I}^3$、${\to}\mathrm{I}^2$和${\to}\mathrm{I}^1$给出该公式。
4. ${\vee}\mathrm{E}^{1, 2}$的大前提为$p \vee p$，两种情形为$[p]^1$与$[p]^2$，各自都是$p$的单节点推导：
$$ \dfrac{p \vee p \quad [p]^1 \quad [p]^2}{p}\ {\vee}\mathrm{E}^{1, 2} $$
:::

::: solution exr:pnd-find-fault
1. ${\to}\mathrm{I}^1$消去$q$，但其前提中有开对$(p, 1)$，所以第2步的条件不满足。这棵树不是推导。若给叶子$p$标上标签0，它就是由$p$推出$q \to (p \vee q)$的推导。
2. 这并非${\to}\mathrm{E}$的实例，由$p \to q$和$p$可得$q$。该步骤是肯定后件的谬误，且该推理并非演绎过程。赋值$p = 0$、$q = 1$表明$p \to q, q \nvDash p$。
3. 在${\vee}\mathrm{E}$中，两种情形都必须以规则的结论结束。情形$[q]^2$以$p \vee q$结束，而不是$p$，所以这棵树不是该规则的实例，也不是推导。
4. 右叶$p$位于${\to}\mathrm{I}^1$的前提之外，因此没有规则消去它，括号也是错的。把右叶看作开放节点时，它是以开放假设$\{(p, 1)\}$进行的推导。它表明的是$p \vdash (p \to p) \wedge p$，而不是$\vdash (p \to p) \wedge p$。
:::

::: solution exr:pnd-open-assumptions
1. 没有规则消去任何假设，所以开放假设是$(p \wedge q, 0)$和$(r, 1)$，这棵树表明$p \wedge q, r \vdash p \wedge (r \vee s)$。
2. ${\vee}\mathrm{E}^{1, 2}$只在第一种情形中消去标签1，只在第二种情形中消去标签2。大前提$p \vee q$不在任一情形中，所以$(p \vee q, 1)$保持开放，这棵树表明$p \vee q \vdash q \vee p$。
3. 缺少${\to}\mathrm{I}^1$时，两片叶子$\varphi \wedge \psi$都是开放的：开放假设是$(\varphi \to (\psi \to \chi), 0)$和$(\varphi \wedge \psi, 1)$，这棵树表明$\varphi \to (\psi \to \chi), \varphi \wedge \psi \vdash \chi$。
:::

::: solution exr:pnd-negation
1. 假设$[\neg \neg \varphi]^1$和$[\neg \psi]^2$。由$[\varphi]^3$和$\varphi \to \psi$得到$\psi$，并结合$\neg \psi$得到$\bot$；${\to}\mathrm{I}^3$得到$\neg \varphi$。结合$\neg \neg \varphi$，${\to}\mathrm{E}$得到$\bot$。再由${\to}\mathrm{I}^2$得到$\neg \neg \psi$，由${\to}\mathrm{I}^1$得出该公式。
2. 假设$[\varphi \leftrightarrow \neg \varphi]^1$，由${\wedge}\mathrm{E}$可得$\varphi \to \neg \varphi$和$\neg \varphi \to \varphi$。由$[\varphi]^2$，$\varphi \to \neg \varphi$得出$\neg \varphi$，结合$\varphi$得到$\bot$；${\to}\mathrm{I}^2$得出$\neg \varphi$。然后$\neg \varphi \to \varphi$得出$\varphi$，再进行一次$\neg \varphi$的推导可得$\bot$。${\to}\mathrm{I}^1$得出$\neg (\varphi \leftrightarrow \neg \varphi)$。
3. 假设 $[\neg \varphi \wedge \neg \psi]^1$。在 $\varphi \vee \psi$ 上应用 ${\vee}\mathrm{E}^{2, 3}$：在情形 $[\varphi]^2$ 中，${\wedge}\mathrm{E}$ 得到 $\neg \varphi$，而 ${\to}\mathrm{E}$ 得到 $\bot$；情形 $[\psi]^3$ 与 $\neg \psi$ 相同。然后 ${\to}\mathrm{I}^1$ 得到 $\neg (\neg \varphi \wedge \neg \psi)$。

没有推导使用反证法。
:::

::: solution exr:pnd-distributive
1. 由$\varphi \wedge (\psi \vee \chi)$，${\wedge}\mathrm{E}$得出$\varphi$和$\psi \vee \chi$。将${\vee}\mathrm{E}^{1, 2}$应用于$\psi \vee \chi$：由$[\psi]^1$，${\wedge}\mathrm{I}$结合$\varphi$得到$\varphi \wedge \psi$，而${\vee}\mathrm{I}$构成析取；情形$[\chi]^2$相同。反之，将${\vee}\mathrm{E}^{1, 2}$应用于$(\varphi \wedge \psi) \vee (\varphi \wedge \chi)$：由$[\varphi \wedge \psi]^1$，${\wedge}\mathrm{E}$得到$\varphi$和$\psi$，${\vee}\mathrm{I}$得到$\psi \vee \chi$，${\wedge}\mathrm{I}$得到$\varphi \wedge (\psi \vee \chi)$；情形$[\varphi \wedge \chi]^2$相同。
2. 对$\varphi \vee (\psi \wedge \chi)$使用${\vee}\mathrm{E}^{1, 2}$。由$[\varphi]^1$，${\vee}\mathrm{I}$得到$\varphi \vee \psi$和$\varphi \vee \chi$，${\wedge}\mathrm{I}$把它们合在一起。由$[\psi \wedge \chi]^2$，${\wedge}\mathrm{E}$和${\vee}\mathrm{I}$得到同样两个公式。反之，${\wedge}\mathrm{E}$得到$\varphi \vee \psi$和$\varphi \vee \chi$。对$\varphi \vee \psi$使用${\vee}\mathrm{E}^{1, 2}$。在情形$[\varphi]^1$中，${\vee}\mathrm{I}$得到$\varphi \vee (\psi \wedge \chi)$。在情形$[\psi]^2$中，对$\varphi \vee \chi$使用${\vee}\mathrm{E}^{3, 4}$：由$[\varphi]^3$，${\vee}\mathrm{I}$；由$[\chi]^4$，${\wedge}\mathrm{I}$结合$[\psi]^2$得到$\psi \wedge \chi$，${\vee}\mathrm{I}$得到目标。
:::

::: solution exr:pnd-linear
写出$\theta = (\varphi \to \psi) \vee (\psi \to \varphi)$。

1. 对$\varphi \vee \neg \varphi$使用${\vee}\mathrm{E}^{1, 2}$。在情形$[\varphi]^1$中，${\to}\mathrm{I}^3$不需要消去假设就得到$\psi \to \varphi$，而${\vee}\mathrm{I}$得到$\theta$。在情形$[\neg \varphi]^2$中，由$[\varphi]^4$得到$\bot$，再由${\bot}\mathrm{E}$得到$\psi$，再由${\to}\mathrm{I}^4$得到$\varphi \to \psi$，而${\vee}\mathrm{I}$得到$\theta$。这说明$\varphi \vee \neg \varphi \vdash \theta$，@prop:pnd-cut与@prop:pnd-excluded-middle结合得到$\vdash \theta$。
2. 假设 $[\neg \theta]^1$。由 $[\varphi]^2$，${\to}\mathrm{I}^3$得 $\psi \to \varphi$，${\vee}\mathrm{I}$得 $\theta$，结合 $\neg \theta$得 $\bot$；${\to}\mathrm{I}^2$得 $\neg \varphi$。由 $[\varphi]^4$和 $\neg \varphi$得 $\bot$，再由 ${\bot}\mathrm{E}$得 $\psi$，由 ${\to}\mathrm{I}^4$得 $\varphi \to \psi$。${\vee}\mathrm{I}$得 $\theta$，结合 $\neg \theta$得 $\bot$。$\mathrm{RAA}^1$得 $\theta$。
3. 它表明，任意两个命题中总有一个蕴含另一个，即使两者毫无关联，例如“下雨”和“7是质数”。在逻辑中，只要$\psi$为真，$\varphi \to \psi$就为真；只要$\psi$为假，$\psi \to \varphi$就为真。本章的蕴含不要求各部分之间有联系。
:::

::: solution exr:pnd-iff
1. 由$[\varphi \leftrightarrow \psi]^1$，${\wedge}\mathrm{E}$得到$\varphi \to \psi$和$\psi \to \varphi$，${\wedge}\mathrm{I}$按相反的顺序把它们合在一起，${\to}\mathrm{I}^1$得到该公式。
2. ${\wedge}\mathrm{E}$给出四个蕴含。由$[\varphi]^1$经两步${\to}\mathrm{E}$得到$\psi$和$\chi$，再由${\to}\mathrm{I}^1$得到$\varphi \to \chi$。同理，由$\chi \to \varphi$得到相应结论，${\wedge}\mathrm{I}$将二者合并。
3. 对于$\neg \varphi \to \neg \psi$：假设$[\neg \varphi]^1$和$[\psi]^2$；$\psi \to \varphi$得出$\varphi$，且$\neg \varphi$得出$\bot$；${\to}\mathrm{I}^2$得出$\neg \psi$和${\to}\mathrm{I}^1$的蕴含关系。对于$\neg \psi \to \neg \varphi$，同样使用$\varphi \to \psi$，并结合${\wedge}\mathrm{I}$。没有一步使用归谬法。
:::

::: solution exr:pnd-fitch-to-tree
1. 树中显示了$\vdash ((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$。写出$\alpha = (p \to q) \wedge (p \to r)$。${\wedge}\mathrm{I}$上方的两个分支是
$$ \dfrac{\dfrac{[\alpha]^1}{p \to q}\ {\wedge}\mathrm{E} \quad [p]^2}{q}\ {\to}\mathrm{E} \qquad \dfrac{\dfrac{[\alpha]^1}{p \to r}\ {\wedge}\mathrm{E} \quad [p]^2}{r}\ {\to}\mathrm{E} $$
而$q \wedge r$下方是${\to}\mathrm{I}^2$和${\to}\mathrm{I}^1$。这棵树有11个节点，对应9行，因为第1行和第2行各被引用两次，各产生两个叶节点。
2. 共七行：第1行$\varphi \to (\psi \to \chi)$，假设；第2行$\varphi \wedge \psi$，假设；第3行$\varphi$，${\wedge}\mathrm{E}$ 2；第4行$\psi \to \chi$，${\to}\mathrm{E}$ 1, 3；第5行$\psi$，${\wedge}\mathrm{E}$ 2；第6行$\chi$，${\to}\mathrm{E}$ 4, 5；第7行$(\varphi \wedge \psi) \to \chi$，${\to}\mathrm{I}$ [2, 6]。第1行的框始终没有闭合，因为它的假设保持开放。树共有8个节点，因为第2行被引用两次。
:::

::: solution exr:pnd-labels
1. 设$D'$为结果。我们对$D$进行归纳，同时证明对所有数对都有：$D'$是一个推导，其结论与$D$相同，且其开放假设就是把$D$的假设中的$(\varphi, n)$替换为$(\varphi, 0)$后得到的假设。对于单节点树，由步骤1可知命题成立。设$D$以规则$R$结束，前提为$D_i$。若$R$在前提$i$中消去$\varphi$，标签为$n$，则$D_i$的叶子$(\varphi, n)$在$D$中不开放，而$D_i$保持不变。在其他前提中，若叶子$(\varphi, n)$在$D$中开放，则它在$D_i$中也开放，因此可用归纳假设。步骤2的条件仍然满足：没有规则带标签$0$，所以新的数对$(\varphi, 0)$不受任何条件约束，其他数对不变。
2. 第1部分的证明对任意替换$0$的标签$m$都成立，只要$m$不在$D$中出现。现在设$L$为比$D$的所有标签都大的标签。对$D$进行归纳，我们用$L$中互不相同的规则标签重新标记$D$，开放叶子保持不变。对于以$D_i$为前提的规则$R$，把$L$分成无穷多个互不相交的集合$L_0, L_1, \dots, L_k$，并用$L_i$的标签重新标记每个$D_i$。然后从$L_0$中为$R$选取新标签，其中${\vee}\mathrm{E}$的两个标签要不同。若$R$在前提$i$中消去了带标签$n$的$\psi$，就用$R$的新标签替换$D_i$的开放叶子$(\psi, n)$的标签，这由第1部分应用于该标签得到。所得推导的结论和开放假设都不变。
3. 设$R$是标签为$n$的规则，并设叶子$(\varphi, n)$位于$R$为$n$指定的前提中。没有其他规则带标签$n$，所以从该叶子到$R$之间没有规则消去这个数对，由$R$消去它。反之，只有带标签$n$的规则才能消去数对$(\varphi, n)$，且只在它指定的前提中，因此它必定是$R$。
:::

::: solution exr:pnd-compute
1. 三个推导的文本如下。检查器返回的开放假设依次为$p \vee q$、空集和$p \to (q \to r)$。
2. 开放叶子标为0，从$q$到$p \vee q$的一步用`orI2`，此时检查器拒绝树1至树3。它的提示为：“假设p的标签是1，它消去的是q”、“规则impE推不出p”和“规则orE推不出p”。检查器接受树4，其开放假设为$p$；用`Derives`配空列表时，它报告“开放假设p不在列表中”。
3. 共18个节点。第1行是H2的一个实例，变成含10个节点的@ex:pnd-h2树。第2行和第4行是H1的实例，各变成含3个节点的树。第3行和第5行各增加一个${\to}\mathrm{E}$节点。直接推导$[\varphi]^1$和${\to}\mathrm{I}^1$共2个节点。

```text
(orE 1 2 {q ∨ p} (hyp 0 {p ∨ q})
  (orI2 {q ∨ p} (hyp 1 {p})) (orI1 {q ∨ p} (hyp 2 {q})))

(impI 1 {((p → q) → p) → p} (raa 2 {p} (impE {⊥} (hyp 2 {¬p})
  (impE {p} (hyp 1 {(p → q) → p})
    (impI 3 {p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 3 {p}))))))))

(impI 1 {(p ∧ q) → r} (impE {r}
  (impE {q → r} (hyp 0 {p → (q → r)}) (andE1 {p} (hyp 1 {p ∧ q})))
  (andE2 {q} (hyp 1 {p ∧ q}))))
```
:::

::: solution exr:pnd-deduce-bound
1. 情形2和情形3对给定推导的每一行各增加三行。情形1第一次增加五行，以后不再增加，因为第$\varphi \to \varphi$行可以再次引用。若有$c$行是假设$\varphi$，则当$c \geq 1$时结果有$3(m - c) + 5 \leq 3m + 2$行，当$c = 0$时有$3m$行。当恰好有一行是假设$\varphi$时，上界达到。
2. 十七条线，$3 \cdot 5 + 2$。第1至第5行是$p \to p$的@ex:pnd-hilbert-identity的推导。第6至第8行是$p \to q$，H1实例$(p \to q) \to (p \to (p \to q))$和$p \to (p \to q)$。第9至第11行是H2实例$(p \to (p \to q)) \to ((p \to p) \to (p \to q))$、$(p \to p) \to (p \to q)$和$p \to q$。第12至第14行是$q \to r$、$(q \to r) \to (p \to (q \to r))$和$p \to (q \to r)$。第15至第17行是$(p \to (q \to r)) \to ((p \to q) \to (p \to r))$、$(p \to q) \to (p \to r)$和$p \to r$。程序`Deduce`给出相同的行。
3. 如果$m_j$是$j$步之后的长度，那么$m_j + 1 \leq 3 (m_{j-1} + 1)$，因此$m_k \leq 3^k (m + 1) - 1$。
:::

::: solution exr:pnd-hilbert-all
1. @thm:pnd-deduction的证明仅使用了H1、H2和假言推理，并且针对情况2中的每一条公理进行了处理。新公理也是公理，因此相同的证明方法仍然适用。
2. 若 $\Gamma \vdash_{\mathrm{H}} \varphi$，将每个公理替换为自然演绎推导出的版本，将每一步蕴含推理替换为 ${\to}\mathrm{E}$，如 @thm:pnd-hilbert-equivalent 所示。新公理具有简短的直觉主义推导；对于最后一个公理，假设 $[\varphi \to \chi]^1$、$[\psi \to \chi]^2$、$[\varphi \vee \psi]^3$，分别在每种情况下使用 ${\vee}\mathrm{E}$ 对 $\varphi \vee \psi$ 应用 ${\to}\mathrm{E}$，并消去这三个假设。反之，将 @thm:pnd-hilbert-equivalent 证明的归纳扩展为四个情况。${\wedge}\mathrm{I}$：由 $\Delta \vdash_{\mathrm{H}} \varphi$ 和 $\Delta \vdash_{\mathrm{H}} \psi$ 推出公理 $\varphi \to (\psi \to \varphi \wedge \psi)$ 以及两步蕴含推理。${\wedge}\mathrm{E}$ 和 ${\vee}\mathrm{I}$：一个公理和一步推理。${\vee}\mathrm{E}$：我们有 $\Delta \vdash_{\mathrm{H}} \varphi \vee \psi$、$\Delta \cup \{\varphi\} \vdash_{\mathrm{H}} \chi$ 和 $\Delta \cup \{\psi\} \vdash_{\mathrm{H}} \chi$。第一部分由 $\Delta$ 推出 $\varphi \to \chi$ 和 $\psi \to \chi$，最后一个公理经三步推导得到 $\chi$。
:::

::: solution exr:pnd-cut-size
1. 每片$k$叶变成一片$D$的复制品，因此结果共有$e - k + k d$个节点。
2. $E_i$是${\to}\mathrm{E}$在$\alpha_i$和$p_{i-1}$上的表达，得到$p_{i-1} \to p_i$，然后${\to}\mathrm{E}$结合第二片叶子$p_{i-1}$；它有5个节点和两个叶子$p_{i-1}$。设$N_i$为$p_i$的导出规模。则$N_1 = 5$和$N_i = 5 - 2 + 2 N_{i-1} = 2 N_{i-1} + 3$，因此$N_n + 3 = 2 (N_{n-1} + 3)$和$N_n = 2^{n+2} - 3$。
3. 首先从$\alpha_i$出发，不增加其他开放假设，推导出$p_{i-1} \to p_i$：由$\alpha_i$和$[p_{i-1}]^1$得到$p_{i-1} \to p_i$，再通过第二个$[p_{i-1}]^1$得到$p_i$，而${\to}\mathrm{I}^1$给出$p_{i-1} \to p_i$，共6个节点。然后进行一步${\to}\mathrm{E}$，并伴随$p_{i-1}$的推导，得到$p_i$。每一步增加7个节点，而$p_n$的推导包含$7n + 1$个节点。将被两次使用的公式置于蕴含关系之后，保留了$p_{i-1}$推导的一份副本。
:::

::: solution exr:pnd-peirce-em
1. 假设$[(\varphi \to \psi) \to \varphi]^1$，并在$\varphi \vee \neg \varphi$上使用${\vee}\mathrm{E}^{2, 3}$。情形$[\varphi]^2$是叶节点$\varphi$。在情形$[\neg \varphi]^3$中，由$[\varphi]^4$得$\bot$，然后由${\bot}\mathrm{E}$得$\psi$，由${\to}\mathrm{I}^4$得$\varphi \to \psi$，并由假设1得到$\varphi$。接着${\to}\mathrm{I}^1$。
2. 假设$[\neg \neg \varphi]^1$，并在$\varphi \vee \neg \varphi$上使用${\vee}\mathrm{E}^{2, 3}$。情形$[\varphi]^2$是叶子情形。在情形$[\neg \varphi]^3$中，${\to}\mathrm{E}$给出$\bot$，而${\bot}\mathrm{E}$给出$\varphi$。然后${\to}\mathrm{I}^1$。
3. 若$\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$，则$\Gamma \cup \mathrm{EM} \vdash \varphi$，且@prop:pnd-excluded-middle结合@prop:pnd-cut消除了推导中所使用的$\mathrm{EM}$中的有限多个成员。反之，将一个推导$D$从$\bot$到$\psi$的每一步$\mathrm{RAA}^n$，替换为${\vee}\mathrm{E}$，其标签为$m$和$n$，其中$m$是新的：
$$ \dfrac{\psi \vee \neg \psi \qquad [\psi]^m \qquad \dfrac{D}{\psi}\ {\bot}\mathrm{E}}{\psi}\ {\vee}\mathrm{E}^{m, n} $$
$\mathrm{RAA}^n$在$D$中解除的叶节点与$\neg \psi$相同，并且叶节点$\psi \vee \neg \psi$保持开放。通过对推导进行归纳，结果是从$\Gamma \cup \mathrm{EM}$推出$\varphi$的直觉主义推导。
:::

::: solution exr:pnd-glivenko-one
1. 假设$[\neg (\neg \neg \varphi \to \varphi)]^1$。由$[\varphi]^2$，${\to}\mathrm{I}^3$得出$\neg \neg \varphi \to \varphi$，无需解除任何假设；结合假设1，我们得到$\bot$；由${\to}\mathrm{I}^2$得出$\neg \varphi$。由$[\neg \neg \varphi]^4$和$\neg \varphi$得到$\bot$，再由${\bot}\mathrm{E}$得出$\varphi$，由${\to}\mathrm{I}^4$得出$\neg \neg \varphi \to \varphi$。结合假设1，我们得到$\bot$，再由${\to}\mathrm{I}^1$得到该公式。
2. 设$P$为皮尔斯公式，并假设$[\neg P]^1$。由$[\varphi]^2$，${\to}\mathrm{I}^3$得出$P$，无需解除任何假设，因此我们得到$\bot$，再由${\to}\mathrm{I}^2$得出$\neg \varphi$。现在，参照@prop:pnd-peirce的证明来推导$P$，用此$\neg \varphi$代替假设$[\neg \varphi]^2$：由$[(\varphi \to \psi) \to \varphi]^4$和$\varphi \to \psi$（后者由$\neg \varphi$经${\bot}\mathrm{E}$和${\to}\mathrm{I}$得到）得到$\varphi$；${\to}\mathrm{I}^4$得出$P$。结合$\neg P$，我们得到$\bot$，再由${\to}\mathrm{I}^1$得出$\neg \neg P$。
3. 取@exr:pnd-linear第2部分的推导，并将其最后一步$\mathrm{RAA}^1$替换为${\to}\mathrm{I}^1$。

每一部分的技巧都相同：从否定的目标出发推导$\neg \varphi$，然后在经典推导中使用RAA的地方代入$\neg \varphi$。
:::

::: solution exr:pnd-gentzen
1. 在带有连接词$\neg$的NJ中：由$[\neg \varphi]^1$和$[\varphi]^2$，${\neg}\mathrm{E}$得出$\bot$，而${\to}\mathrm{I}^2$、${\to}\mathrm{I}^1$给出$\neg \varphi \to (\varphi \to \bot)$。由$[\varphi \to \bot]^1$和$[\varphi]^2$，${\to}\mathrm{E}$得出$\bot$，${\neg}\mathrm{I}^2$得出$\neg \varphi$，而${\to}\mathrm{I}^1$得出$(\varphi \to \bot) \to \neg \varphi$。因此$\neg \varphi$和$\varphi \to \bot$可以互换，而${\neg}\mathrm{I}$和${\neg}\mathrm{E}$在$\varphi \to \bot$中变为${\to}\mathrm{I}$和${\to}\mathrm{E}$。NJ的其他规则与本章规则相同，但不含RAA。
2. 由第1部分可知，NK从$\Gamma$推出$\varphi$当且仅当$\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$。由@exr:pnd-peirce-em的第3部分可知，这当且仅当$\Gamma \vdash \varphi$。
3. 由公理$p \Rightarrow p$，$\neg$的规则给出$\Rightarrow p, \neg p$。$\vee$的规则作用于$\neg p$给出$\Rightarrow p, p \vee \neg p$，作用于$p$给出$\Rightarrow p \vee \neg p, p \vee \neg p$。收缩规则给出$\Rightarrow p \vee \neg p$。$\neg$的步骤把$p$移到右侧，它必须留在$\neg p$旁边，直到$\vee$的规则把它们合并。右侧最多只有一个公式时，即根岑的直觉主义演算LJ，该推导在第二步失败。
:::

::: solution exr:pnd-frege
1. 由$d \to (b \to a)$、$b$和$d$可知，以下各行$d$、$d \to (b \to a)$、$b \to a$、$b$、$a$构成一个希尔伯特推导，其中包含两步假言推理。@thm:pnd-deduction应用三次后得到$\vdash_{\mathrm{H}} (d \to (b \to a)) \to (b \to (d \to a))$。该证明只使用了H1、H2和假言推理。
2. 由$b \to a$、$a \to \bot$和$b$，两次运用假言推理得到$a$，进而得到$\bot$。三次运用@thm:pnd-deduction得到$(b \to a) \to ((a \to \bot) \to (b \to \bot))$，这是第四个公理，其中$\neg$被读作$\cdot \to \bot$。由$a$和$a \to \bot$，一步得到$\bot$，两步得到$a \to ((a \to \bot) \to \bot)$，即$a \to \neg \neg a$。
3. 六个公理都能在希尔伯特系统中推出：第一、第二和第五个分别是H1、H2和H3的实例，其余三个分别是第1部分和第2部分。在使用弗雷格公理进行推导时，把每条公理行替换为它在希尔伯特系统中的推导，并保留假言推理的步骤。
:::

::: solution exr:pnd-glivenko
1. 对于第一个命题，假设$[\neg \beta]^1$。由$[\alpha \to \beta]^2$和$[\alpha]^3$得到$\beta$，进而得到$\bot$；${\to}\mathrm{I}^3$得出$\neg \alpha$，$\neg \neg \alpha$得出$\bot$。${\to}\mathrm{I}^2$得出$\neg (\alpha \to \beta)$，$\neg \neg (\alpha \to \beta)$得出$\bot$。然后得到${\to}\mathrm{I}^1$。对于第二个命题，假设$[\neg (\alpha \wedge \beta)]^1$；由$[\alpha]^2$和$[\beta]^3$得到$\alpha \wedge \beta$和$\bot$；${\to}\mathrm{I}^3$和$\neg \neg \beta$得到$\bot$；${\to}\mathrm{I}^2$和$\neg \neg \alpha$得到$\bot$；然后得到${\to}\mathrm{I}^1$。对于第三个命题，${\to}\mathrm{I}^1$作用于$[\bot]^1$得到$\bot \to \bot$，即$\neg \bot$，且$\neg \neg \bot$得到$\bot$。
2. 写出 $\Gamma^{*} = \{\neg \neg \gamma : \gamma \in \Gamma\}$，并对 $D$ 的开公式集合进行归纳证明，归纳基础为 $D$。叶子 $\psi$ 给出 $\neg \neg \psi \vdash_{\mathrm{i}} \neg \neg \psi$。对于 ${\to}\mathrm{E}$ 和 ${\wedge}\mathrm{I}$，使用第1部分。对于 ${\wedge}\mathrm{E}$ 和 ${\vee}\mathrm{I}$，同样的方法给出 $\neg \neg (\alpha \wedge \beta) \vdash_{\mathrm{i}} \neg \neg \alpha$ 和 $\neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg (\alpha \vee \beta)$。对于 ${\bot}\mathrm{E}$，第1部分的第三个结论给出 $\bot$，而 ${\bot}\mathrm{E}$ 给出 $\neg \neg \psi$。对于 ${\to}\mathrm{I}$，在前提 $\beta$ 和已释放的 $\alpha$ 下，假设给出 $\Gamma^{*}, \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$，因此得到 $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \alpha \to \neg \neg \beta$。为了得到 $\neg \neg (\alpha \to \beta)$，假设 $[\neg (\alpha \to \beta)]^1$。由 $[\beta]^2$，${\to}\mathrm{I}$ 给出 $\alpha \to \beta$，从而得到 $\bot$，且 ${\to}\mathrm{I}^2$ 给出 $\neg \beta$。由 $[\neg \alpha]^4$ 和 $[\alpha]^5$ 得到 $\bot$，然后由 ${\to}\mathrm{I}^5$ 得到 $\beta$，再得到 $\alpha \to \beta$ 和 $\bot$；${\to}\mathrm{I}^4$ 给出 $\neg \neg \alpha$。然后得到 $\neg \neg \beta$，结合 $\neg \beta$ 得到 $\bot$；${\to}\mathrm{I}^1$ 结束。对于 ${\vee}\mathrm{E}$ 在 $\alpha \vee \beta$ 上，结论为 $\chi$，前提给出 $\neg \neg (\alpha \vee \beta)$、$\neg \neg \alpha \to \neg \neg \chi$ 和 $\neg \neg \beta \to \neg \neg \chi$。假设 $[\neg \chi]^1$；在 $[\alpha \vee \beta]^2$ 的每种情形中，$\alpha$ 由 @ex:pnd-negation 给出 $\neg \neg \alpha$，然后得到 $\neg \neg \chi$ 和 $\bot$；因此得到 $\neg (\alpha \vee \beta)$，以及 $\bot$，且 ${\to}\mathrm{I}^1$ 给出 $\neg \neg \chi$。对于 $\mathrm{RAA}$，在已释放 $\neg \psi$ 的前提下，前提和第1部分给出 $\Gamma^{*}, \neg \neg \neg \psi \vdash_{\mathrm{i}} \bot$，因此得到 $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \neg \neg \psi$。@chk:pnd-classical 的第1部分，针对公式 $\neg \psi$，给出 $\neg \neg \psi$。
3. 由$\Gamma = \emptyset$，第2部分得出：若$\vdash \varphi$，则$\vdash_{\mathrm{i}} \neg \neg \varphi$。对于$p \vee \neg p$，它给出$\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$，即@fig:pnd-raa的右树。@sec:pnd-classical指出$p \vee \neg p$本身无法在不使用RAA的情况下导出，因此两个否定一般不能被去除。
:::
