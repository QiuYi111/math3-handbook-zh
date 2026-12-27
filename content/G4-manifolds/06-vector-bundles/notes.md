---
title: 补充阅读
---

## 历史

向量丛源于对流形上向量场和标架的研究。1935 年，Stiefel 在其博士论文中提出：流形何时带有$k$个在每一点都线性无关的向量场？同年，Whitney 开始研究球面丛。切丛、子流形的法丛和覆叠丛是最早的几个例子。1936 年，Whitney 给出了本卷所用的可微流形的定义，并证明每个这样的流形都能嵌入欧几里得空间 [@whitney1936]。1931 年的 Hopf 映射 [@hopf1931]，即@prop:vbd-ts3-trivial的标架背后的圆丛$S^3 \to S^2$，是另一个早期的非乘积丛。

Steenrod 1951 年的著作 [@steenrod1951] 系统阐述了这套一般理论。书中有坐标丛、满足余循环条件@eq:vbd-cocycle的坐标变换，以及由变换构造丛的方法。它还按特征映射（即@sec:vbd-clutching的粘合函数，见@exr:vbd-steenrod）对球面上的丛进行分类。Milnor 于 1957 年在普林斯顿开设了一门特征类课程。他与 Stasheff 合作，把这些讲义整理成了 1974 年的著作 [@milnorstasheff1974]，该书开头几节讨论$\mathbb{R}P^n$上的典范线丛和 Whitney 和（@exr:vbd-milnorstasheff）。

## 后续内容

第 7 章利用@sec:vbd-constructions中的构造，从$TM$和$T^*M$出发构造$M$的张量丛；黎曼度量是$TM$上的丛度量@eq:vbd-bundle-metric。第 8 章把微分形式定义为$T^*M$的外幂的截面。第 9 章讨论何时$TM$的过渡函数可以都有正的行列式，这就是可定向性，而@thm:vbd-line-bundles-circle的符号乘积是第一个例子。第 10 章通过度证明偶数维球面上的每个向量场都有零点。第 11 章研究分布，即$TM$的子丛。第 12 章证明每个李群都是可平行化的。G8 在向量丛上引入联络，用来对丛的截面求导。G11 研究特征类，即通过到@sec:vbd-tautological的格拉斯曼流形的映射来衡量丛与平凡丛相差多远。

## 其他书目

[@lee2013，第 10 章] 按与本章相同的顺序讲述向量丛、局部与整体标架、丛同态、子丛以及由余循环构造丛，[@lee2013，第 6 章] 证明管状邻域定理。[@tu2011，第 12 章] 通过切丛及其截面和标架引入向量丛，所需预备知识较少。[@milnorstasheff1974，第 2、3 节] 是例子与构造（包括典范丛）的经典简明论述。[@steenrod1951，第 I、II 部分] 是关于坐标丛及球面上丛的经典论述。

Mathlib 用`VectorBundle 𝕜 F E`定义拓扑向量丛，用`Bundle.Trivialization`定义局部平凡化 [@mathlib2026]。结构`VectorBundleCore`由余循环构造丛：其字段`coordChange`、`coordChange_self`和`coordChange_comp`是过渡函数，且满足@eq:vbd-cocycle。切丛正是这样构造的，用的是`tangentBundleCore`。光滑丛是`ContMDiffVectorBundle`，光滑截面是`ContMDiffSection`。局部标架是`IsLocalFrameOn`。乘积丛是`Bundle.Trivial B F`，对应的实例是`Bundle.Trivial.vectorBundle`（@exr:vbd-lean）。Whitney 和是逐纤维乘积`E₁ ×ᵇ E₂`，对应的实例是`VectorBundle.prod`；拉回是`Bundle.Pullback`，对应的实例是`VectorBundle.pullback`。连续线性映射丛是`fun x ↦ E₁ x →L[ℝ] E₂ x`，对应的实例是`Bundle.ContinuousLinearMap.vectorBundle`。丛度量的类是`RiemannianBundle`。Mathlib 还没有法丛、典范丛和粘合构造。
