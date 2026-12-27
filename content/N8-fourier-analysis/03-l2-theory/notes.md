---
title: 补充阅读
---

## 历史

帕塞瓦尔于1799年4月5日向巴黎科学院宣读了他的论文，该论文于1806年出版[@parseval1806]。文中未加证明地给出了一个关于两个级数乘积的恒等式，其中@eq:ltwo-polarized是它在傅里叶级数情形的形式。菲舍尔和F. 里斯于1907年在《法国科学院院报》的简报中发表了第3.3节的定理[@riesz1907a; @fischer1907]。菲舍尔引入了均方收敛，并证明了$L^2$是完备的。里斯证明了，对任意正交系，每个平方可和序列都是某个函数的系数序列。

伯恩斯坦于1914年的一篇简报中证明了@thm:ltwo-bernstein[@bernstein1914]。赫尔格洛茨1911年的论文用斯蒂尔杰斯积分表示圆盘内实部为正的幂级数，形式即@exr:ltwo-herglotz-harmonic[@herglotz1911]。维纳在其关于陶伯型定理的长篇论文中证明了他的引理[@wiener1932]。盖尔范德于1941年用巴拿赫代数的极大理想给出了证明[@gelfand1941]。

## 后续内容

第4章用帕塞瓦尔恒等式证明维尔廷格不等式和等周不等式。第6章证明第3.3节在$\mathbb{R}^n$上的类似结论，即普朗歇尔定理。第8章用相同的权$(1 + |\xi|^2)^s$定义$H^s(\mathbb{R}^n)$，并证明当$s > \frac{n}{2}$时它的嵌入。第10章把@thm:ltwo-herglotz推广到局部紧阿贝尔群，即伯克霍夫定理，概率分册P3用特征函数给出了它的表述。

## 其他书籍

@steinshakarchi2003a第3章在3.1至3.3节的水平上证明了均方收敛和帕塞瓦尔恒等式。@katznelson2004第I章论述了绝对收敛级数与伯恩斯坦定理，以及傅里叶–斯蒂尔杰斯系数与赫尔格洛茨定理。其第VIII章用巴拿赫代数证明了维纳引理。

Mathlib 在`AddCircle T`的$L^2$中把标准正交系$(e_n)$记为`orthonormal_fourier`，其稠密性为`span_fourierLp_closure_eq_top`，希尔伯特基为`fourierBasis`，系数为`fourierBasis_repr`[@mathlib2026]。帕塞瓦尔恒等式是`tsum_sq_fourierCoeff`和`hasSum_sq_fourierCoeff`，$L^2$中的收敛是`hasSum_fourier_series_L2`。那里的测度是`haarAddCircle`，总质量为$1$。Mathlib 把@exr:ltwo-herglotz-harmonic的核记为`herglotzRieszKernel`，并通过缓增分布定义了向量空间上的索伯列夫空间。它既没有$H^s(\mathbb{T})$，也没有伯恩斯坦定理和赫尔格洛茨定理。
