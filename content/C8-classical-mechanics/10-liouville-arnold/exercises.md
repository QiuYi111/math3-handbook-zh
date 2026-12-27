---
title: 练习
---

::: exercise exr:larn-two-oscillators {level=1}
设$H = \frac12(p_1^2 + p_2^2) + \frac12(q^1)^2 + 2(q^2)^2$。给出两个对合的积分，并找出它们相关的所有点。描述当$f_1 > 0$和$f_2 = 0$时的水平集$M_f$。
:::

::: exercise exr:larn-oscillator-action {level=1}
求振子$H = p^2/(2m) + \frac12m\nu^2q^2$的作用量$I(E)$和周期。然后求$n$个解耦振子的作用量和$E(I)$。
:::

::: exercise exr:larn-closed-orbits {level=1}
$T^2$上的一个运动满足$\nu = (1, \frac12)$。直接证明它是周期运动，并求其周期。每个角各绕几圈？求角度$\varphi' = A\varphi$，使得$\nu' = (\frac12, 0)$。
:::

::: exercise exr:larn-central-involution {level=1}
在平面中设$H = \frac1{2m}(p_1^2 + p_2^2) + U(r)$，使用坐标$(q^1, q^2, p_1, p_2)$，并设$M_z = q^1p_2 - q^2p_1$。由偏导数计算$\{M_z, H\}$，并证明它等于$0$。
:::

::: exercise exr:larn-commuting {level=2}
证明 @prop:larn-commuting。
:::

::: exercise exr:larn-open-orbit {level=2}
证明@lem:larn-open-orbit。明确指出在何处使用了$Y$的连通性，以及在何处使用了$\dim Y = n$。
:::

::: exercise exr:larn-lagrangian {level=2}
证明 @prop:larn-lagrangian。
:::

::: exercise exr:larn-period {level=2}
用两种方法证明@cor:larn-period：从@lem:larn-actions-independent出发，以及从@thm:larn-action-angle出发。
:::

::: exercise exr:larn-separatrix {level=2}
计算单摆$H = \frac12p^2 - \nu^2\cos q$分离轨线内部的面积和那里的作用量。将它和$E/\nu$比较，即在振子底部频率相同的线性振子，能量高出底部$2\nu^2$时的作用量。
:::

::: exercise exr:larn-central-actions {level=2}
在平面中设$U = -k/r + c/r^2$，其中$k > 0$，并设$M > 0$、$M^2 + 2mc > 0$。利用@prop:larn-kepler-degenerate证明
$$ I_r = k\sqrt{\frac m{-2E}} - \sqrt{M^2 + 2mc} . $$
求$E(I_r, I_\theta)$和$\nu_\theta/\nu_r$。证明当$c \ne 0$时系统是非退化的。
:::

::: exercise exr:larn-discrete-second {level=3}
给出一个不用投影的@prop:larn-discrete-subgroups的第二证明。设$u_1, \dots, u_d \in \Gamma$线性无关，$d$尽可能大。对每个$j$，考虑$\Gamma$中满足$c_1, \dots, c_{j - 1} \in [0, 1]$和$c_j \in (0, 1]$的元素$\sum_{i \le j}c_iu_i$。从中选一个$c_j$最小的，记为$v_j$。
:::

::: exercise exr:larn-tori-second {level=3}
给出@thm:larn-tori的一个使用微分形式的第二证明。设$\alpha^1, \dots, \alpha^n$为$Y$上的$1$-形式，且$\alpha^i(X_j) = \delta_{ij}$。证明这些形式是闭的。证明$x \mapsto \int_{x_0}^x(\alpha^1, \dots, \alpha^n)$是良定义的映射$Y \to \mathbb{R}^n/\Gamma$，且它与轨道映射互为逆映射。
:::

::: exercise exr:larn-two-degrees {level=3}
设$n = 2$。不使用@prop:larn-discrete-subgroups和@thm:larn-tori，给出第10.2至10.4节中@thm:larn-liouville-arnold命题1和2的第二个证明。取$\Gamma$的最短向量$v \ne 0$，取闭曲线$C = \{g^{sv}(x_0)\}$，以及与$v$独立的向量$w$。沿流$g^{rw}$追踪$C$上的点，直到它们首次回到$C$。
:::

::: exercise exr:larn-action-angle-one {level=3}
证明@thm:larn-action-angle对$n = 1$成立，不使用第10.6节的引理。从一条横跨各水平集的曲线$\sigma(E)$出发，用沿该曲线的时间$t$和$E$作为坐标。证明$\omega = dt \wedge dE$。然后求出$\varphi$和$I$。
:::

::: exercise exr:larn-top {level=3}
证明拉格朗日陀螺是刘维尔可积系统。在$0 < \theta < \pi$处使用欧拉角，在其他地方利用连续性。然后证明在睡陀螺状态下$dM_3 = dM_z$成立。
:::

::: exercise exr:larn-delaunay {level=3}
由@prop:hjac-delaunay可知，在开普勒问题状态的一个开集上，存在坐标$(\ell, g, h, \Lambda, M, M_3)$，其角度为$\ell, g, h$模$2\pi$，且$\omega = d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$、$H = -mk^2/(2\Lambda^2)$成立。$(\Lambda, M, M_3)$的取值填满集合$\lvert M_3\rvert < M < \Lambda$。证明它们是作用-角变量。求频率映射、所有共振$z$，以及环面上包含一条轨道的最小闭集。证明$\Lambda$、$M$、$M_3$分别是积分$\frac1{2\pi}\oint\lambda$，只差一个常数。
:::

::: exercise exr:larn-liouville-note {level=4 source=liouville1855}
这是刘维尔笔记中的定理，适用于不依赖于$t$的$H$。设$F_1, \dots, F_n$是$H = E(F_1, \dots, F_n)$的积分，彼此对合，且在$T^*Q$的一点附近满足$\det(\partial F_i/\partial p_j) \ne 0$。(a) 证明在该点附近，可由$F = a$解出$p_i = w_i(q, a)$，且固定$a$时$\sum_iw_i\,dq^i$是恰当的。(b) 设$S(t, q, a)$满足$dS = \sum_iw_i\,dq^i - E(a)\,dt$，其中$a$固定，且$S$关于$a$光滑。证明$\partial S/\partial a_j$沿每条运动轨道保持不变。(c) 证明方程$\partial S/\partial a_j = b_j$在该点附近确定$q(t)$。
:::

::: exercise exr:larn-ellipsoid {level=4 source=jacobi1866}
设$0 < a_1 < a_2 < a_3$、$B = \operatorname{diag}(1/a_1, 1/a_2, 1/a_3)$，并设$\mathcal{E}$为$\mathbb{R}^3$中的椭球面$\langle Bx, x\rangle = 1$。一个单位质量的自由质点在$\mathcal{E}$上沿测地线运动。(a) 证明$x'' = -\mu Bx$并求出$\mu$。(b) 证明$J = \langle Bx, Bx\rangle\langle Bx', x'\rangle$沿运动保持不变。(c) 证明该系统是刘维尔可积的。水平集的正则连通分支是什么样子？
:::

::: exercise exr:larn-compute-period {level=2 compute=true}
用@alg:larn-agm和振幅为$\pi/2$的单摆周期计算$K(1/\sqrt2)$。再用@alg:larn-action和@alg:larn-frequency计算同一周期，其中$h = 10^{-2}, 10^{-3}, 10^{-4}$。误差如何依赖于$h$？
:::

::: exercise exr:larn-lean {level=2 lean=true}
$\mathbb{R}$的一个离散子群是循环群（即@prop:larn-discrete-subgroups，其中$n = 1$）。在Lean中证明：不是循环群的$\mathbb{R}$的子群是稠密的。在Mathlib中查找`AddSubgroup.dense_or_isCyclic`。

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  sorry
```
:::
