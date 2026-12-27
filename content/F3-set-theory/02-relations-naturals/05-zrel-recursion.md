---
title: 关于 ω 的归纳与递归
---

F1把归纳法作为关于$\mathbb{N}$的公理。在ZF中，它是关于$\omega$的定理，证明只有一行：$\omega$是最小的归纳集。由归纳法可得，$\omega$连同$\emptyset$和$S$构成皮亚诺系统，于是F1的递归定理对$\omega$成立。

## 归纳法

::: theorem thm:zrel-omega-induction (对 ω 的归纳法)
设 $A \subseteq \omega$。若 $0 \in A$，且对每个 $n \in A$有 $S(n) \in A$，则 $A = \omega$。
:::

::: proof
假设指出$A$是归纳的。每个归纳集都包含$\omega$，所以$\omega \subseteq A$。有了$A \subseteq \omega$，就得到$A = \omega$。
:::

::: lean thm:zrel-omega-induction
:::

实际使用时，我们对所有$n \in \omega$证明性质$\varphi(n)$。分离公理给出集合$A = \{n \in \omega : \varphi(n)\}$，定理作用于$A$。因此，凡是集合论公式能表述的性质，F1的归纳法都成立。在@prop:zrel-nat-transitive的证明中，我们两次用到了这种形式。

::: example ex:zrel-zero-or-successor (每个非零的自然数都是一个后继数。)
设$A$为具有$n \in \omega$且满足$n = 0$或$n = S(m)$的$m \in \omega$的集合。则$0 \in A$成立，且对每个$n \in \omega$都有$S(n) \in A$，特别地，对每个$n \in A$也成立。由@thm:zrel-omega-induction知$A = \omega$。
:::

## 皮亚诺系统

::: theorem thm:zrel-omega-peano (ω 是一个皮亚诺系统)
设 $s = \{(n, S(n)) : n \in \omega\}$。则 $s$是从 $\omega$ 到 $\omega$ 的函数，且 $(\omega, 0, s)$ 是一个皮亚诺系统。
:::

::: proof
集合$s$由$\omega \times \omega$通过分离得到，因为对每个$n \in \omega$都有$S(n) \in \omega$。每个$n$都有唯一的后继，因此$s$是从$\omega$到$\omega$的函数。我们验证@def:peano-system的三个公理。

1. $s$是单射的。设$S(m) = S(n)$且$m, n \in \omega$。由于$m \in S(m) = n \cup \{n\}$，得$m \in n$或$m = n$。同样地，$n \in m$或$n = m$。若$m \ne n$，则$m \in n$且$n \in m$。由于$m$是传递的（@prop:zrel-nat-transitive），$m \in n \in m$推出$m \in m$，这被@thm:zfc-no-self-member所禁止。所以$m = n$。
2. $0$不是$s$的值：因为$n \in S(n)$，所以$S(n) \ne \emptyset$。
3. 归纳公理是 @thm:zrel-omega-induction。
:::

::: lean thm:zrel-omega-peano
:::

单射性的证明通过@thm:zfc-no-self-member用到了基础公理。没有基础公理时，我们仍能用归纳法（@exr:zrel-no-self-member-nat）证明对每个$n \in \omega$有$n \notin n$。因此，不含基础公理的 ZF 也能证明这个定理。

## 递归

F1的递归定理说：函数由它在0处的值以及由前一个值求下一个值的规则唯一确定。在 ZF 中，它表述如下。

::: theorem thm:zrel-recursion (ZF中的递归定理)
设$X$为一个集合，$a \in X$和$g \colon X \to X$。则存在且仅存在一个函数$f \colon \omega \to X$，使得
$$ f(0) = a \quad \text{and} \quad f(S(n)) = g(f(n)) \text{ for each } n \in \omega . $$
:::

::: proof
由@thm:zrel-omega-peano，$(\omega, 0, s)$是皮亚诺系统，所以 F1 的@thm:recursion-theorem恰好给出一个这样的$f$。它的证明是 ZF 中的一个证明。该证明中的闭集都是$\omega \times X$的子集，所以它们是集合$\mathcal{P}(\omega \times X)$的元素。这些闭集的集合通过分离公理由$\mathcal{P}(\omega \times X)$截取出；它们的交集是一个集合，依据是@prop:zfc-intersection-set。其余每一步都是逻辑推理，或者是皮亚诺公理的应用。
:::

::: lean thm:zrel-recursion
:::

F1的证明从上方构造出$f$，也就是遵守两条规则的最小点对集合。第二个证明从下方构造出$f$，也就是其有限部分的并。称函数$h$为一个*近似*，如果它的定义域是某个$k \in \omega$对应的$S(k)$，且$h(0) = a$，并且对每个$i \in k$有$h(S(i)) = g(h(i))$。所以近似就是$f$在$\{0, 1, \dots, k\}$上的一段。@fig:zrel-recursion-approx展示了$a = 1$和$g(x) = 2x$时的各近似。

::: figure fig:zrel-recursion-approx {fig=f3-zrel-recursion-approx width=0.85}
函数$f$在$f(0) = 1$和$f(S(n)) = 2 f(n)$下的各近似。近似$f_k$是点对$(i, 2^i)$的集合，其中$i \le k$。每一行是下一行的子集；所有行的并，也就是最后一行，是$f$。
:::

第二个证明有三个步骤，@exr:zrel-recursion-proof要求你将它们写出来。

1. 对每个$k \in \omega$，恰有一个定义域为$S(k)$的逼近$f_k$。对$k$作归纳证明：$f_0 = \{(0, a)\}$，且$f_{S(k)} = f_k \cup \{(S(k), g(f_k(k)))\}$。
2. 两个逼近在都有定义的地方一致，因此当$j \in k$时，有$f_j \subseteq f_k$。
3. 这些逼近都属于$\mathcal{P}(\omega \times X)$，因此由分离原理得到集合$H$。并集$f = \bigcup H$是一个定义域为$\omega$的函数，并满足这两条规则。

第二个证明是可以推广的证明。在第四章中，定义域是序数，而不是$\omega$。在那里，极限处的步骤没有唯一的“前一个值”，只能把各部分取并集继续下去。

## 使用类函数的递归

有时并没有一个集合$X$预先包含所有值。第1.5节中的塔有$F(0) = \omega$和$F(S(n)) = \mathcal{P}(F(n))$，而规则$x \mapsto \mathcal{P}(x)$是作用在所有集合上的类函数。第二个证明仍然有效，只需改一处。每个逼近都是集合，因为它的定义域是有限的，而且公式“$h$是定义域为$S(k)$的逼近”对每个$k$恰好定义一个$h$。替换公理给出这些逼近组成的集合$H$，而$\bigcup H$就是函数$F$。因此，对类函数$g$，@thm:zrel-recursion成立，只是用替换公理代替了集合$X$。这正是第1.5节预先说明的公式。

::: check chk:zrel-recursion
1. 证明：对除$0$以外的每个$n \in \omega$，都有$0 \in n$。
2. 设$f(0) = 0$，$f(S(n)) = S(S(f(n)))$。把逼近$f_0$、$f_1$、$f_2$写成有序对的集合。
3. 在证明@thm:zrel-omega-peano时，在哪里用到了$m$的传递性？
:::
