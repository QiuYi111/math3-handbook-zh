---
title: 链接：自然性
---

本节对应F6。它把列表的自由定理写成自然变换的交换图。后面的章节不依赖本节。

## 自由定理与自然变换 {#sec:sysf-link-f6 link=F6}

在F6中，函子$F$作用于对象和态射（@def:fnt-functor），自然变换$\alpha \colon F \Rightarrow G$是一族态射$\alpha_X \colon F(X) \to G(X)$，满足$G(f) \circ \alpha_X = \alpha_Y \circ F(f)$，对每个$f \colon X \to Y$（@def:fnt-natural）。有限列表构成一个函子$\mathrm{List} \colon \mathsf{Set} \to \mathsf{Set}$：它将集合$S$映射到$S$中元素的有限列表集合，将函数$f$映射为将$f$作用于每个元素的函数。列表的反转在每个集合$S$上构成一族$\mathrm{rev}_S$，且其平方
$$ \mathrm{List}(f) \circ \mathrm{rev}_S = \mathrm{rev}_T \circ \mathrm{List}(f) \qquad (f \colon S \to T) $$
成立，因为两边在$[s_1, \dots, s_n]$处都趋于$[f(s_n), \dots, f(s_1)]$。所以$\mathrm{rev}$是从$\mathrm{List}$到自身的自然变换。

@prop:sysf-map就是系统F中的同一个交换图。类型$\mathrm{List}\,B$对应$\mathrm{List}(S)$，项$\mathrm{map}\,[B]\,[C]\,f$对应$\mathrm{List}(f)$，类型为$\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$的项$r$的各实例$r\,[B]$对应各个分量。该命题说，这个交换图在每个标准列表上成立，差别只在结果的重建，@fig:sysf-free-theorem画出了$\mathrm{rev}$的交换图。与集合的不同在于交换图从何而来。对于集合，我们要对每个函数族逐一验证，很多函数族$\mathrm{List}(S) \to \mathrm{List}(S)$并不自然：比如对数字列表排序、对其他列表不动的函数就不满足。在系统F中，参数性对每个同类型的项都保证这个交换图成立。

正方形在系统F中无法在$\mathsf{Set}$中被读取，因为根据@thm:sysf-reynolds，该系统中的类型在此处没有模型。那些每种类型$\forall X.F(X) \to G(X)$的项都对应自然变换的多态性模型，是基于其他范畴构建的，超出了本卷的范围。
