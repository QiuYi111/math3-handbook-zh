---
title: 补充阅读
---

## 历史

戈德芒（Godement）在其关于层的书中使用了单子，称之为“标准构造”，用来构造层的分解 [@godement1958]。胡贝尔（Huber）在 1961 年证明，每个伴随对都给出一个单子。1965 年，埃伦伯格、摩尔 [@eilenbergmoore1965] 和克莱斯利 [@kleisli1965] 各自独立地证明每个单子都来自一个伴随对。埃伦伯格和摩尔使用的是代数，克莱斯利使用的是自由代数。直到 20 世纪 80 年代，单子常被称为“三元组”（triple），有些作者至今仍这样称呼。

贝克在其 1967 年的论文中证明了单子性定理 [@beck1967]，该论文流传数十年后才正式印刷出版。曼斯发现了超滤子单子，并证明了它的代数是紧致豪斯多夫空间 [@manes1969]。因此，紧致豪斯多夫空间是 $\mathsf{Set}$ 上的某个单子的代数，尽管其运算的元数没有上界。莫吉提出用单子作为带副作用程序的模型 [@moggi1991]，瓦德勒将其发展为一种函数式编程方法 [@wadler1995]。随后 Haskell 采用了 `Monad` 类，Lean 又借用了它。

## 它去了哪里

第九章研究加法范畴与阿贝尔范畴，其中本章的余等化子变为余核。第十章表明，单子就是自函子范畴中的幺半群对象，其乘积为复合，这精确地说明了@sec:mnd-examples的类比。在$\mathsf{Set}$上的单子的代数也给出了普遍代数的各种类型：群、环和模，正如@prop:mnd-grp-monadic所示。

包 `monad` 通过 @alg:mnd-laws 验证有限集上单子的公理，并通过 @alg:mnd-kleisli 组合 Kleisli 映射。它通过 @alg:mnd-algebras 列出有限集上单子的代数，通过 @alg:mnd-ultrafilter 列出有限集的超滤子。其测试验证 maybe、幂集和群作用单子。它们把 $2$-集上的 $4$ 个幺半群结构作为列表代数来发现，在同构意义下有 $2$ 个。它们还检查了 $4$-集上部分映射的 Kleisli 复合、$3$-集的 $3$ 个超滤子，以及状态单子中的程序。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，单子是 `CategoryTheory.Monad`，有字段 `η` 和 `μ`，法则 `assoc`、`left_unit` 和 `right_unit`；余单子是 `CategoryTheory.Comonad`。@thm:mnd-from-adjunction 是 `Adjunction.toMonad` 和 `Adjunction.toComonad`。代数是 `Monad.Algebra`，其态射是 `Monad.Algebra.Hom`。@thm:mnd-eilenberg-moore 的伴随是 `Monad.adj`，在 `Monad.free` 和 `Monad.forget` 之间。Kleisli 范畴是 `CategoryTheory.Kleisli`，有伴随 `Kleisli.Adjunction.adj`。比较函子是 `Monad.comparison`，单子函子是类 `MonadicRightAdjoint`。@thm:mnd-beck 是 `Monad.monadicOfCreatesGSplitCoequalizers`，其逆命题是 `Monad.createsGSplitCoequalizersOfMonadic`。分裂余等化子是 `CategoryTheory.IsSplitCoequalizer`。

## 其他书籍

[@maclane1998, 第六章] 讨论了单子、代数、比较函子和贝克定理，并证明了紧豪斯多夫空间是集合上的单子。[@riehl2016, 第五章] 给出了许多例子，并以与 @thm:mnd-beck 相同的步骤证明了单子性定理。
