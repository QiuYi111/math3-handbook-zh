---
title: 替换与代入
---

F1 证明了字母$p$和$q$上的德摩根律$\neg (p \wedge q) \equiv \neg p \vee \neg q$（@prop:de-morgan-logic），然后把该定律用于任意命题，分别代替$p$和$q$。F1 还把公式的一部分改写为等价的部分，并把改写后的结果当作与原公式等价。本节证明这两种做法都正确：前者是代入，后者是替换。

## 代入法

::: definition def:plf-substitution (代入法)
设 $\psi$ 为一个公式，$p$ 为一个变量。对每个公式 $\varphi$，公式 $\varphi[\psi/p]$ 按 $\varphi$ 递归定义：
$$ p[\psi/p] = \psi, \qquad q[\psi/p] = q \text{ for each variable } q \neq p, \qquad \bot[\psi/p] = \bot, $$
$$ (\neg \theta)[\psi/p] = \neg \theta[\psi/p], \qquad (\theta \circ \chi)[\psi/p] = (\theta[\psi/p] \circ \chi[\psi/p]) . $$
:::

::: lean def:plf-substitution
:::

换句话说，$\varphi[\psi/p]$ 是把 $\varphi$ 中每一处 $p$ 都换成字符串 $\psi$ 所得的公式。例如，$(p \vee \neg p)[\psi/p]$ 就是 $(\psi \vee \neg \psi)$。同样，$\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$ 同时对互不相同的变量 $p_1, \dots, p_n$ 中每一个 $p_i$ 换成 $\psi_i$。这与依次做 $n$ 次代入不同：$(p \wedge q)[q/p, p/q]$ 是 $(q \wedge p)$，而 $(p \wedge q)[q/p][p/q]$ 是 $(p \wedge p)$。

$\varphi[\psi/p]$ 在 $v$ 下的值，等于 $\varphi$ 在一个赋值下的值，该赋值给 $p$ 的值等于 $\psi$ 的值。

::: lemma lem:plf-substitution-values (代入的值)
设 $v$ 为一个真值赋值，设 $w$ 是满足以下条件的赋值：对每个变量 $q \neq p$，有 $w(p) = \overline{v}(\psi)$ 和 $w(q) = v(q)$。那么对每个公式 $\varphi$，有 $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi)$。
:::

::: proof
对 $\varphi$ 归纳。若 $\varphi = p$，则两边都是 $\overline{v}(\psi)$。若 $\varphi$ 是变量 $q \neq p$，则两边都是 $v(q)$。若 $\varphi = \bot$，则两边都是 0。若 $\varphi = \neg \theta$，则由对 $\theta$ 的归纳假设得 $\overline{v}(\neg \theta[\psi/p]) = 1 - \overline{v}(\theta[\psi/p]) = 1 - \overline{w}(\theta) = \overline{w}(\neg \theta)$。二元情形同样处理，只需对两部分分别处理。
:::

::: lean lem:plf-substitution-values
:::

::: proposition prop:plf-substitution (代入保持推论)
若$\Gamma \models \varphi$，则$\Gamma[\psi/p] \models \varphi[\psi/p]$，其中$\Gamma[\psi/p]$是$\gamma[\psi/p]$对于$\gamma \in \Gamma$的集合。特别地，若$\varphi$是重言式，则$\varphi[\psi/p]$也是重言式。
:::

::: proof
设 $v$ 满足 $\Gamma[\psi/p]$，并按 @lem:plf-substitution-values 定义 $w$。对每个 $\gamma \in \Gamma$，引理给出 $\overline{w}(\gamma) = \overline{v}(\gamma[\psi/p]) = 1$。因此 $w$ 满足 $\Gamma$，且 $\overline{w}(\varphi) = 1$。再次应用引理，得 $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi) = 1$。第二个结论是 $\Gamma = \varnothing$ 的情形。
:::

::: lean prop:plf-substitution
:::

同样的证明适用于同时代入$n$个公式。因此，F1关于字母的每一条法则对所有公式都成立。由$\models \neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q)$可得$\models \neg (\varphi \wedge \psi) \leftrightarrow (\neg \varphi \vee \neg \psi)$对所有$\varphi$和$\psi$成立，从而得到$\neg (\varphi \wedge \psi) \equiv \neg \varphi \vee \neg \psi$。关于字母的法则是一种模式：只需检查一个真值表，就能证明无穷多个重言式。

逆命题不成立。公式 $(p \to q)[p/q]$ 是 $(p \to p)$，是重言式，而 $p \to q$ 不是。

## 替换

替换改变公式的一部分。取公式 $\varphi$ 及其树中的一个节点，该节点的子树给出子公式 $\psi$。用一个不在 $\varphi$ 中出现的新变量 $p$ 代替该子树，称所得公式为 $\chi$。那么 $\varphi = \chi[\psi/p]$，因为 $p$ 在 $\chi$ 中恰好出现一次，就在那个节点。把这一处 $\psi$ 换成 $\psi'$，就是构造 $\chi[\psi'/p]$。

::: proposition prop:plf-replacement (替换)
设$\chi$为一个公式，$p$为一个变量。若$\psi \equiv \psi'$，则$\chi[\psi/p] \equiv \chi[\psi'/p]$。
:::

::: proof
设 $v$ 为一个赋值。因为 $\psi \equiv \psi'$，所以 $\overline{v}(\psi) = \overline{v}(\psi')$，因此按 @lem:plf-substitution-values 由 $\psi$ 和 $\psi'$ 构造的两个赋值是同一个赋值 $w$。由引理，$\overline{v}(\chi[\psi/p]) = \overline{w}(\chi) = \overline{v}(\chi[\psi'/p])$。这对每个 $v$ 都成立。
:::

::: lean prop:plf-replacement
:::

::: example ex:plf-replacement (用德摩根定律替换)
设 $\varphi = \neg (p \wedge q) \to r$。其子公式 $\neg (p \wedge q)$等价于 $\neg p \vee \neg q$。引入新变量 $s$，令 $\chi = s \to r$，则得 $\varphi = \chi[\neg (p \wedge q)/s]$，而 @prop:plf-replacement给出 $\varphi \equiv (\neg p \vee \neg q) \to r$。@fig:plf-replacement展示了两棵树：它们仅在阴影子树处不同。
:::

::: figure fig:plf-replacement {fig=f2-plf-replacement width=0.95}
树中的替换。$\varphi$ 中的阴影子树 $\psi = \neg (p \wedge q)$ 被等价的子树 $\psi' = \neg p \vee \neg q$ 替换。树的其余部分保持不变，新的公式 $\varphi'$ 与原公式 $\varphi$ 等价。
:::

## 利用等价关系进行计算

代入与替换一起，证明了 F1 所用的公式代数。下面每一条链中的每一步，都把某个子公式换成等价的子公式。所用的等价关系是 F1 的法则（@prop:implication-as-or、@prop:stmt-laws、@prop:de-morgan-logic），其中用公式替换了字母：
$$ p \to (q \to r) \ \equiv \ \neg p \vee (\neg q \vee r) \ \equiv \ (\neg p \vee \neg q) \vee r \ \equiv \ \neg (p \wedge q) \vee r \ \equiv \ (p \wedge q) \to r . $$
因为$\equiv$是公式上的等价关系（F1 第6章），所以第一个和最后一个公式等价。第一步用了两次@prop:implication-as-or：一次用于整个公式，一次用于公式内部的$q \to r$。第2章进一步研究这种代数：它把公式的等价类看作布尔代数的元素。

::: check chk:plf-substitution
1. 计算 $((p \to q) \vee \neg p)[\neg q / p]$ 和 $((p \to q) \vee \neg p)[q/p, p/q]$。
2. 公式 $(p \to q) \vee (q \to p)$ 是重言式。把 $q$ 换成 $\psi = (r \wedge s)$ 时，@prop:plf-substitution 给出哪个重言式？
3. 用一连串替换证明 $\neg (p \to q) \equiv p \wedge \neg q$。
:::
