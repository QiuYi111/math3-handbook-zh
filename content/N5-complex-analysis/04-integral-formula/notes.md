---
title: 补充阅读
---

## 历史

柯西在都灵居住期间发现了积分公式。在1831年提交给都灵科学院的一篇论文中，他把圆内的函数值写成圆周上的积分@cauchy1831。他把核函数$1/(\zeta - z)$展开成几何级数，如@thm:cif-analytic所示，从而得到该函数的幂级数。他利用积分的估计来估计系数，如@thm:cif-estimates所示。他把这种方法称为极限演算，并将其应用于天体力学中的级数：那里的问题是扰动级数是否收敛。

有界整函数为常数的定理以 Liouville 命名，他在1847年的双周期函数讲座中使用了该定理。这些讲座的笔记直到1880年才由 Borchardt 发表[@borchardt1880]。柯西早在1844年就已发表了这一一般性陈述，所以这个名字只是习惯用法。大多数复分析书籍都用@thm:cif-liouville证明代数基本定理，如@sec:cif-liouville所示。

Morera 于1886年在一篇关于函数论基本定理的短文中证明了柯西定理的逆定理 [@morera1886]。Weierstrass 于1880年证明，若解析函数项级数在每个紧集上一致收敛，则其和是解析的，且导数项级数收敛于该和函数的导数 [@weierstrass1880]。在同一篇论文中，他给出了一个级数，其和在一个区域上是一个解析函数，在另一个区域上是另一个不同的解析函数。这表明一个公式未必只定义一个解析函数。

@thm:cif-general-formula在@sec:cif-general中的证明归功于John Dixon [@dixon1971]。早先对闭链的Cauchy定理的证明使用了方格或区域的拓扑，而Dixon的证明只用了圆盘上的公式和Liouville定理。用圆上的梯形法则计算导数，至少可以追溯到Lyness和Moler [@lynessmoler1967]，他们研究了混叠误差。Trefethen和Weideman综述了梯形法则在周期函数和解析被积函数上的快速收敛，并以Cauchy积分作为主要例子 [@trefethen2014]。

## 它去了哪里

第五章将@eq:cif-annulus的两个积分展开为洛朗级数，并对孤立奇点进行分类。第六章将一般公式化为留数定理。第七章用辐角原理计算零点，并用@thm:cif-weierstrass证明Hurwitz定理。第八章从@prop:cif-mean-value和@exr:cif-poisson的Poisson公式出发。第九章用最大模原理证明Schwarz引理。第十章用Cauchy估计证明关于正规族的Montel定理，这是黎曼映射定理的主要一步。第十一章将估计推广为有限阶整函数理论，第十二章用@thm:cif-weierstrass和@thm:cif-identity定义伽马函数与zeta函数并对其进行延拓。@sec:cif-computing的离散公式是许多计算解析函数导数、零点和围道积分的程序的基础。

## 其他书籍

[@ahlfors1979，第4章]证明了闭链的Cauchy定理及指标条件，并推导出积分公式、泰勒级数和解析函数的局部性质。[@steinshakarchi2003，第2章]用几页篇幅得到积分公式、Liouville定理、Morera定理和恒等定理，用到圆盘上的定理和简单围道。[@trefethen2014]给出了圆上梯形法则的许多数值例子。

在 Mathlib [@mathlib2026] 中，圆盘上的柯西公式是 `DiffContOnCl.two_pi_i_inv_smul_circleIntegral_sub_inv_smul`，球上的幂级数是 `DifferentiableOn.hasFPowerSeriesOnBall`，其柯西幂级数为 `hasSum_two_pi_I_cauchyPowerSeries_integral`。导数的估计是 `Complex.norm_deriv_le_of_forall_mem_sphere_norm_le`。利奥维尔定理是 `Differentiable.apply_eq_apply_of_bounded`，其多项式形式是 `Differentiable.exists_eq_polynomial_eval_of_isBigO_pow`，代数基本定理是 `Complex.exists_root`。莫雷拉定理在 `Complex.isConservativeOn_and_continuousOn_iff_isDifferentiableOn` 中，魏尔斯特拉斯定理是 `TendstoLocallyUniformlyOn.differentiableOn` 且 `TendstoLocallyUniformlyOn.deriv`。零点的阶是 `analyticOrderAt`，恒等定理是 `AnalyticOnNhd.eqOn_of_preconnected_of_frequently_eq`。最大模原理是 `Complex.eqOn_of_isPreconnected_of_isMaxOn_norm` 和 `Complex.norm_le_of_forall_mem_frontier_norm_le`。
