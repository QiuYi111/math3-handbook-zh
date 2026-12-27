---
title: 补充阅读
---

## 历史背景

欧拉在1748年的《引论》中把正弦和余弦当作实变量的函数处理，并用指数来表示它们，写作$e^{i v} = \cos v + i \sin v$[@euler1748，第8章]。

1807年，约瑟夫·傅里叶在提交给巴黎科学院的一篇论文中声称，区间上的任意函数都是正弦和余弦之和。他1822年的著作用这类级数求解圆环、球面和立方体上的热方程，并用积分求出系数[@fourier1822]。傅里叶没有给出级数收敛的一般证明。@exr:fser-heat-ring是他第一条级数的后续。

彼得·古斯塔夫·勒热纳·狄利克雷在1829年给出了第一个正确的收敛证明[@dirichlet1829]。他的函数分段单调，且只有有限个跳跃点；在跳跃点处，级数收敛于左右两个单侧极限的平均值。第二章用今天以他的名字命名的核证明了他的定理。

伯恩哈德·黎曼在1854年写了关于三角级数的教授资格论文，理查德·戴德金在黎曼去世后的1867年将其出版[@riemann1867]。为了研究这类级数能表示的函数，黎曼用对分割的求和定义了他的积分。他还借助@exr:fser-riemann-lemma的论证，证明了可积函数的系数趋于$0$。

格奥尔格·康托尔在1872年证明：如果一个三角级数在某类特定集合以外的每个点都收敛到$0$，那么它的所有系数都是$0$[@cantor1872]。为了描述这些例外集合，他定义了集合的极限点和导集。康托尔的定理适用于任意三角级数，而不只是傅里叶级数，所以它与@thm:fser-uniqueness是不同的命题。

亨利·勒贝格（Henri Lebesgue）1906 年的讲座用他的积分@lebesgue1906重建了这一理论。他们证明，每一个可积函数的系数趋于$0$，即本章中@thm:fser-riemann-lebesgue的形式，并研究了有界变差函数。

## 接下来讲什么：

第二章写出@sec:fser-convolution的闭式表达式，并讨论$S_N f(\theta)$何时收敛于$f(\theta)$。它证明了迪尼（Dini）、狄利克雷（Dirichlet）和乔丹（Jordan）判别法，用费耶（Fejér）和阿贝尔（Abel）平均求和，并衡量方波在跳跃点附近的超调。第三章用本章的语言再次证明帕塞瓦尔（Parseval）恒等式，通过系数的衰减定义圆周上的索博列夫（Sobolev）空间，并对$\zeta(2k)$求和。第四章求解圆上的热方程和@exr:fser-heat-ring问题，并证明韦伊（Weyl）的等分布定理。

在$\mathbb{R}^n$中，系数变为第五章的傅里叶变换。黎曼-勒贝格引理、卷积的乘积法则以及光滑函数的衰减性质均成立，其证明遵循本章中的证明。

## 其他教材

@steinshakarchi2003a的第二、三章讨论圆上的傅里叶级数、卷积、好核以及唯一性。@katznelson2004的第一章从一开始就在$L^1(\mathbb{T})$中工作，研究系数的衰减，并证明：每个趋于$0$的偶凸序列都是某个可积函数的系数序列。参见@ex:fser-slow-decay，其中系数可以按我们所希望的速度缓慢衰减。@folland1999的第八章讨论任意维环面上的卷积与傅里叶级数。

在 Mathlib@mathlib2026中，长度为$T$的圆是`AddCircle T`，其上带有质量为$1$的测度`AddCircle.haarAddCircle`；波$e_n$是`fourier n`，系数是`fourierCoeff`。对区间上的函数，`fourierCoeffOn_eq_integral`给出@def:fser-fourier-coefficient的积分。@prop:fser-derivative是`fourierCoeffOn_of_hasDerivAt`，@thm:fser-absolute-convergence是`hasSum_fourier_series_of_summable`，`span_fourier_closure_eq_top`给出@thm:fser-uniqueness背后的密度。Mathlib 有关于$\mathbb{R}$（`Real.zero_at_infty_fourier`）和关于$\mathbb{R}^n$（`Real.zero_at_infty_vector_fourierIntegral`）的 Riemann-Lebesgue 引理，但没有圆上的引理，也没有卷积系数的乘积法则。
