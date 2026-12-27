---
title: L的各个阶段
---

层级$V_\alpha$重复了幂集。我们改而重复可定义的幂集。初期阶段是
$$ L_0 = \emptyset, \quad L_1 = \{0\}, \quad L_2 = \{0, 1\}, \quad L_3 = \{0, 1, \{1\}, 2\} , $$
它们是有限且传递的。因此根据@prop:cstr-def-finite，没有任何损失：$L_4$有$2^4 = 16$个元素，而$L_5$有$2^{16} = 65536$个。两个层级结构目前相等。

::: definition def:cstr-l (可构造宇宙)
我们通过对序数的递归定义来定义
$$ L_0 = \emptyset, \qquad L_{\alpha + 1} = \operatorname{Def}(L_\alpha), \qquad L_\lambda = \bigcup_{\alpha < \lambda} L_\alpha \ \text{ for a limit ordinal } \lambda . $$
**可构造宇宙**是类 $\mathbf{L} = \bigcup_{\alpha \in \mathbf{Ord}} L_\alpha$。在 $\mathbf{L}$ 中的集合称为 *哥德尔意义下的可构造集合*。
:::

几何还有另一种可构造集的概念，即局部闭集的并集，这与上述概念无关。在本卷中，“总是”意为“在$\mathbf{L}$中”。

$x \in \mathbf{L}$的构造顺序是满足$x \in L_{\alpha + 1}$的最小$\alpha$。满足$x \in L_\beta$的最小$\beta$总是后继序数，因为极限阶段是并集。

@fig:cstr-two-cones比较了两个层级。

::: figure fig:cstr-two-cones {fig=f9-cstr-two-cones width=0.8}
$\mathbf{V}$的锥和$\mathbf{L}$的锥画在同一个序数轴上。到$\omega$为止，各阶段一致。在$\omega$以上，阶段$L_\alpha$是$V_\alpha$的一部分。两者都包含相同的序数。两个锥可能相等。
:::

::: proposition prop:cstr-levels (各阶段的性质)
ZF 证明，对所有序数 $\alpha$ 和 $\beta$：

1. $L_\alpha$是传递的，且$L_\beta \subseteq L_\alpha$适用于$\beta \le \alpha$；
2. $L_\alpha \cap \mathbf{Ord} = \alpha$，以及$L_\alpha$和$\alpha$是$L_{\alpha + 1}$的元素；
3. $L_\alpha \subseteq V_\alpha$，且对每个$n \le \omega$有$L_n = V_n$；
4. 对每个无穷序数$\alpha$，$|L_\alpha| = |\alpha|$。
:::

::: proof
*第一部分。* 我们对 $\alpha$ 进行归纳。$\alpha = 0$ 的情形是显然的。如果 $L_\alpha$ 是传递的，那么 $L_\alpha \subseteq \operatorname{Def}(L_\alpha) = L_{\alpha + 1}$，且由 @prop:cstr-def-basic 的第4部分可知，$L_{\alpha + 1}$ 也是传递的。阶段 $L_\beta$ 满足 $\beta \le \alpha$，它是 $L_\alpha$ 的子集，因此也是 $L_{\alpha + 1}$ 的子集。对于极限序数 $\lambda$，集合 $L_\lambda$ 是若干传递集合的并集，因此它是传递的，并包含每个先前的阶段。

*第二部分。* 我们用归纳法证明 $L_\alpha \cap \mathbf{Ord} = \alpha$。当 $0$ 时这显然成立，并且它对并集也保持成立。假设它对 $\alpha$ 成立。序数 $\gamma \in L_{\alpha + 1}$ 是 $L_\alpha$ 的子集。它的元素都是序数，所以 $\gamma \subseteq \alpha$，且 $\gamma \le \alpha$。由此得到 $L_{\alpha + 1} \cap \mathbf{Ord} \subseteq \alpha + 1$。关于另一个包含关系，我们有 $\alpha \subseteq L_\alpha \subseteq L_{\alpha + 1}$，且必须证明 $\alpha \in L_{\alpha + 1}$。“$x$ 是序数”这个公式是 $\Delta_0$（@prop:absm-basic-notions），且 $L_\alpha$ 是传递的。因此
$$ \alpha = \{x \in L_\alpha : (L_\alpha, \in) \models x \text{ is an ordinal}\} \in \operatorname{Def}(L_\alpha) . $$
另外，由@prop:cstr-def-basic的第1部分，$L_\alpha \in \operatorname{Def}(L_\alpha)$。

*第三部分。* 第一个命题是归纳法，使用$\operatorname{Def}(L_\alpha) \subseteq \mathcal{P}(L_\alpha) \subseteq \mathcal{P}(V_\alpha)$。对于$n < \omega$，集合$V_n$是有限的，并且由@prop:cstr-def-finite得$L_{n+1} = \operatorname{Def}(V_n) = \mathcal{P}(V_n) = V_{n+1}$。并集得到$L_\omega = V_\omega$。

*第4部分。* 由第2部分可知，$\alpha \subseteq L_\alpha$，因此 $|\alpha| \le |L_\alpha|$。对于另一个方向，我们不能说 $|\alpha|$ 个大小至多为 $|\alpha|$ 的集合的并集大小也至多为 $|\alpha|$，因为这用到了选择公理。我们按固定的步骤，一个接一个地构造这些映射。

设 $\kappa = |\alpha|$。固定一个从 $\kappa$ 到 $\alpha$ 的双射 $g$。由 @thm:crd-hessenberg 固定一个从 $\kappa \times \kappa$ 到 $\kappa$ 的双射。由此通过长度的递归，得到一个从 $\kappa$ 到所有有限序列集合的映射（在 $\kappa$ 中）。我们也固定一个从 $\omega$ 到公式编码的映射，由 @thm:zfc-ackermann 得到。这些选择是有限个的。由此我们得到一个映射 $e$ 从 $\kappa$ 到配对集合 $(\varphi, s)$（一个编码与一个取值在 $\kappa$ 中的赋值 $s$）。

*固定的步骤。* 设 $f$ 是从 $\kappa$ 到集合 $A$ 的满射。按如下方式在 $\kappa$ 上定义 $f^+$。设 $e(\xi) = (\varphi, s)$。如果 $f \circ s$ 在 $\varphi$ 的所有自由变量上都有定义，至多 $x_0$ 除外，那么令 $f^+(\xi) = D(A, \varphi, f \circ s)$。否则令 $f^+(\xi) = A$。每个取值在 $A$ 中的赋值都是某个 $s$ 的 $f \circ s$，因为只有有限多个值。所以 $f^+$ 是从 $\kappa$ 到 $\operatorname{Def}(A)$ 的满射。

*递推。* 对 $1 \le \beta \le \alpha$，我们定义从 $\kappa$ 到 $L_\beta$ 的满射 $f_\beta$。对每个 $\xi$，令 $f_1(\xi) = 0$，并令 $f_{\beta + 1} = (f_\beta)^+$。对于极限序数 $\lambda$ 和满足 $\zeta < \kappa$ 的数对 $(\xi, \eta)$，若 $1 \le g(\xi) < \lambda$ 则令 $f_\lambda(\zeta) = f_{g(\xi)}(\eta)$，否则令 $f_\lambda(\zeta) = 0$。由于 $g$ 是到 $\alpha$ 上的满射，值 $g(\xi)$ 包含每一个 $\beta < \lambda$，所以 $f_\lambda$ 是到 $L_\lambda$ 上的满射。每一步都不作选择，因此这是 @thm:tfr-recursion 中的递推。现在 $f_\alpha$ 是从 $\kappa$ 到 $L_\alpha$ 的满射。如果把 $x \in L_\alpha$ 映到满足 $f_\alpha(\xi) = x$ 的最小 $\xi$，就得到一个到 $\kappa$ 中的单射。所以 $|L_\alpha| \le \kappa$。
:::

@fig:cstr-sizes比较$V_\alpha$与$L_\alpha$的大小。

::: figure fig:cstr-sizes {fig=f9-cstr-sizes width=0.95}
靠近 $\omega$ 的各阶段的大小。上一行是 $V_\alpha$，下一行是 $L_\alpha$。它们在 $\omega$ 处相等。在那之后，每个满足 $\alpha$ 可数的 $L_\alpha$ 都是可数的，而 $V_{\omega + 1}$ 已经有 $2^{\aleph_0}$ 个元素。数 $\beth_{\omega_1}$（@def:crd-beth）由 $\aleph_0$ 经过 $\omega_1$ 步幂集得到。第一个不可数的阶段 $L_\alpha$ 是 $L_{\omega_1}$。
:::

第4部分说明的不只是数的大小。如果 $x \in \mathbf{L}$，那么对某个无限序数 $\alpha$ 有 $x \subseteq L_\alpha$，而从序数到 $L_\alpha$ 的双射给出了 $x$ 的一个良序。所以在ZF中，每个可构造集合都可以被良序化。我们在第2.5节中用到这一点。

::: example ex:cstr-stages (一个集合在何时出现？)
由第2部分可知，序数 $\omega + 3$ 在 $L_{\omega + 4}$ 中，不在 $L_{\omega + 3}$ 中。

偶数的集合 $E$ 是 $L_\omega$ 的子集，它无限，所以不在 $L_\omega$ 中。它在 $L_{\omega + 1}$ 中。为此我们需要一个关于 $V_\omega$ 的公式，“存在自然数 $m$ 使得 $x = m + m$”就是这样一个公式，只要 $V_\omega$ 能表示加法。它能表示：$x = m + m$ 成立当且仅当存在一个函数 $f$，定义域为 $m + 1$，满足 $f(0) = m$、对 $i < m$ 的 $f(i + 1) = f(i) + 1$，以及 $f(m) = x$。这个 $f$ 是有有限多个数对的集合，所以它在 $V_\omega$ 中。

集合$\{\omega, 5\}$是$L_{\omega + 1}$的有限子集，因此属于$L_{\omega + 2}$。它不是$L_\omega$的子集，因此不属于$L_{\omega + 1}$。
:::

## 哪些数集最先出现？

设 $\mathfrak{N} = (\omega, 0, S, +, \cdot, <)$ 为算术的标准模型（@def:pa-standard-model）。如果 $\omega$ 的一个子集在 $\mathfrak{N}$ 中可定义，就称它为*算术的*。偶数集和素数集都是算术的。由可表定理（@prop:inc-representability），每个程序能判定的数集也是算术的。

::: proposition prop:cstr-arithmetical (第一个新实数)
1. 集合 $X \subseteq \omega$ 属于 $L_{\omega + 1}$ 当且仅当它是算术的。
2. 设 $\mathrm{Tr} \subseteq \omega$ 为算术真语句的哥德尔数所成集合。那么 $\mathrm{Tr} \in L_{\omega + 2}$ 且 $\mathrm{Tr} \notin L_{\omega + 1}$。
:::

第2部分的证明是本节中最难的一个。初次阅读时可以跳过它。其余章节仅使用该命题的陈述。

::: proof
*第1部分，从算术到集合。* 集合 $\omega$ 在 $V_\omega$ 上可定义，因为 $V_\omega$ 中的序数就是自然数。和在 @ex:cstr-stages 中用有限函数定义。积则取 $f(0) = 0$ 和 $f(i + 1) = f(i) + m$。所以在关于 $\mathfrak{N}$ 的公式中，可以把每个陈述 $k = m + n$、$k = m \cdot n$、$k = S(m)$ 和 $m < n$ 换成关于 $(V_\omega, \in)$ 的公式，并把每个量词限制在 $\omega$ 内。新公式在 $V_\omega$ 上定义同一个数集。

*第1部分，从集合到算术。* 我们使用 Ackermann 从 $\omega$ 到 $V_\omega$ 的双射 $d$（@thm:zfc-ackermann）。这里 $d(m) \in d(n)$ 成立当且仅当 $n$ 的第 $m$ 位是 1。有程序能判定这一点，所以这个关系在 $\mathfrak{N}$ 中可由公式 $\varepsilon(m, n)$ 定义。在关于 $V_\omega$ 的公式 $\varphi$ 中，我们把 $u \in v$ 换成 $\varepsilon(u, v)$。新公式 $\varphi^*$ 在 $\mathfrak{N}$ 中，对 $n$ 给出的真值，就是 $\varphi$ 在 $V_\omega$ 中对 $d(n)$ 的真值。参数 $p = d(k)$ 变成数 $k$，它是可定义的。现在设 $\varphi$ 在 $V_\omega$ 上定义集合 $X \subseteq \omega$。作为集合的数 $n$ 有编码 $c(n)$，满足 $c(0) = 0$ 和 $c(n + 1) = c(n) + 2^{c(n)}$。有程序能计算 $c$，所以它的图在 $\mathfrak{N}$ 中可定义。于是 $n \in X$ 成立当且仅当 $\varphi^*$ 对 $c(n)$ 为真，而这是一个关于 $\mathfrak{N}$ 的公式。

同样，对集合 $Y \subseteq V_\omega$：它属于 $L_{\omega + 1}$ 当且仅当它元素的编码所成集合是算术的。为此我们需要一个把 $x \in V_\omega$ 送到其编码的函数。它在 $V_\omega$ 上可定义，因为 $x$ 的编码可以用 $\{x\} \cup \operatorname{TC}(x)$ 上的有限函数求出。

*第二部分.* 根据塔斯基定理（@thm:inc-tarski），$\mathrm{Tr}$不是算术的，因此根据第一部分，它不在$L_{\omega + 1}$中。

我们证明它高一个阶段。设 $S_n$ 为满足 $(g, a)$ 的数对 $\mathfrak{N} \models \psi[a]$ 所成集合。这里 $g$ 是至多有 $n$ 个联结词和量词的公式 $\psi$ 的哥德尔数，$a$ 是把它自由变量赋值为数的赋值。每个 $S_n$ 都是 $V_\omega$ 的子集。

*每个 $S_n$ 都在 $L_{\omega + 1}$ 中。* 我们对 $n$ 归纳。当 $n = 0$ 时，公式是项之间的等式和不等式，程序能求出真假。所以 $S_0$ 在 $V_\omega$ 上可定义。如果一个公式在 $V_\omega$ 上定义了 $S_n$，我们就得到 $S_{n+1}$ 的公式。例如，对形如 $\exists v_i\, \psi$ 的公式 $g$，$(g, a) \in S_{n+1}$ 成立，当存在数 $b$ 使 $(g', a') \in S_n$ 成立时。这里 $g'$ 是 $\psi$ 的哥德尔数，$a'$ 是在 $v_i$ 处取值为 $b$ 时的 $a$，并限制在 $\psi$ 的自由变量上。其他情形类似。$S_{n+1}$ 的公式比 $S_n$ 的长，所以这样得不到一个对所有 $n$ 都适用的、在 $V_\omega$ 上的单一公式。

*一个公式定义在$L_{\omega + 1}$上。* 真值规则说明一个公式的配对如何依赖于其组成部分的配对。若一个集合$S \subseteq V_\omega$*在$n$处满足这些规则*，意味着这些规则对每个至多含$n$个连接词和量词的公式都成立，且$S$中只含这类公式的配对。按符号个数归纳可知，$S_n$是唯一一个在$n$处满足这些规则的集合。该条件中的所有量词都遍历$V_\omega$。它所提到的哥德尔数之间的关系，以及集合$S_0$，都由程序判定，因此它们属于$L_{\omega + 1}$。我们把它们和$V_\omega$作为参数。于是
$$ t \in \mathrm{Tr} \iff \text{there are } n \in \omega \text{ and } S \text{ such that } S \text{ obeys the rules up to } n \text{ and } (t, \emptyset) \in S . $$
在$L_{\omega + 1}$上，变量$S$遍历每一个$S_n$，这一点我们已经证明过。因此，这个公式在$L_{\omega + 1}$上定义了$\mathrm{Tr}$，并且有$\mathrm{Tr} \in L_{\omega + 2}$。
:::

@fig:cstr-arithmetic展示了这些数集出现的位置。

::: figure fig:cstr-arithmetic {fig=f9-cstr-arithmetic width=0.95}
初期的自然数集合。有限集合在$L_\omega$中，算术集合在$L_{\omega + 1}$中，真命题集合$\mathrm{Tr}$出现在$L_{\omega + 2}$中。随后不断出现新的集合。
:::

在$\omega + 1$处，公式的量词范围仅覆盖有限对象。在$\omega + 2$处，量词的范围也扩展到有限对象的集合，其中某个集合可包含关于某一给定长度内真理的所有信息。这是每个新阶段所增加的内容：它可以把前一阶段视为一个已完成的对象。

::: check chk:cstr-levels
1. $\{\omega + 1\}$出现在哪个阶段，$(\omega, \omega) = \{\{\omega\}\}$又出现在哪个阶段？
2. 为什么$L_{\omega + 1}$是可数的？为什么它含有一个由无穷多个素数组成的元素？
3. $L_{\omega + 1} = \operatorname{Def}(V_\omega)$对其元素的任意并都封闭吗？
4. @prop:cstr-levels第4部分的证明在哪里固定了有限多个对象？为什么这不算使用选择公理？
:::
