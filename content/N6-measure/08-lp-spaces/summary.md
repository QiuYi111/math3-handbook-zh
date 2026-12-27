---
title: 本章小结
---

- 对于 $1 \le p < \infty$，$f$ 的大小为 $\lVert f \rVert_p = (\int |f|^p \, d\mu)^{1/p}$，而 $\lVert f \rVert_\infty$ 是 $|f|$ 的本质上确界（@def:lsp-norm，@def:lsp-ess-sup）。空间 $L^p(\mu)$ 由满足 $\lVert f \rVert_p < \infty$ 的函数组成，其中两个函数若几乎处处相等就视为同一个函数（@def:lsp-space）。在计数测度下，它就是 $\ell^p$。
- 对于互为共轭的 $p$ 和 $q$，其中 $1 < p < \infty$，杨氏不等式 $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ 给出霍尔德不等式 $\int |fg| \le \lVert f \rVert_p \lVert g \rVert_q$，并由它得到闵可夫斯基不等式 $\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$（@prop:lsp-young-ab，@thm:lsp-holder，@thm:lsp-minkowski）。延森不等式对概率测度成立（@prop:lsp-jensen）。在有限测度空间上，当 $p < r$ 时有 $L^r \subseteq L^p$，且 $\ell^p \subseteq \ell^r$（@prop:lsp-inclusions）。
- 每一个$L^p$都是完备的，一个在$L^p$中收敛的序列有一个子列几乎处处收敛（@thm:lsp-riesz-fischer）。对于$p < \infty$，简单函数、阶梯函数和具有紧支集的连续函数在$L^p(\mathbb{R}^n)$中是稠密的，且平移是连续的（@thm:lsp-dense，@prop:lsp-translation）。
- 在 $L^p$ 中收敛推出依测度收敛；在有限测度空间上，几乎处处收敛也推出依测度收敛。依测度收敛可以得到一个几乎处处收敛的子列；而几乎处处收敛且有 $L^p$ 中的控制函数，则推出在 $L^p$ 中收敛。打字机、尖峰、平台和逃逸的鼓包这些例子表明，一般情况下其他单向蕴含都不成立（@def:lsp-in-measure，@prop:lsp-modes，@prop:lsp-riesz-subsequence）。
- $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$（@prop:lsp-young-convolution）。光滑化函数 $\varphi_\varepsilon$ 使 $g$ 变光滑，并且当 $p < \infty$ 时，在 $L^p$ 中有 $g * \varphi_\varepsilon \to g$（@def:lsp-mollifier，@prop:lsp-mollify，@alg:lsp-mollify）。
- $L^2$是希尔伯特空间。每个点在非空闭凸集内都有且仅有一个最近点（@thm:lsp-projection），且$L^2$上的每一个有界线性泛函都是$f \mapsto \langle f, g \rangle$（@prop:lsp-l2-functional）。
- $L^p(\mathbb{R}^n)$（其中 $p < \infty$）中的集合族完全有界，当且仅当它一致有界、其平移一致接近且其尾部一致小（@thm:lsp-kolmogorov-riesz）。
- 在概率空间上，范数 $\lVert X \rVert_p$ 随 $p$ 增大，依概率收敛就是依测度收敛，而弱大数定律是 $L^2$ 中的收敛（@sec:lsp-link-p1）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert f \rVert_p$ | $f$ 的 $L^p$ 范数，其中 $1 \le p \le \infty$ | @sec:lsp-norms |
| $\operatorname*{ess\,sup} \lvert f \rvert$ | $\lvert f \rvert$的本质上确界 | @sec:lsp-norms |
| $L^p(\mu)$ | 满足 $\lVert f \rVert_p < \infty$ 的函数构成的空间，几乎处处相等视为同一个函数 | @sec:lsp-norms |
| $\tau_h f$ | 平移函数 $x \mapsto f(x + h)$ | @sec:lsp-dense |
| $\varphi_\varepsilon$ | 光滑化函数 $\varepsilon^{-n} \varphi(x / \varepsilon)$ | @sec:lsp-convolution |
| $\langle f, g \rangle$ | $L^2(\mu)$ 中的内积 $\int f g \, d\mu$ | @sec:lsp-hilbert |
