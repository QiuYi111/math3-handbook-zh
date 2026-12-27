---
title: 本章小结
---

- 范数为$1$的窗的短时变换保持能量，第二个窗可以还原（@thm:tfrq-orthogonality）。一个值通过面积至少为$\frac1\pi$的窗来看信号（@prop:tfrq-box）。长窗能分辨音调，短窗能分辨点击声。
- 如果两个窗的乘积之和为常数，记录就能由各部分还原（@prop:tfrq-overlap-add）。步长为$\frac N4$的汉恩窗给出$2$，其平方为$\frac32$。
- 格里芬-林[Griffin-Lim]算法对给定的模找到一个记录。它的误差从不增大，但可能停在错误的记录处（@prop:tfrq-griffin-lim）。
- 框架把每个向量的能量保持在$A$与$B$之间。对偶框架以能量最小的系数重建该向量（@thm:tfrq-dual-frame）。一个简单的迭代在每一步用因子$\frac{B - A}{B + A}$算出这些系数（@prop:tfrq-frame-algorithm）。
- 对于支撑在长度为$\frac1b$的区间内的窗，Gabor系统的框架算子是乘以$\frac1b G$（@thm:tfrq-painless）。对每个$ab < 1$，都存在光滑紧框架（@prop:tfrq-smooth-tight）。
- 当$ab = 1$时，标准正交基的窗在时间或频率上的展宽为无穷大（@thm:tfrq-balian-low）。
- 带重叠的加窗余弦构成标准正交基，窗函数光滑时也成立（@thm:tfrq-mdct）。
- 解析信号保留正频率并给出瞬时频率。啁啾的脊线在$\sigma^2 = \frac{1}{4\pi|c|}$（@prop:tfrq-chirp）处最窄。
- 威格纳分布不需要窗，边缘分布也正确，但它有交叉项（@prop:tfrq-wigner）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_g f$ | 具有窗函数$g$的短时傅里叶变换 | @sec:tfrq-stft |
| $g_{x, \xi}$ | 窗口 $g$ 移动到时间 $x$ 和频率 $\xi$ | @sec:tfrq-stft |
| $\Delta(g)$ | 函数在 $L^2$ 中的展开 | @sec:tfrq-stft |
| $g_\sigma$ | 高斯窗，其展宽为 $\sigma$ | @sec:tfrq-stft |
| $X_m[k]$ | 一段记录的短时变换 | @sec:tfrq-discrete |
| $\Phi$ | 向量到其系数的分析映射 | @sec:tfrq-frames |
| $\Phi^+$ | 分析映射的伪逆 | @sec:tfrq-discrete |
| $\tilde\varphi_n$ | 对偶框架的向量 | @sec:tfrq-frames |
| $f_+$ | 实函数的解析信号 $f$ | @sec:tfrq-chirp |
| $\nu_f(t)$ | $f$在$t$处的瞬时频率 | @sec:tfrq-chirp |
| $W_f(x, \xi)$ | $f$的威格纳分布 | @sec:tfrq-chirp |
