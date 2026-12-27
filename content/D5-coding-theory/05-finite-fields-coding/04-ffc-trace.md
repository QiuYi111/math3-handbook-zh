---
title: 迹
---

迹把一个$\mathbb{F}_{q^m}$中的元素降到$\mathbb{F}_q$中。借助它，字节上的码就可以变成比特上的码。本节中$F = \mathbb{F}_{q^m}$。

## 小域中的值

$a \in F$中元素$\operatorname{Tr}(a)$是线性映射$x \mapsto ax$在$F$上关于$\mathbb{F}_q$的迹。$F$关于$\mathbb{F}_q$的自同构是$a \mapsto a^q$的幂（@thm:ffld-galois-cyclic）。因此@prop:kumm-norm-product给出
$$ \operatorname{Tr}(a) = a + a^q + a^{q^2} + \dots + a^{q^{m-1}} . $$ {#eq:ffc-trace}

::: proposition prop:ffc-trace-onto (迹是线性的且是满射的。)
迹映射$\operatorname{Tr} \colon F \to \mathbb{F}_q$是$\mathbb{F}_q$-线性的，并且$\mathbb{F}_q$中的每个值都恰好被取到$q^{m-1}$次。对每个$a$，都有$\operatorname{Tr}(a^q) = \operatorname{Tr}(a)$。
:::

::: proof
迹映射是线性的，从$a$到乘以$a$的映射也是线性的。因为$a^{q^m} = a$，把$a$换成$a^q$只会重排@eq:ffc-trace中的各项。这个和是关于$a$的$q^{m-1} < q^m$次多项式，所以不会在每个$a$处都为 0。到一维空间的非零线性映射是满射。它的核的维数是$m - 1$，每个值都在核的一个陪集上取到。
:::

::: lean prop:ffc-trace-onto
:::

元素 1 的迹不一定是非零的。在$\mathbb{F}_q$中有$\operatorname{Tr}(1) = m$；当特征整除$m$时，它等于 0，例如$\mathbb{F}_{16}$在$\mathbb{F}_2$上时（@fig:ffc-trace）。

::: figure fig:ffc-trace {fig=d5-ffc-trace width=0.75}
从$\mathbb{F}_{16}$到$\mathbb{F}_2$的迹：$\alpha^k$是@ex:ffld-f16中的元素，0 位于正中心。实心点的迹为 1。它们是$\alpha^3$和$\alpha^7$的共轭元。
:::

## 每一个线性泛函都是一个迹。

::: theorem thm:ffc-trace-functionals (泛函与迹)
对于每一个$\mathbb{F}_q$-线性映射$\lambda \colon F \to \mathbb{F}_q$，都存在唯一的$a \in F$，使得$\lambda(x) = \operatorname{Tr}(ax)$对所有$x \in F$成立。
:::

::: proof
对于$a \in F$设$\lambda_a(x) = \operatorname{Tr}(ax)$。映射$a \mapsto \lambda_a$从$F$到其在$\mathbb{F}_q$上的对偶空间，且是线性的。若$a \ne 0$，则$ax$遍历整个$F$，因此由@prop:ffc-trace-onto可知存在某个$\lambda_a(x)$不为0。所以该映射是一一对应的。两个空间的维数均为$m$，因此它是双射。
:::

::: lean thm:ffc-trace-functionals
:::

::: definition def:ffc-trace-dual (迹对偶基)
设$\beta_1, \dots, \beta_m$是$F$关于$\mathbb{F}_q$的一组基。它的**迹对偶基**是一组元素$\gamma_1, \dots, \gamma_m$属于$F$，其中$\operatorname{Tr}(\gamma_i \beta_j)$在$i = j$上取值为1，在$i \ne j$上取值为0。
:::

::: lean def:ffc-trace-dual
:::

::: proposition prop:ffc-trace-dual (迹对偶基存在且唯一)
$F$关于$\mathbb{F}_q$的每一组基$\beta_1, \dots, \beta_m$，都恰好有一组迹对偶基$\gamma_1, \dots, \gamma_m$。它是$F$关于$\mathbb{F}_q$的一组基，并且对所有$x \in F$
$$ x = \operatorname{Tr}(\gamma_1 x)\, \beta_1 + \dots + \operatorname{Tr}(\gamma_m x)\, \beta_m . $$ {#eq:ffc-trace-coordinates}
:::

::: proof
这个条件说明线性泛函$x \mapsto \operatorname{Tr}(\gamma_i x)$在$\beta_i$处取值为 1，在其余的$\beta_j$处取值为 0。这样的泛函只有一个，就是对偶空间中对偶基的第$i$个元素（@thm:dual-basis）。由@thm:ffc-trace-functionals，它恰好来自一个$\gamma_i$。双射$a \mapsto \lambda_a$是线性的，所以这些$\gamma_i$构成一组基。第$i$个对偶基元素在$x$处的取值是$x$的第$i$个坐标，即@eq:ffc-trace-coordinates。
:::

::: lean prop:ffc-trace-dual
:::

::: example ex:ffc-dual-f4 (四元域的迹对偶基)
设$\mathbb{F}_4 = \{0, 1, \alpha, \alpha^2\}$，其中$\alpha^2 = \alpha + 1$，都在$\mathbb{F}_2$上。则 1 的迹为 0，$\alpha$和$\alpha^2$的迹为 1。$1, \alpha$的迹对偶基是$\alpha^2, 1$。基$\alpha, \alpha^2$是它自身的迹对偶基，因为$\alpha \cdot \alpha^2 = 1$的迹为 0，而$\alpha^2$和$\alpha^4 = \alpha$的迹为 1。
:::

第七章使用@thm:ffc-trace-functionals证明关于较小域上码的德勒萨特定理。

::: check chk:ffc-trace
1. $\mathbb{F}_{256}$中有多少个元素在$\mathbb{F}_2$上的迹为 1？在$\mathbb{F}_{16}$上的迹为 1 的又有多少个？
2. 对于哪些$a$，$\operatorname{Tr}(ax) = 0$对所有$x$成立？
3. 从$\mathbb{F}_9$到$\mathbb{F}_3$，$1$与$i$的迹是什么，其中$i^2 = -1$？
:::
