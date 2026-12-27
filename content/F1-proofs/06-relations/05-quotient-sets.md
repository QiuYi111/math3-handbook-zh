---
title: 商集与良定义函数
---

等价关系把一个集合分成若干类。下一步是把每个类看成一个对象。钟表上的12个小时就是整数模12的各个类，而且小时可以相加：10点再过4小时是2点。本节会精确地说明这类由类组成的集合，并解释使用它们时唯一要注意的一个问题。

## 商集

::: definition def:quotient-set (商集)
设$\sim$是集合$A$上的一个等价关系。$A$关于$\sim$的**商集**是等价类组成的集合，
$$ A/{\sim} = \{[a] : a \in A\} . $$
商映射是函数$q \colon A \to A/{\sim}$，它满足$q(a) = [a]$。
:::

$A/{\sim}$的元素是集合，也就是类，但我们把每个类看成一个对象。商映射是满射，因为每个类$[a]$的值是$q(a)$。两个元素取值相同，当且仅当它们等价，由@prop:class-equal-or-disjoint可知。

::: example ex:rel-integers-mod-n (模 n 的整数)
对于$\mathbb{Z}$上模$n$的同余关系，商集记作$\mathbb{Z}_n$，或记作$\mathbb{Z}/n\mathbb{Z}$。它恰好有$n$个元素，
$$ \mathbb{Z}_n = \{[0], [1], \dots, [n - 1]\} . $$
每个整数都同余于它除以$n$的余数，所以每个类都是$[0], \dots, [n - 1]$中的一个。这$n$个类互不相同，因为两个不同的余数$r \neq s$都在$\{0, \dots, n - 1\}$中，它们的差小于$n$，所以$n$不整除$r - s$。钟表上的12个小时就是$\mathbb{Z}_{12}$。
:::

## 良定义函数

我们希望在商集上定义函数。自然的想法是取一个类，选取一个代表元进行计算。要使这种做法成立，计算结果必须与所选的代表元无关。

::: example ex:rel-not-well-defined (一个不是函数的规则)
试着用$f([a]) = a$来定义$f \colon \mathbb{Z}_4 \to \mathbb{Z}$。此时$[0] = [4]$，但这个规则却给出$f([0]) = 0$和$f([4]) = 4$。这个规则对$\mathbb{Z}_4$的同一个元素给出了两个不同的值，所以它没有定义一个函数。改为用$g([a]) = a^2$作为从$\mathbb{Z}_4$到$\mathbb{Z}_4$的规则，它取值为$[a^2]$。现在$[0] = [4]$和$[0^2] = [0] = [16] = [4^2]$，下面的命题将说明这个规则定义了一个函数。
:::

如果等价的两个代表元总是给出相同的值，商集上的规则就是良定义的。下面的命题说明，这个条件就足够了。

::: proposition prop:well-defined-quotient-map (商集上的函数)
设$\sim$是$A$上的等价关系，设$g \colon A \to B$是一个函数，满足
$$ a \sim a' \implies g(a) = g(a') \qquad \text{for all } a, a' \in A . $$
那么对每个$a \in A$，恰好存在一个函数$\bar g \colon A/{\sim} \to B$满足$\bar g([a]) = g(a)$。换句话说，$\bar g \circ q = g$。
:::

::: proof
我们用它的图像来定义$\bar g$，像@def:function中那样：令$\Gamma$是由所有$([a], g(a))$组成的集合，其中$a \in A$。我们验证每个类$C \in A/{\sim}$恰好是$\Gamma$中一个数对的第一个坐标。至少有一个数对，因为对某个$a$，有$C = [a]$。假设$([a], g(a))$和$([a'], g(a'))$都是$\Gamma$中的数对，且$[a] = [a']$。那么由@prop:class-equal-or-disjoint，$a \sim a'$，所以由假设，$g(a) = g(a')$，从而这两个数对相等。因此$\Gamma$是函数$\bar g$的图像，并且$\bar g([a]) = g(a)$。

如果$h$是另一个函数，对每个$a$都有$h([a]) = g(a)$，则$h$和$\bar g$在每一类上都一致，因为每一类都具有形式$[a]$。所以$h = \bar g$由@prop:fun-equal-functions得出。
:::

::: lean prop:well-defined-quotient-map
:::

当我们通过一个代表元的公式来定义商集上的函数时，需验证该公式是良定义的，这即是检验@prop:well-defined-quotient-map的条件。

::: example ex:rel-addition-mod-n (模 n 的加法和乘法)
我们用以下方式定义$\mathbb{Z}_n$中两个类的和与积：
$$ [a] + [b] = [a + b], \qquad [a] \cdot [b] = [ab] . $$
我们验证这两个规则都是良定义的。设$a \equiv a'$和$b \equiv b' \pmod{n}$，因此$a - a' = nk$和$b - b' = nl$。于是
$$ (a + b) - (a' + b') = n(k + l), \qquad ab - a'b' = a(b - b') + (a - a')b' = n(al + kb') . $$
所以$a + b \equiv a' + b'$和$ab \equiv a'b' \pmod{n}$，并且右边的类与代表元的选取无关。在钟表上，$[10] + [4] = [14] = [2]$在$\mathbb{Z}_{12}$中成立。
:::

这些规则接受两个类作为输入，所以它们是$\mathbb{Z}_n \times \mathbb{Z}_n$上的函数。验证方法与@prop:well-defined-quotient-map相同，只是用一个代表元的地方换成了一对代表元。

## 用自然数的数对表示整数

假设你知道自然数$\mathbb{N} = \{0, 1, 2, \dots\}$及其加法，但还不知道负数。商集能构造出整数。思路是：一对自然数$(a, b)$代表差$a - b$，这个差可能是负数。许多对代表同一个差：$(3, 1)$、$(4, 2)$和$(7, 5)$都代表2。条件$a - b = c - d$用到了减法，但我们还没有减法，所以把它写成$a + d = b + c$。

::: definition def:int-pair (整数作为数对的类)
在$\mathbb{N} \times \mathbb{N}$中，$(a, b) \sim (c, d)$表示$a + d = b + c$。整数是商集$(\mathbb{N} \times \mathbb{N})/{\sim}$的元素。
:::

我们必须检查$\sim$是不是等价关系。它满足自反性，因为$a + b = b + a$；也满足对称性，因为由$a + d = b + c$可得$c + b = d + a$。为验证传递性，设$a + d = b + c$和$c + f = d + e$。把两个等式相加，得
$$ a + d + c + f = b + c + d + e . $$
现在在两边约去$c + d$，这在$\mathbb{N}$中是允许的，得到$a + f = b + e$，即$(a, b) \sim (e, f)$。@fig:int-from-pairs显示了这些类：每一类都是网格$\mathbb{N} \times \mathbb{N}$中的对角线。

::: figure fig:int-from-pairs {fig=f1-int-from-pairs width=0.45}
画出数对$(a, b)$，其中$0 \leq a, b \leq 5$。每条虚线连接同一类中的数对，虚线旁的标签就是这一类所代表的整数$a - b$。$(3, 1)$所在的类是整数2。
:::

::: proposition prop:int-from-pairs (由数对构造整数)
令$\sim$表示关系@def:int-pair。

1. 每类恰好包含一个形式为$(m, 0)$或$(0, m)$与$m \in \mathbb{N}$的配对，其中$(0, 0)$计一次。
2. 规则$[(a, b)] + [(c, d)] = [(a + c, b + d)]$定义明确。
3. 映射$\mathbb{N} \to (\mathbb{N} \times \mathbb{N})/{\sim}$，$m \mapsto [(m, 0)]$，是单射，并且保持加法：$[(m, 0)] + [(k, 0)] = [(m + k, 0)]$。
:::

::: proof
1. 设$(a, b)$是一对数对。若$a \geq b$，令$m = a - b \in \mathbb{N}$。那么$a + 0 = b + m$，所以$(a, b) \sim (m, 0)$。若$a < b$，令$m = b - a$。那么$a + m = b + 0$，所以$(a, b) \sim (0, m)$。这种形式中两个不同的数对不等价：$(m, 0) \sim (k, 0)$表示$m = k$，$(0, m) \sim (0, k)$表示$k = m$，$(m, 0) \sim (0, k)$表示$m + k = 0$，所以$m = k = 0$。

2. 设$(a, b) \sim (a', b')$和$(c, d) \sim (c', d')$，所以$a + b' = b + a'$和$c + d' = d + c'$。相加得$(a + c) + (b' + d') = (b + d) + (a' + c')$，这说明$(a + c, b + d) \sim (a' + c', b' + d')$。

3. 若$[(m, 0)] = [(k, 0)]$，则$m + 0 = 0 + k$，所以$m = k$。按第2部分的规则，和是$[(m + k, 0 + 0)] = [(m + k, 0)]$。
:::

所以，类$[(m, 0)]$可以表示自然数$m$，我们把类$[(0, m)]$记作$-m$。第1部分说明，每个整数都可写成某个自然数$m$对应的$m$或$-m$，和你想的一样。第11章完成这个构造：它定义乘法和序关系，证明算术法则，并用同样的方法从整数构造有理数。

::: check chk:rel-quotients
1. 在$\mathbb{Z}_{12}$中计算$[5] + [9]$和$[5] \cdot [9]$，写成类的形式$[r]$，其中$0 \leq r < 12$。
2. 从$\mathbb{Z}_6$到$\mathbb{Z}_6$的规则$f([a]) = [2a]$是否定义明确？从$\mathbb{Z}_6$到$\mathbb{Z}_4$的规则$h([a]) = [a]$是否定义明确？
3. 形式为$(m, 0)$或$(0, m)$的数对中，哪一对属于$(2, 7)$所在的类？这个类表示哪个整数？
:::
