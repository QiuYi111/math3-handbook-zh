---
title: 哪些素数发生分歧
---

在我们的例子中，很少有素数分歧：$2$和$5$在$\mathbb{Q}(\sqrt{-5})$中，$2$和$3$在$\mathbb{Q}(\sqrt[3]{2})$中，以及$5$在$\mathbb{Q}(\zeta_5)$中。这些域的判别式分别是$-20$、$-108$和$125$。在本节中，我们证明分歧的素数就是判别式的因数。原因在于，$d_K$模$p$就是有限环$\mathcal{O}_K/p\mathcal{O}_K$的判别式，而这个环能判断某个素因子是否重复。

## 模素数的迹形式

设$\omega_1, \dots, \omega_n$为$K$的一个整数基，且设$V = \mathcal{O}_K/p\mathcal{O}_K$。类$\bar\omega_i$是$V$在$\mathbb{F}_p$上的一个基。对于$x \in V$，设$\operatorname{Tr}_V(x)$为线性映射$y \mapsto xy$在$V$上的迹。若$\alpha \in \mathcal{O}_K$属于类$x$，则乘以$x$的矩阵是乘以$\alpha$的矩阵的约化。因此$\operatorname{Tr}_V(x)$是$\operatorname{Tr}(\alpha)$模$p$的类，且
$$ d_K \equiv \det\bigl(\operatorname{Tr}_V(\bar\omega_i\bar\omega_j)\bigr) \pmod p . $$ {#eq:ramk-disc-mod-p}
右边不等于$0$当且仅当双线性型$(x, y) \mapsto \operatorname{Tr}_V(xy)$在$V$上是非退化的，也就是说，不存在$x \neq 0$使得对所有$y$都有$\operatorname{Tr}_V(xy) = 0$。

::: theorem thm:ramk-discriminant (戴德金判别定理)
一个素数$p$在$K$中分歧，当且仅当$p$整除$d_K$。因此，在$K$中只有有限多个素数是分歧的。
:::

::: proof
设 $p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_g^{e_g}$。

首先假设某个$e_i$至少为$2$。那么理想$\mathfrak{p}_1 \cdots \mathfrak{p}_g$严格大于$p\mathcal{O}_K$。因此存在$x \neq 0$属于$V$，它是$\mathfrak{p}_1 \cdots \mathfrak{p}_g$中某个元素的类。取$m = \max e_i$，得到$x^m = 0$。对每个$y \in V$也有$(xy)^m = 0$，所以乘以$xy$是幂零映射，其迹为$0$。因此该形式是退化的，且$p \mid d_K$。

现在设所有$e_i$都等于$1$。由中国剩余定理，$V$是各域$V_i = \mathcal{O}_K/\mathfrak{p}_i$的乘积。乘以$x = (x_1, \dots, x_g)$在每个因子上分别作用，所以
$$ \operatorname{Tr}_V(x) = \sum_{i=1}^{g} \operatorname{Tr}_{V_i/\mathbb{F}_p}(x_i) . $$ {#eq:ramk-trace-sum}
在由$V$的各个基组成的基中，该形式的矩阵沿对角线分块，每块对应一个$V_i$。有限域$\mathbb{F}_p$的有限扩张是可分的，所以每个块的行列式都不为$0$（A7，@lem:intx-trace-form）。因此该形式非退化，且$p$不整除$d_K$。最后一句话成立是因为$d_K \neq 0$。
:::

::: lean thm:ramk-discriminant
:::

::: example ex:ramk-ramified (阅读判别式)
- 戴德金立方域有$d_K = -503$，且$503$是素数。因此$503$是它唯一的分歧素数。多项式$x^3 - x^2 - 2x - 8$的判别式是$-2012$，其因子$2$不分歧。$a$的指数与$503$互素，模$503$时多项式为$(x - 354)^2(x - 299)$。所以在$503$之上有两个素理想，一个$e = 2$，一个$e = 1$，两者都有$f = 1$。
- 在$\mathbb{Q}(\zeta_p)$中，对奇素数$p$，由@eq:nrmd-cyclotomic知判别式为$\pm p^{p-2}$。所以$p$是唯一的分歧素数。至于$p = 5$，模$p$时$\Phi_p(x) \equiv (x - 1)^{p-1}$，所以$p$完全分歧。数$(1 - \zeta_p^i)/(1 - \zeta_p)$是$1 \leq i < p$中的单位（比较@exr:nrmd-one-minus-zeta），且$p = \Phi_p(1)$是这些$1 - \zeta_p^i$的乘积。所以$(p) = (1 - \zeta_p)^{p-1}$。
- 对平方自由的$d$，$\mathbb{Q}(\sqrt d)$的分歧素数是$d$的因子；当$d \equiv 3 \pmod 4$时还包括$2$。这与@prop:ramk-quadratic一致。
:::

通常我们不知道$d_K$，只知道生成元$a$的多项式$f(x)$。由@thm:nrmd-index可知：$\operatorname{disc} f = [\mathcal{O}_K : \mathbb{Z}[a]]^2\, d_K$。所以不整除$\operatorname{disc} f$的素数不分歧，也不整除指数。恰好整除$\operatorname{disc} f$一次的素数分歧。只有其平方整除$\operatorname{disc} f$的素数需要进一步研究。

除了$\mathbb{Q}$之外，还有没有别的域，其中没有素数分歧？根据定理，这等价于问是否存在$d_K = \pm 1$的域。第五章用数的几何证明了这样的域不存在。在更大的基域上，这样的扩张是存在的：$\mathbb{Q}(\sqrt{-5}, i)$是$\mathbb{Q}(\sqrt{-5})$的$2$次扩张，其中每个素数都不分歧（@exr:ramk-unramified）。下一节中扩张的差会立刻说明这一点。

::: check chk:ramk-discriminant
1. 以$x^3 - x - 1$的根生成的域，其判别式为$-23$。哪些素数分歧？把多项式模$23$分解，并对$23$上方的每个素数给出$e$和$f$。
2. 多项式$x^4 - x - 1$的判别式为$-283$。在以它的根生成的域中，哪些素数分歧？
3. 哪些素数在$\mathbb{Q}(\sqrt{21})$中分歧，哪些在$\mathbb{Q}(\sqrt{15})$中分歧？
:::
