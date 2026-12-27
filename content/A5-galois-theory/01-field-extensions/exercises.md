---
title: 练习
---

::: exercise exr:fext-sqrt5-i {level=1}
求$[\mathbb{Q}(\sqrt 5, i) : \mathbb{Q}]$，并求$\mathbb{Q}(\sqrt 5, i)$关于$\mathbb{Q}$的一组基。列出三个次数为 2 的中间域。
:::

::: exercise exr:fext-minpoly-1-sqrt3 {level=1}
求$1 + \sqrt 3$和$(1 + \sqrt 3)/2$关于$\mathbb{Q}$的最小多项式。$1 + \sqrt 3$关于$\mathbb{Q}(\sqrt 3)$的最小多项式是什么？
:::

::: exercise exr:fext-inverse-2-sqrt3 {level=1}
把$1/(2 + \sqrt 3)$和$1/(1 - 2\sqrt 3)$写成$a + b\sqrt 3$的形式，其中$a$和$b$是有理数。用@ex:fext-norms的范数检验这两个答案。
:::

::: exercise exr:fext-sqrt6-sqrt3 {level=1}
证明$\sqrt 2 \notin \mathbb{Q}(\sqrt 6)$和$\sqrt 2 \notin \mathbb{Q}(\sqrt 3)$。推导出@fig:fext-sqrt2-sqrt3-lattice中的三个域$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(\sqrt 3)$和$\mathbb{Q}(\sqrt 6)$互不相同。
:::

::: exercise exr:fext-pi-ring {level=1}
设$\pi$超越$\mathbb{Q}$，正如林德曼所证明的那样。证明$1/\pi$不是形如$f(\pi)$的表达式，其中$f \in \mathbb{Q}[x]$。推得$\mathbb{Q}[\pi] \neq \mathbb{Q}(\pi)$。
:::

::: exercise exr:fext-sqrt23-minpoly {level=2}
证明$x^4 - 10x^2 + 1$是$\sqrt 2 + \sqrt 3$关于$\mathbb{Q}$的最小多项式，有两种方法。

1. 使用@prop:fext-sqrt2-sqrt3和@thm:fext-degree-minpoly。
2. 直接证明该多项式没有有理根，且不是两个有理二次多项式的乘积。（提示：由高斯引理可知，这两个二次多项式可取为$\mathbb{Z}[x]$。）

然后证明它在$\mathbb{Q}(\sqrt 2)$上可因式分解，并给出其因式。
:::

::: exercise exr:fext-sqrt2-sqrt3-not-iso {level=2}
证明不存在环同态$\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 3)$。（提示：$\sqrt 2$可以映射到哪里？）因此这两个域不同构，尽管它们关于$\mathbb{Q}$的次数都是 2。
:::

::: exercise exr:fext-cbrt2-sqrt2 {level=2}
证明 $[\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) : \mathbb{Q}] = 6$，并证明 $\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) = \mathbb{Q}(\sqrt[6]{2})$。$\sqrt[6]{2}$的最小多项式是什么？
:::

::: exercise exr:fext-norm-cubic {level=2}
设$\theta = \sqrt[3]{2}$。写出乘以$\beta = a + b\theta + c\theta^2$在基$1, \theta, \theta^2$下的矩阵，并证明
$$ N(\beta) = a^3 + 2b^3 + 4c^3 - 6abc , \qquad \operatorname{Tr}(\beta) = 3a . $$
使用公式验证$N(1 + \theta) = 3$和$N(1 + \theta + \theta^2) = 1$，并用@eq:fext-cbrt-inverse和@prop:fext-norm-multiplicative解释第二个数值。
:::

::: exercise exr:fext-norm-conjugates {level=2}
1. 证明$x^4 - 10x^2 + 1 = \prod (x - (\pm\sqrt 2 \pm \sqrt 3))$，即四个符号选择的乘积。
2. 设$L = K(\alpha)$在$K \subseteq \mathbb{C}$上次数为$n$，设$\alpha_1, \dots, \alpha_n$为$m_\alpha$的复数根（计重数）。证明$N(\alpha) = \alpha_1 \cdots \alpha_n$与$\operatorname{Tr}(\alpha) = \alpha_1 + \dots + \alpha_n$。
3. 由$\mathbb{Q}(\sqrt 2, \sqrt 3)$到$\mathbb{Q}$推得，$1 + \sqrt 2 + \sqrt 3$的范数是四个数$1 \pm \sqrt 2 \pm \sqrt 3$的乘积，且其值为$-8$。
:::

::: exercise exr:fext-sqrt2-cbrt3-minpoly {level=2 compute=true}
设$\gamma = \sqrt 2 + \sqrt[3]{3}$。把幂$\gamma^0, \dots, \gamma^6$在$\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$的基$\sqrt 2^{\,i}\sqrt[3]{3}^{\,j}$（$0 \le i \le 1$，$0 \le j \le 2$）下写出，可以手算，也可以使用程序包`examples/A5/numfield`。解出线性相关关系，并加以验证。
$$ m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 . $$
然后从$m_\gamma$计算$N(\gamma)$和$\operatorname{Tr}(\gamma)$，并用`Norm`和`Trace`进行检验。
:::

::: exercise exr:fext-lean-tower {level=2 lean=true}
在 Mathlib 中，一个扩张$L/K$是两个域及其一个实例`Algebra K L`，其度数$[L : K]$为`Module.finrank K L`。一个塔$F \subseteq K \subseteq L$是由三个这样的实例构成，并具有`IsScalarTower F K L`，塔律是定理`Module.finrank_mul_finrank`。完成证明。

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  sorry
```

这个命题涵盖本章的哪个例子？
:::

::: lean exr:fext-lean-tower
:::

::: exercise exr:fext-simple-structure-direct {level=3}
证明@thm:fext-simple-structure中的部分，不借助商环。设$\alpha$关于$K$是代数的，其最小多项式为$m$，次数为$n$，令$K[\alpha]$为所有满足$f \in K[x]$的$f(\alpha)$的集合。

1. 用除以$m$的方法证明$1, \alpha, \dots, \alpha^{n-1}$张成$K[\alpha]$，并利用$m$的极小性证明它们线性无关。
2. 使用扩展欧几里得算法证明：$K[\alpha]$中的每一个非零元素在$K[\alpha]$中都有逆元。
3. 推导出$K[\alpha] = K(\alpha)$和$[K(\alpha) : K] = n$。
:::

::: exercise exr:fext-sum-module {level=3}
本题给出另一种证明：代数元的和仍是代数元，这是戴德金提出的证明方法。设$\alpha$和$\beta$关于$K$是代数的，次数分别为$d$和$e$，设$V$是$K$上由$de$个乘积$\alpha^i\beta^j$与$0 \le i < d$、$0 \le j < e$张成的向量空间。

1. 证明 $\alpha V \subseteq V$ 和 $\beta V \subseteq V$。
2. 推导可知，乘以$\gamma = \alpha + \beta$是$V$上的一个线性映射，且其特征多项式$\chi$的次数至多为$de$。
3. 利用凯利-哈密顿定理及$1 \in V$，证明$\chi(\gamma) = 0$。
4. 对$\alpha = \sqrt 2$和$\beta = \sqrt 3$进行这一推导，并比较$\chi$与@exr:fext-sqrt23-minpoly。
:::

::: exercise exr:fext-prime-degree {level=3}
设$L/K$是素数次数$p$的扩张。

1. 证明唯一的中间域是$K$和$L$。
2. 证明对每一个$\alpha \in L \setminus K$都成立$L = K(\alpha)$。
3. 证明$x^3 - 2$在任何满足$E \subseteq \mathbb{C}$、且关于$\mathbb{Q}$次数为 2 的域中都没有根。
:::

::: exercise exr:fext-norm-tower {level=3}
设$K \subseteq E \subseteq L$是有限扩张，且$r = [L : E]$，并设$\beta \in E$。

1. 取$e_1, \dots, e_s$为$E$关于$K$的一组基，取$\ell_1, \dots, \ell_r$为$L$关于$E$的一组基。在乘积基$e_i\ell_j$下，$\beta$在$L$上的乘法矩阵是块对角矩阵，由$r$个$\beta$在$E$上的矩阵构成。
2. 推导出$N_{L/K}(\beta) = N_{E/K}(\beta)^r$和$\operatorname{Tr}_{L/K}(\beta) = r\operatorname{Tr}_{E/K}(\beta)$。
3. 检查@pit:fext-norm-depends的三个值。
:::

::: exercise exr:fext-quadratic {level=3}
设$K$是域，且$1 + 1 \neq 0$，并设$L/K$是次数为 2 的扩张。

1. 证明：$L = K(\alpha)$对某些$\alpha$成立，其中$\alpha^2 = d \in K$，而$d$在$K$中不是平方数。（提示：对$m_\beta$关于某些$\beta \notin K$完成平方。）
2. 证明：对非平方元$d$和$d'$，$K(\sqrt d) = K(\sqrt{d'})$成立当且仅当$d/d'$在$K$中是平方数。
3. 在$\mathbb{F}_2$上，证明$\mathbb{F}_4 = \mathbb{F}_2(\alpha)$与$\alpha^2 + \alpha + 1 = 0$不是$\mathbb{F}_2(\sqrt d)$的形式。
:::

::: exercise exr:fext-kronecker {level=4 source=kronecker1887}
克罗内克把不可约多项式$m$的一个根当作$K[x]/(m)$中$x$的类来处理，从不指定这个根是哪个复数。设$L_0 = \mathbb{Q}[x]/(x^3 - 2)$，并设$t$是$x$的类。

1. 证明$t \mapsto \sqrt[3]{2}$、$t \mapsto \omega\sqrt[3]{2}$和$t \mapsto \omega^2\sqrt[3]{2}$定义了三个单射同态$L_0 \to \mathbb{C}$，且它们是唯一的。
2. 推导出这三个域$\mathbb{Q}(\omega^k\sqrt[3]{2})$是同构的，尽管其中只有一个包含在$\mathbb{R}$中。
3. 证明$x^2 + x + 1$在$L_0$中没有根，只用次数来论证。克罗内克到达使$x^3 - 2$有全部根的一个域的方法是：用同样的方式把$x^2 + x + 1$的一个根添加到$L_0$上。证明所得域关于$\mathbb{Q}$的次数是 6。
:::

::: exercise exr:fext-steinitz {level=4 source=steinitz1910}
斯坦尼茨证明了：有限扩张是单扩张，当且仅当它只有有限多个中间域。本题对无限域$K$证明其中一个方向。

1. 设$L = K(\alpha, \beta)$仅有有限多个中间域。考虑域$K(\alpha + c\beta)$对于$c \in K$的情形。证明不同的值$c \neq c'$给出相同的域，并推得$\beta$与$\alpha$均在此域中。因此$L = K(\alpha + c\beta)$。
2. 用归纳法推出：当$L/K$有限且只有有限多个中间域时，$L = K(\theta)$成立。
3. 找出一个$c \in \mathbb{Q}$，使得$\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + c\,\omega)$成立，并用`MinPoly`验证它。
:::
