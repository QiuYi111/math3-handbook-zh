---
title: 补充阅读
---

## 历史

@sec:stk-classical中的定理源于物理学。高斯在1813年证明了散度定理的一些情形，用于计算椭球的引力[@gauss1813]。格林在1828年证明了关于势的恒等式[@green1828]，奥斯特罗格拉德斯基则对一般立体证明了散度定理。他在1826年和1827年于巴黎提出该定理，1828年在圣彼得堡宣读了一篇包含该定理、关于热流的论文，并于1831年发表[@ostrogradsky1831]。1827年，高斯还通过曲面在球面上的像的面积来定义曲面的曲率[@gauss1827]，这是通向@sec:stk-link-g3的第一步。

关于曲面及其边界的定理最早出现在汤姆孙1850年7月2日写给斯托克斯的信中。斯托克斯于1854年2月将该定理设为剑桥史密斯奖考试的第8题 [@stokes1905]，此后该定理一直沿用斯托克斯的名字（@exr:stk-katz1979）。卡茨对此历史有详细叙述 [@katz1979]。

Volterra 于 1889 年 [@volterra1889]、Poincaré 于 1899 年 [@poincare1899] 写出了$n$维流形上的高阶积分。他们指出：一个域上某个导出表达式的积分，等于它在其边界上的积分。Cartan 用他的外微分 [@cartan1945] 给出了这个公式现在的外形$\int_M d\omega = \int_{\partial M} \omega$。Spivak 1965 年的小书把这个命题作为多变量分析入门课程的目标 [@spivak1965]，Munkres 随后给出了更详尽的论述 [@munkres1991]。

Jordan 于 1887 年 [@jordan1887] 提出并证明了平面曲线的分离定理，Brouwer 于 1911 年在$\mathbb{R}^n$中证明了拓扑球面的分离定理 [@brouwer1911c]。Samelson 1969 年的注记证明了：任何是$\mathbb{R}^n$的闭子集的超曲面都是可定向的 [@samelson1969]；本章按他的思路（@exr:stk-samelson1969）证明了紧致情形。

## 后续内容

第 10 章建立了德拉姆上同调，即闭形式模去精确形式所得到的空间。斯托克斯定理给出了它的第一批不变量：积分 $\int_{S^1} d\theta = 2\pi$ 表明 $H^1(S^1) \ne 0$，而面积 $4\pi$ 表明 $H^2(S^2) \ne 0$。在紧致、连通、可定向流形上的积分给出了同构 $H^n(M) \cong \mathbb{R}$，而这类流形之间映射的度成为整数。第 12 章建立了李群的左平移所保持的体积形式，如 @exr:stk-lie-orientable 所示。G8「黎曼几何」把散度定理与拉普拉斯-贝尔特拉米算子结合使用@sec:stk-riemannian，并用@sec:stk-link-g3中的联络形式证明了紧致曲面的高斯-博内定理。

## 其他书籍

[@lee2013，第 15、16 章]是最接近的资料来源。第 15 章讲定向、定向二重覆盖和边界定向；第 16 章讲形式的积分，并证明斯托克斯定理，也包括带角流形上的情形。[@spivak1965，第 4 章]对奇异链证明了斯托克斯定理，第 5 章在$\mathbb{R}^n$中证明了带边流形上的斯托克斯定理。[@guillemin1974，第 4 章]讲$\mathbb{R}^n$中流形上形式的积分，其第 2 章用模$2$的度证明了 Jordan-Brouwer 定理。

Mathlib 中，模的定向是 `Orientation`，微积分基本定理是 `intervalIntegral.integral_eq_sub_of_hasDerivAt`（@exr:stk-lean）[@mathlib2026]。关于 $\mathbb{R}^{n+1}$ 中方盒的散度定理是 `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable`。Mathlib 还没有流形的定向、流形上形式的积分，也没有流形上的斯托克斯定理。
