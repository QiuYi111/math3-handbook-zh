---
title: 有限记忆
---

对于$n$从$10^4$到$10^8$，BFGS的密集矩阵$H_k$无法容纳在内存中，或其每步$O(n^2)$工作量过大。有限内存方法仅保存少数向量。

::: definition def:qnwt-lbfgs (L-BFGS（有限内存 BFGS）)
设$m \ge 1$为记忆。**L-BFGS** 保存最近的$m$组$(s_i, y_i)$,$i = k-m, \dots, k-1$，并采取步长$p_k = -H_k \nabla f(x_k)$，其中$H_k$是通过按时间顺序先旧后新使用这些组对$H_k^0 = \gamma_k I$进行的BFGS更新@eq:qnwt-bfgs-h的结果。
$$ \gamma_k = \frac{s_{k-1}^{\mathsf T} y_{k-1}}{y_{k-1}^{\mathsf T} y_{k-1}} . $$ {#eq:qnwt-gamma}
矩阵$H_k$从不显式构造。
:::

::: lean def:qnwt-lbfgs
:::

该方法源于 Nocedal [@nocedal1980]。数值 $\gamma_k$估计了上一步沿曲率的逆值 [@nocedal2006, 式 (7.20)]。每个 $H_k$都从 $\gamma_k I$重新开始，因此早于 $m$步的配对信息会丢失。

## 双循环递推

::: proposition prop:qnwt-two-loop (双循环递推) {lean="none: the proof that the two loops give the product needs a long induction on the stored pairs"}
设 $(s_i, y_i)$、$i = 1, \dots, m$ 为成对元素，按 $s_i^{\mathsf T} y_i > 0$ 从老到新排列，设 $\sigma_i = 1/(y_i^{\mathsf T} s_i)$，且设 $H$ 为按此顺序由 @eq:qnwt-bfgs-h 对 $\gamma I$ 所作的更新结果。对于 $g \in \mathbb{R}^n$ 设 $q_m = g$，对于 $i = m, \dots, 1$，
$$ a_i = \sigma_i s_i^{\mathsf T} q_i , \qquad q_{i-1} = q_i - a_i y_i . $$
然后设$r_0 = \gamma q_0$，对$i = 1, \dots, m$令$r_i = r_{i-1} + (a_i - \sigma_i y_i^{\mathsf T} r_{i-1}) s_i$。接着得$r_m = H g$。存储数值$\sigma_i$后，递推需要$4mn + n + 2m$次乘法。
:::

证明的思路如下。记$V_i = I - \sigma_i y_i s_i^{\mathsf T}$，这样用配对$i$的更新就是$H \mapsto V_i^{\mathsf T} H V_i + \sigma_i s_i s_i^{\mathsf T}$。展开$m$次更新：
$$ H = V_m^{\mathsf T} \cdots V_1^{\mathsf T} (\gamma I) V_1 \cdots V_m + \sum_{i=1}^m \sigma_i V_m^{\mathsf T} \cdots V_{i+1}^{\mathsf T} s_i s_i^{\mathsf T} V_{i+1} \cdots V_m . $$
由于$V_i q = q - (\sigma_i s_i^{\mathsf T} q) y_i$，第一个循环计算$q_{i-1} = V_i \cdots V_m g$，其中$a_i$是项$i$的因子$\sigma_i s_i^{\mathsf T} V_{i+1} \cdots V_m g$。由于$V_i^{\mathsf T} r = r - (\sigma_i y_i^{\mathsf T} r) s_i$，第二个循环形成$r_i = V_i^{\mathsf T} r_{i-1} + a_i s_i$。它由内向外应用各因子，并在到达每一项时加入该项。每个循环步骤需要$2n + 1$次乘法，另有缩放$n$。@exr:qnwt-two-loop-proof要求给出细节。`TestTwoLoop`将递推与在$\mathbb{R}^3$中对$\gamma I$的三次显式更新相比较，发现结果一致到$10^{-12}$。

::: algorithm alg:qnwt-lbfgs (L-BFGS 算法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度、初始点$x_0$、记忆参数$m$和容差$\varepsilon$。
1. 设$x = x_0$和$g = \nabla f(x)$，不保存任何配对
2. 当$\lVert g \rVert \ge \varepsilon$时：
3. | 用@prop:qnwt-two-loop计算$r = H g$，取$\gamma$为@eq:qnwt-gamma（没有配对时$\gamma = 1$），并设$p = -r$
4. | 取$c_1 = 10^{-4}$和$c_2 = 0.9$，用@alg:qnwt-wolfe-search求$t$
5. | 设$s = tp$、$x = x + s$、$y = \nabla f(x) - g$和$g = \nabla f(x)$
6. | 保存$(s, y)$；若保存的配对超过$m$对，则丢弃最早的一对
7. 返回 $x$
:::

函数`TwoLoop`完成第3行的计算。它在每次循环中重新计算$y_i^{\mathsf T} s_i$，而不是保存$\sigma_i$：

```go file=examples/C4/newton/newton.go region=two-loop
q := append([]float64(nil), g...)
m := len(S)
a := make([]float64, m)
for i := m - 1; i >= 0; i-- { // newest pair first
    a[i] = convex.Dot(S[i], q) / convex.Dot(Y[i], S[i])
    q = axpy(q, -a[i], Y[i])
}
gamma := 1.0
if m > 0 {
    gamma = convex.Dot(S[m-1], Y[m-1]) / convex.Dot(Y[m-1], Y[m-1])
}
r := axpy(make([]float64, len(q)), gamma, q) // r = H_0 q
// oldest pair first
for i := 0; i < m; i++ {
    b := convex.Dot(Y[i], r) / convex.Dot(Y[i], S[i])
    r = axpy(r, a[i]-b, S[i])
}
return r
```

根据Wolfe条件，每一对新点都满足$s^{\mathsf T} y > 0$，因此由@prop:qnwt-bfgs-positive可知，每一个$H_k$都是正定的，每一个$p_k$都是下降方向。

## 大型问题

考虑岭正则化的逻辑回归
$$ f(w) = \frac{1}{N} \sum_{i=1}^N \log \big( 1 + e^{-b_i a_i^{\mathsf T} w} \big) + \frac{\lambda}{2} \lVert w \rVert^2 $$
有$N = 2000$个样本$a_i \in \mathbb{R}^n$，$n = 10\,000$个特征，每个样本有$20$个非零元，标签为$b_i = \pm 1$，正则化参数$\lambda = 10^{-3}$。从$w = 0$到$\lVert \nabla f \rVert < 10^{-6}$，记忆长度为$m = 3$的 L-BFGS 分别取$10$和$30$时，需要的步数分别为$74$、$59$和$49$，此时$f$和$\nabla f$的值分别为$151$、$124$和$103$。三者都达到$f = 0.3039082522$。带回溯的梯度下降需要$6988$步（`TestLBFGSLogistic`）。

记忆容量为$m = 30$的 L-BFGS 存储$2mn = 600\,000$个数，而 BFGS 的稠密$H$要存储$10^8$个数。记忆越大，步数越少，但每一步的代价也越高。通常的选择是从$3$到$20$取$m$[@nocedal2006，第 7.2 节]。

L-BFGS是中等及大型光滑问题的默认方法。它只需要$f$和$\nabla f$，每步花费$O(mn)$，并通过线搜索调整步长。涅斯捷罗夫方法（@alg:nest-agd）需要常数$L$，且没有线搜索。对于L-BFGS，只证明了线性收敛@liu1989，但在实践中通常快得多（@fig:qnwt-rates）。它可能在非光滑$f$问题和病态条件问题上失效。

::: figure fig:qnwt-rates {fig=c4-qnwt-rates width=0.8}
罗森布罗克函数上，$\lVert \nabla f(x_k) \rVert$随$k$的变化（对数尺度，来自$(-1.2, 1)$）。阻尼牛顿法在$21$步后达到$10^{-8}$，BFGS在$33$步后达到，记忆参数$m = 5$的L-BFGS在$36$步后达到。梯度下降法直到第$2435$步仍高于$10^{-2}$。
:::

::: check chk:qnwt-lbfgs
运行@prop:qnwt-two-loop，代入$m = 1$、$s_1 = (1, 0)$、$y_1 = (2, 1)$和$g = (1, 1)$。验证$r_1 = H g$，其中$H$是@eq:qnwt-bfgs-h作用于$\gamma I$的结果，按@eq:qnwt-gamma中$\gamma$的取值计算。
:::
