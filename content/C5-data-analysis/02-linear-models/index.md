---
title: 实践中的线性模型
---

每增加1000磅重量，汽车的每加仑里程损失多少？@fig:linm-opening绘制了392辆汽车的燃油效率与其重量的关系图，并加入了最小二乘法拟合的直线，该直线显示为每加仑7.6英里。但数据点呈现弯曲趋势，汽车来自三个不同区域，少数车辆偏离直线较远，且随着重量变化，数据的离散程度也发生变化。本章将拟合能够考虑这些事实的线性模型。

::: figure fig:linm-opening {fig=c5-linm-opening width=0.85}
392辆完整汽车（Auto MPG数据集）的燃油经济性与重量关系图。最小二乘法拟合直线$\hat y = 46.22 - 7.65\, x$中，$x$表示以千磅为单位的重量；直线从1600磅时的约34.0英里/加仑下降到5100磅时的约7.2英里/加仑。数据点呈弯曲趋势：轻型汽车部分较陡，重型汽车部分较平缓。
:::

P2第10章给出了线性模型的理论。本章讲实践，基于一张真实的数据表：稳定的计算、曲线与类别、诊断，以及能抵抗异常值或跟随分位数的拟合。程序位于`examples/C5/linmodel`。

## 目标

学完本章后，你可以：

- 用Householder QR方法拟合线性模型，并证明中心化如何改变条件数；
- 拟合多项式和回归样条，给出范德蒙德设计矩阵条件数的界，并计算B样条；
- 对分类预测变量及其交互作用进行编码，并说明为什么交互作用模型仍保留主效应。
- 阅读残差图、杠杆值和Cook距离，并对响应变量进行变换；
- 证明一个异常点会破坏最小二乘法，并通过 IRLS 方法拟合 Huber M-估计量，且每一步都能降低目标函数。
- 证明样本分位数使检查损失最小，并用单纯形法拟合分位数回归。

## 预备知识

引自 P2 第 10 章：线性回归模型、设计矩阵与指示变量回归元（@def:ols-design-matrix）、最小二乘估计量（@thm:ols-estimator-formula）、帽子矩阵（@prop:ols-hat-properties）、帽子值与库克距离（@def:ols-hat-value，@def:ols-cooks-distance）。引自 P2 第 12 章：F 检验（@thm:nlm-f-test）与加权最小二乘（@def:nlm-gls）。引自 P2 第 1 章：中位数、样本分位数与中位数绝对偏差（@def:desc-sample-quantile，@def:desc-mad）。引自 A1：正规方程、用 QR 求解最小二乘以及条件数（@thm:normal-equations，@thm:least-squares-qr，@def:condition-number）。引自 C3 第 4 章：Householder QR 及其向后稳定性（@thm:qrl-ls-backward-stable）。引自 C1 第 3 章：范德蒙矩阵与三次样条（@def:itp-vandermonde，@def:itp-spline）。引自 C4：凸函数与次梯度（第 2 章），以及线性规划、其对偶和单纯形法（第 5 章，@def:lpsx-dual，@thm:lpsx-duality，@alg:lpsx-revised）。引自第 1 章：Auto MPG 数据与独热编码的秩（@prop:dmx-one-hot-rank）。
