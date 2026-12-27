---
title: 分岔指数与残差次数
---

::: definition def:lext-ef (分歧指数和剩余次数)
设 $L$ 是非阿基米德赋值域 $K$ 的扩张，其绝对值延拓了 $K$ 的绝对值。扩张 $L/K$ 的**分歧指数**是群 $\lvert K^\times \rvert$ 在 $\lvert L^\times \rvert$ 中的指数 $e = e(L/K)$。扩张 $L/K$ 的**剩余次数**是 $f = f(L/K) = [\ell : k]$，即剩余域的次数。
:::

::: lean def:lext-ef
:::

当 $K$ 完备、$L/K$ 有限时，$L$ 的绝对值是唯一的，因此 $e$ 和 $f$ 只取决于域。若两个赋值都是离散的，其素元分别为 $\pi$ 和 $\Pi$，则对 $x \in K$，有 $\pi\mathcal{O}_L = \Pi^e\mathcal{O}_L$ 和 $v_L(x) = e\,v_K(x)$。所以 $e$ 是素理想 $\mathfrak{m}_L$ 在 $\mathfrak{m}_K$ 上的分歧指数，如 T2 所述。我们知道，对次数为 $n$ 的有限扩张，有 $ef \leq n$（@lem:lcmp-ef-bound）。

::: theorem thm:lext-ef (次数是 $ef$) {lean="none: the proof needs the expansion in a uniformizer, which this library has not stated yet"}
设$K$为完备域，配备离散赋值，设$L$是$K$的有限次数扩张，其中$n$为次数，且满足$e = e(L/K)$与$f = f(L/K)$。

1. $L$ 的赋值是离散的，且 $n = ef$。
2. 设 $\Pi$ 是 $L$ 的素元，并设 $w_1, \dots, w_f \in \mathcal{O}_L$ 的类构成 $\ell$ 在 $k$ 上的一组基。则满足 $1 \leq i \leq f$ 和 $0 \leq j < e$ 的元素 $w_i\Pi^j$ 是 $\mathcal{O}_L$ 在 $\mathcal{O}_K$ 上的一组基，也是 $L$ 在 $K$ 上的一组基。
3. 对于所有 $y \in L^\times$，我们有 $v_K(N_{L/K}(y)) = f\,v_L(y)$。
:::

::: proof
数 $e$ 和 $f$ 是有限的，$L$ 的赋值是离散的（@cor:lcmp-discrete-extension）。对 $B = \mathcal{O}_L$ 应用 @prop:lcdv-larger-ring。元素 $\pi$ 在其中不是零因子，$\bigcap_n \pi^n\mathcal{O}_L = 0$，且 $\Pi^e\mathcal{O}_L = \pi\mathcal{O}_L$。所以 $ef$ 个元素 $w_i\Pi^j$ 是 $\mathcal{O}_L$ 在 $\mathcal{O}_K$ 上的一组基。$L$ 的每个元素都是 $\mathcal{O}_L$ 中某元素除以 $\pi$ 的幂，所以它们是 $L$ 在 $K$ 上的一组基。因此 $n = ef$。

对第 3 部分，我们用赋值写出 @eq:lext-extension：$\frac1n v_K(N_{L/K}(y))$ 是延拓 $v_K$ 的赋值在 $y$ 处的值，且这个值是 $\frac1e v_L(y)$。所以 $v_K(N_{L/K}(y)) = \frac ne v_L(y) = f\,v_L(y)$。
:::

在 A7 中，若扩张是可分的，则离散赋值环在有限扩张中的整闭包是有限生成模（@thm:intx-finite-closure）。这里我们不需要这个假设，因为 $K$ 是完备的。

::: corollary cor:lext-normalized (归一化的绝对值) {lean="none: the proof needs the formula n equal to ef for complete fields, which this library has not stated yet"}
设$K$为局部域，$L$为$K$的有限扩张。则$L$也是局部域，且归一化的绝对值满足
$$ \lvert y \rvert_L = \lvert N_{L/K}(y) \rvert_K \quad \text{for all } y \in L . $$ {#eq:lext-normalized}
对于$x \in K$这得到$\lvert x \rvert_L = \lvert x \rvert_K^n$。
:::

::: proof
域 $L$ 完备且赋值为离散，$\ell$ 有 $q^f$ 个元素。由定理的第 3 部分，$\lvert y \rvert_L = q^{-fv_L(y)} = q^{-v_K(N_{L/K}(y))}$。
:::

所以局部域 $K$ 的有限扩张 $L$ 有两种自然的绝对值。一种在 $K$ 上与原绝对值相同，另一种是乘法改变 Haar 测度的倍数（@prop:lcmp-haar）。两者相差因子 $n$。

::: proposition prop:lext-tower (域塔) {lean="none: Mathlib has the tower rules for ideals of Dedekind domains, but not for extensions of valued fields"}
设 $K \subseteq L \subseteq M$ 为非阿基米德赋值域，各自带有 $M$ 的绝对值限制。若 $e$ 和 $f$ 对 $M/K$ 有限，则 $e(M/K) = e(M/L)e(L/K)$ 和 $f(M/K) = f(M/L)f(L/K)$。
:::

::: proof
第一条是子群的指数规则 $\lvert K^\times \rvert \subseteq \lvert L^\times \rvert \subseteq \lvert M^\times \rvert$。第二条是剩余域塔中的次数规则。
:::

::: example ex:lext-ef-six (次数为6的域)
设$L = \mathbb{Q}_2(\sqrt[3]2, \zeta)$且$\zeta^2 + \zeta + 1 = 0$。以下的主值群$L$包含$\frac13 = v(\sqrt[3]2)$，所以$3$整除$e$。在$\zeta$中，$\ell$的类是$x^2 + x + 1$在$\mathbb{F}_2$上不可约。所以$2$整除$f$。以下$L$次数至多为$6$，因此$e = 3$, $f = 2$，且次数为$6$。由定理
$$ \mathcal{O}_L = \bigoplus_{j = 0}^{2} \bigl( \mathbb{Z}_2 \oplus \mathbb{Z}_2\zeta \bigr) \sqrt[3]2^{\,j} . $$
@fig:lext-ef 以表格形式给出这组基。我们不用判别式就求出了整数环。
:::

::: figure fig:lext-ef {fig=t5-lext-ef width=0.8}
基 $w_i\Pi^j$ 是 $\mathcal{O}_L$ 在 $L = \mathbb{Q}_2(\sqrt[3]2, \zeta)$ 上的一组基，其中 $w_1 = 1$、$w_2 = \zeta$、$\Pi = \sqrt[3]2$。$e = 3$ 行分别是 $0$、$\frac13$、$\frac23$ 层（赋值 $v = v_K$）。$f = 2$ 列是 $\mathbb{F}_4$ 在 $\mathbb{F}_2$ 上的一组基。下一行的赋值是 $1$，它是第一行的 $2$ 倍。
:::

::: example ex:lext-uniformizer (同一层级上的两个元素)
设 $L = \mathbb{Q}_2(\sqrt2, \sqrt3)$。我们寻找 $e$ 和素元。元素 $\sqrt2$ 和 $1 + \sqrt3$ 在 $v = v_{\mathbb{Q}_2}$ 的赋值 $\frac12$ 层，因为它们从二次域中的范数是 $-2$。两者都没有给出新的赋值层，但它们的商是一个单位。
$$ u = \frac{1 + \sqrt3}{\sqrt2} , \qquad u^2 = 2 + \sqrt3 . $$
$\mathbb{Q}_2(\sqrt3)$的剩余域是$\mathbb{F}_2$，因为$e = 2$那里。所以$u^2 \equiv 1$，因而$u \equiv 1$。我们考察$u - 1$。我们有$(u - 1)(u + 1) = 1 + \sqrt3$，其赋值为$\frac12$，两个因式相差$2$，其赋值为$1$。如果两个因式的赋值不同，较小的那个将是$1$，而和将大于$\frac12$。所以两者都是$\frac14$。

因此 $4 \mid e$，且 $[L : \mathbb{Q}_2] \leq 4$。所以次数是 $4$，其中 $e = 4$，$f = 1$，素元为 $\Pi = u - 1$。由 @thm:lext-ef，元素 $1, \Pi, \Pi^2, \Pi^3$ 构成一组基，且 $\mathcal{O}_L = \mathbb{Z}_2[u]$。环 $\mathbb{Z}_2[\sqrt2, \sqrt3]$ 更小：它的每个元素都有形式 $a + b\sqrt2 + c\sqrt3 + d\sqrt6$，其中 $a, b, c, d \in \mathbb{Z}_2$，而 $u = \frac12(\sqrt2 + \sqrt6)$ 不是这种形式。

此方法一般适用。若两个元素 $x$ 和 $y$ 在同一层，则 $x/y$ 是一个单位。减去它所在类的一个代表元，得到 $\mathfrak{m}_L$ 中的一个元素，它的赋值层可能是新的。
:::

## 当$ef$小于$n$时

等式$n = ef$可能不成立，有两个原因。第一个原因是$K$的绝对值在$L$上有多个延拓。这些延拓的次数相同，因此@sec:lext-several会将它们计入。第二个原因更为深层。

::: definition def:lext-defect (缺陷)
设$K$为非阿基米德赋值域，设$L$是次数为$n$的有限扩张，且$K$的绝对值恰好只有一个延拓到$L$。扩张$L/K$的**缺陷**是数$\frac{n}{ef}$。若此数为$1$，则该扩张无缺陷。
:::

::: lean def:lext-defect
:::

@thm:lext-ef指出，在具有离散赋值的完备域上不存在缺陷。奥斯特罗夫斯基证明了一个一般性结果，我们不给出证明也不使用。缺陷始终是$k$的特征的幂，且当$k$的特征为$0$时，它等于$1$[@ostrowski1935]。接下来两个例子说明，“完备”和“离散”这两个假设都不能被省略。

::: example ex:lext-defect (一个不完备的离散赋值)
设$u \in \mathbb{F}_p[[t]]$在$\mathbb{F}_p(t)$上超越。这样的级数存在：在$\mathbb{F}_p(t)$上代数的元素可数，而$\mathbb{F}_p[[t]]$不可数。令
$$ K = \mathbb{F}_p(t, u^p) \subset L = \mathbb{F}_p(t, u) \subset \mathbb{F}_p((t)) , $$
并取其赋值$\mathbb{F}_p((t))$。域$L$是$\mathbb{F}_p(t)$上关于$u$的有理函数域，因此$[L : K] = p$。

- 绝对值从$K$到$L$只有一个延拓：对$y \in L$，有$y^p \in K$，因此$\lvert y \rvert = \lvert y^p \rvert^{1/p}$是确定的。
- 有$e = 1$，因为$t \in K$且所有赋值都是整数。
- 我们有 $f = 1$，因为两个剩余域都位于 $\mathbb{F}_p$ 和 $\mathbb{F}_p((t))$ 的剩余域 $\mathbb{F}_p$ 之间。

所以缺陷为$p$。@fig:lext-defect表明，该赋值看不到这个扩张。环$\mathcal{O}_L$在$\mathcal{O}_K$上是整的，但它不是有限生成模。主理想整环$\mathcal{O}_K$上不含挠元的有限生成模是自由模。它的秩应是$p$，从而$\mathcal{O}_L/t\mathcal{O}_L$应有$p^p$个元素。但这个商环是$\mathbb{F}_p$。
:::

::: figure fig:lext-defect {fig=t5-lext-defect width=0.75}
$p = 3$时的缺陷。域$K = \mathbb{F}_3(t, u^3)$和$L = \mathbb{F}_3(t, u)$具有相同的层级$v = -1, 0, 1, 2$，且相同的剩余域，其中包含三个元素$0, 1, 2$。次数为$3$，并且$e = f = 1$。
:::

::: example ex:lext-defect-complete (一个完备域及其稠密值群)
设$K_0$为所有$\mathbb{F}_p((t^{1/p^m}))$（其中$m \geq 0$）的并，并取$v(t) = 1$；设$K$为其完备化。令$L = K(y)$，其中$y^p - y = \frac1t$。我们证明$L/K$的次数为$p$，缺陷为$p$。

**$K$中没有根，还有更多。**设$c \in K$。我们断言$d = \frac1t - c^p + c$不在$\mathcal{O}_K$中。假设它在。用$\mathcal{O}_K$中的元素改变$c$。于是$d$仍在$\mathcal{O}_K$中，且可设$c \in \mathbb{F}_p((s))$，其中$s = t^{1/p^m}$。现在$\frac1t = s^{-p^m}$。元素$s^{-p^i}$与$s^{-p^{i - 1}}$相差于$c_i^p - c_i$，其中$c_i = s^{-p^{i - 1}}$。于是$s^{-1} = b^p - b + d'$，其中$b \in \mathbb{F}_p((s))$且$d' \in \mathbb{F}_p[[s]]$。若$b$有$j \geq 1$阶极点，则$b^p - b$有$pj \neq 1$阶极点。若$b$没有极点，则$b^p - b$也没有。矛盾。

**次数。** 若$y$是一个根，则所有根为$y, y + 1, \dots, y + p - 1$。若$x^p - x - \frac1t$在$K$上有一个次数为$m$且含$0 < m < p$的因式，则其根的和为$my$加一个整数，且$y \in K$。因此次数为$p$。

**分歧指数。** $K_0$中的每个元素都是$p$次方，因此$v(K^\times) = p \cdot v(K^\times)$。对$x \in L^\times$，有$p\,v(x) = v(N_{L/K}(x)) \in v(K^\times)$，所以$v(x) \in v(K^\times)$。从而$e = 1$。

**剩余次数。** $K$的剩余域是$\mathbb{F}_p$。设$\bar w$在$\ell$上生成$\mathbb{F}_p$。它的极小多项式次数为$f$，且根互不相同；由@prop:lhen-newton，它提升到$\mathcal{O}_K[x]$后有一个根$w \in \mathcal{O}_L$，属于剩余类$\bar w$。因此，$w$在$K$上的次数为$f$，且$f$整除$p$。假设$f = p$。那么$1, w, \dots, w^{p - 1}$是$L$的一组基，并且，如@lem:lcmp-ef-bound的证明中那样，$\lvert \sum a_iw^i \rvert = \max \lvert a_i \rvert$。记作$y = \sum a_iw^i$。对所有$c \in K$，有$\lvert y - a_0 \rvert = \max_{i \geq 1} \lvert a_i \rvert \leq \lvert y - c \rvert$。取$c = \sum_{i = 1}^{m} t^{-1/p^i}$。元素$z = y - c$满足$z^p - z = t^{-1/p^m}$，所以$v(z) = -p^{-m - 1}$。当$m \to \infty$时，得到$\lvert y - a_0 \rvert \leq 1$。因此$(y - a_0)^p - (y - a_0) = \frac1t - a_0^p + a_0$属于$\mathcal{O}_K$，与第一步矛盾。故$f = 1$。
:::

::: check chk:lext-ef
1. 对$L = \mathbb{Q}_3(\sqrt3, i)$，求$e$、$f$以及$\mathcal{O}_L$在$\mathbb{Z}_3$上的一组基。
2. 设$K$为局部域，$L/K$为素数次扩张。哪些数对$(e, f)$可能出现？
3. 在@ex:lext-defect中，将$K$和$L$分别换成它们的完备化。现在的次数是多少？
:::
