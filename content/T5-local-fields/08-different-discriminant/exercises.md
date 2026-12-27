---
title: 练习
---

::: exercise exr:ldif-quartic-five {level=1}
求$\mathbb{Q}_5(\sqrt[4]5)$对$\mathbb{Q}_5$的差与判别式，一次用导数，一次用@thm:ldif-exponent。当$p \nmid n$时对$\mathbb{Q}_p(\sqrt[n]p)$做同样的事。
:::

::: exercise exr:ldif-quadratic {level=1}
设$m \neq 1$是无平方因子的整数。由局部部分求$\mathbb{Q}(\sqrt m)$的判别式，并与T2的结果比较。
:::

::: exercise exr:ldif-zeta-sixteen {level=1}
计算 $d(L/\mathbb{Q}_2)$ 在 $L = \mathbb{Q}_2(\zeta_{16})$ 中的值，有两种方法：从多项式 $x^8 + 1$ 出发，以及使用希尔伯特公式。
:::

::: exercise exr:ldif-cbrt-twelve {level=1}
由完备化求$\mathbb{Q}(\sqrt[3]{12})$的判别式。$\mathbb{Z}[\sqrt[3]{12}]$在整数环中的指数是多少？
:::

::: exercise exr:ldif-quadratic-eisenstein {level=2}
设$x^2 + ax + b$是$\mathbb{Z}_2$上的艾森斯坦多项式。证明当$v_2(a) = 1$时，根的域有$d = 2$；当$v_2(a) \geq 2$时，它有$d = 3$。$\mathbb{Q}_2$的六个分歧二次扩张中，哪些属于第一种情况？
:::

::: exercise exr:ldif-trace {level=2}
设$L/K$的剩余域扩张可分。证明$\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$当且仅当$L/K$是驯分歧的。
:::

::: exercise exr:ldif-composite {level=2}
设$E_1$和$E_2$是$\mathbb{C}$中的数域，判别式$d_1$和$d_2$没有公共素因子，并设$E = E_1E_2$。

1. 证明$\mathfrak{D}_{E/\mathbb{Q}} = \mathfrak{D}_{E_1/\mathbb{Q}}\,\mathfrak{D}_{E_2/\mathbb{Q}}\,\mathcal{O}_E$。提示：计算$E$的素理想$\mathfrak{P}$在$p$上的指数。完备化$E_\mathfrak{P}$是$E_1$和$E_2$的完备化的复合。
2. 由此得出$\lvert d_E \rvert = \lvert d_1 \rvert^{[E : E_1]}\,\lvert d_2 \rvert^{[E : E_2]}$。
3. 求$\mathbb{Q}(\zeta_{15})$的判别式。
:::

::: exercise exr:ldif-fifth-roots {level=2}
对$2 \leq m \leq 10$计算$\mathbb{Q}(\sqrt[5]m)$的判别式。这些域中哪些相等？
:::

::: exercise exr:ldif-outside-two {level=2}
1. 回顾为什么没有数域$E \neq \mathbb{Q}$在所有素数处都非分歧。
2. 求所有只在$2$处可能分歧的二次域。
3. 不用列出域，证明没有三次域只在$2$处可能分歧。用@thm:ldif-exponent和@eq:geon-lower。
:::

::: exercise exr:ldif-upper-cyclotomic {level=2}
设$L = \mathbb{Q}_p(\zeta_{p^n})$。用@eq:ldif-upper和群$G^v$在@prop:lrmg-cyclotomic中的阶计算$v_{\mathbb{Q}_p}(\mathfrak{D}_{L/\mathbb{Q}_p})$。由此得出
$$ d(L/\mathbb{Q}_p) = p^{n - 1}\bigl( n(p - 1) - 1 \bigr) . $$
:::

::: exercise exr:ldif-bound-reached {level=3}
1. 设$K$是$\mathbb{Q}_p$和$e \geq 1$的有限扩张。求一个次数为$e$、且满足$d(L/K) = e - 1 + v_L(e)$的完全分圆扩张$L/K$。
2. 证明当$n$是$p$的幂时，对$S = \{p\}$，@eq:ldif-finite中的界能达到。
3. 对哪些$n$，存在次数为$n$、满足$d(L/\mathbb{Q}_p) = n(1 + \lfloor \log_p n \rfloor) - 1$的完全分歧扩张$L/\mathbb{Q}_p$？
:::

::: exercise exr:ldif-degree-p {level=3}
1. 哪些数可以作为次数为$p$的完全分歧扩张的指数$d(L/\mathbb{Q}_p)$？为每个这样的数给出一个多项式。
2. 哪些属于伽罗瓦扩张？
:::

::: exercise exr:ldif-s3 {level=3}
设$m > 1$无立方因子，设$E$是$x^3 - m$在$\mathbb{Q}$上的分裂域。证明
$$ d_E = -3^a\prod_{q \mid m,\ q \neq 3} q^4 , \qquad a = \begin{cases} 11 & \text{if } 3 \mid m , \\ 3 & \text{if } m \equiv \pm1 \pmod 9 , \\ 7 & \text{otherwise.} \end{cases} $$
验证@ex:ldif-sextic。
:::

::: exercise exr:ldif-noether {level=3}
设$L/K$是次数为$e$、群为$G$的完全分歧循环扩张。

1. 设$L/K$是驯分歧的，且$K$包含一个$e$次单位根。求一个$y \in \mathcal{O}_L$，使其共轭$\sigma(y)$（$\sigma \in G$）构成$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基。提示：用一个满足$\Pi^e \in K$的素元，再加上它的幂。
2. 假设这样的$y$存在。证明$L/K$是驯分歧的。
:::

::: exercise exr:ldif-index {level=3}
设$x \in \mathcal{O}_L$，且$L = K(x)$，最小多项式为$g(X)$。再设$j = v_K(\det M)$，其中$M$是把$1, x, \dots, x^{n - 1}$用$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基表示的矩阵。

1. 证明 $v_K(\operatorname{disc}g) = v_K(\mathfrak{d}_{L/K}) + 2j$。
2. 求多项式$x^2 - 5$和$x^3 - 12$在$\mathbb{Q}_2$上的$j$。
:::

::: exercise exr:ldif-conductors {level=4 source=serre1979}
设$L/K$是局部域的伽罗瓦扩张，伽罗瓦群$G$是阿贝尔群，$\hat G$是同态$\chi : G \to \mathbb{C}^\times$组成的群。对$\chi \neq 1$，令$v(\chi)$为使$\chi$在$G^v$上非平凡的最大数$v$，并令$c(\chi) = v(\chi) + 1$。令$c(1) = 0$。

1. 证明$c(\chi)$是一个整数。
2. 设$L/K$是次数为$p^2$的完全分歧循环扩张，上跳点为$v_1 < v_2$。用@eq:ldif-upper计算$d(L/K)$，并证明它等于$\sum_\chi c(\chi)$。
3. 对所有阿贝尔群$G$证明$v_K(\mathfrak{d}_{L/K}) = \sum_{\chi \in \hat G} c(\chi)$。
4. 检查一下$\mathbb{Q}_3(\zeta_9)$。
:::

::: exercise exr:ldif-compute-cubic {level=2 compute=true}
取多项式$x^3 + bx^2 + cx + d$，满足$-1 \leq b \leq 1$、$-5 \leq c \leq 5$和$1 \leq d \leq 6$。保留不可约的，并用@alg:ldif-discriminant计算每个域的判别式。对多少个多项式，$\mathbb{Z}[x]/(h)$是整数环？出现哪些满足$\lvert d_E \rvert \leq 100$的判别式？
:::

::: exercise exr:ldif-lean-gaussian {level=1 lean=true}
在 Mathlib 中，`differentIdeal A B`是`B`对`A`的差。定理`aeval_derivative_mem_differentIdeal`是@prop:ldif-derivative的第1部分。设$L$是由整数$x$生成的数域，其最小多项式为$X^2 + 1$。证明$2$属于差。

```lean
import Mathlib.RingTheory.DedekindDomain.Different
import Mathlib.NumberTheory.NumberField.Basic

open Polynomial NumberField

example (L : Type*) [Field L] [NumberField L] (x : 𝓞 L)
    (hx : Algebra.adjoin ℚ {(x : L)} = ⊤) (hm : minpoly ℤ x = X ^ 2 + 1) :
    (2 : 𝓞 L) ∈ differentIdeal ℤ (𝓞 L) := by
  sorry
```
:::

::: lean exr:ldif-lean-gaussian
:::

## 谈谈它

- 两个学生计算了同一个三次域的判别式。一个用整基，另一个用完备化。最后，各自知道什么对方不知道的？
- 差是较大环的理想，判别式是较小环的理想。如果你只能保留其中一个，你会选择哪一个？在决定之前，请看@pit:ldif-global。
- 比较@fig:ldif-hilbert和@fig:ldif-upper。如果把$L$换成更大的扩张，什么不变，什么变化？
- 埃尔米特定理说明，判别式有界时只有有限多个域，对给定的分歧素数则有@thm:ldif-finite。为什么第二个定理对$\mathbb{F}_p(t)$的次数为$p$的可分扩张不成立？
- *教一教。* 用五分钟解释为什么对$\mathbb{Q}(\sqrt[3]{10})$，$-2700$变成$-300$。用@fig:ldif-opening，并让听众去处理$\mathbb{Q}(\sqrt[3]{17})$。
- 项目：选择两个素数组成一组，例如$\{2, 5\}$或$\{3, 7\}$。用本章的程序，搜索集合之外没有分歧的三次域。制作一张表，列出多项式、判别式，以及这两个素数上方的位。定理中出现了哪些指数，哪些没有出现？
