---
title: 补充阅读
---

## 历史

代数函数的积分比曲面更早出现。阿贝尔在1826年提交给巴黎科学院、1841年刊印的一篇论文[@abel1841]中，研究了积分$\int f(x, y) \, dx$的和，其中$x$和$y$满足一个多项式方程。他证明：这类积分中任意多个、$f$相同的积分之和，都可化为固定个数这类积分之和，再加上代数项和对数项。Jacobi 以阿贝尔的名字命名这些积分[@jacobi1832]，并提出了它们的和的反函数问题。

黎曼在1857年把积分放到曲面上研究[@riemann1857]。这种理论中的三种积分就是@exr:sdf-three-kinds。高斯在1799年发现了算术-几何平均与椭圆积分之间的关系@eq:sdf-agm-period。Cox 讲述了这段历史[@cox1984]。

算子$\bar{\partial}$以 Dolbeault 命名。他在1953年用它构造了任意维复流形上的上同调[@dolbeault1953]。@exr:sdf-fermat-periods中费马曲线的周期，见 Rohrlich 附在 Gross 一篇论文后的附录[@rohrlich1978]。

## 后续章节

第4章把第3.7节的内积补全为希尔伯特空间，并在每个上同调类中找到一个调和形式。由此可在每个紧曲面上构造具有给定极点的函数和微分，于是@thm:sdf-degree的假设不再需要。第4章证明$\dim \Omega(X) = g$。第7章把$\Omega(X)$的一组基的周期汇集到$\mathbb{C}^g$中的一个格中，正如$\Lambda$来自环面上的$dz$。

在 Mathlib [@mathlib2026] 中，函数沿圆周的积分记作`circleIntegral`，符号为`∮ z in C(c, R), f z`。$dz/z$在@exr:sdf-lean中的周期是`circleIntegral.integral_sub_inv_of_mem_ball`。赋范空间上的微分形式有外微分`extDeriv`。我们在其中没有找到流形上的微分形式。

## 其他书籍

斯普林格[@springer1957]详细论述了微分、其周期以及存在性定理。福斯特[@forster1981]在其第9节和第10节中发展了$\partial$和$\bar{\partial}$的微积分及留数定理。
