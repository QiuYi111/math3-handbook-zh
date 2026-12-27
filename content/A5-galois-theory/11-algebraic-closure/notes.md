---
title: 补充阅读
---

## 历史

Liouville [@liouville1844] 在1844年发表了两篇论文，首次给出了超越数的例子，形式包括连分数和级数。1851年，他发表了一篇较长的论文，其中给出了现在称为Liouville常数的十进制级数。

康托尔[@cantor1874]在1874年证明了实代数数是可数的，而实数不是。他按高度列出的清单见@exr:aclo-cantor-1874。@fig:aclo-diagonal的对角线论证则出现得更晚，是在1891年。

埃尔米特[@hermite1873]在1873年证明了$e$是超越数，他用了对$e^x, e^{2x}, \dots$的有理逼近，这些逼近具有相同的分母。林德曼[@lindemann1882]在1882年推广了该方法，证明了对于每个代数数$\alpha \neq 0$，$e^\alpha$都是超越数。由此可知$\pi$是超越数，并且圆不能仅用直尺和圆规化为等面积的正方形。内斯捷连科在1996年证明了$\pi$和$e^\pi$代数无关。$e$和$\pi$代数无关是一个猜想，它是Schanuel猜想的一个特例。OpenAI的一份预印本日期为2026年12月9日，声称证明了Schanuel猜想，并给出了Lean中的形式化证明[@openai2026j]。该形式化证明通过了独立检查，但列出检查结果的页面指出，这些检查并不能确定形式化陈述是否就是预印本所声称的内容[@sutherland2026schanuel]。撰写本文时，该预印本尚未经过同行评审，本章也没有使用它。

施泰尼茨[@steinitz1910]在1910年创立了域的抽象理论。他证明了每个域都有代数闭包，且在同构意义下唯一，他还引入了超越基和超越次数。他按特征和超越次数对代数闭域进行了分类（@prop:aclo-closed-isomorphic）。他使用了良序定理。用每个多项式对应一个变量的方法给出@thm:aclo-existence的证明归功于阿廷，见[@lang2002，第V.2节]。

吕罗特[@luroth1876]在1876年对$\mathbb{C}(t)$的子域证明了他的定理。施泰尼茨把它推广到任意域$K$。卡斯泰尔诺沃在1894年证明了$\mathbb{C}$上的单有理曲面是有理曲面。在三维情形下，类似结论不成立，正如多位作者在20世纪70年代初所证明的那样。

## 后续内容

第12章建立无限代数扩张的伽罗瓦理论。群$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$和$\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$都是带有克鲁尔拓扑的射有限群，其闭子群对应于中间域。第一个群由第2节的弗罗贝尼乌斯映射在拓扑上生成。第二个群有不可数多个元素（@exr:aclo-galois-qbar），至今仍未被完全理解。

超越次数是代数几何中的维数。定义在$K$上的簇的维数为$\operatorname{trdeg}_K K(V)$，即其函数域的超越次数。曲线是维数为1的簇，而吕罗特定理说明：被直线覆盖的曲线本身也是一条直线。

代数数$\overline{\mathbb{Q}}$及其有限子域中的整数环是代数数论的研究对象。丢番图逼近改进了利乌维尔界。罗特在1955年证明：对每个代数无理数$\alpha$和每个$\varepsilon > 0$，不等式$|\alpha - p/q| < 1/q^{2 + \varepsilon}$只有有限多个解$p/q$。

在 Mathlib [@mathlib2026] 中，`IsAlgClosed` 是 @def:aclo-closed 所对应的定义，`AlgebraicClosure K` 是 @thm:aclo-existence 的构造。`IsAlgClosure.equiv` 给出了唯一性，`IsAlgClosed.lift` 给出了 @thm:aclo-uniqueness 中嵌入的扩张。`Algebraic.countable` 是 @prop:aclo-countable。谓词 `Liouville x` 是 @def:aclo-liouville 的定义，`Liouville.transcendental` 是 @cor:aclo-liouville-transcendental。`liouvilleNumber m` 是 $\sum_{i \geq 0} m^{-i!}$，`liouville_liouvilleNumber` 证明它是刘维尔数。`AlgebraicIndependent` 是 @def:aclo-independent，而 `IsTranscendenceBasis` 与 `exists_isTranscendenceBasis` 一起是 @def:aclo-basis 与 @thm:aclo-degree-invariant 的存在部分。`Algebra.trdeg` 是超越次数。分类 @prop:aclo-closed-isomorphic 是 `IsAlgClosed.equivOfTranscendenceBasis`，`IsAlgClosed.ringEquiv_of_equiv_of_char_eq` 是它的推论，适用于具有相同基数和相同特征的不可数域。

## 其他书籍

@lang2002第V章和第VIII章通过阿廷构造证明了代数闭包的存在性与唯一性，然后讨论超越基与超越度。@dummitfoote2004第13.4节和第14.9节涉及代数闭包、超越基与超越度，以$\mathbb{C}$为主要例子。两部著作均未证明利奥维尔定理。关于超越数，哈代与威特在《数论导论》第十一章中证明了利奥维尔定理，并说明$e$与$\pi$是超越数。
