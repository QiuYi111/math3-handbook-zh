---
title: $C^*$-代数
---

$\ell^1(\mathbb{Z})$的格尔福德变换不是到$C(\mathbb{T})$上的满射，因为连续函数不一定有绝对收敛的傅里叶级数。对多数元素，它的范数也小于$\ell^1(\mathbb{Z})$的范数。本节引入对合，并找出这样的代数：变换是到整个$C(\Delta(A))$上的等距满射。

::: definition def:gelf-c-star (C*-代数)
带单位元的巴拿赫代数$A$上的对合，是从$A$到自身的映射$a \mapsto a^*$，满足
$$ (a + b)^* = a^* + b^* , \quad (z a)^* = \overline{z} \, a^* , \quad (a b)^* = b^* a^* , \quad a^{**} = a $$
对所有$a, b \in A$和$z \in \mathbb{C}$成立。**巴拿赫 *-代数** 是带单位元的巴拿赫代数，并带有一个对合，满足对每个$a$，$\lVert a^* \rVert = \lVert a \rVert$。**C*-代数** 是满足下式的巴拿赫 *-代数：
$$ \lVert a^* a \rVert = \lVert a \rVert^2 \qquad (a \in A) . $$ {#eq:gelf-c-star}
:::

::: lean def:gelf-c-star
:::

一个元素$a$若满足$a^* = a$，则称为自伴的；若满足$a^* a = a a^*$，则称为正规的；若满足$a^* a = a a^* = 1$，则称为酉的。单位元是自伴的，因为$1^*$是单位元：$1^* a = (a^* 1)^* = a$，同理$a 1^* = a$。每个$a$都可写成$a = h + i k$，其中各元素是自伴的。
$$ h = \tfrac12 (a + a^*) , \qquad k = \tfrac{1}{2 i} (a - a^*) . $$
若$a$可逆，则$a^*$可逆，且$(a^*)^{-1} = (a^{-1})^*$。因此$\sigma(a^*) = \{ \overline{z} : z \in \sigma(a) \}$。

## 例子

1. 对于希尔伯特空间$H \ne \{0\}$，$B(H)$及其希尔伯特伴随$T \mapsto T^*$（第8章）构成一个C*-代数。对合的恒等式由@thm:sptr-adjoint得出，它同时也给出$\lVert T^* \rVert = \lVert T \rVert$和$\lVert T^* T \rVert = \lVert T \rVert^2$。
2. $B(H)$的一个闭子代数，若包含$I$，且对每个$T$都包含$T^*$，则是一个C*-代数，具有相同的范数和对合运算。例如，对于$T \in B(H)$，令$C^*(T)$为$B(H)$中包含$I$、$T$和$T^*$的最小闭子代数。它是$T$和$T^*$的多项式集合的闭包。
3. 对于紧豪斯多夫空间$K$，带有$f^* = \overline{f}$的$C(K)$是交换C*-代数（@exr:gelf-c-star-ck）。
4. 在$\ell^1(\mathbb{Z})$上，$(x^*)_n = \overline{x_{-n}}$定义了一个对合，满足$\lVert x^* \rVert_1 = \lVert x \rVert_1$。用$W$表示，它把$f$映为$\overline{f}$。因此$\ell^1(\mathbb{Z})$是一个Banach *-代数。它不是C*-代数（@exr:gelf-c-star-ck）。

在例2中，如果$T$是正规的，则$T$与$T^*$的每个多项式都彼此可交换，因此$C^*(T)$是可交换的。$B(H)$中的自伴元、正规元和酉元就是自伴算子、正规算子和酉算子。

## $C^*$-代数中的谱

对于自伴算子，@thm:sptr-self-adjoint证明了谱是实数，@thm:sptr-normal-radius证明了对正规的$T$有$r(T) = \lVert T \rVert$。这两条结论在每个C*-代数中都成立。证明只用到@eq:gelf-c-star。

::: proposition prop:gelf-self-adjoint-real (自伴元素与正规元素)
设$A$为一个C*-代数。

1. 如果$h \in A$是自伴的，则$\sigma(h) \subseteq \mathbb{R}$。
2. 如果$a \in A$是正规的，那么$r(a) = \lVert a \rVert$。
:::

::: proof
第一部分：设$z = \alpha + i \beta \in \sigma(h)$，其中$\alpha, \beta$为实数，并设$t \in \mathbb{R}$。由于$(z + i t) - (h + i t) = z - h$，数$z + i t$属于$\sigma(h + i t)$。因此由@prop:gelf-spectrum和@eq:gelf-c-star可得，
$$ |z + i t|^2 \le \lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2 . $$
左边等于$\alpha^2 + \beta^2 + 2 \beta t + t^2$。所以对每个实数$t$都有$\alpha^2 + \beta^2 + 2 \beta t \le \lVert h \rVert^2$，这就迫使$\beta = 0$。

第二部分：先设$h$是自伴的。则$\lVert h^2 \rVert = \lVert h^* h \rVert = \lVert h \rVert^2$。$h$的幂都是自伴的，因此由归纳法得$\lVert h^{2^k} \rVert = \lVert h \rVert^{2^k}$。设$a$是正规的，并令$b = a^{2^k}$。则$b^* b = (a^* a)^{2^k}$，因为$a$与$a^*$可交换，且$a^* a$是自伴的。所以
$$ \lVert a^{2^k} \rVert^2 = \lVert (a^* a)^{2^k} \rVert = \lVert a^* a \rVert^{2^k} = \lVert a \rVert^{2^{k+1}} . $$
沿$n = 2^k$，由@prop:gelf-radius得$r(a) = \lVert a \rVert$。
:::

::: lean prop:gelf-self-adjoint-real
:::

第二部分表明，C*-代数的范数由其代数结构决定：$\lVert a \rVert^2 = \lVert a^* a \rVert = r(a^* a)$，而谱半径只用到乘积和逆。

## 复函数的 Stone-Weierstrass 定理

格尔丰德–奈马克定理需要在不一定是度量的紧豪斯多夫空间上成立的斯通–魏尔斯特拉斯定理。N3证明了紧度量空间上的情形（@thm:sw-stone-weierstrass）。第7章证明了实数标量下每个紧豪斯多夫空间$K$上的情形（@thm:wtop-de-branges）。现在转到复数标量。如果对每个$f \in \mathcal{B}$都有$\overline{f} \in \mathcal{B}$，则$C(K)$的子代数$\mathcal{B}$称为自伴的。

::: lemma lem:gelf-complex-sw (复 Stone-Weierstrass 定理)
设$K$为紧致豪斯多夫空间，设$\mathcal{B}$为复数$C(K)$中的自伴子代数，且包含常数函数并分离$K$的点，则$\mathcal{B}$在$C(K)$中稠密。
:::

::: proof
设$\mathcal{B}_{\mathbb{R}}$为$\mathcal{B}$中所有实值函数组成的集合。它是实$C(K)$的实子代数，并且包含所有实常数。对$f \in \mathcal{B}$，$\operatorname{Re} f = \frac12 (f + \overline{f})$和$\operatorname{Im} f = \operatorname{Re}(- i f)$都属于$\mathcal{B}_{\mathbb{R}}$。如果$f(s) \ne f(t)$，那么$\operatorname{Re} f$或$\operatorname{Im} f$在$s$和$t$处的值不同。所以$\mathcal{B}_{\mathbb{R}}$分离点，并由@thm:wtop-de-branges在实$C(K)$中稠密。设$g \in C(K)$且$\varepsilon > 0$。取$u, v \in \mathcal{B}_{\mathbb{R}}$，使$\lVert \operatorname{Re} g - u \rVert_\infty < \varepsilon$且$\lVert \operatorname{Im} g - v \rVert_\infty < \varepsilon$。于是$u + i v \in \mathcal{B}$且$\lVert g - (u + i v) \rVert_\infty < 2 \varepsilon$。
:::

::: lean lem:gelf-complex-sw
:::

没有自伴性时，这个引理不成立。圆盘代数包含常数函数，并且分离$\overline{\mathbb{D}}$中的点，因为它包含$u(z) = z$。它是闭的，但并不等于整个$C(\overline{\mathbb{D}})$（方法同@exr:gelf-not-dense）。

## 交换的格尔福德-奈马克定理

**交换格尔丰德–奈马克定理**指出：带单位的交换C*-代数恰好就是形如$C(K)$的代数。

::: theorem thm:gelf-naimark (交换的格尔福德-奈马克)
设$A$是带单位的交换C*-代数。则Gelfand变换$a \mapsto \hat{a}$是从$A$到$C(\Delta(A))$的双射，它保持范数、保持乘积，并且满足$\widehat{a^*} = \overline{\hat{a}}$。
:::

::: proof
首先，对每个特征$\varphi$有$\varphi(a^*) = \overline{\varphi(a)}$。写$a = h + i k$，其中$h, k$是自伴的。由@lem:gelf-character-norm和@prop:gelf-self-adjoint-real的第 1 部分，$\varphi(h) \in \sigma(h) \subseteq \mathbb{R}$，且$\varphi(k)$也是实的。所以$\varphi(a^*) = \varphi(h - i k) = \varphi(h) - i \varphi(k) = \overline{\varphi(a)}$。这就是$\widehat{a^*} = \overline{\hat{a}}$。

$A$的每个元素都是正规的，因为$A$是交换的。由@thm:gelf-transform的第3部分和@prop:gelf-self-adjoint-real的第2部分，$\lVert \hat{a} \rVert_\infty = r(a) = \lVert a \rVert$。因此该变换保持范数，并且是一对一的。它的值域$\mathcal{B}$是完备的，所以在$C(\Delta(A))$中是闭的。由@thm:gelf-transform的第1部分和第一步，$\mathcal{B}$是包含常数的自伴子代数。它分离点：如果$\varphi \ne \psi$，那么对某个$a$有$\hat{a}(\varphi) = \varphi(a) \ne \psi(a) = \hat{a}(\psi)$。由@lem:gelf-complex-sw，$\mathcal{B}$是稠密的，所以$\mathcal{B} = C(\Delta(A))$。
:::

::: lean thm:gelf-naimark
:::

该定理给出了例3的逆命题。每个带单位的交换C*-代数都是某个紧豪斯多夫空间$K$上的$C(K)$，并且由@prop:gelf-ck-characters，$K = \Delta(A)$由该代数确定。

::: check chk:gelf-c-star
1. 设$u$是C*-代数中的酉元。证明$\lVert u \rVert = 1$，并且$\sigma(u) \subseteq \mathbb{T}$。
2. 证明：对$a \ne 0$，$\lVert a^* \rVert = \lVert a \rVert$可由@eq:gelf-c-star推出。
3. 在$B(\mathbb{C}^2)$中，设$h$为行为$(0, 1)$和$(1, 0)$的自伴矩阵。求$\sigma(h)$，并验证@prop:gelf-self-adjoint-real的第2部分。
:::
