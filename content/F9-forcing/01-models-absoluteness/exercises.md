---
title: 练习
---

::: exercise exr:absm-union {level=1}
1. 计算$A = V_3$的$\bigcup A$，并证明并集公理在$V_4$中成立。
2. 证明它在传递集$\{0, 1, \{1\}, \{1, \{1\}\}\}$中不成立。
:::

::: exercise exr:absm-code {level=1}
求$\{0, \{1\}\}$的编码。哪个集合的编码是20？这两个集合中有传递集吗？
:::

::: exercise exr:absm-natural {level=1}
把“$x$是自然数”写成$\Delta_0$公式。然后找出你的公式中在$x = \{1\}$处为假的部分。
:::

::: exercise exr:absm-pairing-infinity {level=1}
找出一个传递集，使得配对公理成立而无穷公理不成立。这样的集合可以是有限的吗？
:::

::: exercise exr:absm-onto {level=2}
把“$f$是从$a$到$b$的满射函数”写成$\Delta_0$公式。找出一个非传递集合$M'$，它含有$f, a, b$，使该公式在$\mathbf{V}$中为真，在$M'$中为假。
:::

::: exercise exr:absm-countable {level=2}
设$M \subseteq N$是ZFC的传递模型。

1. 设$x \in M$在$M$中可数。证明$x$在$N$中可数。
2. 证明逆命题可以不成立：取可数的$M$，令$N = \mathbf{V}$。把$x$取为一个序数。
3. “$x$是不可数的”朝哪个方向传递？
:::

::: exercise exr:absm-h-omega {level=2}
证明$H(\omega) = V_\omega$。在这个集合中，哪条ZFC公理不成立？
:::

::: exercise exr:absm-h-omega-one {level=2}
证明$|H(\omega_1)| = 2^{\aleph_0}$。为证上界，取函数$f$：$\omega$→$\{x\} \cup \operatorname{TC}(x)$，满足$f(0) = x$，并用$\omega$上的关系$\{(m, n) : f(m) \in f(n)\}$来编码$x \in H(\omega_1)$。
:::

::: exercise exr:absm-v-omega-one {level=2}
证明替换公理在$V_{\omega_1}$中不成立。利用$\omega$上所有良序组成的集合。
:::

::: exercise exr:absm-intersection {level=2}
设$M$和$N$都是传递集，且配对公理在其中成立。

1. 假设对所有$a, b \in M$都有$\{a, b\} \in M$，对$N$也同样成立。证明配对公理在$M \cap N$中成立。
2. 设$N_0 = \{0, 1, \{1\}\}$、$N_{n+1} = N_n \cup \{N_n\}$和$N = \bigcup_n N_n$。证明配对公理在$\omega$和$N$中成立，在$\omega \cap N$中不成立。
:::

::: exercise exr:absm-cofinality {level=2}
设$M \subseteq N$是ZFC的传递模型，$\lambda \in M$是极限序数。

1. 证明$\operatorname{cf}^N(\lambda) \le \operatorname{cf}^M(\lambda)$。因此，“$\lambda$是正则基数”可由$N$推得$M$。（待定）
2. 举一个两种共尾数不同的例子。
:::

::: exercise exr:absm-height {level=2}
设$M$是传递集，$\alpha$是不在$M$中的最小序数。

1. 证明$\alpha = M \cap \mathbf{Ord}$。求$M = V_{\omega + \omega}$和$M = H(\omega_1)$时的$\alpha$。
2. 设去掉幂集公理后的ZF公理在$M$中成立。证明$\alpha$对序数的和、积和幂封闭。$\alpha$能等于$\omega^\omega$吗？
:::

::: exercise exr:absm-compute {level=2 compute=true}
$V_4$的非空传递子集中，元素个数不超过6的称为小模型。用程序列出这些集合，或使用包`examples/F9/models`。每种大小各有多少个？每条公理在多少个模型中成立？哪些模型满足最多的公理？
:::

::: exercise exr:absm-lean {level=2 lean=true}
Mathlib 以 `ZFSet.pair x y = {{x}, {x, y}}`定义有序对。引理 `ZFSet.rank_singleton`和 `ZFSet.rank_pair`给出了 $\{x\}$和 $\{x, y\}$的秩。在 Lean 中证明 `ZFSet.pair x y`的秩为 $\max(\operatorname{rank}(x), \operatorname{rank}(y)) + 2$。
:::

::: exercise exr:absm-wrong-numbers {level=3}
设$\Lambda$是包含扩张性与无穷公理且足够长的ZF公理体系的有限定理列表。设$(M, E)$是一个带有某种关系的集合，其中$\Lambda$成立。记$\omega^M$为$(M, E)$在$\omega$处所取的元素。如果$M$中满足$n \mathrel{E} \omega^M$的元素$n$，在关系$E$下，不与$\omega$同构，则该模型的自然数是错误的。

1. 证明具有良基础关系$E$的模型中不存在错误的自然数。
2. 利用紧性定理证明$\Lambda$存在一个具有错误自然数的模型。
:::

::: exercise exr:absm-inaccessible-ctm {level=3}
若存在一个不可达基数，则存在一个可数的传递集，其中ZFC的所有公理都成立。该证明需要哪一句关于集合的内容？
:::

::: exercise exr:absm-least-model {level=3}
假设某个$V_\alpha$是ZFC的一个模型，令$\alpha$为最小的这样的序数。证明$\operatorname{cf}(\alpha) = \omega$。若紧致性更大，则构造位于$\alpha$之下的序数$\beta_0 < \beta_1 < \cdots$，使得$V_\beta \preccurlyeq V_\alpha$成立，其上确界为$\beta$。
:::

::: exercise exr:absm-quine-atom {level=4 source=rieger1957}
我们在ZF公理系统中构造一个包含集合$x = \{x\}$的世界。设$F$为交换$0$与$1$而保持其他集合不变的类函数。定义一个新的关系为$x \mathrel{E} y \iff x \in F(y)$。对于一个公式$\varphi$，令$\varphi^E$为$\varphi$中将$E$替换为$\in$的结果。

1. 证明$0$是唯一具有$x$的$x \mathrel{E} 0$。新世界中哪个集合是空集？
2. 对每个集合$s$，都存在唯一的$y$，使得$x \mathrel{E} y \iff x \in s$对所有$x$成立。由此可得，扩展性对$E$成立。
3. 证明配对公理、并集公理、幂集公理、分离公理和替换公理中的$\sigma^E$。
4. 证明$\sigma^E$对无穷情况成立。若选择公理成立，则证明$E$对不相交族的形式成立。
5. 推论：若ZF一致，则去掉基础公理的ZF与句子$\exists x\, (x = \{x\})$一致。
:::

## 谈谈它

- 向朋友解释：一个可数集合怎么能说实数轴是不可数的？它漏掉了哪个函数？
- 你日常生活中哪些数学概念是绝对的，哪些不是？将十个这样的概念分类。
- *教学* 用$V_4$说明在传递集上扩展性成立，而配对公理不成立。
- 项目：画出最多包含4个元素的传递集，并标记每个集合中哪些公理成立。
