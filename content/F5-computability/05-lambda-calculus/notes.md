---
title: 补充阅读
---

## 历史

Church 于1932年在逻辑系统中引入了λ记号 [@church1932]。Kleene 和 Rosser 在1935年证明它不一致 [@kleenerosser1935]，而纯λ演算保留了下来。Church 和 Rosser 在1936年证明了合流性 [@churchrosser1936]，Church 用λ可定义函数给出了第一个不可判定问题 [@church1936a]。Kleene 证明它们就是一般递归函数 [@kleene1936a]，Turing 证明它们就是他的机器所计算的函数 [@turing1937a]。Schönfinkel 在1924年去掉了约束变量 [@schonfinkel1924]，Curry 从1930年起构建组合逻辑 [@curry1930]。并行归约的证明归功于 Tait 和 Martin-Löf，菱形引理归功于 Takahashi [@takahashi1995]。

## 后续安排

第6章证明停机问题不可判定，因而一个项是否有正规形式也不可判定（@exr:lcalc-undecidable）。第8章证明 Kleene 递归定理，即本章中关于程序的不动点定理。F7 再次展开无类型λ演算，为项加上类型，证明带类型项总能归约到正规形式，并把带类型项解读为证明。

## 其他书籍

@barendregt1984是无类型λ演算的参考书。@hindley2008把λ项和组合子并排处理。Mathlib 没有无类型λ演算；它的`Nat.Partrec`是@thm:lcalc-equivalence的目标 [@mathlib2026]。
