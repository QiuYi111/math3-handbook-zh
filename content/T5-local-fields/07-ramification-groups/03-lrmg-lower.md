---
title: 分岔群
---

本章其余部分中，$L/K$是完备域上的有限伽罗瓦扩张，$G$是其伽罗瓦群，残差扩张$\ell/k$是可分的。我们记作$e = e(L/K)$和$f = f(L/K)$。估值$v_K$和$v_L$已归一化，因此每个的值域都是$\mathbb{Z}$，且$\Pi$是$L$的单位元。每个$\sigma \in G$满足$v_L(\sigma(y)) = v_L(y)$，依据@cor:lext-conjugates。

::: definition def:lrmg-group (分岔群)
对于$\sigma \in G$设
$$ i_G(\sigma) = \min_{y \in \mathcal{O}_L} v_L(\sigma(y) - y) , $$ {#eq:lrmg-i}
以$i_G(1) = \infty$为准。对于一个实数$u \geq -1$，其**分岔群**的序号为$u$是
$$ G_u = \{\sigma \in G : i_G(\sigma) \geq u + 1\} . $$ {#eq:lrmg-group}
:::

::: lean def:lrmg-group
:::

如果$i \geq -1$是整数，则$G_i$由$\sigma$在所有$y \in \mathcal{O}_L$上进行$\sigma(y) \equiv y \pmod{\Pi^{i + 1}}$构成。这些是作用于$\mathcal{O}_L/\Pi^{i + 1}\mathcal{O}_L$为恒等变换的自同构。数字$i_G(\sigma)$是整数，因此$G_u = G_i$对$i - 1 < u \leq i$成立。实数$u$不产生新的群，但从@sec:lrmg-herbrand开始它们很有用。

::: proposition prop:lrmg-lower (基本性质) {lean="none: this library has only the chain of the ramification groups"}
1. 如果 $\mathcal{O}_L = \mathcal{O}_K[x]$，则 $i_G(\sigma) = v_L(\sigma(x) - x)$ 对每个 $\sigma \in G$ 成立。
2. 对于$\sigma, \tau \in G$我们有$i_G(\sigma\tau) \geq \min(i_G(\sigma), i_G(\tau))$和$i_G(\tau\sigma\tau^{-1}) = i_G(\sigma)$。
3. $G_i$是$G$的正规子群，具有$G = G_{-1} \supseteq G_0 \supseteq G_1 \supseteq \cdots$，且对所有大的$i$成立$G_i = 1$。
4. 群 $G_0$是$G$作用在$\ell$上的核。扩张 $\ell/k$是伽罗瓦扩张，其伽罗瓦群为$G/G_0 \cong \operatorname{Gal}(\ell/k)$，且$G_0 = \operatorname{Gal}(L/L_0)$与$K$在$L$中的最大无挠扩张$L_0$同构。因此$\lvert G_0 \rvert = e$。
5. 设$H$是$G$的一个子群，其不变域为$M$。则$H = \operatorname{Gal}(L/M)$的分圆群为$H_i = H \cap G_i$。
6. 设 $\sigma \in G_0$ 和 $i \geq 0$。则 $\sigma \in G_i$ 当且仅当 $\frac{\sigma(\Pi)}\Pi \in U_L^{(i)}$。
:::

::: proof
第一部分是@lem:lrmg-one-element。

*第二部分.* 我们有 $\sigma\tau(y) - y = (\sigma(\tau(y)) - \tau(y)) + (\tau(y) - y)$，和 $\tau(y) \in \mathcal{O}_L$。这证明了第一个结论。对于第二个结论，写出 $y = \tau(z)$。然后 $\tau\sigma\tau^{-1}(y) - y = \tau(\sigma(z) - z)$，且 $\tau$保持赋值。当 $y$遍历 $\mathcal{O}_L$时，$z$也遍历。

*第3部分。* 由第2部分可知，每个$G_i$对乘法和共轭都封闭。它是有限的，所以是正规子群。只有有限多个$\sigma \neq 1$，且每个都有有限的$i_G(\sigma)$。

*第4部分。* $\sigma \in G_0$表示对所有$y$都有$\sigma(y) \equiv y \pmod \Pi$。因此$G_0$是在$\ell$上作用的核。现在设$L_0$为@cor:lunr-inertia-field的域。它是$K$在$L$中的最大非分歧扩张，因此每个$\sigma \in G$都把它映到自身。于是$L_0/K$是伽罗瓦扩张。它的剩余域是$\ell$。由@cor:lunr-galois可知$\ell/k$是伽罗瓦扩张，并且$\operatorname{Gal}(L_0/K) \to \operatorname{Gal}(\ell/k)$是同构。因此$\sigma$在$\ell$上是恒等映射，当且仅当它在$L_0$上是恒等映射。$\operatorname{Gal}(L/L_0)$的阶是$[L : L_0] = e$。

*第5部分。* 数$i_H(\sigma)$的定义用的是同一个域$L$和同一个环$\mathcal{O}_L$。因此对$\sigma \in H$有$i_H(\sigma) = i_G(\sigma)$。$L/M$的剩余扩张是可分的，因为$\ell$在$k$上是可分的。

*第六部分。* 由第5部分可知，可将$K$替换为$L_0$。然后将$\mathcal{O}_L = \mathcal{O}_{L_0}[\Pi]$替换为@thm:lunr-eisenstein，而第1部分给出
$$ i_G(\sigma) = v_L(\sigma(\Pi) - \Pi) = 1 + v_L\Bigl( \frac{\sigma(\Pi)}\Pi - 1 \Bigr) . $$ {#eq:lrmg-i-uniformizer}
所以$i_G(\sigma) \geq i + 1$表示$\frac{\sigma(\Pi)}\Pi - 1$的赋值至少为$i$。
:::

群$G_0$是$L/K$的*惯性群*。对于数域，T2定义了素理想$\mathfrak{P}$的惯性群；由@thm:lext-decomposition可知，这两个群在$\mathfrak{P}$处的完备化上相等，因为完备化有相同的剩余域。下一个群也有名称。

::: definition def:lrmg-wild (野惯性群与断点)
群$G_1$是$L/K$的**野惯性群**。实数$t \geq -1$如果满足对所有$\varepsilon > 0$都有$G_t \neq G_{t + \varepsilon}$，那么它就是$L/K$在下标编号下的**分歧断点**。
:::

::: lean def:lrmg-wild
:::

所以，下标编号下的断点就是满足$\sigma \neq 1$的整数$i_G(\sigma) - 1$。断点是链中某个群仍然包含其元素的最后一处。也有人用“跳跃”这个词。

本章开头的@fig:lrmg-chain是链的一个映射。下一节证明它关于商群的结论。我们先看例子。

::: example ex:lrmg-zeta-eight (八次单位根)
设$L = \mathbb{Q}_2(\zeta_8)$。在开头我们得到$i_G(\sigma_3) = i_G(\sigma_7) = 2$和$i_G(\sigma_5) = 4$。所以
$$ G = G_0 = G_1 , \qquad G_2 = G_3 = \{1, \sigma_5\} , \qquad G_4 = 1 . $$
断点是$1$和$3$。$\sigma_5$的固定域是$\mathbb{Q}_2(\zeta^2) = \mathbb{Q}_2(i)$。由第5部分可知，扩张$L/\mathbb{Q}_2(i)$只有一个断点$3$。
:::

::: example ex:lrmg-zeta-nine (九次单位根)
设$L = \mathbb{Q}_3(\zeta)$，其中$\zeta$的阶为$9$，且$\Pi = \zeta - 1$。这个群是$(\mathbb{Z}/9)^\times$，有$6$个元素。我们有$\sigma_a(\Pi) - \Pi = \zeta(\zeta^{a - 1} - 1)$。对于$a = 4$和$a = 7$，数$\zeta^{a - 1}$的阶是$3$。由@thm:lunr-cyclotomic可知，$\zeta^{a - 1} - 1$是$\mathbb{Q}_3(\zeta_3)$的一个一致化子，并且$e(L/\mathbb{Q}_3(\zeta_3)) = 3$。因此$i_G(\sigma_4) = i_G(\sigma_7) = 3$。对于$a = 2, 5, 8$，指数$a - 1$与$3$互素，所以$i_G(\sigma_a) = 1$。$G_0, G_1, G_2, G_3$的阶是$6, 3, 3, 1$，断点是$0$和$2$。
:::

::: example ex:lrmg-quadratic-two ($\mathbb{Q}_2$的二次扩张)
七个扩张$\mathbb{Q}_2(\sqrt d)$各有一个断点。非平凡自同构把$\sqrt d$映到$-\sqrt d$。

- 对于$d = 5$，这个扩张是非分歧的。所以$G_0 = 1$，断点是$-1$。
- 对于$d = 3$和$d = 7$，数$\Pi = \sqrt d - 1$的范数是$1 - d$，即$-2$或$-6$。因此$\Pi$是一致化子。于是$\sigma(\Pi) - \Pi = -2\sqrt d$的赋值是$v_L(2) = 2$，断点是$1$。
- 对于$d = 2, 6, 10, 14$，数$\Pi = \sqrt d$是一致化子。于是$\sigma(\Pi) - \Pi = -2\sqrt d$的赋值是$3$，断点是$2$。

所以，断点反映的信息比$e$和$f$更多。把它和@fig:lunr-opening中的数$d(L)$比较。它是$0$、$2$和$3$，比断点大一。第8章会解释这一点。
:::

::: example ex:lrmg-s3 (两个具有群$S_3$的域)
设$\alpha = \sqrt[3]3$，设$\zeta$是一个$3$次单位根，且$M = \mathbb{Q}_3(\alpha, \zeta)$。对于满足$v(3) = 1$的赋值$v$，我们有$v(\alpha) = \frac13$和$v(\zeta - 1) = \frac12$。因此$\Pi = \frac{\zeta - 1}\alpha$的赋值是$\frac16$。$M$的次数是$6$。所以$M$是完全分歧的，$\Pi$是一致化子，并且$v_M = 6v$。该群是$S_3$。设$\sigma(\alpha) = \zeta\alpha$和$\sigma(\zeta) = \zeta$。那么
$$ \frac{\sigma(\Pi)}\Pi - 1 = \zeta^{-1} - 1 , \qquad v_M(\zeta^{-1} - 1) = 3 . $$
所以$\sigma \in G_3$和$\sigma \notin G_4$。对于满足$\tau(\alpha) = \alpha$和$\tau(\zeta) = \zeta^{-1}$的$\tau$，我们有$\frac{\tau(\Pi)}\Pi = \frac{\zeta^{-1} - 1}{\zeta - 1} = -\zeta^{-1}$，它在类$-1$中。所以$\tau \notin G_1$，而正规子群$G_1$不是$S_3$。因此
$$ G_0 = S_3 , \qquad G_1 = G_2 = G_3 = A_3 , \qquad G_4 = 1 . $$

现在将$3$替换为$2$：令$\alpha = \sqrt[3]2$。由@ex:lunr-splitting知，$\beta = \alpha - 2$的赋值为$\frac13$，且$\Pi = \frac{\zeta - 1}\beta$是一个一致化元。在相同的$\sigma$下，我们得到
$$ \frac{\sigma(\Pi)}\Pi - 1 = \frac\beta{\sigma(\beta)} - 1 = \frac{\alpha(1 - \zeta)}{\sigma(\beta)} . $$
它的赋值为$v_M = 6(\frac12 - \frac13) = 1$，因为现在$\alpha$是一个单位。对于$\tau$，我们再次有$\frac{\tau(\Pi)}\Pi = -\zeta^{-1}$，所以$\tau \notin G_1$。因此$G_1 = A_3$且$G_2 = 1$。这两个域的次数相同，$e$和$f$也相同，群也相同。跳变点是$0, 3$和$0, 1$。
:::

@fig:lrmg-orders比较了三个例子中的链。

::: figure fig:lrmg-orders {fig=t5-lrmg-orders width=0.95}
$G_u$作为$u$的函数，在三个域中的值：$\mathbb{Q}_2(\zeta_8)$、$\mathbb{Q}_3(\zeta_9)$以及$x^3 - 3$在$\mathbb{Q}_3$上的分裂域。每个函数在断点之间保持不变，而在断点处仍保持较大的值。
:::

::: check chk:lrmg-lower
1. 求$\mathbb{Q}_2(\sqrt5, \sqrt3)$的链$G_i$。利用$\sqrt3 - 1$是该域的一个一致化元。
2. 设$L/K$是次数为$2$的全分歧扩张，其一致化元为$\Pi$，且$\Pi + \sigma(\Pi) = a$。证明跳变点是$v_L(a - 2\Pi) - 1$。
3. 为什么@prop:lrmg-lower的第6部分需要$\sigma \in G_0$？请给出一个$\sigma \notin G_0$，并使用$\sigma(\Pi) = \Pi$。
:::
