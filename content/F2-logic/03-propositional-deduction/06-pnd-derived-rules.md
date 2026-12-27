---
title: 导出规则
---

到目前为止，我们构造的都是单个推导。本节一次性证明关于所有推导的事实。我们可以添加假设，可以把一个推导放到另一个推导的假设位置上，也可以把导出规则当作系统规则来使用。所用的工具是对推导的归纳法。

## 对推导进行归纳

::: lemma lem:pnd-induction-derivations (对推导进行归纳)
设$P$是推导的一种性质。假设对于每个只有一个节点的推导，$P$都成立。再假设对于每条规则，如果其前提的推导$D_1, \dots, D_k$都满足$P$，那么由@def:pnd-derivation中第2步构造出的推导就满足$P$。于是，每个推导都满足$P$。
:::

::: proof
对节点数进行强归纳。含一个节点的推导$D$满足$P$。节点更多的推导是由节点更少的推导$D_1, \dots, D_k$按第2步构造的；由归纳假设，这些推导满足$P$，所以$D$满足$P$。
:::

::: lean lem:pnd-induction-derivations
:::

这与公式上的归纳（@thm:plf-induction-formulas）是同一原理，理由也相同：推导构成一个最小的集合，它包含单节点树，并且对规则封闭。第一个应用是一条关于标签的说明。设$D$是一个推导，$(\varphi, n)$是它的一个开放假设。把携带这一对（即这一公式与标签同时出现在同一叶节点上）的每个叶节点改标为$0$。对$D$进行归纳可知，结果仍是一个推导，结论不变，其开放假设就是$D$的开放假设中用$(\varphi, 0)$替换$(\varphi, n)$后得到的那些。第2步的条件只看标签等于该规则标签的对，而$0$从来不是这样的标签。因此，只要有用，我们就可以假设所有开放假设的标签都是$0$。

::: proposition prop:pnd-weakening (弱化)
如果$\Gamma \vdash \varphi$且$\Gamma \subseteq \Delta$，那么$\Delta \vdash \varphi$。
:::

::: proof
若一个推导得到$\varphi$，且其开放假设的公式都在$\Gamma$中，那么这些公式也都在$\Delta$中。
:::

::: lean prop:pnd-weakening
:::

::: proposition prop:pnd-finite-assumptions (有限个假设)
若$\Gamma \vdash \varphi$，则存在$\Gamma$的一个有限子集$\Gamma_0$，使$\Gamma_0 \vdash \varphi$成立。
:::

::: proof
由@lem:pnd-induction-derivations可知，每个推导都有有限多个叶节点。设$\Gamma_0$是这样一个推导的开放假设的公式所成的集合，该推导从$\Gamma$推出$\varphi$。
:::

::: lean prop:pnd-finite-assumptions
:::

@prop:pnd-finite-assumptions在表中没有同样简单的对应项。陈述“如果$\Gamma \models \varphi$，则对有限的$\Gamma_0 \subseteq \Gamma$有$\Gamma_0 \models \varphi$”是第四章的紧致性定理，其证明通过完备性和@prop:pnd-finite-assumptions完成。

## 剪切

::: proposition prop:pnd-cut (剪切)
如果$\Gamma \vdash \varphi$且$\Delta \cup \{\varphi\} \vdash \psi$，那么$\Gamma \cup \Delta \vdash \psi$。
:::

::: proof
设$D$从$\Gamma$推出$\varphi$，所有开放假设的标签都是$0$；设$E$从$\Delta \cup \{\varphi\}$推出$\psi$。如@fig:pnd-cut所示，把$E$中每个带公式$\varphi$的开放叶节点都替换为一个$D$的副本。我们对$E$进行归纳，证明结果$E'$是$\psi$的一个推导，它的开放假设是$E$的开放假设去掉叶节点$\varphi$之后再并上$D$的开放假设。对$E$，每个叶节点要么保持不变，要么变成$D$。在$E$的每一步，由归纳假设可知各前提都是推导，并且满足第2步的条件。$D$的副本所添加的对都带有标签$0$，所以$E$中没有任何规则会消去它们，第2步的条件也不看它们。其余的对就是$E$中的那些对。因此，$E'$的开放假设中的公式都在$\Gamma \cup \Delta$中。
:::

::: lean prop:pnd-cut
:::

::: figure fig:pnd-cut {fig=f2-pnd-cut width=0.95}
一个剪切。从$p$和$r$推出$p \wedge r$的推导中的叶节点$p$，被替换成从$p \wedge q$推出$p$的推导。结果是从$p \wedge q$和$r$推出$p \wedge r$。
:::

$D$内部的标签不会造成问题：它们属于$D$内部的规则，而且会在$D$中的对到达$E$之前被消去。$D$的开放标签可能会被$E$中标签相同的规则抓住，所以证明先把它们设为$0$。@fig:pnd-cut展示了一个小例子。推导$E'$可能比$D$和$E$加起来还大：对$E$的每一个叶节点$\varphi$，都要复制一份$D$。

::: proposition prop:pnd-move-assumption (移动一个假设)
对于任意集合$\Gamma$以及任意公式$\varphi$和$\psi$：$\Gamma \cup \{\varphi\} \vdash \psi$当且仅当$\Gamma \vdash \varphi \to \psi$。
:::

::: proof
设$D$从$\Gamma \cup \{\varphi\}$推出$\psi$。选一个在$D$中从未出现的标签$n \geq 1$，并给每个开放叶节点$\varphi$标上$n$。按关于标签的说明，所得结果是一个推导，且其中没有规则带有标签$n$，所以这些叶节点仍然是开放的。然后${\to}\mathrm{I}^n$把这些叶节点全部消去，并从$\Gamma$推出$\varphi \to \psi$。反之，若有一个从$\Gamma$推出$\varphi \to \psi$且含有新叶节点$\varphi$的推导，则由规则${\to}\mathrm{E}$可从$\Gamma \cup \{\varphi\}$推出$\psi$。
:::

::: lean prop:pnd-move-assumption
:::

@prop:pnd-move-assumption是第一章中语义推导（@prop:plf-semantic-deduction）的对应结论。反复使用它可得：$\varphi_1, \dots, \varphi_m \vdash \psi$当且仅当$\vdash \varphi_1 \to (\varphi_2 \to \dots (\varphi_m \to \psi) \dots)$。

## 导出规则

一个不消去假设的规则$\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$称为导出规则，条件是它对每个实例都满足$\varphi_1, \dots, \varphi_k \vdash \varphi$。由@prop:pnd-cut可知，一个导出规则使用$k$次后，就可以在推导中当作系统自身的规则使用：它只是相应推导的简写。下面给出三个这样的规则，以及它们背后的@sec:pnd-or-negation和@sec:pnd-classical的推导：
$$ \dfrac{\varphi \to \psi \quad \neg \psi}{\neg \varphi}\ \mathrm{MT} \qquad \dfrac{\varphi}{\neg \neg \varphi}\ {\neg\neg}\mathrm{I} \qquad \dfrac{\neg \neg \varphi}{\varphi}\ {\neg\neg}\mathrm{E} $$
第一个是肯定前件的逆否形式（modus tollens），它是@fig:pnd-opening的推导树去掉最后两步后的部分。前两个是直觉主义的，第三个需要反证法。

::: proposition prop:pnd-de-morgan (德摩根定律)
对于所有公式$\varphi$和$\psi$：

1. $\neg (\varphi \vee \psi) \vdash_{\mathrm{i}} \neg \varphi \wedge \neg \psi$和$\neg \varphi \wedge \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \vee \psi)$；
2. $\neg \varphi \vee \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \wedge \psi)$;
3. $\neg (\varphi \wedge \psi) \vdash \neg \varphi \vee \neg \psi$.
:::

::: proof
第一部分是@ex:pnd-de-morgan-or。对于第二部分，先假设$[\varphi \vee \psi]^1$。在$[\varphi]^2$的情形下，由${\wedge}\mathrm{E}$从假设$\neg \varphi \wedge \neg \psi$得到$\neg \varphi$，再由${\to}\mathrm{E}$得到$\bot$；$[\psi]^3$的情形相同。然后由${\vee}\mathrm{E}^{2, 3}$得到$\bot$，再由${\to}\mathrm{I}^1$得到$\neg (\varphi \vee \psi)$。

对于第2部分，先假设$[\varphi \wedge \psi]^1$。在$[\neg \varphi]^2$的情形下，用${\wedge}\mathrm{E}$得到$\varphi$，用${\to}\mathrm{E}$得到$\bot$；$[\neg \psi]^3$的情形相同。对$\neg \varphi \vee \neg \psi$用${\vee}\mathrm{E}^{2, 3}$得到$\bot$，再由${\to}\mathrm{I}^1$得到$\neg (\varphi \wedge \psi)$。

对于第3部分，先假设$[\neg (\neg \varphi \vee \neg \psi)]^1$。由$[\neg \varphi]^2$用${\vee}\mathrm{I}$得到$\neg \varphi \vee \neg \psi$，再利用假设1得到$\bot$，然后用$\mathrm{RAA}^2$得到$\varphi$。同样地，由$[\neg \psi]^3$和$\mathrm{RAA}^3$得到$\psi$。接着由${\wedge}\mathrm{I}$得到$\varphi \wedge \psi$，再结合$\neg (\varphi \wedge \psi)$，用规则${\to}\mathrm{E}$得到$\bot$。最后由$\mathrm{RAA}^1$得到$\neg \varphi \vee \neg \psi$。
:::

::: lean prop:pnd-de-morgan
:::

第3部分的推导使用了三次反证法，而且反证法无法避免：$\neg (p \wedge q) \nvdash_{\mathrm{i}} \neg p \vee \neg q$。第四章的三值表看不出这一点，证明要用到直觉逻辑的克里普克模型[@vandalen2013]。F1 的表格也看不出这种差异，因为每条公式的两边在表中相同（@prop:de-morgan-logic）。

::: check chk:pnd-derived-rules
1. 写出以$\varphi \to \psi$和$\neg \psi$为叶子的规则MT的推导过程。
2. 用@prop:pnd-move-assumption证明由$\varphi, \psi \vdash \varphi \wedge \psi$可推出$\vdash \varphi \to (\psi \to \varphi \wedge \psi)$。
3. 若对某个无限集合$\Gamma$有$\Gamma \vdash \varphi$，是否就能推出存在一个$\Gamma_0$，它至多含十个公式，且满足$\Gamma_0 \vdash \varphi$？
:::
