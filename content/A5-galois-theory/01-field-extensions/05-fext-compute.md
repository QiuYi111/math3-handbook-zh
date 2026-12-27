---
title: 在 K(α) 中计算
---

由@thm:fext-simple-structure可知，$K(\alpha)$中的每个元素都能写成$f(\alpha)$，其中$f$是次数小于$n = \deg m_\alpha$的多项式。因此计算机可以把一个元素存为$f$的$n$个系数组成的列表。本节介绍乘积与逆元的计算方法，并给每个元素附上两个数：它的范数和它的迹。

## 乘积

将$f(\alpha)$与$g(\alpha)$相乘，需先相乘多项式，再除以$m = m_\alpha$：若$fg = qm + r$与$\deg r < n$，则$f(\alpha)g(\alpha) = r(\alpha)$，因为$m(\alpha) = 0$。

::: algorithm alg:fext-arith (K[x]/(m) 中的算术)
1. 把$f$和$g$按系数相加，得到和。
2. 将$f$与$g$作为多项式相乘。
3. 用$m$去除$fg$，带余数，得到$fg = qm + r$，其中$\deg r < n$
4. 返回$r$，作为乘积
:::

在$\mathbb{Q}(\sqrt[3]{2})$中，取$m = x^3 - 2$，$1 + \theta$与$1 - \theta + \theta^2$的乘积是$1 + \theta^3 = 3$。包`numfield`用同样的方式存储多个生成元的扩张中的元素：用它在由$x_1^{e_1} \cdots x_r^{e_r}$的幂的乘积构成的基中的坐标。乘两个基单项式时，把指数相加；并逐个将每个幂$x_k^{e}$换成它除以生成元$x_k$的多项式$m_k$所得的余式。

```go file=examples/A5/numfield/numfield.go region=arith
// the coefficients of x^(e_i + e_j), one variable at a time
terms := map[int]*big.Rat{0: c}
stride := 1
for k, d := range a.deg {
    r := a.red[k][ei[k]+ej[k]]
    next := map[int]*big.Rat{}
    for pos, w := range terms {
        for s := 0; s <= r.Degree(); s++ {
            if r[s].Sign() == 0 {
                continue
            }
            q := pos + s*stride
            if next[q] == nil {
                next[q] = new(big.Rat)
            }
            next[q].Add(next[q], t.Mul(w, r[s]))
        }
    }
    terms = next
    stride *= d
}
```

## 逆元

A4 中@prop:rquo-irreducible-maximal的证明也是一种方法，A4 在$\mathbb{F}_p$上以@alg:rquo-quotient-field的形式实施了它。在任何域上，做法都一样。设$f(\alpha) \neq 0$。则$m$不整除$f$；又$m$不可约，所以$\gcd(m, f) = 1$。扩展欧几里得算法给出$s$和$t$，满足$sm + tf = 1$。在$\alpha$处，这就是$t(\alpha)f(\alpha) = 1$。

::: algorithm alg:fext-inverse (K[x]/(m) 中的逆元)
1. 对$m$和$f$运行扩展欧几里得算法，得到$d$、$s$和$t$，满足$sm + tf = d$，且$d$是首一的
2. 如果 $\deg d \geq 1$
3. | 返回 "无逆"：$f(\alpha) = 0$，或 $m$不可约
4. 返回$t$除以$m$的余式
:::

::: example ex:fext-inverse-cbrt2 (Q(∛2) 中的两个逆元)
设$\theta = \sqrt[3]{2}$。求$1 + \theta + \theta^2$的逆元，用$x^2 + x + 1$去除$x^3 - 2$：
$$ x^3 - 2 = (x - 1)(x^2 + x + 1) - 1 . $$
所以$(x - 1)(x^2 + x + 1) - (x^3 - 2) = 1$，且$t = x - 1$。由此得$(1 + \theta + \theta^2)^{-1} = \theta - 1$，即@eq:fext-cbrt-inverse。求$1 + \theta$的逆元，用$x + 1$去除$x^3 - 2$：
$$ x^3 - 2 = (x^2 - x + 1)(x + 1) - 3 . $$
所以$(x^2 - x + 1)(x + 1) - (x^3 - 2) = 3$，且
$$ \frac{1}{1 + \sqrt[3]{2}} = \frac{1 - \sqrt[3]{2} + \sqrt[3]{4}}{3} . $$
:::

包中的函数`InvEuclid`用 A2 的多项式和它们的精确有理系数完成这些步骤。

```go file=examples/A5/numfield/numfield.go region=inverse
g := poly.FromRats(u)
d, _, t := poly.ExtGCD(a.mods[0], g)
if d.Degree() != 0 {
    return nil, ErrNotInvertible
}
return a.FromPoly(t), nil
```

## 乘以 α 是一个线性映射

对$\beta \in L$，乘以$\beta$是一个$K$-线性映射
$$ \mu_\beta \colon L \to L, \qquad x \mapsto \beta x . $$
它是线性的，因为对$c \in K$有$\beta(x + y) = \beta x + \beta y$和$\beta(cx) = c(\beta x)$。A2 为有限维空间上的每个算子指定了最小多项式（A2，@def:minp-minimal-polynomial）。当$\mu_\alpha$时，它就是该元素的最小多项式。

::: proposition prop:fext-operator-minpoly (元素的最小多项式作为算子的最小多项式)
设$L/K$是有限扩张，$\alpha \in L$。则$\alpha$在$K$上是代数元，且算子$\mu_\alpha$的最小多项式$m_{\mu_\alpha}$是$m_\alpha$。在$K(\alpha)$上，取基$1, \alpha, \dots, \alpha^{n-1}$，$\mu_\alpha$的矩阵是友矩阵$C(m_\alpha)$，其特征多项式是$m_\alpha$。
:::

::: proof
对于$f \in K[x]$，算子$f(\mu_\alpha)$是$\mu_{f(\alpha)}$，因为$\mu_\alpha^k = \mu_{\alpha^k}$且映射$\beta \mapsto \mu_\beta$是$K$-线性的。现在$\mu_{f(\alpha)}$将$1$映射到$f(\alpha)$，因此它恰好在$f(\alpha) = 0$时为零。所以杀死该算子的多项式具有根$\alpha$。该算子有非零的最小多项式，因为$L$是有限维的，所以$\alpha$是代数的，两个首一生成元一致。在$K(\alpha)$上，向量$1$在$\mu_\alpha$下的像为$\alpha, \alpha^2, \dots$，因此$1$生成$K(\alpha)$作为循环子空间，且在基$1, \alpha, \dots, \alpha^{n-1}$下的矩阵由A2、@thm:rcf-cyclic-companion给出为$C(m_\alpha)$。
:::

::: lean prop:fext-operator-minpoly
:::

对于$\theta = \sqrt[3]{2}$，$1, \theta, \theta^2$的像为$\theta, \theta^2, 2$（@fig:fext-companion），所以
$$ \mu_\theta = \begin{pmatrix} 0 & 0 & 2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad \det(xI - \mu_\theta) = x^3 - 2 . $$

::: figure fig:fext-companion {fig=a5-fext-companion width=0.85}
在$\mathbb{Q}(\theta)$的基$1, \theta, \theta^2$上乘以$\theta = \sqrt[3]{2}$。左图：基向量表示为点，每个点有箭头指向它的像：$1 \mapsto \theta$、$\theta \mapsto \theta^2$，以及$\theta^2 \mapsto 2$，它是第一个向量的两倍。右图：矩阵，其各列是这些像。它$x^3 - 2$的友矩阵。
:::

## 范数与迹

::: definition def:fext-norm-trace (域范数与域迹)
设 $L/K$ 是一个有限扩张且 $\beta \in L$。$\beta$ 的**域范数**是 $N_{L/K}(\beta) = \det \mu_\beta$，$\beta$ 的**域迹**是 $\operatorname{Tr}_{L/K}(\beta) = \operatorname{tr} \mu_\beta$。我们也将 $N_{L/K}$ 称为从 $L$ 到 $K$ 的范数。
:::

::: lean def:fext-norm-trace
:::

行列式和迹都与基的选取无关，因此范数和迹是良定义的，并且都属于$K$。当涉及的域清楚时，我们写作$N$和$\operatorname{Tr}$。

::: proposition prop:fext-norm-multiplicative (范数和迹的规则)
设$L/K$是$n$的有限扩张，设$\beta, \gamma \in L$和$c \in K$。

1. $N(\beta\gamma) = N(\beta)N(\gamma)$ 和 $\operatorname{Tr}(\beta + \gamma) = \operatorname{Tr}(\beta) + \operatorname{Tr}(\gamma)$。
2. $N(c) = c^n$ 和 $\operatorname{Tr}(c) = nc$。
3. $N(\beta) \neq 0$当且仅当$\beta \neq 0$。
4. 如果$L = K(\alpha)$和$m_\alpha = x^n + a_{n-1}x^{n-1} + \dots + a_0$，那么$N(\alpha) = (-1)^n a_0$和$\operatorname{Tr}(\alpha) = -a_{n-1}$。
:::

::: proof
1. $\mu_{\beta\gamma} = \mu_\beta \circ \mu_\gamma$和$\mu_{\beta + \gamma} = \mu_\beta + \mu_\gamma$。行列式具有乘法性，迹具有可加性。
2. $\mu_c$是$n$维空间上的$c$倍单位映射。
3. 如果$\beta \neq 0$，则$\mu_{\beta^{-1}}$是$\mu_\beta$的逆，因此$\det \mu_\beta \neq 0$。且$\mu_0 = 0$。
4. 由@prop:fext-operator-minpoly可知，特征多项式$\det(xI - \mu_\alpha)$为$m_\alpha$。其常数项是$\det(-\mu_\alpha) = (-1)^n N(\alpha)$，$x^{n-1}$项的系数是$-\operatorname{tr} \mu_\alpha$。
:::

::: lean prop:fext-norm-multiplicative
:::

::: example ex:fext-norms (范数与迹)
1. 在$\mathbb{Q}(\sqrt d)$中，若$d$不是平方数，则$\mu_{a + b\sqrt d}$在基$1, \sqrt d$下的矩阵，其列向量为$(a, b)$和$(bd, a)$。因此$N(a + b\sqrt d) = a^2 - db^2$，这是 A4 的范数，并且$\operatorname{Tr}(a + b\sqrt d) = 2a$。
2. 在$\mathbb{Q}(\sqrt[3]{2})$中，$m_\theta = x^3 - 2$给出$N(\theta) = 2$和$\operatorname{Tr}(\theta) = 0$。元素$1 + \theta$的最小多项式是$(x - 1)^3 - 2 = x^3 - 3x^2 + 3x - 3$，因此有$N(1 + \theta) = 3$和$\operatorname{Tr}(1 + \theta) = 3$。@ex:fext-inverse-cbrt2分母中的3就是这个范数。
3. 在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，$1 + \sqrt 2 + \sqrt 3$的范数是$-8$，即四个数$1 \pm \sqrt 2 \pm \sqrt 3$的乘积。@exr:fext-norm-conjugates说明了为何范数会是这样的乘积。
4. 在$\mathbb{F}_4/\mathbb{F}_2$中，$m_\alpha = x^2 + x + 1$给出$N(\alpha) = 1$和$\operatorname{Tr}(\alpha) = 1$。
:::

范数解释了逆元中的分母。由凯莱-哈密顿定理，$\mu_\beta$的特征多项式$\chi$将其消去，并且$\chi(0) = (-1)^n N(\beta)$。因此，$\beta^{-1}$是$\beta$的多项式除以$N(\beta)$。软件包中的函数`Inv`以相同的方式使用$\beta$的最小多项式。函数`Norm`和`Trace`按下面的方式构造矩阵，然后用精确有理数计算它的行列式和迹。

::: algorithm alg:fext-norm-trace (由乘法矩阵得到的范数和迹)
1. 对$L$在$K$上的每个基向量$b_j$
2. | 计算 $\beta b_j$，并将其坐标作为矩阵 $M$ 中的列 $j$
3. 用高斯消元法返回$\det M$，以及$\operatorname{tr} M$
:::

```go file=examples/A5/numfield/numfield.go region=matrix
for j := 0; j < a.dim; j++ {
    b := a.Zero()
    b[j].SetInt64(1)
    c := a.Mul(u, b)
    for i := range m {
        m[i][j] = c[i]
    }
}
```

包的测试检查$N(1 + \sqrt[3]{2}) = 3$、$\operatorname{Tr}(\sqrt[3]{2}) = 0$和$N(1 + \sqrt 2 + \sqrt 3) = -8$，并在$\mathbb{Q}(\sqrt 2, \sqrt 3)$的两个样本元素上验证@prop:fext-norm-multiplicative的规则1。它们还对$d$的五个取值检查$N(a + b\sqrt d) = a^2 - db^2$。

::: pitfall pit:fext-norm-depends (范数依赖于两个域)
$\sqrt 2$从$\mathbb{Q}(\sqrt 2)$到$\mathbb{Q}$的范数是$-2$，但从$\mathbb{Q}(\sqrt 2, \sqrt 3)$到$\mathbb{Q}$是$4$，从$\mathbb{Q}(\sqrt 2)$到它自身的范数是$\sqrt 2$。当涉及两个以上的域时，始终写出范数的两个域。
:::

::: check chk:fext-compute
1. 在$\mathbb{Q}(\sqrt[3]{2})$中，将$(1 + \theta)^2$和$\theta^4$用基$1, \theta, \theta^2$表示。
2. 对$\theta = \sqrt[3]{2}$计算$N(\theta^2)$和$\operatorname{Tr}(\theta^2)$。
3. 在$\mathbb{Q}(i)$中，计算$N(3 + 4i)$。找出一个元素$\beta$，使其满足$\beta^2 = 3 + 4i$，并验证$N(\beta)^2 = N(3 + 4i)$。
:::
