---
title: 练习
---

::: exercise exr:pa-numerals {level=1}
在$\mathsf{Q}$中推理，并在每一步说明所用的公理。

1. 推导$\bar{2} + \bar{2} = \bar{4}$和$\bar{2} \cdot \bar{2} = \bar{4}$。
2. 推导$\bar{1} \neq \bar{3}$。
3. 推导$\bar{1} < \bar{3}$，并为 Q8 给出一个见证$z$。
:::

::: exercise exr:pa-bounded {level=1}
1. 下列哪些公式是有界的？$\exists y < x \; (y \cdot y = x)$；$\forall y \, (y < x \to y + y < x + x)$；$\exists y < y \; (x = y)$；$\exists y \, (x < y)$。
2. 写出有界公式，表示$x$整除$y$；$x$是平方数；$z$是$x$和$y$的最大公约数。
3. 使用@prop:pa-delta-zero-absolute证明$\mathsf{Q} \vdash \exists y < \bar{5} \; (y \cdot y = \bar{9})$。
:::

::: exercise exr:pa-periodic {level=1}
下列$\mathbb{N}$的子集从某一点开始是否是周期性的？哪些可以在$\mathfrak{N}_+$中定义？

1. $3$的倍数。
2. 末位是$7$的数。
3. 质数。
4. $\{0, 1, 5\} \cup \{ n : n \geq 10 \}$.
5. $2$的幂。
:::

::: exercise exr:pa-successor {level=2}
1. 对$x$作归纳，证明$\mathsf{PA} \vdash S(x) \neq x$。
2. 证明 $\mathsf{PA} \vdash x + y = x \to y = 0$ 和 $\mathsf{PA} \vdash x + y = 0 \to (x = 0 \wedge y = 0)$。
3. 证明$\mathsf{Q}$不能推出$x + y = x \to y = 0$。
:::

::: exercise exr:pa-q-model {level=2}
设$\mathfrak{M}$是$\mathsf{Q}$的模型，如@prop:pa-q-not-commutative所述。

1. 为$x = a$和$y = 3$、以及$x = 2$和$y = b$验证 Q7。
2. $\mathfrak{M}$满足$\forall x \, (0 + x = x)$吗？满足$\forall x \, \forall y \, (x \cdot y = y \cdot x)$吗？
3. 找出一个公式$\varphi(x, y)$，使得$\mathfrak{M}$不满足$\mathrm{I}_\varphi$。
:::

::: exercise exr:pa-sigma-one {level=2}
1. 设$\sigma$是$\Sigma_1$句子$\exists x \, (x \cdot x = \bar{2} \cdot x + \bar{8})$。证明$\mathsf{Q} \vdash \sigma$，并给出见证。
2. 句子$\exists x \, (S(x) = x)$是$\Sigma_1$句子，且在$\mathfrak{N}$中为假。证明$\mathsf{Q}$不能证明它的否定。
3. $\mathsf{PA}$能证明它的否定吗？
:::

::: exercise exr:pa-no-sup {level=2}
设$\mathfrak{M}$是$\mathsf{PA}$的一个非标准模型。

1. 证明标准部分在$M$中没有最小上界：每一个非标准上界$c$都有一个更小的上界。
2. 证明非标准元素的集合没有最小元素。
3. 为什么第2部分不与@prop:pa-least-number矛盾？
:::

::: exercise exr:pa-descending {level=2}
设$c$是$\mathsf{PA}$的一个模型中的非标准元素。

1. 构造一个非标准元素序列$c = c_0 > c_1 > c_2 > \dots$，每个元素所在的块都低于前一个元素所在的块。
2. 构造一个元素序列$c < c_1' < c_2' < \dots$，每个元素所在的块都高于前一个元素所在的块。
3. 在$\mathbb{N}$中，每一个严格递减的数列都是有限的。在$\mathfrak{M}$中，证明这一事实的哪一部分失败了？
:::

::: exercise exr:pa-goodstein-hand {level=2}
1. 把$35$和$100$写成遗传$2$进制表示。
2. 计算从$5$出发的Goodstein序列的前四项。
3. 证明对每个$m \geq 4$，序列$m$都满足$g_1 > g_0$。
:::

::: exercise exr:pa-compute {level=2 compute=true}
使用例子/F2/arith中的函数`Goodstein`、`Hereditary`和`Sat`。

1. 打印从$1$、$2$和$3$出发的序列直到末尾，以及从$4$出发的序列的前$20$项，每一项都附上它在当前底数下的遗传表示。
2. 从$4$出发的序列从第几步起会出现超过$10^4$的项？超过$10^5$的呢？
3. 使用`Sat`列出满足$\forall y < x \; \forall z < x \; \neg (y \cdot z = x)$的所有$x < 100$。为什么这个列表包含$0$和$1$？
:::

::: exercise exr:pa-arith-laws {level=3}
证明$\mathsf{PA}$中@prop:pa-add-commutative和@prop:pa-order的其余部分。

1. 消去律：$x + z = y + z \to x = y$。
2. 乘法法则：$x \cdot (y + z) = x \cdot y + x \cdot z$、$0 \cdot x = 0$、$S(x) \cdot y = x \cdot y + y$、$x \cdot y = y \cdot x$和$(x \cdot y) \cdot z = x \cdot (y \cdot z)$，按这样的顺序：每一步只使用前面已经得到的法则。
3. @prop:pa-order的第5部分。
:::

::: exercise exr:pa-underspill {level=3}
设$\mathfrak{M}$为$\mathsf{PA}$的一个非标准模型，设$\varphi(x, \bar{b})$为带有参数的公式。

1. 证明*下溢原理*：若$\varphi$在每个非标准元素处成立，则存在$n \in \mathbb{N}$，使得对每个$a \geq \bar{n}$，$\varphi$都成立。
2. 证明：若$\varphi$在任意大的标准元素处成立，则它在某个非标准元素处也成立。提示：对$\exists y \, (x \leq y \wedge \varphi(y, \bar{b}))$应用溢出原理。
:::

::: exercise exr:pa-nonstandard-prime {level=3}
设$\mathfrak{M}$是$\mathsf{PA}$的非标准模型，设$\pi(x)$是@sec:pa-proves中表示“$x$是质数”的有界公式。

1. 证明：对每个$n \in \mathbb{N}$，都有$\mathfrak{M} \models \exists p \, (\bar{n} < p \wedge \pi(p))$。
2. 利用@thm:pa-overspill找出一个非标准的$p$，使$\mathfrak{M} \models \pi[p]$成立。
3. 证明$p$在$\mathfrak{M}$中除了$1$和$p$之外没有其他因数，并且$p$不能被任何满足$n \geq 2$的标准$\bar{n}$整除。
:::

::: exercise exr:pa-divisible-induction {level=3}
1. 在$\mathsf{PA}$中对$x$作归纳，证明$\forall x \, \exists y \, (y \neq 0 \wedge \forall z \, ((z \neq 0 \wedge z \leq x) \to \exists w \, (z \cdot w = y)))$。
2. 用第1部分和非标准的$x$，给出@prop:pa-divisible-element的另一个证明，不用溢出原理。
3. 设$d$如@prop:pa-divisible-element所述。证明元素$d + \bar{1}$、$2d + \bar{1}$、$3d + \bar{1}$除了$\bar{1}$外没有标准因数。
:::

::: exercise exr:pa-order-only {level=3}
$\operatorname{Th}(\mathbb{N}, <)$的非标准模型的序型不必与@thm:pa-order-type的类型相同。

1. 利用@exr:dfn-ehrenfeucht证明$\mathbb{N} + \mathbb{Z}$是$\operatorname{Th}(\mathbb{N}, <)$的一个模型，并且恰好有一个非标准块。
2. 指出@thm:pa-order-type的证明中用到加法的步骤，并说明它们中哪些对$\mathbb{N} + \mathbb{Z}$不再成立。
3. $\mathbb{N} + \mathbb{Z} + \mathbb{Z}$ 也是 $\operatorname{Th}(\mathbb{N}, <)$ 的模型吗？给出理由。
:::

::: exercise exr:pa-paris-harrington {level=4 source=paris1977}
@paris1977证明了@sec:pa-independent的加强型有限Ramsey定理在$\mathsf{PA}$中不可证。证明简单部分：通过紧致性从无限Ramsey定理推出加强型定理。假设对某些$n$、$k$和$m$，不存在$N$成立，对每个$N$取一个坏着色。使用@thm:lsk-compactness或康托尔引理构造$\mathbb{N}$的$n$元子集的着色，使得不存在单色的大集合。
:::

::: exercise exr:pa-kirby-paris {level=4 source=kirby1982}
@kirby1982证明了@thm:pa-goodstein的第2部分。阅读第1部分的证明，其中使用小于$\varepsilon_0$的序数，即满足$\omega^{\alpha} = \alpha$的最小序数$\alpha$。写出从$4$开始的序列前五项每项对应的序数，并说明这些序数递减。然后解释论文为何无法在$\mathsf{PA}$中完成该证明。
:::

::: exercise exr:pa-tennenbaum {level=4 source=kaye1991}
@kaye1991证明了@thm:pa-tennenbaum。参考其中对加法的证明。两个没有公共元素的自然数集合$A$和$B$称为*可计算不可分离*，如果不存在一个可判定集合既包含$A$又不包含$B$。取这样的两个集合，利用溢出原理找到一个元素$c$，使集合$C$（由所有满足第$n$个素数整除$c$的$n$构成）包含$A$而不包含$B$。证明：用于$+^{\mathfrak{M}}$的程序可以判定$C$。
:::
