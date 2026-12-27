---
title: 补充阅读
---

## 历史

达朗贝尔在1747年把弦的解表示为两个波 [@dalembert1747]。傅里叶的书用级数解了圆环上的热方程，用积分解了直线上的热方程 [@fourier1822】。@exr:fpde-fourier-line是他的公式之一。泊松研究了相同的积分以及求和公式 [@poisson1823]。基尔霍夫在光学理论中证明了他的公式，其中尖锐的波前就是惠更斯原理 [@kirchhoff1883]。泊松早已解出了空间中给定初值的问题。

塔乔诺夫在1935年证明了在界$C e^{a x^2}$下的唯一性，并给出了一个不唯一的例子 [@tychonoff1935b]。薛定谔在他1926年著作的第四部分写出了含时间的方程 [@schrodinger1926]。

## 它去了哪里

这是卷册的最后一章。N9 接下来研究微分方程，证明了此处仅陈述的内容：Tychonoff 的例子、Kirchhoff 公式以及各维度中的有限传播速度。它还处理有边界的区域，其中对 $\mathbb{R}^n$ 的变换不能直接应用。N11 研究具有变量系数的椭圆方程。N12 将 $\Delta$ 和 $i\Delta$ 视为无界算子。N13 提出哪些乘子作用于 $L^p$ 对应 $p \ne 2$。N23 研究特殊函数，例如贝塞尔函数，N24 研究类似 @ex:fpde-integral-equation 的积分方程。第七章的雅可比函数以及有限群上的变换引出 T3 中的数论，C6 使用相同的乘子作为信号滤波器。

## 其他书籍

[@evans2010, 第2章] 用核函数讨论热方程和波动方程，第4.3节则用变换方法。[@folland1999, 第8章] 把变换用于同样的方程。[@steinshakarchi2003a, 第5、6章] 对缓减函数做了同样的事，并讨论了三维中的波。[@hormander1983] 讨论缓增分布的变换及其在微分方程中的应用。

Mathlib 把@def:fpde-multiplier中的算子实现为`SchwartzMap.fourierMultiplierCLM`和`TemperedDistribution.fourierMultiplierCLM` [@mathlib2026]。命题@prop:fpde-laplacian-multiplier的第一部分是`TemperedDistribution.laplacian_eq_fourierMultiplierCLM`。谓词`TemperedDistribution.MemSobolev`和算子`TemperedDistribution.besselPotential`给出@thm:fpde-elliptic空间。我们在其中没有找到关于热方程、波动方程或薛定谔方程的定理。
