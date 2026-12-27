---
title: 测试题答案
---

## 你准备好了吗？

这些是书中开头@sec:g4-are-you-ready的解答。每个答案后的括号注明了G1、A2或N2中讲解该技能的章节。如果你做错了某道题，先读对应章节，再重做这道题。

1. 设$q$为商映射，$0_0$和$0_1$分别是$(0, 0)$和$(0, 1)$的等价类。$q(\mathbb{R} \times \{0\})$的原像是$\mathbb{R} \times \{0\}$与$(\mathbb{R} \setminus \{0\}) \times \{1\}$的并，它是开集，因此$q(\mathbb{R} \times \{0\})$是开集。对$\mathbb{R}$的任一开集$V$，$q(V \times \{0\})$的原像同样按此方式为开集，所以$x \mapsto q(x, 0)$是连续、单射且为开映射的映射，从而是$\mathbb{R}$到$q(\mathbb{R} \times \{0\})$的同胚。第二个副本也是如此，且每个点都位于两个副本之一。现在设$U$和$V$是开集，且$0_0 \in U$和$0_1 \in V$。那么当$|x| < \varepsilon$时，$U$包含$q(x, 0)$；当$|x| < \delta$时，$V$包含$q(x, 1)$。对$0 < x < \min(\varepsilon, \delta)$，点$q(x, 0) = q(x, 1)$属于$U \cap V$。所以$0_0$和$0_1$没有不相交的邻域，该空间不是豪斯多夫空间。这个空间就是第1章中的带两个原点的直线。（G1，第3.3节和第5.2节。）
2. 设$x \notin K$。对每个$y \in K$，选取不相交的开集$U_y \ni x$和$V_y \ni y$。有限个集合$V_y$覆盖$K$，不妨记为$V_{y_1}, \dots, V_{y_m}$。那么$U_{y_1} \cap \dots \cap U_{y_m}$是$x$的一个开邻域，且与$K$不相交。因此$K$的补集是开集。在第1题的空间中，集合$K = q([-1, 1] \times \{0\})$是紧致的，因为它是紧致集在连续映射下的像。每个$0_1$的邻域都与$K$相交（论证同第1题），且$0_1 \notin K$。所以$K$不是闭集。（G1，第5.2节。）
3. 令$\psi_1(x) = 1$（当$x \le -1/2$），$\psi_1(x) = 1/2 - x$（当$-1/2 \le x \le 1/2$），$\psi_1(x) = 0$（当$x \ge 1/2$），并令$\psi_2 = 1 - \psi_1$。这两个函数都连续，取值于$[0, 1]$。$\psi_1$的支撑集为$(-\infty, 1/2] \subset U_1$，$\psi_2$的支撑集为$[-1/2, \infty) \subset U_2$。第四章会把这类函数变成光滑函数。（G1，第7.4节。）
4. 开球$B(\mathbf{q}, r)$（其中$\mathbf{q} \in \mathbb{Q}^n$，$r > 0$为有理数）构成一个可数族。设$U$是开集，$\mathbf{x} \in U$，且$B(\mathbf{x}, \varepsilon) \subset U$。选取有理数$r < \varepsilon/2$和一点$\mathbf{q} \in \mathbb{Q}^n$，使$\lVert \mathbf{q} - \mathbf{x} \rVert < r$成立。于是$\mathbf{x} \in B(\mathbf{q}, r) \subset B(\mathbf{x}, 2r) \subset U$，因此该族是一组基。（G1，第1.4节和第6.1节）
5. 对偶基是$f^1(x, y) = x - y$和$f^2(x, y) = y$。验证：$f^1(\mathbf{v}_1) = 1$，$f^1(\mathbf{v}_2) = 0$，$f^2(\mathbf{v}_1) = 0$，$f^2(\mathbf{v}_2) = 1$。（A2，第3.2节。）
6. 维数是$\binom{4}{2} = 6$，一组基为$\mathbf{e}_1 \wedge \mathbf{e}_2$、$\mathbf{e}_1 \wedge \mathbf{e}_3$、$\mathbf{e}_1 \wedge \mathbf{e}_4$、$\mathbf{e}_2 \wedge \mathbf{e}_3$、$\mathbf{e}_2 \wedge \mathbf{e}_4$和$\mathbf{e}_3 \wedge \mathbf{e}_4$。（A2，第12.2节。）
7. 由于$dx \wedge dx = dy \wedge dy = 0$和$dy \wedge dx = -dx \wedge dy$，得到$\alpha \wedge \beta = -dx \wedge dy + 6\, dy \wedge dx = -7\, dx \wedge dy$。其中因子是$\det \begin{bmatrix} 1 & 2 \\ 3 & -1 \end{bmatrix} = -7$，即以$\alpha$和$\beta$的系数为行的矩阵的行列式。（N2，第16.3节，A2，第12.4节。）
8. 由$\omega(\mathbf{u} + \mathbf{v}, \mathbf{u} + \mathbf{v}) = 0$得到$\omega(\mathbf{u}, \mathbf{v}) = -\omega(\mathbf{v}, \mathbf{u})$和$\omega(\mathbf{e}_i, \mathbf{e}_i) = 0$。于是$\omega(u_1\mathbf{e}_1 + u_2\mathbf{e}_2, v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = u_1 v_2\, \omega(\mathbf{e}_1, \mathbf{e}_2) + u_2 v_1\, \omega(\mathbf{e}_2, \mathbf{e}_1) = (u_1 v_2 - u_2 v_1)\, \omega(\mathbf{e}_1, \mathbf{e}_2)$，且$u_1 v_2 - u_2 v_1 = \det[\mathbf{u}\ \mathbf{v}]$。（A2，第10.6节和第12.3节。）
9. 雅可比矩阵是 $\begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}$，行列式为 $4(x^2 + y^2)$。它在除原点外的所有点都不为零，因此定理给出了每个点 $\ne \mathbf{0}$ 附近的局部反函数。但 $F(-x, -y) = F(x, y)$，所以 $F$ 在 $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ 上不是单射的。在复数范围内，$F$ 是 $z \mapsto z^2$。（N2，第8.3节）
10. $\nabla f = (2x, 4y, 6z)$只在原点处等于$\mathbf{0}$，且$f(\mathbf{0}) = 0 \ne 6$。因此6是正则值。在$(1, 1, 1)$处，梯度为$(2, 4, 6)$，切平面为$2(x - 1) + 4(y - 1) + 6(z - 1) = 0$，即$x + 2y + 3z = 6$。（N2，第8.6节。）
11. $\int_0^{2\pi} \int_0^1 e^{-r^2} r \, dr \, d\theta = 2\pi \cdot \tfrac{1}{2}(1 - e^{-1}) = \pi(1 - 1/e)$。（N2，第11.3节。）
12. 由$x = r\cos t$和$y = r\sin t$，形式$x \, dy - y \, dx$变为$r^2(\cos^2 t + \sin^2 t) \, dt = r^2 \, dt$，因此积分等于$2\pi r^2$。这是圆盘面积$\pi r^2$的两倍，正如格林公式所述：$\oint_C (x \, dy - y \, dx) = \iint_D 2 \, dA$。（N2，13.5节）
13. $\operatorname{curl} \nabla f = (f_{zy} - f_{yz}, f_{xz} - f_{zx}, f_{yx} - f_{xy})$，其中$f_{zy}$是$f_z$关于$y$的导数。由施瓦茨混合偏导数定理，每一项都为零；该定理要求$f$属于$C^2$类。（N2，第6.2节和第15.1节）
14. $d\omega = dy \wedge dx + dz \wedge dy + dx \wedge dz = -(dy \wedge dz + dz \wedge dx + dx \wedge dy)$。$(y, z, x)$的旋度是$(-1, -1, -1)$。$d\omega$中$dy \wedge dz$、$dz \wedge dx$和$dx \wedge dy$的系数就是旋度的三个分量。（N2，15.7节和16.4节）
15. $\operatorname{curl} \mathbf{F} = (0, 0, 2)$。$(x, y, z)$处的单位法向量是$(x, y, z)$，因此通量是$\iint_S 2z \, dA$。用球面坐标，$z = \cos\varphi$且$dA = \sin\varphi \, d\varphi \, d\theta$，通量为$\int_0^{2\pi} \int_0^{\pi/2} 2\cos\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi$。边界是单位圆，从上方看为逆时针方向。由$(x, y) = (\cos t, \sin t)$得$\mathbf{F} \cdot \boldsymbol{\gamma}'(t) = \sin^2 t + \cos^2 t = 1$，线积分为$2\pi$。（N2，第15.2节和第15.3节）
