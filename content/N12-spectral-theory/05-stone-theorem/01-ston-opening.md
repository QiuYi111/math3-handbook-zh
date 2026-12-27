---
title: 直线上的热传导与波动
---

设 $H = -\Delta$ 在 $H^2(\mathbb{R}^n)$ 上。热方程 $u_t = \Delta u$ 和自由薛定谔方程 $u_t = i \Delta u$ 的解由乘子 $e^{-4\pi^2 t |\xi|^2}$ 和 $e^{-4\pi^2 i t |\xi|^2}$ 给出（@thm:fpde-heat，@thm:fpde-schrodinger）。由 @prop:spub-laplacian，对每个博雷尔函数 $f$ 有 $f(H) = \mathcal{F}^{-1} M_{f(4\pi^2 |\xi|^2)} \mathcal{F}$，所以
$$ e^{-tH} = \mathcal{F}^{-1} M_{e^{-4\pi^2 t |\xi|^2}} \mathcal{F} \quad (t \ge 0) , \qquad e^{-itH} = \mathcal{F}^{-1} M_{e^{-4\pi^2 i t |\xi|^2}} \mathcal{F} \quad (t \in \mathbb{R}) . $$ {#eq:ston-free-groups}
算子$U(t) = e^{-itH}$是酉算子，因为它们的乘子模为$1$，并且$U(s) U(t) = U(s + t)$。对$u \in L^2(\mathbb{R}^n)$，由控制收敛定理（@thm:mct-dominated）和普朗歇尔定理（@thm:plch-plancherel），当$t \to 0$时$\lVert U(t) u - u \rVert^2 = \int |e^{-4\pi^2 i t |\xi|^2} - 1|^2 |\hat u(\xi)|^2 \, d\xi \to 0$。

::: example ex:ston-free-gaussian (高斯上的自由薛定谔群)
设$n = 1$，$u(x) = e^{-\pi x^2}$，则由@thm:ftr-gaussian得$\hat u(\xi) = e^{-\pi \xi^2}$。$U(t) u$的变换为$e^{-\pi (1 + 4\pi i t) \xi^2}$。@thm:ftr-gaussian的公式对满足$\operatorname{Re} a > 0$的$e^{-\pi a x^2}$成立，这是由关于$a$的解析性得到的，所以
$$ U(t) u (x) = (1 + 4\pi i t)^{-1/2} \exp ( -\frac{\pi x^2}{1 + 4\pi i t} ) , \qquad |U(t) u (x)|^2 = \frac{1}{\sqrt{1 + 16\pi^2 t^2}} \exp ( -\frac{2\pi x^2}{1 + 16\pi^2 t^2} ) , $$ {#eq:ston-free-gaussian}
取在$t = 0$处为正的平方根分支。宽度按$(1 + 16\pi^2 t^2)^{1/2}$增长，而积分保持为$1/\sqrt 2$（@fig:ston-opening）。
:::

N8 的乘子给出一个强连续的酉群$U(t)$，并由此得到$-\Delta$：对$u \in H^2(\mathbb{R}^n)$，$(U(t) u - u)/t$的变换为$(e^{-4\pi^2 i t |\xi|^2} - 1) \hat u / t$，由控制收敛定理在$L^2$中趋于$-4\pi^2 i |\xi|^2 \hat u$，所以$(U(t) u - u)/t \to -i H u$。哪些酉族是自伴算子$A$的$e^{itA}$，又如何求出$A$？@sec:ston-stone在@sec:ston-calculus扩充了演算之后，回答了这个问题。

::: check chk:ston-opening
1. 利用@eq:ston-free-gaussian，求峰值$|U(t) u (0)|^2$降到其在$t = 0$时取值的一半所对应的时间$t > 0$。
2. 证明$e^{-tH}$对$t > 0$不是酉的，方法是求出$u = e^{-\pi x^2}$对应的$\lVert e^{-tH} u \rVert$。
:::
