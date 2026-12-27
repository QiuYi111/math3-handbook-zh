---
title: 补充阅读
---

## 历史

谢尔盖·伯恩斯坦在1924年使用指数矩改进了独立随机变量和的切比雪夫不等式 [@bernstein1924]。乔治·贝内特在1962年比较了已知的界，并证明了函数为 $h$ 的不等式 [@bennett1962]。一年后，瓦西里·霍夫丁给出了变量取值于固定区间时的界 [@hoeffding1963]。三人都使用了 @thm:chernoff-bound。

亚历山大·辛钦在1923年的一篇关于数的二进制位的论文中，证明了随机符号的不等式 [@khinchin1923]。让-皮埃尔·卡汉在1960年研究了随机傅里叶级数 [@kahane1960]。他在其中使用了对所有 $\mathbb{E}[e^{\lambda X}] \le e^{\lambda^2/2}$ 满足 $\lambda$ 的变量，即他称为亚高斯（sous-gaussiennes）的变量。斯坦尼斯瓦夫·沙雷克在1976年证明了 $p = 1$ 的最佳常数为 $\frac{1}{\sqrt{2}}$ [@szarek1976]。乌费·哈格鲁普在1981年求出了辛钦不等式对所有 $p$ 的最佳常数 [@haagerup1981]。对于 $p = 1$，拉法乌·拉塔瓦与克日什托夫·奥莱什凯维奇在1994年给出了 @exr:sgv-best-constant 的简短证明 [@latalaoleszkiewicz1994]。@exr:sgv-kearns-saul 的常数出自迈克尔·卡恩斯与劳伦斯·索尔关于概率网络的论文 [@kearnssaul1998]。

## 后续内容

第2章用伯恩斯坦不等式证明，随机向量的长度几乎是常数。第6章估计随机矩阵的范数，第7章证明矩阵的伯恩斯坦不等式。第9章和第10章把@prop:sgv-maximum中的$N$个变量换成了无穷多个变量。

## 延伸阅读

Roman Vershynin 介绍了这两种范数及其众多应用[@vershynin2018，第2章]。Stéphane Boucheron、Gábor Lugosi 和 Pascal Massart 讨论了霍夫丁、贝内特和伯恩斯坦不等式[@boucheron2013，第2章]。

## 兰兰

Mathlib 采用语句（4）的@thm:sgv-equivalence。谓词`ProbabilityTheory.HasSubgaussianMGF X c μ`表示`X`的矩母函数不超过$e^{c\lambda^2/2}$，因此`c`是方差代理量。引理`ProbabilityTheory.HasSubgaussianMGF.measure_ge_le`是单侧尾部的界，`ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun`是独立和的@thm:sgv-hoeffding。霍夫丁引理是`ProbabilityTheory.hasSubgaussianMGF_of_mem_Icc`[@mathlib2026]。Mathlib 没有范数$\lVert \cdot \rVert_{\psi_2}$，也没有关于求和的 Bennett 或 Bernstein 不等式。
