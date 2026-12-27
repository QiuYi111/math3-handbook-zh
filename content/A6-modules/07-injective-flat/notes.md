---
title: 补充阅读
---

## 历史

普吕弗于1923年研究了阿贝尔$p$群，并问可数群何时是循环群的直和[@prufer1923]。该工作中出现了以他名字命名的$\mathbb{Z}(p^\infty)$和@def:injf-prufer-group群。贝尔于1940年证明了：被每个包含它的群作为直和因子的阿贝尔群，正是可除群[@baer1940]。在同一篇论文中，他证明了@thm:injf-baer对任意环上的模的判别准则，并证明了每个模都包含在某个单射模中。他的证明使用了超限归纳法，而用特征标给出的更简短证明@thm:injf-enough-injectives是后来才出现的。埃克曼和肖普夫于1953年证明了每个模都包含在一个最小的单射模中，即其单射包络（@exr:injf-eckmannschopf1953）[@eckmannschopf1953]。

塞尔于1956年定义了平坦模@serre1956。他用平坦模来比较$\mathbb{C}$上代数簇的局部环与其各点处的收敛幂级数环。由@prop:injf-localization-exact可知，一个环的分式环在其上是平坦的，这些幂级数环也是如此。同年，嘉当和艾伦伯格以投射模和内射模为基础建立了同调代数[@cartaneilenberg1956]。兰贝克于1964年任意环上证明了@prop:injf-lambek的特征模判别法[@lambek1964]。贝尔关于$\mathbb{Z}^{\mathbb{N}}$不是自由群[@baer1937]的证明给出了一个不是投射模的平坦群，其中没有分母。

## 它将在哪里出现

A7 在@sec:injf-localization的局部化之上建立交换代数：局部环$R_{\mathfrak{p}}$、模的支撑，以及@sec:injf-local的局部性质。第9章命名并研究只有一个极大理想的环，例如$\mathbb{Z}_{(p)}$。A10 利用@thm:injf-enough-injectives构造内射消解，并由此得到群$\operatorname{Ext}$。群$\operatorname{Tor}$衡量$- \otimes N$的不正合程度；当$N$平坦时，这些群为零。

在 Mathlib [@mathlib2026] 中，`Module.Injective`即@def:injf-injective。`Module.Baer`是@thm:injf-baer的条件，`Module.Baer.injective`和`Module.Baer.of_injective`给出该定理。`Module.Baer.of_divisible`是@thm:injf-pid-divisible第2部分在$R = \mathbb{Z}$时的情形，`AddCommGrpCat.injective_of_divisible`是阿贝尔群的情形。`DivisibleBy`即@def:injf-divisible。`Module.Flat`即@def:injf-flat。`Module.Flat.iff_rTensor_injective`在有限生成理想上检验平坦性，`Module.Flat.of_projective`和`Module.Flat.of_free`即@prop:injf-projective-flat。`Module.Flat.iff_characterModule_injective`即@prop:injf-lambek。`Module.Flat.flat_iff_torsion_eq_bot_of_isBezout`给出@thm:injf-flat-torsion-free，因为主理想整环是贝祖整环。`LocalizedModule`和`IsLocalizedModule`即@def:injf-localized-module。`LocalizedModule.equivTensorProduct`即@thm:injf-localization-tensor，`IsLocalization.flat`是@prop:injf-localization-exact的第2部分。`injective_of_localized_maximal`、`surjective_of_localized_maximal`和`Module.subsingleton_of_localization_maximal`给出@thm:injf-local-global，`Module.flat_of_localized_maximal`说明平坦性是局部的。

## 其他书籍

[@lam1999，第3、4节] 讨论任意环上的内射模和平坦模，涉及内射包络和特征模。[@rotman1995，第10章] 证明可除群的结构，并进一步讨论非有限生成的阿贝尔群。[@dummitfoote2004，第10.5节] 给出贝尔准则、可除群和平坦模，并给出$\mathbb{Z}$上的许多例子。[@lang2002，第II章] 讨论环和模的局部化。
