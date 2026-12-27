---
title: 用零点计算
---

$Z(t)$在@alg:anzf-sign-changes中的变号给出一张临界线零点的清单。这张清单完整吗？一对接近的零点，或一个不在临界线上的零点，都会被漏掉。计数$N(T)$回答了这个问题。

::: algorithm alg:anxf-zero-count (数出到某个高度为止的零点个数)
**输入：** 一个不是零点高度的数$T \ge 14$。

1. 设$M = 5 \sqrt T \log T$、$\sigma = 2$、$v = \zeta(2 + iT)$，且设$\alpha \in (-\frac\pi2, \frac\pi2)$为$v$的辐角。
2. 而 $\sigma > \frac12$:
   | 将$\sigma$替换为$\sigma - \frac{|v|}{2M}$，或替换为$\frac12$（如果这个更小）。
   | 设 $w = \zeta(\sigma + iT)$。将 $\frac wv$的辐角加到 $\alpha$上，并设 $v = w$。
3. 计算 $n = 1 + \frac{\vartheta(T) + \alpha}{\pi}$。

**输出：** $N(T)$，即最接近$n$的整数。
:::

对于$\frac12 \le \sigma \le 2$和$t \ge 14$我们有
$$ |\zeta'(\sigma + it)| \le 5 \sqrt t \log t . $$ {#eq:anxf-slope}
对@thm:anzf-zeta-em的公式分别关于$K = 0$和$N = \lceil t \rceil$求导。求和部分至多为$2 \sqrt N \log N$。余项至多为$(t + 2)(\log N + 2) N^{-1/2}$，其余各项都很小。所以$\zeta$每步至多变化$\frac{|v|}{2}$，$\frac wv$的实部为正，其辐角就是真实变化。在采样点之间不会隐藏变化。

```go file=examples/T3/explicit/zeros.go region=argument
sigma, v := 2.0, zeta.Zeta(complex(2, T))
angle := cmplx.Phase(v) // on the line σ = 2 the real part of ζ is positive
for M := SlopeBound(T); sigma > 0.5; steps++ {
    if steps == 1e6 {
        return 0, steps, ErrSmall
    }
    sigma = math.Max(sigma-cmplx.Abs(v)/(2*M), 0.5)
    w := zeta.Zeta(complex(sigma, T))
    angle += cmplx.Phase(w / v) // |w - v| <= |v|/2, so this is the change of the argument
    v = w
}
return angle / math.Pi, steps, nil
```

对于$T = 1000$，该程序需要$3493$步，并找到$N(1000) = 649$。$n$是整数，误差至多为$10^{-9}$。寻找变号的搜索找到$649$个零点。所以所有满足$0 < \gamma_\rho \le 1000$的零点都是单零点，并且位于临界线上。同样，第二章中高度不超过$50$的十个零点也都是如此。除了舍入之外，这是一个证明：该程序没有给出其浮点数误差的界。

## 从一张零点列表中求出质数

::: algorithm alg:anxf-psi-from-zeros (从一组零点得到 ψ)
**输入：** 一个数$x > 1$，以及前$\frac12 + i\gamma_j$个零点的高度$\gamma_1, \dots, \gamma_n$。

1. 设 $S = x - \log 2\pi - \frac12 \log(1 - x^{-2})$。
2. 对于$j = 1, \dots, n$，令$\rho = \frac12 + i\gamma_j$，并将$2 \operatorname{Re} \frac{x^\rho}{\rho}$从$S$中减去。

**输出：** $S$ 是 $\psi_0(x)$ 由 @thm:anxf-explicit 近似的值。
:::

```go file=examples/T3/explicit/psi.go region=psi
sum := x - math.Log(2*math.Pi) - math.Log(1-1/(x*x))/2
for _, g := range gammas {
    sum -= Wave(x, g)
}
return sum
```

@ex:anxf-table中的表格来自这个程序。它的误差项没有显式常数，所以该程序不能证明关于$\psi$的任何结论。用光滑权函数就可以得到证明。取$\psi(x e^u)$在$u = u_1 + \dots + u_m$上的平均值，其中每个$u_j$都取遍$[-\delta, \delta]$。@eq:anxf-truncated中的误差在这里有界，所以可以逐项取@eq:anxf-explicit的平均。这将$\rho$的项乘以$\big( \frac{\sinh \delta\rho}{\delta\rho} \big)^m$。其模至多为$\big( \frac{\cosh \delta}{\delta |\gamma_\rho|} \big)^m$，因此高度高于$T$的零点至多贡献
$$ x \, \Big( \frac{\cosh \delta}{\delta T} \Big)^m \, T \sum_{|\gamma_\rho| > T} \frac{1}{\gamma_\rho^2} . $$ {#eq:anxf-smooth-tail}
最后一个和在去掉高度高于$T$的零点之后是已知的（@exr:anxf-square-sum）。加上高度不超过$1000$的全部零点后，它小于$0.0020$。

若在$x e^{-m\delta}$与$x e^{m\delta}$之间没有素数幂，则平均值就是$\psi(x)$本身。例如，在$19$与$23$之间就没有。对于$m = 6$、$x = \sqrt{19 \cdot 23} = 20.905$以及$649$对，程序找到$\psi(x) = 19.26566$，界限为$2.5 \cdot 10^{-6}$。在$199$与$211$之间，最佳选择$m = 11$给出$0.0084$。但在$997$与$1009$之间，最佳选择$m = 2$仅得到$217$：间隙太短，无法达到$1000$的零点。要看到接近$x$的单个素数，需要零点高度略高于$x$。

同样的思路可以计算$\pi(x)$。拉加里亚斯和奥德利斯基证明，一个光滑权函数、高度接近$\sqrt x$的$\zeta$的零点或值，以及$x$附近短区间内的筛法，就足够了 [@lagariasodlyzko1987]。所需时间约为$x^{1/2}$，而使用筛法和组合方法的最佳方法约需$x^{2/3}$。普拉特用这种方法计算了$\pi(10^{24})$，并且不需要任何假设 [@platt2015]。

::: check chk:anxf-computing
1. 为何步骤@alg:anxf-zero-count必须依赖于$|\zeta(\sigma + iT)|$？
2. 寻找变号的搜索找到高度不超过$T = 100$的$27$个零点。你得出什么结论？
3. 为什么@alg:anxf-psi-from-zeros不能证明$\psi(x)$的值？
:::
