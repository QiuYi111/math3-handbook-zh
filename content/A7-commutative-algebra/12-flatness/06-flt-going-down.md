---
title: 往下走与维数
---

第5章定义了扩张中的“向下传递”（going down）性质 $A \subseteq B$（@def:intx-lying-over）。对于任意环映射 $\varphi : A \to B$，我们以同样的方式说，$B$ 中的一个素理想 $\mathfrak{q}$ 覆盖了 $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$。映射 $\varphi$ 具有向下传递性质，当且仅当满足以下条件：对于 $A$ 中的素理想 $\mathfrak{p}' \subseteq \mathfrak{p}$ 和覆盖 $\mathfrak{p}$ 的 $B$ 中的素理想 $\mathfrak{q}$，存在 $B$ 中的一个素理想 $\mathfrak{q}' \subseteq \mathfrak{q}$ 覆盖 $\mathfrak{p}'$。在 @thm:intx-going-down 中，这一性质源于基础环的整闭性。平坦性则在无需对环附加任何条件的情况下赋予了这一性质。

::: theorem thm:flt-going-down (平坦映射具有“向下”性质)
每个平坦环映射 $\varphi : A \to B$ 都具有“向下”性质。更一般地，设 $\mathfrak{p}_0 \subseteq \mathfrak{p}_1 \subseteq \dots \subseteq \mathfrak{p}_n$ 是 $A$ 中的素理想，$\mathfrak{q}_n$ 是 $B$ 中位于 $\mathfrak{p}_n$ 之上的素理想。则对所有 $i$，存在 $B$ 中的素理想 $\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$，满足 $\mathfrak{q}_i$ 位于 $\mathfrak{p}_i$ 之上。
:::

::: proof
设 $\mathfrak{p}' \subseteq \mathfrak{p}$，且 $\mathfrak{q}$ 位于 $\mathfrak{p}$ 之上。由 @prop:flt-base-change 的第 3 部分，局部同态 $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ 是平坦的。由 @cor:flt-local-faithful，它在谱上是满射。所以 $B_{\mathfrak{q}}$ 的某个素理想位于 $\mathfrak{p}'A_{\mathfrak{p}}$ 之上。由 @thm:lclz-prime-correspondence，对 $B$ 的某个素理想 $\mathfrak{q}' \subseteq \mathfrak{q}$，它是 $\mathfrak{q}'B_{\mathfrak{q}}$。复合映射 $A \to A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ 和 $A \to B \to B_{\mathfrak{q}}$ 相同。分别收缩，得到 $\varphi^{-1}(\mathfrak{q}') = \mathfrak{p}'$。对于链，先对 $\mathfrak{p}_{n - 1} \subseteq \mathfrak{p}_n$ 和 $\mathfrak{q}_n$ 应用这一步，再对 $\mathfrak{p}_{n - 2} \subseteq \mathfrak{p}_{n - 1}$ 和新得到的素理想应用，依此类推（@fig:flt-going-down）。
:::

::: lean thm:flt-going-down
:::

::: figure fig:flt-going-down {fig=a7-flt-going-down width=0.8}
平坦映射 $k[t] \to k[x, y]$（其中 $t \mapsto xy$）的“向下”性质。下面给出链 $(0) \subset (t)$，以及位于 $(t)$ 之上的素理想 $\mathfrak{q}_1 = (x, y)$。空心点是“向下”性质给出的素理想 $\mathfrak{q}_0 = (0)$，虚线表示新的包含关系。
:::

“向下”性质不蕴含平坦性，即使对整环间的有限映射也如此（@exr:flt-cusp）。

## 维数公式

::: proposition prop:flt-dimension-formula (平坦局部同态的维数)
设 $\varphi : (A, \mathfrak{m}) \to (B, \mathfrak{n})$ 是诺特局部环之间的局部同态。若 $\varphi$ 具有“向下”性质，特别地，若 $\varphi$ 是平坦的，则
$$ \dim B = \dim A + \dim B/\mathfrak{m}B . $$ {#eq:flt-dimension}
:::

::: proof
由 @prop:kpit-fibre-dimension，不等式 $\le$ 对每个诺特局部环之间的局部同态都成立。对于 $\ge$，令 $d = \dim A$ 和 $e = \dim B/\mathfrak{m}B$。两者都是有限的（@cor:kpit-local-finite），且由 $\mathfrak{m}B \subseteq \mathfrak{n}$ 得 $B/\mathfrak{m}B \neq 0$。因此存在 $B$ 中由包含 $\mathfrak{m}B$ 的素理想组成的链 $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_e$。素理想 $\varphi^{-1}(\mathfrak{q}_0)$ 包含 $\mathfrak{m}$，所以它是 $\mathfrak{m}$。设 $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_d$ 是 $A$ 中长度为 $d$ 的素理想链。它终止于 $\mathfrak{p}_d = \mathfrak{m}$。利用“向下”性质，从位于 $\mathfrak{p}_d$ 之上的 $\mathfrak{q}_0$ 出发，存在素理想 $\mathfrak{q}'_0 \subseteq \dots \subseteq \mathfrak{q}'_{d - 1} \subseteq \mathfrak{q}_0$，满足 $\mathfrak{q}'_i$ 位于 $\mathfrak{p}_i$ 之上。所有包含关系都是严格的，因为收缩得到的素理想不同。于是
$$ \mathfrak{q}'_0 \subsetneq \dots \subsetneq \mathfrak{q}'_{d - 1} \subsetneq \mathfrak{q}_0 \subsetneq \mathfrak{q}_1 \subsetneq \dots \subsetneq \mathfrak{q}_e $$
长度为 $d + e$，所以 $\dim B \ge d + e$。
:::

::: lean prop:flt-dimension-formula
:::

@fig:flt-dimension 展示了族 $xy = t$ 的维数公式。

::: figure fig:flt-dimension {fig=a7-flt-dimension width=0.85}
原点处族的维数公式$xy = t$。总空间：平面，维数为$2$，以两条坐标轴作为$t = 0$上的纤维。底空间：$t$线，维数为$1$。原点处的纤维维数为$1$，且$2 = 1 + 1$。
:::

这是第7章未解决的等号情形。对诺特环的平坦映射 $A \to B$，它在每个素理想处都成立。若 $\mathfrak{q}$ 位于 $\mathfrak{p}$ 之上，则由 @prop:flt-base-change 和 @prop:lclz-height，
$$ \operatorname{ht}(\mathfrak{q}) = \operatorname{ht}(\mathfrak{p}) + \dim B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} . $$ {#eq:flt-height}

::: example ex:flt-dimension (闭点处的三个映射)
1. 对于 $k[t]_{(t)} \to k[x, y]_{(x, y)}$（其中 $t \mapsto xy$），纤维环是 $k[x, y]_{(x, y)}/(xy)$，维数为 $1$，且 $2 = 1 + 1$。由 @eq:flt-xy-basis，该映射是平坦的。
2. 在原点处对 @eq:flt-blow-up 作爆破时，纤维环是 $k[u]_{(u)}$，维数为 $1$，且 $2 < 2 + 1$。所以 $k[x, y] \to k[x, u]$ 不是平坦的。该映射甚至不具有“向下”性质。素理想 $(x)$ 在 $k[x, y]$ 中，且包含于 $(x, y)$；而 $(x, u)$ 位于 $(x, y)$ 之上。但 $k[x, u]$ 中一个包含 $x$ 的素理想也包含 $xu$，即 $y$ 的像。所以 $k[x, u]$ 中没有素理想位于 $(x)$ 之上。
3. 对于 $k[x^2, x^3] \to k[x]$ 的原点，纤维环是 $k[x]/(x^2)$，维数为 $0$，且 $1 = 1 + 0$。公式成立，但映射不是平坦的（@exr:flt-cusp）。
:::

第三个映射说明，该公式只是平坦性的必要条件，不是充分条件。

::: check chk:flt-going-down
1. 对 $\mathbb{Z}_{(p)} \to \mathbb{Z}_{(p)}[x]_{(p, x)}$ 验证 @eq:flt-dimension。
2. 设 $A \to B$ 是诺特局部环之间的平坦局部同态，且 $\mathfrak{m}B = \mathfrak{n}$。比较它们的维数。
3. $\mathbb{Z} \to \mathbb{Z}/2$ 是否具有“向下”性质？
:::
