---
title: 补充阅读
---

## 历史

1935年和1936年，Alexander与Kolmogorov各自独立地发现了由单纯形上的函数构成的群，其共边界会提高次数[@alexander1936]。Alexander为任意空间定义了这类群，其元素是点组上的函数（@exr:coh-alexander），两人都看出这些新群带有一个乘法结构。Whitney于1938年定义了阿贝尔群的张量积[@whitney1938]。

Eilenberg和Mac Lane于1942年研究了阿贝尔群的扩张，并发现了以$G$为系数的空间上同调中的群$\operatorname{Ext}(A, G)$[@eilenbergmaclane1942]。Cartan和Eilenberg于1956年建立了同调代数，把Ext和Tor作为任意环上的导出函子[@cartaneilenberg1956]。

## 后续内容

第10章定义上积，上积能把$\mathbb{C}P^2$和$S^2 \vee S^4$区分开来（@exr:coh-sphere-wedge）。第11章证明闭流形上的庞加莱对偶，并用@thm:coh-uct比较互补次数中的挠。

在 Mathlib［@mathlib2026］中，张量积是`TensorProduct`，Ext 是`CategoryTheory.Abelian.Ext`，Tor 是`CategoryTheory.Tor`，奇异同调是`AlgebraicTopology.singularHomologyFunctor`。奇异上同调、万有系数定理以及到圆周的映射的分类不在 Mathlib 中。

## 其他参考书

Hatcher[@hatcher2002，第3.1节和第3.A节]用同一个分裂序列证明了两个万有系数定理。Massey[@massey1991]在讲奇异理论之前，用细胞余链计算了许多例子。
