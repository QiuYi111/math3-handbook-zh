---
title: 循环扩张
---

@thm:kumm-pure指出，当存在$n$次单位根时，附加上一个$n$次根会得到一个循环扩张。本节证明其逆命题：任意次数为$n$的循环扩张都由一个$n$次根生成。该根是通过将共轭项按权重相加构造出来的，称为拉格朗日残差式。

## 拉格朗日解式

::: definition def:kumm-resolvent (拉格朗日解析式)
设$L/K$为一个伽罗瓦扩张，其群是阶为$n$的循环群，由$\sigma$生成。设$\zeta \in K$满足$\zeta^n = 1$，且设$\theta \in L$。**拉格朗日余留式**为$\theta$关于$\zeta$的。
$$ (\zeta, \theta) = \theta + \zeta\sigma(\theta) + \zeta^2\sigma^2(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) . $$
:::

::: lean def:kumm-resolvent
:::

解析式是$\theta$的共轭之和，每个共轭项带有单位根作为权重（@fig:kumm-resolvent）。应用$\sigma$会使每个共轭项向后移动一位。由于$\sigma$保持$\zeta \in K$、$\sigma^n = 1$和$\zeta^n = 1$不变，
$$ \sigma((\zeta, \theta)) = \sum_{k=0}^{n-1} \zeta^k\sigma^{k+1}(\theta) = \zeta^{-1}\sum_{k=0}^{n-1} \zeta^{k+1}\sigma^{k+1}(\theta) = \zeta^{-1}(\zeta, \theta) . $$
所以$\sigma$将广义逆乘以$\zeta^{-1}$，和$\sigma((\zeta, \theta)^n) = \zeta^{-n}(\zeta, \theta)^n = (\zeta, \theta)^n$。第$n$次方由整个群固定，因此它属于$K$。

::: figure fig:kumm-resolvent {fig=a5-kumm-resolvent width=0.85}
$\theta = 2\cos(2\pi/9)$ 在 $x^3 - 3x + 1$ 所表示的循环三次域中的拉格朗日解析式，关于 $\omega$。三个共轭值 $\theta$、$\sigma(\theta)$、$\sigma^2(\theta)$ 位于实轴上。以 $1$、$\omega$、$\omega^2$ 加权后，它们的和为 $(\omega, \theta) = 3e^{2\pi i/9}$，其立方 $27\omega$ 属于 $\mathbb{Q}(\omega)$。
:::

## 循环扩张是克罗内克扩张。

::: theorem thm:kumm-cyclic (循环扩张)
设$K$是一个特征为0的域，其中包含一个原始$n$次单位根$\zeta$。设$L/K$是一个循环伽罗瓦扩张，其伽罗瓦群的阶为$n$。则$L = K(\beta)$=$\beta \in L$，其中$\beta^n \in K$成立。
:::

::: proof
让$\sigma$生成$\operatorname{Gal}(L/K)$。自同构$1, \sigma, \dots, \sigma^{n-1}$互不相同，且每个都限制为群$L^\times$的一个特征$L^\times \to L^\times$。根据德德金定理（@thm:ftgt-dedekind），这种组合
$$ \theta \mapsto \theta + \zeta\sigma(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) $$
在$L^\times$上并非处处为0，因为它的系数并非全为0。所以存在$\theta \in L^\times$，使得$\beta = (\zeta, \theta) \neq 0$成立。如上所述，对每个$j$有$\sigma^j(\beta) = \zeta^{-j}\beta$，且$\beta^n \in K$成立。由于$\zeta$是本原的且$\beta \neq 0$成立，因此对$j = 0, \dots, n - 1$中的每个$\zeta^{-j}\beta$，其元素互不相同。所以只有$\operatorname{Gal}(L/K)$的单位元固定了$\beta$。根据基本定理（@thm:ftgt-fundamental），$\operatorname{Gal}(L/K(\beta)) = 1$给出$K(\beta) = L$。
:::

::: lean thm:kumm-cyclic
:::

@thm:kumm-pure 和 @thm:kumm-cyclic 一起说明了这一点：在特征为 0 的域上，若存在一个原始的 $n$ 次单位根，则次数为 $n$ 的循环扩张恰好是 $K(\sqrt[n]{a})$，其中 $x^n - a$ 不可约。证明还说明了如何寻找 $\sqrt[n]{a}$：尝试使用 $(\zeta, \theta)$ 作为约化式，直到其中一个不为 0 为止。通常 $\theta$ 可以作为 $L$ 的生成元。

::: example ex:kumm-cyclic-cubic (循环三次方程作为库默尔扩张)
设$K = \mathbb{Q}(\omega)$，设$L$是$x^3 - 3x + 1$在$K$上的分裂域。它的根为$a_1 = 2\cos(2\pi/9)$、$a_2 = a_1^2 - 2$和$a_4 = a_2^2 - 2$，如@pit:kumm-contained所示。这个三次多项式在$K$上不可约，因为$a_1$在$\mathbb{Q}$上的次数为 3，而$K$的次数为 2。所以$L = K(a_1)$在$K$上是 3 次循环扩张，且$\sigma(a_1) = a_2$、$\sigma(a_2) = a_4$和$\sigma(a_4) = a_1$。$\theta = a_1$的预解式是
$$ r_1 = a_1 + \omega a_2 + \omega^2 a_4, \qquad r_2 = a_1 + \omega^2 a_2 + \omega a_4 . $$
设$\zeta = e^{2\pi i/9}$，因此$a_k = \zeta^k + \zeta^{-k}$和$\omega = \zeta^3$。则$\omega a_2 = \zeta^5 + \zeta$和$\omega^2 a_4 = \zeta + \zeta^2$，所以
$$ r_1 = 3\zeta + \zeta^2 + \zeta^5 + \zeta^8 = 3\zeta + \zeta^2(1 + \omega + \omega^2) = 3\zeta . $$
共轭复数得到 $r_2 = \bar r_1 = 3\zeta^{-1}$。因此 $r_1^3 = 27\omega$、$r_2^3 = 27\omega^2$ 和 $r_1 r_2 = 9$。由于 $a_1 + a_2 + a_4 = 0$，将根式相加得
$$ a_1 = \frac{r_1 + r_2}{3} = \frac{\sqrt[3]{27\omega} + \sqrt[3]{27\omega^2}}{3} , $$
立方根的选择使得它们的乘积为9。因此，$L = K(\zeta) = K(\sqrt[3]{\omega})$正如@thm:kumm-cyclic所承诺的：$\zeta = r_1/3$位于$L$中，且$a_1 = \zeta + \zeta^{-1}$位于$K(\zeta)$中。
:::

下面的算法计算数值根的共轭。给定共轭$\theta, \sigma(\theta), \dots, \sigma^{n-1}(\theta)$，按循环顺序排列，它形成$(\zeta, \theta)$及其$n$次幂。$n$次幂必须位于$K$中，这可以检验共轭的阶。

::: algorithm alg:kumm-resolvent (数值共轭的拉格朗日解析式)
1. 设$r_0, \dots, r_{n-1}$为$\theta$的共轭，且$r_k = \sigma^k(\theta)$
2. 放入 $s \gets 0$ 和 $z \gets 1$
3. 对$k = 0, \dots, n - 1$：$s \gets s + z r_k$，然后$z \gets z\zeta$
4. 返回 $s$ 和 $s^n$
:::

```go file=examples/A5/radicals/radicals.go region=resolvent
var s complex128
zk := complex(1, 0)
for _, x := range r {
    s += zk * x // the weight z^k on the k-th root
    zk *= z
}
return s
```

拉格朗日于1771年发明了预解式，用来解释为何三次和四次方程可以求解 [@lagrange1771]。对于三次方程，其预解式的立方 $r_1^3$ 在根的六个排列下只取两个值，$r_1^3$ 和 $r_2^3$（@exr:splf-lagrange）。这两个值是某个二次方程的根。而对于五次方程，类似的预解式取值过多，拉格朗日怀疑不存在这样的公式。

::: check chk:kumm-cyclic
1. 设$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$和$K = \mathbb{Q}(\sqrt 2)$，并有$\sigma(\sqrt 3) = -\sqrt 3$。计算$(-1, \sqrt 2 + \sqrt 3)$及其平方。
2. 当$\zeta = 1$时，$(1, \theta)$是什么？为什么它作为生成元没有用？
3. 在@ex:kumm-cyclic-cubic中，以$r_1$和$r_2$表示$\sigma(r_1)$和$\sigma(r_2)$。
:::
