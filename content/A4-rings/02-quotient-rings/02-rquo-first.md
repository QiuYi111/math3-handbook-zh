---
title: 第一个同构定理
---

商环由等价类定义，而等价类很难想象。第一个同态定理指出，一个我们已知的环可以通过一个同态的核来构造。该工具是核为理想的一个同态。

## 从商空间出发的映射

::: proposition prop:rquo-universal (从商环出发的映射)
设$I$是$R$的理想，设$\varphi : R \to S$是环同态且满足$I \subseteq \ker \varphi$。则存在唯一的环同态$\bar\varphi : R/I \to S$，使得对所有$a$∈$R$都有$\bar\varphi(a + I) = \varphi(a)$。
:::

::: proof
由@prop:hom-universal应用于加法群，规则$\bar\varphi(a + I) = \varphi(a)$给出一个良定义的群同态。简言之，若$a + I = b + I$，则$a - b \in I \subseteq \ker\varphi$，因此$\varphi(a) = \varphi(b)$。映射$\bar\varphi$也保持乘积和该结构：
$$ \bar\varphi(\bar a \bar b) = \bar\varphi(\overline{ab}) = \varphi(ab) = \varphi(a)\varphi(b) = \bar\varphi(\bar a)\bar\varphi(\bar b), \qquad \bar\varphi(\bar 1) = \varphi(1) = 1 . $$
该规则在每一类上确定了$\bar\varphi$的值，因此$\bar\varphi$是唯一的这样的映射。
:::

::: lean prop:rquo-universal
:::

用文字表述：一个使$I$为零的同态会通过$R/I$。方程$\bar\varphi \circ \pi = \varphi$是一个映射三角，而@fig:rquo-first-iso将其画出。

## 定理

::: theorem thm:rquo-first-isomorphism (环的第一同构定理)
设$\varphi : R \to S$是一个环同态。则$\ker\varphi$是$R$的理想，像$\varphi(R)$是$S$的子环，且映射
$$ \bar\varphi : R/\ker\varphi \to \varphi(R), \qquad \bar\varphi(a + \ker\varphi) = \varphi(a), $$
是一个环同构。
:::

::: proof
核是一个理想由@thm:rng-kernel-ideal。像包含$\varphi(1) = 1$，且在差与乘积下封闭，因为$\varphi(a) - \varphi(b) = \varphi(a - b)$和$\varphi(a)\varphi(b) = \varphi(ab)$。所以它是一个子环由@prop:rng-subring-test。由@prop:rquo-universal与$I = \ker\varphi$，映射$\bar\varphi$是环同态，并且是满射到$\varphi(R)$。它是单射，因为$\bar\varphi(a + \ker\varphi) = 0$意味着$a \in \ker\varphi$，即$a + \ker\varphi$是零类。一个双射的环同态是环同构。
:::

::: lean thm:rquo-first-isomorphism
:::

这是加法群的@thm:hom-first-isomorphism，多了一行关于乘积的内容。要识别一个商群$R/I$，需找到从$R$到某个已知环的同态$\varphi$，找出其像，再证明其核恰好是$I$。包含映射$I \subseteq \ker\varphi$通常用于检验$I$的生成元。另一个包含关系需要证明，而带余除法常常可以提供这个证明。

::: figure fig:rquo-first-iso {fig=a4-rquo-first-iso width=0.95}
左：@thm:rquo-first-isomorphism的三角形。从$R$到$S$的映射$\varphi$等于商映射$\pi$后接同构映射$\bar\varphi$到像集。右：在$i$处的求值情形，中间为$\mathbb{R}[x]/(x^2 + 1)$，右侧为$\mathbb{C}$。
:::

## 复数

::: example ex:rquo-complex (复数作为商域)
设$\varphi : \mathbb{R}[x] \to \mathbb{C}$为在$i$、$\varphi(f) = f(i)$处的取值。它是环同态，因为多项式的和与积按照其值的和与积的相同规则进行计算。

图像包含全部的$\mathbb{C}$，因为$\varphi(a + bx) = a + bi$。

核包含$x^2 + 1$，因为$i^2 + 1 = 0$，所以它包含理想$(x^2 + 1)$。反过来，设$f(i) = 0$。做带余除法：$f = q(x^2 + 1) + a + bx$，其中$a$和$b$是实数。于是$0 = f(i) = q(i) \cdot 0 + a + bi$，所以$a = b = 0$，而且$f$是$x^2 + 1$的倍数。因此$\ker\varphi = (x^2 + 1)$，并且
$$ \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}, \qquad a + b\alpha \mapsto a + bi . $$
:::

这就解释了@ex:rquo-reals-mod-x2的乘积。复数是一类实系数多项式，而$i$是$x$所在的类。@fig:rquo-complex比较了这两边。商是从$\mathbb{R}$构造$\mathbb{C}$最简洁的方法：它既不需要几何，也不需要预先给出$-1$的平方根。@sec:rquo-adjoin用同样的想法构造任意不可约多项式的一个根。

::: figure fig:rquo-complex {fig=a4-rquo-complex width=0.95}
左图：在点$(a, b)$处画出$\mathbb{R}[x]$模$x^2 + 1$的各个类$a + b\alpha$，并标出一个类$p$以及乘积$\alpha p$。右图：与之对应的复数$a + bi$。在两幅图中，乘以$\alpha$或$i$，都相当于旋转四分之一圈。
:::

## 更多例子

::: example ex:rquo-evaluation (某点处的取值)
设$F$是域，$a \in F$。取值映射$f \mapsto f(a)$是从$F[x]$到$F$的满同态，因为常数$c$映到$c$。用$x - a$做带余除法得$f = q \cdot (x - a) + f(a)$，所以$f(a) = 0$当且仅当$x - a$整除$f$。因此核是理想$(x - a)$，并且
$$ F[x]/(x - a) \cong F . $$
:::

::: example ex:rquo-integer-adjoin (环 $\mathbb{Z}[i]$ 和 $\mathbb{Z}[\sqrt 2]$)
在$\sqrt 2$处取值把$\mathbb{Z}[x]$映到$\mathbb{R}$中，像是$\mathbb{Z}[\sqrt 2] = \{a + b\sqrt 2 : a, b \in \mathbb{Z}\}$。核包含$x^2 - 2$。由于$x^2 - 2$是首一的，可以在$\mathbb{Z}$上做带余除法：$f = q \cdot (x^2 - 2) + a + bx$，其中$a$和$b$是整数。若$f(\sqrt 2) = 0$，则$a + b\sqrt 2 = 0$。因为$\sqrt 2$是无理数，所以$b = 0$，进而$a = 0$。因此
$$ \mathbb{Z}[x]/(x^2 - 2) \cong \mathbb{Z}[\sqrt 2] . $$
在$i$处取值的同样论证给出$\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$，因为$a + bi = 0$迫使$a = b = 0$。
:::

::: example ex:rquo-gaussian-z5 (模$2 + i$的高斯整数)
定义$\varphi : \mathbb{Z}[i] \to \mathbb{Z}/5$为$\varphi(a + bi) = \overline{a + 3b}$。在$\mathbb{Z}/5$中，有$\bar 3^2 = \bar 9 = -\bar 1$，所以$\bar 3$起$i$的作用。这个映射保持加法；对乘积，有
$$ \varphi\bigl((a + bi)(c + di)\bigr) = \overline{ac - bd + 3(ad + bc)}, \qquad \varphi(a + bi)\varphi(c + di) = \overline{ac + 3(ad + bc) + 9bd} . $$
两者相等，因为$9bd \equiv -bd \pmod 5$。这个映射是满射，因为$\varphi(a) = \bar a$。

核包含$2 + i$，因为$2 + 3 = 5$。反之，设$a + 3b \equiv 0 \pmod 5$。则$a - 2b$也是5的倍数，设为$5k$。现在
$$ a + bi = b(2 + i) + (a - 2b) = b(2 + i) + (2 + i)(2 - i)k , $$
因为 $(2 + i)(2 - i) = 5$。所以 $a + bi \in (2 + i)$，核是 $(2 + i)$，且
$$ \mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5 . $$
这是@fig:rquo-opening中五种颜色的环。$a + bi$所在的类就是$a + 3b$模5所在的类，也是$a - 2b$所在的类。
:::

每个环$R$都恰好有一个从$\mathbb{Z}$出发的同态，即$k \mapsto k \cdot 1$。由@thm:rng-ideals-of-z，它的核是某个$n \geq 0$对应的$n\mathbb{Z}$。因此，它的像（$R$的最小子环）同构于$\mathbb{Z}/n$或$\mathbb{Z}$。数$n$叫做$R$的特征。

::: pitfall pit:rquo-image-not-target (是像，不是陪域)
该定理把$R/\ker\varphi$与$\varphi$的像对应起来，而不是与$S$对应。在$i$处取值把$\mathbb{Z}[x]$映入$\mathbb{C}$，核是$(x^2 + 1)$，但商环是$\mathbb{Z}[i]$，不是$\mathbb{C}$。
:::

::: check chk:rquo-first
1. 用在$0$处取值来判定$\mathbb{Q}[x]/(x)$。
2. $a + bi \mapsto \overline{a + 2b}$是从$\mathbb{Z}[i]$到$\mathbb{Z}/5$的环同态吗？它的核是什么？
3. 设$\varphi : \mathbb{R}[x] \to \mathbb{R} \times \mathbb{R}$，$\varphi(f) = (f(0), f(1))$。写出核中一个次数为2的元素。
:::
