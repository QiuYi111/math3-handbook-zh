---
title: 练习
---

::: exercise exr:pnd-derive-basic {level=1}
为每个断言给出一个推导。

1. $\vdash (p \wedge q) \to (p \vee q)$
2. $p \to (q \to r) \vdash q \to (p \to r)$
3. $\vdash (p \to q) \to ((q \to r) \to (p \to r))$
4. $p \vee p \vdash p$
:::

::: exercise exr:pnd-find-fault {level=1}
这些树都不是最后一个公式从无假设出发的推导。找出每个树中的错误，并说明这棵树是否是从某组假设出发的推导。

1. $\dfrac{\dfrac{[p]^1}{p \vee q}\ {\vee}\mathrm{I}}{q \to (p \vee q)}\ {\to}\mathrm{I}^1$
2. $\dfrac{p \to q \quad q}{p}\ {\to}\mathrm{E}$
3. $\dfrac{p \vee q \quad [p]^1 \quad \dfrac{[q]^2}{p \vee q}\ {\vee}\mathrm{I}}{p}\ {\vee}\mathrm{E}^{1, 2}$
4. $\dfrac{\dfrac{[p]^1}{p \to p}\ {\to}\mathrm{I}^1 \qquad [p]^1}{(p \to p) \wedge p}\ {\wedge}\mathrm{I}$
:::

::: exercise exr:pnd-open-assumptions {level=1}
找出每个推导的开放假设，以及它关于最小的$\Gamma$所证明的断言$\Gamma \vdash \varphi$。

1. $\dfrac{\dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E} \qquad \dfrac{r}{r \vee s}\ {\vee}\mathrm{I}}{p \wedge (r \vee s)}\ {\wedge}\mathrm{I}$，叶子$r$带标签1。
2. $\dfrac{p \vee q \quad \dfrac{p}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{q}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2}$，叶子$p \vee q$和$p$带标签1，叶子$q$带标签2。
3. @ex:pnd-curry的树，去掉最后一步。
:::

::: exercise exr:pnd-negation {level=1}
给出直觉主义推导。

1. $\varphi \to \psi \vdash_{\mathrm{i}} \neg \neg \varphi \to \neg \neg \psi$
2. $\vdash_{\mathrm{i}} \neg (\varphi \leftrightarrow \neg \varphi)$
3. $\varphi \vee \psi \vdash_{\mathrm{i}} \neg (\neg \varphi \wedge \neg \psi)$
:::

::: exercise exr:pnd-distributive {level=2}
给出这四个断言的直觉主义推导。

1. $\varphi \wedge (\psi \vee \chi) \vdash_{\mathrm{i}} (\varphi \wedge \psi) \vee (\varphi \wedge \chi)$，以及它的逆命题。
2. $\varphi \vee (\psi \wedge \chi) \vdash_{\mathrm{i}} (\varphi \vee \psi) \wedge (\varphi \vee \chi)$，以及它的逆命题。
:::

::: exercise exr:pnd-linear {level=2}
1. 证明$\vdash (\varphi \to \psi) \vee (\psi \to \varphi)$。利用@prop:pnd-excluded-middle推导$\varphi$和@prop:pnd-cut。
2. 给出第二个推导，从假设$\neg ((\varphi \to \psi) \vee (\psi \to \varphi))$开始，以RAA结束。
3. 把这个公式读作关于两个命题的陈述。为什么乍看之下令人惊讶？
:::

::: exercise exr:pnd-iff {level=2}
回想一下，$\varphi \leftrightarrow \psi$表示$(\varphi \to \psi) \wedge (\psi \to \varphi)$。请推导：

1. $\vdash (\varphi \leftrightarrow \psi) \to (\psi \leftrightarrow \varphi)$;
2. $\varphi \leftrightarrow \psi, \psi \leftrightarrow \chi \vdash \varphi \leftrightarrow \chi$;
3. （不使用归谬法）推导$\varphi \leftrightarrow \psi \vdash \neg \varphi \leftrightarrow \neg \psi$。
:::

::: exercise exr:pnd-fitch-to-tree {level=2}
下面是以带方框的形式给出的推导。第1行的方框延伸到第8行，第2行的方框延伸到第7行。

| 行 | 公式 | 理由 |
| --- | --- | --- |
| 1 | $(p \to q) \wedge (p \to r)$ | 假设 |
| 2 | $p$ | 假设 |
| 3 | $p \to q$ | ${\wedge}\mathrm{E}\ 1$ |
| 4 | $q$ | ${\to}\mathrm{E}\ 3, 2$ |
| 5 | $p \to r$ | ${\wedge}\mathrm{E}\ 1$ |
| 6 | $r$ | ${\to}\mathrm{E}\ 5, 2$ |
| 7 | $q \wedge r$ | ${\wedge}\mathrm{I}\ 4, 6$ |
| 8 | $p \to (q \wedge r)$ | ${\to}\mathrm{I}\ [2, 7]$ |
| 9 | $((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$ | ${\to}\mathrm{I}\ [1, 8]$ |

1. 把这些行组成一棵树。这棵树有多少个节点？为什么它的节点数比行数多？
2. 把@ex:pnd-curry的推导写成带方框的形式。它有多少行？这棵树有多少个节点？
:::

::: exercise exr:pnd-labels {level=2}
1. 用推导上的归纳法证明@sec:pnd-derived-rules的注记。设$(\varphi, n)$是$D$的一个开放假设。如果把$D$中每一个带有这一对标记且开放的叶节点都标上$0$，就得到一个具有相同结论的推导。
2. 证明：可以对每个推导重新标号，使得没有两条消去规则使用相同的标签，并且每个${\vee}\mathrm{E}$的两个标签不同，同时结论和开放假设都不变。
3. 在第2部分重新标号之后，证明：带有标签$n \geq 1$的假设被消去，当且仅当带有标签$n$的规则位于它的下方，并且就在该规则所指定的前提中。
:::

::: exercise exr:pnd-compute {level=2 compute=true}
使用示例包 examples/F2/nd，或者自己编写一个遵循@alg:pnd-check的检查器。

1. 以文本格式写出@ex:pnd-or-commute、@prop:pnd-peirce和@ex:pnd-curry的推导，其中字母分别用$p$、$q$和$r$表示，并检查这些推导。
2. 以文本格式写出@exr:pnd-find-fault的树，并把检查器输出的信息与你的答案作比较。
3. 用`ToND`把@ex:pnd-hilbert-identity的五条线段变成一棵树。这棵树有多少个节点？为什么？
:::

::: exercise exr:pnd-deduce-bound {level=3}
1. 证明@thm:pnd-deduction的证明能把由$m$条线段组成的希尔伯特推导变成至多由$3m + 2$条线段组成的推导，前提是情况1中的五条线段只写一次。什么时候会达到这个上界？
2. 将这个证明手工应用于由$p$、$p \to q$、$q$、$q \to r$、$r$组成、以$\{p, p \to q, q \to r\}$为前提的推导，取$\varphi = p$。结果有多少行？
3. 对以$\{\varphi_1, \dots, \varphi_k\}$为前提、有$m$条线段组成的推导，把@thm:pnd-deduction应用$k$次。给出结果中线段数的上界。
:::

::: exercise exr:pnd-hilbert-all {level=3}
用公理模式$\varphi \wedge \psi \to \varphi$、$\varphi \wedge \psi \to \psi$、$\varphi \to (\psi \to \varphi \wedge \psi)$、$\varphi \to \varphi \vee \psi$、$\psi \to \varphi \vee \psi$和$(\varphi \to \chi) \to ((\psi \to \chi) \to (\varphi \vee \psi \to \chi))$，把@def:pnd-hilbert-system的希尔伯特系统扩展到包含$\wedge$、$\vee$、$\to$和$\bot$的所有公式。

1. 证明对于扩展后的系统，@thm:pnd-deduction成立。
2. 证明对所有公式，$\Gamma \vdash_{\mathrm{H}} \varphi$成立当且仅当$\Gamma \vdash \varphi$成立。
:::

::: exercise exr:pnd-cut-size {level=3}
1. 设$D$有$d$个节点，$E$有$e$个节点，其中$k$个是带$\varphi$的开放叶节点。@prop:pnd-cut的推导有多少个节点？
2. 设$\alpha_i = p_{i-1} \to (p_{i-1} \to p_i)$。给出由$\alpha_i$和$p_{i-1}$推导出$p_i$的推导$E_i$，它有两个带$p_{i-1}$的叶节点。把$E_1$代入$E_2$，再把所得结果代入$E_3$，依此类推。这样得到的由$\alpha_1, \dots, \alpha_n, p_0$推出$p_n$的推导有多少个节点？
3. 从同样的假设出发，找出一个推导$p_n$的方法，使其节点数与$n$成线性关系。
:::

::: exercise exr:pnd-peirce-em {level=3}
设$\mathrm{EM}$为所有公式$\alpha \vee \neg \alpha$的集合。

1. 证明$\varphi \vee \neg \varphi \vdash_{\mathrm{i}} ((\varphi \to \psi) \to \varphi) \to \varphi$。
2. 证明$\varphi \vee \neg \varphi \vdash_{\mathrm{i}} \neg \neg \varphi \to \varphi$。
3. 证明$\Gamma \vdash \varphi$当且仅当$\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$。将归谬法的每一步替换为${\vee}\mathrm{E}$的一步。
:::

::: exercise exr:pnd-glivenko-one {level=3}
给出三个经典定律的双重否定的直觉主义推导：

1. $\vdash_{\mathrm{i}} \neg \neg (\neg \neg \varphi \to \varphi)$;
2. $\vdash_{\mathrm{i}} \neg \neg (((\varphi \to \psi) \to \varphi) \to \varphi)$;
3. $\vdash_{\mathrm{i}} \neg \neg ((\varphi \to \psi) \vee (\psi \to \varphi))$.
:::

::: exercise exr:pnd-gentzen {level=4 source=gentzen1935}
G. Gentzen的演算NJ包含本章的规则，但不含RAA，不过它把$\neg$当作一个独立的连接词。它关于$\neg$的规则是${\neg}\mathrm{I}$（从由$[\varphi]$推出$\bot$的推导，推出$\neg \varphi$）和${\neg}\mathrm{E}$（从$\varphi$和$\neg \varphi$，推出$\bot$）。他的经典演算NK把公式$\varphi \vee \neg \varphi$作为无需消去的假设加入。

1. 证明：把$\neg$作为连接词时，NJ能推出$\neg \varphi \to (\varphi \to \bot)$和$(\varphi \to \bot) \to \neg \varphi$。因此，NJ与本章中不含RAA的系统一致。
2. 使用@exr:pnd-peirce-em证明 NK 与我们的自然演绎推导出相同的公式。
3. 在序列演算中，序列式两边的公式顺序无关紧要。序列式$\Gamma \Rightarrow \Delta$可以由公理$\varphi \Rightarrow \varphi$借助一些规则推出，其中包括以下三条规则。由$\varphi, \Gamma \Rightarrow \Delta$推出$\Gamma \Rightarrow \Delta, \neg \varphi$。由$\Gamma \Rightarrow \Delta, \varphi$推出$\Gamma \Rightarrow \Delta, \varphi \vee \psi$，把$\psi \vee \varphi$换成另一边的同类公式也一样。由$\Gamma \Rightarrow \Delta, \chi, \chi$推出$\Gamma \Rightarrow \Delta, \chi$。试推出$\Rightarrow p \vee \neg p$。为什么这个推导需要在右边放两个公式？
:::

::: exercise exr:pnd-frege {level=4 source=frege1879}
@exr:plf-frege列出了弗雷格《概念文字》中的六个命题公理，分别用字母$a$、$b$、$c$、$d$表示。将$\neg$读作$\cdot \to \bot$。

1. 弗雷格的前两条公理就是H1和H2，只是所用的字母不同。证明他的第三条公理$(d \to (b \to a)) \to (b \to (d \to a))$可以在希尔伯特系统中由H1和H2推出，而不需要H3。使用@thm:pnd-deduction。
2. 证明他的第四和第六条公理，$(b \to a) \to (\neg a \to \neg b)$和$a \to \neg \neg a$，可由 H1 和 H2 推导出来。
3. 他的第五条公理是H3。可以推出，弗雷格公理通过假言推理所推出的每一个公式，都可以在@def:pnd-hilbert-system的希尔伯特系统中导出。
:::

::: exercise exr:pnd-glivenko {level=4 source=vandalen2013}
证明格利文科定理：若$\vdash \varphi$，则$\vdash_{\mathrm{i}} \neg \neg \varphi$。

1. 证明$\neg \neg (\alpha \to \beta), \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$、$\neg \neg \alpha, \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \wedge \beta)$和$\neg \neg \bot \vdash_{\mathrm{i}} \bot$。
2. 对推导进行归纳，证明：若$D$由$\Gamma$推出$\psi$，则$\{\neg \neg \gamma : \gamma \in \Gamma\} \vdash_{\mathrm{i}} \neg \neg \psi$。对于${\to}\mathrm{I}$，先证明$\neg \neg \alpha \to \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \to \beta)$。对于RAA，使用@chk:pnd-classical的第1部分。
3. 得出这个定理。它对$p \vee \neg p$给出了什么结果？这与@sec:pnd-classical相比如何？
:::
