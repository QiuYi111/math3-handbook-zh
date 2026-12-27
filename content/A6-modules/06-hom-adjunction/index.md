---
title: Hom 与张量-Hom 伴随关系
---

第五章建立了$M \otimes_R N$，在其中平衡映射变成线性映射。本章研究从两个模构造模的另一种基本方法：同态群$\operatorname{Hom}_R(M, N)$。它通常很容易计算：$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4, \mathbb{Z}/6)$有两个元素，$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z})$有一个元素。这两种构造由一条规则联系在一起：从$M \otimes_R N$出发的映射，等同于从$N$到$\operatorname{Hom}(M, P)$的映射。这条规则给出了诱导模的弗罗贝尼乌斯互反律，并给出张量积右正合的第二个证明。循环模之间的映射群给出了满足$XA = BX$的矩阵$X$的空间维数公式。@fig:hadj-opening展示了这条规则，包括一般情形以及$\mathbb{Z}/4 \otimes \mathbb{Z}/6$的情形。

::: figure fig:hadj-opening {fig=a6-hadj-opening width=0.95}
张量-Hom 伴随关系。(a) 从$M \otimes_R N$出发的同态$f$与从$N$到$\operatorname{Hom}_S(M, P)$的映射$\Phi(f)$互相决定：$\Phi(f)(n)$就是映射$m \mapsto f(m \otimes n)$。(b) $M = \mathbb{Z}/4$、$N = \mathbb{Z}/6$和$P = \mathbb{Q}/\mathbb{Z}$为$\mathbb{Z}$上的模的情形。两组映射都是$\mathbb{Z}/2$，非零映射$a \otimes b \mapsto ab/2$对应于$b \mapsto (a \mapsto ab/2)$。
:::

## 目标

学完本章后，你可以：

- 计算$\operatorname{Hom}_R(R/I, N)$，即有限生成阿贝尔群之间的同态群，以及从直和出发的映射和映入直积的映射；
- 将$\operatorname{Hom}(M, -)$和$\operatorname{Hom}(-, N)$应用于正合序列，判断正合性可能在哪里失效，并用$\operatorname{Hom}$检验投射性；
- 计算对偶模及映射$M \to M^{**}$，并对有限生成投射$M$模，将$M^* \otimes N$与$\operatorname{Hom}(M, N)$视为相同；
- 陈述、证明并应用张量-Hom 伴随关系及其标量扩张情形；
- 构造诱导模，并使用弗罗贝尼乌斯互反律；
- 借助不变因子，手算并用本章的程序，求满足$XA = BX$的矩阵$X$的空间维数。

## 预备知识

你需要第五章的模的张量积、其泛性质及其规则（@def:tnsm-tensor-product、@thm:tnsm-universal、@prop:tnsm-bimodule、@prop:tnsm-unit、@prop:tnsm-direct-sums、@thm:tnsm-right-exact），以及标量扩张（@def:tnsm-extension-of-scalars）；第三章的投射模（@def:proj-projective、@thm:proj-equivalent）；第一章和第二章的双模、群代数和正合序列（@def:lmod-bimodule、@def:lmod-group-algebra、@ex:exsq-two）；A4 的模$\operatorname{Hom}_R(M, N)$（@prop:modh-hom-module、@prop:modh-hom-from-r、@prop:modh-hom-cyclic）、直和（@def:modh-direct-sum），以及算子所对应的模及其不变因子（@def:canf-module-of-operator、@thm:canf-rational）；A2 的对偶空间和双重对偶（@def:dual-space、@def:dual-basis、@thm:dual-double-dual），以及@thm:tp-hom和@cor:tp-sylvester。
