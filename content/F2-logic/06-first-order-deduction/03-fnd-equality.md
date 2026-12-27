---
title: 相等
---

符号$=$属于每一种一阶语言，每个结构都把它解释为同一性（@def:fol-satisfaction）。所以它的规则像联结词的规则一样，也属于逻辑。有两条规则就够了：每个项等于自身，并且相等的项可以互相替换。

::: definition def:fnd-equality-rules (相等规则)
设$t$和$u$是项，$x$是变量，$\varphi$是公式，其中$t$和$u$都可代入$x$。

1. 规则${=}\mathrm{I}$没有前提，结论是$t = t$。
2. 规则${=}\mathrm{E}$由$t = u$和$\varphi[t/x]$推出$\varphi[u/x]$。

$$ \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I} \qquad \dfrac{t = u \quad \varphi[t/x]}{\varphi[u/x]}\ {=}\mathrm{E} $$
这两条规则是**相等规则**。
:::

::: lean def:fnd-equality-rules
:::

在${=}\mathrm{E}$中，公式$\varphi$用$x$标出$u$替换$t$的位置。其余出现的$t$可以保留。@fig:fnd-equality展示了一步：由$y = z$和$f(y) \cdot y = e$，取公式$\varphi$即$f(x) \cdot y = e$，规则给出$f(z) \cdot y = e$。只有$f$下方的叶$y$发生变化。

::: figure fig:fnd-equality {fig=f2-fnd-equality width=0.95}
规则${=}\mathrm{E}$相当于改变项树的一个叶。公式$\varphi$（这里是$f(x) \cdot y = e$）在要改变的叶处含有$x$。它的两个实例是前提$\varphi[y/x]$和结论$\varphi[z/x]$。第二个叶$y$在$\varphi$中没有被标记，所以保持不变。
:::

$\varphi$的条件排除了捕获，如${\forall}\mathrm{E}$所示。由$x = y$和$\forall y \, P(x)$，带标记$z$的公式$\varphi = \forall y \, P(z)$会给出$\forall y \, P(y)$。项$y$不能代入$\varphi$中的$z$，所以这一步不允许。这是对的：在解释为$\{0, 1\}$和$P = \{0\}$的结构中，在$x = y = 0$下，两个前提都为真，而$\forall y \, P(y)$为假。

::: proposition prop:fnd-equality-derived (对称性、传递性和同余)
对所有项$t$、$u$、$v$、$t_1, \dots, t_n$和$u_1, \dots, u_n$，每个函数符号$f$以及每个元数为$n$的关系符号$R$：

1. $t = u \vdash u = t$;
2. $t = u, u = v \vdash t = v$;
3. $t_1 = u_1, \dots, t_n = u_n \vdash f(t_1, \dots, t_n) = f(u_1, \dots, u_n)$;
4. $t_1 = u_1, \dots, t_n = u_n, R(t_1, \dots, t_n) \vdash R(u_1, \dots, u_n)$.
:::

::: proof
设$x$是不出现在这些项中的变量。第 1 部分中，设$\varphi$为$x = t$。那么$\varphi[t/x]$就是$t = t$，这由${=}\mathrm{I}$给出，而$\varphi[u/x]$就是$u = t$：
$$ \dfrac{t = u \qquad \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I}}{u = t}\ {=}\mathrm{E} $$
第 2 部分中，令$\varphi$为$t = x$。由$u = v$和$\varphi[u/x]$（即$t = u$），规则给出$\varphi[v/x]$，即$t = v$。第 3 部分中，先用${=}\mathrm{I}$得到$f(t_1, \dots, t_n) = f(t_1, \dots, t_n)$，然后在每一步替换右侧的一个论元。第$i$步使用$t_i = u_i$和公式$f(t_1, \dots, t_n) = f(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$。经过$n$步，右侧成为$f(u_1, \dots, u_n)$。第 4 部分用$R(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$和前提$R(t_1, \dots, t_n)$做同样的处理。这里没有公式带有量词，所以每个项都可代入。
:::

::: lean prop:fnd-equality-derived
:::

所以$=$是函数符号和关系符号都保持的等价关系，这就是这些规则所能说明的全部。第七章利用了这一点：它构造的结构中，$=$先被当作这种等价关系，然后再变成同一性。

## 一阶推导

现在可以把这些规则汇总起来。

::: definition def:fnd-derivable (一阶推导)
设$\mathcal{L}$是一阶语言。**一阶推导**是@def:pnd-derivation的推导，其中的公式都是$\mathcal{L}$的公式，每一步都是@fig:pnd-rule-chart、@def:fnd-forall-rules、@def:fnd-exists-rules或@def:fnd-equality-rules中某条规则的实例并满足其条件。它的开放假设就是@def:pnd-open-assumption的开放假设。对公式集合$\Gamma$和$\mathcal{L}$的公式$\varphi$，$\Gamma \vdash \varphi$表示存在一个一阶推导，其结论是$\varphi$，且所有开放假设都在$\Gamma$中。
:::

::: lean def:fnd-derivable
:::

@fig:fnd-quantifier-rules画出了六条新规则。对推导作归纳（@lem:pnd-induction-derivations）的方法对一阶推导也有效，只是每条新规则多一种情况。弱化（@prop:pnd-weakening）用同样的证明成立，因为从$\Gamma$出发的推导也是从每个更大集合出发的推导。@prop:pnd-move-assumption的证明只用到${\to}\mathrm{I}$和${\to}\mathrm{E}$，它们没有条件，所以$\Gamma \cup \{\varphi\} \vdash \psi$当且仅当$\Gamma \vdash \varphi \to \psi$。切割随之成立：由$\Gamma \vdash \varphi$和$\Delta \cup \{\varphi\} \vdash \psi$得到$\Delta \vdash \varphi \to \psi$，再由${\to}\mathrm{E}$得到$\Gamma \cup \Delta \vdash \psi$。把$\varphi$的推导嫁接到叶$\varphi$上也行得通，但这可能破坏这些叶下方的某个条件，而这条途径避开了这个问题。第三章的导出规则，例如排中律（@prop:pnd-excluded-middle），对所有一阶公式都成立。

::: figure fig:fnd-quantifier-rules {fig=f2-fnd-quantifier-rules width=0.95}
关于$\forall$、$\exists$和$=$的规则，采用@fig:pnd-rule-chart的布局，每条规则的条件写在它下面。两个特征变量条件用颜色标出。
:::

::: check chk:fnd-equality
1. 推导$x = y \vdash f(f(x)) = f(f(y))$和$t = u, u = v \vdash v = t$。
2. 哪些公式$\varphi$能给出从$x = y$和$R(x, x)$到$R(x, y)$的步骤，哪些能给出$R(y, y)$？
3. 推导$\vdash \forall x \, \exists y \, (x = y)$。
:::
