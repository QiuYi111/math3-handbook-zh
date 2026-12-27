---
title: 补充阅读
---

## 历史

傅里叶在《热的解析理论》第九章中得到了这个积分，研究的是无限长直线和无限固体中热量的自由运动[@fourier1822]。在第346条中，他把一个函数写成$Q \cos qx$对$q$的积分，并求得了$Q$，方法是把积分替换为以$q$为小步长的和，这与@eq:ftr-riemann-sum中的做法很相似。这把偶函数写成余弦的双重积分（@exr:ftr-fourier-integral）。从和到积分的过渡是形式化的。泊松在1816年关于波的论文中给出了证明，其中包含因子$e^{-kq}$和$k \to 0$，用的是@exr:ftr-abel-inversion这一手法。他在1823年关于定积分与级数的论文中又补充了一个带因子$e^{-kq^2}$的证明，与@thm:ftr-inversion的证明相同[@poisson1823；@annaratone1997]。

黎曼在1854年的就职论文中证明了可积函数的系数趋于$0$[@riemann1867]，勒贝格把这一点推广到他的积分[@lebesgue1906]；@thm:ftr-riemann-lebesgue兼有这两个人的名字。维纳1933年的著作系统地发展了$L^1$和$L^2$上的变换，并用到埃尔米特函数和陶伯定理[@wiener1933]。博赫纳1932年的讲义讨论了正定函数的傅里叶积分[@bochner1932]。施瓦茨在1947—1948年的一篇论文中引入了空间$\mathcal{S}$，并在其中证明该变换把这个空间映到自身，因此它可以通过对偶延拓到缓增分布[@schwartz1948]。他1951年的《分布论》第二卷第七章讨论了这两者[@schwartz1950]。

## 后续内容

第6章利用乘法公式在$\mathcal{S}(\mathbb{R}^n)$上证明普朗歇尔定理，并把变换延拓为$L^2(\mathbb{R}^n)$上的酉映射。它求出埃尔米特函数，并得到特征值$1$、$-i$、$-1$和$i$。第7章证明泊松求和公式，它解释了5.4节和5.7节中梯形公式的精确性。第8章用$\hat T(\varphi) = T(\hat\varphi)$定义缓增分布的变换，并求出基本解，其中包括$\mathbb{R}^3$中$1 - \Delta$的$\frac{e^{-|x|}}{4\pi |x|}$。第11章把@fig:ftr-dilation所示的函数与其变换之间的互换关系转化为海森堡和哈代的不确定性原理，并证明佩利-维纳定理。概率卷P3把同一变换用作特征函数，5.8节对此作了说明。

## 其他书籍

[@steinshakarchi2003a，第5章和第6章]在施瓦茨空间的框架下讨论$\mathbb{R}$和$\mathbb{R}^n$上的变换，深度与本章相当。[@katznelson2004，第6章]用求和核发展$L^1(\mathbb{R})$上的变换。[@folland1999，第8章]用高斯平均证明反演定理，与本章相同。[@steinweiss1971，第4章]用贝塞尔函数计算径向函数的变换，[@watson1922]和[@olver2026，第10章]给出了5.7节用到的关于$J_\nu$的事实。

Mathlib 用`𝓕 f`表示有限维实内积空间上函数`f : V → E`的变换，核`𝐞 (-⟪v, w⟫)`由`Real.fourierChar`给出，如`Real.fourier_eq`所述[@mathlib2026]。一般积分是`VectorFourier.fourierIntegral`，其连续性见`VectorFourier.fourierIntegral_continuous`。@thm:ftr-riemann-lebesgue的界是`Real.norm_fourier_le_integral_norm`，直线上的极限见`Real.zero_at_infty_fourier`，一般情形见`tendsto_integral_exp_inner_smul_cocompact`。高斯函数的变换见`fourierIntegral_gaussian`、`fourier_gaussian_pi`和`fourier_gaussian_innerProductSpace`。@prop:ftr-derivative的规则见`Real.fourier_fderiv`和`Real.fderiv_fourier`，卷积定理见`Real.fourier_mul_convolution_eq`。施瓦茨空间是`SchwartzMap`，半范数见`SchwartzMap.seminorm`和`schwartz_withSeminorms`，变换见`SchwartzMap.fourierTransformCLM`，卷积法则见`SchwartzMap.fourier_convolution`。$\mathcal{S}$上的乘法公式见`SchwartzMap.integral_fourier_mul_eq`。反演公式在连续点处见`MeasureTheory.Integrable.fourierInv_fourier_eq`，对连续的$f$见`Continuous.fourierInv_fourier_eq`。本章对应的 Lean 模块是`Math3/N8/Ch05FourierTransform.lean`。
