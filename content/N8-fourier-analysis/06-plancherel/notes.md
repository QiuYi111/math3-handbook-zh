---
title: 补充阅读
---

## 历史

兰兰于1910年证明了他的定理 [@plancherel1910]。他将平方可积函数的变换定义为积分的导数，形式如 @exr:plch-plancherel-1910，并证明了截断积分在平均意义下收敛。温纳在其1933年的著作中，以 $L^2(\mathbb{R})$为基础，利用埃尔米特函数构建了该变换，如 @exr:plch-wiener[@wiener1933]。蒂奇马什1937年的著作汇集了直线上的傅里叶积分理论，包含变换在 $L^p$上的应用以及希尔伯特变换 [@titchmarsh1937]。

核函数$\frac{1}{\pi x}$及其在圆上的版本出现在希尔伯特关于积分方程的工作中，该变换以他的名字命名。M. 赖斯于1928年证明了共轭函数在$L^p$上对$1 < p < \infty$有界[@riesz1928]。W. H. 优恩研究了傅里叶系数以及偶函数$p'$，形式上表现为一个求和性定理[@young1912]。豪斯多夫证明了第6.7节中的不等式适用于傅里叶系数和所有$p'$[@hausdorff1923]。

## 它去了哪里

第七章将高斯变换应用于theta函数。第八章将变换推广到广义函数（包括$L^p$对于$p > 2$），并计算了主值$\frac1x$的变换，得到希尔伯特变换的乘子。第十章在局部紧阿贝尔群上证明了普朗歇尔定理，第十一章证明了不确定性原理及其相关结果。卷N13通过插值法证明了豪斯多夫-杨不等式，并证明了里茨定理以及卡尔德隆与齐格蒙德的奇异积分。

## 其他书

@steinshakarchi2003a的第五章证明了$\mathcal{S}(\mathbb{R})$上的普朗歇尔定理，第六章讨论$\mathbb{R}^d$。@folland1999的第八章也通过稠密性证明了该定理，并借助$L^1 + L^2$定义了$L^p$、$1 < p < 2$上的变换。@katznelson2004的第六章讨论了直线上的变换，该书的第三章证明了共轭函数的里兹定理。

Mathlib 把$L^2$上的变换实现为线性等距等价`MeasureTheory.Lp.fourierTransformₗᵢ`，并用`MeasureTheory.Lp.norm_fourier_eq`和`MeasureTheory.Lp.inner_fourier_eq`对应@thm:plch-plancherel第1部分的证明 [@mathlib2026]。在施瓦茨函数上，`SchwartzMap.integral_norm_sq_fourier`等于@thm:plch-schwartz，而`SchwartzMap.toLp_fourier_eq`说明两种变换一致。`Polynomial.hermite`是埃尔米特多项式，定义在尺度$e^{-x^2/2}$下，其罗德里格公式为`Polynomial.deriv_gaussian_eq_hermite_mul_gaussian`。Mathlib 既没有埃尔米特函数，也没有希尔伯特变换，也没有豪斯多夫-杨不等式。
