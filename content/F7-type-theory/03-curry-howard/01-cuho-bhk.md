---
title: 证明作为构造
---

本节提出本章所依据的理解：证明是一种构造。按这种理解，排中律没有证明，剩下的逻辑是F2的直觉主义逻辑。

## 布劳威尔、赫伊廷和柯莫罗夫的阅读

在经典逻辑中，一个公式要么为真，要么为假，而证明则说明它是哪一种。布劳威尔不接受这种观点用于关于无限集合的陈述：要断言存在具有某种性质的数，他要求给出找到它的方法。赫伊廷和柯莫罗夫按这种观点逐一写下了各种联结词的证明是什么 [@kolmogorov1932]。

::: definition def:cuho-bhk (BHK解释)
**BHK解释**通过归纳法对公式定义了公式的证明是什么。

1. $A \wedge B$的证明是由$A$的一个证明和$B$的一个证明组成的一对。
2. $A \vee B$的证明是$A$的证明或$B$的证明，并附带说明是哪一种的信息。
3. $A \to B$的证明是一种方法，它将每一个$A$的证明转化为一个$B$的证明。
4. 没有$\bot$的证明。

原子公式的证明暂不规定，它取决于原子所表达的内容。因为$\neg A$就是$A \to \bot$，所以$\neg A$的证明是一种方法，它把$A$的每一个证明转化为$\bot$的证明，从而表明$A$没有证明。
:::

::: lean def:cuho-bhk
:::

第3条中的“方法”一词没有精确界定，所以这个定义只是指导性的，而不是F2对真所给出的那种数学定义。本章其余部分用另一种方式使它精确。方法就是带类型的λ项，$A \wedge B$的证明是$\langle M, N \rangle$这一对。$A \vee B$的证明是项$\operatorname{inl}_B M$或$\operatorname{inr}_A N$，它携带哪一侧成立的信息。这些项在@sec:cuho-correspondence中定义。

## 这种理解下的一些公式

取$A \to (B \to A)$。证明是一种方法：它接受$A$的证明$a$，并返回$B \to A$的证明，也就是一种接受$B$的证明并返回$A$的证明的方法。忽略输入直接返回$a$的方法即可。按第2章的记号，它是$\lambda a{:}A.\lambda b{:}B.a$，即带类型的组合子$K$。

取$A \to \neg \neg A$，即$A \to ((A \to \bot) \to \bot)$。给定$A$的证明$a$，我们需要一种方法，把$A \to \bot$的证明$k$转化为$\bot$的证明；把$k$作用于$a$即可。因此，方法是$\lambda a{:}A.\lambda k{:}\neg A.k\,a$。

现在取$A \vee \neg A$。证明是$A$的证明或$\neg A$的证明，并附带是哪一种的信息。对一般的$A$，我们两种证明都没有。假设$A$表示某个数具有一种可对每个数逐一检验的性质。那么$A$的证明就是具有该性质的数，$\neg A$的证明则是一种驳斥每个候选数的方法。对所有这类$A$成立的$A \vee \neg A$的证明将能判定每一个这样的问题，但目前没有已知方法能做到这一点。所以BHK理解不给出排中律的证明，也 不给出$\neg \neg A \to A$的证明。要把$\neg A$的反证转化为$A$的证明，方法必须从“没有见证会导出矛盾”这一知识出发产生一个见证。

公式$\neg \neg (A \vee \neg A)$不同。给定$\neg (A \vee \neg A)$的证明$k$，我们需要$\bot$的证明。一种方法若把$A$的证明$a$转化为$k(\operatorname{inl} a)$（即$\bot$的证明），它就是$\neg A$的证明。然后把这个方法作用于$\operatorname{inr}$，便得到$A \vee \neg A$的证明；再把$k$作用于它，就得到$\bot$的证明。所以排中律的双重否定有证明，而排中律本身没有。相应的项是$\lambda k{:}\neg(A \vee \neg A).k(\operatorname{inr}_A(\lambda a{:}A.k(\operatorname{inl}_{\neg A} a)))$。

## 直觉逻辑

F2用规则来定义直觉逻辑：不使用RAA规则的推导就是直觉推导，$\Gamma \vdash_{\mathrm{i}} A$表示$A$的直觉推导其未消去的假设都在$\Gamma$中（@def:pnd-intuitionistic）。剩下的九条规则是@fig:pnd-rule-chart中去掉RAA后的规则。RAA不符合BHK理解，原因就是上面针对$\neg \neg A \to A$给出的理由。

F2用三值真值表证明了$\nvdash_{\mathrm{i}} p \vee \neg p$、$\nvdash_{\mathrm{i}} \neg\neg p \to p$和$\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$不可推导（@prop:psc-peirce-not-intuitionistic）。这样的表并不适用于所有不可推导的公式。本章给出两种适用的方法：在@sec:cuho-inhabitation中为不含$\vee$的公式搜索证明项，以及用克里普克模型处理所有公式（@sec:cuho-kripke）。

本章的公式是F2的公式，由变量$p$、$q$、$r$、……和$\bot$用$\wedge$、$\vee$、$\to$构建而成，其中$\neg A$就是$A \to \bot$。我们用字母$A$、$B$、$C$表示公式，正如第2章用字母表示类型那样，因为它们将成为类型。$\to$向右结合，$\vee$的结合比$\wedge$更紧，而两者都结合得比$\to$更紧，所以$p \wedge q \to q \wedge p$就是$(p \wedge q) \to (q \wedge p)$。
