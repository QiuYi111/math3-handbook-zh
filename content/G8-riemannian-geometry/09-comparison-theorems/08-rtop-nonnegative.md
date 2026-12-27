---
title: 非负曲率
---

对于 $K \ge k > 0$，基本群是有限的（@thm:svar-bonnet-myers）。对于 $K \ge 0$，基本群可以是无限的，例如平直环面。但它不会很复杂。

## 短生成元

::: theorem thm:rtop-gromov-generators (格罗莫夫)
设 $M$ 为完备连通的黎曼流形，维数为 $n \ge 2$，且 $K \ge 0$。则 $\pi_1(M)$ 至多由 $3^n$ 个元素生成。
:::

::: proof
*计划：依次选取覆叠变换群的生成元，每次都取尽可能短的。由 Toponogov 定理，它们之间的夹角至少为 $60°$。*

*选择。* 设 $\pi \colon \tilde{M} \to M$ 为万有覆叠（@thm:covr-universal），其度量使 $\pi$ 成为局部等距。它是完备的（@cor:hori-covering-complete），且满足 $K \ge 0$。覆叠变换群 $\Gamma$ 由等距组成，且同构于 $\pi_1(M)$（@thm:covr-deck-group）。固定 $\tilde{p} \in \tilde{M}$，并令 $|g| = d(\tilde{p}, g\tilde{p})$。当 $g$ 不同时，点 $g\tilde{p}$ 也不同，且这些点构成 $\pi$ 的一个纤维，该纤维是闭的且离散的。闭球是紧的，因此每个球中只包含有限多个这样的点。选取使 $|g_1|$ 最小的 $g_1 \ne 1$。若 $g_1, \dots, g_j$ 不能生成 $\Gamma$，则在所有不属于由 $g_1, \dots, g_j$ 生成的子群的元素中，选取使 $|g_{j+1}|$ 最小的 $g_{j+1}$。这些 $g_j$ 称为**短生成元**。

*夹角。* 设 $i < j$。则 $|g_i| \le |g_j|$。元素 $g_i^{-1} g_j$ 也不在 $g_1, \dots, g_{j-1}$ 生成的子群中。因此 $d(g_i\tilde{p}, g_j\tilde{p}) = |g_i^{-1} g_j| \ge |g_j|$。设 $v_i$ 为从 $\tilde{p}$ 到 $g_i \tilde{p}$ 的单位速度最短测地线的初始向量，$\alpha$ 为 $v_i$ 与 $v_j$ 之间的夹角。由 @thm:rtop-toponogov 取 $k = 0$
$$ |g_j|^2 \le |g_i|^2 + |g_j|^2 - 2|g_i| |g_j| \cos\alpha . $$ {#eq:rtop-sixty}
所以 $\cos\alpha \le \frac{|g_i|}{2|g_j|} \le \frac12$，且 $|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$。

*计数。* 设已选出 $m$ 个元素。以 $v_1, \dots, v_m$ 为中心、半径为 $\frac12$ 的开球在 $T_{\tilde{p}}\tilde{M}$ 中两两不交，并且都包含在以 $0$ 为中心、半径为 $\frac32$ 的球中（@fig:rtop-generators）。比较体积：$m \, (\frac12)^n \le (\frac32)^n$，所以 $m \le 3^n$。因此选择会停止，此时 $g_j$ 生成 $\Gamma$。
:::

::: figure fig:rtop-generators {fig=g8-rtop-generators width=1.0}
(a) 由 $(1, 0)$ 和 $(0.3, 1.1)$ 生成的格，及其短生成元 $g_1$ 和 $g_2$。三角形的第三条边不短于 $g_2$，所以在 $0$ 处、等于 $74.74°$ 的角至少为 $60°$。(b) $n = 2$ 的计数：以单位向量为中心、半径为 $\frac12$ 的圆，当向量之间的夹角为 $60°$ 时互不重叠，并且都在半径为 $\frac32$ 的圆内。
:::

::: example ex:rtop-lattices (平直环面)
设 $M = \mathbb{R}^n/\Lambda$，带有格 $\Lambda$ 和 $\tilde{p} = 0$。则 $\Gamma = \Lambda$，$|g|$ 是通常的长度，而 $g_1$ 是 $\Lambda \setminus \{0\}$ 的最短向量。对于 $\Lambda = \mathbb{Z}^n$，除符号和顺序外，我们得到标准基。对于 $\mathbb{R}^3$ 中的十个随机格，我们的程序各找到三个短生成元，它们之间最小的夹角介于 $63.75°$ 和 $87.69°$ 之间。

短生成元的个数可以多于 $n$。在 $\mathbb{R}^4$ 中，设 $\Lambda$ 由 $\mathbb{Z}^4$ 和 $h = \frac12(1, 1, 1, 1)$ 生成。则 $\Lambda \setminus \{0\}$ 中所有向量的长度至少为 $1$。因此可以选取 $e_1, e_2, e_3, e_4$。它们只能生成 $\mathbb{Z}^4$，而我们可以取 $h$ 作为第五个。它与每个 $e_i$ 的夹角都是 $60°$。
:::

## 三个不加证明的结论

*灵魂。* Cheeger 和 Gromoll 证明了以下结论 [@cheegergromoll1972]。设 $M$ 是完备、连通且非紧的，且 $K \ge 0$。则 $M$ 有一个紧致无边的全测地子流形 $S$，称为*灵魂*，且 $M$ 微分同胚于 $S$ 的法丛。在平直圆柱面上，每条闭测地线 $S^1 \times \{s\}$ 都是一个灵魂。Perelman 证明了：若 $K > 0$ 在 $M$ 的某一点处对所有平面都成立，则 $S$ 是一个点，因而 $M$ 微分同胚于 $\mathbb{R}^n$ [@wilking2006，第 3 节]。该定理证明的第一步是 @exr:rtop-horoball。

*Betti 数。* 设 $M$ 完备连通，维数为 $n$，且 $K \ge 0$；设 $F$ 是一个域。Gromov 证明了所有 $H_i(M; F)$ 的维数之和至多为某个数 $C(n)$ [@gromov1981]。因此，若把过多份 $\mathbb{C}P^2$ 作连通和，就不可能带有满足 $K \ge 0$ 的度量。其证明用到了距离函数的临界点和 Toponogov 定理。

*里奇曲率。* 设$M$是完备流形，且仅满足$\operatorname{Ric} \ge 0$。米尔诺猜想$\pi_1(M)$是有限生成的。布鲁、纳伯和塞莫拉发现了一个维数为$7$的完备流形，满足$\operatorname{Ric} \ge 0$和$\pi_1(M) = \mathbb{Q}/\mathbb{Z}$[@bruenabersemola2025]。该群不是有限生成的，因此@thm:rtop-gromov-generators对$\operatorname{Ric}$不成立。

::: check chk:rtop-nonnegative
1. 设$M$是维数为$2$的完备、连通、平坦流形。对于平面、圆柱面和环面，$\pi_1(M)$最多可以有多少个短生成元？
2. 证明中哪里用到了$g_j$是选取为尽可能短的这个条件？
3. 为什么证明要用万有覆盖，而不使用$M$中的环路？
:::
