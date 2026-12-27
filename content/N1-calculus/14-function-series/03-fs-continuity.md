---
title: 连续函数的均匀极限
---

幂函数$x^n$在$[0, 1]$上连续，但其逐点极限不连续。由@ex:fs-uniform可知，该收敛不是一致收敛。这并非偶然：一致极限不可能出现跳跃，因为在跳跃附近，某些$f_n$必须跟随跳跃，而$f_n$是连续的。

::: theorem thm:uniform-limit-continuous (连续函数的均匀极限)
设$f_n \to f$在$D$上一致成立，且每个$f_n$在$a \in D$处连续。则$f$在$a$处连续。特别地，连续函数在$D$上的均匀极限在$D$上连续。
:::

::: proof
设 $\varepsilon > 0$。选取 $n$，使得对所有 $x \in D$都有 $|f_n(x) - f(x)| < \varepsilon/3$。由于 $f_n$在 $a$（@def:continuous-at）处连续，存在一个 $\delta > 0$，使得对所有 $x \in D$，只要 $|x - a| < \delta$成立，则有 $|f_n(x) - f_n(a)| < \varepsilon/3$。对于这样的 $x$，
$$ |f(x) - f(a)| \le |f(x) - f_n(x)| + |f_n(x) - f_n(a)| + |f_n(a) - f(a)| < \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} = \varepsilon . $$
:::

::: lean thm:uniform-limit-continuous
:::

这个证明用到同一个函数$f_n$，它在$x$处接近$f$，同时在$a$处也接近它。逐点收敛对$x$给出一个$n$，对$a$也许给出另一个$n$，于是这一步就失败了。用@eq:fs-two-orders的语言说，一致收敛使我们能交换$\lim_{x \to a}$和$\lim_{n \to \infty}$：两种次序都得到$f(a)$。

::: corollary cor:fs-jump-not-uniform (非均匀收敛的判别法)
若连续函数在$f_n$上于$D$上逐点收敛到一个在$D$上不连续的函数，则收敛不是一致的。
:::

::: proof
如果它是均匀的，极限将由@thm:uniform-limit-continuous保证连续。
:::

例如，$f_n(x) = 1/(1 + nx^2)$在$[-1, 1]$上于 0 处趋于 1，在其他点趋于 0，所以收敛不是一致的。推论之逆不成立。@ex:fs-uniform的隆起$h_n$是连续的，极限 0 也是连续的，但这种收敛不是一致的。

一个额外条件在闭有界区间上给出了逆命题：序列必须在每一点上是单调的。例如，定义多项式为
$$ p_0(x) = 0 , \qquad p_{n+1}(x) = p_n(x) + \tfrac12\big(x - p_n(x)^2\big) . $$ {#eq:fs-sqrt-iteration}
所以 $p_1(x) = x/2$ 和 $p_2(x) = x - x^2/8$。我们断言 $0 \le p_n(x) \le p_{n+1}(x) \le \sqrt x$ 对于 $x \in [0, 1]$ 成立。假设 $0 \le p_n(x) \le \sqrt x$。那么 $x - p_n(x)^2 \ge 0$，因此 $p_{n+1}(x) \ge p_n(x)$，并且
$$ \sqrt x - p_{n+1}(x) = \big(\sqrt x - p_n(x)\big)\Big(1 - \tfrac12\big(\sqrt x + p_n(x)\big)\Big) \ge 0 , $$
由于$\sqrt x + p_n(x) \le 2$。由$p_0 = 0$归纳可得该结论。在每一$x$处，序列递增且有界，因此其极限为$L \ge 0$，依据@thm:monotone-convergence，而@eq:fs-sqrt-iteration给出$L = L + \tfrac12(x - L^2)$，所以$L = \sqrt x$。收敛是单调的，极限$\sqrt x$是连续的。@fig:fs-dini说明了这一点，同时还有起伏$h_n$，这些起伏在$n$上不是单调的。

::: figure fig:fs-dini {fig=n1-dini width=1}
(a)@eq:fs-sqrt-iteration按$\sqrt x$迭代所得的多项式$p_1$、$p_2$、$p_4$和$p_8$（灰色实线）。在每一点，它们都随$n$增大而增大。它们在$[0, 1]$上的最大误差分别为$0.5$、$0.2590$、$0.1336$和$0.0681$，所以收敛是一致的。(b) 当$n = 2$、$5$和$20$时，隆起$h_n(x) = nx/(1 + n^2x^2)$。每条在$1/n$处取得峰值$\tfrac12$。它们在每一点都趋于 0，但不是单调的，也不是一致的。
:::

::: proposition prop:fs-dini (迪尼定理)
设$f_n$和$f$在$[a, b]$上连续，对所有$n$和所有$x \in [a, b]$有$f_n(x) \le f_{n+1}(x)$，且$f_n \to f$在$[a, b]$上逐点成立。则$f_n \to f$在$[a, b]$上一致成立。当对所有$n$和$x$有$f_n(x) \ge f_{n+1}(x)$时，结论同样成立。
:::

::: proof
填入$g_n = f - f_n$。每一个$g_n$都是连续的，$g_n \ge g_{n+1}$，并在每个$x$处满足$g_n(x) \to 0$。此外$g_n \ge 0$：对于$m \ge n$，我们有$f_n(x) \le f_m(x)$，而@prop:limit-preserves-le与$m \to \infty$结合得到$f_n(x) \le f(x)$。由@thm:extreme-value可知，每一个$g_n$在某点$x_n \in [a, b]$处取得最大值$M_n = \lVert g_n \rVert$。序列$(M_n)$是递减的，因为$g_{n+1} \le g_n$，且它从下方被0所限制。假设$M_n \not\to 0$。那么存在一个$\varepsilon > 0$，使得对所有$n$都有$M_n \ge \varepsilon$。由@thm:bolzano-weierstrass可知，某个子列$(x_{n_k})$收敛于某个$c$，且$c \in [a, b]$由@prop:limit-preserves-le得出。固定$m$。对于所有$k$，当$n_k \ge m$时，
$$ g_m(x_{n_k}) \ge g_{n_k}(x_{n_k}) = M_{n_k} \ge \varepsilon . $$
设 $k \to \infty$。由于 $g_m$ 连续，由 $g_m(x_{n_k}) \to g_m(c)$ 得 @cor:cont-sequential，因此有 $g_m(c) \ge \varepsilon$。此式对每一个 $m$ 成立，与 $g_m(c) \to 0$ 相矛盾。故有 $M_n \to 0$，且收敛为一致收敛，由 @prop:fs-uniform-norm 可知。对于单调递减序列，将其应用于 $-f_n$。
:::

所以$p_n \to \sqrt x$在$[0, 1]$上一致成立。这对以后有重要后果。对于$t \in [-1, 1]$，我们有$t^2 \in [0, 1]$，因此多项式$q_n(t) = p_n(t^2)$满足$\lVert q_n - |t| \rVert_{[-1, 1]} = \lVert p_n - \sqrt x \rVert_{[0, 1]} \to 0$。函数$|t|$有一个角点，它是多项式的均匀极限。@sec:fs-approximation证明了这一点对每一个连续函数都成立。

::: pitfall pit:fs-dini-hypotheses
@prop:fs-dini的每一个假设都是必需的。$x^n$在$[0, 1]$上的幂次在每一点都递减，但极限不连续。在$[0, 1)$上，相同的幂次递减至连续极限0，但区间不闭，且收敛不一致。在$h_n$上的拱形在$[0, 1]$上具有闭区间上的连续极限，但在$n$上并非单调递减：$h_5(0.1) > h_2(0.1)$和$h_5(0.5) < h_2(0.5)$。
:::

::: check chk:fs-continuity
1. 一个在$[0, 1]$上连续函数的序列能否一致收敛到在$[0, \tfrac12)$上为0、在$[\tfrac12, 1]$上为1的函数？
2. $\dfrac{x^n}{1 + x^n}$在$[0, 1]$上是否一致收敛？
3. 用@prop:fs-dini证明$f_n(x) = x/n$在$[0, 1]$上一致趋于0，并计算$\lVert f_n \rVert_{[0, 1]}$。
:::
