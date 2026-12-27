---
title: 本章小结
---

- $\operatorname{Def}(A)$是公式在$(A, \in)$上以参数（@def:cstr-def）定义的$A$的子集的集合。对于有限的$A$，这些都是所有子集。如果$A$也是传递的，则无需参数（@prop:cstr-def-finite）。
- 可定义幂集在不包含幂集公理的ZF的传递模型中是绝对的（@prop:cstr-def-absolute）。
- 阶段$L_\alpha$从$\emptyset$开始，在后续阶段取$\operatorname{Def}$，在极限阶段取并集（@def:cstr-l）。它们是传递的，满足$L_\alpha \cap \mathbf{Ord} = \alpha$，且对无限$\alpha$满足$|L_\alpha| = |\alpha|$，无需选择公理（@prop:cstr-levels）。
- $L_{\omega + 1}$中$\omega$的子集就是算术子集。算术的真句子的集合出现在$L_{\omega + 2}$中（@prop:cstr-arithmetical）。
- ZF的每条公理在$\mathbf{L}$中都成立（@thm:cstr-zf）。分离公理用到一个能反映公式（@lem:cstr-reflection）的阶段。
- $\mathbf{L}$满足$\mathbf{V} = \mathbf{L}$，且包含于每个内模型中（@thm:cstr-minimal）。因此，$\mathbf{V} = \mathbf{L}$和选择公理相对ZF是相容的（@cor:cstr-v-equals-l）。
- 若一个传递集使句子$\sigma$为真，则它是极限序数$\delta > \omega$对应的阶段$L_\delta$（@thm:cstr-recognition）。对每个正则不可数$\kappa$，该句子在$L_\kappa$中为真（@prop:cstr-l-kappa）。
- $\mathbf{L}[A]$把$A$当作问题，并满足ZFC。$\mathbf{L}(A)$以$A$为元素，且满足ZF（@thm:cstr-l-of-a）。
- $\mathbf{HOD}$由序数可命名的集合以及它们之下的所有集合组成（@def:cstr-od）。ZF证明它是满足选择公理的内模型（@thm:cstr-hod）。
- 有限集的可定义子集来自对元组的单元反复细分（@alg:cstr-def）。对于传递集，只需考虑有序对即可。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Def}(A)$ | $A$的可定义子集 | @sec:cstr-definable |
| $L_\alpha$ | 可构造层次中的阶段 $\alpha$ | @sec:cstr-levels |
| $\mathbf{L}$ | 可构造集合类 | @sec:cstr-levels |
| $\mathrm{Tr}$ | 算术中真命题的哥德尔数 | @sec:cstr-levels |
| $\mathbf{V} = \mathbf{L}$ | 可构造性公理 | @sec:cstr-minimal |
| $\sigma$ | 识别阶段的句子 | @sec:cstr-recognition |
| $\mathbf{L}[A]$ | 包含 $A \cap N \in N$ 且$N$最小的内模型；$A$ 是谓词 | @sec:cstr-relative |
| $\mathbf{L}(A)$ | 最小内模型 $N$ 与 $A \in N$ | @sec:cstr-relative |
| $\mathrm{OD}$ | 可用序数定义的集合类 | @sec:cstr-hod |
| $\mathbf{HOD}$ | 遗传序数可定义的集合类 | @sec:cstr-hod |
