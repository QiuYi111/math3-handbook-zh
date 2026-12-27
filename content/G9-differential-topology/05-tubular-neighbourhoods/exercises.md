---
title: 练习
---

::: exercise exr:tubn-circle-tube {level=1}
设$S$是平面$P \subset \mathbb{R}^3$内半径为$r > 0$的圆；对$S$的$v$法向量，令$E(z, v) = z + v$。

1. 把$S$看作$P$的子流形。对哪些$c > 0$，映射$E$在长度小于$c$的法向量上是单射？描述最大的$c$所对应的像。
2. 把$S$看作$\mathbb{R}^3$的子流形，做同样的讨论。
3. $P$和$\mathbb{R}^3$中哪些点不在$S$的任何这样的管内？
:::

::: exercise exr:tubn-pullback-normal {level=1}
设$f \colon M \to N$是无边界流形之间的光滑映射，$Z \subseteq N$是子流形，设$f \pitchfork Z$，并设$S = f^{-1}(Z)$非空。

1. 证明法向丛$\nu_S$同构于$\nu_Z$沿$f|_S \colon S \to Z$的拉回丛。
2. 由此推出：正则值的水平集有平凡的法向丛。
3. 设$C \subset S^2$是$S^2$上由方程$g = 0$给出的闭曲线，且$\operatorname{grad} g$沿$C$不垂直于$S^2$。证明$\nu_C$是平凡的。为什么这对$S^2$中的每条闭曲线都成立？
:::

::: exercise exr:tubn-klein-annulus {level=1}
设$K$是@ex:tubn-klein-curves的克莱因瓶，设$A \subset K$是直线$x = 0$的像。设$C \subset K$是与$A$横截的闭曲线。证明：$C$的带子是环带，当且仅当$C$与$A$有偶数个公共点。检验例子中的四条曲线。
:::

::: exercise exr:tubn-move-point {level=1}
设$p, q \in \mathbb{R}^n$是两个不同的点，$B$是包含这两个点的开球。

1. 写出一个向量场，它的流是环境同痕$\Phi$，支集在$B$内，且满足$\Phi_1(p) = q$。
2. 设$\lambda \colon \mathbb{R}^n \to [0, 1]$光滑且具有紧支集，$\lambda(p) = 1$、$|\operatorname{grad} \lambda| \cdot |q - p| \leq c$，其中$c < 1$是常数。证明$\Phi_t(y) = y + h(t)\lambda(y)(q - p)$是从$p$到$q$的环境同痕。这里$h$是阶梯函数。
3. 证明：当$|q - p| < R$时，存在一个像第2部分那样的函数$\lambda$，支集在以$p$为圆心、半径为$R$的球$B$内。
:::

::: exercise exr:tubn-double-mobius {level=2}
设$X$是闭莫比乌斯带，即$\mathbb{R} \times [-1, 1]$按$(x, v) \mapsto (x + 1, -v)$作商所得。

1. 证明$X$的加倍与$K$（即@ex:tubn-klein-curves中的克莱因瓶）微分同胚。$K$中哪些曲线是两条核心曲线？哪条曲线是缝合线？
2. 把莫比乌斯带挖去一个开圆盘后加倍，得到的是哪个曲面？
:::

::: exercise exr:tubn-double-bounds {level=2}
设$X$是带边界的紧致流形。

1. 设$\kappa$是$\partial X$的领。证明存在光滑函数$b \colon X \to [0, \infty)$，它恰在$\partial X$上等于$0$，且$b(\kappa(y, s)) = s$对小的$s$成立。
2. 设$X' = \{ (x, s) \in X \times \mathbb{R} : s^2 \leq b(x) \}$。证明$X'$是紧致流形，其边界是$s^2 = b(x)$。没有角。
3. 证明$X'$的边界与加倍曲面$D(X)$微分同胚。所以每个紧致流形的加倍都是某个紧致流形的边界。
4. 由此推出：$S^n$、环面和克莱因瓶都是边界。
:::

::: exercise exr:tubn-hopf-boundary {level=3}
设$X$为一个带边界的紧致流形，维数为$n \geq 1$，设$V$为定义在$X$上的连续向量场，在$\partial X$上的每一点都指向外部，并且仅有有限个零点。庞加莱-霍普夫定理指出
$$ \sum_{V(p) = \mathbf{0}} \operatorname{ind}_p(V) = \chi(X) . $$ {#eq:tubn-hopf-boundary}

1. 证明二重流形上的公式$\chi(D(X)) = 2\chi(X) - \chi(\partial X)$成立。
2. 证明当$n$为偶数时的公式@eq:tubn-hopf-boundary。在$X$的一个副本上使用$V$，在另一个副本上使用$-V$，并使用@thm:oint-poincare-hopf。
3. 用@exr:tubn-double-bounds中的流形$X'$和场$(V(x), cs)$（当$c$很大时）来证明奇数$n$的情形。
4. 检验该定理对$D^n$的情况。若$V$个点朝内，其和是多少？
:::

::: exercise exr:tubn-euler-sum {level=2}
设$M$和$N$是无边界、维数为$n \geq 2$的紧致连通流形，可定向或不可定向均可。

1. 证明 $\chi(M \# N) = \chi(M) + \chi(N) - \chi(S^n)$。
2. 计算$\mathbb{R}P^2$的$k$个副本的连通和以及$\mathbb{C}P^2$的$k$个副本的连通和的$\chi$。
3. 对每个整数$m$，存在一个无边界的紧连通4维流形具有$\chi = m$。
:::

::: exercise exr:tubn-collar-field {level=2}
用另一种方法证明带紧致边界的流形$X$的@thm:tubn-collar的第一部分。

1. 利用单位分解，在$X$上构造一个光滑场$V$，该场在$\partial X$的每一点都指向内部。
2. 存在一个$\varepsilon > 0$，使得对每一个$y \in \partial X$，都存在微分方程$V$在$X$中的积分曲线$\theta_s(y)$，$0 \leq s < \varepsilon$，该积分曲线从$y$出发，且$\theta$是光滑的。
3. 证明当$\varepsilon'$很小时，$\kappa(y, s) = \theta_{\varepsilon' s}(y)$是一个领圈。
:::

::: exercise exr:tubn-proper-diffeo {level=2}
1. 证明恰当淹没映射$p \colon \mathbb{R}^n \to \mathbb{R}^n$是微分同胚。
2. 证明不存在满足$n > m \geq 1$的恰当淹没映射$\mathbb{R}^n \to \mathbb{R}^m$。提示：纤维$F$在$\mathbb{R}^n$中是可缩的。将这个收缩移到集合$p^{-1}(Q) \cong F \times Q$中。
3. 找出一个不是单射的淹没映射$\mathbb{R}^2 \to \mathbb{R}^2$。
:::

::: exercise exr:tubn-two-discs {level=2}
1. 证明$S^1$的每个微分同胚$\varphi$都可沿微分同胚同痕于恒等映射或反射$w \mapsto \bar{w}$。
2. 设$\Sigma$是通过$S^1$上的微分同胚将两个$D^2$的副本粘合而成的结果。证明$\Sigma$与$S^2$微分同胚。
3. 证明$S^1$的每个微分同胚都能延拓为$D^2$的微分同胚。
:::

::: exercise exr:tubn-one-form {level=3}
设$M$是无边界的紧致连通流形，$\alpha$是$M$上无零点的闭$1$形式。假设对$M$中每条闭曲线$\gamma$，$\int_\gamma \alpha$都是整数。

1. 证明存在纤维化$f \colon M \to \mathbb{R}/\mathbb{Z}$，满足$f^*(dt) = \alpha$。
2. 这些积分构成群$d\mathbb{Z}$，其中$d \geq 1$。证明$f$的纤维恰好有$d$个连通分支。
3. 求环面$\mathbb{R}^2/\mathbb{Z}^2$上$\alpha = 2\,dx + 4\,dy$对应的$f$、$d$及纤维。
:::

::: exercise exr:tubn-homology-spheres {level=3}
这里的*同调球*是指无边界、紧致、连通、可定向的$n$维流形，且其同调群与$S^n$的同调群相同。设$M$和$N$是无边界、紧致、连通、可定向的$n$维流形，$n \geq 3$。

1. 证明$M \# N$是一个同调球，当且仅当$M$和$N$都是同调球。
2. 证明$\pi_1(M \# N)$是$\pi_1(M)$和$\pi_1(N)$的自由积。
3. 假设存在一个同调3球面$P$，其群$G$有限且非平凡。（庞加莱发现了一个有$120$个元素的例子。）证明存在无穷多个同调3球面，它们两两不同胚。提示：计算到$G$的同态数量。
:::

::: exercise exr:tubn-mapping-tori {level=3}
设$f$是无边界流形$M$的一个微分同胚。它的*映射环面*$T_f$是$M \times \mathbb{R}$在映射$(x, s) \mapsto (f^{k}(x), s - k)$（$k \in \mathbb{Z}$）作用下的商空间。

1. 证明$T_f$是一个流形，且$(x, s) \mapsto s$构成一个纤维丛$T_f \to \mathbb{R}/\mathbb{Z}$，其纤维与$M$微分同胚。
2. 设$f$和$g$通过$M$的微分同胚彼此同痕。证明$T_f$和$T_g$微分同胚。
3. 哪些曲面是$S^1$的微分同胚的映射环面？
4. 设$M$紧致，$p \colon E \to \mathbb{R}/\mathbb{Z}$是恰当淹没映射，且其纤维与$M$微分同胚。证明$E$是$M$的映射环面。
:::

::: exercise exr:tubn-rn-isotopic {level=3}
1. 证明$\mathbb{R}^n$的每个保定向微分同胚$f$（$n \geq 1$）都沿微分同胚同痕于恒等映射。
2. 证明对平移$f(x) = x + \mathbf{e}_1$不存在具有紧支集的这种同痕，但对每个球$B$，存在一个环境同痕且具有紧支集，并且在$B$上与$f$一致。
3. 如第1部分那样，对每个$f$证明第2部分：对每个球$B$，存在一个环境同痕$\Phi$，它具有紧支集，且在$B$上满足$\Phi_1 = f$。
:::

::: exercise exr:tubn-tischler {level=4 source=tischler1970}
设$M$是一个无边界的紧致连通流形。证明下列命题等价。

1. 存在从$M$到圆周的淹没映射，所以$M$是圆周上的纤维丛。
2. 在$M$上存在无零点的闭$1$形式。

提示：无零点的闭形式在微小改动后仍无零点。将其改动，使其沿闭曲线的积分变为有理数，并使用@exr:tubn-one-form。
:::

::: exercise exr:tubn-reach-curves {level=2 compute=true}
在十条曲线上各取$2000$个点，这些点在参数$t \in [0, 2\pi]$上等间距。这些曲线包括半轴为$(1, 1)$、$(2, 1)$、$(3, 1)$和$(3, 2)$的椭圆，极坐标下由$r = 1 + a \cos(kt)$给出（$(a, k) = (0.1, 3), (0.3, 2), (0.2, 5)$）的平面曲线，以及环面纽结。
$$ \bigl( (2 + \cos qt) \cos pt, \ (2 + \cos qt) \sin pt, \ \sin qt \bigr) , \qquad (p, q) = (2, 3), (2, 5), (3, 5) . $$ {#eq:tubn-knots}

1. 计算每条曲线的@alg:tubn-reach的输出和数值$1/\kappa$。哪些曲线的判定受瓶颈影响？
2. 手算$r = 1 + a \cos(kt)$在$t = 0$和$t = \pi/k$处的曲率。为何这些参数是曲率的极值点？将较大值与三组$(a, k)$的程序结果进行比较。
3. 对椭圆$(2, 1)$用$20$和$200$个点重复计算。误差如何依赖于点数？
:::

::: exercise exr:tubn-lean-flow {level=3 lean=true}
设$E$是$\mathbb{R}$上的赋范空间，$V_t$是$E$上的时变场，且对所有$t$，该场关于同一个常数$K$满足利普希茨条件。假设对每个时间$a$和每个点$x$，都已给出微分方程$y' = V_t(y)$的解$t \mapsto \Phi(a, t, x)$，满足$\Phi(a, a, x) = x$，且对所有时间都成立。在Lean中证明$x \mapsto \Phi(0, t, x)$对每个$t$都是双射。Mathlib中的唯一性定理是`ODE_solution_unique_univ`。

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  sorry
```
:::

## 讨论一下

- 取一条纸带，绕着你画在杯子上的闭曲线绕一圈：一次绕杯身，一次穿过杯柄。你会得到什么样的纸带？杯子上是否存在一条闭曲线，其对应的纸带是莫比乌斯带？你能在房间里哪里找到这样的例子？
- 绳子上的一个结可以拉紧，直到看起来像一个点。为什么这不是到直绳的同痕？@fig:tubn-microscope的显微镜显示了什么？
- 两人从球面上切下一块圆盘，一人切在靠近北极处，一人切在横跨赤道处。它俩中一个形状像星星。你该如何向他们解释剩下的部分“一样”？究竟什么一样，什么不一样？
- 一个正方形可以变成圆的。这是否意味着角无关紧要？请说出正方形的一个被光滑结构忘记的性质和一个被它保留的性质。

*项目。* 写一个程序，用@alg:tubn-flow来移动平面上的一条闭曲线，并画出正方形网格随之移动的情况，曲线和运动方式由你自己选择。然后让曲线在运动过程中穿过自身。场会发生什么变化？网格又会发生什么变化？与@thm:tubn-isotopy-extension的假设进行比较。
