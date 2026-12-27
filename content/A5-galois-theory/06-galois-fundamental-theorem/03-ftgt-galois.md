---
title: Galois 扩张
---

第四章指出：有限扩张正规且可分离时，恰有$[L : K]$个自同构（@prop:sepn-aut-equality）。利用阿廷定理，我们可以再给这个列表加上两个条件。结果这四个条件彼此等价。

::: definition def:ftgt-galois-extension (伽罗瓦扩张)
有限扩张$L/K$正规且可分离时，称它为**伽罗瓦扩张**，或称$L$在$K$上是伽罗瓦的。
:::

::: lean def:ftgt-galois-extension
:::

## 四个等价条件

::: theorem thm:ftgt-galois-equiv (伽罗瓦扩张的刻画)
设$L/K$为有限扩张，且$G = \operatorname{Aut}(L/K)$。下列条件等价。

- （a）$L$是$K$上某个可分多项式的分裂域。
- (b) $L/K$是正规且可分的，即为伽罗瓦扩张。
- (c) $\lvert G\rvert = [L : K]$.
- (d) $L^G = K$.
:::

::: proof
我们证明 (a) ⇒ (c) ⇒ (d) ⇒ (b) ⇒ (a)，即@fig:ftgt-galois-diamond中的循环。

(a) ⇒ (c)。多项式的根互不相同，因此@thm:splf-aut-bound得出$\lvert G\rvert = [L : K]$。

(c) ⇒ (d)。设 $F = L^G$。则 $K \subseteq F$，且由 @thm:ftgt-artin得 $[L : F] = \lvert G\rvert = [L : K]$。由塔法则 $[F : K] = 1$，故 $F = K$。

(d) 推出 (b)。设 $\alpha \in L$，并令 $\alpha_1 = \alpha, \alpha_2, \dots, \alpha_r$为它的轨道 $\{\sigma(\alpha) : \sigma \in G\}$中的不同元素。设
$$ g = (x - \alpha_1)(x - \alpha_2)\cdots(x - \alpha_r) . $$
每个$\sigma \in G$会置换$\alpha_i$，因此它会置换$g$的因式并保持其系数不变。所以$g \in L^G[x] = K[x]$。由于$g(\alpha) = 0$，最小多项式$m_\alpha$整除$g$。每个$\alpha_i = \sigma(\alpha)$都是$m_\alpha$的根，由@prop:splf-roots-permuted可知，所以$g$整除$m_\alpha$。两者都是首一多项式，所以$m_\alpha = g$。它有互异的根，因此$\alpha$是分离的，并且在$L$上分裂。这对每一个$\alpha \in L$都成立，所以$L/K$是分离的且正规的。

(b) ⇒ (a)。写出$L = K(\alpha_1, \dots, \alpha_n)$，并令$f$为$m_{\alpha_1}, \dots, m_{\alpha_n}$中不同多项式的乘积。每个因式都是可分离的，且两个不同的首一不可约多项式没有公共根，因此$f$是可分离的。每个因式在$L$上分裂，因为$L/K$是正常的。$f$的根包含$\alpha_1, \dots, \alpha_n$，所以它们在$K$上生成$L$。因此$L$是$f$的分裂域。
:::

::: lean thm:ftgt-galois-equiv
:::

::: figure fig:ftgt-galois-diamond {fig=a5-ftgt-galois-diamond width=0.95}
@thm:ftgt-galois-equiv的四个条件及其证明中的蕴含循环。每一条箭头都依赖一个先前的结果。自同构个数的上界给出 (a) ⇒ (c)，阿廷定理给出 (c) ⇒ (d)。对轨道上的乘积给出 (d) ⇒ (b)，最小多项式的乘积给出 (b) ⇒ (a)。
:::

每个条件都有其用途。条件（a）是构造伽罗瓦扩张的方式：取一个有互异根的多项式，将其根逐个添加进来。条件（c）是一个计数，例子中检查起来最方便。条件（d）说明：被所有自同构固定的元素属于$K$，这正是证明一个数是有理数的方法。在特征为0的情形下，每个扩张都是可分离的，因此此时“伽罗瓦”等价于“正规”。

（d）⇒（b）的证明给出了超出定理叙述的结论，我们经常用到.

::: proposition prop:ftgt-orbit-minpoly (从轨道出发的最小多项式)
设$L/K$是伽罗瓦的，其群为$G$和$\alpha \in L$。则
$$ m_\alpha = \prod_{\beta}\,(x - \beta) , $$
其中$\beta$遍历互不相同的元素$\sigma(\alpha)$（$\sigma \in G$）。因此，$\alpha$在$K$上的次数等于其轨道的大小，这个大小是$[G : G_\alpha]$，这里$G_\alpha = \{\sigma \in G : \sigma(\alpha) = \alpha\}$是稳定子。
:::

::: proof
第一部分是上面步骤 (d) ⇒ (b)，因为 $L^G = K$。第二部分是轨道-稳定子定理（A3，@thm:act-orbit-stabilizer）。
:::

::: lean prop:ftgt-orbit-minpoly
:::

$\alpha$关于$K$的共轭、$m_\alpha$的根，因此是其在伽罗瓦群下的像。例如，在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，$\sqrt 2 + \sqrt 3$在$V_4$作用下的轨道是$\{\pm\sqrt 2 \pm \sqrt 3\}$，包含四个元素，这四个因子的乘积为$x^4 - 10x^2 + 1$。

## 例子与非例子

::: example ex:ftgt-galois-examples (哪些扩张是伽罗瓦扩张？)
1. @ex:ftgt-four-groups的四个扩张都是伽罗瓦扩张。每个都是一个可分多项式的分裂域：$(x^2 - 2)(x^2 - 3)$、$x^3 - 2$、$x^{p^n} - x$和$x^7 - 1$。
2. 特征不为 2 的每一切度为 2 的扩张都是伽罗瓦扩张。它等于$K(\sqrt d)$，是$x^2 - d$的分裂域，其根$\pm\sqrt d$互不相同。
3. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$不是伽罗瓦扩张，下面两个条件分别说明了这一点。它不是正规的。它的群是平凡群，阶为$1 \neq 3$。平凡群的不变域是整个$\mathbb{Q}(\sqrt[3]{2})$，而不是$\mathbb{Q}$。
4. 设$K = \mathbb{F}_p(t)$、$L = K(\beta)$，其中$\beta^p = t$，如@ex:sepn-xp-t所示。则$L/K$是正规的，但不可分。它的群是平凡群，且$L^G = L \neq K$。
:::

最后两个例子以不同方式不满足条件：第一个缺少根，第二个的不同根太少。该定理指出，这是仅有的两种不满足条件的方式。

伽罗瓦扩张在从基域向上提升时表现良好，但在向下时则不然。

::: proposition prop:ftgt-galois-over-intermediate (在中间域上的伽罗瓦扩张)
设$L/K$为伽罗瓦扩张，$E$为中间域。则$L/E$为伽罗瓦扩张，且$\operatorname{Gal}(L/E)$是$\operatorname{Gal}(L/K)$的子群，阶为$[L : E]$。
:::

::: proof
由（a），$L$是$K$上的可分$f \in K[x]$的分裂域。则$L$也由$f$的根在$E$上生成，因此是$f$在$E$上的分裂域。所以$L/E$由（a）是伽罗瓦的，且$\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$由（c）成立。一个固定$E$的自同构也固定$K$，所以$\operatorname{Gal}(L/E) \subseteq \operatorname{Gal}(L/K)$。
:::

::: lean prop:ftgt-galois-over-intermediate
:::

域$E$本身不一定是$K$上的伽罗瓦扩张：$\mathbb{Q}(\sqrt[3]{2})$位于$\mathbb{Q}$的伽罗瓦扩张$\mathbb{Q}(\sqrt[3]{2}, \omega)$中。哪些中间域是$K$上的伽罗瓦扩张，属于基本定理的第3部分。

::: pitfall pit:ftgt-not-transitive (伽罗瓦不是传递的)
如果$L/E$和$E/K$都是伽罗瓦扩张，$L/K$不一定是。在$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$中，两步的次数都是2，因此都是伽罗瓦扩张，但$\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$不是正规的（@ex:sepn-not-transitive）。它只有两个自同构，即$\sqrt[4]{2} \mapsto \pm\sqrt[4]{2}$，其次数为4。
:::

每一个有限可分扩张$L/K$都包含在一个伽罗瓦扩张中。它的正规闭包$M$（@def:sepn-normal-closure）是生成元的各个不同最小多项式之积的分裂域，而这个积是可分的。因此，由（a），$M/K$是伽罗瓦扩张。像$\mathbb{Q}(\sqrt[3]{2})$这样的域的问题就是这样解决的：转到$\mathbb{Q}(\sqrt[3]{2}, \omega)$，利用它的群。

::: check chk:ftgt-galois
1. $\mathbb{Q}(\sqrt 2, i)/\mathbb{Q}$是伽罗瓦的吗？给出一个其分裂域的多项式。
2. 利用条件（d）和自同构$\sigma \colon \sqrt 2 \mapsto -\sqrt 2$、$\sqrt 3 \mapsto \sqrt 3$，证明$\sqrt 2 + \sqrt 3 + \sqrt 6$不是有理数。
3. 求$\omega\theta$在$\mathbb{Q}$上的最小多项式，可借助它在$S_3$作用下的轨道，其中$\theta = \sqrt[3]{2}$。
:::
