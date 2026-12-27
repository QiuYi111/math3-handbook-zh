---
title: 答案与解法
---

## 自我检测

::: answer chk:tfr-induction
1. $W_a = \emptyset$ 仅针对 $a = 0$，即最小元素。$W_a = \omega$ 仅针对 $a = \omega$，即最大元素。
2. 假设对每个$\beta < \alpha$都有$F(\beta) = \beta$。则$F(\alpha) = \bigcup \{\beta + 1 : \beta < \alpha\}$。每个满足$\beta < \alpha$的$\beta + 1$都是$\alpha$的子集，因为$\beta \in \alpha$和$\beta \subseteq \alpha$。每个$\beta \in \alpha$都在$\beta + 1$中。所以它们的并集是$\alpha$，由@thm:tfr-induction得到对每个$\alpha$都有$F(\alpha) = \alpha$。
3. 它构成集合 $S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$。反例不必构成一个集合，且一个类没有最小元素，使得证明可以从 @prop:wo-sup（关于集合的内容）中获取。
:::

::: answer chk:tfr-well-founded
1. 第一个不是良基的：每个$x$都有前驱$x + 1$，所以$\omega$没有极小元素。第二个是良基的：$x$的前驱是$x - 1$，在非空集合中，最小元素就是极小元素。
2. $\operatorname{rk}(0) = 0$，$\operatorname{rk}(1) = \operatorname{rk}(2) = 1$和$\operatorname{rk}(3) = 2$。
3. 在$\in$下，$x$的前驱是满足$y \in x$的$y \in A$。由于$A$是传递的，每个$y \in x$都属于$A$。因此$\operatorname{pred}_\in(x) = x \cap A = x$。
:::

::: answer chk:tfr-recursion
1. $F(\alpha) = \bigcup \{F(\beta) : \beta < \alpha\}$。对每个$\alpha$，用归纳法证明$F(\alpha) = \emptyset$：一集空集的并集是空集。
2. $F(0) = \{\operatorname{ran} \emptyset\} = \{\emptyset\}$. $F(1) = \{\{F(0)\}\} = \{\{\{\emptyset\}\}\}$. $F(2) = \{\{F(0), F(1)\}\} = \{\{\{\emptyset\}, \{\{\{\emptyset\}\}\}\}\}$.
3. 对集合$\alpha$应用替换公理于类函数$\beta \mapsto (\beta, G(g_\beta))$。这些逼近构成一个类，每个序数对应一个成员，所以由@thm:wo-burali-forti可知，它们太多，不能构成一个集合。
:::

::: answer chk:tfr-three-cases
1. 由@prop:tfr-induction-three。$F(0) = 0$。若$F(\alpha) = \alpha$，则$F(\alpha + 1) = \alpha + 1$。若对每个$\beta < \lambda$都有$F(\beta) = \beta$，则$F(\lambda) = \sup_{\beta < \lambda} \beta = \lambda$，由@prop:wo-three-kinds的第2部分得之。
2. 对每个自然数$n$都有$2 + n = n + 2$，所以$2 + \omega = \sup_n (n + 2) = \omega$。另外$\omega + 2 = (\omega + 1) + 1$，它大于$\omega$。它们不相等。
3. $g$的定义域是$1 = 0 + 1$，所以$G(g) = G_1(g(0)) = G_1(5)$。
:::

::: answer chk:tfr-normal
1. 不对：在$\omega$处，$\sup_n (n + 2) = \omega \ne \omega + 2$。第二个映射也不是正常的：它严格递增，但$f(\omega) = \omega + 1$，而$\sup_n f(n) = \omega$。
2. $f^0(1) = 1$、$f(1) = \omega + 1$、$f^2(1) = \omega \cdot 2 + 1$和$f^3(1) = \omega \cdot 3 + 1$。上确界是$\omega^2$，与$0$的迭代结果相同。
3. 一个没有最大元素的序数集，其上确界不在该集合中，而且它不是后继序数$\delta + 1$。否则$\delta$会小于某个迭代，而那个迭代会$\ge \delta + 1$，即上确界本身。它不是$0$，因为这些迭代并不全是$0$。
:::

::: answer chk:tfr-mostowski
1. 是的：前驱集合$\emptyset$、$\{a\}$和$\{a, b\}$互不相同。坍缩是$\pi(a) = 0$、$\pi(b) = 1$和$\pi(c) = 2$。
2. $\pi(a) = \emptyset$、$\pi(b) = \{\emptyset\}$、$\pi(c) = \{\{\emptyset\}\}$和$\pi(d) = \{\emptyset\}$。它不是单射的，因为$b$和$d$都有前驱集$\{a\}$。
3. $\pi(x)$的元素对某个$y \mathrel{R} x$来说具有形式$\pi(y)$，而$\pi(y)$也在像中。这没有用到外延性。
:::

::: answer chk:tfr-lean
1. 它是`∀ y, r y x → β`：一个接受`y`以及证明`y`是`x`前驱的证据，并返回一个值的函数。它表示$F \restriction \operatorname{pred}_R(x)$。
2. 第三种情况，针对极限`o`。上确界是取在由小于`o`的序数组成的集合`Set.Iio o`上。
3. 它是$f^n(a)$，是把`f`对`a`作用$n$次的结果。若`f a = a`，则所有迭代值都是`a`，因此`Ordinal.nfp f a = a`。
:::

## 练习题

::: solution exr:tfr-induction-facts
1. 我们使用@prop:tfr-induction-three。$F(0) = \emptyset = 0$。如果$F(\alpha) = \alpha$，那么$F(\alpha + 1) = \alpha \cup \{\alpha\} = \alpha + 1$。如果对每个$\beta < \lambda$都有$F(\beta) = \beta$，那么$F(\lambda) = \bigcup_{\beta < \lambda} \beta = \sup \lambda = \lambda$，这由@prop:wo-three-kinds的第2部分可得。
2. $g(3) = 4$、$g(\omega) = \omega$和$g(\omega + 2) = g(\omega + 1) + 1 = (\omega + 1) + 1 = \omega + 2$。对于$\alpha < \omega$，对$\omega$归纳可得$g(n) = n + 1$。对于$\alpha \ge \omega$，设$\varphi(\alpha)$表示：若$\alpha \ge \omega$，则$g(\alpha) = \alpha$。在$0$处成立，因为$0 < \omega$。在极限$\lambda$处，由规则得$g(\lambda) = \lambda$。在$\alpha + 1 \ge \omega$处，序数$\alpha$也$\ge \omega$，因为$\alpha + 1$不是自然数。所以$g(\alpha + 1) = g(\alpha) + 1 = \alpha + 1$。
:::

::: solution exr:tfr-ranks-small
1. 秩$0$：$1$。秩$1$：$2, 3, 5, 7, 11$。秩$2$：$4, 6, 9, 10$。秩$3$：$8, 12$。
2. $12, 6, 3, 1$，或$12, 4, 2, 1$，或$12, 6, 2, 1$。每个的长度都是$3$。
3. 用$\Omega(n)$表示$n$的质因数个数（按重数计算）。若$d$是$n$的真约数，则$\Omega(d) < \Omega(n)$；对每个整除$n$的质数$p$，$n / p$都是满足$\Omega(n / p) = \Omega(n) - 1$的真约数。对$R$归纳可得：对$n > 1$有$\operatorname{rk}(n) = \max\{\Omega(d) + 1\} = \Omega(n)$，并且$\operatorname{rk}(1) = 0 = \Omega(1)$。
:::

::: solution exr:tfr-which-well-founded
1. 不满足良基性：$\omega$没有最小元，因为$m + 1 \mathrel{R} m$。
2. 满足良基性：在一个由有限集组成的非空集合族中，元素个数最少的集合是极小元。
3. 不满足良基性：$\omega$没有最小元，因为$x + 1 \mathrel{R} x$。
4. 满足良基性：在一个非空的整数集中，绝对值最小的元素是极小元。
5. 满足良基性，由@prop:tfr-epsilon-well-founded可得。
6. 满足良基性。假设非空$X \subseteq A$没有极小元。取$x_0 \in X$，再取$x_1 \in X$使$x_1 \mathrel{R} x_0$，如此继续。每一步都是从有限集中做有限个选择，所以不需要选择公理：在$A$的一个固定列表中取第一个合适的点。经过$|A| + 1$步后，必有两个点重复，即$x_i = x_j$且$i < j$，于是$x_j \mathrel{R} \dots \mathrel{R} x_i$构成一个循环。
:::

::: solution exr:tfr-which-extensional
1. 满足，它是良序（@ex:tfr-extensional-examples）。
2. 满足。前驱集分别是$\emptyset$、$\{\emptyset\}$和$\{\{\emptyset\}\}$。该集合是传递的，所以这也是@ex:tfr-extensional-examples的第1部分。
3. 满足。$\{\emptyset\}$的前驱集是空集，因为$\emptyset$不在该集合中；$\{\{\emptyset\}\}$的前驱集是$\{\{\emptyset\}\}$。该集合不是传递的，所以外延关系不一定定义在传递集合上。它的坍缩把$\{\emptyset\}$映到$\emptyset$，把$\{\{\emptyset\}\}$映到$\{\emptyset\}$。
4. 不满足：$2$和$3$的前驱集都是$\{1\}$。
5. 是的：前驱集合$\emptyset$、$\{1\}$、$\{1, 2\}$和$\{1, 2, 4\}$互不相同。
:::

::: solution exr:tfr-wf-induction-proof
假设$X \ne A$。则$A \setminus X$是$A$的非空子集，它有$R$-极小元$m$。由极小性，每个$y \mathrel{R} m$都不在$A \setminus X$中，所以在$X$中。因此$\operatorname{pred}_R(m) \subseteq X$，而假设又给出$m \in X$，矛盾。

对于第二个命题，设 $X = \{x \in A : F(x) = F'(x)\}$。若 $\operatorname{pred}_R(x) \subseteq X$，则 $F \restriction \operatorname{pred}_R(x) = F' \restriction \operatorname{pred}_R(x)$，所以 $F(x) = F'(x)$ 和 $x \in X$。由命题 $X = A$。
:::

::: solution exr:tfr-descending
1. 集合$\{x_n : n \in \omega\}$非空。它的每个元素$x_n$下方都有元素$x_{n+1}$，所以它没有极小元。
2. 取$x_0 \in X$。已知$x_n \in X$，它不是极小元，所以集合$\{y \in X : y \mathrel{R} x_n\}$非空，从中取$x_{n+1}$。这一构造对每个$n$做一次选择，且每次选择都依赖于前一次。关于$\omega$的递归定理需要一个能由$x_n$给出$x_{n+1}$的函数，而ZF中并没有给出这样的函数。$A$的非空子集上的选择函数可以给出一个，第七章的依赖选择公理也可以。
3. 见@exr:tfr-which-well-founded的第6部分：在有限集中，按照固定列表取第一个合适的点。如果$R$有环，则其点的集合没有最小元。
:::

::: solution exr:tfr-iterates
1. 若$\alpha < \beta$，则$g(\alpha) < g(\beta)$且$f(g(\alpha)) < f(g(\beta))$。设$\lambda$为极限。对$\beta < \lambda$，值$g(\beta)$没有最大元，因为$g$严格递增，所以$g(\lambda) = \sup_{\beta < \lambda} g(\beta)$是极限。于是$f(g(\lambda)) = \sup_{\gamma < g(\lambda)} f(\gamma)$。每个$\gamma < g(\lambda)$都小于某个$g(\beta)$，因此$f(\gamma) < f(g(\beta))$。故$f(g(\lambda)) = \sup_{\beta < \lambda} f(g(\beta))$。
2. 由于$f(\alpha) > \alpha$且$f$递增，由对$n$的归纳得$f^{n+1}(\alpha) > f^n(\alpha)$。严格递增的序列没有最大项，所以其上确界不是序列中的项。如同@chk:tfr-normal的第3部分，它是极限。
3. $1$，$\omega + 1$，$\omega \cdot 2 + 1$，$\omega \cdot 3 + 1$。每一个$\omega \cdot k + 1$位于$\omega \cdot k$与$\omega \cdot (k + 1)$之间，因此上确界是$\omega^2 = \sup_n f^n(0)$。
4. $h^n(0) = n$，所以上确界是 $\omega$。但 $h(\omega) = \omega + 1 \ne \omega$。映射 $h$不连续，如 @ex:tfr-normal-examples所示。
:::

::: solution exr:tfr-hf-ranks
1. 在传递集$T$中，$x$的前驱就是$x$的元素（@chk:tfr-well-founded）。所以递归$\operatorname{rk}(x) = \max\{\operatorname{rk}(y) + 1 : y \in x\}$只用到了$x$及其元素的元素，依此类推。对$\in$归纳可知，在每个$T$中值都相同。
2. $0$，$1$，$2$，$2$和$3$。
3. 由归纳法：$\operatorname{rk}(0) = 0$，且$\operatorname{rk}(n + 1) = \max\{\operatorname{rk}(k) + 1 : k \le n\} = n + 1$。
4. 对$n$归纳，我们证明：$x \in H_{n+1}$当且仅当$\operatorname{rk}(x) \le n$。当$n = 0$时，$H_1 = \{\emptyset\}$，且$\emptyset$是唯一秩为$0$的集合。归纳步：$x \in H_{n+2}$意味着$x \subseteq H_{n+1}$，即$x$的每个元素的秩至多为$n$，也就是$\operatorname{rk}(x) \le n + 1$。因此$x$的秩为$n$，当且仅当$x \in H_{n+1}$且$x \notin H_n$。
:::

::: solution exr:tfr-which-normal
1. 不是正规的：它严格递增，但$f(\omega) = \omega + 2$，且$\sup_n f(n) = \omega$。
2. 是正规的：它是@ex:tfr-ordinal-sum的$\alpha \mapsto 5 + \alpha$，由@prop:tfr-recursion-unique可得。
3. 不是正规的：它严格递增，但在每个极限$f(\lambda)$处，它的值都比前面各值的上确界多1。
4. 是正规的：对每个$\alpha$都有$f(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$，如@chk:tfr-induction所示，所以$f$是恒等映射。
:::

::: solution exr:tfr-recursion-proof
1. 设$g$和$h$是定义域分别为$D$和$E$的近似。集合$D \cap E$向下封闭。对$D \cap E$上的良基关系$R$和集合$x$（满足$g(x) = h(x)$）应用@prop:tfr-well-founded-induction。若$g$和$h$在$\operatorname{pred}_R(x) \subseteq D \cap E$上一致，则$g(x) = G(x, g \restriction \operatorname{pred}_R(x)) = G(x, h \restriction \operatorname{pred}_R(x)) = h(x)$。
2. 所有向下封闭且包含$x$的$A$的子集的交集，仍向下封闭且包含$x$。称它为$\downarrow x$；它是$\{x\}$连同各$\downarrow y$（对每个$y \mathrel{R} x$）组成的集合。设$X$为具有定义域为$\downarrow x$的近似值的$x \in A$的集合。假设$\operatorname{pred}_R(x) \subseteq X$。对每个$y \mathrel{R} x$，令$g_y$为$\downarrow y$上的近似，由第1部分知它唯一。由替换公理，集合$\{g_y : y \mathrel{R} x\}$存在。它的并$h$由第1部分是函数，定义域为$\bigcup_{y \mathrel{R} x} \downarrow y$，且该定义域向下封闭。于是$g = h \cup \{(x, G(x, h \restriction \operatorname{pred}_R(x)))\}$是$\downarrow x$上的近似。所以$x \in X$，且$X = A$。
3. 由替换公理，对所有$x \in A$，在$\downarrow x$上的近似$g_x$构成一个集合。它们的并$F$由第1部分是函数，定义域为$A$。对每个$x$，$F$在包含$\operatorname{pred}_R(x)$的$\downarrow x$上与$g_x$一致，所以$F(x) = G(x, F \restriction \operatorname{pred}_R(x))$。唯一性由@exr:tfr-wf-induction-proof得到。
4. 在第二部分中，用于构造近似$g_y$的集合；在第三部分中，用于构造$g_x$的集合。每一步都把一个类函数$y \mapsto g_y$作用于一个集合。
:::

::: solution exr:tfr-fixed-point-proof
1. 若对某个$n$有$f^{n+1}(\alpha) = f^n(\alpha)$，则之后所有迭代值都等于$f^n(\alpha)$，因此$\beta = f^n(\alpha)$，它是一个不动点。否则迭代值严格递增，且$\beta$是极限（@exr:tfr-iterates）。每个$\gamma < \beta$都对某个$n$有$\gamma < f^n(\alpha)$，所以$f(\gamma) < f^{n+1}(\alpha) \le \beta$。每个$f^{n+1}(\alpha) = f(f^n(\alpha))$都是某个位于$\beta$之下的点的值。因此$\sup_{\gamma < \beta} f(\gamma) = \sup_n f^{n+1}(\alpha) = \beta$，连续性给出$f(\beta) = \beta$。
2. $\alpha = f^0(\alpha) \le \beta$设$\delta \ge \alpha$为不动点。对$n$归纳可得$f^n(\alpha) \le \delta$：若$f^n(\alpha) \le \delta$，则由$f$递增知$f^{n+1}(\alpha) \le f(\delta) = \delta$。所以$\beta \le \delta$。
3. 若$S$有最大元素，则$\sup S$就是该元素，是一个不动点。若没有，则$\mu = \sup S$是极限，且$f(\mu) = \sup_{\gamma < \mu} f(\gamma)$。每个$\gamma < \mu$都低于某个$\delta \in S$，所以$f(\gamma) < f(\delta) = \delta \le \mu$。因此$f(\mu) \le \mu$，且由@ex:tfr-increasing得$f(\mu) \ge \mu$。
4. 定义$g$分三种情况：$g(0)$是最小不动点，$\sup_n f^n(0)$；$g(\alpha + 1)$是位于$g(\alpha)$之上的最小不动点，即$\sup_n f^n(g(\alpha) + 1)$；以及$g(\lambda) = \sup_{\beta < \lambda} g(\beta)$，由第3部分得到的一个不动点。则$g$是正常的。由归纳法可知，$g(\alpha)$是第$\alpha$个不动点：每一个不动点都是$g(\alpha)$，对应某个$\alpha$，即最小的$\alpha$满足$g(\alpha) \ge$的该不动点。
:::

::: solution exr:tfr-mostowski-proof
1. 设$X$为满足$\pi(x) = \pi(y)$蕴含$x = y$的所有$x \in A$组成的集合，对每个$y \in A$。假设$\operatorname{pred}_R(x) \subseteq X$，并令$\pi(x) = \pi(y)$。若$z \mathrel{R} x$，则$\pi(z) \in \pi(x) = \pi(y)$，因此存在某个$w \mathrel{R} y$使得$\pi(z) = \pi(w)$成立。由于$z \in X$，有$z = w$，所以$z \mathrel{R} y$成立。在另一方向上，若$w \mathrel{R} y$，则$\pi(w) \in \pi(x)$，因此存在某个$z \mathrel{R} x$使得$\pi(w) = \pi(z)$成立，且$z = w$如$z \in X$所示。所以$x$与$y$具有相同的前驱，且$x = y$作为$R$是扩展等价的。因此$x \in X$，且$X = A$。
2. 若$\pi(y) \in \pi(x)$，则对某个$z \mathrel{R} x$有$\pi(y) = \pi(z)$。由第1部分可知$y = z$，所以$y \mathrel{R} x$。
3. 设$x \in A$。由于$T'$是传递的，$\sigma(x)$的每个元素都在$T'$中，所以它是$\sigma(y)$，对某个$y$；于是$y \mathrel{R} x$。反过来，$y \mathrel{R} x$给出$\sigma(y) \in \sigma(x)$。所以$\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$。这正是定义$\pi$的递归，因此由@thm:tfr-recursion-wf中的唯一性得$\sigma = \pi$，且$T' = \sigma[A] = \pi[A] = T$。
:::

::: solution exr:tfr-collapse-omega
1. 对每个$n$，$\pi(n) = n$，其像为$\omega$。由归纳法得：$\pi(n) = \{\pi(m) : m < n\} = \{m : m < n\} = n$。
2. $\pi(n) = n - 1$（$n \ge 1$），由与第1部分相同的归纳法可得。然后$\pi(0) = \{\pi(n) : n \ge 1\} = \omega$。像为$\omega \cup \{\omega\} = \omega + 1$。
3. $\pi(0, k) = k$，由第1部分。然后$\pi(1, 0) = \{\pi(0, k) : k \in \omega\} = \omega$，且对$n$归纳得$\pi(1, n) = \omega + n$，所以$\pi(1, 3) = \omega + 3$。最后$\pi(2, 0) = \omega \cup \{\omega + n : n \in \omega\} = \omega \cdot 2$，它是高于$\omega$的最小极限序数。
:::

::: solution exr:tfr-hartogs
1. $Y \subseteq X$上的良序$<$是$Y \times Y \subseteq X \times X$的子集。因此$(Y, <) \in \mathcal{P}(X) \times \mathcal{P}(X \times X)$，并且以公式“$<$是$Y$上的良序”作分离，得$W(X)$。
2. $(Y, <)$的序型是其坍缩的像，而$(Y, <)$用公式定义了这个@thm:tfr-mostowski。所以它是一个定义在$W(X)$上的类函数，替换公理给出其值的集合$h(X)$。
3. 若$(Y, <) \in W(X)$的序型为$\alpha$，则坍缩的逆是一个从$\alpha$到$Y$的双射，也就是一个单射$\alpha \to X$。反过来，单射$f : \alpha \to X$把$\alpha$的序传为其像上的良序，序型为$\alpha$。若$\beta < \alpha$且$\alpha \in h(X)$，则$f \restriction \beta$表明$\beta \in h(X)$。所以$h(X)$是序数构成的传递集，由@prop:wo-sup可知它是序数。若存在单射$h(X) \to X$，则$h(X) \in h(X)$，而这是任何序数都不满足的。
4. 设$X$是一个集合。不存在单射$h(X) \to X$，所以由假设存在单射$f : X \to h(X)$。于是$x \prec y \iff f(x) < f(y)$是$X$上的良序，因为$f[X]$是序数集。
5. 哈托格斯在策梅洛的公理系统（不含选择公理）中工作。他对每个集合都给出一个不能单射映射到该集合中的良序集。所以任意两个集合的可比性蕴含良序定理，从而蕴含选择公理。金森@kanamori2012报告说，赫森伯格告诉过他如何用终段系统来构造良序，从而避开冯·诺伊曼的序数，因为那些序数在1915年尚未定义。第6章用$h(X)$构造初始序数。
:::

::: solution exr:tfr-cantor-derived
1. $P' = \{0\}$，因为以$0$为中心的每个区间都含有点$1/n$，而每个$1/n$都有一个只含它、不含其他$P$点的区间。$P'' = \emptyset$，因为单个点没有极限点。对第二个集合，取点$1/m + 1/n$的序列，若$m$且$n$有界，则它只取有限个值。否则$m$或$n$沿某个子列不断增大，极限为某个$1/k$或$0$。每个$1/k = 1/(2k) + 1/(2k)$都在$P$中，所以$P$是闭集，且$P' = \{0\} \cup \{1/k : k \ge 1\}$。于是$P'' = \{0\}$，且$P''' = \emptyset$。
2. 导集总是闭集，闭集的交也闭。所以由归纳法，每个$P^{(\alpha)}$都是闭集。闭集$Q$的导集包含于$Q$，所以$P^{(\alpha + 1)} \subseteq P^{(\alpha)}$。对$\beta$归纳，可得$P^{(\beta)} \subseteq P^{(\alpha)}$对$\alpha \le \beta$成立：后继步骤用上一条说明，而在极限$\beta$处，集合$P^{(\beta)}$是含$P^{(\alpha)}$为其中一项的交。
3. 对$\beta \ge \alpha$归纳。若$P^{(\beta)} = P^{(\alpha)}$，则$P^{(\beta + 1)} = (P^{(\alpha)})' = P^{(\alpha)}$。在极限$\lambda > \alpha$处，满足$P^{(\beta)}$且$\alpha \le \beta < \lambda$的集合都等于$P^{(\alpha)}$，而更早的集合由第2部分都包含它。所以交集是$P^{(\alpha)}$。
4. 固定一个有有理端点的开区间列表$I_0, I_1, \dots$。令$P^{(\alpha + 1)} \ne P^{(\alpha)}$。由于$P^{(\alpha + 1)} \subseteq P^{(\alpha)}$，集合$P^{(\alpha)}$有一个点$x$不是它的极限点，且某个$I_k$与$P^{(\alpha)}$恰好交于$\{x\}$。把$\alpha$映到最小的这样的$k$。若$\alpha < \beta$都映到同一个$k$，则$I_k \cap P^{(\beta)} \subseteq I_k \cap P^{(\alpha)} = \{x\}$，所以$x \in P^{(\beta)} \subseteq P^{(\alpha + 1)}$，矛盾。因此满足$P^{(\alpha + 1)} \ne P^{(\alpha)}$的$\alpha$构成可数集。由第3部分，它们构成序数的一个初段，是一个可数序数$\alpha^*$，且$P^{(\alpha^* + 1)} = P^{(\alpha^*)}$。
5. 康托尔于1872年在他的三角级数论文中定义了导集$P^{(n)}$[@cantor1872]。要越过所有这些导集，他需要超出自然数的指标，而他的系列第五部分[@cantor1883]引入了超限数。同一篇论文命名了完美集，即满足$P' = P$的集合，并陈述了闭集是完美集与可数集之并的定理的最初形式。第4部分是这一定理的核心：$P^{(\alpha^*)}$是完美集，途中被去掉的点构成一个可数集。
:::

::: solution exr:tfr-collapse-compute
1. 秩为$a: 0$、$b: 1$、$c: 2$、$d: 2$、$e: 3$和$f: 4$。前驱集$\emptyset$、$\{a\}$、$\{b\}$、$\{a, b\}$、$\{a, c\}$和$\{d, e\}$互不相同，所以$R$是外延的。
2. $\pi(a) = \emptyset$，代码为$0$；$\pi(b) = \{\emptyset\}$，代码为$1$；$\pi(c) = \{\{\emptyset\}\}$，代码为$2$；$\pi(d) = \{\emptyset, \{\emptyset\}\}$，代码为$3$；$\pi(e) = \{\emptyset, \{\{\emptyset\}\}\}$，代码为$2^0 + 2^2 = 5$；$\pi(f) = \{\pi(d), \pi(e)\}$，代码为$2^3 + 2^5 = 40$。
3. 不是：$g$的前驱集是$\{a\}$，与$b$相同。点$g$得到的代码是$1$，即$b$的代码，所以坍缩不是单射。
:::
