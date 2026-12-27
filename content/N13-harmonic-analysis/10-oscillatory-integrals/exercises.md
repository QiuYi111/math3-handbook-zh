---
title: 练习
---

::: exercise exr:hos-quartic {level=1}
证明对$\lambda > 0$，$\int_{-\infty}^\infty e^{i\lambda x^4} \, dx = 2\Gamma(\frac54) \, e^{i\pi/8} \, \lambda^{-1/4}$作为反常积分成立。这里$2\Gamma(\frac54) = 1.8128$。
:::

::: exercise exr:hos-critical-points {level=1}
设$\varphi(x) = \frac{x^3}{3} - x$。求临界点及其在该处的$\varphi''$。对$a \in C_c^\infty(J)$取$J = (-1, 1)$和$J = (0, 2)$时，积分$e^{i\lambda\varphi} a$的阶是多少？给出$J = (0, 2)$的主项。
:::

::: exercise exr:hos-two-bounds {level=1}
@thm:hos-van-der-corput对$\int_0^1 e^{i\lambda(x^2 + x)} \, dx$在$k = 1$和$k = 2$情形下给出什么界？在哪些$\lambda$时第一个界更好？
:::

::: exercise exr:hos-saddle {level=1}
设 $a \in C_c^\infty(\mathbb{R}^2)$。求临界点 $\varphi(x, y) = x^2 - y^2$ 的符号及积分 $e^{i\lambda\varphi} a$ 的主项。
:::

::: exercise exr:hos-monotone {level=2}
对$\lambda = 1, 2, 3, \dots$，在$[0, \frac{4\pi}{3}]$上找光滑的$\varphi_\lambda$，使$\varphi_\lambda' \ge 1$且$\int_0^{4\pi/3} e^{i\lambda\varphi_\lambda(x)} \, dx = \frac\pi3$。故@thm:hos-van-der-corput需要关于$k = 1$的单调$\varphi'$。设$\frac{dx}{ds} = \frac{1}{3\lambda} (2 + \cos s)$满足$s = \lambda\varphi_\lambda(x)$。
:::

::: exercise exr:hos-amplitude {level=2}
证明 @prop:hos-amplitude。
:::

::: exercise exr:hos-bessel {level=2}
证明 @eq:hos-bessel。
:::

::: exercise exr:hos-dirichlet {level=2}
证明对所有实数$a < b$成立$\big| \int_a^b \frac{\sin x}{x} \, dx \big| \le 8$。
:::

::: exercise exr:hos-segment {level=2}
设$\mu$为平面上线段$\{(t, 0) : 0 < t < 1\}$上的测度$\psi(t) \, dt$，$\psi \in C_c^\infty((0, 1))$，$\int \psi \, dt \ne 0$。在哪些方向上$\hat\mu$不衰减？证明对每个$c > 0$，在$|\xi_1| \ge c |\xi_2|$上它以快于$\frac{1}{|\xi|}$的任意次幂的速度衰减。
:::

::: exercise exr:hos-morse {level=3}
证明 @lem:hos-morse。
:::

::: exercise exr:hos-cubic {level=3}
设$\mu$为曲线$(t, t^3)$上的测度$\psi(t) \, dt$，满足$\psi \in C_c^\infty((-1, 1))$。证明对任意$\xi \ne 0$有$|\hat\mu(\xi)| \le C |\xi|^{-1/3}$。若$\psi(0) \ne 0$，则不可能存在更大的指数。
:::

::: exercise exr:hos-ball {level=3}
证明在半径为 $R \ge 1$ 的球内的 $\mathbb{Z}^3$ 的点的个数为 $\frac{4\pi}{3} R^3 + O(R^{3/2})$。
:::

::: exercise exr:hos-schrodinger {level=3}
设$u$为自由薛定谔方程（@thm:fpde-schrodinger）的解，初值$f$为 Schwartz 函数，其傅里叶变换为$0$且满足$|\xi| \ge 1$。由@thm:hos-stationary-phase推出$|u(x, t)| \le C (1 + |t|)^{-n/2} \, \lVert f \rVert_1$，其中$C = C(n)$。不用@prop:fpde-dispersion。
:::

::: exercise exr:hos-spherical-needed {level=3}
设$n \ge 2$，$p = \frac{n}{n-1}$。证明单位球的示性函数$f$满足$M_S f \notin L^p(\mathbb{R}^n)$。对所有 Borel 函数$f \in L^p(\mathbb{R}^n)$，是否有弱界$|\{M_S f > \alpha\}| \le C\alpha^{-p} \, \lVert f \rVert_p^p$？
:::

::: exercise exr:hos-huxley {level=4 source=huxley2003}
证明 $N(R) = \pi R^2 + O(R^\theta)$ 对于某些 $\theta < \frac23$ 成立。
:::

::: exercise exr:hos-stein-wainger {level=4 source=steinwainger1978}
1. 对每一个$d$，存在一个常数$C_d$，使得对所有$0 < a < b$以及所有次数不超过$d$的实系数多项式$P$，都有$\big| \int_{a < |x| < b} e^{iP(x)} \, \frac{dx}{x} \big| \le C_d$。
2. 对于$f \in C_c^\infty(\mathbb{R}^2)$，设$H_{a, b} f(x) = \int_{a < |t| < b} f(x_1 - t, x_2 - t^2) \, \frac{dt}{t}$。证明$\lVert H_{a, b} f \rVert_2 \le C \lVert f \rVert_2$，其中的常数与$a$和$b$无关。
:::

::: exercise exr:hos-best-constant {level=2 compute=true}
设$C$是使$\big| \int_a^b e^{i\lambda\varphi(x)} \, dx \big| \le C\lambda^{-1/2}$对所有$\lambda > 0$、所有$a < b$及所有满足$|\varphi''| \ge 1$的二次多项式$\varphi$成立的最小数。证明$C = \sqrt2 \sup_{u < v} |F(v) - F(u)|$，其中$F$是第 10.1 节的函数。计算$C$到三位小数，并与$c_2 = 8$比较。
:::

::: exercise exr:hos-lean {level=1 lean=true}
在Lean中证明半径为$10$的圆盘中恰好包含$317$个整数点。
:::

::: lean exr:hos-lean
:::

## 谈谈它

- 向朋友解释：用引言的螺线说明，相位静止的点为何贡献了积分的大部分。
- 讨论：本章哪些证明中曲率决定了结果？
- 项目：在方格纸上对$R$画出半径的圆，即$R = 1, \dots, 12$，数出圆内的点数。将误差与$R^{2/3}$比较。
