---
title: 带范数的方程
---

T1用类描述$x^2 - dy^2 = m$的解：有限多个解，每个解乘上一个单位的幂（T1，@prop:pell-general-classes）。左边是$x + y\sqrt d$的范数。现在我们可以证明，这对每个数域的范数都成立。

设$E_1 = \{ u \in \mathcal{O}_K^{\times} : \operatorname{N}(u) = 1 \}$。它是$\mathcal{O}_K^{\times}$的子群，指数为$1$或$2$，因为单位的范数是$1$或$-1$（@prop:nrmd-units）。若$\operatorname{N}(\alpha) = m$且$u \in E_1$，则$\operatorname{N}(\alpha u) = m$。所以$E_1$作用在解上，我们把这些集合$\alpha E_1$称为*类*。

::: proposition prop:unth-norm-equation (范数方程只有有限多个类) {lean="none: the finite number of classes of solutions of a norm equation needs the unit theorem together with the finiteness of the ideals of a given norm, a long proof that Mathlib does not have"}
设$m \neq 0$是整数。方程$\operatorname{N}(\alpha) = m$的解$\alpha \in \mathcal{O}_K$组成有限多个类$\alpha E_1$。映射$\alpha E_1 \mapsto (\alpha)$是这些类到$\mathcal{O}_K$中范数为$\lvert m\rvert$且存在范数为$m$的生成元的理想的双射。
:::

::: proof
若$\operatorname{N}(\alpha) = m$，则理想$(\alpha)$的范数为$\lvert m\rvert$（@prop:idfn-norm-principal），且$\alpha E_1$中的所有元素都生成它。所以映射有定义，并且由目标的选择可知它是满射。若$\operatorname{N}(\alpha) = \operatorname{N}(\beta) = m$且$(\alpha) = (\beta)$，则$u = \beta/\alpha$是范数为$m/m = 1$的单位。所以$\beta \in \alpha E_1$，映射是单射。范数为$\lvert m\rvert$的理想只有有限多个（@prop:idfn-finite）。
:::

由@thm:unth-dirichlet可知群$E_1$是$\mu \times \mathbb{Z}^r$，其中$\mu$是范数为$1$的单位根群。若$r \geq 1$，范数方程或无解，或有无穷多解。若$r = 0$，它只有有限多个解。

证明给出了一个方法。由整除$m$的素数的分解，列出范数为$\lvert m\rvert$的理想。对每个理想判断它是否为主理想，并求出一个生成元$\alpha$。若$\operatorname{N}(\alpha) = -m$，就把$\alpha$乘以范数为$-1$的单位。若这样的单位不存在，这个理想就不给出解。

::: example ex:unth-norm-seven ($x^2 - 2y^2 = 7$的两个类)
设$K = \mathbb{Q}(\sqrt2)$。这里$E_1 = \{\pm(3 + 2\sqrt2)^k\}$，因为$\varepsilon = 1 + \sqrt2$的范数为$-1$，且$\varepsilon^2 = 3 + 2\sqrt2$。素理想$7$分裂，所以有两个范数为$7$的理想。它们是$(3 + \sqrt2)$和$(3 - \sqrt2)$，两个生成元的范数都是$7$。因此有两个类（@fig:unth-norm-equation），所有解为
$$ x + y\sqrt2 = \pm(3 + \sqrt2)(3 + 2\sqrt2)^k \quad \text{and} \quad x + y\sqrt2 = \pm(3 - \sqrt2)(3 + 2\sqrt2)^k . $$
T1通过在一个窗口内搜索找到了这两个类（T1，@ex:pell-general-7）。它的第二个代表元是$5 + 3\sqrt2 = (3 - \sqrt2)(3 + 2\sqrt2)$。对$x^2 - 2y^2 = -7$，我们乘以$\varepsilon$，它的范数为$-1$。又得到两个类，即$(3 + \sqrt2)\varepsilon = 5 + 4\sqrt2$和$(3 - \sqrt2)\varepsilon = 1 + 2\sqrt2$所在的类。
:::

::: figure fig:unth-norm-equation {fig=t2-unth-norm-equation width=0.78}
$x^2 - 2y^2 = 7$的整数解，满足$\lvert x\rvert \leq 14$。点属于$3 + \sqrt2$所在的类，圆属于$3 - \sqrt2$所在的类。乘以$3 + 2\sqrt2$把每个解移到它所在类的下一个解。反射$y \mapsto -y$交换这两个类。
:::

在三次域中，同样的方法可以解三个未知数的方程。

::: example ex:unth-norm-cubic (方程$x^3 + 2y^3 + 4z^3 - 6xyz = m$)
由@eq:unth-pure-norm，左边是$x + y\theta + z\theta^2$在$\theta = \sqrt[3]2$和$\mathcal{O}_K = \mathbb{Z}[\theta]$下的范数。范数为$1$的单位是$\varepsilon = 1 + \theta + \theta^2$的幂，因为$\operatorname{N}(-1) = -1$。对$m = 5$，把$x^3 - 2$模$5$分解。它只有$3$这一个根，且是单根。所以只有一个范数为$5$的理想。元素$1 + \theta^2$的范数为$1 + 4 = 5$，并生成它。因此所有整数解由下式给出
$$ x + y\theta + z\theta^2 = (1 + \theta^2)\varepsilon^k, \qquad k \in \mathbb{Z} . $$
当$m = 7$时无解。模$7$的立方是$0, 1, -1$，所以$x^3 - 2$模$7$没有根。于是$7$是惰性的，不存在范数为$7$的理想。
:::

如果固定三个未知数中的一个，例如$z = 0$，问题就变了。这时我们问：哪些幂在$\theta^2$处的系数是$0$？这是@ex:unth-ranks第4部分的难点。

像$\mathbb{Z}[\sqrt5]$这样比$\mathcal{O}_K$小的环呢？设$R$是$K$的一个序，$f = [\mathcal{O}_K : R]$。则$f\mathcal{O}_K \subseteq R$。若单位$u$模$f\mathcal{O}_K$等于$1$，则$u$和$u^{-1}$都在$R$中。这些单位是从$\mathcal{O}_K^{\times}$到有限群$(\mathcal{O}_K/f\mathcal{O}_K)^{\times}$的同态的核。所以$R^{\times}$在$\mathcal{O}_K^{\times}$中有有限指数，并且有相同的秩$r$。每个类$\alpha E_1$是有限多个集合$\beta(E_1 \cap R)$的并，每个这样的集合或者包含在$R$中，或者在$R$中没有元素。所以$R$中的解也组成有限多个类，这次用的是$R$中范数为$1$的单位。这包含了T1中$x^2 - dy^2 = m$的类数有限性，对每个不是平方数的正数$d$都成立。

::: check chk:unth-norm-equations
1. 用类描述所有$\alpha \in \mathbb{Z}[i]$；其中$\operatorname{N}(\alpha) = 5$。求$E_1$。
2. $x^2 - 3y^2 = -1$在整数范围内有解吗？这对$x^2 - 3y^2 = 1$和$x^2 - 3y^2 = -1$的类说明了什么？
3. 求满足$\varphi^k \in \mathbb{Z}[\sqrt5]$、并且$\varphi = (1 + \sqrt5)/2$时最小的$k \geq 1$。
:::
