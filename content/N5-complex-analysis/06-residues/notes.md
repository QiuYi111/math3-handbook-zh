---
title: 补充阅读
---

## 历史

莱昂哈德·欧拉在1740年发表的一篇论文中得到了级数和$\sum \frac{1}{n^2} = \frac{\pi^2}{6}$[@euler1740b]。他把$\sin x$的根与一个多项式的根相比较，并把这些因子$1 - \frac{x^2}{n^2 \pi^2}$乘起来，但没有证明该乘积收敛。@prop:res-basel用$\frac{\pi \cot \pi z}{z^2}$的留数得到相同的值，第11章证明了正弦函数的乘积公式。

奥古斯丁-路易·柯西在1826年《数学练习》第一卷中引入了“留数”一词以及留数演算 [@cauchy1826]。他用它计算实积分和级数求和，并把有理函数分解为部分分式。他的留数是$f(a + \varepsilon)$展开式中$\frac{1}{\varepsilon}$的系数，即@def:res-residue。

卡米耶·乔丹在《分析教程》第二版中证明了估计式@thm:res-jordan-lemma[@jordan1894]，此后该引理便以他的名字命名。德拉戈斯拉夫·米特林诺维奇与约万·凯奇基奇的书[@mitrinovic1984]收集了本章的方法和许多其他方法，并给出每种方法的历史背景，以及大量用留数计算的积分和级数。

## 后续去向

第七章把留数定理应用于对数导数$\frac{f'}{f}$，得到辐角原理和鲁歇定理。第十一章把$\pi \cot \pi z$写成部分分式之和。第十二章用@prop:res-keyhole的钥匙孔积分推导伽马函数的反射公式，并用@sec:res-sums的级数求ζ函数的值。@sec:res-fourier的傅里叶积分将在N8中再次出现，那里一般地研究傅里叶变换。在P1中，@ex:res-cauchy-fourier的积分是柯西分布的特征函数。

## 其他书籍

[@ahlfors1979, 第4章] 对闭链证明留数定理，并计算相同类别的积分，其中幂函数和对数函数使用钥匙孔围道。[@steinshakarchi2003, 第3章] 用简单围道证明该定理，用矩形围道计算$\frac{\pi}{\sin \pi a}$，并由此推导伽马函数的反射公式。[@needham2023] 借助$\bar f$的向量场的图示讲解留数。在 Mathlib 中，当$n = -1$时@prop:cint-circle-powers的结论是`circleIntegral.integral_sub_inv_of_mem_ball`；高斯积分及其傅里叶变换分别是`integral_gaussian`和`fourierIntegral_gaussian`；巴塞尔和是`hasSum_zeta_two`，对应`riemannZeta_two`；$\pi \cot \pi z$的部分分式是`cot_series_rep`[@mathlib2026]。留数定理本身在 Mathlib 中还没有@thm:res-residue-theorem这种形式。
