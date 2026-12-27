---
title: 本章小结
---

- 当光滑振幅的支集中没有临界点时，振荡积分比$\frac1\lambda$的任意次幂衰减得更快（@thm:hos-nonstationary）。因此只有临界点起作用（@cor:hos-localization）。
- 界限$|\varphi^{(k)}| \ge 1$给出$c_k \lambda^{-1/k}$，在每个区间（@thm:hos-van-der-corput）上具有$c_k = 5 \cdot 2^{k-1} - 2$。对于$k = 1$，导数$\varphi'$必须是单调的。
- 非退化临界点产生量级为$\lambda^{-n/2}$的主项，由 Hessian 及其符号决定（@thm:hos-one-variable，@thm:hos-stationary-phase）。Morse 引理使常数关于参数一致（@lem:hos-morse）。
- 曲率非零的曲面上光滑测度的变换按$|\xi|^{-(n-1)/2}$衰减（@thm:hos-surface-decay）。
- 半径为$R$的圆盘包含$\pi R^2 + O(R^{2/3})$个整数点（@thm:hos-lattice）。
- 混合 Hessian 可逆的算子，在$L^2$上的范数至多为$C\lambda^{-n/2}$（@thm:hos-hormander）。
- 球面极大函数在$L^p(\mathbb{R}^n)$上，当$n \ge 3$且$p > \frac{n}{n-1}$时有界，当$p \le \frac{n}{n-1}$时无界（@thm:hos-spherical，@ex:hos-spherical）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F(u)$ | $e^{it^2}$在$[0, u]$上的积分 | @sec:hos-opening |
| $I(\lambda)$ | 相位为$\varphi$、振幅为$a$的积分 | @sec:hos-nonstationary |
| $\operatorname{sgn} H$ | Hessian 的符号 $H$ | @sec:hos-several-variables |
| $Q$ | 带符号的平方和 | @sec:hos-several-variables |
| $\sigma$ | 曲面测度 | @sec:hos-surfaces |
| $\chi_R$, $N(R)$ | 半径为 $R$ 的圆盘及其整数点个数 | @sec:hos-lattice |
| $T_\lambda$ | 核为$e^{i\lambda\varphi(x, y)} a(x, y)$的算子 | @sec:hos-operators |
| $A_r f$, $M_S f$ | 球面上的平均值与球面最大函数 | @sec:hos-spherical |
| $\sigma^j$ | $\sigma$在频率大小为$2^j$的部分 | @sec:hos-spherical |
