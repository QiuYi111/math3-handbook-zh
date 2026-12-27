---
title: 收敛的模式
---

函数序列可以在每一点、几乎处处、一致地或在$L^p$中收敛。在$L^p$中的收敛意味着$|f_n - f|$在大部分空间上很小，但允许一个很小的不良集合移动。下一个例子说明了这一点能走多远。

## 打字机

将$[0, 1]$切成$2$半，再切成$4$四份，然后切成$8$八份，依此类推，并按此顺序列出各部分：$[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \dots$。设$f_n$为第$n$块的指示变量。@fig:lsp-typewriter表示前几块。

::: figure fig:lsp-typewriter {fig=n6-lsp-typewriter width=0.85}
打字机序列：半、四分之一和八分之一部分的指示器 $f_1, \dots, f_{14}$、$[0, 1]$，每项对应一行 $n$。这些部分反复扫过 $[0, 1]$，且逐渐变短。点 $x = 0.3$（虚线）位于每次扫过中的每一部分内。
:::

编号为 $n$ 的部件长度为 $2^{-k}$，其中 $2^k \le n + 1 < 2^{k+1}$。因此，每个 $p < \infty$ 对应一个 $\lVert f_n \rVert_p = 2^{-k/p} \to 0$。但每个 $x \in [0, 1]$ 都位于每个扫掠件中，且从第二个扫掠开始，每个扫掠件中也存在一个缺失 $x$ 的部件。因此，$f_n(x) = 1$ 和 $f_n(x) = 0$ 在无穷多个 $n$ 上成立，而 $f_n(x)$ 在任何 $x$ 上都不收敛。前几个扫掠件的 $[0, 2^{-k}]$ 给出一个子列，在每个 $x \ne 0$ 上趋于 $0$，正如 @thm:lsp-riesz-fischer 所述。

## 依测度收敛

打字机具有比$L^p$更弱的性质：$f_n$远离$0$的集合测度很小。

::: definition def:lsp-in-measure (依测度收敛)
设$f_n$和$f$为几乎处处有限函数。序列$(f_n)$**依测度收敛**于$f$，若对任意$\varepsilon > 0$，
$$ \mu \{ |f_n - f| > \varepsilon \} \to 0 \quad (n \to \infty) . $$
:::

::: proposition prop:lsp-modes (收敛的模式)
设$f_n$和$f$为几乎处处有限的函数。

1. 若对某个$1 \le p < \infty$有$\lVert f_n - f \rVert_p \to 0$，则$f_n \to f$依测度成立。
2. 若$\mu(X) < \infty$且几乎处处有$f_n \to f$，则$f_n \to f$依测度成立。
3. 若几乎处处有$f_n \to f$，且对某个$g \in L^p$有$|f_n| \le g$，并满足$p < \infty$，则$\lVert f_n - f \rVert_p \to 0$。
:::

::: proof
1. 对$|f_n - f|^p$应用马尔可夫不等式，得$\mu\{|f_n - f| > \varepsilon\} \le \varepsilon^{-p} \lVert f_n - f \rVert_p^p \to 0$。
2. 固定$\varepsilon > 0$。在$f_n \to f$成立处，当$n$充分大时，$\{|f_n - f| > \varepsilon\}$的指示函数为$0$。因此这些指示函数几乎处处趋于$0$，且都不超过$1$。由@cor:mct-bounded，它们的积分趋于$0$。
3. 则几乎处处有$|f| \le g$和$|f_n - f|^p \le 2^p g^p$。应用控制收敛定理。
:::

第2部分的逆命题不成立（打字机的情形），而子列是我们能挽回的最多结果。

::: proposition prop:lsp-riesz-subsequence (里斯子列定理)
若$f_n \to f$成立，则$(f_n)$的一个子列几乎处处收敛于$f$。
:::

::: proof
选择$n_1 < n_2 < \cdots$，使得集合$A_k = \{|f_{n_k} - f| > 2^{-k}\}$满足$\mu(A_k) < 2^{-k}$。由于$\sum_k \mu(A_k) < \infty$，博雷尔-坎特利引理（@prop:mct-borel-cantelli）说明，几乎每个$x$只属于有限多个$A_k$。对于这样的$x$，若$f$也有限，则对充分大的$k$有$|f_{n_k}(x) - f(x)| \le 2^{-k}$。
:::

## 模式的示意图

@fig:lsp-modes汇总了这些蕴含关系。一致收敛意味着在每一点都收敛；若$\mu(X) < \infty$成立，则也依$L^p$收敛，因为$\lVert f_n - f \rVert_p \le \mu(X)^{1/p} \sup |f_n - f|$。第6章中三个失去质量的序列表明其他箭头缺失。尖峰$n \mathbf{1}_{(0, 1/n)}$几乎处处收敛于$0$，也依测度收敛，但$\lVert f_n \rVert_1 = 1$。平台$\frac1n \mathbf{1}_{[0, n]}$一致收敛于$0$，但$\lVert f_n \rVert_1 = 1$。隆起$\mathbf{1}_{[n, n + 1]}$在$\mathbb{R}$上逐点收敛于$0$，但$m\{f_n > \frac12\} = 1$，因此它们不依测度收敛。打字机在$L^p$中收敛，也依测度收敛，但在任何点都不收敛。

::: figure fig:lsp-modes {fig=n6-lsp-modes width=0.95}
收敛模式。实线箭头表示蕴含关系，并标明其条件。每条带叉的箭头都不成立，其标签指明一个反例：尖峰$n \mathbf{1}_{(0, 1/n)}$、平台$\frac1n \mathbf{1}_{[0, n]}$、$\mathbb{R}$上的隆起$\mathbf{1}_{[n, n + 1]}$，以及打字机。
:::

::: check chk:lsp-modes
1. 设$f_n = \mathbf{1}_{[0, 1/n]}$定义在$[0, 1]$上。$f_n \to 0$是否几乎处处成立、依测度成立、在$L^1$中成立、在$L^\infty$中成立？
2. 求$m\{n \mathbf{1}_{(0, 1/n)} > \varepsilon\}$（其中$0 < \varepsilon < n$）
3. @prop:lsp-modes第2部分的哪个假设对$\mathbb{R}$上的隆起$\mathbf{1}_{[n, n + 1]}$不成立？
:::
