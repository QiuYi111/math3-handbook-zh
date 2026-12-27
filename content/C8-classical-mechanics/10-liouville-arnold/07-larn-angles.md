---
title: 作用量-角度变量
---

每个环面上有角度，不同环面之间有作用量。我们把每个环面上的角度平移，使二者合起来成为正则坐标 [@arnold1989, §50]。

## 定理

::: theorem thm:larn-action-angle (作用量-角度变量) {lean="none: the proof needs a smooth family of invariant tori and closed forms on it, which Mathlib does not have"}
设$F_1, \dots, F_n$是$H$在$(N, \omega)$上相互对合的正则积分，设$\mathcal{T}$是$M_{f^0}$的一个紧致正则分量。存在开集$W \supseteq \mathcal{T}$、开集$D \subseteq \mathbb{R}^n$和微分同胚$(\varphi, I) \colon W \to T^n \times D$，使得
$$ \omega = \sum_{j = 1}^nd\varphi_j \wedge dI_j , $$ {#eq:larn-canonical}
$I$是$F$的函数，而$H$是$I$的函数$E(I)$。若在$N$上$\omega = -d\lambda$成立，则可取@eq:larn-action-integral作为$I_j$。在这些坐标下，哈密顿方程是
$$ I_j' = 0 , \qquad \varphi_j' = \nu_j(I) = \frac{\partial E}{\partial I_j}(I) , $$ {#eq:larn-equations}
解为$I = \text{const}$，$\varphi(t) = \varphi(0) + t\nu(I)$。
:::

::: proof
设$\Psi \colon T^n \times B \to W$是@lem:larn-neighbor-tori所给的一族，其中的角度记为$\tilde\varphi$。

*环面附近的一个原函数。* 形式$\Psi^*\omega$是闭的，并且由@prop:larn-lagrangian可知它在$T^n \times \{f^0\}$上为零。由$B$是球可知，恒等映射$T^n \times B$同伦于映射$(\tilde\varphi, f) \mapsto (\tilde\varphi, f^0)$。由@thm:drc-homotopy-invariance可知，$\Psi^*\omega$的同调类等于它在该映射下的拉回的同调类，而后者为$0$。所以在$W$上，对某个$\lambda$有$\omega = -d\lambda$。在$T^*Q$上我们取$\lambda = \sum p_i\,dq^i$。

*坐标$(\tilde\varphi, I)$。* 由@lem:larn-actions-independent可知，映射$f \mapsto I(f)$是局部微分同胚。把$B$取得更小以后，它是到开集$D$上的微分同胚，而且我们可以选$B$使$D$是球。于是$(\tilde\varphi, I)$是$W$上的坐标。由同一条引理，向量场$\partial_{\tilde\varphi_j}$在这些坐标下是$I_j$的哈密顿场。所以对所有$w$有$\omega(\partial_{\tilde\varphi_j}, w) = dI_j(w)$，且
$$ \omega = \sum_jd\tilde\varphi_j \wedge dI_j + \beta , \qquad \beta = \sum_{i < j}\beta_{ij}\,dI_i \wedge dI_j . $$ {#eq:larn-before-shift}

*平移。* 因为$d\omega = 0$，所以$d\beta = 0$。形式$d\beta$中包含$d\tilde\varphi_k \wedge dI_i \wedge dI_j$的部分是$\partial\beta_{ij}/\partial\tilde\varphi_k$。所以$\beta$只依赖于$I$，并且它是球$D$上的闭形式。由@thm:drc-poincare-lemma可知，有$\beta = d\alpha$满足$\alpha = \sum_js_j(I)\,dI_j$。令$\varphi_j = \tilde\varphi_j + s_j(I)$。则
$$ \sum_jd\varphi_j \wedge dI_j = \sum_jd\tilde\varphi_j \wedge dI_j + d\alpha = \omega . $$
在每个环面上，角度只被平移常数，所以$(\varphi, I)$仍然是到$T^n \times D$上的微分同胚。

*方程。* $H$在每个环面上是常数：$dH = \omega(X_H, \cdot)$由@prop:larn-commuting和@prop:larn-lagrangian中的断言 4 可知在切向量上为零。所以$H = E(I)$，而@eq:larn-equations是在正则坐标下的哈密顿方程，其中$\varphi$是位置，$I$是动量。
:::

::: definition def:larn-action-angle (作用量-角度变量)
如@thm:larn-action-angle中所述，坐标$(\varphi, I)$使得角度$\varphi_j$模$2\pi$，在$\mathcal{T}$附近称为**作用量-角度变量**。$I_j$是**作用量变量**，$\varphi_j$是**角度变量**。
:::

在每个环面上，新的角度与@thm:larn-liouville-arnold中的角度只差一个常数。所以在@eq:larn-equations中的频率就是原来的频率，现在写成$I$的函数。相邻环面上的两个运动，其距离至多以$t$的速度增长，因为$\varphi(t) = \varphi(0) + t\nu(I)$。在$W$内部不会出现@fig:lagm-chaos中那样的指数增长。

它们有多唯一？设$(\varphi', I')$是$W$上的另一组作用-角变量，其环面$I' = \text{const}$相同。那么$I'$是$I$的函数，且$I'_j$的流使$\varphi$产生由$s\,\partial I'_j/\partial I_k$给出的变化。在$s = 2\pi$处它是恒等变换，所以所有$\partial I'_j/\partial I_k$都是整数。由连续性，它们在连通的$D$上保持不变。因此$I' = CI + \text{const}$，其中$C$是整数矩阵。由对称性，$C^{-1}$也是整数矩阵，且$C \in \mathrm{GL}_n(\mathbb{Z})$。

::: example ex:larn-oscillator-variables (振子)
设$n = 1$且$H = \frac12(p^2 + \nu^2q^2)$，其中$\nu > 0$。等能面$H = E$是一个椭圆，半轴分别为$\sqrt{2E}/\nu$和$\sqrt{2E}$。它的面积为$2\pi E/\nu$，所以
$$ I = \frac E\nu , \qquad E(I) = \nu I , \qquad q = \sqrt{\frac{2I}\nu}\sin\varphi , \quad p = \sqrt{2I\nu}\cos\varphi . $$ {#eq:larn-oscillator}
由@ex:cano-polar及标准映射$(q, p) \mapsto (q/\sqrt\nu, \sqrt\nu\,p)$可得$dq \wedge dp = d\varphi \wedge dI$。频率$dE/dI = \nu$与$I$无关。函数$I$在原点处光滑，但$\varphi$在该点没有定义。原点不是正则点。
:::

## 生成函数

经典书籍通过一个函数$S$求角度。这是第九章的方法（@def:hjac-generating-function和@prop:hjac-separation）。

::: proposition prop:larn-generating (由$S$求角度)
设$N = T^*Q$，设$x \in W$是这样一个点：在它附近，$(q, I) = (q^1, \dots, q^n, I_1, \dots, I_n)$是$N$的坐标。在$x$附近存在光滑函数$S(q, I)$，满足
$$ p_i = \frac{\partial S}{\partial q^i} , \qquad \varphi_j = \frac{\partial S}{\partial I_j} . $$ {#eq:larn-generating}
对固定的$I$，$S$之差是沿环面上曲线的积分$\int p\,dq$。
:::

::: proof
在$x$附近，角度在$\mathbb{R}$中取光滑值。由@eq:larn-canonical可知，$d\bigl( \sum p_i\,dq^i + \sum\varphi_j\,dI_j \bigr) = -\omega + \omega = 0$。所以它在$x$附近为$dS$。我们在坐标$(q, I)$中读出偏导数。取$dI = 0$时，得到$dS = \sum p_i\,dq^i$。
:::

沿整条曲线$\gamma_j$，由@eq:larn-action-integral，函数$S$增加$2\pi I_j$。因此$S$在环面上取多个值。它的导数$\varphi_j$增加$2\pi$，这符合预期。

::: pitfall pit:larn-folds (这些位置不是整个环面的坐标。)
环面在$Q$上有折痕：即到$Q$的投影不是局部微分同胚的点。当$n = 1$时，它们是转折点。在那里，$q$不是环面上的坐标。函数$S(q)$在那里有两个分支相接，且$\partial^2S/\partial q^2$无界。因此，只用$S$证明@thm:larn-action-angle的证明在折痕处有漏洞。上面的证明没有用到$q$。
:::

## 一个自由度的周期

::: corollary cor:larn-period (周期与作用量)
设$n = 1$，且对每个$E$在开区间内，$H = E$的正则分量是一条闭合曲线，属于一个光滑族。设$I(E)$为其作用量，且$\gamma$沿运动方向取向。则周期为
$$ T(E) = 2\pi\,\frac{dI}{dE}(E) . $$ {#eq:larn-period}
:::

这一结论在@exr:larn-period中证明。特别地，这里$dI/dE > 0$，所以$E(I)$的导数为$\nu = 2\pi/T \ne 0$。对于振子，$I = E/\nu$给出$T = 2\pi/\nu$。对于围绕$H$极小值的曲线，面积也满足同样的关系：$T$是所围面积随能量增长的速率。

@fig:larn-action-angle画出单摆的作用-角变量。常数$\varphi$的曲线把每个周期分成相等的时间段。

::: figure fig:larn-action-angle {fig=c8-larn-action-angle width=0.95}
分界线内的单摆。(a) 五个$I$值等步长的能级，以及十二条曲线$\varphi = \text{const}$。同一环带中的每个小格面积相同。(b) 同样的曲线，画在$\varphi$和$I$的平面中。运动沿水平线进行，$I$越大越慢。虚线是分界线，$I = 8/\pi$。
:::

## 在计算机上计算作用量

对于$H = p^2/(2m) + U(q)$，转折点为$a < b$时，作用量为$\frac1\pi\int_a^b\sqrt{2m(E - U)}\,dq$。被积函数在端点处斜率无穷大。第3步中的代换消除了这一点。

::: algorithm alg:larn-action (能级曲线的作用量)
1. 输入：$m > 0$，$U$，$E$，转折点$a < b$，满足$U(a) = U(b) = E$，在它们之间$U < E$，$U'(a) \ne 0$，$U'(b) \ne 0$，以及节点数$n \ge 1$
2. 令$J = 0$
3. 对$j = 0, \dots, n - 1$：令$s = (j + \frac12)\pi/n$，并令$q = \frac{a + b}2 - \frac{b - a}2\cos s$
4. 在同一步中计算$p = \sqrt{2m\max(0, E - U(q))}$，并把$p\,\frac{b - a}2\sin s$加到$J$上
5. 返回$J/n$
:::

```go file=examples/C8/actionangle/actionangle.go region=action
c, d := (a+b)/2, (b-a)/2
sum := 0.0
for j := 0; j < n; j++ {
    s := (float64(j) + 0.5) * math.Pi / float64(n)
    q := c - d*math.Cos(s)
    p := math.Sqrt(math.Max(0, 2*m*(e-u(q))))
    sum += p * d * math.Sin(s)
}
return sum / float64(n)
```

$s$中的被积函数可延拓为以$2\pi$为周期的光滑函数。这就是中点法在这里效果这么好的原因。与$0$取最大值，可防止$a$和$b$中的舍入误差产生负数。若$U'(a) = 0$，如分界线上那样，则不能在有限时间内到达转折点。积分仍然存在，但该法则收敛得更慢。

::: algorithm alg:larn-frequency (由作用量求周期)
1. 输入：一族闭合曲线对应的函数$E \mapsto I(E)$，能量$E$，以及步长$h > 0$，使得$E - h$和$E + h$属于该族
2. 计算$I_+ = I(E + h)$和$I_- = I(E - h)$
3. 返回$T = 2\pi(I_+ - I_-)/(2h)$
:::

```go file=examples/C8/actionangle/actionangle.go region=frequency
return 2 * math.Pi * (action(e+h) - action(e-h)) / (2 * h)
```

误差约为$\frac{2\pi}6h^2I'''(E)$，再加上大小为$10^{-16}/h$的舍入误差。求周期不需要运动，也不需要时钟，只需两个面积。靠近分界线时$I'''$很大，而$h$必须相对于到分界线的距离足够小。

::: check chk:larn-angles
1. 设$n = 1$，且对$I > 0$有$E(I) = I + I^2$。求周期作为$E$的函数。
2. 对于$E(I) = \nu_1I_1 + \nu_2I_2$，使用新角度$\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$。求$I'$和$E(I')$。
3. 质量为$m$的粒子在相距$\ell$的两堵墙之间自由运动。由面积求$I(E)$，并检验@eq:larn-period。
:::
