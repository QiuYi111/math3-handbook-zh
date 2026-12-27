---
title: 习题
---

> 本节为节选，部分内容未收录。













::: exercise exr:secd-negligible-six {level=1}
$\lambda$的这些函数中，哪些是可忽略的？

1. $2^{-\lambda/100}$
2. $\lambda^{-100}$
3. $\lambda^{50}\, 2^{-\sqrt\lambda}$
4. $\lambda^{-\log_2 \lambda}$
5. $2^{-10 \log_2 \lambda}$
6. 当$\lambda$为偶数时取$2^{-\lambda}$、当$\lambda$为奇数时取$\lambda^{-3}$的那个函数
:::

::: exercise exr:secd-two-forms {level=2}
证明@prop:secd-two-forms。证明中在哪里用到了$b$是一位均匀的比特？给出一个使用$p_0 = p_1$的敌手，它在$\Pr[b = 1] = 0.9$时以概率$0.9$猜对。
:::

::: exercise exr:secd-tv-map {level=2}
用区分器证明@prop:secd-tv-map。然后证明：当$f$是单射且不使用随机选择时等号成立，并给出一个具有$\Delta(X, Y) = 1$和$\Delta(f(X), f(Y)) = 0$的例子。
:::

::: exercise exr:secd-negligible-rules {level=2}
证明@prop:secd-negligible-rules的三条规则。对每条规则，说明如何选取$\lambda_0$。
:::

::: exercise exr:secd-five-messages {level=2}
令$\mathcal{M} = \mathcal{Y} = \mathbb{Z}/5$，令$k$在$\{0, 1, 2, 3\}$上均匀分布，并令$\mathrm{Enc}(k, m) = m + k$。

1. 找出两条消息和一个密文，使它们违反@prop:secd-perfect-forms的形式3。
2. 求敌手在单消息博弈中的最大优势。
:::

::: exercise exr:secd-difference {level=2}
证明@lem:secd-difference。然后找出满足$\lvert \Pr[A] - \Pr[B] \rvert = \Pr[F] = 1/2$的事件。
:::








::: exercise exr:secd-runs {level=2}
1. 对于$\varepsilon = 0.01$和$\delta = 2^{-128}$，以及对于$\varepsilon = 0.05$和$\delta = 2^{-40}$，@thm:secd-amplify分别需要多少次运行？
2. 一个算法每次运行以概率$\varepsilon$找出一个密钥，有一个测试能判断密钥是否正确。证明$n \ge \log(1/\delta)/\varepsilon$次独立运行找出密钥时，失败的概率至多为$\delta$。将$\varepsilon = 0.1$和$\delta = 2^{-40}$对应的数值与1387作比较。
3. 为什么投票需要$1/\varepsilon^2$次运行，而搜索只需要$1/\varepsilon$次？
:::

::: exercise exr:secd-shannon-second {level=3}
证明@thm:secd-shannon的第2部分。对一个固定密文，使用第1部分证明中的密钥$k_m$，并比较这些密钥的概率。
:::

::: exercise exr:secd-indist-equivalence {level=3}
证明@prop:secd-indist-equivalence。对每个断言，说明你构造的区分器、它的运行时间，以及其优势的界。然后说明传递性的证明为何不能覆盖$\lambda$步的链。
:::

::: exercise exr:secd-approximate-secrecy {level=3}
令$0 \le \varepsilon < 1$。假设对于密码的所有消息$m, m'$，$\mathrm{Enc}(K, m)$与$\mathrm{Enc}(K, m')$之间的每个区分器的优势至多为$\varepsilon$，且不限制其时间。证明$\lvert \mathcal{K} \rvert \ge (1 - \varepsilon) \lvert \mathcal{M} \rvert$。对于128比特的密钥和256比特的消息，这说明什么？
:::


















::: exercise exr:secd-semantic-sampler {level=4 source=goldwassermicali1984}
让敌手知道关于消息的某些信息，这加强了Goldwasser与Micali [@goldwassermicali1984]的定义。令采样器$M(1^\lambda)$是高效的，并返回$(m, h, y)$、一条消息$m \in \{0, 1\}^{\ell(\lambda)}$、一个提示$h$和一个目标$y$。敌手$\mathcal{A}$得到$1^\lambda$、$\mathrm{Enc}(k, m)$和$h$，模拟器$\mathcal{A}'$得到$1^\lambda$和$h$，两者都想得到$y$。如果每个高效的$\mathcal{A}$都有一个高效的$\mathcal{A}'$具有如下性质，则称该密码在带提示的情况下是语义安全的：对每个采样器，两个成功概率之差是可忽略函数。

1. 证明对单条消息的安全性可以推出带提示的语义安全性。
2. 证明逆命题。让采样器运行单消息博弈中敌手的第一部分。
3. 令$m$的分布和函数$f$是任意的，或许不能在多项式时间内计算。令@thm:secd-semantic的模拟器对应的差@eq:secd-semantic对某个$\lambda$至少为$\varepsilon$。找出这样一条消息$m$和一个字$y$，它们具有如下性质：$\mathcal{A}$对$m$和$0^{\ell(\lambda)}$的加密返回$y$的概率至少相差$\varepsilon$。
:::





::: exercise exr:secd-lean {level=2 lean=true}
@thm:secd-one-time-pad的证明说明：对每条消息$m$和每个密文$c$，恰好存在一个密钥。在Lean中证明这一点。Mathlib中有`Group.mulLeft_bijective m`，它说明映射`fun k => m * k`是双射。

```lean
example {G : Type*} [Group G] (m c : G) : ∃! k : G, m * k = c := by
  sorry
```
:::
