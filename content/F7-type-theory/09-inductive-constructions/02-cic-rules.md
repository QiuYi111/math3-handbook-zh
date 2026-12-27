---
title: 规则
---

演算的判断在左边有两部分。上下文$\Gamma$存放局部变量，如第7章所述。全局环境存放常量，包括它们的类型；对定义而言，还包括它的值。

::: definition def:cic-environment (全局环境) {lean="none: this library has only environments for a fragment with Nat built in, not inductive declarations"}
一个**全局环境**$\mathcal{E}$是有限个声明的列表，每个声明属于三种类型之一：

1. 一个公理 $c : A$；
2. 一个定义 $c : A := t$；
3. 一个类型构造器$T$的归纳声明，连同它的构造器，如@def:indt-declaration所示。它为每个构造器$c$添加常量$T$、$T.c$，以及递归子$T.\mathrm{rec}$。

每个名字至多声明一次，且每个声明只使用在它之前声明的常量。如果对每个声明，$A$都是一个类型，$t : A$在它之前的环境中成立，并且每个归纳声明在那里都满足@def:cic-inductive，那么这个环境就是良构的。
:::

环境中的常量都有闭类型，所以常量可以在每个上下文中使用。定义$c : A := t$给出δ步$c \to_\delta t$。

::: definition def:cic-judgement (规则) {lean="none: this library has only a fragment with simple types, not the sorts and the dependent types of the book"}
排序是$\mathrm{Sort}\,u$，其中$u = 0, 1, 2, \dots$，并且$\mathrm{Prop} = \mathrm{Sort}\,0$，$\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$。当$v > 0$时，令$\mathrm{imax}(u, 0) = 0$，$\mathrm{imax}(u, v) = \max(u, v)$。项是@def:dept-pts中的项，再加上常量：
$$ t ::= x \mid c \mid \mathrm{Sort}\,u \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t. $$
判断$\mathcal{E}; \Gamma \vdash t : A$由以下规则给出
$$ \dfrac{}{\mathcal{E}; \Gamma \vdash \mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)}\ \mathrm{sort} \qquad \dfrac{x : A \in \Gamma}{\mathcal{E}; \Gamma \vdash x : A}\ \mathrm{var} \qquad \dfrac{(c : A) \in \mathcal{E}}{\mathcal{E}; \Gamma \vdash c : A}\ \mathrm{const} $$
$$ \begin{gathered} \dfrac{\mathcal{E}; \Gamma \vdash A : \mathrm{Sort}\,u \quad \mathcal{E}; \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,(\mathrm{imax}(u, v))}\ \Pi \\[8pt] \dfrac{\mathcal{E}; \Gamma, x : A \vdash b : B \quad \mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,u}{\mathcal{E}; \Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \lambda \end{gathered} $$
$$ \dfrac{\mathcal{E}; \Gamma \vdash f : \Pi x{:}A.B \quad \mathcal{E}; \Gamma \vdash a : A}{\mathcal{E}; \Gamma \vdash f\,a : B[x := a]}\ \mathrm{app} \qquad \dfrac{\mathcal{E}; \Gamma \vdash t : A \quad \mathcal{E}; \Gamma \vdash B : \mathrm{Sort}\,u \quad A \equiv B}{\mathcal{E}; \Gamma \vdash t : B}\ \mathrm{conv} $$
其中$\mathcal{E}$是良构的，$\Gamma$是$\mathcal{E}$中的良构上下文，且$(c : A) \in \mathcal{E}$表示$\mathcal{E}$以类型$A$声明$c$。转换$\equiv$是项上包含以下内容的最小同余关系

1. β步$(\lambda x{:}A.b)\,a \to_\beta b[x := a]$；
2. 对$\mathcal{E}$的每个定义$c : A := t$，δ步$c \to_\delta t$；
3. $\mathcal{E}$的递归子的ι步，如@def:indt-recursor所示；
4. η方程$\lambda x{:}A.f\,x \equiv f$，其中$x$在$f$中不是自由变量。
:::

排序、Π、λ和应用的规则，就是纯类型系统中以排序$\mathrm{Sort}\,u$、公理$\mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)$和规则$(u, v, \mathrm{imax}(u, v))$构成的规则。Π的规则有两种情况。如果$B$是命题，那么$v = 0$，且无论$A$是什么排序，$\Pi x{:}A.B$都是命题：这就是`Prop`的非直谓性，即构造演算的规则$(\square, *)$。否则，层级取最大值，`Prop`以上的层级是直谓的：$\Pi x{:}\mathrm{Type}.\,x$的类型是$\mathrm{Type}\,1$，而不是$\mathrm{Type}$。公理$\mathrm{Sort}\,u : \mathrm{Sort}\,u$会导致吉拉德悖论，第10章将构造这个悖论。

每个ι步都是递归子在构造器上的一次计算。对于`Nat`的递归子，其动机为$M$，各情形为$z$和$s$，两个步为
$$ \mathrm{Nat.rec}\,M\,z\,s\,\mathrm{Nat.zero} \to_\iota z, \qquad \mathrm{Nat.rec}\,M\,z\,s\,(\mathrm{Nat.succ}\,n) \to_\iota s\,n\,(\mathrm{Nat.rec}\,M\,z\,s\,n). $$
η方程是Lean中转换的一部分，它使$\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$等于$\mathrm{Nat.succ}$。它不是重写关系$\to$的一步：在本章中，$\to$是$\to_\beta$、$\to_\delta$和$\to_\iota$的并集，而$\twoheadrightarrow$是它的自反传递闭包。@fig:cic-conversion用一个例子展示了这四种关系。

::: figure fig:cic-conversion {fig=f7-cic-conversion width=1.0}
用一个例子说明四种转换，其中`Nat.add`是@eq:cic-add的定义add。η方程把`Nat.succ`变成一个λ项。一个δ步展开`Nat.add`，两个β步把实参放到位置上，然后递归子通过一个ι步、两个β步和一个ι步在$1 = \mathrm{Nat.succ}\,0$上计算。内核打印出相同的步骤。
:::

本章中，$\mathrm{add}$的定义是
$$ \mathrm{add} : \mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat} := \lambda (n\,m : \mathrm{Nat}).\,\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,n\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,m, $$ {#eq:cic-add}
它递归于其第二个参数，如同Lean中的`Nat.add`一样。一个δ步、两个β步和一个ι步得到$\mathrm{add}\,n\,0 \twoheadrightarrow n$，因此得到$\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{add}\,n\,0)\,n \equiv \mathrm{Eq}\,\mathrm{Nat}\,n\,n$。项$\mathrm{add}\,0\,n$处于停滞状态：其递归器等待$n$为一个构造子。

::: check chk:cic-rules
1. $\Pi A{:}\mathrm{Prop}.\,A$具有哪个排序，$\Pi A{:}\mathrm{Type}.\,A$具有哪个排序？
2. 写出把$\mathrm{add}\,2\,0$变成$2$的步骤。
:::
