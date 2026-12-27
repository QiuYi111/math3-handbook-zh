---
title: 作用变量
---

角度存在于一个环面中。我们现在寻找在环面上的良好坐标。值$f_1, \dots, f_n$是可能的，但它们是任意的：$F_1^3$同样适用，$F_1$也适用。面积提供了更好的选择。

## 环面上的形式

::: proposition prop:larn-lagrangian (辛形式在这些环面上为零)
设$\mathcal{T}$是$M_f$的正则连通分支。则对所有$x \in \mathcal{T}$和$u, w \in T_x\mathcal{T}$，有$\omega_x(u, w) = 0$。若向量$u \in T_xN$对所有$w \in T_x\mathcal{T}$满足$\omega_x(u, w) = 0$，则该向量本身属于$T_x\mathcal{T}$。在正则点处，光滑函数$G$若对所有$i$满足$\{G, F_i\} = 0$，则其微分$dG$是$dF_1, \dots, dF_n$的线性组合。
:::

你将在@exr:larn-lagrangian中证明这一点。因此，不可能有$n + 1$个独立且两两对合的函数。在辛几何的语言中，$n$维子流形若其上$\omega$为零，就称为拉格朗日子流形。

现在假设在$N$上有$\omega = -d\lambda$。这一定理在$T^*Q$上以$\lambda = \sum_ip_i\,dq^i$的形式成立（@def:dfm-tautological-form）。于是限制$\lambda|_{\mathcal{T}}$是闭的$1$-形式，它在闭曲线上的积分只取决于曲线绕环面转了多少圈。

::: definition def:larn-action (作用量)
设$\mathcal{T}$是紧的正则连通分支，其角度为$\varphi$，如@thm:larn-liouville-arnold所述。设$\gamma_j$为一条闭曲线，沿它$\varphi_j$从$0$变到$2\pi$，其余角度不变。$\mathcal{T}$的作用量是下列数：
$$ I_j = \frac1{2\pi}\oint_{\gamma_j}\lambda = \frac1{2\pi}\oint_{\gamma_j}\sum_ip_i\,dq^i , \qquad j = 1, \dots, n . $$ {#eq:larn-action-integral}
:::

@fig:larn-cycles画出了$n = 2$情形下的曲线$\gamma_1$和$\gamma_2$。当$n = 1$时，环面是平面上或柱面上的一条闭曲线。若它围成平面内的一个区域，则由斯托克斯定理（@thm:stk-stokes），$2\pi\lvert I\rvert$等于该区域的面积。

::: figure fig:larn-cycles {fig=c8-larn-cycles width=0.95}
环面上的两条基本曲线及其作用量。(a) 环面上的曲线$\gamma_1$和$\gamma_2$。(b) 两个振子，$\nu_1 = 1$，$\nu_2 = 2$：曲线$\gamma_i$位于$(q^i, p_i)$平面内。阴影区域的面积分别为$2\pi I_1$和$2\pi I_2$，其中$I_1 = 0.5$，$I_2 = 0.25$。
:::

::: proposition prop:larn-action-well-defined (作用量与积分路径的选取无关)
1. 数$I_j$不依赖于$\gamma_j$中其他角度的常数值。更一般地，环面$\mathcal{T}$上一条闭曲线，若每个$\varphi_j$都增加$2\pi m_j$，其中$m_j \in \mathbb{Z}$，则沿它有$\oint\lambda = 2\pi\sum_jm_jI_j$。
2. 若角度变换为$\varphi' = A\varphi + c$，其中$A \in \mathrm{GL}_n(\mathbb{Z})$，则作用量变为$I' = (A^{-1})^{\mathsf T}I$。
:::

::: proof
设$\Psi \colon T^n \to \mathcal{T}$是角度的微分同胚，且设$\Psi^*\lambda = \sum_jb_j(\varphi)\,d\varphi_j$。函数$b_j$对每个变量的周期都是$2\pi$。由@prop:larn-lagrangian可知，这一形式是闭的，因此$\partial b_j/\partial\varphi_i = \partial b_i/\partial\varphi_j$。

*第1部分。* 初看时，作用量$I_j = \frac1{2\pi}\int_0^{2\pi}b_j\,d\varphi_j$似乎依赖于$\varphi_i$（其中$i \ne j$）。但
$$ \frac{\partial I_j}{\partial\varphi_i} = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_j}{\partial\varphi_i}\,d\varphi_j = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_i}{\partial\varphi_j}\,d\varphi_j = 0 , $$
因为$b_i$是周期的。这相当于在两条这样的曲线之间的柱面上应用斯托克斯定理。因此$I_j$是常数。在$\mathbb{R}^n$上，由@thm:drc-poincare-lemma可知，闭形式$\Psi^*\lambda - \sum_jI_j\,d\varphi_j$为$dw$，其中$w$是某个函数。差$w(\varphi + 2\pi e_j) - w(\varphi)$是$b_j - I_j$在一个周期上的积分，等于$0$。因此$w$是环面上的函数，且
$$ \lambda|_{\mathcal{T}} = \sum_{j = 1}^nI_j\,d\varphi_j + dw . $$ {#eq:larn-form-on-torus}
$dw$在闭合曲线上的积分是$0$，结论得证。

*第2部分。* 沿曲线$\gamma'_j$，角度$\varphi'$增加$2\pi e_j$。因此$\varphi = A^{-1}(\varphi' - c)$增加$2\pi A^{-1}e_j$。由第1部分可知，$I'_j = \sum_i(A^{-1})_{ij}I_i$。
:::

## 邻近的环面

当环面移动时，作用量便派上了用场。为此，我们需要$\mathcal{T}$附近的环面能光滑地拼接在一起。

::: lemma lem:larn-neighbor-tori (环面族) {lean="none: Mathlib has no smooth families of invariant tori over the values of the integrals"}
设$\mathcal{T}$是$M_{f^0}$的一个紧致正则分量。存在以$f^0$为中心的开球$B$，$N$中的一个开集$W \supseteq \mathcal{T}$，以及光滑映射$v_1, \dots, v_n \colon B \to \mathbb{R}^n$和$\sigma \colon B \to W$，具有如下性质：对每个$f \in B$，向量$v_1(f), \dots, v_n(f)$构成$\mathbb{R}^n$的一组基，且
$$ \Psi(\varphi, f) = g^{\tau}(\sigma(f)) , \quad \tau = \sum_j\frac{\varphi_j}{2\pi}v_j(f) , \qquad F(\Psi(\varphi, f)) = f , $$ {#eq:larn-family}
定义了一个微分同胚$\Psi \colon T^n \times B \to W$。因此，每个满足$f \in B$的$W \cap M_f$都是$M_f$的一个正则分量，并且是一个环面。
:::

::: proof
*具有完备流的集合。* 由@lem:larn-regular-component可知，$\mathcal{T}$在$M_{f^0}$中是开集。它是紧的，所以它有开邻域$V$，其闭包$\bar V$是紧的，并且满足$\bar V \cap M_{f^0} = \mathcal{T}$。集合$V$可以选得足够小，使其所有点都是正则点。连续函数$\lvert F - f^0\rvert$在紧集$\partial V = \bar V \setminus V$上不为零，因此在该集合上至少为某个$\delta > 0$。设$B$是以$f^0$为中心、半径为$\delta$的开球，并令$W_0 = V \cap F^{-1}(B)$。对$f \in B$，集合$M_f \cap V = M_f \cap \bar V$是紧的。从$M_f \cap V$出发的$X_{F_i}$的积分曲线保持值$f$。所以它不能到达$\partial V$，从而留在某个紧集中。由@prop:vff-escape可知它对所有时间都存在。因此，向量场$X_{F_i}$在流形$W_0$上是完备的。它们彼此交换，并且如同@prop:larn-action中那样，它们给出$\mathbb{R}^n$在$W_0$上的作用$g^\tau$，该作用保持$F$。

*截面。* $F$在$x_0 \in \mathcal{T}$处是淹没映射。由@thm:sie-submersion-sections可知，对于更小的球$B$，存在光滑的$\sigma \colon B \to W_0$，满足$F(\sigma(f)) = f$和$\sigma(f^0) = x_0$。设
$$ G \colon \mathbb{R}^n \times B \to W_0 , \qquad G(\tau, f) = g^\tau(\sigma(f)) . $$
于是$dG(\partial_{\tau_i}) = X_{F_i}$。这$n$个向量线性无关，并且属于$dF$的核，同时$dF(dG(\partial_{f_i})) = e_i$。因此$dG$可逆，且$G$是局部微分同胚。设$W$为其开像。由@lem:larn-open-orbit的证明可知，$\sigma(f)$的轨道$W \cap M_f$在$M_f \cap V$中是开的。它在$M_f \cap V$中的补集是若干轨道的并集，所以也是开的。因此$W \cap M_f$紧致且连通，是$M_f$的一个分量。由@thm:larn-tori可知它是环面，且$\Gamma(f) = \{\tau \mid G(\tau, f) = \sigma(f)\}$是一个格。

*光滑基。* 设$v_1, \dots, v_n$是$\Gamma(f^0)$的一组基。在$(v_j, f^0)$附近，映射$G$有光滑逆映射。该逆映射在$\sigma(f)$处的值形如$(v_j(f), f)$，且$v_j(f)$光滑，满足$v_j(f^0) = v_j$和$v_j(f) \in \Gamma(f)$。对更小的$B$，向量$v_j(f)$线性无关。

如果$B$足够小，它们就生成$\Gamma(f)$。否则存在$f^k \to f^0$和$\tau^k \in \Gamma(f^k)$，它们不是$v_j(f^k)$的整数系数线性组合。逐步减去整数系数线性组合，直到得到$\tau^k = \sum_jc_j^kv_j(f^k)$，且满足$\lvert c_j^k\rvert \le \frac12$。仍有$\tau^k \ne 0$。一个子列收敛到$\tau = \sum_jc_jv_j$，且满足$\lvert c_j\rvert \le \frac12$。由连续性得$\tau \in \Gamma(f^0)$，所以$c_j$是整数，且$\tau = 0$。但$G$在$(0, f^0)$附近是单射，且$G(\tau^k, f^k) = \sigma(f^k) = G(0, f^k)$与$\tau^k \to 0$。所以对大$k$有$\tau^k = 0$，矛盾。

*映射。* $\Psi$定义良好，并且如同@thm:larn-tori的证明中那样，它是局部微分同胚。它是满射。它也是单射，因为$f = F(\Psi(\varphi, f))$，且$v_j(f)$是$\Gamma(f)$的一组基。
:::

这些曲线$\gamma_j(f)$中只有$\varphi_j$变化，现在它们随$f$光滑变动。所以作用量是$B$上的光滑函数$I_j(f)$。

::: lemma lem:larn-actions-independent (这些作用量是坐标) {lean="none: the proof needs a smooth family of invariant tori, which Mathlib does not have"}
在@lem:larn-neighbor-tori的情形下，设$\omega = -d\lambda$是$W$上的形式。则
$$ \frac{\partial I_j}{\partial f_i}(f) = \frac1{2\pi}v_j^i(f) , $$ {#eq:larn-action-derivative}
其中$v_j^i$是$v_j$的第$i$个分量。特别地，$\det(\partial I_j/\partial f_i) \ne 0$，且$I_j \circ F$在$W$上的哈密顿场的流是$\varphi_j \mapsto \varphi_j + s$。它的周期是$2\pi$。
:::

::: proof
记$\Psi^*\lambda = \sum_jb_j\,d\varphi_j + \sum_ic_i\,df_i$。由@eq:larn-family可知，$\Psi$把$\partial_{\varphi_j}$映到$\frac1{2\pi}\sum_iv_j^iX_{F_i}$。对每个向量$w$，有$\omega(X_{F_l}, w) = dF_l(w)$，且当$l = i$时$dF_l(d\Psi(\partial_{f_i}))$等于$1$，否则等于$0$。所以
$$ \frac1{2\pi}v_j^i = (\Psi^*\omega)(\partial_{\varphi_j}, \partial_{f_i}) = -d(\Psi^*\lambda)(\partial_{\varphi_j}, \partial_{f_i}) = \frac{\partial b_j}{\partial f_i} - \frac{\partial c_i}{\partial\varphi_j} . $$ {#eq:larn-action-computation}
对$\varphi_j$从$0$到$2\pi$取平均。最后一项给出$0$，因为$c_i$具有周期性，而$b_j$的平均值是$I_j$。这就证明了@eq:larn-action-derivative。向量$v_j$线性无关，所以行列式不为$0$。最后，$I_j \circ F$的哈密顿场是$\sum_i\frac{\partial I_j}{\partial f_i}X_{F_i} = \frac1{2\pi}\sum_iv_j^iX_{F_i}$，即$\partial_{\varphi_j}$。
:::

在所有积分函数中，对所有角度取定的作用量，除去常数后，恰好是那些使得流在每条轨道上具有最小周期$2\pi$的函数。这说明了定义中因子$\frac1{2\pi}$的由来。

::: pitfall pit:larn-primitive (原函数是重要的)
若把$\lambda$换成$\lambda + \beta$，且$\beta$是闭形式，则$I_j$改变量是$\frac1{2\pi}\oint_{\gamma_j}\beta$。它在$B$上是常数，因为曲线$\gamma_j(f)$同伦（@thm:drc-homotopy-invariance）。它可以不等于$0$：对圆柱面$T^*S^1$和$\beta = d\varphi$，它是$1$。所以作用量确定到常数和$\mathrm{GL}_n(\mathbb{Z})$为止。在一般的$N$上，$\omega$只是闭形式，下一节会在$\mathcal{T}$附近找到原函数。
:::

::: check chk:larn-actions
1. 求$M = \text{const}$在$H = M^2/(2mr_0^2)$作用下对$T^*S^1$的作用量，其中$\lambda = M\,d\theta$。
2. 两个振子的环面$F_i = f_i$有$\nu_1 = \nu_2 = 1$。在$H = F_1 + F_2$的一条轨道上，$\oint\lambda$是多少？
3. 若把$\gamma_1$的定向反过来，作用量会怎样？
:::
