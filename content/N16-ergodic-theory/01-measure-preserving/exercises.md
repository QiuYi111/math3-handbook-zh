---
title: 练习
---

::: exercise exr:mps-square {level=1}
$Tx = x^2$是否在$[0, 1]$上保持勒贝格测度？找出两个在$[0, 1]$上的概率，使其保持。
:::

::: exercise exr:mps-tent {level=1}
证明帐篷映射$x \mapsto 1 - \lvert 1 - 2x \rvert$在$[0, 1]$上保持$m$。
:::

::: exercise exr:mps-words {level=1}
计算@ex:mps-markov的马尔可夫移位中长度为$2$的所有柱形集的测度。为什么$01$和$10$有相同的测度？
:::

::: exercise exr:mps-kernel {level=1}
在由行向量$(3, 1)$和$(1, 1)$构成的矩阵所定义的环面映射下，$\mathbb{T}^2$中有多少个点映射到$0$？找出这些点。
:::

::: exercise exr:mps-increase {level=2}
设$T$保持概率$\mu$，设$f : X \to \mathbb{R}$可测且满足$f \circ T \ge f$几乎处处成立。证明$f \circ T = f$几乎处处成立。函数$f$不必可积。
:::

::: exercise exr:mps-factor-ergodic {level=2}
证明：一个遍历系统的因子是遍历的。一个遍历系统的扩展一定是遍历的吗？
:::

::: exercise exr:mps-square-not-ergodic {level=2}
找出一个遍历系统 $(X, \mathcal{B}, \mu, T)$，使得 $T^2$不是遍历的。
:::

::: exercise exr:mps-boole {level=2}
设$Tx = x - \frac1x$（对实数$x \ne 0$），且$T0 = 0$。证明每个$y$有两个非零原像$x, x' \neq 0$满足$x + x' = y$。由此得出$T$在$\mathbb{R}$上保持勒贝格测度。
:::

::: exercise exr:mps-translation {level=2}
证明：由$(\alpha_1, \alpha_2)$诱导的$\mathbb{T}^2$的平移是遍历的，当且仅当$1, \alpha_1, \alpha_2$在$\mathbb{Q}$上线性无关。
:::

::: exercise exr:mps-det-preimages {level=3}
设$A$为一个$d \times d$整数矩阵，满足$\det A \ne 0$。证明其环面映射的每个值恰有$\lvert \det A \rvert$个原像。
:::

::: exercise exr:mps-interval-exchange {level=3}
将$[0, 1)$从左到右分成三个长度依次为$a, b, c > 0$的区间，再通过平移把它们按另一种顺序放回。证明此映射保持$m$。找出一种不同于原顺序的排列，使得即使$a, b, c$在$\mathbb{Q}$上线性无关，该映射也不是遍历的。
:::

::: exercise exr:mps-extension-ergodic {level=3}
标准系统的自然扩展是遍历的，当且仅当该系统本身是遍历的。
:::

::: exercise exr:mps-baker {level=3}
证明@prop:mps-baker。
:::

::: exercise exr:mps-piecewise-linear {level=3}
设$0 = t_0 < t_1 < \dots < t_n = 1$，并设$I_i = (t_{i-1}, t_i)$。在每个$I_i$上，令$T$为斜率为$s_i \ne 0$的仿射映射，令$T$把$I_i$映到由这些区间组成的并集上（至多除去有限个点）。证明$T$保持一个概率，其密度在每个$I_i$上为常数。
:::

::: exercise exr:mps-boole-ergodic {level=4 source=adlerweiss1973}
设$T$是@exr:mps-boole的博勒映射。证明博雷尔集$A \subseteq \mathbb{R}$若满足$T^{-1}A = A$，则满足$m(A) = 0$或$m(\mathbb{R} \setminus A) = 0$。提示：对$z = x + iy$且$y > 0$，令$\omega_z$为$\mathbb{R}$上密度为$\frac1\pi \cdot \frac{y}{(x - t)^2 + y^2}$的概率。证明$T_*\omega_z = \omega_{Tz}$且$Tz = z - \frac1z$。
:::

::: exercise exr:mps-ulam-converges {level=4 source=li1976}
设$0 = t_0 < \dots < t_r = 1$，设$T$是$[0, 1]$上的映射，在每个$[t_{i-1}, t_i]$上都是$C^2$的（端点处的值可作调整），并满足$\lvert T' \rvert \ge \lambda > 2$。假设$T$恰好保持一个具有密度的概率，设其密度为$\rho$。设$\rho_n \ge 0$是在乌拉姆方法的$n$个单元上为常数的密度，且在该方法的一步下保持不变。证明$\rho_n$存在且$\lVert \rho_n - \rho \rVert_1 \to 0$。
:::

::: exercise exr:mps-beta {level=2 compute=true}
用乌拉姆方法，以$1024$个单元计算$x \mapsto \beta x \bmod 1$在$\beta = 1.5$、$1.8$和$\pi$下的不变密度。将它与$10^6$个点的轨道的直方图作比较。密度在$0$附近和$1$附近各取什么值？
:::

::: exercise exr:mps-lean {level=2 lean=true}
让$T$保持测度$\mu$。用Lean配合Mathlib证明：对每个$n$和每个可测函数$A$，有$\mu(T^{-n}A) = \mu(A)$。
:::

## 谈谈它

一位朋友使用浮点数计算倍增映射的轨道，并说所有轨道最终都会到达$0$。程序显示了什么，又遗漏了什么？关于该映射，计算机能用有限位数回答哪些问题？
