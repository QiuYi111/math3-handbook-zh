---
title: 补充阅读
---

## 历史

以增量（increment）的线性近似来定义导数，这种做法最早出现在多元函数中。奥托·斯托尔茨于1893年、詹姆斯·皮尔庞特于1905年分别在其教科书中这样定义了全微分[@stolz1893; @pierpont1905]。威廉·亨利·杨在1910年的剑桥专著中把这一定义作为基本概念[@young1910]。莫里斯·弗雷歇在1911年的两篇短文中给出了同一定义[@frechet1911]。1912年，他详细比较了这一定义与由偏导数构成的微分，并归功于斯托尔茨、皮尔庞特和杨[@frechet1912]。这一定义不使用坐标，因此可以原样用于赋范空间之间的映射。这就是@def:bder-frechet的导数被称为弗雷歇导数的原因。

勒内·加托研究无穷多个变量的函数，沃尔泰拉称之为“线函数”（functions of lines）。他于1914年3月写了一篇关于这类函数的论文，并于1914年10月战争的最初几个月里阵亡。保罗·莱维整理该论文付印，它于1919年发表@gateaux1919。在该文中，加托把泛函$F$在$x$处沿方向$h$的变分定义为$F(x + \lambda h)$关于$\lambda$在$\lambda = 0$处的导数，也就是@sec:bder-gateaux的方向导数。

Theophil Hildebrandt 和 Lawrence Graves 在1927年证明了完备赋范空间之间映射的隐函数定理。他们使用了弗雷歇微分，并用逐次逼近法求解方程，即@thm:bder-inverse-function的方法[@hildebrandtgraves1927]。1950年，Graves 证明了：若一个映射的导数是满射，则该映射把一点的每个邻域映到其像的某个邻域，而不需要导数有逆。结合 Lyusternik 早前的一个定理，这一结果现在称为@exr:bder-lyusternik-graves的 Lyusternik-Graves 定理[@graves1950]。

列昂尼德·坎托罗维奇于1948年写了一篇长篇综述，用泛函分析的语言论述分析中的数值方法。文中包含他关于 Banach 空间中牛顿法的定理@thm:bder-kantorovich，该定理从初始点的数据证明解存在[@kantorovich1948]。让·迪厄多内在其1960年的著作中以 Banach 空间中的中值不等式为基础建立微分学，本章采用了他的方法@dieudonne1960。

## 后续内容

N4 用反函数定理和隐函数定理研究微分方程的解对初值和参数的依赖关系，并用于流。N7 证明开映射定理，该定理表明 Banach 空间之间的有界线性双射有有界逆，因此在@thm:bder-inverse-function中，“可逆”在这里只需是双射。变分法（N17）求泛函（如@ex:bder-energy中的能量）的临界点，并把条件$DE(\gamma) = 0$写成欧拉-拉格朗日方程。几何各卷用隐函数定理证明：导数为满射的映射，其水平集是流形。计算各卷用牛顿法求解大型方程组，并用迭代求解器代替@alg:bder-newton中的消元法。

## 其他书籍

[@rudin1976] 定义了$\mathbb{R}^n$的映射的导数为一个线性映射，利用压缩映射原理证明了反函数定理，并推导出隐函数定理。[@pugh2015] 第五章在$\mathbb{R}^n$中通过大量图表证明了相同的定理。[@dieudonne1960] 第八章在巴拿赫空间中发展了导数、中值不等式以及反函数定理和隐函数定理，与本章内容相近。[@ortega2000] 讨论了牛顿法及其变体在$\mathbb{R}^n$中的应用，包含Kantorovich定理及其证明。在Mathlib中，弗雷歇导数是`HasFDerivAt`和`fderiv`，其中`hasFDerivAt_iff_tendsto`用于@eq:bder-frechet。有界双线性映射由`IsBoundedBilinearMap.hasFDerivAt`可微。方向导数是`HasLineDerivAt`，而`HasFDerivAt.hasLineDerivAt`是@prop:bder-frechet-gateaux。链式法则为`HasFDerivAt.comp`和`fderiv_comp`。中值不等式是`Convex.norm_image_sub_le_of_norm_fderiv_le`，而@prop:bder-zero-derivative是`IsOpen.exists_is_const_of_fderiv_eq_zero`。严格导数是`HasStrictFDerivAt`，$C^1$类映射是`ContDiff`，其阶为$1$，而`ContDiffAt.hasStrictFDerivAt`是@prop:bder-c1-strict。反函数定理是`HasStrictFDerivAt.toOpenPartialHomeomorph`，局部反函数为`HasStrictFDerivAt.localInverse`，其导数为`HasStrictFDerivAt.to_localInverse`。隐函数定理是`HasStrictFDerivAt.implicitFunction`。可逆算子构成一个开集，由`ContinuousLinearEquiv.isOpen`保证；在巴拿赫代数中，反函数的导数是`hasFDerivAt_ringInverse`。Mathlib中没有@thm:bder-newton[@mathlib2026] 的形式。
