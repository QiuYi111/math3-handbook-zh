---
title: 可求长集
---

一根弯曲的导线、肥皂泡的表面和一团尘埃都有大小。对前两者，我们还能在几乎每一个点知道一个方向：切线或切平面。尘埃则没有。@fig:rcfb-opening展示了一条无限长的曲线，以及这种尘埃构造的三个步骤。本章研究既具有有限测度、又在几乎每一个点都有切平面的集合。

::: figure fig:rcfb-opening {fig=n20-rcfb-opening width=0.95}
(a) 科赫曲线的第五阶段。(b) 至 (d) 四角集的阶段$F_1$、$F_2$和$F_3$。集合$F$的长度介于$1.34$和$1.42$之间，但它不包含任何弧段。
:::

这些就是可求长集。它们不必光滑、闭或连通，但面积公式和余面积公式在它们上面成立。

## 目标

学完本章后，你可以：

- 用$C^1$类曲面覆盖一个可求长集，至多差一个零测集；
- 求近似的切平面，并证明它们几乎处处存在；
- 在可求长集上使用面积公式和余面积公式；
- 根据切平面证明一个集合或一个测度是可求长的；
- 把一个有限测度的集合分成可求长部分和纯不可求长部分；
- 证明四角集的几乎所有的投影都是零测集。
- 用一条曲线描述一个有限长度的紧连通集，并证明长度在这类集合上是下半连续的；
- 计算贝塔数，并说明它们能告诉我们关于曲线的什么。

## 先决条件

来自 N6：利普希茨映射和相似映射下的豪斯多夫测度（@prop:haus-lipschitz、@prop:haus-scaling），豪斯多夫维数（@thm:haus-jump）以及自相似集（@thm:haus-self-similar）。同样来自 N6：内正则性（@prop:rmk-inner-finite），密度点（@thm:ldiff-density），控制收敛定理（@thm:mct-dominated）以及拉东-尼科迪姆定理（@thm:radn-radon-nikodym）。一个例子用到独立数字（@prop:fub-independent-sequences）、马尔可夫不等式（@prop:lint-markov）以及博雷尔-坎泰利引理（@prop:mct-borel-cantelli）。来自 N3：区间是连通集的像（@cor:mcon-ivt），豪斯多夫距离（@def:cmap-hausdorff-distance、@thm:cmap-hausdorff-complete），紧性（@thm:cpt-sequential-equivalence），以及阿尔泽拉-阿斯科利定理（@thm:asc-arzela-ascoli）。同样来自 N3：反函数定理和隐函数定理（@thm:bder-inverse-function、@thm:bder-implicit-function），以及一个练习中用到全变差（@def:bv-bounded-variation、@prop:bv-additive）。

来自第一章：豪斯多夫测度及其常数（@eq:hcov-hausdorff），弱*极限（@def:hcov-weak-star、@prop:hcov-weak-limits、@thm:hcov-weak-compactness），测度的微分（@thm:hcov-differentiation）和密度（@sec:hcov-densities、@thm:hcov-density-comparison、@cor:hcov-density-bounds）。来自第二章：利普希茨映射的延拓（@thm:lipf-kirszbraun），拉ademacher 定理（@thm:lipf-rademacher），用$C^1$类映射逼近（@thm:lipf-lusin），以及水平集上的导数（@exr:lipf-level）。来自第三章：雅可比行列式（@def:arco-jacobian），带变量替换的面积公式（@thm:arco-area、@cor:arco-change），利普希茨曲线的长度（@prop:arco-surfaces），艾伦伯格不等式（@thm:arco-eilenberg）以及余面积公式（@thm:arco-coarea）。

测度 $\mathcal{H}^s$具有归一化性质 @def:hcov-hausdorff。我们记 $\mathbf{G}(n, m)$为 $\mathbb{R}^n$中维数为 $m$的线性子空间的集合，$P_T$为投影到 $T$上的正交投影，$T^\perp$为正交补空间。测度 $\mu \llcorner E$是限制 $A \mapsto \mu(A \cap E)$，$\omega_m$是 $\mathbb{R}^m$单位球的体积。集合 $A$的勒贝格测度是 $|A|$。函数 $\varphi \colon U \to T^\perp$与 $U \subset T$的图像为点集 $u + \varphi(u)$。
