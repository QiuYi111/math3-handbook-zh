---
title: 递归是绝对的
---

$x$的秩由$x$中元素的秩定义。设$M$是传递的，且$x \in M$。$\operatorname{rank}(x)$的计算向下进行到$x$的元素，再到这些元素的元素，依此类推，并且始终保持在$M$中。如果$M$也能把整个计算写成一个集合，那么$M$就能求出正确的值。对于$x = \{\{1\}, 2\}$，这个集合就是函数
$$ \{(0, 0), \ (1, 1), \ (\{1\}, 2), \ (2, 2)\} $$
定义在$\operatorname{TC}(x)$上，并且$\operatorname{rank}(x) = \max(2, 2) + 1 = 3$。

## 对一个类的递归

F3 证明了序数上的递归（@thm:tfr-recursion）以及具有良基关系的集合上的递归（@thm:tfr-recursion-wf）。我们需要在类上进行这种递归。设$A$为一个类，$R$为一个由数对构成的类。对每个$x \in A$，令$\operatorname{pred}_R(x) = \{y \in A : y \mathrel{R} x\}$。如果每个$\operatorname{pred}_R(x)$都是集合，我们就说$R$在$A$上是*集状的*。如果每个非空集合$X \subseteq A$都有一个$R$-极小元，我们就说$R$在$A$上是*良基的*。例如，由基础公理，$\in$在$\mathbf{V}$上是集状且良基的。

::: theorem thm:absm-recursion (递归是绝对的)
设$R$是类$A$上的一个良基础且集状关系，设$G$是定义在所有集合对上的二元类函数。

1. 去掉幂集公理的 ZF 可证明：存在唯一的类函数$F$，其定义域为$A$，使得
$$ F(x) = G(x, F \restriction \operatorname{pred}_R(x)) \quad \text{for each } x \in A . $$ {#eq:absm-recursion}
2. 设$M$是一个传递类，其中ZF公理体系去掉幂集公理后成立。假设$A$、$R$和$G$是由参数在$M$中的公式，并且对$M$绝对成立，且$\operatorname{pred}_R(x) \in M$对每个$x \in A \cap M$成立。则$F$对$M$绝对成立：对每个$x \in A \cap M$，有$F(x) \in M$和$F^M(x) = F(x)$。
:::

第二部分中的函数$F^M$是$M$的实例像其自身那样读第一部分时得到的函数。$G$是绝对的，这也意味着由@def:absm-absolute，$G(x, s) \in M$对$x, s \in M$成立。参数必须在$M$中，因为$M$在自己的替换情形中用到这些公式。初读时，可跳过第一部分的证明，直接读第二部分。

::: proof
*第一部分。* 如果对每个$y \in d$都有$\operatorname{pred}_R(y) \subseteq d$，我们就说集合$d \subseteq A$是*闭的*。一个*近似*是一个函数$s$，其定义域$d$是闭集，并且对每个$y \in d$都有$s(y) = G(y, s \restriction \operatorname{pred}_R(y))$。

*两个近似$s$和$s'$在两者都有定义的地方一致。* 若不然，令$X$为所有满足$s(y) \ne s'(y)$的$y \in \operatorname{dom} s \cap \operatorname{dom} s'$组成的集合，并令$y$为$X$的一个$R$-极小元。那么$\operatorname{pred}_R(y)$是两个定义域的子集，且$s$和$s'$在它上面一致。于是$s(y) = G(y, s \restriction \operatorname{pred}_R(y)) = G(y, s' \restriction \operatorname{pred}_R(y)) = s'(y)$，这与$y$的选择矛盾。

每个$x \in A$都在一个闭集之中。设$d_0 = \{x\}$和$d_{n+1} = \bigcup \{\operatorname{pred}_R(y) : y \in d_n\}$。这些集合通过替换、并集以及对$\omega$的递归构造而存在，且$\operatorname{cl}(x) = \bigcup_{n} d_n$是闭集。它是包含$x$的最小闭集。

*每个$x \in A$都在某个近似函数的定义域中。* 假设这对$x$不成立。令$X$为不在任何近似函数定义域中的$y \in \operatorname{cl}(x)$组成的集合。它包含$x$，所以它有一个$R$-极小元$y$。每个$z \in \operatorname{pred}_R(y)$都属于$\operatorname{cl}(x)$而不属于$X$，所以存在一个近似函数，其定义域包含$z$。该函数限制到$\operatorname{cl}(z)$上得到的$s_z$也是近似函数，并且它是唯一以$\operatorname{cl}(z)$为定义域的近似函数。由替换和并集，$s = \bigcup \{s_z : z \in \operatorname{pred}_R(y)\}$是一个集合。函数$s_z$在两者都有定义的地方一致，所以$s$是近似函数，且$\operatorname{pred}_R(y) \subseteq \operatorname{dom} s$。因为$y$不在任何近似函数的定义域中，所以$y \notin \operatorname{dom} s$。因此$s \cup \{(y, G(y, s \restriction \operatorname{pred}_R(y)))\}$是一个函数。它是定义域包含$y$的近似函数，这就得到矛盾。

因此，我们可以用下面的公式定义$F(x) = v$：
$$ \exists s\ (s \text{ is an approximation} \wedge x \in \operatorname{dom} s \wedge s(x) = v) . $$ {#eq:absm-recursion-formula}
这个$F$是$A$上的类函数，并且在每个近似的定义域上与它一致。所以它满足@eq:absm-recursion。如果$F'$也满足它，那么$F'$限制到$\operatorname{cl}(x)$上是一个近似，所以$F'(x) = F(x)$。

*第二部分。* 首先我们验证第一部分可以在$M$内应用。设$x \in A \cap M$。在$M$意义下$x$的前驱组成的集合是$\{y \in M : y \in A \wedge y \mathrel{R} x\}$，因为$A$和$R$是绝对的。这个集合就是$\operatorname{pred}_R(x)$，因为$\operatorname{pred}_R(x) \in M$，并且$M$是传递的。所以$M$说明$R$是集状的。$M$还说明$R$是良基的：非空的$X \in M$如果满足$X \subseteq A$，就有$\mathbf{V}$中的一个$R$-极小元$y$，并且$y \in X \subseteq M$在$M$中是$R$-极小的。所以第一部分在$M$中成立，它给出$A \cap M$上的一个类函数$F^M$，取值于$M$。

接下来，“$s$是一个近似”对$M$是绝对的。设$s \in M$是以$d$为定义域的函数。“$d \subseteq A$”和“$d$是闭的”在$M$中意思相同，因为$\operatorname{pred}_R(y)$也是这样。对$y \in d$，集合$s \restriction \operatorname{pred}_R(y)$由$M$中的分离公理可知属于$M$，而且它的意义相同。由于$G$是绝对的，方程$s(y) = G(y, s \restriction \operatorname{pred}_R(y))$在$M$中成立当且仅当它成立。

现在设$x \in A \cap M$和$v = F^M(x)$。由$M$中的@eq:absm-recursion-formula，存在$s \in M$，它是$M$中的一个近似，并且$s(x) = v$。那么$s$是近似，因此$F(x) = s(x) = v$。所以$F(x) = F^M(x) \in M$。
:::

::: remark rem:absm-finite-list (有限个公理就足够了)
对于给定的$A$、$R$和$G$的公式，第一部分的证明只用到有限多个分离公理和替换公理的情形。所以，对于每个传递类$M$，只要某个有限的公理表$\Lambda$中的公理在它里面成立，第二部分就成立。这个表依赖于$A$、$R$和$G$。第1.7节需要这一点，因为在那里$M$只满足有限个公理。
:::

## 接下来的内容是

::: proposition prop:absm-recursive-notions (由递归定义的概念)
设$M$是一个传递类，其中ZF公理体系去掉幂集公理后成立。则$\omega \in M$和$V_\omega \in M$成立，且这些函数对$M$是绝对的。

1. $x \mapsto \operatorname{TC}(x)$ 和 $x \mapsto \operatorname{rank}(x)$。
2. 序数的和$\alpha + \beta$、积$\alpha \cdot \beta$与幂$\alpha^\beta$，其中$\alpha \ge 1$表示幂运算。
3. 阿克尔曼在$\omega$上定义的函数$d$，它把一个编码映射为它对应的遗传有限集，以及$n \mapsto V_n$，其中$n \in \omega$。
4. 公式的编码组成的集合，以及集合$A \in M$、$\varphi$是一个编码和取值于$A$的赋值$a$之间的关系$(A, \in) \models \varphi[a]$。
:::

::: proof
对每个函数，我们给出$A$、$R$和$G$。在每种情形中，$A$和$R$是绝对的，$M$中一点的前驱组成$M$中的一个集合，并且$G$是由通过@prop:absm-basic-notions得到的绝对函数构造出来的。

*第一部分。* 设$A = \mathbf{V}$，令$R$为$\in$，从而$\operatorname{pred}_R(x) = x$。对闭包取$G(x, s) = x \cup \bigcup \operatorname{ran} s$，因为$\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$。对秩取$G(x, s) = \bigcup \{\beta \cup \{\beta\} : \beta \in \operatorname{ran} s\}$，因为序数集合的上确界就是它的并集（@prop:cum-rank-properties）。

*第二部分.* 设 $A = \mathbf{Ord}$ 与 $\in$，并固定 $\alpha \in M$。递推关系为
$$ \alpha + \beta = \alpha \cup \{\alpha + \gamma : \gamma < \beta\}, \qquad \alpha \cdot \beta = \bigcup_{\gamma < \beta} (\alpha \cdot \gamma + \alpha) , $$
以及$\alpha^\beta = 1 \cup \bigcup_{\gamma < \beta} (\alpha^\gamma \cdot \alpha)$。和由第一个递归是绝对的。然后它可以用于积中的函数$G$，而积又可以用于幂中的函数。

*第三部分。* 集合$\omega$根据@prop:absm-axiom-tests的第7部分属于$M$。设$A = \omega$，并且当二进制数$n$的第$m$位为1时，设$m \mathrel{R} n$。这个关系是绝对的，因为根据第二部分，幂$2^m$是绝对的。由@thm:zfc-ackermann，函数$d$由$d(n) = \{d(m) : m \mathrel{R} n\}$给出，所以$G(n, s) = \operatorname{ran} s$。在$M$中应用替换，$d$的值域$V_\omega$属于$M$。于是$V_n = \{x \in V_\omega : \operatorname{rank}(x) < n\}$。

*第四部分。* 我们用元组$(0, i, j)$、$(1, i, j)$、$(2, \varphi)$、$(3, \varphi, \psi)$和$(4, i, \varphi)$来编码$x_i \in x_j$、$x_i = x_j$、$\neg \varphi$、$\varphi \wedge \psi$和$\exists x_i\, \varphi$。这里$i, j \in \omega$，元组的各部分都在它的传递闭包中。其他符号都是缩写。所有编码都在$V_\omega$中。“$x$是一个编码”是关于$V_\omega$、按关系$y \in \operatorname{TC}(x)$的递归：$x$是一个编码，如果它是这些元组之一且其各部分都是编码，或者是$i$和$j$的数。

为了定义真值，固定$A \in M$。一个赋值是从$\omega$的某个有限子集到$A$的函数$a$。所有赋值的集合属于$M$，因为它是具有$n$个元素的赋值集合的并。这些集合来自一个关于$n$的递归，每次添加一个有序对。令$\operatorname{Sat}(\varphi)$为这样的赋值$a$的集合：它定义在$\varphi$的所有自由变元上，并且满足$(A, \in) \models \varphi[a]$。例如，若$a$定义在$\exists x_i\, \varphi$的自由变元上，且某个$b \in A$满足$a[i \mapsto b] \in \operatorname{Sat}(\varphi)$，则$a \in \operatorname{Sat}(\exists x_i\, \varphi)$。这里$a[i \mapsto b]$是赋值$a$，它在$i$处的值改为$b$。其他编码的条款是同类条款。因此，$\operatorname{Sat}$是一个关于编码的递归，其函数$G$中的所有量词都受$A$、$\omega$或赋值集的界，而这些集合属于$M$。
:::

第四部分说明，传递模型对集合内的真值不会判断错误。如果$A \in M$且$M$说明$(A, \in)$是ZFC的模型，那么它确实就是。

函数$\alpha \mapsto V_\alpha$不在列表中。对于$\alpha > \omega$，集合$V_\alpha$由幂集构造得出。如果幂集公理在$M$中成立，则该函数在$M$中给出$V_\alpha^M = V_\alpha \cap M$，因为秩是绝对的。

## 良基关系

::: proposition prop:absm-well-founded (良基性是绝对的)
设$M$是一个传递类，其中ZF公理体系去掉幂集公理后成立。设$A \in M$，且设$R \in M$是$A$上的一个关系。则$R$在$A$上是良基础的，当且仅当“$R$在$A$上是良基础的”在$M$中为真。
:::

::: proof
设$R$在$A$上是良基的。该命题为$\Pi_1$，因此由@cor:absm-sigma-one可推至$M$。

现在设该命题在$M$中为真。我们在$M$中应用@thm:absm-recursion的第1部分，其中集合为$A$，关系为$R$，函数为$G(x, s) = \bigcup \{\beta \cup \{\beta\} : \beta \in \operatorname{ran} s\}$。它给出一个从$A$到$M$中序数的函数$\rho \in M$，使得当$y \mathrel{R} x$时$\rho(y) < \rho(x)$。由替换公理，它是$M$中的一个集合。“函数”“序数”和“$<$”都是绝对的，因此$\rho$在$\mathbf{V}$中具有同样的性质。设$X \subseteq A$是一个非空集合，不论它是否属于$M$。满足$x \in X$的序数$\rho(x)$中有一个最小的，记为$\rho(m)$。那么没有$y \in X$满足$y \mathrel{R} m$，因此$m$在$X$中是$R$-极小的。
:::

函数$\rho$是这样一个见证：它既适用于关于$A$的所有子集的陈述，也适用于那些$M$不具有的子集。因此，“$R$是良基的”在ZF中是$\Delta_1$的：它等价于“存在一个从$A$到序数的函数，它沿$R$递增”。

::: example ex:absm-false-well-founded (一个过小的模型)
设$R = \{(2n + 2, 2n) : n \in \omega\}$是$\omega$上的关系。偶数集合没有$R$-最小元，因此$R$不是良基的。

设$M$是包含$\omega$和$R$的最小传递集。集合$\omega$在$M$中的唯一无限子集是$\omega$本身，而$1$在其中是$R$-极小的。在非空有限集中，最大元素是$R$-极小的。因此，“$R$在$\omega$上是良基的”在$M$中为真。模型$M$没有偶数集。分离公理在$M$中失效，本应给出$\rho$的递归也同样失效。
:::

::: check chk:absm-recursion
1. 对于秩的递归，写出这样一个近似：它的定义域是包含$x = \{1, \{\{1\}\}\}$的最小定义域。
2. 设$M$是不含幂集公理的ZF的传递模型，并设$\alpha, \beta \in M$为序数。为什么$\alpha + \beta \in M$？$\omega + \omega \in M$是否成立？
3. 在@ex:absm-false-well-founded中，@prop:absm-well-founded的证明过程中发生了什么？哪一步无法在$M$中实现？
:::
