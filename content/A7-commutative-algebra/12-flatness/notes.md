---
title: 补充阅读
---

## 历史

Serre 1956 年的论文定义了平坦模，用以比较$\mathbb{C}$上代数簇的局部环与收敛幂级数环 [@serre1956]。他用理想来检验平坦性。在附录中，他证明诺特局部环与其完备化构成他所说的平坦对，也就是我们这里的忠实平坦映射。Grothendieck 的 *Éléments de géométrie algébrique* 讨论了模的平坦性和概形的平坦映射。@exr:flt-local-criterion中的局部判别准则在第三部分的开篇章中 [@grothendieck1961，第0章，10.2节]。第四部分包含平坦态射的向下性质和维数公式 [@grothendieck1965，2.3节和6.1节]。Lazard 1969 年的论文证明平坦模是有限生成自由模的正向极限 [@lazard1969]。

## 后续内容

同调代数卷 A10 定义了模 $\operatorname{Tor}$，用来衡量一个模离平坦有多远。G13 中的概形用到平坦态射与忠实平坦态射、向下传递和 @thm:flt-hilbert-polynomial。

在 Mathlib [@mathlib2026] 中，平坦模是 `Module.Flat`，平坦环态射是 `RingHom.Flat`。由 `Module.Flat.of_free` 和 `Module.Flat.of_projective` 可知，自由模和投射模都是平坦模。@thm:flt-ideal-criterion 对有限生成理想等价于 `Module.Flat.iff_rTensor_injective`，`Module.Flat.iff_rTensor_injective'` 对所有理想成立，`Module.Flat.iff_lTensor_injective` 则对应另一侧。经过特征模这一步，有 `Module.Flat.iff_characterModule_baer`，即 `Module.Flat.iff_characterModule_injective`。@prop:flt-dedekind 等价于 `IsDedekindDomain.flat_iff_torsion_eq_bot`，@prop:flt-pid 由 `Module.Flat.flat_iff_torsion_eq_bot_of_isBezout` 推出。平凡关系是 `Module.IsTrivialRelation`，@thm:flt-equational 等价于 `Module.Flat.iff_forall_isTrivialRelation`。@exr:flt-equational 的第 2 部分是 `Module.Flat.exists_factorization_of_finitePresentation`。@prop:flt-local 等价于 `Module.flat_of_isLocalized_maximal`，并有 `Module.Flat.of_isLocalizedModule`；局部化是平坦的，由 `IsLocalization.flat` 得到。@thm:flt-local-free 等价于 `Module.free_of_flat_of_isLocalRing`，这里针对有限生成模。在 @prop:flt-projective 中，`Module.Flat.projective_of_finitePresentation` 从平坦推出投射，`Module.projective_of_localization_maximal` 从极大理想推出 $A$。@prop:flt-base-change 等价于 `Module.Flat.baseChange` 和 `Module.Flat.trans`。

忠实平坦模是 `Module.FaithfullyFlat`，判别条件为 `Module.FaithfullyFlat.iff_flat_and_proper_ideal`、`Module.FaithfullyFlat.iff_flat_and_rTensor_faithful` 和 `Module.FaithfullyFlat.lTensor_reflects_exact`。@thm:flt-faithful 是 `PrimeSpectrum.comap_surjective_of_faithfullyFlat`，逆命题为 `Module.FaithfullyFlat.of_comap_surjective`。@cor:flt-local-faithful 是 `Module.FaithfullyFlat.of_flat_of_isLocalHom`，@eq:flt-contract 是 `Ideal.comap_map_eq_self_of_faithfullyFlat`。@thm:flt-going-down 是 `Algebra.HasGoingDown.of_flat`。形式为 @eq:flt-height 的维数公式，对每个具有向下传递性的映射，是 `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`。@prop:flt-completion 的第 1 部分是 `AdicCompletion.flat_of_isNoetherian`。

## 其他书籍

[@matsumura1980] 的第 2 章讲平坦性。[@matsumura1986] 有一章叫“平坦性再述”。局部准则也在 [@eisenbud1995] 的“平坦族”一章中。几何方面，[@mumford1999, 第 III.10 节] 讲平坦与光滑态射，[@hartshorne1977, 第 III.9 节] 讲平坦态射，另见 @thm:flt-hilbert-polynomial。
