---
title: 初等子结构
---

同构的结构满足相同的公式（@thm:fol-isomorphism-invariance）。本节研究两个结构一致的较弱方式。两个结构可能满足相同的句子；一个子结构也可能满足与更大结构相同的公式，只是变量在子结构中取它自己的元素。这些关系是@sec:lsk-downward和@sec:lsk-upward的工具。

## 初等等价

::: definition def:lsk-elementary-equivalence (初等等价)
两个$\mathcal{L}$-结构$\mathfrak{A}$和$\mathfrak{B}$**初等等价**，记作$\mathfrak{A} \equiv \mathfrak{B}$，是指它们满足$\mathcal{L}$中相同的句子，即$\operatorname{Th}(\mathfrak{A}) = \operatorname{Th}(\mathfrak{B})$。
:::

::: lean def:lsk-elementary-equivalence
:::

由@thm:fol-isomorphism-invariance可知，同构的结构初等等价。反之不成立。@prop:lsk-nonstandard-n中的结构$\mathfrak{M}$是$\operatorname{Th}(\mathfrak{N})$的模型，所以$\operatorname{Th}(\mathfrak{N}) \subseteq \operatorname{Th}(\mathfrak{M})$。对每个句子$\sigma$，$\sigma$和$\neg \sigma$中恰有一个属于$\operatorname{Th}(\mathfrak{N})$，而$\mathfrak{M}$不同时满足二者。因此$\operatorname{Th}(\mathfrak{M}) = \operatorname{Th}(\mathfrak{N})$，而且$\mathfrak{M} \equiv \mathfrak{N}$，但$\mathfrak{M} \not\cong \mathfrak{N}$。同样的论证表明，$\operatorname{Th}(\mathfrak{A})$的模型恰好是与$\mathfrak{A}$初等等价的结构。

## 初等子结构

子结构满足与更大结构相同的无量词公式（@prop:fol-substructure-qf）。有量词时则可能不成立。设$\mathfrak{A} = (\mathbb{N}, <)$、$\mathfrak{B} = (\mathbb{Z}, <)$。则$\mathfrak{A} \subseteq \mathfrak{B}$。公式$\exists y \, (y < x)$在$\mathfrak{A}$中对$0$为假，在$\mathfrak{B}$中对$0$为真，其见证元$-1$在$\mathbb{N}$之外。

::: definition def:lsk-elementary-substructure (初等子结构)
设 $\mathfrak{A} \subseteq \mathfrak{B}$。则 $\mathfrak{A}$是$\mathfrak{B}$的**初等子结构**，记为$\mathfrak{A} \preccurlyeq \mathfrak{B}$，当且仅对每个公式$\varphi(x_1, \dots, x_n)$及所有$a_1, \dots, a_n \in A$，
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{if and only if} \quad \mathfrak{B} \models \varphi[a_1, \dots, a_n] . $$
我们也说$\mathfrak{B}$是$\mathfrak{A}$的*初等扩张*。
:::

::: lean def:lsk-elementary-substructure
:::

$n = 0$的情形表明$\mathfrak{A} \preccurlyeq \mathfrak{B}$蕴含$\mathfrak{A} \equiv \mathfrak{B}$。逆命题不成立：@exr:lsk-shifted-n给出了一个子结构，它同构于更大的结构，因而与之初等等价，却不是初等子结构。这一关系在链上表现良好。

::: proposition prop:lsk-elementary-chain (初等子结构链)
设$\mathfrak{A}$、$\mathfrak{B}$和$\mathfrak{C}$为$\mathcal{L}$-结构。

1. 如果$\mathfrak{A} \preccurlyeq \mathfrak{B}$和$\mathfrak{B} \preccurlyeq \mathfrak{C}$，那么$\mathfrak{A} \preccurlyeq \mathfrak{C}$。
2. 如果$\mathfrak{A} \preccurlyeq \mathfrak{C}$，$\mathfrak{B} \preccurlyeq \mathfrak{C}$和$\mathfrak{A} \subseteq \mathfrak{B}$，那么$\mathfrak{A} \preccurlyeq \mathfrak{B}$。
:::

::: proof
设$\varphi(x_1, \dots, x_n)$为公式，且$a_1, \dots, a_n \in A$；用$\vec{a}$记这个列表。@fig:lsk-elementary-chain说明了这一情形。对第1部分，$\mathfrak{A} \models \varphi[\vec{a}]$当且仅当$\mathfrak{B} \models \varphi[\vec{a}]$，因为$\mathfrak{A} \preccurlyeq \mathfrak{B}$；又因为这当且仅当$\mathfrak{C} \models \varphi[\vec{a}]$，因为$\vec{a}$属于$B$且$\mathfrak{B} \preccurlyeq \mathfrak{C}$。对第2部分，$\mathfrak{A} \models \varphi[\vec{a}]$和$\mathfrak{B} \models \varphi[\vec{a}]$都成立，当且仅当$\mathfrak{C} \models \varphi[\vec{a}]$。此外，$\mathfrak{A} \subseteq \mathfrak{B}$已给出。
:::

::: figure fig:lsk-elementary-chain {fig=f2-lsk-elementary-chain width=0.9}
链$\mathfrak{A} \preccurlyeq \mathfrak{B} \preccurlyeq \mathfrak{C}$作为层层嵌套的论域。公式$\varphi(x)$带参数值$a \in A$时，在三个结构中真值相同。公式带参数值$b \in B \setminus A$时，在$\mathfrak{B}$和$\mathfrak{C}$中真值相同，而$\mathfrak{A}$不能在$b$处求值。
:::

## 塔斯基–沃特检验

$\mathfrak{A} \preccurlyeq \mathfrak{B}$的定义涉及$\mathfrak{A}$中的真值。下面的检验只涉及$\mathfrak{B}$中的真值。因此，在还不知道$A$上的结构时，它就可用于$B$的子集$A$。

::: theorem thm:lsk-tarski-vaught (塔斯基–沃特检验)
设$\mathfrak{A} \subseteq \mathfrak{B}$。则$\mathfrak{A} \preccurlyeq \mathfrak{B}$当且仅当：对每个公式$\varphi(x_1, \dots, x_n, y)$和所有$a_1, \dots, a_n \in A$，若$\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$，则存在$b \in A$使$\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$成立。
:::

我们把@thm:lsk-tarski-vaught中的条件称为**塔斯基–沃特检验**。@fig:lsk-tarski-vaught说明了它。

::: proof
设$\mathfrak{A} \preccurlyeq \mathfrak{B}$且$\mathfrak{B} \models \exists y \, \varphi[\vec{a}]$。则$\mathfrak{A} \models \exists y \, \varphi[\vec{a}]$，所以$\mathfrak{A} \models \varphi[\vec{a}, b]$对某个$b \in A$成立；又因$\mathfrak{A} \preccurlyeq \mathfrak{B}$，$\mathfrak{B} \models \varphi[\vec{a}, b]$成立。

反过来，设检验成立。对$\varphi$中联结词和量词的个数作归纳，证明对所有$A$中的$\vec{a}$，$\mathfrak{A} \models \varphi[\vec{a}]$当且仅当$\mathfrak{B} \models \varphi[\vec{a}]$。对原子公式$\varphi$，这就是@prop:fol-substructure-qf。联结词的情形由@def:fol-satisfaction的条款和归纳假设推出。设$\varphi$为$\exists y \, \psi(\vec{x}, y)$。若$\mathfrak{A} \models \varphi[\vec{a}]$，则对某个$b \in A$有$\mathfrak{A} \models \psi[\vec{a}, b]$，由归纳假设得$\mathfrak{B} \models \psi[\vec{a}, b]$，故$\mathfrak{B} \models \varphi[\vec{a}]$。若$\mathfrak{B} \models \varphi[\vec{a}]$，则检验给出$b \in A$，且$\mathfrak{B} \models \psi[\vec{a}, b]$。由归纳假设得$\mathfrak{A} \models \psi[\vec{a}, b]$，故$\mathfrak{A} \models \varphi[\vec{a}]$。设$\varphi$为$\forall y \, \psi(\vec{x}, y)$。则$\mathfrak{B} \models \varphi[\vec{a}]$不成立，当且仅当$\mathfrak{B} \models \exists y \, \neg \psi[\vec{a}]$。对$\neg \psi$应用检验，这当且仅当对某个$b \in A$有$\mathfrak{B} \models \neg \psi[\vec{a}, b]$。由归纳假设，这当且仅当对某个$b \in A$有$\mathfrak{A} \models \neg \psi[\vec{a}, b]$，即$\mathfrak{A} \models \varphi[\vec{a}]$不成立。
:::

::: lean thm:lsk-tarski-vaught
:::

::: figure fig:lsk-tarski-vaught {fig=f2-lsk-tarski-vaught width=0.9}
塔斯基–沃特检验。论域$A$是$B$的一部分。对$A$中的参数$\vec{a}$，公式$\varphi(\vec{a}, y)$在$B$中有见证元（圆点）。该检验要求其中至少有一个属于$A$，正如实心圆点那样。如果所有见证元都在$A$之外，就像公式$\exists y \, (y < x)$在$\mathbb{N} \subseteq \mathbb{Z}$中关于$0$那样，那么$\mathfrak{A}$不是初等子结构。
:::

::: example ex:lsk-q-in-r (实数中的有理数)
设$\mathfrak{A} = (\mathbb{Q}, <)$和$\mathfrak{B} = (\mathbb{R}, <)$。我们用检验证明$\mathfrak{A} \preccurlyeq \mathfrak{B}$。设$a_1 < \dots < a_n$为有理数，并设对实数$b$有$\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$。若$b$是某个$a_k$，则它属于$\mathbb{Q}$。否则，$b$落在$a_1, \dots, a_n$把直线切出的某个开区间内。在该区间内取有理数$q$。设$h \colon \mathbb{R} \to \mathbb{R}$在该区间外是恒等映射，在区间内，$h$在$b$两侧分别是线性的，且满足$h(b) = q$，端点相同。对第一个和最后一个区间，$h$在$b$的无界一侧是平移。于是$h$是递增双射，从而是从$\mathfrak{B}$到$\mathfrak{B}$的同构，且$h(a_k) = a_k$。由@thm:fol-isomorphism-invariance得$\mathfrak{B} \models \varphi[a_1, \dots, a_n, q]$。所以检验成立，见证元为$q \in \mathbb{Q}$。
:::

## 初等嵌入

::: definition def:lsk-elementary-embedding (初等嵌入)
设$\mathfrak{A}$和$\mathfrak{B}$为$\mathcal{L}$-结构。从$\mathfrak{A}$到$\mathfrak{B}$的**初等嵌入**是函数$h \colon A \to B$，使得对每个公式$\varphi(x_1, \dots, x_n)$及所有$a_1, \dots, a_n \in A$，
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{if and only if} \quad \mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)] . $$
:::

::: lean def:lsk-elementary-embedding
:::

初等嵌入是单射：将定义用于$x_1 = x_2$。由原子公式$c = x_1$、$f(x_1, \dots, x_n) = x_{n + 1}$和$R(x_1, \dots, x_n)$可知，像$h[A]$是$\mathfrak{B}$的一个子结构的论域，并且$h$是从$\mathfrak{A}$到该子结构的同构映射。像$\mathfrak{B}$的一个初等子结构。反过来，初等子结构的包含映射是初等嵌入，每个同构映射也是初等嵌入。因此，初等嵌入就是到某个初等子结构上的同构。超幂给出初等嵌入。

::: proposition prop:lsk-diagonal (对角嵌入)
设$\mathfrak{B}$为一个$\mathcal{L}$-结构，$U$是$I$上的超滤子。将$b$映射到常值函数类（其值为$b$）的映射$d \colon B \to B^I / U$是$\mathfrak{B}$到$\mathfrak{B}^I / U$的一个初等嵌入。
:::

::: proof
设$\varphi(x_1, \dots, x_n)$为一个公式，$b_1, \dots, b_n \in B$，并设$\hat{b}_k$为取值$b_k$的常值函数。在每一列$i$中，结构为$\mathfrak{B}$，取值为$b_1, \dots, b_n$。所以，若$\mathfrak{B} \models \varphi[b_1, \dots, b_n]$，则$\| \varphi[\hat{b}_1, \dots, \hat{b}_n] \|$为$I$；否则为$\emptyset$。由@thm:lsk-los可知，$\mathfrak{B}^I / U \models \varphi[d(b_1), \dots, d(b_n)]$当且仅当$\mathfrak{B} \models \varphi[b_1, \dots, b_n]$。
:::

::: lean prop:lsk-diagonal
:::

在@ex:lsk-ultrapower-n中，$d(n)$是词语数字$\bar{n}$所表示的数，因此自然数的像构成$\mathfrak{M}$的一个初等子结构，与$\mathfrak{N}$同构。同样地，实数域$\mathfrak{R}$可以初等嵌入到@sec:lsk-ultraproducts的超幂中，该超幂包含无穷小元素$\varepsilon$。

::: check chk:lsk-elementary
1. $(\mathbb{N}, <)$与$(\mathbb{Z}, <)$是否初等等价？给出一个句子来说明答案。
2. 设$\mathfrak{A} \subseteq \mathfrak{B}$，且$\mathfrak{A} \preccurlyeq \mathfrak{B}$。又设$A$为有限集。证明$A = B$。在$A$的元素$a_1, \dots, a_n$处使用公式$\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$。
3. 在@ex:lsk-q-in-r中，当$a_1 = 1$且$a_2 = 2$时，哪个区间包含$b = \sqrt{2}$？写出一个映射$h$，满足$h(\sqrt{2}) = \tfrac{3}{2}$。
:::
