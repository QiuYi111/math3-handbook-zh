---
title: 练习
---

::: exercise exr:schr-commutator {level=1}
设$Q = x$和$P = -i \frac{d}{dx}$，定义在$\mathcal{S}(\mathbb{R})$上。证明$a = (Q + iP)/\sqrt 2$和$a^* = (Q - iP)/\sqrt 2$与@eq:schr-ladder一致。仅用$[Q, P] = i$推出$[a, a^*] = 1$和$2 a^* a + 1 = P^2 + Q^2$，不用求导。
:::

::: exercise exr:schr-phi-two {level=1}
由@ex:schr-first-hermite计算$\varphi_3 = a^* \varphi_2 / \sqrt 3$，并与@eq:schr-hermite比较（其中$H_3 = 8x^3 - 12x$）。直接验证$a \varphi_2 = \sqrt 2 \, \varphi_1$、$H \varphi_2 = 5 \varphi_2$、$\lVert \varphi_2 \rVert = 1$和$\langle \varphi_0, \varphi_2 \rangle = 0$。
:::

::: exercise exr:schr-planar-degeneracy {level=1}
求特征值$2N + 2$在$-\Delta + |x|^2$作用于$L^2(\mathbb{R}^2)$时的重数，并列出$N = 2$对应的特征向量$\varphi_{k_1}(x_1) \varphi_{k_2}(x_2)$。
:::

::: exercise exr:schr-helium-ion {level=1}
氦离子 He$^+$有一个电子，原子核电荷为$2$。利用@eq:schr-product直接证明：$e^{-|x|}$在$\mathbb{R}^3 \setminus \{0\}$上满足$-\Delta f - 2f/|x| = -f$。再仿照@prop:schr-ground-state的证明中的代换，证明$-\Delta - 2/|x| \ge -1$，并与@sec:schr-hydrogen末尾的缩放比较。
:::

::: exercise exr:schr-mehler-trace {level=2}
证明@prop:schr-mehler-trace。利用$e^{-t \bar H}$是正算子，其特征值为$e^{-(2n+1)t}$（@def:cst-trace-class），并由@eq:schr-mehler算出$\int K_t(x, x) \, dx$。
:::

::: exercise exr:schr-oscillator-n {level=2}
证明@prop:schr-oscillator-n。说明$\varphi_k$构成$L^2(\mathbb{R}^n)$的标准正交基，$H$的闭包是$\sum_k (2|k| + n) \langle \varphi_k, \cdot \rangle \varphi_k$在其自然定义域上的算子，并统计$k$的个数（其中$|k| = N$）。
:::

::: exercise exr:schr-heisenberg {level=2}
对单位向量$f \in \mathcal{S}(\mathbb{R})$，设$\langle x^2 \rangle = \lVert x f \rVert^2$和$\langle p^2 \rangle = \lVert f' \rVert^2$。借助$a$和$a^*$写出$x$和$\frac{d}{dx}$，证明在态$\varphi_n$中两者都等于$n + \frac12$。推出对每个$\varphi_n$，$\langle x^2 \rangle \langle p^2 \rangle \ge \frac14$成立，且仅当$n = 0$时取等号，并与@thm:uncp-heisenberg比较。
:::

::: exercise exr:schr-harmonic-dimension {level=2}
给出$\dim h_\ell = 2\ell + 1$的第二个证明。把$p \in P_\ell$写成$p = \sum_{k=0}^{\ell} x_3^k p_k(x_1, x_2)$，其中$p_k$是关于两个变量的$\ell - k$次齐次多项式。证明：$\Delta p = 0$当且仅当对所有$k$都有$(k + 2)(k + 1) p_{k+2} = -(\partial_1^2 + \partial_2^2) p_k$，因此$p$由$p_0$和$p_1$的自由选取确定。
:::

::: exercise exr:schr-ground-state {level=2}
设$\ell \ge 0$和$\kappa = 1/(2(\ell + 1))$。对实数$u \in C_c^\infty(0, \infty)$，写出$u = r^{\ell + 1} e^{-\kappa r} v$，并证明
$$ \int_0^\infty \Big( u'^2 + \Big( \frac{\ell(\ell + 1)}{r^2} - \frac1r \Big) u^2 \Big) \, dr = \int_0^\infty r^{2\ell + 2} e^{-2\kappa r} v'^2 \, dr - \kappa^2 \int_0^\infty u^2 \, dr . $$
推出这些函数上$\tau_\ell$的下界为$-1/(4(\ell + 1)^2)$，并利用@prop:schr-radial-reduction给出@prop:schr-ground-state在$r^{-1} u(r) Y(\omega)$张成的空间中满足$f$的界的第二个证明。
:::

::: exercise exr:schr-laguerre {level=3}
拉盖尔多项式为$L_k^{(\alpha)}(s) = \sum_{j=0}^{k} (-1)^j \binom{k + \alpha}{k - j} \frac{s^j}{j!}$，它们满足方程$s y'' + (\alpha + 1 - s) y' + k y = 0$。

1. 证明$v_{n\ell}(r)$是$L_{n - \ell - 1}^{(2\ell + 1)}(r/n)$的倍数。
2. 写出 $u_{20}$、$u_{21}$、$u_{30}$、$u_{31}$ 和 $u_{32}$，归一化到 $L^2(0, \infty)$，并检验 $\langle u_{20}, u_{30} \rangle = 0$。
3. 求$u_{30}$和$u_{31}$在$(0, \infty)$中的零点，并与@fig:schr-hydrogen比较。
:::

::: exercise exr:schr-mean-values {level=3}
设 $\ell = n - 1$，因此 $u_{n, n-1} = r^n e^{-r/(2n)}$。

1. 计算此态中的$\langle r \rangle = n(2n + 1)$和$\langle 1/r \rangle = 1/(2n^2)$，并将第二个结果与@cor:schr-no-positive比较。
2. 计算$\langle r^2 \rangle$，并证明相对偏差$\sqrt{\langle r^2 \rangle - \langle r \rangle^2} / \langle r \rangle$在$n \to \infty$时趋于$0$。在经典情形下，这个态类似哪条轨道？
:::

::: exercise exr:schr-oscillator-virial {level=3}
势能$|x|^2$不在$L^2 + L^\infty$中，因此@thm:schr-virial不适用于$H = -\Delta + |x|^2$在$L^2(\mathbb{R}^n)$上的情况。设$A = x \cdot \nabla + \frac n2$在$\mathcal{S}(\mathbb{R}^n)$上。

1. 在$\mathcal{S}(\mathbb{R}^n)$上展示$[-\Delta, A] = -2\Delta$和$[|x|^2, A] = -2|x|^2$。
2. 设$\psi$是$H$的闭包的特征向量。证明$\psi \in \mathcal{S}(\mathbb{R}^n)$和$\langle \psi, [H, A] \psi \rangle = 0$，并推出$\lVert \nabla \psi \rVert^2 = \lVert |x| \psi \rVert^2$：在每一个本征态中，动能与势能相等。
3. 由@fig:schr-virial的函数$E(s) = s^2 T + s^{-2} \langle \psi, |x|^2 \psi \rangle$推出同样的结论。
:::

::: exercise exr:schr-planar-oscillator {level=3}
设$H = -\Delta + |x|^2$作用于$L^2(\mathbb{R}^2)$，在极坐标$x = (r \cos\theta, r \sin\theta)$下，其中$\Delta = \partial_r^2 + \frac1r \partial_r + \frac{1}{r^2} \partial_\theta^2$。

1. 对于$m \in \mathbb{Z}$和$k \ge 0$，证明$f = e^{im\theta} r^{|m|} L_k^{(|m|)}(r^2) e^{-r^2/2}$（其中用到@exr:schr-laguerre的拉盖尔多项式）满足$H f = 2(2k + |m| + 1) f$。
2. 再次推出$2N + 2$的重数为$N + 1$（@exr:schr-planar-degeneracy），并找出每个$N$对应的$m$。
3. 证明角动量$-i \partial_\theta$在$\mathcal{S}(\mathbb{R}^2)$上与$H$对易，并且这些$f$是共同本征向量。
:::

::: exercise exr:schr-explicit-bound {level=3}
1. 设$V \in L^2(\mathbb{R}^3)$为实函数。利用@eq:schr-explicit-bound，取$V_2 = 0$和最优的$\alpha$，证明$-\Delta + V \ge -4 \lVert V \rVert_2^4/(27\pi^2)$。
2. 当$V_Z = -Z/|x|$成立时，取$|x| < 1$；否则取$V_Z = 0$。证明第1部分得到$-\Delta + V_Z \ge -64 Z^4/27$，而$V_Z \ge -Z/|x|$与@eq:schr-stability得到$-\Delta + V_Z \ge -Z^2/4$。
3. 对于哪个$Z$，第1部分的界更优？解释为什么当$Z$很大时它必然失效。
:::

::: exercise exr:schr-schrodinger1926a {level=4 source=schrodinger1926a}
Schrödinger [@schrodinger1926a] 借助拉普拉斯积分求解径向方程，得到了氢原子的能级。

1. 证明：在约束$\int |\psi|^2 \, dx = 1$下使$\int (|\nabla \psi|^2 - |\psi|^2/|x|) \, dx$取驻值的光滑$\psi$，存在拉格朗日乘子$E$，且在$0$之外满足$-\Delta \psi - \psi/|x| = E \psi$。这就是薛定谔最初写出他方程的方式。
2. 取$z = 2\kappa r$，证明@thm:schr-hydrogen证明中第2步的$v$满足库默尔方程$z w'' + (b - z) w' - a w = 0$，其中$b = 2\ell + 2$和$a = \ell + 1 - 1/(2\kappa)$。
3. 设$0 < a < b$，$w(z) = \int_0^1 e^{zt} t^{a-1} (1 - t)^{b - a - 1} \, dt$。证明$w$满足库默尔方程，且$w(0) \ne 0$，并且当$z \to \infty$时$w(z) e^{-z} z^{b - a} \to \Gamma(b - a)$。
4. 推出：对于$\kappa > 1/(2\ell + 2)$，@thm:schr-hydrogen证明中的解$u = C u_0$按$e^{\kappa r} r^{-1/(2\kappa)}$增长，因此具有该$\ell$的特征向量都不可能有特征值$-\kappa^2$。恢复薛定谔的物理单位，并证明能级为$-m e^4/(2\hbar^2 n^2)$。
:::

::: exercise exr:schr-pauli1926 {level=4 source=pauli1926}
Pauli [@pauli1926] 用龙格–楞次向量在矩阵力学中求解了氢原子，与薛定谔的工作同时进行。设$L = x \times p$。

1. 在经典情形下，利用$H = |p|^2 - 1/|x|$和哈密顿方程$\dot x = 2p$、$\dot p = -x/|x|^3$，证明$A = 2 p \times L - x/|x|$沿每条轨道保持不变，并且$|A|^2 = 4 H |L|^2 + 1$。
2. 在量子力学中，取$p = -i\nabla$和$A = p \times L - L \times p - x/|x|$，泡利得到了关系式$[H, A_j] = 0$、$A \cdot L = L \cdot A = 0$、$[L_j, A_k] = i \epsilon_{jkl} A_l$、$[A_j, A_k] = -4i H \epsilon_{jkl} L_l$和$|A|^2 = 4H(|L|^2 + 1) + 1$。将它们视为已知。在$H$的特征空间上（特征值为$E < 0$），设$M = A/(2\sqrt{-E})$，$K = (L + M)/2$，$N = (L - M)/2$。证明$K$和$N$满足角动量的对易关系，彼此对易，并且具有$|K|^2 = |N|^2$和$4|K|^2 + 1 = -1/(4E)$。
3. 利用：当$2j \in \{0, 1, 2, \ldots\}$时$|K|^2 = j(j + 1)$在维数为$2j + 1$的不可约空间上成立，得到$E = -1/(4n^2)$，其中$n = 2j + 1$。若该特征空间对$K$和$N$整体不可约，证明其维数为$n^2$，并且$L = K + N$将其分解为取值$\ell = 0, \ldots, n - 1$，如@thm:schr-hydrogen中那样。
:::

::: exercise exr:schr-compute-radial {level=2 compute=true}
利用`examples/N12/schrodinger`中的`RadialEigenvalues`，以步长$0.01$计算$\ell = 0, 1, 2, 3$在$(0, 200)$上的径向算符的四个最低特征值，并与$-1/(4n^2)$、$n = k + \ell + 1$比较。哪些值偏差超过$10^{-6}$？为什么？要使第$n = 7$能级达到所需精度，$R$必须取多大？
:::

::: exercise exr:schr-lean-hermite {level=2 lean=true}
Mathlib 的`Polynomial.hermite n`是概率论的埃尔米特多项式$He_n$，满足$He_{n+1} = x He_n - He_n'$（`Polynomial.hermite_succ`）。在 Lean 中用 Mathlib 证明`hermite 3 = X ^ 3 - 3 * X`在$\mathbb{Z}$上成立。再手算证明$H_n(x) = 2^{n/2} He_n(\sqrt2 \, x)$对$n = 3$成立，其中$H_3 = 8x^3 - 12x$。
:::

## 讨论

- 谐振子和氢原子可以精确求解，其他系统几乎都不能。它们的特殊之处在哪里？是阶梯算符、是@exr:schr-pauli1926的隐藏对称性，还是别的什么？
- 氢的光谱来自光谱仪测得的谱线，这远早于算符的出现。实验能看到@thm:schr-hydrogen的哪些部分，看不到哪些部分，比如多重数$n^2$？
- 练习：改写`RadialMatrix`，计算$D = 10, 20, 50$中屏蔽势$-e^{-r/D}/r$的能级，并观察当$D$减小时，$n$很大的能级如何离开谱。与@thm:mmax-coulomb-infinite比较，那里需要$-1/r$缓慢衰减。
