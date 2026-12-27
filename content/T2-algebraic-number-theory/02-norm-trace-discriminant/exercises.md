---
title: 练习
---

::: exercise exr:nrmd-one-plus {level=1}
设 $\theta = \sqrt[3]{2}$ 和 $K = \mathbb{Q}(\theta)$。求 $1 + \theta$ 的范数和迹，一次通过 @eq:nrmd-cubic-form，另一次由 $1 + \theta$ 的最小多项式得出。
:::

::: exercise exr:nrmd-not-defined {level=1}
设 $K = \mathbb{Q}(\sqrt3)$。

1. 为什么$\operatorname{disc}(1, 2\sqrt3, 5)$未定义？
2. 证明$\operatorname{disc}(1, 5\sqrt3) = 300$。$5\sqrt3$的指数是多少？
:::

::: exercise exr:nrmd-cubic-formula {level=1}
写出$n = 3$情形的@eq:nrmd-trinomial，并与A5的@prop:cgal-cubic-formula比较。哪些整数$b$使$x^3 - 3x + b$的判别式为正？
:::

::: exercise exr:nrmd-unit-test {level=1}
$2 + \sqrt3$是$\mathbb{Q}(\sqrt3)$的整数环的单位吗？求其逆元。对$1 + \sqrt3$也回答同样的问题。
:::

::: exercise exr:nrmd-units {level=2}
证明 @prop:nrmd-units。

1. 设 $\alpha \in \mathcal{O}_K$ 与 $\alpha \neq 0$。证明 $\operatorname{N}(\alpha)/\alpha$ 是代数整数与 $K$ 中一个元素的乘积。
2. 证明一个单位的范数为$1$或$-1$。
3. 证明部分1的逆命题。
:::

::: exercise exr:nrmd-biquadratic {level=2}
设$\alpha = a + b\sqrt2 + c\sqrt3 + d\sqrt6$，其中$a, b, c, d \in \mathbb{Q}$，它是$\mathbb{Q}(\sqrt2, \sqrt3)$中的代数整数。

1. 对三个二次子域分别取迹，证明$2a$、$2b$、$2c$和$2d$都是整数。
2. 取到$\mathbb{Q}(\sqrt2)$上的范数。证明$a$和$c$是整数，且$2b \equiv 2d \pmod 2$。
3. 推导出$1, \sqrt2, \sqrt3, \frac{\sqrt2 + \sqrt6}{2}$构成一个整数基。
:::

::: exercise exr:nrmd-minus-283 {level=2}
设$a$是$x^4 - x - 1$的一个根。证明该多项式不可约，$K = \mathbb{Q}(a)$的判别式为$-283$，且$\mathcal{O}_K = \mathbb{Z}[a]$。该多项式有多少个实根？
:::

::: exercise exr:nrmd-sign {level=2}
证明 @prop:nrmd-sign。设 $S = (\sigma_i(w_j))$。将复共轭矩阵 $\overline{S}$ 与 $S$ 相比较，找出 $\overline{\det S}$ 与 $\det S$ 之间的关系。
:::

::: exercise exr:nrmd-one-minus-zeta {level=2}
设 $\zeta = \zeta_5$ 和 $K = \mathbb{Q}(\zeta)$。

1. 证明 $\operatorname{N}(1 - \zeta) = 5$。
2. 证明$(1 - \zeta^2)/(1 - \zeta)$是$\mathcal{O}_K$的单位，并求它作为$\zeta$的多项式的逆元。
3. 推导出 $5$ 等于 $(1 - \zeta)^4$ 乘以一个单位。
:::

::: exercise exr:nrmd-cube-root-12 {level=2}
设 $\theta = \sqrt[3]{12}$。不使用 @prop:nrmd-pure-cubic，求 $\mathbb{Q}(\theta)$ 的整数基和判别式。用数 $\theta^2/2$ 和引理 @lem:nrmd-eisenstein 处理这两个多项式。
:::

::: exercise exr:nrmd-trinomial {level=3}
证明 @prop:nrmd-trinomial。设 $f(x) = x^n + ax + b$ 的根为 $a_1, \dots, a_n$。

1. 设 $b \ne 0$。证明 $a_if'(a_i) = -(n - 1)a\,a_i - nb$。
2. 计算$i$的乘积，先对$a \neq 0$，再对$a = 0$。
3. 直接处理 $b = 0$ 的情形。
:::

::: exercise exr:nrmd-pure-cubic {level=3}
证明 @prop:nrmd-pure-cubic。设 $\theta' = \theta^2/k$ 和 $\Lambda = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}\theta'$。

1. 证明 $\operatorname{disc}(1, \theta, \theta') = -27h^2k^2$。
2. 证明$\mathbb{Z}[\theta]$和$\mathbb{Z}[\theta']$属于$\Lambda$，且没有素数$p \mid hk$能整除$[\mathcal{O}_K : \Lambda]$。
3. 设 $3 \nmid m$。证明：多项式 $(x + m)^3 - m$ 在 $3$ 处满足艾森斯坦判别法，当且仅当 $m \not\equiv \pm 1 \pmod 9$。
4. 设 $m \equiv \varepsilon = \pm 1 \pmod 9$。令 $\eta = \varepsilon\theta$，$\nu = (\eta - 1)^2/3$，并写出 $\eta^3 = 1 + 9t$。证明 $\nu$ 是 $x^3 - x^2 + (1 + 6t)x - 3t^2$ 的根。然后在 $k(\nu + \eta)$ 中找出第三个基元素，完成证明。
:::

::: exercise exr:nrmd-no-sum {level=3}
设$M = \mathbb{Q}(i, \sqrt5)$和$\omega = \frac{1 + \sqrt5}{2}$。由@ex:nrmd-i-sqrt5可知，数$1, i, \omega, i\omega$是$M$的一个整数基。

1. 设$\alpha = a + b$为一个$M$中的整数，满足$a \in \mathbb{Q}(i)$和$b \in \mathbb{Q}(\sqrt5)$。证明$\alpha = x + yi + z\omega$满足$x, y, z \in \mathbb{Z}$。
2. 证明 $\operatorname{disc}(1, \alpha, \alpha^2, \alpha^3) = 400\,\bigl(y^2z^2(4y^2 + 5z^2)\bigr)^2$。推导出 $\mathcal{O}_M \neq \mathbb{Z}[\alpha]$。
3. 证明 $\mathcal{O}_M = \mathbb{Z}[i\omega]$。所以 $M$具有幂基，但其生成元不是形式 $a + b$。
:::

::: exercise exr:nrmd-81 {level=3}
设 $a$ 是 $f(x) = x^3 - 3x + 1$ 的根，且 $K = \mathbb{Q}(a)$。

1. 证明 $d_K = 81$ 和 $\mathcal{O}_K = \mathbb{Z}[a]$。
2. 证明$a^2 - 2$也是$f(x)$的根。求出第三个根，并推得$K$是$\mathbb{Q}$的伽罗瓦扩张。
3. 证明：对每个三次数域 $K$，若 $K$ 在 $\mathbb{Q}$ 上是伽罗瓦扩张，则 $d_K$ 是平方数。
:::

::: exercise exr:nrmd-zeta-9 {level=3}
设 $\zeta = \zeta_9$，其最小多项式为 $\Phi_9(x) = x^6 + x^3 + 1$。证明 $\operatorname{disc}\mathbb{Z}[\zeta] = -3^9 = -19683$，并且 $\mathbb{Z}[\zeta]$ 是 $\mathbb{Q}(\zeta)$ 的整数环。
:::

::: exercise exr:nrmd-many-monogenic {level=4 source=kedlaya2012}
设 $n \ge 2$。证明存在无穷多个次数为 $n$的数域 $K$，使得 $\mathcal{O}_K = \mathbb{Z}[a]$对某个 $a$成立。

凯德拉亚证明了更多结论：对每个 $n$，都有无穷多个次数为 $n$ 的不可约首一多项式，其判别式无平方因子；对每个满足 $n - r$ 为偶数的 $r \le n$，还能使这些多项式恰好有 $r$ 个实根。这里的命题有一种初等证法。取 $x^n - m$，使 $m > 1$ 无平方因子，且对每个素数 $q \mid n$ 都有 $m \equiv 1 + q \pmod{q^2}$ 成立。

1. 证明存在无穷多个这样的 $m$。
2. 证明：$m$的任何素因子都不整除$\theta = \sqrt[n]{m}$的指数。
3. 证明没有满足 $q \mid n$ 的素数整除指数。当 $n = q^e$ 时，乘以 $m$ 进行平移。一般情形，设 $n = q^el$，其中 $q \nmid l$，并对 $\mathbb{Q}(\theta^l)$ 取迹。
:::

::: exercise exr:nrmd-all-cubics {level=2 compute=true}
取所有不可约多项式 $x^3 + ax + b$，满足 $a, b \in \mathbb{Z}$、$\lvert a\rvert \le 5$ 和 $\lvert b\rvert \le 5$。

1. 对每个满足 @alg:nrmd-basis 的数域，计算其整数基和判别式。
2. 有多少个多项式的指数为 $1$？其余的指数是多少？
3. 有多少个不同的判别式？检查每个判别式对应的@prop:nrmd-sign和@thm:nrmd-stickelberger。
:::

::: exercise exr:nrmd-lean {level=2 lean=true}
设$T$是由$\sqrt[3]{2}$在基$1, \sqrt[3]{2}, \sqrt[3]{4}$下做乘法所对应的矩阵。三个基元素两两乘积的迹组成的矩阵，其元素为$\operatorname{tr}(T^{i+j})$，其中$0 \le i, j \le 2$。在Lean中证明它的行列式为$-108$。

```lean
import Mathlib

example :
    (Matrix.of fun i j : Fin 3 =>
      Matrix.trace ((!![0, 0, 2; 1, 0, 0; 0, 1, 0] :
        Matrix (Fin 3) (Fin 3) ℤ) ^ (i.val + j.val))).det = -108 := by
  sorry
```
:::
