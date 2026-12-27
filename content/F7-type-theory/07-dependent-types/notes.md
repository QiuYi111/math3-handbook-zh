---
title: 补充阅读
---

## 历史

随 Automath 语言，依赖类型进入了证明检查领域，这一语言是 de Bruijn 于 1967 年在埃因霍温开始研发的 [@debruijn1970]。Martin-Löf 把本章的 Π-型和 Σ-型作为构造性数学理论的核心 [@martinlof1975; @martinlof1984]。他的第一个理论有一个包含所有类型的类型，Girard 证明了它是不一致的 [@girard1972]。1975 年的理论用一系列宇宙代替了它，Lean 遵循的正是这一方案。

Coquand 和 Huet 把 Automath 的依赖类型与系统 F 的非直谓量词结合成构造演算 [@coquand1988]。Barendregt 把八个系统放在 λ-立方体的八个角上 [@barendregt1991]。Berardi 和 Terlouw 给出了含种类、公理和规则的一般形式，如 Barendregt 在其综述中所报告的那样，该综述还证明了@lem:dept-pts-basic在每一个纯类型系统中成立 [@barendregt1992]。

归约求值始于 Berger 和 Schwichtenberg，他们通过求值的逆过程对简单类型项作归一化 [@berger1991]。Coquand 用带闭包的值和读回（read back）来检查依赖类型理论中的转换，这正是本章检查器的思路 [@coquand1996]。双向检查的两种模式因 Pierce 和 Turner 的局部类型推断而广为人知 [@pierce2000]。Dunfield 和 Krishnaswami 综述了这一方法，包括其可靠性与完备性 [@dunfield2021]。

## 后续内容

第 8 章加入归纳类型，如`Nat`和`Vec`；第 9 章把它们并入构造演算。第 10 章研究 Lean 的宇宙，第 11 章研究同一性类型，第 12 章研究 Lean 的内核及其定义相等。

## 其他文献

@nederpelt2014每次爬 λ-立方体的一个角，并给出完整的推导。@barendregt1992完整地证明纯类型系统的理论。
