---
title: 本章小结
---

- 模$\Omega_{B/A}$的生成元是$db$，它表示$B$在$A$上的导子。当$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$时，它是偏导数矩阵（@prop:smo-jacobian）的余核。
- 两个正合序列分别计算$A \to B \to C$和商$C = B/J$（@thm:smo-sequences）的微分。对于有限生成扩张$K/k$，若$k$是完美的，则$\dim\Omega_{K/k}$是超越次数（@prop:smo-fields）。
- 这些模粘合成层$\Omega_{X/S}$，即对角线的余法层（@prop:smo-affine-sheaf）。在$\mathbb{P}^n$上，Euler序列计算了它（@thm:smo-euler）。
- 若一个态射局部由$n$个变量中的$r$个方程给出，且有一个可逆的$r \times r$子式，则它是光滑的。此时$\Omega_{X/S}$是秩为$n - r$的局部自由模（@prop:smo-locally-free）。
- 在域上，光滑意味着$\Omega$的秩等于维数。光滑蕴含正则，且在完美域上，反之亦然（@thm:smo-regular）。曲线$y^2 = x^p - t$是正则但不光滑（@ex:smo-regular-not-smooth）。
- 平展意味着相对维数为$0$的光滑。光滑态射局部上是仿射空间上的平展态射（@thm:smo-etale-local）。
- 当一阶加厚有局部提升、至多一个提升、恰好一个提升时，该态射分别是光滑、无分歧和平展的（@thm:smo-lifting）。Hensel引理是其推论（@cor:smo-hensel）。
- 典范层是$\omega_X = \det\Omega_X$。对于$\mathbb{P}^n$中次数为$d$的光滑超曲面，它是$\mathcal{O}(d - n - 1)$（@cor:smo-hypersurface）。
- 在$\mathbb{C}$上，光滑方案的光滑态射是作为流形的子浸入的代数映射（@prop:smo-submersion）。
- 平面曲线的不良素数通过结果式（@alg:smo-bad-primes）求得。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A[\varepsilon]$ | 双数 $A[x]/(x^2)$ | @sec:smo-opening |
| $\Omega_{B/A}$, $d$ | Kähler微分模及其导出 | @sec:smo-kaehler |
| $\Omega_{X/S}$ | $X$在$S$上的微分层 | @sec:smo-sheaf |
| $\mathcal{I}/\mathcal{I}^2$ | 闭浸入的余法向层 | @sec:smo-sheaf |
| $\det\mathcal{E}$ | 一个局部自由层的上外幂 | @sec:smo-canonical |
| $\omega_{X/S}$, $\omega_X$ | 标准层 | @sec:smo-canonical |
| $K_X$ | 一个典范除子 | @sec:smo-canonical |
