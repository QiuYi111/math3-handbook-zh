---
title: 练习
---

::: exercise exr:scat-free {level=1}
证明 $\Omega_\pm(H_0, H_0) = I$，并证明 $S = I$。
:::

::: exercise exr:scat-delta-unitarity {level=1}
直接从@prop:scat-delta的公式检验$|r|^2 + |t|^2 = 1$在点相互作用处的成立情况。
:::

::: exercise exr:scat-square-barrier {level=1}
设$V = V_0 > 0$在$(-a, a)$处，其余区域为$0$，且设$k^2 > V_0$。由@ex:scat-square-well求出$|t(k)|^2$，并求出势垒上使势垒透明的能量。
:::

::: exercise exr:scat-gaussian {level=1}
在$L^2(\mathbb{R})$上定义$\varphi(x) = e^{-x^2/2}$。证明$u(t, x) = (1 + 2it)^{-1/2} e^{-x^2/(2(1 + 2it))}$满足$iu_t + u_{xx} = 0$且具有$u(0) = \varphi$，因此$u(t) = e^{-itH_0} \varphi$。求$|u(t, x)|^2$和$\lVert u(t) \rVert_\infty$。
:::

::: exercise exr:scat-unitary-change {level=2}
设$U$是酉算子。证明：当且仅当$\Omega_\pm(H, H_0)$存在时$\Omega_\pm(U H U^*, U H_0 U^*)$存在，且此时二者都等于$U \Omega_\pm(H, H_0) U^*$。
:::

::: exercise exr:scat-commutes {level=2}
设 $\Omega = \Omega_\pm$ 存在。证明对每个有界 Borel 函数 $f$，$f(H) \Omega = \Omega f(H_0)$ 成立；先对 $f = \hat g$ 且 $g \in L^1(\mathbb{R})$ 来自 @thm:scat-intertwining 第 2 部分的情形证明。推得 $S$ 与 $H_0$ 的每个谱投影交换，并把 $D(H_0)$ 映到自身。
:::

::: exercise exr:scat-pole-bound {level=2}
设 $\alpha < 0$。证明：在 $t$ 的极点 $k = i|\alpha|/2$ 处，Jost 解 $f_+(x, k)$ 按与 @prop:scat-delta 中相同的匹配方式延拓后，是 $e^{-|\alpha| |x|/2}$ 的倍数，即特征值为 $-\alpha^2/4$ 的特征函数。为什么 $\alpha > 0$ 时的极点不给出特征值？
:::

::: exercise exr:scat-constant {level=2}
设 $c \ne 0$。证明对每一个自伴算子 $H_0$，$\Omega_\pm(H_0 + c, H_0)$ 不存在。@thm:scat-cook 中哪一假设失效？
:::

::: exercise exr:scat-transport {level=2}
在$L^2(\mathbb{R})$上，设$H_0 = -i \frac{d}{dx}$在$H^1(\mathbb{R})$上，且$H = H_0 + V$，其中$V$为实值、有界且可积。证明$(e^{-itH} \varphi)(x) = e^{-i \int_{x - t}^x V} \varphi(x - t)$，即$\Omega_\pm$是乘以$e^{i \int_x^{\pm\infty} V}$的乘法算子，且$S = e^{-i \int_{\mathbb{R}} V} I$。
:::

::: exercise exr:scat-factorization {level=3}
设$A = \frac{d}{dx} + \tanh x$在$H^1(\mathbb{R})$和$H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$上。
1. 证明 $A^* A = H + 1$ 和 $A A^* = H_0 + 1$。
2. 证明$A^*$将$-u'' = k^2 u$的解映射到$-u'' - 2 \operatorname{sech}^2 x \, u = k^2 u$的解，并求出$f_\pm$。
3. 推导@prop:scat-reflectionless，并证明$\ker A = \mathbb{C} \operatorname{sech} x$为束缚态。
:::

::: exercise exr:scat-chain-rule {level=3}
设$\Omega_\pm(A, B)$和$\Omega_\pm(B, C)$存在。证明$\Omega_\pm(A, C)$存在且等于$\Omega_\pm(A, B) \Omega_\pm(B, C)$。证明：若$\Omega_+(A, B)$和$\operatorname*{s-lim}_{t \to \infty} e^{itB} e^{-itA} P_{ac}(A)$存在，且$B$的谱是纯绝对连续的，则$\operatorname{ran} \Omega_+(A, B) = \mathcal{H}_{ac}(A)$成立。
:::

::: exercise exr:scat-cook-power {level=3}
设$|V(x)| \le C (1 + |x|)^{-\beta}$在$\mathbb{R}^3$上，满足$\beta > 1$，$V$为实数。
1. 对于$\varphi_{a, b}(x) = e^{-|x - a|^2/2 + i b \cdot x}$，证明$|e^{-itH_0} \varphi_{a, b}(x)| = s^{-3/2} e^{-|x - a - 2bt|^2/(2s^2)}$，其中$s^2 = 1 + 4t^2$。
2. 证明：当$|t| \ge 1$时，$\lVert V e^{-itH_0} \varphi_{a, b} \rVert \le C' |t|^{-\gamma}$，其中$\gamma = \min(\beta, \frac54) > 1$。
3. 可得$\Omega_\pm(H_0 + V, H_0)$存在。
:::

::: exercise exr:scat-step-barrier {level=3}
将$-u'' + Vu = k^2 u$的解写成$A_j e^{i\kappa_j x} + B_j e^{-i\kappa_j x}$的形式，用于第$j$段，其中$V = V_j$和$\kappa_j = \sqrt{k^2 - V_j}$。
1. 对于从$V_1$到$V_2$的阶跃，二者都低于$k^2$，求在$x_0$处把$(A_2, B_2)$映射到$(A_1, B_1)$的矩阵。
2. 对于在$x_0 = 0$处从$0$到$V_0 < k^2$的阶跃，求反射振幅$\frac{k - \kappa}{k + \kappa}$，并证明透射电流是入射电流的$\frac{4k\kappa}{(k + \kappa)^2}$倍。
3. 将两个阶跃相乘，得到@exr:scat-square-barrier的势垒。
:::

::: exercise exr:scat-resonance-strength {level=3}
对于@ex:scat-two-barriers的势垒，证明对每个$n \ge 1$和大的$\alpha$，存在极点$k_n = \frac{n\pi}{d + 2/\alpha} - i \frac{2n^2\pi^2}{\alpha^2 d^3} + O(\alpha^{-3})$。与$\alpha = 20$的数值比较，并解释误差为何随$n$增大。
:::

::: exercise exr:scat-cook1957 {level=4 source=cook1957}
Cook [@cook1957] 通过 @thm:scat-cook 的论证证明了 $V \in L^2(\mathbb{R}^3)$ 的波算子的存在性。
1. 证明汤川势$e^{-|x|}/|x|$属于$L^2(\mathbb{R}^3)$，而对任意$r \in [2, 3]$，库仑势$1/|x|$不属于$L^2 + L^r$。
2. 设 $V \in L^r(\mathbb{R}^3)$，并满足 $2 < r < 3$ 和 $p = \frac{2r}{r - 2}$。由 @eq:scat-dispersive、幺正性以及由 $|u|^p \le \lVert u \rVert_\infty^{p - 2} |u|^2$ 推出的界 $\lVert u \rVert_p \le \lVert u \rVert_\infty^{2/r} \lVert u \rVert_2^{1 - 2/r}$，可得 $\lVert e^{-itH_0} \varphi \rVert_p \le (4\pi |t|)^{-3/r} \lVert \varphi \rVert_1^{2/r} \lVert \varphi \rVert_2^{1 - 2/r}$，并推知 $\Omega_\pm$ 存在。
:::

::: exercise exr:scat-enss1978 {level=4 source=enss1978}
Enss [@enss1978] 通过跟踪波包随时间的运动证明了渐近完备性。对$L^2(\mathbb{R})$上的$H = H_0 + V$完成他的论证，其中$V$有界、实值，且在$[-1, 1]$外为零。
1. 设 $\psi \in \mathcal{H}_c(H)$。利用 @thm:ston-rage，对每个 $R$ 求出满足 $\lVert \chi_{[-R, R]} e^{-it_n H} \psi \rVert \to 0$ 的时刻 $t_n \to \infty$。
2. 按动量 $P = -i \frac{d}{dx}$ 的符号乘以 $x$ 的符号，将$e^{-it_n H} \psi$的远区部分分成出射部分和入射部分。证明在自由运动下，从$[-R, R]$外出发的出射波包到达$[-1, 1]$时，其质量在$R \to \infty$时趋于$0$。对过去的入射波包也证明同样结论。
3. 推导出当$n$很大时，$e^{-it_n H} \psi$近似于$\operatorname{ran} \Omega_+$，且$\psi \in \operatorname{ran} \Omega_+$。
:::

::: exercise exr:scat-compute {level=2 compute=true}
利用`examples/N12/scattering`中的`Coefficients`和`BreitWigner`，对@ex:scat-two-barriers的势垒计算$|t|^2$，取$\alpha = 10$、$20$和$40$，拟合第一个峰，并将$E_r$和$\Gamma$与极点$k_1$比较。
:::

::: exercise exr:scat-lean {level=1 lean=true}
在Lean中证明：对实数$\frac{\alpha^2}{4k^2 + \alpha^2} + \frac{4k^2}{4k^2 + \alpha^2} = 1$和$\alpha$以及$k > 0$，恒等式@exr:scat-delta-unitarity成立，其中`field_simp`。
:::

## 谈谈它

- 波算子比较两个在$t = \pm\infty$处的运动，而任何实验都无法达到这一点。为何这一概念仍然是正确的？
- 共振是位于实轴外的极点，而非特征值。它在何种意义上存在？
