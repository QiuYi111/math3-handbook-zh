---
title: 练习
---

::: exercise exr:mutu-loaded-dice {level=1}
两个骰子的分布律为 $p = (\frac14, \frac14, \frac18, \frac18, \frac18, \frac18)$ 和 $q = (\frac12, \frac14, \frac18, \frac1{16}, \frac1{32}, \frac1{32})$。

1. 计算 $D(p \,\Vert\, q)$ 和 $D(q \,\Vert\, p)$，无需使用计算器。
2. 掷一个骰子$p$，一名玩家为六个面提出$1, 2, 3, 4, 5, 5$个问题。他平均需要多少个问题？多少个问题足够？
:::

::: exercise exr:mutu-three-bits-sum {level=1}
设$X_1, X_2, X_3$为独立的公平比特，$S = X_1 + X_2 + X_3$。计算$I(X_1; S)$、$I(X_1, X_2; S)$和$I(X_1; S \mid X_2)$。
:::

::: exercise exr:mutu-infinite {level=1}
设 $p = (0.9, 0.1)$ 和 $q = (1, 0)$。

1. 计算两个散度。
2. 我们抽取 $n$ 个样本，当 $q$ 为真时，绝不想说“$p$”。对哪个 $n$，在 $p$ 下的误差至多为 $0.01$？
:::

::: exercise exr:mutu-self {level=1}
证明对每个函数 $g$，都有 $I(X; X) = H(X)$ 和 $I(X; g(X)) = H(g(X))$。$I(X; Y) = H(X)$ 何时成立？
:::

::: exercise exr:mutu-markov-condition {level=2}
设$X \to Y \to Z$为一个马尔可夫三元组。

1. 证明 $I(X; Y \mid Z) = I(X; Y) - I(X; Z)$。因此，此条件无法增加此处的信息。
2. 对具有 $p = 0.1$ 的 @ex:mutu-ten-copies 的各个副本，计算 $I(X_0; X_1 \mid X_2)$。
:::

::: exercise exr:mutu-entropy-concave {level=2}
用@lem:mutu-log-sum证明，并且不使用@thm:entr-concave，证明$H(\lambda p + (1 - \lambda) r) \ge \lambda H(p) + (1 - \lambda) H(r)$。$0 < \lambda < 1$在什么情况下取等号？
:::

::: exercise exr:mutu-sufficient {level=2}
假设对所有$\mathbb{P}(X = x \mid U = u) = g(T(x), u) \, k(x)$，$x$和$u$，非负函数$g$和$k$以及一个统计量$T$成立。

1. 证明对每一条$U$都成立$I(U; T(X)) = I(U; X)$。
2. 一枚分布律$u$未知的骰子被掷$n$次。哪个统计量不损失任何信息？
:::

::: exercise exr:mutu-binomial {level=2}
设 $B_{n,a}$ 是抛一枚正面概率为 $a$ 的硬币 $n$ 次所得正面次数的分布律。

1. 证明 $D(B_{n,a} \,\Vert\, B_{n,b}) = n \, d(a \,\Vert\, b)$ 对于 $0 < a, b < 1$。
2. 为$n = 100$、$a = 0.5$和$b = 0.6$计算。
:::

::: exercise exr:mutu-chi-square {level=2}
设 $q(x) > 0$ 对所有 $x$ 成立，且 $\chi^2(p, q) = \sum_x \frac{(p(x) - q(x))^2}{q(x)}$。

1. 证明 $D(p \,\Vert\, q) \le \log(1 + \chi^2(p, q)) \le \frac1{\ln 2} \chi^2(p, q)$。
2. 设 $q(x) \ge q_0 > 0$ 对所有 $x$ 成立。证明 $D(p \,\Vert\, q) \le \frac2{q_0 \ln 2} d_{TV}(p, q)^2$。
3. 对于硬币 $0.6$ 和 $0.5$，将第 1 部分的界与 $D$ 比较，并与平斯克（Pinsker）的界比较。
:::

::: exercise exr:mutu-uniform-chain {level=2}
在 $m$ 个状态上的链具有转移概率矩阵 $W$，其平稳分布是均匀的。证明经过 $k$ 步后的分布律的熵 $H(p_k)$ 关于 $k$ 永不减少。
:::

::: exercise exr:mutu-stationary {level=2}
1. 设 $\pi$ 是信道 $W$ 从 $\mathcal{X}$ 到 $\mathcal{X}$ 的平稳分布律。证明 $D(p_k \,\Vert\, \pi)$ 沿链永不增加。
2. 取两个状态，其转移行分别为 $(0.9, 0.1)$ 和 $(0.4, 0.6)$，并让初始状态为第二个状态。对 $k = 0, 1, 2, 3$ 计算 $D(p_k \,\Vert\, \pi)$ 和 $H(p_k)$。熵是多少？
:::

::: exercise exr:mutu-erasure {level=2}
删失通道以概率$\alpha$将输入替换为新字母$e$，否则按原样发送输入，其概率为$\alpha$。输入$X$取值于一个有限集，且$U \to X \to Y$。证明$I(U; Y) = (1 - \alpha) I(U; X)$。
:::

::: exercise exr:mutu-small-tilt {level=3}
设 $p$ 是 $\mathcal{X}$ 上的分布律，并设 $g$ 是一个函数，满足 $\sum_x p(x) g(x) = 0$。对很小的 $\varepsilon$，设 $q_\varepsilon(x) = p(x)(1 + \varepsilon g(x))$。

1. 证明 $D(p \,\Vert\, q_\varepsilon) = \frac{\varepsilon^2}{2 \ln 2} \sum_x p(x) g(x)^2 + O(\varepsilon^3)$。
2. 对$D(q_\varepsilon \,\Vert\, p)$同样成立。因此，对于接近的规律，其散度几乎是对称的。
:::

::: exercise exr:mutu-chernoff {level=3}
设 $p \ne q$ 在 $\mathcal{X}$ 上处处为正，且对 $0 \le \lambda \le 1$ 有 $\varphi(\lambda) = \log \sum_x p(x)^\lambda q(x)^{1 - \lambda}$。设 $C = -\min \varphi$。

1. 证明 $\varphi$ 是严格凸的，且其最小值在点 $\lambda^* \in (0, 1)$ 处取得。对于分布律 $r(x) = p(x)^{\lambda^*} q(x)^{1 - \lambda^*} 2^C$，证明 $D(r \,\Vert\, p) = D(r \,\Vert\, q) = C$。
2. 找出一个检验方法，使得两种误差均不超过 $2^{-nC}$。
3. 证明对每个检验，较大误差至少为 $2^{-nC - c \sqrt n - 2}$，其中 $c$ 是常数。对配对 $(r, p)$ 和 $(r, q)$ 使用 @thm:mutu-stein。
:::

::: exercise exr:mutu-best-constant {level=3}
设$U$和$X$是公平比特，满足$\mathbb{P}(X = U) = \frac12 + \delta$，并设$Y$是$X$经过噪声为$p$的二元对称信道后的结果。求$\delta \to 0$趋于无穷时的极限下的$I(U; Y)/I(U; X)$。由此得出：@thm:mutu-contraction中的$(1 - 2p)^2$不能被更小的数替代。
:::

::: exercise exr:mutu-tree {level=4 source=evansschulman1999}
树的每个节点有 $b$ 个子节点。根节点有一个公平比特 $S$。其他每个节点具有其父节点的比特，但以概率 $p$ 翻转，且所有这些噪声相互独立。设 $L_n$ 为深度 $n$ 处所有比特组成的串。$L_n$ 能告诉我们关于 $S$ 的多少信息？

1. 设 $S'$ 为根节点某个子节点的比特，$L'$ 为该子节点下方深度 $n$ 处比特组成的串。证明 $L' \to S' \to S$，$S$ 是 $S'$ 的带噪副本，且 $I(S; L') \le (1 - 2p)^2 I(S'; L')$。
2. 证明 $I(S; L_n) \le (b (1 - 2p)^2)^n$。为何 @thm:mutu-contraction-many 不能给出这一点？
3. 设$g$为任意一个从$L_n$推测$S$的函数。证明$\mathbb{P}(g(L_n) = S) \le \frac12 + \sqrt{\frac{\ln 2}2 I(S; L_n)}$。当$n \to \infty$为$b(1 - 2p)^2 < 1$时会发生什么？
:::

::: exercise exr:mutu-four-bits {level=2 compute=true}
取 $n = 4$ 的公平比特以及所有 $2^{16} = 65{,}536$ 函数 $f$ 到 $\{0, 1\}$。

1. 计算 $I(f(X^4); Y^4)$ 对于噪声 $0.01$、$0.05$、$0.1$、$0.25$ 和 $0.4$ 的值。哪些函数的值最大？
2. 找出每个噪声的第二大的值，并给出达到该值的函数。
:::

::: exercise exr:mutu-lean-log-sum {level=2 lean=true}
用 Lean 证明两项的对数和不等式。用 `Real.log_le_sub_one_of_pos` 界定每一项，其中 $t = (a_1 + a_2)/(b_1 + b_2)$。

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem log_sum_two {a₁ a₂ b₁ b₂ : ℝ} (ha₁ : 0 < a₁) (ha₂ : 0 < a₂)
    (hb₁ : 0 < b₁) (hb₂ : 0 < b₂) :
    (a₁ + a₂) * Real.log ((a₁ + a₂) / (b₁ + b₂)) ≤
      a₁ * Real.log (a₁ / b₁) + a₂ * Real.log (a₂ / b₂) := by
  sorry
```
:::

## 谈谈它

- **教一位同学。** 用赌注解释为什么两种代价 $0.737$ 和 $0.531$ 不同。然后向一个画了三个圆盘的人解释比特 $X$、$Y$ 和 $X + Y$ 模 $2$ 的情形。
- **讨论。** 一则新闻经过五个网站，每个网站在传播过程中都会重新编辑页面。数据处理理论对第六个阅读了前五个页面的页面有何说明？
- **项目。** 取一段长文本中的字母。估计一个字母与它后面$k$个位置的字母之间的互信息，针对$k = 1, \ldots, 10$。你如何判断数值中哪些部分只是有限样本效应？
