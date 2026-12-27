---
title: 本章小结
---

- 由 $N$ 个等距采样点得到的三角插值，其系数为 $\tilde{c}_k = F_k/N$。其中 $F$ 是采样点的未缩放离散傅里叶变换（@def:tgi-interpolant）。当 $N$ 为偶数时，最高次项为 $\tilde{c}_{N/2} \cos(Nx/2)$。该插值存在，在 $N$ 维空间中唯一，且实数据给出实插值（@thm:tgi-interpolant）。
- 波 $e^{i(k + N)x}$ 与波 $e^{ikx}$ 的采样值相同。因此 $\tilde{c}_k$ 是精确系数 $c_{k + mN}$（@thm:tgi-aliasing）之和，插值误差不超过尾项 $\sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert$ 的两倍。
- 对于在条带 $\lvert \operatorname{Im} z \rvert < a$ 内解析的周期函数，系数按 $e^{-a \lvert k \rvert}$ 的速度衰减，插值误差按 $e^{-aN/2}$ 的速度衰减（@thm:tgi-geometric）。对此类函数，梯形法则的误差是 $e^{-aN}$ 阶的（@prop:tgi-trapezoid-periodic）。
- 基 2 FFT 把长度为 $N$ 的变换拆成两个长度为 $N/2$ 的变换，并用 $N/2$ 个蝶形运算组合（@def:tgi-butterfly）。它需要 $\frac{N}{2} \log_2 N$ 次复数乘法（@thm:tgi-fft-count）。迭代形式先做位反转置换（@def:tgi-bit-reversal）；逆变换是先取共轭、再做正变换（@prop:tgi-inverse）。
- 变换将循环卷积转化为逐项相乘（@thm:tgi-convolution）。通过零填充至长度 $L + M - 1$，循环卷积得到线性卷积（@prop:tgi-zero-padding），因此多项式和大整数可以在 $O(n \log n)$ 次运算中相乘。
- 谱微分把 $\tilde{c}_k$ 乘以 $ik$（@prop:tgi-spectral-derivative）。对周期解析函数，它按几何速率收敛，而中心差分为 $O(h^2)$；但它会把噪声放大到阶为 $N$ 的倍数。
- $n + 1$ 个切比雪夫点上插值多项式的切比雪夫系数，由对一个偶序列做一次长度为 $2n$ 的 FFT 得到，即离散余弦变换（@def:tgi-dct，@prop:tgi-chebyshev-dct）。
- FFT的舍入误差在2-范数下增长速度如同$u \log_2 N$，而直接求和的误差界增长速度如同$N$的幂；测得的误差增长速度如同$\log N$和$\sqrt{N}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\omega_{N}$ | 单位根 $e^{2\pi i/N}$ | @sec:tgi-interpolation |
| $F_{k}$ | 样本的未归一化离散傅里叶变换 $\sum_j f_j \omega^{-jk}$ | @sec:tgi-interpolation |
| $\tilde{c}_{k}$ | 样本在$N$个点上的离散傅里叶系数 $F_k/N$ | @sec:tgi-interpolation |
| $a \circledast b$ | 两个长度为$N$的向量的圆周卷积 | @sec:tgi-convolution |
