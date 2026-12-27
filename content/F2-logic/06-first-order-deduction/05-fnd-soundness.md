---
title: 可靠性
---

本章的规则经过挑选，使得它们能保持真值。本节就来证明这一点。这个证明就是把@thm:psc-soundness的证明中的真值指派换成结构和赋值，再加上每条新规则的一种情形。${\forall}\mathrm{I}$和${\exists}\mathrm{E}$的情形说明了特征变量条件的作用。

::: theorem thm:fnd-soundness (一阶逻辑的可靠性)
对于每组公式$\Gamma$和每条一阶语言的公式$\varphi$：若$\Gamma \vdash \varphi$，则$\Gamma \models \varphi$。
:::

这就是**一阶逻辑的可靠性定理**。关系$\models$就是@def:fol-consequence所定义的关系：每一个满足$\Gamma$中所有公式的结构和赋值，都满足$\varphi$。对于一个由语句组成的集合$T$和一个语句$\sigma$，该定理说明：由$T \vdash \sigma$可以推出$T$的每个模型都是$\sigma$的模型。

::: proof
对于推导$D$，设$\mathrm{Open}(D)$为它的开放假设组成的集合。我们对推导作归纳（@lem:pnd-induction-derivations），来证明一个更强的结论：对每个结论为$\varphi$的一阶推导$D$，都有$\mathrm{Open}(D) \models \varphi$。于是$\Gamma \vdash \varphi$给出一个推导，满足$\mathrm{Open}(D) \subseteq \Gamma$，从而$\Gamma \models \varphi$成立。

固定一个结构$\mathfrak{A}$和一个赋值$s$，它们满足$\mathrm{Open}(D)$的每个公式。假设$\varphi$是满足的，因为它在$D$中是开放的。对于第3章的规则，各种情形与@thm:psc-soundness的证明相同，只是把“在$v$下的值是$1$”换成“$\mathfrak{A}$和$s$满足”。新增规则的情形如下。

${\forall}\mathrm{E}$和${\exists}\mathrm{I}$。这两条规则就是把@cor:fol-instance的两部分当作规则来读。对于${\forall}\mathrm{E}$，归纳假设给出$\mathfrak{A} \models \forall x \, \varphi [s]$，再由第一部分得到$\mathfrak{A} \models \varphi[t/x] [s]$。${\exists}\mathrm{I}$的情形以同样的方式使用第二部分。

${\forall}\mathrm{I}$设推导$D$的最后一步是由关于$\varphi$的推导$D'$用规则${\forall}\mathrm{I}$得到的，因此$\mathrm{Open}(D) = \mathrm{Open}(D')$。任取$a \in A$。由特征变量条件，$x$在任何一个$\gamma \in \mathrm{Open}(D')$中都不是自由的，所以$s$和$s(x \mid a)$在$\operatorname{FV}(\gamma)$上一致，从而@thm:fol-coincidence给出$\mathfrak{A} \models \gamma [s(x \mid a)]$。对$D'$取赋值$s(x \mid a)$，由归纳假设得到$\mathfrak{A} \models \varphi [s(x \mid a)]$。这对每个$a$都成立，因此$\mathfrak{A} \models \forall x \, \varphi [s]$。@fig:fnd-soundness-step说明了这一步。

${\exists}\mathrm{E}$设$D$以${\exists}\mathrm{E}$为终结，来自$D_1$对$\exists x \, \varphi$的推导，以及来自$D_2$对$\psi$的推导，其中该步骤消解了$\varphi$。由$D_1$关于$\mathfrak{A} \models \exists x \, \varphi [s]$的归纳假设可知，$\mathfrak{A} \models \varphi [s(x \mid a)]$成立，且存在$a \in A$使得其成立。$D_2$的每一个其他开放假设$\gamma$在$D$中仍为开放的，且$x$在其中不自由，因此@thm:fol-coincidence推出$\mathfrak{A} \models \gamma [s(x \mid a)]$。对$D_2$的归纳假设结合赋值$s(x \mid a)$可得$\mathfrak{A} \models \psi [s(x \mid a)]$。由于$x$在$\psi$中不自由，故@thm:fol-coincidence推出$\mathfrak{A} \models \psi [s]$。

${=}\mathrm{I}$. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$，所以 $\mathfrak{A} \models t = t \, [s]$。

${=}\mathrm{E}$. 归纳假设给出$\mathfrak{A} \models t = u \, [s]$和$\mathfrak{A} \models \varphi[t/x] [s]$。令$b = t^{\mathfrak{A}}[s]$，它也等于$u^{\mathfrak{A}}[s]$。两次使用@thm:fol-substitution，
$$ \mathfrak{A} \models \varphi[t/x] [s] \iff \mathfrak{A} \models \varphi [s(x \mid b)] \iff \mathfrak{A} \models \varphi[u/x] [s] . $$
所以 $\mathfrak{A} \models \varphi[u/x] [s]$。
:::

::: lean thm:fnd-soundness
:::

::: figure fig:fnd-soundness-step {fig=f2-fnd-soundness-step width=0.9}
下面考察@thm:fnd-soundness的证明中${\forall}\mathrm{I}$的情形。左图：从$\varphi$到$\forall x \, \varphi$的一步，其开放假设为$\Gamma$，下方标有特征变量条件。右图：赋值$s$满足$\Gamma$；由于$x$在$\Gamma$中不自由，$s(x \mid a)$也满足（重合引理）。归纳假设在每个$a$的$s(x \mid a)$下给出$\varphi$，而$\forall$的条款在$s$下给出$\forall x \, \varphi$。
:::

缺少这个条件时，带特征变量的两个情形会失效，这也是必然的，因为@fig:fnd-faulty-forall和@ex:fnd-exists-faulty会得出错误的结论。在${\forall}\mathrm{I}$的情形中，开放假设$\gamma$含自由出现的$x$，它可能在$s$下成立而在$s(x \mid a)$下失效，此时归纳假设对$s(x \mid a)$不提供任何信息。在${\exists}\mathrm{E}$的情形中，结论$\psi$在$s(x \mid a)$下对某个见证$a$成立；当$x$在$\psi$中自由出现时，这并不能说明$s$。

## 证明推导不存在

可靠性（soundness）把一个关于所有推导的问题转化为一个关于单个结构的问题。

::: corollary cor:fnd-countermodel (反模型)
若结构$\mathfrak{A}$和赋值$s$满足$\Gamma$的每个公式，但不满足$\varphi$，则$\Gamma \nvdash \varphi$。特别地，$\nvdash \bot$。
:::

::: proof
若$\Gamma \vdash \varphi$，则由@thm:fnd-soundness得$\Gamma \models \varphi$；这时$\mathfrak{A}$和$s$就会满足$\varphi$。对于$\nvdash \bot$，任取一个结构和任意一个赋值。
:::

::: lean cor:fnd-countermodel
:::

本章的例子展示了三种用途。第一，$P(x) \nvdash \forall x \, P(x)$：在@fig:fnd-faulty-forall的结构中取$s(x) = 0$，假设成立而结论不成立。第二，$\exists x \, P(x) \wedge \exists x \, Q(x) \nvdash \exists x \, (P(x) \wedge Q(x))$，用的是@sec:fnd-exists中以$P = \{0\}$和$Q = \{1\}$为解释的结构。第三，$\forall y \, \exists x \, R(x, y) \nvdash \exists x \, \forall y \, R(x, y)$，由@fig:fnd-exchange得出。在每种情况下，找不到推导只是一个提示，反模型才是证明。

@thm:fnd-soundness的逆命题是哥德尔完备性定理，即第7章的主题：若$\Gamma \models \varphi$，则$\Gamma \vdash \varphi$。有了它，一个公式要么有推导，要么有反模型。与命题逻辑不同，没有算法能判定是哪一种；只有推导能由程序列出。

::: check chk:fnd-soundness
1. 对@ex:fnd-exists-faulty的推导，${\exists}\mathrm{E}$情形的哪一步失效了？
2. 给出一个结构和赋值，说明$\exists x \, P(x) \nvdash P(x)$。
3. 在${=}\mathrm{E}$的情形中，为什么$t$和$u$在$\varphi$中必须对$x$可代入？
:::
