---
title: 练习
---

::: exercise exr:ctor-square-two-torsion {level=1}
列出环面$\mathbb{C}/(\mathbb{Z} + \mathbb{Z}i)$上阶整除 2 的四个点。其中哪些在$z \mapsto iz$下不动？
:::

::: exercise exr:ctor-j-1728 {level=1}
由$c_4$和$c_6$求$y^2 = x^3 - x$（即$j$）。然后由$i\Lambda = \Lambda$和@eq:ell-scaling证明$g_3(\mathbb{Z} + \mathbb{Z}i) = 0$，并求出方格的$j$。
:::

::: exercise exr:ctor-order-four {level=1}
一个定义在$\mathbb{C}$上的椭圆曲线恰好有几阶为4的点？其中有多少个点位于$E(\mathbb{R})$中，对于$y^2 = x^3 - x$而言？
:::

::: exercise exr:ctor-rhombic-example {level=1}
设$\Lambda = \mathbb{Z} + \mathbb{Z}(\tfrac12 + i)$。求$\Lambda \cap \mathbb{R}$和$\Lambda \cap i\mathbb{R}$。$\Lambda$是矩形的还是菱形的？其曲线的$\Delta$符号是什么？
:::

::: exercise exr:ctor-lean-1728 {level=1 lean=true}
在 Lean 中证明：若格满足$g_2 \neq 0$和$g_3 = 0$，则$j = 1728g_2^3/(g_2^3 - 27g_3^2) = 1728$。对复数$g_2 \neq 0$陈述该结论，并用`norm_num`证明。
:::

::: exercise exr:ctor-square-lattice {level=2}
证明$Y^2 = 4X^3 - 4X$的格子是$\varpi(\mathbb{Z} + \mathbb{Z}i)$，其中$\varpi^4 = g_2(\mathbb{Z} + \mathbb{Z}i)/4$。利用$g_2(\mathbb{Z} + \mathbb{Z}i) \approx 189.0727$求$\varpi$，保留四位小数。
:::

::: exercise exr:ctor-agm-x3-x {level=2}
用@alg:ctor-periods计算$y^2 = x^3 - x$的实周期，手工做三次 AGM 迭代。每一步后有多少位数字是正确的？
:::

::: exercise exr:ctor-three-torsion-grid {level=2}
把$\tfrac13\Lambda/\Lambda$按$\Lambda = \mathbb{Z} + \mathbb{Z}i$画成 3 乘 3 的网格。将它的 8 个 3 阶点分成 3 阶子群。共有多少个这样的子群？对于具有矩形格子的实曲线，这些点中有多少个是实的？
:::

::: exercise exr:ctor-x3-minus-2 {level=2}
对$y^2 = x^3 - 2$，求$\Delta$的符号、$E(\mathbb{R})$的分支数以及格子类型。哪个$z$给出 2 阶实点？它是什么？
:::

::: exercise exr:ctor-r2 {level=2}
由@prop:ctor-multiplication-n求$R_2$的$y^2 = x^3 - x$，并验证其次数为 4。哪些点$P$满足$2P = (0, 0)$？
:::

::: exercise exr:ctor-37a-compute {level=2 compute=true}
用包`examples/T4/torus`计算$y^2 + y = x^3 - x$的$\omega_1$、$\omega_2$和$\Omega_E$，取 20 位数字。验证$e_1 = \wp(\omega_1/2)$是$4x^3 - 4x + 1$的根，并说明为什么会出现这个三次式。
:::

::: exercise exr:ctor-torsion-galois {level=3}
详细写出@thm:ctor-torsion中的群结构。证明映射$(a, b) \mapsto aP_1 + bP_2$是同构，并证明点$\psi(z)$的阶恰好为$n$，当且仅当$z = (a\omega_1 + b\omega_2)/n$且$\gcd(a, b, n) = 1$。分别对$n = p$为素数和$n = p^2$计数这些点。
:::

::: exercise exr:ctor-automorphisms {level=3}
利用@thm:ctor-maps证明：$\mathbb{C}/\Lambda$上固定 0 的全纯双射是$z \mapsto \alpha z$，其中$|\alpha| = 1$，$\alpha\Lambda = \Lambda$。证明它们构成阶为 2、4 或 6 的循环群，并说明哪些格子给出 4 和 6。
:::

::: exercise exr:ctor-j-short-form {level=3}
在@thm:ctor-j-agree中给出$j(\Lambda) = j(E)$的第二个证明。通过容许变换把$E$化为短 Weierstrass 方程，利用$j$不变，并将$y^2 = x^3 + ax + b$与其格子形式进行比较。
:::

::: exercise exr:ctor-real-count {level=3}
在@thm:ctor-real-components中给出第二个证明：实格子是矩形的，当且仅当$\Delta > 0$。分别计算每种格子的环面上 2 阶实点的个数，并与三次式的实根比较。
:::

::: exercise exr:ctor-halving {level=3}
设$E$是$\mathbb{R}$上的曲线。证明：$E(\mathbb{R})$中的点是$E(\mathbb{R})$中某点的 2 倍，当且仅当它位于$E^0(\mathbb{R})$上。由此推出$(0, 0)$不是$y^2 + y = x^3 - x$上有理点的 2 倍。
:::

::: exercise exr:ctor-abel1827b {level=4 source=abel1827b}
Abel 反演了椭圆积分，由此得到双周期函数 [@abel1827b]。对$0 \leq s \leq 1$令$u(s) = \int_0^s dt/\sqrt{1 - t^4}$，并令$s(u)$是其反函数，定义在$[0, u(1)]$上。(a) 证明$s'^2 = 1 - s^4$。(b) 取$X = 1/t^2$，证明$u(s) = \int_{1/s^2}^\infty dX/\sqrt{4X^3 - 4X}$。(c) 由此对$Y^2 = 4X^3 - 4X$的格子推出$\wp(u) = 1/s(u)^2$，并推出$u(1) = \varpi/2$。(d) 得出结论：$s^2$可以延拓为$\varpi(\mathbb{Z} + \mathbb{Z}i)$上的椭圆函数。
:::

::: exercise exr:ctor-eisenstein1847 {level=4 source=eisenstein1847}
艾森斯坦（Eisenstein）利用级数和$E_k(z) = \sum_{\omega \in \Lambda}(z - \omega)^{-k}$@eisenstein1847构造了椭圆函数。（a）证明：当$k \geq 3$时，$E_k$收敛且为椭圆函数，并且满足$\wp' = -2E_3$。（b）证明：当$k$为奇数时，$G_k(\Lambda) = 0$成立。（c）取利普希茨（Lipschitz）的公式$\sum_{n \in \mathbb{Z}}(\tau + n)^{-4} = \tfrac{(2\pi i)^4}{6}\sum_{r \geq 1} r^3q^r$来表示$\operatorname{Im}\tau > 0$。由此推导$G_4(\Lambda_\tau) = \tfrac{\pi^4}{45}\big(1 + 240\sum\sigma_3(n)q^n\big)$以及$g_2$在@eq:ctor-q-series中的公式。
:::

## 讨论一下

1. 环面让群运算一目了然，但本书却用弦来证明它。这两种证明各自能给出什么对方给不了的东西？
2. 在$\mathbb{R}$上，群$E(\mathbb{R})[n]$至多有$2n$个点。这对$E(\mathbb{Q})$说明了什么？又有哪些问题它回答不了？
3. 讲一讲：结合@fig:ctor-real向同学解释，为什么判别式满足$\Delta < 0$的三次曲线只有一个实部。除了这个格点，不要用任何公式。
4. 项目：用`Log`计算$y^2 = x^3 - 2$上$P = (3, 5)$处的$z(P)$，并在圆上画出$n \leq 50$的$nz(P)$模$\omega_1$。描述这些点如何布满这个圆。
