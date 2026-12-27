---
title: 练习
---

::: exercise exr:lcdv-teichmuller-seven {level=1}
计算模 $7^3$下 $\mathbb{Z}_7$中的 Teichmüller 代表元 $[3]$，并给出其前三位数字。$[3]^3$是多少？
:::

::: exercise exr:lcdv-ten {level=1}
对每个$n \geq 0$，$3$在$10^{3^n} - 1$中的指数是多少？这说明$\frac1{3^{n + 2}}$的十进制数字有什么规律？
:::

::: exercise exr:lcdv-squares-five {level=1}
求$\mathbb{Q}_5^\times$模平方的代表元。$-1$、$3$、$30$和$\frac{4}{45}$分别属于哪些类？
:::

::: exercise exr:lcdv-cubes-seven {level=1}
$\mathbb{Q}_7^\times$中的立方构成的子群的指数是多少？给出所有类的代表元。
:::

::: exercise exr:lcdv-log-two {level=2}
1. 证明：$\mathbb{Q}_2$上的对数把$1 + 4\mathbb{Z}_2$双射到$4\mathbb{Z}_2$。
2. $1 + 2\mathbb{Z}_2$的像是什么？一个点的原像有多少个元素？
:::

::: exercise exr:lcdv-exp-p {level=2}
证明对每个素数$p \geq 5$都有$\exp(p) \equiv 1 + p + \frac{p^2}2 \pmod{p^3}$。$\exp(3)$在$\mathbb{Q}_3$中模$27$等于多少？
:::

::: exercise exr:lcdv-roots-of-unity {level=2}
求$\mathbb{Q}_2$和$\mathbb{Q}_3$中的所有单位根。对哪些素数$p$和$l$，$\mathbb{Q}_p^\times$中的$\mathbb{Q}_p$含有阶为$l$的元素？
:::

::: exercise exr:lcdv-teichmuller-sum {level=2}
设$K$是特征$0$的局部域，$p$为奇数；设$a, b \in k$使得$a$、$b$和$a + b$都不为$0$。

1. 证明$[-a] = -[a]$，并证明$\mathbb{Z}_5$中$[1] + [2] \neq [3]$。
2. 证明$\mathbb{Z}_7$中$[1] + [2] = [3]$。
3. 证明$[a] + [b] = [a + b]$成立当且仅当$b/a$在$k^\times$中的阶为$3$。再与复数的绝对值比较。
:::

::: exercise exr:lcdv-binomial {level=2}
设$u \in U_K^{(1)}$，其中$k$的特征为$p$；设$a \in \mathbb{Z}_p$。令$\binom an = \frac{a(a - 1) \cdots (a - n + 1)}{n!}$。

1. 证明$\binom an \in \mathbb{Z}_p$，并证明$u^a = \sum_{n \geq 0} \binom an(u - 1)^n$。
2. 用这个级数在$\mathbb{Z}_5$中计算$6^{1/2}$模$125$，并检验结果。
:::

::: exercise exr:lcdv-finite-index {level=2}
设$K$是特征$0$的局部域。证明$U_K$中每个有限指数的子群都是开子群，$K^\times$中也是如此。
:::

::: exercise exr:lcdv-finite-index-p {level=3}
设$K = \mathbb{F}_q((t))$。证明$U_K^{(1)}$有一个指数为$p$的子群，且它不是开子群。对模$p$次幂的商群，用$\mathbb{F}_p$上的线性代数。
:::

::: exercise exr:lcdv-iwasawa-log {level=3}
设$K$为特征为$0$的局部域，且设$\lambda \in K$。

1. 证明恰有一个同态$\log_\lambda: K^\times \to K$，它在$U_K^{(1)}$上就是对数的值，且满足$\log_\lambda(p) = \lambda$。
2. 求$\log_0$的核。
3. 在$\mathbb{Q}_5$中计算$\log_0(10)$模$25$。
:::

::: exercise exr:lcdv-degree-p {level=3}
设$p$为奇素数，$\alpha$和$\beta$是$\mathbb{Q}_p$的某个扩张中的元素，满足$\alpha^p = 1 + p$和$\beta^p = p$。

1. 证明$\mathbb{Q}_p(\alpha)$和$\mathbb{Q}_p(\beta)$在$\mathbb{Q}_p$上的次数为$p$。
2. 证明这些域在$\mathbb{Q}_p$上不同构。添入$p$次单位根，用库默尔理论，再取范数。
:::

::: exercise exr:lcdv-gaussian-units {level=3}
设$K = \mathbb{Q}_2(i)$，其统一化元为$\pi = 1 + i$。

1. 证明 $U_K = U_K^{(1)} \cong \mathbb{Z}/4 \times \mathbb{Z}_2^2$。
2. 证明单位平方在$U_K$中的指数为$8$，且$U_K^{(5)}$由平方数构成。
3. 证明每个单位都能写成$i^a(2 + i)^b5^c$的形式，其中$a \in \mathbb{Z}/4$和数对$b, c \in \mathbb{Z}_2$都是唯一的。
:::

::: exercise exr:lcdv-other-coefficient-field {level=3}
1. 设$k = \mathbb{Q}(s)$，其中$s$为不定元。找出$k[[t]]$的一个不同于常数级数域的代表元域。
2. 设$k$在$\mathbb{Q}$上代数。证明$k[[t]]$只有一个代表元域。
:::

::: exercise exr:lcdv-leopoldt {level=4 source=washington1997}
设$F$为实二次数域，$E$为其整数环的单位群，$p$为素数。设$E_1 \subseteq E$为这样的单位构成的子群：对于$F$的每个位于$p$上方的地方$v$，该单位都属于$U_v^{(1)} = U_{F_v}^{(1)}$。Leopoldt 关于$F$和$p$的猜想指出，$E_1$在$\mathbb{Z}_p$-模$\prod_{v \mid p} U_v^{(1)}$中的闭包的$\mathbb{Z}_p$-秩，等于$E$的$\mathbb{Z}$-秩。

1. 证明$E_1$在$E$中具有有限指数。
2. 设 $\varepsilon \in E_1$ 与 $\varepsilon \neq \pm1$。证明 $\log\varepsilon \neq 0$ 在 $F_v$ 中成立，并证明此情形下的猜想。
3. 对于单位群$E$的秩为$2$的数域，关于$\varepsilon_1, \varepsilon_2 \in E_1$，你必须证明什么陈述？为什么第 2 部分的论证不能给出它？
:::

::: exercise exr:lcdv-compute-index {level=2 compute=true}
制作一个表格，列出在$K^\times$中$m$次幂的指数，针对$m = 2, \dots, 6$和这十个域。
$$ \mathbb{Q}_2 , \; \mathbb{Q}_3 , \; \mathbb{Q}_5 , \; \mathbb{Q}_7 , \; \mathbb{Q}_2(i) , \; \mathbb{Q}_2(\sqrt5) , \; \mathbb{Q}_3(\sqrt{-3}) , \; \mathbb{Q}_3(\sqrt3) , \; \mathbb{F}_4((t)) , \; \mathbb{F}_9((t)) . $$
你需要$K$中的哪些数据？通过模$p^N$的幂次计数来检验$\mathbb{Q}_p$中的各行。$N$必须多大？
:::

::: exercise exr:lcdv-lean-dvr {level=2 lean=true}
在 Lean 中使用 Mathlib，证明每个非零的 `x : ℤ_[p]` 都可以表示为 `u * p ^ n` 乘以一个单位 `u`，并由此得出 `ℤ_[p]` 是一个离散赋值环。使用 `PadicInt.unitCoeff_spec` 和 `IsDiscreteValuationRing.ofHasUnitMulPowIrreducibleFactorization`。
:::

::: lean exr:lcdv-lean-dvr
:::

## 说一说

- 向朋友解释，为什么$\log(-1) = 0$在$\mathbb{Q}_2$中给出了关于普通分数的陈述。并对前十个部分和进行验证。
- 域$\mathbb{Q}_p$和$\mathbb{F}_p((t))$具有相同的圆盘树。说出你能在单位群中看到的三个差异。
- 你会为计算机选择$\mathbb{Z}_p$中的哪些数码，又会为证明选择哪些数码？每种选择让什么变得容易？
- 项目：针对$p = 2, 3, 5$，把映射$u \mapsto u^p$在$\mathbb{Z}_p$模$p^4$的单位上画成带箭头的图。你在哪里能看到单位根、层次以及$p$次幂的指数？
