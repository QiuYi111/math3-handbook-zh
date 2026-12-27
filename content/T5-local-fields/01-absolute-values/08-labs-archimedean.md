---
title: 带有阿基米德绝对值的完备域
---

## 一个较弱的三角不等式

我们究竟需要三角不等式的哪些部分？下一个引理给出了答案。

::: lemma lem:labs-factor-two (二倍因子) {lean="none: the proof is long and is left to a later pass"}
设$K$是一个域，设$x \mapsto \lvert x \rvert$是从$K$到实数$\geq 0$的函数，$\lvert x \rvert = 0$恰好当$x = 0$时成立，并且$\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$，以及
$$ \lvert x + y \rvert \leq 2\max(\lvert x \rvert, \lvert y \rvert) $$ {#eq:labs-factor-two}
对所有 $x, y \in K$成立。则 $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$对所有 $x, y$成立。因此该函数是绝对值函数。
:::

::: proof
我们使用@eq:labs-factor-two$m$次，得到$\lvert x_1 + \dots + x_{2^m} \rvert \leq 2^m\max_i \lvert x_i \rvert$。对于$n$项，我们选择$m$，使$n \leq 2^m < 2n$，并补零。所以
$$ \lvert x_1 + \dots + x_n \rvert \leq 2n\max_i \lvert x_i \rvert . $$ {#eq:labs-many-terms}
特别地，对整数$n \geq 1$，有$\lvert n \cdot 1 \rvert \leq 2n$。二项式公式有$n + 1$项，而最大值至多等于和。因此
$$ \lvert x + y \rvert^n \leq 2(n + 1)\max_i \Bigl( 2\binom ni \lvert x \rvert^i\lvert y \rvert^{n - i} \Bigr) \leq 4(n + 1)(\lvert x \rvert + \lvert y \rvert)^n . $$
我们取$n$次方根，并令$n \to \infty$。
:::

反过来，每个绝对值都满足@eq:labs-factor-two。所以一个具有前两条性质、且对某个$C$满足$\lvert x + y \rvert \leq C\max(\lvert x \rvert, \lvert y \rvert)$的函数是某个绝对值的幂：取$s > 0$使$C^s \leq 2$，则$\lvert x \rvert^s$是一个绝对值。对于$\mathbb{C}$上的$\lvert z \rvert_\infty^2$，最佳常数是$C = 4$，且$s = \frac12$。

## Ostrowski 的第二个定理

::: theorem thm:labs-archimedean (完备域上的 Ostrowski 定理) {lean="none: Mathlib has Ostrowski's theorem only for normed fields that are algebras over the real numbers"}
设 $K$ 是一个具有阿基米德绝对值的完备赋值域。则存在域同构 $\sigma$：将 $K$ 映到 $\mathbb{R}$ 或 $\mathbb{C}$，以及一个满足 $0 < s \leq 1$ 的数 $s$，使得
$$ \lvert x \rvert = \lvert \sigma(x) \rvert_\infty^s \quad \text{for all } x \in K . $$ {#eq:labs-archimedean}
:::

这是**奥斯特罗夫斯基关于完备域的定理**。证明的核心是第三步。$\mathbb{R}$本来就包含在$K$中，我们要证明每个$\xi \in K$都是某个次数为 $2$ 的实系数多项式的零点。怎样找到这样的多项式？在$\mathbb{C}$中，元素$\xi$是$X^2 - (z + \bar z)X + z\bar z$的零点，当且仅当$z = \xi$或$z = \bar\xi$。这些多项式是实系数的，所以即使不知道$K$属于$\mathbb{C}$，也可以把任意$\xi \in K$代入。我们要找最小的值（@fig:labs-archimedean）。

::: figure fig:labs-archimedean {fig=t5-labs-archimedean width=0.75}
函数$f(z) = \lvert \xi^2 - (z + \bar z)\xi + z\bar z \rvert$的图像在$z$平面上，其中$K = \mathbb{C}$，$\xi = 1 + i$。这些曲线是水平集$f = \frac14, \frac12, 1, 2, 4, 8$，其中较粗的一条是$f = 1$。这里$f(z) = \lvert z - \xi \rvert \lvert z - \bar\xi \rvert$，两个零点是$1 + i$和$1 - i$。证明表明，对每一个$K$，这样的零点都存在。
:::

::: proof
*第一步：一个好的幂次。* 由@prop:labs-characteristic-p、$\mathbb{Q} \subseteq K$和$\lvert x \rvert = \lvert x \rvert_\infty^s$，在$\mathbb{Q}$上取$0 < s \leq 1$。我们断言$\lvert x \rvert^{1/s}$是$K$上的绝对值。设$M = \max(\lvert x \rvert, \lvert y \rvert)$。二项式系数是至多为$2^n$的正整数，所以它们的大小至多为$2^{ns}$，于是
$$ \lvert x + y \rvert^n \leq \sum_{i = 0}^n \Bigl\lvert \binom ni \Bigr\rvert \lvert x \rvert^i\lvert y \rvert^{n - i} \leq (n + 1)2^{ns}M^n . $$
取$n$次根并令$n \to \infty$，得到$\lvert x + y \rvert \leq 2^sM$。所以$\lvert x + y \rvert^{1/s} \leq 2M^{1/s}$，再由@lem:labs-factor-two即得结论。这两个绝对值有相同的柯西序列和相同的极限。所以可以把$\lvert x \rvert$换成$\lvert x \rvert^{1/s}$，并假设在$\mathbb{Q}$上有$\lvert x \rvert = \lvert x \rvert_\infty$。我们需要找到$\sigma$，使得$\lvert x \rvert = \lvert \sigma(x) \rvert_\infty$。

*第二步：实数。* $\mathbb{Q}$在$K$中的闭包是完备的，且$\mathbb{Q}$在其中有稠密性。所以它是$\mathbb{Q}$关于通常距离的完备化。由完备化的唯一性（N3，@thm:cmpl-completion-exists），存在一个到$\mathbb{R}$的保距双射，它在$\mathbb{Q}$上是恒等映射。因为加法和乘法连续，它也保持加法和乘法。所以可以记作$\mathbb{R} \subseteq K$，其中在$\mathbb{R}$上取通常的绝对值。

*第3步：为每个元素构造多项式。* 设$\xi \in K$。对$z \in \mathbb{C}$，令
$$ f(z) = \lvert \xi^2 - (z + \bar z)\xi + z\bar z \rvert . $$ {#eq:labs-minimum}
数 $z + \bar z$ 和 $z\bar z$ 都是实数，所以这在$K$中有定义。我们来证明$f$有零点。

函数$f$在$\mathbb{C}$上连续，并且$f(z) \geq \lvert z \rvert_\infty^2 - 2\lvert z \rvert_\infty\lvert \xi \rvert - \lvert \xi \rvert^2$。右边随$\lvert z \rvert_\infty$趋于无穷。所以$f$取到最小值$m$，集合$S = \{z \in \mathbb{C} : f(z) = m\}$非空、闭且有界。我们选取$z_0 \in S$，使它有最大的$\lvert z_0 \rvert_\infty$。

假设$m > 0$。令$0 < \varepsilon < m$和$g(X) = X^2 - (z_0 + \bar z_0)X + z_0\bar z_0 + \varepsilon$。对实数$X$，这就是$\lvert X - z_0 \rvert_\infty^2 + \varepsilon > 0$。所以$g$没有实数零点，它的零点是$z_1$和$\bar z_1$两个共轭的复数，满足$z_1\bar z_1 = z_0\bar z_0 + \varepsilon$。于是$\lvert z_1 \rvert_\infty > \lvert z_0 \rvert_\infty$，所以$z_1 \notin S$，并且$f(z_1) > m$。

对$n \geq 1$，令$G(X) = (g(X) - \varepsilon)^n - (-\varepsilon)^n$。这是一个次数为 $2n$ 的首一实系数多项式，且$G(z_1) = 0$。设$\alpha_1 = z_1, \alpha_2, \dots, \alpha_{2n}$是它在$\mathbb{C}$中的零点。由于$G$是实数，
$$ G(X)^2 = \prod_{i = 1}^{2n} (X - \alpha_i)(X - \bar\alpha_i) = \prod_{i = 1}^{2n} \bigl(X^2 - (\alpha_i + \bar\alpha_i)X + \alpha_i\bar\alpha_i\bigr) . $$
这是一个实系数多项式恒等式，因此可以代入$X = \xi$。我们得到
$$ \lvert G(\xi) \rvert^2 = \prod_{i = 1}^{2n} f(\alpha_i) \geq f(z_1)\,m^{2n - 1} . $$
另一方面，$\lvert g(\xi) - \varepsilon \rvert = f(z_0) = m$，所以$\lvert G(\xi) \rvert \leq m^n + \varepsilon^n$。合在一起，
$$ \frac{f(z_1)}{m} \leq \Bigl( 1 + \Bigl(\frac{\varepsilon}{m}\Bigr)^n \Bigr)^2 . $$
对于$n \to \infty$，右边收敛于$1$。所以$f(z_1) \leq m$，矛盾。因此$m = 0$。

*第4步：完成证明。* 由第3步，$K$的每个元素在$\mathbb{R}$上都是代数的。由@thm:aclo-uniqueness，存在同态$\sigma \colon K \to \mathbb{C}$，它在$\mathbb{R}$上是恒等映射。它的像是一个介于$\mathbb{R}$和$\mathbb{C}$之间的域，所以是$\mathbb{R}$或$\mathbb{C}$。若是$\mathbb{R}$，就完成了。若是$\mathbb{C}$，取满足$\sigma(i) = i$的元素$i \in K$作为单位，并令$\xi = a + bi$，其中$a, b \in \mathbb{R}$。由$i^4 = 1$得$\lvert i \rvert = 1$，所以$\lvert \xi \rvert \leq \lvert a \rvert_\infty + \lvert b \rvert_\infty \leq 2\lvert \sigma(\xi) \rvert_\infty$。对$\xi^n$应用这一结论，取$n$次根并令$n \to \infty$。结果是$\lvert \xi \rvert \leq \lvert \sigma(\xi) \rvert_\infty$。当$\xi \neq 0$时，同样的结论对$\xi^{-1}$也成立，所以两边相等。
:::

一个完备的阿基米德域不可能大于$\mathbb{C}$。例如，$\mathbb{C}(t)$上的任何绝对值都无法扩展$\mathbb{C}$的通常绝对值。根据第3步，它的完备化将是有理数域$\mathbb{R}$的代数扩张，但$t$是超越的。

::: corollary cor:labs-archimedean-embedding (阿基米德赋值就是嵌入的形式。) {lean="none: the proof needs Ostrowski's theorem on complete fields, which Mathlib does not have"}
设$\lvert x \rvert$是域$K$上的阿基米德赋值。则存在嵌入$\sigma \colon K \to \mathbb{C}$和$s$，满足$0 < s \leq 1$，使得$\lvert x \rvert = \lvert \sigma(x) \rvert_\infty^s$对所有$x \in K$成立。
:::

::: proof
由@lem:padl-completion，$K$的完备化是一个完备赋值域；因为它包含$K$，所以是阿基米德的。我们对它应用@thm:labs-archimedean，并把$\sigma$限制到$K$上。
:::

对于数域，这给出了@thm:padl-places的阿基米德部分。对于$\mathbb{Q}(t)$，它说明每一个阿基米德点都来自一个超越复数，如同@ex:labs-first-list所示。

$\mathbb{R}$和$\mathbb{C}$称为阿基米德局部域。接下来的章节研究其他的完备赋值域。

::: check chk:labs-archimedean
1. 对于哪些$s > 0$，$\lvert z \rvert_\infty^s$是$\mathbb{C}$上的绝对值？
2. 设 $K = \mathbb{C}$ 和 $\xi = 3$。函数 $f$ 关于 @eq:labs-minimum 的零点在哪里？
3. 域 $\mathbb{Q}(i)$ 具有阿基米德赋值。为何这不与 @thm:labs-archimedean 矛盾？
:::
