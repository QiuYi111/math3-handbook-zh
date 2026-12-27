---
title: 补充阅读
---

## 历史

格拉斯曼在 1844 年建立了一套多维量的运算，其乘积对每个因子都是可加的 [@grassmann1844]。他的外积就是 A2 中的外积，他的运算可看作多线性代数的早期形式。模的张量积出现得晚得多。怀特尼在 1938 年定义了两个阿贝尔群的张量积，即把配对的自由阿贝尔群按可加关系取商 [@whitney1938]。这正是@def:tnsm-tensor-product上$\mathbb{Z}$的构造，他在@sec:tnsm-over-z的背景下研究了这些乘积。后来的作者把这一构造推广到任意环上的模，以泛性质为主要工具，[@lang2002] 和 [@dummitfoote2004] 等教材都采用这种形式。

## 后续去向

第 6 章证明张量是 Hom 的左伴随，从而给出@thm:tnsm-right-exact和@prop:tnsm-direct-sums的第二个证明。第 7 章研究平坦模，即满足$N$的模；对这类模，$- \otimes_R N$把单射变为单射。该章还研究内射模，在$\mathbb{Z}$上它们就是@sec:tnsm-over-z中的可除群。本章最后一节把代数$K \otimes_k K$与 A5 的可分扩张和伽罗瓦扩张联系起来。A7 用沿$R \to S^{-1}R$的基变换做局部化，并用沿$R \to R/\mathfrak{m}$的基变换把关于模的问题化归为线性代数。

在 Mathlib [@mathlib2026] 中，`TensorProduct R M N`（写作`M ⊗[R] N`）是@def:tnsm-tensor-product的张量积，纯张量写作`m ⊗ₜ n`。它需要$R$是交换环，因此非交换环上的平衡映射在那里没有对应的内容。`TensorProduct.lift`是@thm:tnsm-universal的映射，`TensorProduct.lid`是@prop:tnsm-unit，`TensorProduct.quotTensorEquivQuotSMul`是@thm:tnsm-quotient，`rTensor_exact`和`lTensor_exact`是@thm:tnsm-right-exact，`TensorProduct.directSum`是@prop:tnsm-direct-sums。`LinearMap.baseChange`是@def:tnsm-extension-of-scalars中映射的基变换，`Algebra.TensorProduct`保存@thm:tnsm-algebra的乘积，其中`Algebra.TensorProduct.includeLeft`对应映射$a \mapsto a \otimes 1$。@thm:tnsm-fields没有以这种形式出现在 Mathlib 中。

## 其他书籍

@dummitfoote2004第 10.4 节构造了任意环上模的张量积，讲到了平衡映射、双模，以及在$\mathbb{Z}$上的许多例子；@dummitfoote2004第 11.5 节讨论张量代数。@lang2002第 XVI 章讨论交换环上的张量积、平坦模和代数的张量积。@lam1999第 4 节研究平坦模，这正是@exr:tnsm-lam1999的主题，并给出许多例子。
