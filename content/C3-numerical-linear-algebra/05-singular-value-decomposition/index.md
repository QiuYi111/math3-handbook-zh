---
title: 奇异值分解
---

@fig:svdc-opening展示了阶数为64的模糊矩阵的奇异值。它们从1递减至低于$10^{-16}$，最后几项是噪声。

::: figure fig:svdc-opening {fig=c3-svdc-opening width=0.9}
64阶高斯模糊矩阵@sec:svdc-opening的奇异值，以对数尺度（强调点）用双精度计算。灰色圆圈是该矩阵每个元素分别乘以$1 + 2^{-53} r$（其中$r$在$(-1, 1)$内随机）后的奇异值。两组值在降到$\sigma_{60}$之前一直吻合到1%；低于该值后，差异为2%至26%。虚线为$64 \varepsilon_{\mathrm{mach}} \sigma_1 \approx 1.4 \cdot 10^{-14}$，其上有57个值。
:::

A1证明了每个矩阵都有奇异值分解$A = U \Sigma V^{\mathsf T}$，并从中读出秩、范数以及最佳低秩近似。A1用单边Jacobi方法计算这些因子。本章按数值库的做法计算它们，并探讨计算出的数值究竟意味着什么。

答案从扰动理论开始：矩阵中一个大小为$E$的变化，最多使每个奇异值改变$\lVert E \rVert_2$。Golub、Kahan和Reinsch的算法先把矩阵化为双对角形，再运行一个从不形成$A^{\mathsf T} A$的QR迭代。本章后半部分把SVD当作工具来用：求数值秩、做低秩近似、正则化不适定问题，以及在各变量都带误差的情况下拟合数据。

程序位于`examples/C3/svd/`。

## 目标

学完本章后，你可以：

- 在扰动下给出奇异值变化的界，并说明奇异向量何时敏感；
- 用反射将矩阵化为双对角形式，并计算其代价；
- 对双对角矩阵实施隐式QR步骤，选择移位，并判断何时进行降阶（deflate）；
- 对给定容差定义数值秩，并用截断SVD近似矩阵；
- 将截断奇异值分解（SVD）和Tikhonov正则化视为滤波器，检验离散Picard条件，并通过L曲线选择$\lambda$。
- 从$[A, b]$的最后一个右奇异向量求解总最小二乘问题。

## 预备知识

从A1部分你需要奇异值分解（@thm:svd、@def:svd）、奇异向量（@def:singular-vectors）、由奇异值得到的范数（@thm:norm-sigma）、伪逆（@thm:pseudoinverse）、Eckart与Young定理（@thm:eckart-young）以及Weyl不等式（@lem:weyl-singular）。从A2部分你需要对称矩阵的Weyl定理（@cor:man-weyl）和随机范围查找方法（@prop:nla-range-exact）。从C1部分你需要Wilkinson移位的QR算法（@def:evc-wilkinson-shift）。从本卷你需要Householder QR分解（@alg:qrl-householder-qr）和Givens旋转（@def:qrl-givens）。
