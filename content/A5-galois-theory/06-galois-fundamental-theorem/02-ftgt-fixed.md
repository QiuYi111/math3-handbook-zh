---
title: 不动域
---

伽罗瓦群把域映到群：位于$K$与$L$之间的域$E$对应固定它的自同构组成的群$\operatorname{Gal}(L/E)$。本节构建反方向的映射，即从自同构组成的群映到它所固定的元素组成的域，并衡量这个域的大小。

## 被固定的元素组成的域

::: definition def:ftgt-fixed-field (固定域)
设$L$为域，$H$为$L$的一组自同构。$H$的**固定域**是
$$ L^H = \{ a \in L : h(a) = a \text{ for every } h \in H \} . $$
:::

::: lean def:ftgt-fixed-field
:::

$L^H$是$L$的一个子域。它包含0和1，如果$h(a) = a$和$h(b) = b$，那么$h(a - b) = a - b$、$h(ab) = ab$和$h(a^{-1}) = a^{-1}$对$a \neq 0$成立。如果$H \subseteq \operatorname{Gal}(L/K)$，则$K \subseteq L^H$，因此$L^H$是$L/K$的一个中间域。一个集合的不变域等于它生成的子群的不变域，所以我们可取$H$为一个子群。

固定元素与群作用的不动点是同一个概念（A3，@def:act-fixed-points）。群$H$作用在集合$L$上，而$L^H$是被$H$中所有元素固定的点组成的集合。新的一点是，这个不动点集合是一个域。

现在，在$G = \operatorname{Gal}(L/K)$的子群$H$与$L/K$的中间域$E$之间有两个映射：
$$ H \longmapsto L^H, \qquad E \longmapsto \operatorname{Gal}(L/E) . $$
两者都反转包含关系：较大的群固定的元素较少，较大的域被较少的自同构固定。一去一回得到
$$ H \subseteq \operatorname{Gal}(L/L^H), \qquad E \subseteq L^{\operatorname{Gal}(L/E)} , $$
因为每个$h \in H$都固定$L^H$，且$E$中每个元素都被$\operatorname{Gal}(L/E)$固定。基本定理说，当$L/K$是伽罗瓦扩张时，两个包含关系都是等式。第一个是下面的阿廷定理。第二个需要扩张是正规且可分的，由@sec:ftgt-galois证明。

## 两个简单例子

::: example ex:ftgt-fixed-sqrt (在 Q(√2, √3) 中的不变域)
设$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$，其中$\sigma \colon \sqrt 2 \mapsto -\sqrt 2$，$\tau \colon \sqrt 3 \mapsto -\sqrt 3$，如@ex:ftgt-four-groups所示。$L$中每个元素都是$a = c_0 + c_1\sqrt 2 + c_2\sqrt 3 + c_3\sqrt 6$，其中$c_i \in \mathbb{Q}$，且
$$ \sigma(a) = c_0 - c_1\sqrt 2 + c_2\sqrt 3 - c_3\sqrt 6 . $$
因此当且仅当$c_1 = c_3 = 0$时$\sigma(a) = a$，且$L^{\langle\sigma\rangle} = \mathbb{Q}(\sqrt 3)$。同理$L^{\langle\tau\rangle} = \mathbb{Q}(\sqrt 2)$，$L^{\langle\sigma\tau\rangle} = \mathbb{Q}(\sqrt 6)$。整个群只固定$c_0$，所以$L^{V_4} = \mathbb{Q}$。
:::

域较大时，坐标更难写出。被某个子群固定的元素可以不写坐标，只用轨道求和来构造。

::: example ex:ftgt-period (在 Q(ζ₇) 中对轨道求和)
设$\zeta = e^{2\pi i/7}$，$H = \langle\sigma_2\rangle$，其中$\sigma_2(\zeta) = \zeta^2$，如@ex:ftgt-zeta7所示。2 mod 7 的幂依次是$2, 4, 1$，所以$H = \{1, \sigma_2, \sigma_4\}$的阶为3。它移动$\zeta \mapsto \zeta^2 \mapsto \zeta^4 \mapsto \zeta$（@fig:ftgt-fixed-field）。和
$$ \eta = \zeta + \zeta^2 + \zeta^4 $$
由$\sigma_2$固定，因为$\sigma_2$使其三个项发生循环。所以$\eta \in L^H$。其余三个根给出$\eta' = \zeta^3 + \zeta^5 + \zeta^6$。然后$\eta + \eta' = -1$，即所有六个非平凡根的和。展开得$\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$，因此$\eta$和$\eta'$是$x^2 + x + 2$的根，且
$$ \eta = \frac{-1 + \sqrt{-7}}{2} . $$
所以$\mathbb{Q}(\sqrt{-7}) \subseteq L^H$。高斯把像$\eta$这样的和称为周期。
:::

::: figure fig:ftgt-fixed-field {fig=a5-ftgt-fixed-field width=0.55}
单位圆上的七次单位根。自同构$\sigma_2 \colon \zeta \mapsto \zeta^2$移动$\zeta \to \zeta^2 \to \zeta^4 \to \zeta$（箭头）。这个轨道的和$\eta$被$\sigma_2$固定。它位于点$(-1 + i\sqrt 7)/2$，而其他三个根的和是它的复共轭$\eta'$。
:::

$L^H$比$\mathbb{Q}(\sqrt{-7})$大吗？它在$\mathbb{Q}$上的次数还不知道。阿廷定理给出：由$[L : L^H] = \lvert H\rvert = 3$得$[L^H : \mathbb{Q}] = 2$，从而$L^H = \mathbb{Q}(\sqrt{-7})$。

## 戴德金定理

阿廷定理的证明使用了$L$上的线性代数，它从一个关于群到域的映射的命题开始。

::: definition def:ftgt-character (特征)
设$G$是群，$L$是域。群$G$到$L$的**特征**是到$L$的乘法群$\chi \colon G \to L^\times$的群同态。
:::

::: lean def:ftgt-character
:::

每个域同态$\sigma \colon L \to M$都限制为特征$L^\times \to M^\times$，因为对$a \neq 0$有$\sigma(ab) = \sigma(a)\sigma(b)$和$\sigma(a) \neq 0$。取值在$L$中的特征作为函数$G \to L$，可以彼此相加，也可以乘以$L$中的元素。特征之间的关系是一个方程$c_1\chi_1 + \dots + c_n\chi_n = 0$，其中$c_i \in L$，即对每个$g \in G$都有$\sum c_i\chi_i(g) = 0$。下一个定理，即**特征的独立性**，说明除了平凡关系外没有别的关系。

::: theorem thm:ftgt-dedekind (戴德金关于特征独立性的定理)
设$\chi_1, \dots, \chi_n$是群$G$到域$L$的互不相同的特征。若$c_1, \dots, c_n \in L$且
$$ c_1\chi_1(g) + \dots + c_n\chi_n(g) = 0 \quad \text{for every } g \in G , $$
然后 $c_1 = \dots = c_n = 0$。
:::

::: proof
假设不成立，选取一个非零系数最少的关系。去掉系数为0的项并重新编号，使得$c_1, \dots, c_m$的所有项均为非零。则$m \geq 2$，因为$c_1\chi_1(g) = 0$导致$c_1 = 0$，正如$\chi_1(g) \neq 0$。

由于$\chi_1 \neq \chi_m$，存在$h \in G$满足$\chi_1(h) \neq \chi_m(h)$。将关系应用于$hg$，并使用$\chi_i(hg) = \chi_i(h)\chi_i(g)$：
$$ \sum_{i=1}^m c_i\chi_i(h)\chi_i(g) = 0 \quad \text{for every } g . $$
将原关系式乘以$\chi_m(h)$并相减：
$$ \sum_{i=1}^{m-1} c_i\bigl(\chi_i(h) - \chi_m(h)\bigr)\chi_i(g) = 0 \quad \text{for every } g . $$
$i = m$项已消失，$\chi_1$的系数是$c_1(\chi_1(h) - \chi_m(h)) \neq 0$。这是一个非平凡关系，其非零项少于$m$个，矛盾。
:::

::: lean thm:ftgt-dedekind
:::

对于自同构而言，该定理说明如下：若$\sigma_1, \dots, \sigma_n$是$L$的不同自同构，且对每一个$a \in L$都有$\sum c_i\sigma_i(a) = 0$，则每一个$c_i$都等于0。将该定理应用于$G = L^\times$。情形$a = 0$并无新内容。

::: example ex:ftgt-dedekind-matrix (一个基上的四个自同构)
对于$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$，以$1, \sqrt 2, \sqrt 3, \sqrt 6$为基，写出四个自同构$1, \sigma, \tau, \sigma\tau$。取值矩阵$\chi(w)$的各行为
$$ (1, \sqrt 2, \sqrt 3, \sqrt 6), \quad (1, -\sqrt 2, \sqrt 3, -\sqrt 6), \quad (1, \sqrt 2, -\sqrt 3, -\sqrt 6), \quad (1, -\sqrt 2, -\sqrt 3, \sqrt 6) . $$
从最后三列中提出因子$\sqrt 2$、$\sqrt 3$和$\sqrt 6$。剩下的矩阵由符号组成，四行两两正交，每行长度都是 2，行列式为 16。因此，取值矩阵的行列式是$16\sqrt 2\sqrt 3\sqrt 6 = 96 \neq 0$。若存在关系$\sum c_i\sigma_i = 0$，且$c \neq 0$，则各行线性相关。所以在这里，狄德金定理就是说：这个矩阵可逆。
:::

## 阿廷定理

::: theorem thm:ftgt-artin (阿廷定理)
设$H$是域$L$的一个有限自同构群，且$F = L^H$。则

1. $[L : F] = \lvert H\rvert$;
2. $\operatorname{Gal}(L/F) = H$.
:::

::: proof
设$H = \{\sigma_1, \dots, \sigma_n\}$，其中$\sigma_1 = 1$。

首先，证明$[L : F] \geq n$。假设$L$在$F$上以$w_1, \dots, w_m$为基，且$m < n$。这$m$个线性方程
$$ \sum_{i=1}^n \sigma_i(w_j)\,x_i = 0, \qquad j = 1, \dots, m , $$
含有$n$个未知量$x_i$，有一个解$x \in L^n$满足$x \neq 0$。对每个$a \in L$，都有$a = \sum_j b_jw_j$，其中$b_j \in F$，且$\sigma_i(b_j) = b_j$。所以
$$ \sum_i x_i\sigma_i(a) = \sum_j b_j \sum_i x_i\sigma_i(w_j) = 0 $$
对每个$a \in L$都成立。这是$\sigma_i$之间的一个非平凡关系，而@thm:ftgt-dedekind排除了这种情形。

接下来，$[L : F] \leq n$。设$w_1, \dots, w_{n+1} \in L$；我们证明它们在$F$上线性相关。$n$个方程
$$ \sum_{j=1}^{n+1} \sigma_i(w_j)\,x_j = 0, \qquad i = 1, \dots, n , $$
有$n + 1$个未知量，在$L^{n+1}$中有解$x \neq 0$（@fig:ftgt-artin）。选一个非零分量最少的解。重新编号使$x_1 \neq 0$，再除以$x_1$，使$x_1 = 1$。

设 $\tau \in H$。将 $\tau$ 应用于第 $i$ 行的方程得 $\sum_j \tau\sigma_i(w_j)\tau(x_j) = 0$。当 $i$ 遍历 $1, \dots, n$ 时，乘积 $\tau\sigma_i$ 每个都恰好遍历一次 $H$。因此 $\tau(x) = (\tau(x_1), \dots, \tau(x_{n+1}))$ 也是一个解，$x - \tau(x)$ 也是。它的第一个分量是 $1 - \tau(1) = 0$，且在 $x$ 为 0 处均为 0。因此它比 $x$ 的非零分量更少，而由 $x$ 的选择可知它为 0。所以对每一个 $j$ 和每一个 $\tau \in H$，都有 $\tau(x_j) = x_j$，即 $x_j \in F$。

现在看带有$\sigma_1 = 1$的行：$\sum_j w_jx_j = 0$，包含$x_j \in F$和$x_1 = 1$。所以$w_1, \dots, w_{n+1}$在$F$上是相关的。因此$[L : F] \le n$，第一部分得证。

第二部分中，$H$的每一个元素都固定$F$，所以$H \subseteq \operatorname{Gal}(L/F)$。由@prop:sepn-aut-equality得$\lvert\operatorname{Gal}(L/F)\rvert \le [L : F] = n = \lvert H\rvert$。因此这两个群相等。
:::

::: lean thm:ftgt-artin
:::

::: figure fig:ftgt-artin {fig=a5-ftgt-artin width=0.8}
后半部分证明中的线性方程组，关于$n = 3$。第$i$行包含值$\sigma_i(w_1), \dots, \sigma_i(w_4)$。三个方程、四个未知数的方程组总是有解$x \neq 0$，且最短的此类解其分量位于固定域中。
:::

该定理无需指定基域：任意域的有限自同构群均可适用。基域由此群得出为$L^H$。这与第二章相反，第二章我们从$K$和$f$出发，求得群。

::: example ex:ftgt-fixed-kappa (一个对换的不变域)
在$L = \mathbb{Q}(\theta, \omega)$中结合$\theta = \sqrt[3]{2}$，复共轭$\kappa$固定$\theta$，因此$\mathbb{Q}(\theta) \subseteq L^{\langle\kappa\rangle}$。由@thm:ftgt-artin，$[L : L^{\langle\kappa\rangle}] = 2$，所以$[L^{\langle\kappa\rangle} : \mathbb{Q}] = 3 = [\mathbb{Q}(\theta) : \mathbb{Q}]$。故得$L^{\langle\kappa\rangle} = \mathbb{Q}(\theta)$。相同的计数完成@ex:ftgt-period：$L^{\langle\sigma_2\rangle} = \mathbb{Q}(\sqrt{-7})$。
:::

例中的模式是应采用的。找出一些被$H$固定的元素，计算它们所生成的域的次数，并与$[L : K]/\lvert H\rvert$比较。若次数一致，则已找到该固定域。

::: check chk:ftgt-fixed
1. 由坐标直接求$\sigma\tau$在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中的不变域，如@ex:ftgt-fixed-sqrt所示。
2. 将$H = \{1, \sigma_6\}$代入$\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$中，使用$\zeta = e^{2\pi i/7}$。哪一个实数是$\zeta + \sigma_6(\zeta)$？$[L^H : \mathbb{Q}]$是多少？
3. 设$\chi_1, \chi_2 \colon \mathbb{Z} \to \mathbb{C}^\times$为$\chi_1(k) = 2^k$和$\chi_2(k) = 3^k$。直接证明对所有$k$，$c_12^k + c_23^k = 0$蕴含$c_1 = c_2 = 0$。
:::
