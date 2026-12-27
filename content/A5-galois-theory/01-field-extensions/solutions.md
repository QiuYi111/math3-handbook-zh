---
title: 答案与解法
---

## 自我检测

::: answer chk:fext-examples
1. 乘以$1 + \sqrt 2$：$1/(1 - \sqrt 2) = (1 + \sqrt 2)/(1 - 2) = -1 - \sqrt 2$。
2. $(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$，以及$(\sqrt 2 + \sqrt 6)\sqrt 3 = \sqrt 6 + \sqrt{18} = 3\sqrt 2 + \sqrt 6$。
3. $(1 + \theta)^3 = 1 + 3\theta + 3\theta^2 + \theta^3 = 3 + 3\theta + 3\theta^2$.
4. $(\alpha + 1)^2 = \alpha^2 + 1 = \alpha$，因为$1 + 1 = 0$和$\alpha^2 = \alpha + 1$。且$\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$，所以$\alpha^{-1} = \alpha + 1$。
:::

::: answer chk:fext-extensions
1. 不，因为$i$不是实数。是：它是$\mathbb{C}$的一个子集，并且对域运算封闭。
2. 两者都是1，基为$1$。
3. $\mathbb{F}_4/\mathbb{F}_2$.
4. 交集$E$是$\mathbb{Q}$与$\mathbb{Q}(\sqrt 2)$之间的域，所以它是$\mathbb{Q}(\sqrt 2)$的1维或2维子空间。若维数为2，则得到$E = \mathbb{Q}(\sqrt 2)$和$\sqrt 2 \in \mathbb{Q}(\sqrt 3)$，而@exr:fext-sqrt6-sqrt3排除了这一点。所以$E$的维数为1，且$E = \mathbb{Q}$。
:::

::: answer chk:fext-adjoin
1. $\sqrt 6 = \sqrt 2 \cdot \sqrt 3$在左边，$\sqrt 3 = \sqrt 6/\sqrt 2$在右边。所以每个域都包含另一个域的生成元。
2. 是的，@prop:fext-sqrt2-sqrt3的证明在将$\sqrt 3$替换为$-\sqrt 3$时仍然成立，因为$\mathbb{Q}(\sqrt 2, -\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$。
3. $\mathbb{R}(i) = \mathbb{C}$，因为每个$a + bi$都由$a$、$b$和$i$构成。
:::

::: answer chk:fext-algebraic
1. 在$\mathbb{Q}$上，它是$x^2 - 5$，没有有理根。在$\mathbb{Q}(\sqrt 5)$上，它是$x - \sqrt 5$。
2. 5，因为按在3处取值的艾森斯坦判别法，$x^5 - 3$不可约。
3. 是：$\sqrt 2$是$x^2 - 2$的根。是：$\pi$是$x^2 - \pi^2$的根，后者的系数在$\mathbb{Q}(\pi^2)$中。
4. 按在2处取值的艾森斯坦判别法，$x^4 - 2$不可约，所以次数是4，基为$1$、$\sqrt[4]{2}$、$\sqrt 2$、$\sqrt[4]{8}$。
:::

::: answer chk:fext-compute
1. $(1 + \theta)^2 = 1 + 2\theta + \theta^2$，以及$\theta^4 = \theta \cdot \theta^3 = 2\theta$。
2. $N(\theta^2) = N(\theta)^2 = 4$。在基$1, \theta, \theta^2$下，各元素在$\theta^2$下的像是$\theta^2$、$2$和$2\theta$，所以矩阵的对角元为零，且$\operatorname{Tr}(\theta^2) = 0$。又$\theta^2$的最小多项式是$x^3 - 4$。
3. $N(3 + 4i) = 9 + 16 = 25$。元素$\beta = 2 + i$满足$\beta^2 = 4 + 4i - 1 = 3 + 4i$，并且$N(\beta)^2 = 5^2 = 25$。
:::

::: answer chk:fext-tower
1. 不是。由@cor:fext-degree-divides，它的次数整除6，而4不整除6。
2. $\mathbb{Q}(\sqrt[4]{2})$的度是4，且为实数，所以$i \notin \mathbb{Q}(\sqrt[4]{2})$要成立；$x^2 + 1$在它上不可约。次数是$4 \cdot 2 = 8$。
3. $\sqrt 8 = 2\sqrt 2$，所以$\mathbb{Q}(\sqrt 8) = \mathbb{Q}(\sqrt 2)$，且复合域是$\mathbb{Q}(\sqrt 2)$，次数为2。
:::

::: answer chk:fext-finite-algebraic
1. $\sqrt 3$和$\sqrt[4]{5}$的次数分别为2和4，所以由@thm:fext-algebraic-subfield，次数至多为8。
2. 是的。如果$\alpha^3 = 2 + \sqrt 5$，那么$(\alpha^3 - 2)^2 = 5$，所以$\alpha$是$x^6 - 4x^3 - 1$的根。
3. 是：它是$\overline{\mathbb{Q}} \cap \mathbb{R}$，即$\mathbb{C}$的两个子域的交。它在$\mathbb{Q}$上不是有限扩张，因为对每个$n$，它都包含度为$n$的$\sqrt[n]{2}$，如@pit:fext-algebraic-not-finite所示。
:::

## 习题

::: solution exr:fext-sqrt5-i
$\mathbb{Q}(\sqrt 5)$的次数是2，且为实数，所以$i \notin \mathbb{Q}(\sqrt 5)$要成立；$x^2 + 1$在它上不可约。由塔律，次数为4，基为$1, \sqrt 5, i, i\sqrt 5$。三个2次中间域是$\mathbb{Q}(\sqrt 5)$、$\mathbb{Q}(i)$和$\mathbb{Q}(i\sqrt 5) = \mathbb{Q}(\sqrt{-5})$。
:::

::: solution exr:fext-minpoly-1-sqrt3
令$\alpha = 1 + \sqrt 3$，则$(\alpha - 1)^2 = 3$给出$\alpha^2 - 2\alpha - 2 = 0$。多项式$x^2 - 2x - 2$没有有理根，因为$\alpha$是无理数，所以它是最小多项式。取$\beta = (1 + \sqrt 3)/2$，则$(2\beta - 1)^2 = 3$给出$\beta^2 - \beta - \tfrac12 = 0$，因此$m_\beta = x^2 - x - \tfrac12$。在$\mathbb{Q}(\sqrt 3)$上，元素$1 + \sqrt 3$属于该域，所以它的最小多项式是$x - 1 - \sqrt 3$。
:::

::: solution exr:fext-inverse-2-sqrt3
$1/(2 + \sqrt 3) = (2 - \sqrt 3)/(4 - 3) = 2 - \sqrt 3$，以及$1/(1 - 2\sqrt 3) = (1 + 2\sqrt 3)/(1 - 12) = -\tfrac{1}{11} - \tfrac{2}{11}\sqrt 3$。分母$1$和$-11$是范数$N(2 + \sqrt 3) = 4 - 3$和$N(1 - 2\sqrt 3) = 1 - 12$。
:::

::: solution exr:fext-sqrt6-sqrt3
假设 $(a + b\sqrt 6)^2 = 2$，其中 $a$ 和 $b$ 为有理数。则 $a^2 + 6b^2 + 2ab\sqrt 6 = 2$，所以 $ab = 0$，因为 $\sqrt 6$ 是无理数。若 $b = 0$，则 $a^2 = 2$；若 $a = 0$，则 $6b^2 = 2$ 和 $(3b)^2 = 3$。两者皆不可能。用同样的计算对 $\sqrt 3$ 得到 $a^2 = 2$ 或 $3b^2 = 2$，即 $(3b)^2 = 6$，再次不可能。因此 $\mathbb{Q}(\sqrt 2)$ 与其他两个不同。若 $\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 6)$，则 $\sqrt 2 = \sqrt 6/\sqrt 3$ 将包含在其中，而这与第一步矛盾。
:::

::: solution exr:fext-pi-ring
假设 $1/\pi = f(\pi)$。则 $\pi f(\pi) - 1 = 0$，所以 $\pi$是 $xf(x) - 1$的根。这个多项式非零，因为它的常数项是 $-1$。这与 $\pi$的超越性矛盾。所以 $1/\pi \in \mathbb{Q}(\pi)$不在 $\mathbb{Q}[\pi]$中。
:::

::: solution exr:fext-sqrt23-minpoly
1. 由@prop:fext-sqrt2-sqrt3，$\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$，其次数为4。由@thm:fext-degree-minpoly知最小多项式的次数为4。首一多项式$x^4 - 10x^2 + 1$有根$\sqrt 2 + \sqrt 3$且次数为4，因此它是最小多项式。
2. 有理根只能是整除1的整数，而$f(\pm 1) = -8 \neq 0$。假设在$\mathbb{Z}[x]$中$f = (x^2 + ax + b)(x^2 + cx + d)$成立。比较$x^3$的系数得$c = -a$，由$bd = 1$得$b = d = \pm 1$。$x$的系数是$a(d - b) = 0$，$x^2$的系数是$b + d - a^2 = -10$。所以$a^2 = 10 \pm 2$，即12或8，而二者都不是平方数。

在$\mathbb{Q}(\sqrt 2)$上，$f = (x^2 - 1)^2 - 8x^2 = (x^2 - 2\sqrt 2x - 1)(x^2 + 2\sqrt 2x - 1)$。
:::

::: solution exr:fext-sqrt2-sqrt3-not-iso
一个环同态$\varphi$固定$1$，因此它固定每一个有理数。则$\varphi(\sqrt 2)^2 = \varphi(2) = 2$，所以$\varphi(\sqrt 2)$是$\mathbb{Q}(\sqrt 3)$中的2的平方根。由@exr:fext-sqrt6-sqrt3可知不存在这样的平方根。
:::

::: solution exr:fext-cbrt2-sqrt2
该域包含$\mathbb{Q}(\sqrt[3]{2})$和$\mathbb{Q}(\sqrt 2)$，次数分别为3和2，因此其次数为6，依据@prop:fext-compositum-degree。设$\rho = \sqrt[6]{2}$。则$\rho^2 = \sqrt[3]{2}$和$\rho^3 = \sqrt 2$，反之亦然$\rho = \sqrt 2/\sqrt[3]{2}$。所以这两个域相等。$\rho$的最小多项式是$x^6 - 2$，它在素数2处满足艾森斯坦判别法，因为其次数为6。
:::

::: solution exr:fext-norm-cubic
这些像是$\beta \cdot 1 = a + b\theta + c\theta^2$、$\beta\theta = 2c + a\theta + b\theta^2$和$\beta\theta^2 = 2b + 2c\theta + a\theta^2$。所以
$$ \mu_\beta = \begin{pmatrix} a & 2c & 2b \\ b & a & 2c \\ c & b & a \end{pmatrix}, $$
其迹为$3a$。按第一行展开得
$$ a(a^2 - 2bc) - 2c(ab - 2c^2) + 2b(b^2 - ac) = a^3 + 2b^3 + 4c^3 - 6abc . $$
对于$1 + \theta$这是$1 + 2 = 3$，对于$1 + \theta + \theta^2$则是$1 + 2 + 4 - 6 = 1$。由@eq:fext-cbrt-inverse，$(1 + \theta + \theta^2)(\theta - 1) = 1$，因此两个范数相乘得$N(1) = 1$；且$N(\theta - 1) = -1 + 2 = 1$。
:::

::: solution exr:fext-norm-conjugates
1. 把因式配对：$(x - \sqrt 2 - \sqrt 3)(x + \sqrt 2 + \sqrt 3) = x^2 - 5 - 2\sqrt 6$，以及$(x - \sqrt 2 + \sqrt 3)(x + \sqrt 2 - \sqrt 3) = x^2 - 5 + 2\sqrt 6$。它们的乘积是$(x^2 - 5)^2 - 24 = x^4 - 10x^2 + 1$。
2. 在$\mathbb{C}$上，$m_\alpha = \prod (x - \alpha_i)$。它的常数项是$(-1)^n\alpha_1 \cdots \alpha_n$，$x^{n-1}$的系数是$-(\alpha_1 + \dots + \alpha_n)$。@prop:fext-norm-multiplicative的第4条规则给出了这两个公式。
3. 元素$1 + \theta$（其中$\theta = \sqrt 2 + \sqrt 3$）生成$\mathbb{Q}(\sqrt 2, \sqrt 3)$，其最小多项式为$m_\theta(x - 1)$，根为$1 \pm \sqrt 2 \pm \sqrt 3$。由2可知，其范数是这些根的乘积，该乘积为$m_\theta(-1) = 1 - 10 + 1 = -8$。
:::

::: solution exr:fext-sqrt2-cbrt3-minpoly
写出$r = \sqrt 2$和$c = \sqrt[3]{3}$，使得$r^2 = 2$和$c^3 = 3$成立。在基$1, c, c^2, r, rc, rc^2$下，$\gamma = r + c$的幂是

| 幂 | $1$ | $c$ | $c^2$ | $r$ | $rc$ | $rc^2$ |
|---|---|---|---|---|---|---|
| $\gamma^0$ | 1 | 0 | 0 | 0 | 0 | 0 |
| $\gamma^1$ | 0 | 1 | 0 | 1 | 0 | 0 |
| $\gamma^2$ | 2 | 0 | 1 | 0 | 2 | 0 |
| $\gamma^3$ | 3 | 6 | 0 | 2 | 0 | 3 |
| $\gamma^4$ | 4 | 3 | 12 | 12 | 8 | 0 |
| $\gamma^5$ | 60 | 20 | 3 | 4 | 15 | 20 |
| $\gamma^6$ | 17 | 90 | 60 | 120 | 24 | 18 |

前六行是线性无关的，因为$\gamma$的次数为6（@ex:fext-sqrt2-cbrt3）。最后一行是$6\gamma^4 + 6\gamma^3 - 12\gamma^2 + 36\gamma - 1$：在第一列中，$24 + 18 - 24 - 1 = 17$，其余列以相同方式验证。因此得$m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1$。接着得$N(\gamma) = m_\gamma(0) = 1$，以及$\operatorname{Tr}(\gamma) = 0$，因为$m_\gamma$中不含$x^5$项。包中的检验`TestSqrt2PlusCbrt3`用于验证该多项式。
:::

::: solution exr:fext-lean-tower
用塔法则从右到左改写目标，然后再用两个假设改写：

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  rw [← Module.finrank_mul_finrank F K L, h1, h2]
```

目标变为`2 * 3 = 6`，`rw`通过求值就完成了这一步。该命题涵盖@ex:fext-sqrt2-cbrt3（其中$K = \mathbb{Q}(\sqrt 2)$），以及经由$\mathbb{Q}(\omega)$的@ex:fext-cbrt2-omega构成的塔。在 Mathlib 中，无限维空间的`finrank`为0，因此这些假设也说明各步都是有限的。
:::

::: solution exr:fext-simple-structure-direct
1. 每一项$f(\alpha)$等于$r(\alpha)$，其中$r$是$f$除以$m$的余式，次数小于$n$。因此，$\alpha^i$（其中$i < n$）张成该空间。一个线性关系$\sum_{i<n} c_i\alpha^i = 0$是次数小于$n$、以$\alpha$为根的多项式，所以由$m$的最小性，它是零。
2. 设 $f(\alpha) \neq 0$。则 $m \nmid f$，且由于 $m$不可约，故 $\gcd(m, f) = 1$。所以 $sm + tf = 1$对某个 $s, t \in K[x]$成立，且 $t(\alpha)f(\alpha) = 1$。
3. 由2，$K[\alpha]$是一个包含$K$和$\alpha$的域，因此$K(\alpha) \subseteq K[\alpha]$。另一包含关系成立，因为包含$K$和$\alpha$的域都包含每个$f(\alpha)$。由1，$[K(\alpha) : K] = n$。
:::

::: solution exr:fext-sum-module
1. $\alpha \cdot \alpha^i\beta^j = \alpha^{i+1}\beta^j$。对于$i + 1 < d$，这是列表中各项的乘积。对于$i + 1 = d$，由$m_\alpha(\alpha) = 0$把$\alpha^d$写成$1, \dots, \alpha^{d-1}$的组合。同样方法适用于$\beta$。
2. $\gamma V = (\alpha + \beta)V \subseteq \alpha V + \beta V \subseteq V$。所以$v \mapsto \gamma v$是$V$上的线性映射，其维数至多为$de$。
3. 由凯莱-哈密顿定理，$\chi(\mu_\gamma) = 0$在$V$上成立。现在$\chi(\mu_\gamma) = \mu_{\chi(\gamma)}$，将其作用于$1 \in V$得$\chi(\gamma) = 0$。多项式$\chi$是首一的，因此不为零。
4. 这里 $V = \mathbb{Q}(\sqrt 2, \sqrt 3)$ 以 $1, \sqrt 2, \sqrt 3, \sqrt 6$ 为基。由 @prop:fext-operator-minpoly，$\chi$ 是 $\mu_\gamma$ 在 $\mathbb{Q}(\gamma)$ 上的特征多项式，即 $m_\gamma = x^4 - 10x^2 + 1$。
:::

::: solution exr:fext-prime-degree
1. 若$E$是中间域，则$[E : K]$整除$p$，所以它是1或$p$。第一种情形下$E = K$。第二种情形下$[L : E] = 1$和$E = L$。
2. $K(\alpha)$是中间域，且不同于$K$，所以它就是$L$。
3. 若$E$中有$x^3 - 2$的根$\alpha$，则该根在$\mathbb{Q}$上的次数为3，因为$x^3 - 2$不可约。于是3将整除$[E : \mathbb{Q}] = 2$。
:::

::: solution exr:fext-norm-tower
1. 将基按$e_1\ell_1, \dots, e_s\ell_1, e_1\ell_2, \dots, e_s\ell_r$排列。若$\beta e_i = \sum_k a_{ki}e_k$且$a_{ki} \in K$，则$\beta e_i\ell_j = \sum_k a_{ki}e_k\ell_j$。所以第$j$块的向量映到同一块的向量倍数的和，其矩阵为$A = (a_{ki})$，即$\beta$在$E$上的矩阵。
2. 该矩阵是块对角矩阵，包含$r$个$A$的块。其行列式为$(\det A)^r$，迹为$r\operatorname{tr} A$。
3. $N_{\mathbb{Q}(\sqrt 2)/\mathbb{Q}}(\sqrt 2) = 0^2 - 2 \cdot 1^2 = -2$；再由2，取$r = 2$，得$N_{\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}}(\sqrt 2) = (-2)^2 = 4$。从$\mathbb{Q}(\sqrt 2)$到其自身的$\sqrt 2$的矩阵是$1 \times 1$矩阵$(\sqrt 2)$。
:::

::: solution exr:fext-quadratic
1. 取 $\beta \in L \setminus K$。则 $L = K(\beta)$，且 $m_\beta = x^2 + bx + c$。设 $\alpha = \beta + b/2$，这需要 $2 \neq 0$。于是 $\alpha^2 = b^2/4 - c = d \in K$，且 $L = K(\alpha)$。若 $d = e^2$且$e \in K$，则 $\alpha = \pm e \in K$，这是假的。
2. 若$d/d' = e^2$，则$\sqrt d = \pm e\sqrt{d'}$，两域相同。反之，设$\sqrt d = u + v\sqrt{d'}$。平方得$d = u^2 + v^2d' + 2uv\sqrt{d'}$，故$uv = 0$。若$v = 0$，则$d = u^2$是平方，这是假的。所以$u = 0$且$d/d' = v^2$。
3. 在特征为 2 的域中，$(a + b)^2 = a^2 + b^2$，因此$x \mapsto x^2$在$\mathbb{F}_4$上是单射。由于$0$和$1$的平方分别是$0$和$1$，所以$\mathbb{F}_4 \setminus \mathbb{F}_2$中没有元素的平方落在$\mathbb{F}_2$中。
:::

::: solution exr:fext-kronecker
1. 由@thm:fext-simple-structure，对$x^3 - 2$的每个根$\rho$，通过映射$t \mapsto \rho$有$\mathbb{Q}[x]/(x^3 - 2) \cong \mathbb{Q}(\rho)$。同态$L_0 \to \mathbb{C}$固定$\mathbb{Q}$，所以它由$t$的像决定，而该像是$x^3 - 2$的根。共有三个根。
2. 每个域$\mathbb{Q}(\omega^k\sqrt[3]{2})$都是1中某个映射的像，所以它与$L_0$同构。只有$\sqrt[3]{2}$是实数域，而$\mathbb{Q}(\omega\sqrt[3]{2})$不在$\mathbb{R}$中。
3. 若$L_0$中的域$L_0$有根，它将生成一个次数为2的域，而2不能整除3。所以$x^2 + x + 1$在$L_0$上不可约，且$L_0[y]/(y^2 + y + 1)$是$L_0$上次数为2的域，因此也是$\mathbb{Q}$上次数为6的域。在其中，以$s$表示$y$的类，则$t$、$st$和$s^2t$这三个类是$x^3 - 2$的根。
:::

::: solution exr:fext-steinitz
1. $K$是无限的，而中间域只有有限多个，所以对某个$c \neq c'$，有$K(\alpha + c\beta) = K(\alpha + c'\beta) = E$。于是$E$包含$(\alpha + c\beta) - (\alpha + c'\beta) = (c - c')\beta$，从而包含$\beta$，进而得到$\alpha = (\alpha + c\beta) - c\beta$。所以$E = L$。
2. 有限的$L/K$形如$K(\alpha_1, \dots, \alpha_r)$，并有一个基。每个$K(\alpha_1, \dots, \alpha_i)$都是中间域，因此它也只有有限多个中间域。由归纳法，$K(\alpha_1, \dots, \alpha_{r-1}) = K(\theta')$；将1应用于$K(\theta', \alpha_r)$得$\theta$。
3. $c = 1$成立。该包的测试`TestOmega`发现$\sqrt[3]{2} + \omega$的最小多项式次数为6，因此$\mathbb{Q}(\sqrt[3]{2} + \omega)$的次数为6，且等于整个域。
:::
