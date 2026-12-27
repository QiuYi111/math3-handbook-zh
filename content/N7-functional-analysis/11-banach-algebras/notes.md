---
title: 补充阅读
---

## 历史

维纳在他关于陶伯定理的论文中，用局部逆和单位分解证明了第11.1节的引理@wiener1932。同一篇论文还证明了关于$L^1(\mathbb{R})$的陶伯定理，并由此推出素数定理。斯通于1937年证明了连续函数稠密代数定理@stone1937。第7章使用了德布朗热用极点给出的证明@debranges1959。

格尔丰德1941年的论文创立了赋范环理论@gelfand1941。它证明了每个谱都非空，给出了谱半径公式，并证明了交换环可以表示为其极大理想上的函数。同年，格尔丰德用这一理论给出了维纳引理的简短证明。@exr:gelf-gelfand1941这部分内容沿用了它对根的研究。格尔丰德与奈马克在1943年证明了交换C*-代数是$C(K)$，并在进一步条件下把C*-代数嵌入$B(H)$中@gelfandnaimark1943。@exr:gelf-gelfandnaimark1943这部分内容沿用了他们的嵌入。里克特后来不用复变函数理论证明了格尔丰德公式@rickart1958。

## 本章内容将在何处出现

N12证明有界自伴算子以及无界自伴算子的谱定理。对有界自伴算子，它把第11.6节的泛函演算推广到有界博雷尔函数。N8研究$L^1(\mathbb{R})$上的傅里叶变换，并建立局部紧阿贝尔群的庞特里亚金对偶性，而第11.7节正是这一内容的开端。

## 参考书目

数学库中，巴拿赫代数的可逆元素构成一个开集，`Units.isOpen`，其级数为 `NormedRing.inverse_one_sub`[@mathlib2026]。谱是 `spectrum`，具有 `spectrum.nonempty`、`spectrum.isCompact`，以及格尔福德公式 `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`。格尔福德-马祖尔定理是 `NormedRing.algEquivComplexOfComplete`。特征空间是 `WeakDual.characterSpace`，包含一个 `CompactSpace`实例，变换为 `WeakDual.gelfandTransform`。C*-代数是 `CStarRing`，具有 `CStarRing.norm_star_mul_self`。对于交换的C*-代数，`gelfandTransform_isometry`与`gelfandTransform_bijective`给出 @thm:gelf-naimark，而`gelfandStarTransform`是同构。`IsSelfAdjoint.mem_spectrum_eq_re`与`IsStarNormal.spectralRadius_eq_nnNorm`是 @prop:gelf-self-adjoint-real。连续函数演算为 `cfc`，其谱映射定理为 `cfc_map_spectrum`。数学库中没有维纳引理的任何形式（@thm:gelf-wiener）。
