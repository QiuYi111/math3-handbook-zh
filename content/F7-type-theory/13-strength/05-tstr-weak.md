---
title: 较弱的类型理论
---

在@fig:tstr-opening的阶梯上，位于Lean下方的是宇宙更少、没有非直谓的`Prop`，或者没有宇宙的类型理论。本节介绍其中几种，并陈述阿克泽尔在类型论中解释集合论的方法。

## 没有宇宙的类型论

马丁-洛夫类型论包含Π类型、Σ类型、和类型、等同类型、自然数、单位类型和空类型[@martinlof1984]。通过“命题即类型”的解读，可以在其中解释海廷算术，也就是直觉主义形式的皮亚诺算术，但不包括皮亚诺第四条公理。这种解读把$\forall$读作Π，把$\exists$读作Σ，把$\vee$读作和类型，把$=$读作等同类型。归纳公理变成`Nat`的递归子，其动机是一个类型族。史密斯证明了没有宇宙的理论无法证明第四条公理$\neg(0 = n + 1)$[@smith1988]。有了宇宙$U$，在$n$上递归就定义了$U$中的一个类型族：它在$0$处是单位类型，在$n + 1$处是$\bot$。于是，对$0 = n + 1$的一个证明就能把单位类型的元素送到$\bot$。因此，这种解释需要一个宇宙，或者把第四条公理作为新规则。

宇宙增加了强度。以$U$为底的W类型给出良基树，其分支由任意小类型索引。有了$U$和W类型，该理论就能证明二阶算术的一个强经典子系统是一致的，该子系统具有$\Delta^1_2$概括和横截归纳[@griffor1994]。所有这些理论都是直谓的：没有类型会量化它自身所属的宇宙。F13用序数来衡量它们。Lean则具有非直谓的`Prop`，而System F早已表明它很强（@thm:girsn-unprovable）。

## 阿克泽尔的集合

阿克泽尔把构造性集合论解释在带有一个宇宙$U$和W类型的马丁-洛夫类型论中[@aczel1978]。一个集合是一棵良基树：一个属于$U$的类型$A$，表示分支，并且每个分支下有一个集合。集合的类型就是@def:indt-w-type的W类型。
$$ V = \mathrm{W}_{A : U}\,A , \qquad \mathrm{sup}\,A\,f : V \quad \text{for } A : U \text{ and } f : A \to V . $$ {#eq:tstr-aczel-v}
集合相等通过对两棵树同时递归定义。两个集合$\mathrm{sup}\,A\,f$和$\mathrm{sup}\,B\,g$相等，是指每个$f\,a$都等于某个$g\,b$，并且每个$g\,b$都等于某个$f\,a$。当$x$等于某个$g\,b$时，$x \in \mathrm{sup}\,B\,g$成立。图@fig:tstr-aczel展示了三个集合。

::: figure fig:tstr-aczel {fig=f7-tstr-aczel width=1.0}
阿克泽尔解释中的集合是良基树。空集是$\mathrm{sup}\,\bot\,f$，是一个没有分支的根。集合$\{\emptyset\}$有一个分支，由单位类型索引，指向空集。集合$\{\emptyset, \{\emptyset\}\}$有两个分支，由`Bool`索引。分支的次序无关紧要，重复的分支得到相等的集合。
:::

::: theorem thm:tstr-aczel (阿克泽尔的解释) {lean="none: the constructive set theory CZF and its interpretation in type theory are not defined in Lean"}
借助上面的相等和属于关系，构造性集合论CZF的每一条公理在$V$中都成立。因此，CZF相对于带有一个宇宙和W类型的马丁-洛夫类型论是一致的。
:::

该定理未给出证明。CZF是基于直觉主义逻辑的集合论。它没有幂集公理，其分离公理只限于量词被集合约束的公式。维尔纳在@thm:tstr-werner中的编码是同样的树，只是用`Type`代替了$U$。非直谓的`Prop`随后给出幂集，而排中律加上TTDA和TTCA给出ZFC的其余部分。

::: check chk:tstr-weak
1. 在@eq:tstr-aczel-v中，为何$A$必须属于$U$，而不是任何类型？
2. 为什么对于任意两个函数$f, g : \bot \to V$，$\mathrm{sup}\,\bot\,f$等于$\mathrm{sup}\,\bot\,g$？
:::
